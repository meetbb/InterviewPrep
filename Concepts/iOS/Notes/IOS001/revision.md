# IOS001 — App Lifecycle and State Transitions: Revision

A quick recap, for after you've read [deep-dive.md](./deep-dive.md). If you haven't read that yet, start there — this file is a reminder, not an explanation.

---

## The thing being explained

The card in the app switcher is **a screenshot**. Tapping it either thaws a frozen process that still holds every object you left behind, or starts a brand-new process with nothing in it. The user can't tell which. Neither can you, until you look.

The lifecycle is two things: **what the OS does to your process** (creates, freezes, kills — you get no vote, and most of it happens while you run no code), and **the small set of callbacks you get** for the parts that are predictable. The contract between those two is the concept. Nearly every lifecycle bug is someone assuming a promise that was never made.

## Why it exists

A phone has finite RAM and — the part people miss — **no swap for your app's dirty pages.** There is no overflow. The only way to reclaim memory is to kill a process. So the system must be free to freeze and kill you at any time.

> The deal: **you will be frozen or killed without appeal; in exchange you are warned about the transitions the system can predict, and not about the ones it can't.**

Predictable (home button) → a callback, reliable. Unpredictable (memory pressure) → no callback, because the victim is a frozen process with no CPU scheduled, and scheduling it would defeat the purpose.

**The hotel with far fewer rooms than guests.** In your room (foreground). In the corridor with a porter waiting, a minute to grab things (background). Out for the day, room untouched and free (suspended). Housekeeping cleared it — your key opens an empty room (terminated). **Nobody phones you when the room is cleared.** That is `applicationWillTerminate`, exactly.

Where it breaks, twice: the porter's minute is **seconds**, measured; and you can be checked into a dark room — iOS can start your process with no user and no window at all.

## The five states

```
NOT RUNNING ─launch─► INACTIVE ◄──► ACTIVE          (visible; events / no events)
                          │
                          ▼  user leaves
                     BACKGROUND     running, not visible, short clock ← SAVE HERE
                          │
                          ▼  clock expires
                     SUSPENDED      in memory, ZERO cpu, unobservable
                          │
                          ▼  memory pressure — silent
                     TERMINATED     process gone
```

**Inactive** — visible but not receiving events. Overloaded: banner, app switcher, incoming call, permission alert, the launch handoff. Read it as *"the user can see me but something else has their attention."* Pause here; don't tear down.

**Background** — code still runs, for a few seconds. The only state where "I'm leaving" and "I can still act" overlap, which is why it's the most important box in the diagram.

**Suspended** — frozen. No CPU at all: no timers, no network callbacks, no `Task` progress. And the detail worth knowing: **you cannot observe this state.** `UIApplication.shared.applicationState` has exactly three cases — `.active`, `.inactive`, `.background` — and there couldn't be a fourth, because reading the property requires running code.

## Two delegates, because two lifetimes

**`AppDelegate` is the process.** One per process. Launch, push registration, the dependency graph. `didFinishLaunchingWithOptions` runs **once per process, not once ever** — it runs again after every termination, several times a day on a busy phone.

**`SceneDelegate` is one window.** Zero or more per process. Window setup, that window's focus and visibility, `sceneDidDisconnect`.

**Why the split is unavoidable:** the user closes one of two open iPad windows. Did the app background? No — it's still foreground-active with a window on screen. But *that window* is gone forever. No process-level callback can report that honestly.

**The rule:** process-wide things (auth session, network client, database) behind `AppDelegate`; per-window things (what screen am I on) behind `SceneDelegate`. Put window state in a singleton and two iPad windows show each other's navigation — invisible on iPhone.

