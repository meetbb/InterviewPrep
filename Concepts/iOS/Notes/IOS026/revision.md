# IOS026 — Actors, Sendable and Data Race Safety: Revision

A quick recap, for after you've read [deep-dive.md](./deep-dive.md). If you haven't read that yet, start there — this file is a reminder, not an explanation.

Prerequisite: [IOS025](../IOS025/revision.md) (async/await, suspension, structured concurrency).

Practice programs: `Practice/swift-concurrency-programs.csv` → `SWC041`, `SWC061`, `SWC083`, plus `SWC062` revisited.

---

## The problem, in four sentences

`value += 1` is not one operation. It is **load, add, store** — and two threads can both load the same `7`, both store `8`, and silently lose an increment.

A **data race** is three things together: shared mutable state, concurrent access, and at least one writer. Remove any one of the three and it is gone.

It is worth special language support because it is non-deterministic (one run in ten thousand on your Mac, Tuesdays on a user's phone), silent where it happens and misattributed where it surfaces, and genuinely **undefined behaviour** for compound types — two writers into a `Dictionary` can corrupt the buffer and crash later inside `malloc` or ARC.

You cannot test that away. Hence: make it a compile error.

## Why locks weren't enough

`NSLock` and a serial `DispatchQueue` both work, and both rest entirely on your discipline: forget to lock one getter and the class is racy again, forget to unlock and everyone hangs, take two locks in two orders and you deadlock.

The defect they share:

> **The compiler does not know what the lock protects.** Nothing in the type system records "`value` may only be touched while `lock` is held". That mapping lives in the author's head, and the author left.

So lock-based code is correct the day it is written and **decays** — each individually reasonable change (a new method, a convenience getter "just to read") compiles silently and leaves you racy.

A serial queue also costs you synchronous reads: `current()` can't return an `Int`, it needs a completion handler. Your *getters* become asynchronous.

## Actors

```swift
actor Counter {
    private var value = 0
    func increment() { value += 1 }   // no lock, no queue, no discipline
}
```

A reference type where (1) mutable state is **isolated** — only code running on the actor may touch it, (2) one piece of work runs at a time, (3) the **compiler enforces both**.

First approximation: *a class with its own serial queue, where the compiler knows about the queue.* (Reentrancy is where that approximation breaks.)

**The mailbox.** A specialist behind a slot in the wall. You can't walk in and rearrange their files — you post a card and they handle one at a time. Nobody else touches the files (isolation); requests don't overlap (serial execution); you post and get on with your day rather than standing in the corridor (`await`, not blocking). And what you write on the card **leaves your hands** — that's `Sendable`.

## The call rules

| | `await`? |
|---|---|
| Calling in from outside | **Yes** — you may have to queue in the mailbox |
| Calling from inside the actor | **No** — you're already the specialist; ordinary sync call, no cost |
| Reading a property from outside | **Yes** |
| Writing a property from outside | **Never allowed**, even with `await` |

External writes are banned because `balance -= 10` from outside is a read-modify-write split across the boundary, with the actor free to run something else in the gap. Mutation happens inside, in one piece.

**`await` on an actor means *may wait*, never *slow*.** Idle actor → proceeds almost immediately.

**The design consequence:** actors push you toward coarse, intention-revealing methods (`withdraw(100)`) instead of fine-grained property access. That's not a syntactic tax — it's the correct design, now mandatory rather than tasteful.

**`nonisolated`** opts a member out: callable synchronously from anywhere, in exchange for touching no isolated mutable state (compiler-checked). For pure computations, `let`s, and `Hashable`/`Equatable` conformances.

## `@MainActor`

A **global actor** — one per process, executor is the main thread. The UI is shared mutable state accessed from everywhere, so Swift models it as an actor.

```swift
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published var name = ""
    func load(id: String) async {
        let user = try? await api.fetchUser(id)   // suspends
        name = user?.name ?? ""                    // guaranteed back on main
    }
}
```

Note what's missing: `DispatchQueue.main.async`. Annotate the **type**, not individual methods. `UIView`, `UIViewController`, SwiftUI's `body` and `@StateObject` are already `@MainActor`.

`MainActor.run { }` is the explicit hop — fine once at a legacy boundary, a smell several times in one method (the method's isolation is wrong).

**The trap everyone hits:**

```swift
@MainActor final class VM {
    var items: [Item] = []
    func f() {
        Task { items = await load() }        // fine — same actor
        Task.detached { self.items = [] }    // ERROR — no isolation inherited
    }
}
```

> `Task { }` does **not** get you off the main actor, and `Task.detached` is not how you get off it either. Isolation comes from **where a function is declared**, not how you launched the caller. Call something isolated elsewhere, or `nonisolated`. Detached throws away priority, task-locals and cancellation to achieve what correct isolation gives free.

## Reentrancy — the limit of what actors protect

| | Can an actor stop it? |
|---|---|
| **Data race** — two threads, same memory, one writing | **Yes, provably** |
| **Race condition** — correctness depends on timing | **No** |

> **Actors guarantee your state is never corrupted. They do not guarantee your logic is correct.**

The mechanism: **at an `await` inside an actor method, the actor is released and may start another call.** Otherwise an actor doing I/O would be a lock held across a network round trip — and would deadlock if the awaited work needed the same actor. Reentrancy is a deliberate trade of simplicity for throughput and deadlock-freedom.

So the guarantee is not "one call at a time" but:

> **One call at a time *between suspension points*.** Every `await` inside an actor is a place where the state you read may change.

**Shape 1 — check, await, act (the duplicate download):**

```swift
if let hit = cache[url] { return hit }     // ① decide
let image = try await download(url)         // ② SUSPEND — actor released
cache[url] = image                          // ③ act
```

No data race. Still wrong: ten callers → ten downloads. The fridge — you check, no milk, you walk to the shop; your flatmate checks, still no milk *because you haven't come back*, so they go too. The fridge recorded **results**, never **intentions**.

**The fix — record the intention before suspending.** Cache the in-flight `Task`, not just the finished value; the second caller `await`s the first's task. The check-and-claim has no `await` between its halves, so it's atomic. And clear the entry on failure or one blip poisons the URL forever.

**Shape 2 — stale write after resuming:** two pull-to-refreshes, the slow one lands last and overwrites newer data. `@MainActor` does **not** save you — single-threadedness is irrelevant, the decision was made before a suspension and acted on after it. Remedies: generation token (cheap duplicate work, display only) → cancel the previous task (the usual right answer; saves data and battery) → serialise through an `AsyncStream` (when ordering is a correctness requirement).

**The review discipline:**

> At every `await`, ask: *what did I read before this line that I'm about to use after it?*

And the design rule: **prefer one coarse actor method over several the caller composes.** Every seam between actor calls is somewhere another caller can interleave.

## `Sendable`

Actors protect what's inside. Hand a mutable class *in*, keep a reference, and the wall has a window:

```swift
let s = Settings()        // plain class
await store.store(s)      // actor now holds it...
s.theme = "dark"          // ...and I write it from outside. Race.
```

Posting a card is safe because it leaves your hands. Posting your desk key is not.

`Sendable` is a marker protocol — a **claim** the compiler verifies: *this type is safe to transfer between isolation domains.*

| Safe because | |
|---|---|
| Value types of `Sendable` parts | transferring copies — two independent values |
| `final class`, all `let` | shared but nobody writes |
| Actors (always `Sendable`) | state is isolated by definition |
| `@MainActor final class` | writable but serialised by the actor |
| Lock-synchronised + `@unchecked Sendable` | safe because *you* say so |

**Not** `Sendable`: a plain `class` with `var`s — i.e. most existing code.

Details that explain real errors: non-public structs/enums infer conformance, **public ones don't** (it's an API promise); non-final classes can't conform (a subclass could add state); `Array<T>: Sendable where T: Sendable`.

**`@Sendable` closures** capture only `Sendable` values and can't capture a mutable local by reference — which is why `var count = 0; Task { count += 1 }` is an error. Don't fight it: you asked for shared mutable state, so put it somewhere that owns it.

**`@unchecked Sendable` is a code review event, not a compiler flag.** Someone wrote a proof obligation into the codebase and the compiler stopped checking it. Ask: which lock protects which property, is *every* member covered, is the type `final`? Legitimate for a genuinely lock-synchronised type or a documented-thread-safe ObjC type; illegitimate as warning suppression, which is mostly how it's used.

**When the compiler says "does not conform to Sendable", in order:**

1. Does it actually need to cross a boundary? (Often no — pass a small snapshot, not the whole model.)
2. Can it be a `struct`? ← most common correct fix
3. Can it be immutable (`final` + all `let`)?
4. Shared mutable state several places legitimately need → **actor**
5. UI-related → `@MainActor final class`
6. Only then, with a lock you can point at → `@unchecked Sendable`

## Swift 6

Everything above shipped in 5.5. Swift 6 changed **enforcement**: these are now errors.

```
Swift 5 minimal → -strict-concurrency=targeted → =complete (warnings) → Swift 6 mode (errors)
```

> **Migrate module by module, from the leaves of the dependency graph** — models and utilities first, UI last — with `complete` as warnings before flipping. Repo-wide on day one gives thousands of warnings, no safe order, and a team reaching for `@unchecked Sendable` to clear noise, which leaves you *less* safe than before: the obligations are now undocumented.

**Global `var`s** are rejected — the purest data race. Fixes: immutable `let`, `@MainActor var`, actor-owned, or `nonisolated(unsafe)` (greppable, auditable responsibility-taking). A `static let` is fine; globals have always initialised safely via `swift_once`. The singleton isn't the problem; the mutable global is.

**`sending`** — region-based isolation. Ownership *moves* across the boundary and the compiler forbids use afterwards, instead of demanding sendability from a type only one domain ever holds. Much early-Swift-6 `Sendable` churn is unnecessary on recent toolchains.

**Approachable concurrency (6.1–6.2)** — default main-actor isolation, `@concurrent` as the explicit opt-out, `nonisolated(nonsending)` so a nonisolated async function runs on the caller's actor.

> **The trend in one sentence:** the runtime shipped first (5.5), the compiler then spent several versions learning to prove your code safe (5.6–6.0), and current work makes single-threaded the default again so you only pay for concurrency where you asked for it.

## When not to use an actor

- **Boundary crossings cost.** Hot path called 10,000×/sec → overhead can exceed the work.
- **An over-shared actor is a bottleneck.** One actor parsing all responses = one response at a time on eight cores. Serialisation applied to work that didn't need it is a performance bug.
- **Useless for CPU-bound parallelism** — "one at a time" is the opposite of what you want. Task group over independent data.
- **`async` is viral and ABI-visible.** An actor low in the stack pushes `async` up through every caller; in a shipped framework that's a major-version decision.
- **`deinit` can't `await`** → no async flush on teardown; needs an explicit `shutdown()`.

| Situation | Better tool |
|---|---|
| Never mutated after creation | immutable `Sendable` value type |
| State belongs to the UI | `@MainActor` |
| Independent parallel computation | task group |
| Tiny critical section, must stay sync | lock behind a reviewed `@unchecked Sendable` |
| One value several awaiters need | the cached-`Task` pattern |

> **The best actor is often the one you didn't need.** Ask whether the state must be mutable, and whether it must be shared. Removing either removes the problem — and that's the first thing to say when handed "make this thread-safe".

## Quick answers

- **What is a data race?** Shared mutable state + concurrent access + at least one writer, with no synchronisation. All three required.
- **Why not just use locks?** They work but the compiler can't see what they protect, so correctness rests on discipline and decays with every change.
- **What does an actor guarantee?** Its mutable state is only touched by code running on it, one call at a time — enforced at compile time.
- **Why is calling in `await` but calling inside isn't?** Outside, you may have to queue; inside, you're already running on it.
- **Do actors prevent all races?** They prevent **data races**, not **race conditions**. Reentrancy means state can change across an `await`.
- **What is reentrancy?** At an `await` inside an actor method the actor is released and other calls may run. It exists so actors don't hold a lock across I/O and can't deadlock on themselves.
- **What is `Sendable`?** A compiler-checked claim that a type is safe to transfer between isolation domains.
- **Does `@MainActor` make my code safe?** It makes it data-race free. It does nothing about stale state across an `await`.
- **Does `Task.detached` get me off the main actor?** Wrong question — isolation comes from where the function is declared, not how you launched it.
- **What changed in Swift 6?** Not the model; the enforcement. Warnings became errors, per module, opt-in.
