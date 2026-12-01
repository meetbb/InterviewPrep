# App Lifecycle and State Transitions — From the Beginning

This file assumes you have shipped iOS apps but have never looked carefully at what the system is doing to your process while the user isn't looking. It builds up from one thing you have definitely seen, and nothing is assumed along the way. Read it top to bottom; each part needs the one before it.

---

# Part 1 — The problem

## 1.1 Start with something you have already seen

You are typing a long message in your app. A call comes in. You take the call, it runs ten minutes, you hang up, and you tap your app's card in the app switcher.

Sometimes the message is still there, cursor where you left it.

Sometimes you get the splash screen and an empty text field.

Same app, same phone, same user action — two completely different outcomes, and nothing on screen told you which one you were about to get. Users read the second one as "the app crashed." It didn't crash. Nothing went wrong. What happened is the subject of this entire document.

## 1.2 The app switcher is lying to you

Here is the fact that reframes everything:

> **The card you see in the app switcher is a screenshot.** It is not your app, and it tells you nothing about whether your app's process still exists.

When you tap that card, one of two very different things happens:

- **Your process is still in memory, frozen.** iOS unfreezes it. Your objects, your view controllers, your half-typed string — all still there, exactly as they were. This takes almost no time, which is why resuming usually feels instant.
- **Your process is gone.** iOS creates a brand-new one. New memory, new objects, `didFinishLaunchingWithOptions` runs again from scratch. Your half-typed string was in RAM, and that RAM was handed to some other app while you were on the call.

The screenshot looks identical in both cases. That's deliberate — it's what makes iOS feel like every app is always running. It is also why lifecycle bugs are so hard to find: the failing path is the one where *something invisible happened to you while your code wasn't executing*.

## 1.3 So what is "the lifecycle"?

Two separate things, which is the first real distinction to get straight:

1. **What the operating system does to your process** — creates it, freezes it, kills it. You get no vote. Most of it happens while you are running no code at all.
2. **The small set of callbacks the system gives you** so you can prepare for the parts that are predictable — `didFinishLaunching`, `didEnterBackground`, `sceneDidBecomeActive`, and friends.

The lifecycle is the **contract between those two things**: what the system promises to tell you, and — much more importantly — what it does *not* promise to tell you.

Almost every real lifecycle bug is someone assuming a promise that was never made.

## 1.4 Why this is worth your time

**Because the data-loss bugs live here.** The lost message, the lost cart, the lost form. There is no crash to point at and no stack trace to read — just a user saying "it forgot what I was doing." You can only find these by reasoning about process state.

**Because it is where "works on my machine" is at its worst.** With Xcode attached, your app is treated specially: it isn't suspended the way it would be, and the memory-pressure killer leaves it alone. The bugs in this document largely *cannot* reproduce on the cable. If you don't understand the states, you have no way to even guess what to try.

**Because it is the question interviewers use to separate levels.** "Walk me through the app lifecycle" invites a recited list of callbacks, which is what a mid-level answer sounds like. A senior answer is about guarantees: which callbacks fire, when they don't, and what you do about the gap. Part 6 is that answer.

**Because it is the spine of several other topics.** Background execution ([IOS011](../IOS011/revision.md)), multi-window scenes ([IOS003](../IOS003/revision.md)), launch-time optimisation ([IOS036](../IOS036/revision.md)) and jetsam ([IOS018](../IOS018/revision.md)) are all "what happens at one particular edge of this picture." Learn the picture first and they all have somewhere to live.

---

# Part 2 — Why the lifecycle exists at all

Before learning the states, it's worth understanding why iOS works this way, because every rule that follows is a consequence of one constraint.

## 2.1 The constraint

A phone has a few gigabytes of RAM, a battery, and a user who expects a dozen apps to be "open" at once and to switch between them instantly.

And — this is the part people miss — **iOS has no swap for your app's dirty memory.** On a desktop, when RAM runs short, the OS writes pages out to disk and carries on. iOS does not do that for an app's modified in-memory data. There is no overflow. When memory runs out, the only lever is: **take memory away from a process by killing it.**

So the system has to be allowed to do two things, at any time, without your permission:

