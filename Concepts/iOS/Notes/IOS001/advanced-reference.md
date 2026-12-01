# IOS001 — App Lifecycle and State Transitions: Advanced Reference

Where the deep dive explains what the states mean and which callbacks you can trust, this file explains **who is actually driving all of it** — the daemons that own your process's right to exist, how a lifecycle event physically crosses into your address space, the assertion model that replaced "the app decides", and which parts of the picture are contractual versus merely true on current iOS.

It marks the boundaries with [IOS017](../IOS017/revision.md) (process creation, sandbox), [IOS018](../IOS018/revision.md) (jetsam internals), [IOS016](../IOS016/revision.md) (Mach ports, XPC) and [IOS011](../IOS011/revision.md) (background execution), which this concept touches but does not enter.

---

## 1. The lifecycle is not a state machine in your app

The model in the deep dive puts the states inside your process. Physically, **the state lives outside your process**, in system daemons, and what reaches you is a notification *about* a decision already made elsewhere.

| Process | Role in your lifecycle |
|---|---|
| **`launchd`** (PID 1) | Creates and supervises every process; the actual `posix_spawn` of your app → [IOS014](../IOS014/revision.md) |
| **`SpringBoard`** | The shell: home screen, app switcher, lock screen. Receives the tap that starts you |
| **`FrontBoard`** | The scene-lifecycle broker — translates "the user opened this window" into scene connect/activate/background messages to your process |
| **`backboardd`** | HID event routing and the render server. Composites the layer tree you hand over; also takes the app-switcher snapshot |
| **`RunningBoard`** | **The modern authority on whether your process may run at all**, and at what priority. Holds the assertions. See §2 |
| **`dasd`** (DuetActivityScheduler) | Decides *when* discretionary background work actually runs → [IOS011](../IOS011/revision.md) |
| **`nsurlsessiond`** | Performs background `URLSession` transfers independently of your process's life |
| **`jetsam`** (in kernel) | Memory-pressure and footprint-limit termination → [IOS018](../IOS018/revision.md) |
| **`containermanagerd`** | Data containers and App Group grants; relevant to `0xdead10cc` |

The reformulation worth voicing in an interview:

> **Your app does not transition between states. Your app is *informed* of transitions that system daemons have already decided on.** `applicationDidEnterBackground` is not your app changing state — it is `FrontBoard` telling you, across a process boundary, what has already happened.

Three recurring facts fall out of that one sentence:

- **Why `willTerminate` can't be made reliable.** The decision is in the kernel's jetsam path, not in UIKit. UIKit cannot promise to deliver a message about a process the kernel is removing to free memory *right now*.
- **Why an upload survives your death.** `nsurlsessiond` owns the transfer. It was never your lifecycle's business.
- **Why "my background task never ran".** `dasd` decided otherwise, using global knowledge of battery, thermals and user behaviour that your process does not have.

Each is the same shape: a capability was deliberately moved out of your process so the system could manage it globally.

---

## 2. Assertions: the actual mechanism of "may I run?"

The deep dive's five states are the *observable surface* of something more precise. On modern iOS, whether your process gets CPU is determined by **assertions** held by `RunningBoard`.

An assertion is a reason, held by some party, for a process to be alive at a given priority. Roughly:

```
SpringBoard: "this app is frontmost"               → foreground assertion, high priority
FrontBoard:  "this app has a visible scene"        → keeps it unsuspended
your app:    beginBackgroundTask()                 → a short, finite assertion
nsurlsessiond: "I'm waking it to deliver results"  → a narrow assertion
BGTaskScheduler: "dasd scheduled this task"        → a budgeted assertion
(no one):    nothing holds an assertion            → SUSPEND
```

**Suspension is the default.** It is not a punishment; it is what happens when nothing is holding a reason for you to run. Every mechanism in [IOS011](../IOS011/revision.md) — background tasks, background modes, `BGTaskScheduler`, VoIP pushes, background transfers — is a way of acquiring a time-limited assertion, and each has a different holder, a different budget, and a different likelihood of being granted.

Two consequences that explain otherwise-mysterious behaviour:

- **`beginBackgroundTask` without `endBackgroundTask` is an assertion you never released.** The system's response to an un-returned reason-to-live is to kill the process. This is why the API is a balanced pair with an expiration handler rather than a timeout you can ignore.
- **The debugger holds its own assertion.** With Xcode attached, your process is kept alive and exempted from the usual suspension and jetsam paths. This is not a bug in your test methodology — it is a different assertion set, which is precisely why the suspended-then-killed path cannot be reproduced on the cable.

