# AND004 — Activity Launch Modes and Task Management (Deep Dive)

> Concept_ID: AND004 | Quick revision: [revision.md](./revision.md) | Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md)
> Related: [AND002 — Activity Lifecycle and Configuration Changes](../AND002/deep-dive.md) (the component lifecycle this concept builds on) · [AND001 — Android Application Lifecycle](../AND001/deep-dive.md) (process context)

This document assumes the Activity lifecycle callbacks covered in [AND002/deep-dive.md](../AND002/deep-dive.md) — it does not re-explain `onCreate()`/`onPause()`/etc. from scratch, and focuses specifically on **which Activity instance** gets those callbacks, in **which task**, and why.

---

## Table of Contents

1. Introduction — Tasks, Back Stacks, and the Recents Screen
2. Launch Modes in Detail
3. Intent Flags
4. Task Affinity
5. Back Stack Mechanics and Multiple Tasks
6. onNewIntent() in Depth
7. Deep Links and Synthetic Back Stacks
8. Predictive Back and Task Semantics
9. Production Scenarios
10. Testing and Debugging
11. Senior Engineer Interview Questions
References

---

## Section 1: Introduction — Tasks, Back Stacks, and the Recents Screen

### What is a Task?

A **task** is a stack of Activities the user navigates through as a single, coherent unit. When you press Back, you move down the current task's stack; when the stack empties, the task itself goes away (or returns to the Home screen launcher). The Recents/overview screen shows **tasks**, not individual Activities — one task entry can represent many Activities deep, but the user sees only the top one.

### Task vs. Activity vs. App (Analogy)

Think of a **task as a single "trip"** through a building, and **Activities as the rooms visited during that trip**. Most of the time, a trip stays within one building (one app) — but with the right doors unlocked (task affinity, Intent flags), a single trip can walk through rooms belonging to a *different* building (another app) without that feeling like a separate trip to the user. Conversely, the same building can host multiple **simultaneous, independent trips** (multiple tasks for the same app — e.g., two document-editing windows), each with its own stack of rooms, each shown as a separate card in Recents.

### Why This Model Exists

- It gives Back a **consistent, predictable meaning**: undo the last navigation step within the current logical flow.
- It lets the system represent "what the user is doing" compactly in Recents, independent of how many screens deep they've gone.
- It allows deliberate app-to-app flows (e.g., a share sheet, a payment hand-off) to feel like one continuous task rather than an abrupt app switch, when designed that way on purpose.

---

## Section 2: Launch Modes in Detail

Declared via `android:launchMode` on an `<activity>` manifest entry. This is a **static, per-component** default — it applies every time that Activity class is launched, regardless of who launches it (unless overridden by Intent flags at the call site; see Section 3).

### `standard` (default)

Always creates a brand-new instance, even if one already exists on top of the stack. Most screens should use this — it's the least surprising behavior, and most "avoid duplicates" problems are better solved by fixing the *triggering* logic (e.g., disabling a button after first tap) than by reaching for a different launch mode.

### `singleTop`

If an instance of this Activity is **already at the top of the current task's stack**, the system routes the new Intent to that existing instance's `onNewIntent()` instead of creating a new one. If it exists **elsewhere** in the stack (not on top), a new instance is still created on top — `singleTop` only ever looks at the very top.

**Typical use**: a search-results screen that can be re-triggered from itself (searching again while already viewing results) — without `singleTop`, each new search stacks another results screen, and Back has to be pressed once per search instead of once to exit results entirely.

### `singleTask`

The system ensures **at most one instance of this Activity exists per task**. If an Intent targets it and an instance already exists **anywhere in that task's stack**, every Activity above it is **popped/destroyed**, and the existing instance receives the Intent via `onNewIntent()`. If no task with this Activity exists yet, a new task is created with this Activity as its root.

**Typical use**: an app's main/home screen reached via a notification or deep link — regardless of how deep the user had navigated, tapping the notification returns them cleanly to the home screen with everything above it cleared, rather than stacking a duplicate home screen on top of wherever they were.

### `singleInstance`

Like `singleTask`, but with an additional, stronger constraint: this Activity is the **only** Activity allowed in its task — the system will not let any other Activity join that specific task. Any Activity launched *from* a `singleInstance` Activity opens in a **different** task entirely.

**Why rare today**: this is architecturally heavy and rarely matches how modern multi-screen apps want to behave. Historically used for things like a dedicated incoming-call UI that needed strict isolation from the calling app's own task. For most senior-engineering discussions, treat it as "know what it does, rarely recommend it" rather than a tool to reach for.