- **Freeze** a process it doesn't currently need, so it costs CPU and battery but not attention.
- **Kill** a frozen process when something more important needs its RAM.

## 2.2 The deal

Those powers are non-negotiable, so iOS offers a trade instead:

> **The system will freeze or kill you without appeal. In exchange, it tells you in advance about the transitions it can predict — and tells you nothing about the ones it can't.**

Both halves matter.

**The predictable transitions get callbacks.** The user pressing the home button is predictable — the system knows before you do, and hands you a few seconds to tidy up. So `applicationDidEnterBackground` exists and is reliable.

**The unpredictable ones can't.** When memory pressure forces a kill, the victim is a frozen process with **no CPU time scheduled**. There is no moment in which it could run a callback, because running a callback means scheduling the thing you are trying to delete. This isn't an API oversight — it's arithmetic.

That single asymmetry is the most important idea in this document, and Part 6 is devoted to it.

## 2.3 A hotel with far fewer rooms than guests

The hotel has a hundred rooms and has promised beds to a thousand people, on the reasonable bet that most of them are out at any moment.

- **In your room** — you're there, using it. (Foreground.)
- **Standing in the corridor with the door open** — you're on your way out; a porter is pointedly waiting. You have a minute to grab what matters. (Background.)
- **Out for the day** — the room is untouched, exactly as you left it, and costs you nothing. You can walk back in and continue. (Suspended.)
- **Housekeeping cleared the room** — the hotel needed it for someone else. Your key still works. It opens a *clean, empty* room. (Terminated.)

The useful part of the analogy: **nobody phones you when housekeeping clears the room.** You find out by walking in. That's exactly `applicationWillTerminate` — there is no call, and there cannot be, because the whole point was that you weren't there.

Where the analogy breaks, and it matters twice:

- **The porter's minute is real and short.** Not "a while" — a handful of seconds, measured, after which you are frozen mid-sentence. Part 8 is about those clocks.
- **You can be put in a room with the lights off.** iOS can create your process and run your launch code with no window and no user present at all — for a push, a background transfer, a scheduled task. The guest analogy has no equivalent of being checked in while asleep. That's Part 9.

---

# Part 3 — The five states

Now the states themselves. For each one the only questions that matter are: **can my code run?**, **what does the user see?**, and **what can happen to me next?**

```
   ┌──────────────┐
   │ NOT RUNNING  │  no process exists
   └──────┬───────┘
          │ launch (tap, push, background task, boot)
          ▼
   ┌──────────────┐
   │  INACTIVE    │  running, visible, NOT receiving events
   └──┬────────▲──┘
      │        │
      ▼        │
   ┌──────────────┐
   │   ACTIVE     │  running, visible, receiving events  ← normal use
   └──────────────┘
          │ user leaves / locks the screen
          ▼
   ┌──────────────┐
   │  BACKGROUND  │  running, not visible, on a short clock
   └──────┬───────┘
          │ clock expires
          ▼
   ┌──────────────┐
   │  SUSPENDED   │  in memory, frozen, ZERO cpu  ← you cannot observe this
   └──────┬───────┘
          │ memory pressure — silent, no callback
          ▼
   ┌──────────────┐
   │ TERMINATED   │  process gone; memory handed to someone else
   └──────────────┘
```

**Not running.** No process. Either never launched since boot, or killed and not yet relaunched. Nothing of yours exists except what you wrote to disk.

**Inactive.** Your code runs, your UI is on screen, but you are **not being given touch events**. It's a transitional state, and it is overloaded — all of these produce it: a notification banner pulled down, the app switcher opened, an incoming call, the control centre, a system permission alert, the moment during launch before you become active. The useful reading of "inactive" is *"the user can see me but something else has their attention."* Pause a game here; don't tear anything down.

**Active.** The normal state. Code runs, events arrive, you own the screen.

**Background.** Your UI is off screen and your code is **still running** — for a few seconds. This is the one state where "I'm leaving" and "I can still do something about it" overlap, which is why it is the most important state in the whole diagram. Everything you need to save, you save here.

**Suspended.** Frozen. Your process is intact in RAM — every object, every pointer — and gets **no CPU whatsoever**. Not "a little". None. Your timers don't fire, your network callbacks don't arrive, your `Task`s don't advance.