The assertion model also dissolves the common confusion about priority. Your process isn't "in the background" in one uniform sense; it holds a particular assertion at a particular priority, and jetsam's victim selection reads that priority. "Backgrounded ten minutes ago with nothing holding an assertion" is a much more attractive target than "backgrounded two seconds ago with a running background task."

---

## 3. How a lifecycle event physically arrives

A lifecycle callback is the far end of an inter-process conversation, not a method the framework decided to call.

```
 user taps the home button
        │
 SpringBoard observes the gesture
        │   Mach message / XPC
        ▼
 FrontBoard computes the new scene state, and informs your process
        │   Mach message delivered to a port in your task
        ▼
 your process: the message arrives as a source on the MAIN RUN LOOP
        │
 UIKit decodes it, updates UIApplication / UIScene state
        │
 UIKit invokes your delegate methods and posts the notifications
        │
 your code returns  ──► UIKit acknowledges back to FrontBoard
        │
 FrontBoard/RunningBoard drops the foreground assertion → suspension follows
```

Four things that only make sense once you've seen this diagram:

**Lifecycle callbacks are main-thread, run-loop-delivered work.** They queue behind whatever the main thread is already doing. A main thread blocked on a synchronous network call does not receive `didEnterBackground` on time — and the budget is running regardless. This is the mechanism behind a class of watchdog kills that look like random crashes.

**Your return value is an acknowledgement.** The system waits for you — bounded. The callbacks are timed because something on the other side of a Mach port is waiting for a reply before it proceeds to suspend you. Spending four seconds in `didEnterBackground` is not "using your allowance"; it is making a system daemon wait.

**The snapshot is sequenced by that acknowledgement.** `backboardd` captures the app-switcher image after your `didEnterBackground` returns, because that is the defined moment at which your UI is final. Hence the rule in the deep dive: obscure sensitive views *before* returning, not asynchronously afterwards.

**Lifecycle events are not ordered with respect to your own async work.** Nothing suspends your `Task`s or cancels your `URLSession` callbacks when the message arrives. You get the callback; your in-flight work is still in flight; shortly afterwards everything simply stops mid-execution. Structured cancellation at background time is your job ([IOS030](../IOS030/revision.md)).

---

## 4. Execution sequence: cold launch, with the handoffs marked

This is the sequence that exercises the whole stack. It hands off to [IOS014](../IOS014/revision.md) below step 2 and to [IOS036](../IOS036/revision.md) for the optimisation of steps 3–9.

```
 1. SpringBoard receives the tap; asks launchd/RunningBoard to start the app
 2. posix_spawn → kernel creates a Mach task + BSD process            [Core OS]
       • address space, main thread, sandbox profile from entitlements
 3. dyld maps the shared cache (pre-linked) and YOUR dylibs
       • rebase + bind your symbols; run ObjC +load, C++ static ctors  ← PRE-MAIN
 4. ObjC runtime registers classes, fixes up categories
 5. main() → UIApplicationMain  (or the SwiftUI App entry point)
 6. UIApplication created; Info.plist read; AppDelegate instantiated
 7. application(_:didFinishLaunchingWithOptions:)                     ← your code
 8. main run loop running; FrontBoard sends scene connect
 9. scene(_:willConnectTo:options:) → UIWindow, root VC               ← your code
10. first layout + display pass; Core Animation transaction commits
11. layer tree → IPC → backboardd composites → FIRST FRAME visible
12. sceneDidBecomeActive; RunningBoard foreground assertion holds you alive
```

**Steps 3–4 are pre-main** and are where launch regressions hide: an app with many embedded dynamic frameworks, or work in a `+load` method or static constructor, pays before `main` where ordinary profiling cannot see it and deferral is not possible.

**Steps 7–11 are post-main** and are where everyone looks first. The watchdog measures the whole thing. A launch that is slow *before* `main` is a linking-and-initialiser problem — fewer dynamic frameworks, no `+load` — and no amount of lazy-loading your view controllers will touch it.

**Prewarming** (iOS 15+) can run part of this sequence ahead of the user's tap, which is why a timestamp taken in `didFinishLaunching` is not a launch metric. How far it proceeds has changed across releases; treat its existence as the fact and its mechanics as implementation detail.

---

## 5. Termination forensics

Lifecycle debugging in practice is reading terminations correctly. The classes are genuinely different problems with different owners.