### A Note on Newer Manifest Attributes

Some newer Android versions have introduced additional manifest-level controls for more fine-grained multi-instance/multi-window task behavior (e.g., attributes governing whether an Activity can have multiple simultaneous task instances on large screens/foldables). Treat the four modes above as the stable, foundational model; **verify any newer attribute's exact name and behavior against current official documentation** for the specific API level you're targeting before relying on it in an interview answer or in code.

---

## Section 3: Intent Flags

Flags set on an `Intent` at the call site, which can achieve launch-mode-like effects **without** a fixed manifest declaration — useful when the desired behavior depends on runtime context (e.g., "clear the stack only when arriving from a notification, not from normal in-app navigation").

| Flag | Effect | Roughly approximates |
|---|---|---|
| `FLAG_ACTIVITY_NEW_TASK` | Starts the Activity in a new task if it isn't already running in a matching one (based on task affinity) | Entry point for launching from outside any existing task (e.g., from a Service or notification) |
| `FLAG_ACTIVITY_CLEAR_TOP` | If the target Activity already exists in the current stack, destroys everything above it to bring it to the top | `singleTask`'s clearing behavior, applied at the call site |
| `FLAG_ACTIVITY_SINGLE_TOP` | If the target is already at the top, routes to `onNewIntent()` instead of creating a new instance | `singleTop`, applied at the call site |
| `FLAG_ACTIVITY_CLEAR_TASK` | Clears the entire task before starting the new Activity (must be combined with `FLAG_ACTIVITY_NEW_TASK`) | A full "reset this task" operation — e.g., after logout |
| `FLAG_ACTIVITY_NO_HISTORY` | The started Activity does not remain in the stack once the user navigates away from it | A transient splash/intermediate screen that shouldn't be reachable via Back |
| `FLAG_ACTIVITY_NEW_DOCUMENT` / `FLAG_ACTIVITY_MULTIPLE_TASK` | Enables a single app to present multiple, independent task entries in Recents (e.g., multiple document windows) | Document-centric multi-task apps |

**Common combination**: `FLAG_ACTIVITY_CLEAR_TOP or FLAG_ACTIVITY_SINGLE_TOP` together give you "bring the existing instance to the front, clear anything above it, and route into `onNewIntent()` rather than creating a new instance" — `CLEAR_TOP` alone does **not** prevent a fresh `onCreate()`; it only destroys what's above, and by default still creates a brand-new instance of the target unless `SINGLE_TOP` is also present (or the target's manifest launch mode already implies reuse).

---

## Section 4: Task Affinity

### What It Controls