Here is a detail worth sitting with, because it's the kind of thing a good interviewer digs for:

> **You cannot observe the suspended state from inside your app.** `UIApplication.shared.applicationState` has exactly three values — `.active`, `.inactive`, `.background`. There is no `.suspended`, and there couldn't be: reading the property requires running code, and running code is the one thing a suspended process does not do.

Suspended is a state you can only ever infer, after the fact, from the fact that time passed and you weren't told about it.

**Terminated.** The process is gone. How you got here determines whether you heard about it — and usually you didn't. That's Part 6.

---

# Part 4 — Two delegates, because there are two lifetimes

Every iOS app has an `AppDelegate`. Since iOS 13 most also have a `SceneDelegate`, and the usual reaction is that Apple duplicated something for no reason.

It isn't duplication. **There are two different things with two different lifetimes, and each needs its own callbacks.**

## 4.1 The thing that is counted once

Your app is **one process**. One address space, one copy of your singletons, one `UIApplication`. It is created once at launch and destroyed once at termination.

`AppDelegate` speaks for the **process**:

- `application(_:didFinishLaunchingWithOptions:)` — the process now exists
- push-notification registration and delivery
- `applicationDidEnterBackground` / `WillEnterForeground` (process-wide, still delivered in the scene world)
- the dependency graph, crash reporting, analytics bootstrap

**It is created once per process.** Not once per install, not once ever.

## 4.2 The thing that is counted zero-or-more times

A **scene** is one instance of your UI — in practice, one window. On iPhone there is almost always exactly one. On iPadOS a user can open two windows of your app side by side, and then you have **one process hosting two scenes**: two window objects, two navigation stacks, two view-model graphs, sharing one set of singletons.

`SceneDelegate` speaks for **one window**:

- `scene(_:willConnectTo:options:)` — this window now exists; build its UI
- `sceneDidBecomeActive` / `sceneWillResignActive` — this window's focus
- `sceneDidEnterBackground` / `sceneWillEnterForeground` — this window's visibility
- `sceneDidDisconnect` — this window is being thrown away

## 4.3 Why the split is unavoidable

Ask one question: **the user closes one of two open iPad windows. Did the app go to the background?**

No. The process is still foreground-active, with a window on screen. But *that window* is gone forever.

There is no honest way to report that with process-level callbacks only. `applicationDidEnterBackground` would be a lie (the app is in the foreground); saying nothing would lose the save point for everything that window owned. The event is real and it is scoped to a window, so it needs a window-scoped callback. Hence `sceneDidDisconnect`.

```
┌──── one PROCESS ─────────────────────────────────────┐
│  AppDelegate ×1    singletons, auth session, network │
│                                                      │
│  ┌── Scene A ──────────┐  ┌── Scene B ─────────────┐ │
│  │ SceneDelegate       │  │ SceneDelegate          │ │
│  │ UIWindow            │  │ UIWindow               │ │
│  │ nav stack, VMs      │  │ nav stack, VMs         │ │
│  └─────────────────────┘  └────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

**The rule that follows:** process-wide things (one auth session, one network client, one database) belong behind `AppDelegate`. Per-window things (what screen am I on, what is this window editing) belong behind `SceneDelegate`. Put window state in a singleton and your two iPad windows will show each other's navigation — a bug that is invisible on iPhone and obvious the moment someone opens a second window.

## 4.4 The three dialects of the same events

You will meet three spellings. They are the same events.

**Delegate methods** — what we've been discussing.

**Notifications** — the same transitions, broadcast, so any object can observe without going through the delegate:

```swift
NotificationCenter.default.addObserver(
    self, selector: #selector(wentToBackground),
    name: UIApplication.didEnterBackgroundNotification, object: nil)