| Signature | What it means | Whose problem |
|---|---|---|
| `0x8badf00d` | Watchdog: a lifecycle transition took too long | **Performance.** Usually a blocked main thread. Reported as a crash; it isn't one |
| Jetsam report with footprint | Memory-pressure or footprint-limit kill | **Memory.** Your use, or another app's spike → [IOS018](../IOS018/revision.md) |
| `0xdead10cc` | Suspended while holding a lock on a shared-container file | **Resource handling.** Release App Group locks before suspension ([IOS006](../IOS006/revision.md)) |
| `0xbaaaaaad` | A stackshot, not a crash — the whole-system diagnostic | Usually noise in a crash list |
| `EXC_CRASH (SIGKILL)` with a termination reason string | A system policy kill; read the reason | Depends on the reason |
| `EXC_BAD_ACCESS` / uncaught exception | An ordinary crash | **Your code** |

Two analysis habits worth building:

**Separate "killed" from "crashed" before investigating.** They have nothing in common. A dashboard that pools watchdog kills with exceptions produces a crash-rate number that cannot be acted on, and sends engineers to read stack traces for a problem that is entirely about the main thread's duty cycle.

**A jetsam kill is not necessarily your fault — but it is always your footprint's business.** A memory-hungry *other* app can raise system pressure and take your suspended process with it. You cannot prevent that; you can be an unattractive victim by holding a smaller resident footprint, which is exactly why "release caches before suspension" is architecture rather than hygiene.

---

## 6. The two-lifetime model, physically

The deep dive's AppDelegate/SceneDelegate split corresponds to objects with genuinely different owners and persistence.

| Object | Lives in | Lifetime | Who creates it |
|---|---|---|---|
| **Process** | the kernel's task list | launch → termination | `launchd` |
| **`UIApplication`** | your address space | one per process | UIKit at `UIApplicationMain` |
| **`UIScene`** | your address space | connect → disconnect | UIKit, on `FrontBoard`'s instruction |
| **`UISceneSession`** | **system-side record**, mirrored to you | **outlives your process** | `FrontBoard`, persisted by the system |

`UISceneSession` is the one worth dwelling on. It is the system's durable note that *this app had a window, and here is what it was doing* — identified by a persistent identifier, carrying your `stateRestorationActivity`, and surviving termination and relaunch. When you restore a window after a kill, you are not restoring your object graph; you are being handed back a note the system kept on your behalf and reconstructing from it.

This is also the honest reason state restoration is coarse. The system persists a small `NSUserActivity`-shaped record, not your memory. It can tell you "the user was on the order-details screen for order 1234"; it cannot tell you about the half-finished edit in a text field, because nothing serialised it. If you want that, you serialise it.

**`UIApplicationSceneManifest`** in `Info.plist` is what selects between the models: declaring scene support (and `UIApplicationSupportsMultipleScenes`) puts you in the scene world; omitting it gives you the legacy single-delegate model, where `AppDelegate` receives the UI-level callbacks that would otherwise go to a scene delegate. SwiftUI's `App`/`WindowGroup` is the same machinery with a declarative front end, bridged by `UIApplicationDelegateAdaptor` where process-level hooks (push registration, chiefly) have no SwiftUI equivalent.

---

## 7. Public contract versus implementation detail

The division that separates engineers who ship durable code from those who ship code that breaks every September.

**Contractual — build on these:**

- The documented `UIApplicationDelegate` / `UISceneDelegate` methods, their notification equivalents, and SwiftUI `scenePhase`.
- The **ordering** of documented transitions: resign-active precedes enter-background; a scene connects before it activates.
- That `didFinishLaunchingWithOptions` runs **once per process**.
- That `applicationWillTerminate` is **not** called for a suspended app that the system terminates. The *unreliability itself is documented* — this is a guarantee about the absence of a guarantee, and it's the most useful line in the documentation.
- That `beginBackgroundTask` must be balanced with `endBackgroundTask`, and that the expiration handler will be invoked.
- That the app-switcher snapshot is taken after you return from the background callback.
- `NSUserActivity` and `UISceneSession.stateRestorationActivity` as the state-restoration mechanism.
- Data-protection classes: protected files are unreadable before first unlock.

**Implementation detail — observe, never depend on:**

- **Every daemon name in §1.** `RunningBoard` is comparatively recent; `backboardd`'s responsibilities have moved across releases. Describe the *function* confidently; hedge the *process name*.
- **Every number in the clocks section.** ~20s launch, ~5s background grace, ~30s extended task: all undocumented, device- and version-dependent. Ask `backgroundTimeRemaining`.
- **Jetsam's priority bands and scoring.** Directionally knowable, numerically not.
- **How far prewarming proceeds**, and whether it has happened on a given launch.
- **The assertion taxonomy**, and which holder is responsible for a given state.
- **The XPC/Mach message set** `FrontBoard` uses. The delegate methods are the contract; the wire format is not.
- **Whether a particular user action produces suspension or termination.** Behaviour, not promise.