**Task affinity** is a string (default: the app's package name) that expresses which task an Activity *prefers* to join when it's launched with `FLAG_ACTIVITY_NEW_TASK` (or from outside any existing task). Activities with the same affinity are candidates for sharing one task; Activities with different affinities push the system toward creating or using a separate task.

### `allowTaskReparenting`

An Activity with `allowTaskReparenting="true"` can **move** from the task it was started in to its affinity-matching task, the next time that task comes to the foreground. This is a narrow, uncommon tool — mainly relevant when an Activity is launched from another app's task but should "belong" to its own app's task once that app is brought forward.

### When You Actually Need to Think About This

Most single-app code never sets `android:taskAffinity` explicitly — the default (package name) is correct almost always. It becomes relevant when: deliberately designing an app-to-app hand-off flow (e.g., a payment SDK Activity that should visually feel like part of the host app's task), or building a multi-module app where certain feature modules intentionally want isolated task behavior.

---

## Section 5: Back Stack Mechanics and Multiple Tasks

### Push/Pop Model

Launching an Activity (without a flag/mode that redirects it) **pushes** a new entry onto the current task's stack. Pressing Back **pops** the top entry, destroying that Activity instance and resuming whatever is now on top — or, if the stack is now empty, the task itself is removed and the user returns to the previous task or the Home screen.

### One App, Multiple Tasks

An app is not limited to one task. `FLAG_ACTIVITY_NEW_DOCUMENT` combined with `FLAG_ACTIVITY_MULTIPLE_TASK` lets a single app present several independent task entries in Recents simultaneously — e.g., a document-editor app showing each open document as its own card. Without `MULTIPLE_TASK`, the system will generally try to reuse an existing matching task rather than proliferate new ones.

### Recents Representation

The system (not your app) decides how a task is represented in Recents — typically by the most recently visible Activity in that task's stack, using that Activity's icon/label/theme unless explicitly overridden (e.g., via `android:taskAffinity`, `android:label`, or runtime recents-customization APIs). A task with a deep stack still shows as a single card; only its top Activity is visible, and resuming it resumes exactly that top Activity, not the whole stack re-animating into view.

---

## Section 6: onNewIntent() in Depth

### When It Fires

`onNewIntent(intent: Intent)` fires on an **existing** Activity instance when a new Intent targets it and the system decides to reuse that instance rather than create a new one — the specific conditions being `singleTop`/`singleTask`/`singleInstance` matches, or `FLAG_ACTIVITY_SINGLE_TOP`/`FLAG_ACTIVITY_CLEAR_TOP` at the call site.

### The `setIntent()` Trap

```kotlin
override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    setIntent(intent) // without this, getIntent() later returns the OLD intent
    handleDeepLink(intent)
}
```

`getIntent()` always returns whatever Intent the Activity was **originally created with**, unless you explicitly call `setIntent(intent)` inside `onNewIntent()`. Any code elsewhere in the Activity that later calls `getIntent()` — including after a subsequent configuration change, where the recreated instance's `onCreate()` receives whatever `getIntent()` currently returns — will silently act on **stale data** if this call is missing.

### Multiple `onNewIntent()` Calls

An Activity can receive `onNewIntent()` multiple times across its instance's lifetime (e.g., repeatedly tapping the same notification while the app is already open on that screen). Code reacting to the Intent should be **idempotent** — safe to run more than once with the same or different Intent data — rather than assuming it's a one-time event.

### Relationship to the Activity Lifecycle

`onNewIntent()` does not, by itself, move the Activity through `onCreate()`/`onStart()`/`onResume()` again — if the Activity is already resumed when it fires, no other lifecycle callback is triggered alongside it. If the Activity was stopped (visible task, but not foreground) when the Intent arrives, the normal `onRestart()`/`onStart()`/`onResume()` sequence still applies around it as the Activity is brought forward.

---

## Section 7: Deep Links and Synthetic Back Stacks

### The Problem Deep Links Create

A deep link can land the user directly on a "detail" screen with **no natural back stack** behind it (e.g., opening a specific product page from a push notification, with no app history already in place). Pressing Back or Up from there needs to feel coherent — ideally returning to where that screen would normally live in the app's navigation hierarchy, not just exiting the app.

### `TaskStackBuilder`

A framework utility for constructing a **synthetic back stack** — a sequence of Intents representing the Activities that *would* have been visited to reach this screen normally — and launching the target Intent on top of that constructed stack, so Back/Up behaves as if the user had navigated there step by step.

### `android:parentActivityName` and Up Navigation

Declaring `android:parentActivityName` on an Activity tells the system (and support libraries) what its logical "parent" screen is, enabling automatic Up-button behavior and synthetic back-stack construction without manually building a `TaskStackBuilder` for every entry point.

### Navigation Component's Role

The Navigation Component (see [AND003, Section 5](../AND003/deep-dive.md#section-5-fragment-back-stack-and-navigation) for its Fragment-level mechanics) builds on these same underlying Activity-task primitives when deep links are declared on a destination — it constructs the appropriate synthetic stack automatically based on the navigation graph, rather than requiring manual `TaskStackBuilder` usage.

### Back vs. Up

**Back** always returns to whatever was previously on the stack, reflecting actual navigation history. **Up** (the toolbar arrow) is designed to always go to the "logical parent" per the app's hierarchy, which can mean constructing a synthetic stack if the user arrived via a deep link with no real history. These two can diverge, and conflating them is a common source of confusing navigation bugs.

---

## Section 8: Predictive Back and Task Semantics

Predictive back (see [AND002, Section 6](../AND002/deep-dive.md#section-6-activity-launch-and-back-stack)) lets the system preview the back-navigation target before a gesture completes. At the task level, this means the system may need to know — and visually represent — what's "one level down" in the current task's stack (or whether this is the task's root, meaning the preview shows the Home screen/previous task instead) **before** the gesture is actually committed. This doesn't change the underlying push/pop task model described in Section 5; it changes when and how that information is surfaced to the user. Verify exact predictive-back behavior for task-root transitions against current official guidance for your target API level, as this area continues to evolve.

---

## Section 9: Production Scenarios

**1. Duplicate screens stacking from repeated taps**
- *Problem*: tapping a list item multiple times quickly creates multiple stacked detail screens.
- *Root cause*: no de-duplication at the trigger, and no `singleTop`/flag applied.
- *Correct*: debounce the trigger (disable the button after first tap) — the better fix in almost all cases — rather than reaching for `singleTask` as a blunt workaround.
- *Impact*: confusing Back navigation requiring multiple presses to actually leave the screen.

**2. Deep link reopens the wrong state**
- *Problem*: tapping a notification for an already-open app creates a duplicate/stale screen instead of updating the current one.
- *Root cause*: missing `setIntent(intent)` in `onNewIntent()`, or the target Activity lacks `singleTop`/appropriate flags.
- *Correct*: apply `singleTop` (or `FLAG_ACTIVITY_SINGLE_TOP`) on the deep-link target, and always call `setIntent()`.
- *Impact*: push notifications that silently fail to navigate correctly when the app is already running — a common, hard-to-detect bug since it only manifests in that specific state.

**3. Logout doesn't fully clear app state**
- *Problem*: after logout, pressing Back from the login screen re-enters authenticated screens.
- *Root cause*: the authenticated task wasn't actually cleared, just navigated away from.
- *Correct*: use `FLAG_ACTIVITY_NEW_TASK or FLAG_ACTIVITY_CLEAR_TASK` when launching the login Activity post-logout.
- *Impact*: a real security/compliance issue, not just a UX annoyance — stale authenticated screens reachable after logout.

**4. `singleTask` applied to an ordinary screen**
- *Problem*: a non-root screen marked `singleTask` unexpectedly clears unrelated Activities above it when revisited.
- *Root cause*: `singleTask` was chosen to "prevent duplicates" without understanding its task-clearing side effect.
- *Correct*: use `singleTop` (top-only reuse, no clearing) for ordinary re-triggerable screens; reserve `singleTask` for true root/anchor screens.
- *Impact*: users unexpectedly losing navigation history/in-progress screens they didn't intend to leave.

**5. Task affinity mismatch breaks a hand-off flow**
- *Problem*: launching a payment SDK Activity opens in a visually separate task (a jarring, "left the app" feeling) when it was meant to feel integrated.
- *Root cause*: the SDK Activity's task affinity doesn't match the host app's, and/or `FLAG_ACTIVITY_NEW_TASK` was applied without consideration.
- *Correct*: align task affinity deliberately, or avoid `FLAG_ACTIVITY_NEW_TASK` when launching from within an existing task where integration is desired.
- *Impact*: a visibly broken, "janky" app-to-app transition reported as a UX bug.

**6. `FLAG_ACTIVITY_CLEAR_TOP` without `SINGLE_TOP`**
- *Problem*: the target Activity is still recreated via a fresh `onCreate()` even though "clear top" was applied, surprising a developer expecting `onNewIntent()`.
- *Root cause*: `CLEAR_TOP` only destroys what's above the target; it does not by itself redirect into `onNewIntent()` unless paired with `SINGLE_TOP` or the target's launch mode already implies reuse.
- *Correct*: combine both flags explicitly when both "clear what's above" and "reuse, don't recreate" are both needed.
- *Impact*: state unexpectedly reset (since a new instance was created) in a flow the developer believed would reuse the existing one.

**7. Idempotency bug in `onNewIntent()`**
- *Problem*: tapping the same notification twice in quick succession double-processes a one-time action (e.g., double-redeeming a promo code).
- *Root cause*: `onNewIntent()`'s handling logic wasn't written to be idempotent.
- *Correct*: design intent-handling logic to be safe to run more than once with the same data.
- *Impact*: duplicate side effects (double analytics events, double-applied promotions).

**8. Multi-window/large-screen task duplication confusion**
- *Problem*: on a large-screen/foldable device, the same logical screen appears to open as a second, separate task unexpectedly.
- *Root cause*: default single-instance assumptions from phone-era testing don't automatically hold on multi-instance-capable large-screen configurations.
- *Correct*: explicitly test launch-mode/task behavior on large-screen and multi-window configurations, not just a single-phone emulator profile.
- *Impact*: large-screen-specific bugs that don't reproduce on the team's default phone test devices.

**9. Up button behaves inconsistently with Back**
- *Problem*: the toolbar Up arrow and the system Back button lead to different, confusing destinations from the same screen.
- *Root cause*: `android:parentActivityName`/synthetic back-stack construction wasn't set up for a deep-link-reachable screen, so Up falls back to behaving like Back inconsistently.
- *Correct*: declare `parentActivityName` (or the Navigation Component equivalent) for any screen reachable via deep link, so Up has a well-defined, hierarchy-consistent target.
- *Impact*: navigation that feels broken or disorienting specifically for deep-link entry points.

**10. `NO_HISTORY` screen reachable via Back unexpectedly**
- *Problem*: a transient splash/intermediate screen marked `FLAG_ACTIVITY_NO_HISTORY` still seems reachable via Back in some flow.
- *Root cause*: `NO_HISTORY` only removes the Activity from history once the user navigates *away* from it — if another path re-enters it as a *new* instance, that new instance is, correctly, also not retained once left again, but can be momentarily confusing if the developer expected a one-time-ever exclusion.
- *Correct*: understand `NO_HISTORY` as "not retained after leaving this specific instance," not "can never be shown again."
- *Impact*: minor but confusing QA reports around splash/transition screens.

**11. Task affinity accidentally merges two features' tasks**
- *Problem*: two otherwise-unrelated feature modules' Activities end up sharing a task unexpectedly, causing one feature's Back navigation to dump the user into the other feature's screens.
- *Root cause*: both modules left `android:taskAffinity` at its default (package name) while also being launched with `FLAG_ACTIVITY_NEW_TASK` from a shared entry point, causing an unintended merge.
- *Correct*: set explicit, distinct task affinities for feature modules that should remain navigationally isolated.
- *Impact*: confusing cross-feature navigation bugs, often only visible via a specific entry path (e.g., a notification from feature A landing inside feature B's task).

**12. Document-centric app's Recents cluttered with stale tasks**
- *Problem*: a document-editing app using `FLAG_ACTIVITY_NEW_DOCUMENT`/`MULTIPLE_TASK` accumulates many stale task entries in Recents over time.
- *Root cause*: new document tasks created without ever being explicitly finished/cleaned up when a document is closed through an in-app action rather than via Back.
- *Correct*: explicitly `finish()` (or otherwise remove) the task's root Activity when a document is closed through in-app UI, rather than relying solely on the user manually swiping it away in Recents.
- *Impact*: a cluttered, confusing Recents screen that makes the app feel buggy even though no crash or data-loss bug exists.

---

## Section 10: Testing and Debugging

- **`adb shell am start -W -a android.intent.action.VIEW -d "<deep-link-uri>" <package>`**: launches a deep link from the command line, useful for testing both cold-start and already-running-app deep-link behavior.
- **`adb shell dumpsys activity activities`**: dumps the current task/back-stack structure system-wide — the most direct way to verify actual task membership and stack order against what you expect from your launch-mode/flag configuration.
- **`adb shell am start -f <flags> ...`**: lets you launch an Activity with specific Intent flags from the command line to reproduce a specific flag combination in isolation.
- **Testing deep links against a running instance**: always test a deep link both when the app is not running (cold start) *and* when it's already open on an unrelated screen (`onNewIntent()` path) — many bugs only appear in the second case.
- **Multi-window/large-screen testing**: use a large-screen emulator profile or an actual foldable/tablet to verify launch-mode/task assumptions that hold on phones don't silently break (Scenario 8 above).
- **Logcat**: the system logs task/Activity lifecycle transitions at a framework level; combined with your own tagged logging (see [AND002/deep-dive.md, Section 8](../AND002/deep-dive.md#section-8-testing-and-debugging)), this helps correlate an unexpected `onCreate()` vs. `onNewIntent()` call with the actual flag/launch-mode combination in play.

---

## Section 11: Senior Engineer Interview Questions

1. Walk through exactly what happens, step by step, when a `singleTask` Activity already exists two levels deep in its task and receives a new matching Intent.
2. Why doesn't `FLAG_ACTIVITY_CLEAR_TOP` alone guarantee `onNewIntent()` is called instead of a fresh `onCreate()`?
3. Explain the difference between Back and Up navigation, and when they can diverge.
4. What's the risk of setting a custom `android:taskAffinity` without understanding its interaction with `FLAG_ACTIVITY_NEW_TASK`?
5. How would you design a logout flow to guarantee no authenticated screen remains reachable via Back?
6. Why must `onNewIntent()` handling logic generally be idempotent?
7. Explain `TaskStackBuilder` and when you'd need it versus `android:parentActivityName` alone.
8. What's the architectural risk of overusing `singleTask` to "fix" duplicate-screen bugs?
9. How does `FLAG_ACTIVITY_NO_HISTORY` interact with re-entering the same Activity via a different path?
10. Explain how `FLAG_ACTIVITY_NEW_DOCUMENT` combined with `FLAG_ACTIVITY_MULTIPLE_TASK` changes an app's Recents representation.
11. Why might a launch-mode assumption that holds on phones break on a foldable or large-screen device?
12. What's the difference between an Intent flag and a manifest `android:launchMode`, and when would you prefer one over the other?
13. How would you debug a deep link that works cold-start but misbehaves when the app is already open?
14. Explain why `singleInstance` is rarely appropriate in modern app architecture.
15. How would you verify, without guessing, the actual current task/back-stack structure of a running app?

### Answer Key

1. The system pops every Activity above the existing `singleTask` instance (destroying them), then delivers the new Intent to that existing instance via `onNewIntent()` — no new instance is created, and the task's stack now has that Activity back at the top.
2. `CLEAR_TOP` only controls whether Activities *above* the target are destroyed; whether the target itself is reused via `onNewIntent()` versus recreated via `onCreate()` depends separately on `SINGLE_TOP` (or an equivalent manifest launch mode) also being in effect.
3. Back reflects actual navigation history (what the user really did); Up is designed to always go to the logical parent per the app's hierarchy, which may require a synthetic back stack if the user arrived via a deep link with no real history — they diverge specifically in that deep-link-entry case.
4. It can cause an Activity launched with `FLAG_ACTIVITY_NEW_TASK` to join or create a task in a way the developer didn't intend, potentially merging or splitting task boundaries unexpectedly across features.
5. Launch the post-logout destination (e.g., login screen) with `FLAG_ACTIVITY_NEW_TASK or FLAG_ACTIVITY_CLEAR_TASK`, which clears the entire existing task rather than merely navigating away from authenticated screens within it.
6. Because the same Intent (or a similar one) can be delivered to it more than once — e.g., a user tapping the same notification twice — and the handling code must not double-apply a one-time effect as a result.
7. `TaskStackBuilder` manually constructs a synthetic sequence of Intents representing a full back stack for a given target, needed when a single `parentActivityName` chain isn't sufficient to express the desired stack (e.g., a multi-level hierarchy); `parentActivityName` alone is enough for simple one-level-parent cases and automatic Up-button wiring.
8. `singleTask` clears everything above the existing instance task-wide, which can destroy unrelated in-progress screens the user didn't intend to lose — it's a blunt tool for what's usually better solved by de-duplicating the trigger itself.
9. `NO_HISTORY` removes the Activity from the back stack once the user navigates *away* from that specific instance; re-entering via a different path creates a new instance, which is independently subject to the same "not retained after leaving" rule — it does not mean the Activity can never be shown again.
10. It lets the app present multiple independent task entries in Recents simultaneously (e.g., one per open document), rather than the system reusing a single existing matching task as it would by default.
11. Large-screen/foldable configurations can support genuinely simultaneous multi-instance/multi-window task behavior in ways a single-phone test profile never exercises, surfacing task-duplication or -isolation bugs invisible in standard phone testing.
12. A manifest `android:launchMode` is a static, per-component default applying to every launch of that Activity regardless of caller; an Intent flag is applied per call-site, letting the same Activity behave differently depending on how/why it's being launched — prefer flags when the desired behavior is caller-context-dependent, and manifest mode when it should be a fixed property of the component itself.
13. Test both the cold-start path and the already-running path explicitly (e.g., via `adb shell am start -W`), check whether `setIntent()` is called in `onNewIntent()`, and confirm the target's launch mode/flags actually redirect to `onNewIntent()` rather than silently creating a new instance.
14. It isolates the Activity as the only one allowed in its task, which is architecturally heavy and rarely matches how modern multi-screen apps actually want to behave — any other Activity it launches opens in a separate task entirely, which is rarely the intended UX for an ordinary screen.
15. Use `adb shell dumpsys activity activities` to dump the actual task/back-stack structure system-wide, rather than inferring it indirectly from UI behavior alone.

---

## References

- Tasks and the Back Stack: https://developer.android.com/guide/components/activities/tasks-and-back-stack
- Activity Lifecycle (component callbacks this concept builds on): https://developer.android.com/guide/components/activities/activity-lifecycle
- Deep Linking: https://developer.android.com/training/app-links/deep-linking
- `TaskStackBuilder` reference: https://developer.android.com/reference/androidx/core/app/TaskStackBuilder

**Verification note**: Multi-instance/large-screen-specific manifest attributes (Section 2), predictive-back task-root behavior (Section 8), and exact Recents-representation rules (Section 5) have evolved and may continue to evolve across Android releases — confirm against current official documentation for the specific API level under discussion.