**Three dialects, same events:** delegate methods; `NotificationCenter` (`UIApplication.didEnterBackgroundNotification` — usually the better choice for feature code, since it's observable and testable without editing `AppDelegate`); SwiftUI's `@Environment(\.scenePhase)` with three cases. SwiftUI is a facade over the same `UIScene` machinery, not a new model.

## The sequence that matters

```
user swipes to home
  ├─ sceneWillResignActive       lost focus (fires for banners too — pause only)
  ├─ sceneDidEnterBackground     ← THE SAVE POINT. a few seconds of CPU.
  │                                snapshot is taken AFTER this returns
  ▼
SUSPENDED
  ├──► user returns:     WillEnterForeground → DidBecomeActive  (all intact)
  └──► memory pressure:  TERMINATED, silently, no callback
```

From inside the process those two outcomes are **indistinguishable until one happens**, and only one lets you run code. So anything you care about is on disk *before* the suspended box, not after.

## The callback that is a lie

`applicationWillTerminate` **does not fire for the common case**, and it cannot be fixed. To run it, the system would have to schedule the process it has decided to delete, and wait on arbitrary developer code, while the memory shortage that triggered the kill gets worse. The whole point is that memory is needed *now*. A jetsam kill is closer to `SIGKILL` than to a shutdown.

| How it dies | Code runs? |
|---|---|
| Memory pressure while suspended (**the common case**) | **No** — silent |
| User swipes the card away | **No** — it was already suspended |
| Watchdog: too slow to launch/resume/background | No — killed *for* being slow (`0x8badf00d`) |
| Holding a shared-container file lock while suspended | No (`0xdead10cc`) |
| Crash | No |
| Unbalanced background task | Expiration handler, then killed |
| Reboot / OS or app update | Sometimes |
| System terminates a **running** app | **Yes** — `willTerminate`'s actual, rare case |

**Instead:** save in `didEnterBackground` (reliable — it's a predictable transition). **Better: save as you go**, and use the callback as a final flush, so correctness never depends on a callback at all. `willTerminate` is a bonus, never the only copy.

**`0xdead10cc`** is worth knowing by name: suspended while holding a lock on a file in an App Group container kills you, because a frozen process can't release a lock and an extension would block forever. The lesson generalises — "release resources before suspension" is not tidiness, some things held across suspension are fatal.

## What survives what

Two boundaries: **backgrounding** (process lives, memory intact) and **termination** (process replaced, memory gone).

| Where state lives | Backgrounding | Termination |
|---|---|---|
| Property, singleton, in-memory cache | Yes* | **No** |
| `UserDefaults` (small settings; not secrets, not bulk) | Yes | Yes |
| Keychain (tokens, credentials) | Yes | Yes |
| Files / Core Data / SQLite | Yes | Yes |
| `NSUserActivity` restoration (*where the user was*) | Yes | Yes, coarse |
| Your server | Yes | Yes |

\* only because the process happened to live.

> **A suspended process is a cache, not a guarantee** — memory the system is lending you until it has a better use for it.

The pattern behind most "how do I keep working in the background" questions: you usually don't — you hand the work to a system service that isn't subject to your lifecycle. A background `URLSession` upload survives suspension *and* termination because `nsurlsessiond` performs it, not you.

## The clocks

- **Launch** — on the order of 20s before the watchdog, far less before users judge you. Overrun = `0x8badf00d`, which **looks like a crash in your dashboards** but is a performance bug.
- **Backgrounding** — roughly 5s, extendable to tens of seconds with `beginBackgroundTask`. The **expiration handler is not optional**, and an unended task gets you killed. Ask `backgroundTimeRemaining`; don't trust a number from a blog post.
- **Resuming/suspending** — shorter budgets. A blocking disk read in `didBecomeActive` is a stall the user feels.
- **None of the numbers are contractual.** Orders of magnitude. Measure on device.

## Launching into the background

Your process does not only start when the user opens the app: a `content-available` push, a completed background transfer, a `BGTaskScheduler` task, a significant location change. Then `didFinishLaunching` runs with `applicationState == .background`, and no scene may ever become active.

- **Launch code must not assume a UI**, and must be cheap — the system is paying battery with no user to justify it.
- **Protected files may be unreadable** if the device hasn't been unlocked since boot — works on your desk, fails on a locked phone.
- **Since iOS 15 the system may prewarm your app**, so wall-clock time from your own process start is not a trustworthy launch metric. Use MetricKit or Instruments.

## The bugs you will actually have

1. **"It forgot my message."** Memory-only state, jetsam'd while suspended.
2. **"Stale data on return."** A thawed process resumes with hours-old data, and nothing fired while it was frozen. Refresh on `willEnterForeground`.
3. **"Sensitive data in the app switcher."** The snapshot is taken *after* `didEnterBackground` returns — obscure before returning.
4. **"The tutorial keeps reappearing."** `didFinishLaunching` treated as once-ever. Persist a flag; make launch idempotent.
5. **"Both iPad windows show the same screen."** Per-window state in a process-wide singleton.
6. **"Only crashes in the field."** The debugger specifically prevents suspension and jetsam. Stop the debugger, then test.

## Where the tidy diagram lies

- **"Inactive" is several situations** with very different futures, reported through one callback you cannot disambiguate from inside.
- **"Background" is four things** — the grace window, an extended task, a declared background mode, and a background *launch* — which behave nothing alike. "Am I in the background?" is usually too coarse a question.
- **The states aren't a cycle**; the transition you most need to handle (suspended → terminated) has no observable arrow and no code of yours on it.
- **`scenePhase` describes a scene, `applicationState` describes the process.** They usually agree; on iPad they need not.

Still the right *mental* model, because it makes you ask the correct first question: *is my process alive, frozen, or gone — and when did I last get to run code?*

## See it for yourself

1. **Log every callback**, then: background and return; pull down a banner; open the switcher without switching; swipe the app away. Four actions, four sequences.
2. **Start a repeating timer and background the app.** Ticks stop, and on return **there is no backlog**. That's suspension, demonstrated.
3. **Stop the debugger**, background the app, open camera/maps/a game to drive pressure, come back. Splash screen = you were killed — and `willTerminate` did not run.
4. **Read a real crash report** and learn to tell apart `0x8badf00d` (watchdog: a performance bug), a jetsam report (your memory use, not your code), and a genuine exception.

## Quick answers

- **What are the states?** Not running → inactive (visible, no events) → active → background (running, short clock) → suspended (frozen, zero CPU) → terminated.
- **Why does `UIApplication.State` have only three cases?** Because the other two are states in which you can't run the code that would read it.
- **Does `applicationWillTerminate` always run?** No — not for a suspended app that gets killed, which is the common case. It can't be fixed; a cooperative shutdown would defeat the point of the kill.
- **Where is the real save point?** `didEnterBackground` / `sceneDidEnterBackground` — and better still, save as you go and treat that as a flush.
- **Background vs suspended?** Background: not visible, still running, seconds left. Suspended: in memory, zero CPU, invisible to you.
- **Why two delegates?** Two lifetimes. One process, zero-or-more windows. Closing one iPad window is a real event that no process-level callback can report honestly.
- **How often does `didFinishLaunching` run?** Once per process. Several times a day on a busy phone.
- **Can your app launch without the user?** Yes — push, background transfer, scheduled task, location. No UI, tighter leash, protected files possibly unreadable.
- **Why can't you reproduce these bugs in Xcode?** Attached, your app isn't suspended normally and isn't jetsam-killed.
- **First question for any lifecycle bug?** Is my process alive, frozen, or gone — and when did I last get to run code?

---

Full depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md) · Practice: [interview-questions.md](./interview-questions.md)