```

This is almost always the better choice for feature code. Your analytics session tracker should not require an edit to `AppDelegate`; keeping lifecycle-reactive logic in its own observable object also makes it testable, which a delegate method never is.

**SwiftUI's `scenePhase`** — the same thing, as state:

```swift
struct MyApp: App {
    @Environment(\.scenePhase) private var scenePhase
    var body: some Scene {
        WindowGroup { ContentView() }
            .onChange(of: scenePhase) { _, phase in
                switch phase {
                case .active:   resumeWork()
                case .inactive: pauseWork()
                case .background: saveEverything()
                @unknown default: break
                }
            }
    }
}
```

Three cases, matching the three observable states. SwiftUI is not a new lifecycle model — it's a declarative facade over the same `UIScene` machinery, which is also why `@UIApplicationDelegateAdaptor` exists for the process-level things (push registration, chiefly) that have no SwiftUI equivalent.

---

# Part 5 — Four journeys, callback by callback

The states and the delegates become concrete once you trace actual sequences. Here are the four that cover nearly everything.

## 5.1 Cold launch to usable screen

The process does not exist; the user taps the icon.

```
 1. SpringBoard asks the system to start your app
 2. the kernel creates a process; dyld links your frameworks
 3. main() → UIApplicationMain
 4. UIApplication + AppDelegate created
 5. application(_:didFinishLaunchingWithOptions:)      ← once per PROCESS
 6. UIScene created
 7. scene(_:willConnectTo:options:)                    ← build this window
 8. sceneWillEnterForeground
 9. first layout + first frame rendered
10. sceneDidBecomeActive   / applicationDidBecomeActive
```

Two things to carry away.

**Step 5 is once per process, not once ever.** It will run again after every termination, which for a normal app on a busy phone is several times a day. If your "first run" logic lives here without a persisted flag, it is not first-run logic.

**Steps 5–9 are on the clock.** Everything you do here delays the first frame, and the system has a launch watchdog standing behind it. Part 8.

## 5.2 The user leaves, and keeps leaving

The sequence that matters more than any other:

```
user swipes up to the home screen
   │
   ├─ sceneWillResignActive  / applicationWillResignActive   (lost focus)
   ├─ sceneDidEnterBackground / applicationDidEnterBackground ← THE SAVE POINT
   │     • a few seconds of CPU
   │     • system takes the app-switcher snapshot after this returns
   │
   ├─ (clock expires)
   ▼
SUSPENDED — no code runs; nothing is delivered to you
   │
   ├────────────► user returns:  sceneWillEnterForeground → DidBecomeActive
   │                             (same process; everything intact)
   │
   └────────────► memory pressure: TERMINATED, silently, no callback
```

The branch at the bottom is the whole game. From inside your process, **those two outcomes are indistinguishable until one of them happens** — and only one of them lets you run code. Which is why anything you care about has to be on disk *before* you enter the suspended box, not after.

## 5.3 The interruptions that are not backgrounding

A phone call arrives. A notification banner slides down. The user drags the control centre.

```
sceneWillResignActive      ← INACTIVE: visible, not receiving events
     ... user dismisses ...
sceneDidBecomeActive       ← back, never left the foreground
```

No background, no suspension, nothing destroyed. The common bug is the mirror image of the last section's bug: tearing down real state in `willResignActive`, then having to rebuild it because the user merely glanced at a banner. `willResignActive` is for *pausing* — a game, a video, a camera session. `didEnterBackground` is for *saving*.

Note the ordering, though: **every trip to the background passes through inactive first.** `willResignActive` fires on both paths, so code there must be safe for the glance-at-a-banner case.

## 5.4 Killed and relaunched

The user comes back hours later. The process is gone.

```
1. a NEW process (new PID, new memory, new singletons)
2. didFinishLaunchingWithOptions                   ← again
3. scene(_:willConnectTo:options:)
      • session.stateRestorationActivity may carry what this window was doing
