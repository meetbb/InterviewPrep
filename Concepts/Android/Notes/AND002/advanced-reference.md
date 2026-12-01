# AND002 — Activity Lifecycle (Advanced / Platform Reference)

> Concept_ID: AND002 | Quick revision: [revision.md](./revision.md) | Core depth: [deep-dive.md](./deep-dive.md)

For **Technical Lead / Architect** preparation: framework implementation internals and senior-architecture interview scenarios beyond typical app-level depth. Section 1 describes **implementation detail**, not public API contract, unless marked otherwise.

---

## Table of Contents

1. Android Framework Internals
2. Technical Lead / Architect Interview Questions
3. Challenging Follow-Up Questions
4. References

---

## Section 1: Android Framework Internals

**Public API vs. implementation detail**: everything here is **how the framework is implemented**, useful for building intuition but **not** a documented contract — these classes/flows can and do change across AOSP versions.

- **`ActivityThread`**: the main-thread entry point and management class for a process's Activities; receives Binder calls from the system and dispatches lifecycle callbacks to the correct Activity instance.
- **`Instrumentation`**: the layer `ActivityThread` uses to actually instantiate and invoke lifecycle methods on Activity objects — also the hook test frameworks like `ActivityScenario` use to drive Activities under test.
- **`ActivityTaskManagerService`** (system process): owns task/back-stack/Activity-lifecycle-state bookkeeping system-wide; decides what should be created, resumed, paused, or destroyed, and instructs the app process via Binder.
- **`ActivityManagerService`** (system process): broader process-and-component management (not Activity-task-specific), including process importance and OOM-adjustment bookkeeping that feeds into kill decisions (see [AND001, Section 4](../AND001/deep-dive.md#process-importance-hierarchy); platform-level `oom_adj` mechanics in [AND001/advanced-reference.md](../AND001/advanced-reference.md#linux-and-android-process-management)).
- **`WindowManagerService`** (system process): manages window surfaces, z-ordering, and input routing — relevant to how a Started-but-not-Resumed Activity can still be drawn on screen.
- **Binder IPC**: the mechanism by which system-process decisions ("resume this Activity") become actual calls inside your app's process, crossing the process boundary.

### Simplified Activity Launch Sequence

```mermaid
sequenceDiagram
    participant Launcher as Launching Component
    participant ATMS as ActivityTaskManagerService (system process)
    participant Zygote
    participant AppProcess as App Process
    participant AT as ActivityThread
    participant Act as Activity Instance

    Launcher->>ATMS: startActivity(intent)
    ATMS->>ATMS: Resolve target, check task/back stack
    alt No existing process
        ATMS->>Zygote: Request fork for new process
        Zygote->>AppProcess: fork() new process
        AppProcess->>AT: ActivityThread initializes
    end
    ATMS->>AT: scheduleLaunchActivity() [Binder IPC]
    AT->>Act: Instrumentation.newActivity() + attach()
    AT->>Act: onCreate(savedInstanceState)
    AT->>Act: onStart()
    AT->>Act: onResume()
    Act->>ATMS: activityResumed() [Binder IPC, acknowledges state]
```

This is intentionally simplified; real sequences involve additional window-attachment and `WindowManagerService` coordination not shown here. Zygote fork mechanics are covered in depth in [AND001/advanced-reference.md, Section 1](../AND001/advanced-reference.md#section-1-aosp-internals).

---

## Section 2: Technical Lead / Architect Interview Questions

1. Design a state-preservation strategy for a complex multi-step form Activity that must survive rotation, process death, and app restart, each with different data-loss tolerance.
2. How would you architect ViewModel scoping across a multi-Activity app to avoid both unwanted state sharing and unwanted state duplication?
3. A regression is reported only on foldable devices when switching between folded/unfolded states. How would you investigate whether this is a configuration-change bug?
4. What engineering guardrails (lint rules, code review checklist, tests) would you introduce to prevent `onNewIntent()`-related deep-link regressions?
5. How do you decide, architecturally, when `android:configChanges` is actually the right call versus a sign of a deeper design problem?
6. Explain the tradeoffs of `singleInstance` launch mode in a modern app architecture, and when (if ever) you'd still recommend it.
7. How would you design automated test coverage specifically for "Don't keep activities"-equivalent behavior in CI, given it's normally a manual developer option?
8. A ViewModel-scoped network call duplicates requests across rapid rotations in a test environment but not on real devices. How would you investigate the discrepancy?
9. How would you explain, to a non-technical stakeholder, why a specific rotation-related data-loss bug is a priority-1 fix before a release?
10. Design an approach for safely migrating a large legacy app from manual `android:configChanges` handling back to default recreation behavior with minimal regression risk.

### Answer Key

1. Tier the data by loss tolerance: `SavedStateHandle` for small critical fields (survive rotation + process death), a local Room draft for larger in-progress content (survives force-stop/restart too), with explicit user-facing "draft saved" messaging so the tiering is visible and trustworthy.
2. Default every ViewModel to the narrowest practical scope (per-screen); introduce Activity-scoped or navigation-graph-scoped ViewModels only for data explicitly meant to be shared across a bounded set of screens, documented at the injection point.
3. Check whether the regression correlates with an actual Activity recreation event (log `onCreate`/`onDestroy`/`isChangingConfigurations()`) when folding/unfolding, since that device class can trigger configuration changes others don't.
4. A lint rule flagging `startActivity`/intent-extra access patterns without a corresponding `onNewIntent()` override, a code-review checklist item for `singleTop`/`singleTask` Activities, and an instrumentation test sending a second Intent to an already-running Activity asserting the new data is reflected.
5. Only when the component itself (not just its business logic) legitimately owns continuity across the configuration dimension (e.g., a persistent GL/media surface) and the team accepts owning every affected resource-qualifier path manually; otherwise it usually signals the real fix belongs in state-preservation design, not lifecycle suppression.
6. It isolates an Activity into its own exclusive task — architecturally heavy and rarely matching modern multi-screen app behavior; defensible only for narrow special-purpose UIs.
7. Wire CI to run instrumentation tests using `ActivityScenario.moveToState()`/`recreate()` across representative lifecycle transitions as a required check, rather than relying solely on manual "Don't keep activities" QA passes.
8. Investigate timing differences (test environments execute recreation faster/slower than physical hardware) and verify whether the ViewModel's fetch-triggering logic is idempotent regardless of how many times `init{}` fires under the test harness's exact timing.
9. Frame it in terms of lost user work translating directly to lost conversions/support tickets (tie to [AND001, Section 9](../AND001/deep-dive.md#section-9-business-and-management-perspective)'s business framing) rather than technical callback names.
10. Migrate one `android:configChanges` flag/screen at a time, backed by state-preservation work landed first, with instrumentation tests confirming state survives recreation before removing the manifest override for that screen.

---

## Section 3: Challenging Follow-Up Questions

1. If `onSaveInstanceState()` can be called before `onStop()` in some paths, is it ever safe to assume a specific ordering relative to `onPause()`/`onStop()` in your own code? What should you rely on instead?
2. Can an Activity be Started without ever reaching Resumed, under normal (non-edge-case) operation? What production scenario demonstrates this?
3. If a `ViewModel` is Activity-scoped and the Activity is destroyed purely due to a configuration change, does `onCleared()` run? Why does this matter for resource cleanup logic placed in `onCleared()`?
4. How does `singleTop` interact with a Back stack that already has multiple instances of the same Activity class further down the stack (not just at the top)?
5. Predictive back gestures can now preview a destination before the gesture completes. Does this change what lifecycle guarantees you can make about the *current* Activity mid-gesture?

### Answer Key

1. No — treat the exact ordering around `onStop()` as unreliable implementation detail; rely only on the documented guarantees (save-before-destroy, restore-after-start), never fine-grained adjacency assumptions.
2. Yes — in multi-window/split-screen, a visible-but-not-focused Activity sits in Started indefinitely while another pane holds Resumed.
3. No — `onCleared()` does **not** run for a configuration-change-driven destruction, since the ViewModel (and its store) is being retained, not torn down; resource cleanup meant only for "really gone" should rely on `onCleared()`'s actual semantics, not assume it fires on every `onDestroy()`.
4. `singleTop` only affects the top of stack; if the same Activity class exists further down, a new matching Intent still creates a new instance on top rather than reusing the older one — only `singleTask`/`FLAG_ACTIVITY_CLEAR_TOP` address that deeper case.
5. No — during an in-progress predictive-back preview, the current Activity has not yet had its lifecycle callbacks fire for the transition; the actual `onPause`/`onStop`/etc. sequence still fires only once the gesture is committed. The preview is a visual/animation layer that doesn't loosen the underlying lifecycle guarantees.

---

## References

- Activity Lifecycle: https://developer.android.com/guide/components/activities/activity-lifecycle
- AOSP (framework internals verification): consult current AOSP source for `ActivityThread`, `ActivityTaskManagerService`, and `Instrumentation` implementation specifics, as these are not part of the stable public API and may change.
- Platform-level process management: [AND001/advanced-reference.md](../AND001/advanced-reference.md)

**Note on verification**: Section 1 describes framework *implementation* details; exact class responsibilities have shifted across AOSP versions and should be re-confirmed against current AOSP source when precision matters (e.g., for a specific API level under test).