Stating the split out loud is itself the senior behaviour. *"Something has to hold a reason for my process to run — on current iOS that's RunningBoard's assertions, though the daemon name isn't contractual"* is a materially better answer than either naming it with false certainty or not knowing the mechanism exists.

---

## 8. Version landmarks that reshaped the lifecycle

| Release | Change, and what it moved |
|---|---|
| iPhone OS 1–3 | No third-party multitasking. Leaving an app ended it. The lifecycle was launch and quit |
| iOS 4 | **Backgrounding and suspension arrive**: `didEnterBackground`, `beginBackgroundTask`, background modes. The five-state model as we know it |
| iOS 7 | **Background fetch** and remote-notification wake: the system may now launch you for its own reasons, not the user's |
| iOS 8 | **App extensions and App Groups**: processes other than yours touching your container — the origin of `0xdead10cc` ([IOS006](../IOS006/revision.md)) |
| iOS 9 | iPad Split View: two apps visible at once; foreground stops meaning exclusive |
| iOS 11 | **Explicit launch-time watchdog attention**; Xcode launch metrics |
| iOS 13 | **Scenes.** The single-window assumption ends; `UISceneDelegate`, `UISceneSession`, multi-window iPadOS. **SwiftUI's `App`/`scenePhase`** |
| iOS 13 | **`BGTaskScheduler`** replaces background fetch: from "wake me periodically" to "I submit a request, `dasd` decides" |
| iOS 14 | **WidgetKit**: from "a process that runs" to "a timeline the system renders" — a lifecycle with no process of yours at all |
| iOS 15 | **Prewarming**: process creation decoupled from the user's tap. MetricKit maturity |
| iOS 16+ | Live Activities, Stage Manager (many simultaneous scenes), interactive widgets via App Intents |

Read vertically, one arc dominates, and it is worth naming in an interview:

> **Authority over your process's execution has moved steadily out of your app and into the system.** Quit-on-exit → suspension → background modes you declare → tasks `dasd` schedules → widget timelines the system renders → intents the system invokes. Each step removes a decision from you and gives it to something with a global view of battery, thermals and user behaviour.

You lose control; the platform gains the ability to keep a phone alive all day. Every "why can't I just run code in the background?" question is this arc, and the correct senior answer is always a variant of *"you don't run it — you describe it and let the system decide when."*

---

## 9. Reasoned trade-off summary

| Situation | Correct mechanism | Why |
|---|---|---|
| Must survive termination | Disk (file / Core Data / SQLite), Keychain for secrets | Memory survives only backgrounding; suspension is a lent resource |
| Must survive termination *and* a device change | Server-side, idempotent | Device-local durability is still device-local |
| "Where the user was" | `NSUserActivity` + scene restoration | Cheap, system-persisted, coarse by design — matches the need |
| Finishing a short in-flight operation at background time | `beginBackgroundTask` + expiration handler | A finite assertion; the correct tool for *finishing*, never for *working* |
| Work that must complete regardless of your process | Background `URLSession`, `BGProcessingTask` | Owned by a daemon, so your termination is irrelevant → [IOS011](../IOS011/revision.md) |
| Periodic maintenance (sync, cleanup, prefetch) | `BGTaskScheduler`, and accept `dasd`'s timing | Nothing you can do makes it punctual; design for "eventually" |
| Reacting to lifecycle in feature code | `NotificationCenter` observers in the owning type | Keeps the delegates thin and the logic unit-testable |
| Process-wide state | Behind `AppDelegate` / an app-level container | One auth session, one network client, one store |
| Per-window state | Behind `SceneDelegate` / the scene's object graph | Otherwise two iPad windows corrupt each other |
| Sensitive UI at background time | Obscure **before returning** from the background callback | The snapshot is taken after your return |
| App Group database access | Close/unlock before suspension | `0xdead10cc` is a kill, not a warning |
| Measuring launch | MetricKit / Instruments | Prewarming invalidates in-process wall-clock timing |
| Reproducing a suspended-then-killed bug | Device, **debugger detached**, induced memory pressure | The debugger's assertions exempt you from the path you are testing |
| "Save on `applicationWillTerminate`" | **Never** | It does not fire for the common case, and cannot be made to |