4. you restore from disk, or start from scratch
```

The user's mental model is "I'm returning to where I was." Your reality is "a program just started." The distance between those two is the work: reload persisted state, re-validate the auth session, and put the user back on the screen they left.

Worth knowing: `UISceneSession` — the system's *record* of a window — outlives your process. iOS remembers that this app had two windows and what each was doing, and offers you `stateRestorationActivity` on reconnect. The window object is gone; the system's note about it isn't.

---

# Part 6 — The callback that is a lie

If you take one thing from this document, take this part.

## 6.1 The claim

`applicationWillTerminate` looks like exactly what you want: the system is about to kill me, let me save. Many codebases put their save logic there.

> **It does not fire for the common case.** The overwhelming majority of real terminations happen to a *suspended* process, and a suspended process cannot run callbacks.

## 6.2 Why it cannot be fixed

Not an oversight, not something Apple could patch. Look at the mechanism.

Your app is suspended: zero CPU, by design. Memory pressure rises; the system decides your RAM is the best RAM to reclaim. To run `applicationWillTerminate`, it would have to:

1. schedule the process it has decided to delete,
2. wait an unbounded time for arbitrary developer code to finish,
3. while the memory shortage that caused all this gets worse,
4. with a foreground app possibly stalling for want of memory.

The entire reason for killing you is that memory is needed *now*. A cooperative shutdown path would make the mechanism unable to do its job. So there isn't one. A memory-pressure kill is closer to `SIGKILL` than to a shutdown — the process is removed, and the first your code hears about it is `didFinishLaunchingWithOptions` running again.

## 6.3 How processes actually die

| How it dies | Does your code get to run? | Notes |
|---|---|---|
| **Memory pressure (jetsam)** while suspended | **No** | The common case by far. Silent. → [IOS018](../IOS018/revision.md) |
| **User swipes the card away** in the app switcher | **No** (normally) | The app was already suspended. Also tells iOS not to relaunch it for background work |
| **Watchdog timeout** (too slow to launch, resume or background) | No — you are killed *for* being slow | `0x8badf00d` in the crash report |
| **Holding a shared-container file lock while suspended** | No | `0xdead10cc` — a real, specific, findable bug. See §6.5 |
| **Crash** (uncaught exception, bad access, `fatalError`) | No | Crash handlers only, nothing lifecycle-level |
| **Unbalanced background task** | Expiration handler, then killed | You asked for time and didn't call `endBackgroundTask` |
| **Device reboot / OS update / app update** | Sometimes `willTerminate` | Here it may genuinely fire |
| **System terminates a *running* app** for other reasons | **Yes** — this is `willTerminate`'s actual case | Rare in practice |

Read the "no" column. `applicationWillTerminate` isn't useless, it's **narrow**: it covers terminations of a process that is still running, which is the rarest kind.

## 6.4 What to do instead

**Save in `didEnterBackground` / `sceneDidEnterBackground`.** That callback *is* reliable — it's a predictable transition, so the system can afford to tell you. It is the last moment you are guaranteed any CPU at all. Treat it as the real save point.

**Better: save as you go.** The background callback is a few seconds long and shared with everything else that wants to tidy up. If a user can spend twenty minutes composing something, don't stake all of it on one callback — write the draft periodically, and use the background callback as a final flush. The strongest version of this design never needs a lifecycle callback to be correct; the callback is an optimisation.

**And treat `willTerminate` as a bonus.** Fine for a nice-to-have. Never the only copy of anything.

## 6.5 `0xdead10cc`, because it shows the principle

A termination reason worth knowing by name. If your app is suspended while holding a lock on a file in a **shared container** (an App Group directory — typically an SQLite or Core Data store shared with a widget or an extension, see [IOS006](../IOS006/revision.md)), iOS kills you with `0xdead10cc` ("deadlock").

The reasoning is sound: a frozen process cannot release a lock, and an extension that needs that file would block forever. So the holder is removed.

What it teaches, beyond itself: **"release resources before suspension" is not tidiness advice.** Certain things held across suspension are fatal, because the rest of the system has to keep working while you are frozen. The same logic covers open file handles, and connections something else is waiting on.

---

# Part 7 — What survives what

Lifecycle work is mostly one question: *this piece of state — what must it survive?*

Two boundaries, in increasing order of brutality: **backgrounding** (your process lives; memory intact) and **termination** (your process is replaced; memory gone).

| Where state lives | Survives backgrounding | Survives termination | Use it for |
|---|---|---|---|
| A property, a singleton, an in-memory cache | Yes* | **No** | Things that are cheap to lose or recompute |
| `UserDefaults` | Yes | Yes | Small settings and flags. Not secrets, not bulk data |
| Keychain | Yes | Yes | Tokens, credentials, anything secret |
| Files / Core Data / SQLite | Yes | Yes | Drafts, structured data, caches that matter |
| `NSUserActivity` / scene state restoration | Yes | Yes (coarse) | *Where the user was* — screen, selection, scroll |
| Your server | Yes | Yes | Anything that must survive the device |

\* Only because the process happened to live. Which brings us to the principle:

> **A suspended process is a cache, not a guarantee.** It is memory the system is lending you until it has a better use for it.

Design from that sentence and the decisions stop being judgement calls:

| State | Where it goes | Why |
|---|---|---|
| Half-typed message | File or Core Data, written as the user types | Losing it is the bug users report most |
| Auth token | Keychain | Must survive termination; must not be readable at rest |
| "Which tab was I on" | `NSUserActivity` restoration | Nice to have, cheap, not worth a database |
| Shopping cart | Local store, ideally server-synced | Must survive death *and* a device change |
| Decoded image cache | Memory, and let it go | Expensive to hold, cheap to rebuild — exactly what a cache is for |
| In-flight upload | Background `URLSession` | Survives suspension *and* termination because the system performs it, not you → [IOS011](../IOS011/revision.md) |

That last row is the pattern behind most "how do I keep working in the background" questions. You usually don't. You hand the work to a system service that is not subject to your lifecycle at all.

---

# Part 8 — The clocks you are running against

Lifecycle callbacks are not ordinary methods. Several are timed, and overrunning gets you killed rather than merely criticised.

**Launch.** From process start to a usable first frame you have on the order of twenty seconds, and in practice far less before users judge you. Exceed the system's budget and you are terminated with `0x8badf00d` — a termination that, crucially, **looks exactly like a crash in your dashboards** while being a performance problem. Heavy synchronous work in `didFinishLaunchingWithOptions` is the usual cause. → [IOS036](../IOS036/revision.md)

**Backgrounding.** Roughly five seconds after `didEnterBackground` before you are suspended. Need more, for a genuine short task:

```swift
func sceneDidEnterBackground(_ scene: UIScene) {
    var id: UIBackgroundTaskIdentifier = .invalid
    id = UIApplication.shared.beginBackgroundTask(withName: "flush-draft") {
        // Expiration handler: time is up. Clean up NOW or be killed.
        DraftStore.shared.abortFlush()
        UIApplication.shared.endBackgroundTask(id)
        id = .invalid
    }

    DraftStore.shared.flushPendingDraft {
        UIApplication.shared.endBackgroundTask(id)   // must be called
        id = .invalid
    }
}
```

Three things about that code. It buys tens of seconds, not minutes — ask `UIApplication.shared.backgroundTimeRemaining` rather than trusting a number from a blog post. **The expiration handler is not optional**; failing to end the task gets the process killed. And this is for *finishing* something in flight, not for doing work in the background — that's a different mechanism entirely ([IOS011](../IOS011/revision.md)).

**Resuming and suspending** have their own, shorter budgets. A blocking disk read in `sceneDidBecomeActive` is a stall the user feels immediately and a watchdog risk at the extreme.

**The numbers are not contractual.** Apple doesn't publish them, and they vary by device, OS version and system load. Treat them as orders of magnitude, design so that going over degrades gracefully, and measure on a real device rather than asserting.

---

# Part 9 — Launching into the background

One assumption worth killing explicitly, because a lot of code is quietly built on it: that your process starts when the user opens your app.

It doesn't have to. iOS can create your process with **no user present and no window on screen**:

- a push with `content-available` arrives
- a background `URLSession` transfer completes or fails
- a `BGTaskScheduler` task the system decided to run now
- a significant location change, a Bluetooth event, a geofence

In all of these, `didFinishLaunchingWithOptions` runs normally — and `UIApplication.shared.applicationState` is `.background`. No scene may ever become active. You do your small piece of work and get suspended again.

Consequences that bite real codebases:

**Launch code must not assume a UI.** Anything in `didFinishLaunching` that presents something, touches a window, or assumes a user will see it is wrong on this path. Check the state if you must branch:

```swift
if UIApplication.shared.applicationState == .background {
    // No UI, no user. Minimal work only.
}
```

**Launch code must be cheap.** The same function now runs on a path where the system is paying battery for it, with a tighter leash and no user to justify the cost.

**Protected files may be unreadable.** If the device has not been unlocked since boot, files stored with the stronger data-protection classes are **not readable**, and you have launched into exactly that situation. A background launch that reads a protected database can fail on a locked device and work perfectly on your desk. `applicationProtectedDataDidBecomeAvailable` exists for precisely this.

**And `didFinishLaunching` may even run before the tap.** Since iOS 15 the system may *prewarm* your app — starting the process and doing some of the launch work ahead of a predicted launch. The practical consequence is that **wall-clock time measured from your own process start is not a trustworthy launch metric**; use MetricKit or Instruments rather than a timestamp in `didFinishLaunching`. (Exactly how far prewarming proceeds is an implementation detail that has changed between releases — know that it exists; don't build on its specifics.)

---

# Part 10 — The bugs you will actually have

Six failures, each a direct consequence of something above.

**1. "The app forgot my message."** State lived only in memory; the process was jetsam'd while suspended. → Persist as you go; flush in `didEnterBackground`. Never rely on `willTerminate`.

**2. "It shows stale data when I come back."** A frozen process resumes with whatever it had hours ago — and no network callback fired while it was suspended, because nothing fired at all. → Refresh on `willEnterForeground`/`didBecomeActive`. "The process is still alive" is not "the data is still current."

**3. "Sensitive information appears in the app switcher."** The system snapshots your UI **after `didEnterBackground` returns**, and that image is stored. → Obscure sensitive views before returning from that callback (an overlay, a blurred placeholder, `isSecureTextEntry` where it applies). A banking or health app that skips this has a real finding, not a cosmetic one.

**4. "Our first-run tutorial shows up repeatedly."** `didFinishLaunchingWithOptions` was treated as once-ever. It is **once per process**. → Persist a flag. Make launch code idempotent as a habit.

**5. "Both iPad windows show the same screen."** Per-window state was put in a process-wide singleton. → Scope per-window state to the scene. → [IOS003](../IOS003/revision.md)

**6. "Only crashes in the field, never on my machine."** You cannot reproduce the suspended-then-killed path with the debugger attached, because that configuration specifically prevents it. → Build and run, **stop the debugger**, then exercise the app from the switcher and force memory pressure. Read the device console and crash reports rather than trusting the cable.

---

# Part 11 — See it for yourself

Nothing here should be taken on trust. Four experiments, in increasing order of effort.

**1. Print the whole lifecycle.** Log every callback in `AppDelegate` and `SceneDelegate`, then: background the app and return; pull down a notification banner; open the app switcher without switching; double-tap home and swipe your app away. Four different user actions, four different sequences. Watching them in a console beats reading any diagram, including mine.

**2. Prove you cannot observe suspension.** Start a repeating timer that logs each tick, then background the app and watch the log. The ticks stop — and when you return, **there is no backlog**. Time passed and nothing of yours ran. That's suspension, demonstrated.

**3. Force a termination.** Run from Xcode, then **stop the debugger** and keep the app on the device. Background it and open several heavy apps (camera, maps, a game) to drive memory pressure. Return to your app: if you get your splash screen, you were killed. Now check: did `applicationWillTerminate` run? It did not — that's the central claim of Part 6, verified on your own device.

**4. Read a real crash report.** Open Xcode's Organizer, or Settings → Privacy & Security → Analytics Data on the device, and look for your app. Learn to spot the three different things in there: `0x8badf00d` (watchdog — a *performance* bug reported as a crash), a jetsam report with a memory footprint (not your code's fault, your memory use's fault), and an actual exception. Telling those apart is most of lifecycle debugging in practice.

---

# Part 12 — Where the tidy diagram lies

You hold the model now, so it's safe to complicate it. Part 3's diagram is a useful simplification. Four places it isn't literally true.

**"Inactive" is not one thing.** A notification banner, the app switcher, an incoming call, a permission alert and the launch handoff all produce the same state through the same callback — with very different likely futures. Opening the switcher usually means you're about to be backgrounded; dismissing a banner means nothing at all. One callback, several meanings, and you cannot tell them apart from inside.

**"Background" is not one thing either.** The few-second grace window, a `beginBackgroundTask` extension, an app with a declared background mode (audio, location), and a process that was *launched* into the background are all "background" and behave nothing alike. "Is my app in the background?" is almost always too coarse a question to be useful. → [IOS011](../IOS011/revision.md)

**The states are not a cycle.** They're a graph with a sink. `Not running → terminated → not running` is the common loop, and the transition you most need to handle — suspended to terminated — has no arrow you can observe and no code of yours on it.

**`scenePhase` and `applicationState` are not quite the same thing.** Both have three cases and they usually agree, but one describes a *scene* and the other describes the *process*. On iPad with two windows, that difference is real: a scene can be in the background while the app is not.

So why learn the five-state model, given all that?

Because it's the right **mental** model. The question it makes you ask — *is my process alive, frozen, or gone, and when did I last get to run code?* — is the correct first question for essentially every lifecycle bug. A model being a simplification is not the same as being wrong. Just know which parts are the simplification, so you're not surprised when "background" turns out to mean four different things.

---

# Part 13 — What to take away

In the order you'd explain it to someone else:

**The app switcher card is a screenshot.** Tapping it either thaws a frozen process or starts a brand-new one, and the user cannot tell which. Neither can you, until you look.

**The lifecycle exists because iOS has finite RAM and no swap for your dirty pages.** The only way to reclaim memory is to kill a process, so the system reserves the right to freeze and kill you at will. In exchange it warns you about the transitions it can predict — and only those.

**Five states.** Not running → inactive (visible, no events) → active (normal) → background (running, short clock, **the save point**) → suspended (in memory, zero CPU, **unobservable from inside**) → terminated. `UIApplication.State` has three cases because the other two are states in which you cannot run the code that would read it.

**Two delegates, because two lifetimes.** `AppDelegate` is the process — one per process, holds process-wide concerns, and `didFinishLaunching` runs **once per process, not once ever**. `SceneDelegate` is one window — zero or more per process, holds per-window state. Closing one iPad window proves the split is necessary: the app didn't background, but that window is gone.

**`applicationWillTerminate` does not fire for the common case**, and it cannot be fixed. Killing a suspended process is how memory gets reclaimed; scheduling it to run shutdown code would defeat the purpose. The reliable save point is `didEnterBackground`, and the robust design saves as it goes and treats the callback as a flush.

**Classify every piece of state by what it must survive.** Memory survives backgrounding only; disk and Keychain survive termination; `NSUserActivity` carries *where the user was*; the server survives the device. A suspended process is a cache, not a guarantee.

**Callbacks are timed.** Launch, backgrounding, resuming and suspending all have budgets, and overrunning is a termination (`0x8badf00d`), not a warning. The numbers aren't contractual — measure.

**Your process can start with no user present** — a push, a completed transfer, a scheduled task — in which case launch code runs with no UI, on a tighter leash, possibly with protected files unreadable because the device was never unlocked.

## What to do next

**Do experiments 1 and 3 in Part 11.** Especially 3: watching your own app get killed without `willTerminate` firing, on your own device, converts this from something you read into something you know.

**Then audit one real app.** List every piece of state the user would be annoyed to lose, and for each one write down where it lives and which boundary it survives. The rows where the answer is "memory" and the user *would* be annoyed are your bug list.

**Natural next concepts:** [IOS002 — UIViewController Lifecycle](../IOS002/revision.md) (the same "who calls me and when" question one level down, inside a single screen), [IOS003 — Scene Lifecycle and Multi Window](../IOS003/revision.md) (Part 4, in full), and [IOS011 — Background Execution](../IOS011/revision.md) (what you can actually do once backgrounded).

**Don't read `advanced-reference.md` yet.** It covers which system daemons actually drive all of this, how a lifecycle event physically crosses into your process, the assertion model that decides whether you may live, and which parts of all this are contractual versus merely true today. It's for week three or four, once the material above feels obvious. `interview-questions.md` is pitched at the level this file leaves you — go there once Parts 6 and 7 feel like your own opinions rather than things you were told.
