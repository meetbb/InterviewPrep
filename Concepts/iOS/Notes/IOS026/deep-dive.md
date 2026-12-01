# Actors, Sendable and Data Race Safety — From the Beginning

This file assumes you have read [IOS025](../IOS025/revision.md) — you know what `async`/`await` does, what suspension is, and what structured concurrency guarantees. Nothing else is assumed.

IOS025 answered one question: *how do I do slow work without freezing the screen?* This file answers the question that immediately follows it: **now that two pieces of my code can run at the same time, how do I stop them from corrupting the same data?**

Read it top to bottom. Each section needs the one before it.

---

# Part 1 — The problem

## 1.1 Start with something that looks completely harmless

Here is a counter. It is four lines long and there is nothing clever in it.

```swift
class Counter {
    var value = 0
    func increment() { value += 1 }
}
```

Now call it from two tasks at once:

```swift
let counter = Counter()

await withTaskGroup(of: Void.self) { group in
    for _ in 0..<1000 { group.addTask { counter.increment() } }
    for _ in 0..<1000 { group.addTask { counter.increment() } }
}

print(counter.value)    // 2000?
```

You incremented 2000 times. The answer is *usually* not 2000. It might be 1998, or 1847, or — on a good day — exactly 2000, which is the worst outcome because it teaches you the code is fine.

## 1.2 Why a single `+=` can lose an increment

`value += 1` is one line of Swift. It is not one operation for the CPU. It is three:

```
   1. LOAD   value from memory into a register     (read)
   2. ADD    1 to the register                     (modify)
   3. STORE  the register back into memory          (write)
```

That pattern — read, modify, write — is the source of almost every concurrency bug you will ever debug. The three steps are separable, and anything can happen between them.

Two threads, interleaved at the worst possible moment:

```
   time │ Thread A                  │ Thread B                  │ value in memory
   ─────┼───────────────────────────┼───────────────────────────┼─────────────────
     1  │ LOAD  value → 7           │                           │ 7
     2  │                           │ LOAD  value → 7           │ 7
     3  │ ADD   → 8                 │                           │ 7
     4  │                           │ ADD   → 8                 │ 7
     5  │ STORE 8                    │                           │ 8
     6  │                           │ STORE 8                   │ 8
```

Two increments happened. The value went from 7 to 8. One increment was silently destroyed — not corrupted, not errored, just *gone*, because both threads read the same stale 7 before either wrote back.

> **The read-modify-write window is the whole problem.** Any time you read a value, decide something from it, and write a result back, you are vulnerable in the gap between the read and the write.

## 1.3 The definition you need to be precise about

A **data race** is: two or more threads accessing the same memory at the same time, where at least one access is a write, with no synchronisation between them.

Three conditions, all required:

1. **Shared mutable state** — the same memory reachable from two places.
2. **Concurrent access** — genuinely overlapping in time.
3. **At least one writer** — many threads reading the same unchanging data is perfectly safe.

Remove any one of the three and the data race is gone. Keep that in mind, because it is the map for the rest of this file: actors remove condition 2 (concurrent access), value types and immutability remove conditions 1 and 3, and `Sendable` is the compiler's way of checking that you removed at least one of them.

## 1.4 Why a data race is worse than a crash

A crash is a good bug. It is loud, it has a stack trace, and it happens on the machine of whoever wrote it.

A data race is the opposite, for four reasons:

**It is non-deterministic.** The interleaving in §1.2 requires two threads to land in a window a few nanoseconds wide. It happens one run in ten thousand — on your Mac. On a user's older iPhone with a different core count under memory pressure, it happens on Tuesdays.

**It is invisible at the crime scene.** The counter is now 1998 instead of 2000. Nothing crashed. The corruption surfaces an hour later as a wrong badge count, a double charge, or a list that renders one item twice. By then the stack trace points at innocent code.

**It is undefined behaviour, not just a wrong number.** For an `Int`, you lose an increment. For a Swift `Array` or `Dictionary`, two concurrent writers can corrupt the buffer's internal bookkeeping — including its reference count. The result is a crash *somewhere else entirely*, often in `malloc` or in ARC's release path, with a stack trace that implicates a completely unrelated object. These are the `EXC_BAD_ACCESS` reports you cannot reproduce.

**It gets worse as you get better.** Add caching, prefetching and parallel decoding to make the app fast, and you multiply the number of places two things touch the same data.

> **The shipping-cost argument.** This is why Swift decided data races should be *compile errors* rather than things you test for. A bug class that is rare locally, common at scale, silent at the point of failure, and misattributed in the crash report is not a bug class you can QA your way out of. The only winning move is to make the code that causes it not compile.

## 1.5 One misconception to kill right now

> "Swift's value semantics protect me. Structs are copied, so I'm safe."

Half true, and the half that is false will bite you. A `struct` *is* copied on assignment, so two tasks holding two copies are genuinely independent. But:

```swift
class Model {
    var items: [Item] = []      // the ARRAY is a value type...
}
```

...the array is a *property of a class*. Two tasks holding the same `Model` reference are looking at the **same** `items` storage. Value semantics protect the copies you make; they do nothing about the box the value lives in. Reference types are where concurrency bugs live, and that includes every view model, cache, store and service you have written.

---

# Part 2 — The old answer, and what was wrong with it

Data races were not discovered in 2021. There have always been tools. It is worth seeing them, both because you will meet them in existing code and because knowing their failure modes is what makes actors feel like a solution rather than a fashion.

## 2.1 The lock

A **lock** (or mutex, for *mutual exclusion*) is a token only one thread can hold. To touch the data, take the token first.

```swift
class Counter {
    private var value = 0
    private let lock = NSLock()

    func increment() {
        lock.lock()
        value += 1
        lock.unlock()
    }
}
```

Now the read-modify-write happens with the token held, so the interleaving from §1.2 cannot occur. The second thread waits at `lock.lock()` until the first calls `unlock()`.

This is correct. It is also entirely built on your discipline:

- **Forget to lock in one method** and the whole class is unsafe again. One `getter` that reads `value` without the lock is enough. Nothing warns you.
- **Forget to unlock** — an early `return`, a `throw` — and every other thread waits forever.
- **Lock the wrong lock.** In a class with two locks and five properties, nothing records which lock protects what. That mapping exists only in the head of whoever wrote it, and they left.
- **Take two locks in different orders in two places** and you have a **deadlock**: A holds lock 1 and wants 2, B holds 2 and wants 1, both wait forever.

## 2.2 The serial queue

GCD's nicer version. Instead of a token, a single-file queue: all access goes through one queue that runs one block at a time ([IOS027](../IOS027/revision.md)).

```swift
class Counter {
    private var value = 0
    private let queue = DispatchQueue(label: "counter")

    func increment() {
        queue.async { self.value += 1 }
    }

    func current(completion: @escaping (Int) -> Void) {
        queue.async { completion(self.value) }
    }
}
```

Better than a lock in one important respect: `increment()` does not block its caller. The work is handed to the queue and the caller carries on.

But notice what reading cost you. `current()` cannot return an `Int` — it has to take a completion handler, for exactly the reason in IOS025 §1.4: the answer is not available yet, and waiting for it would block. You are back in callback country, and now your *getters* are asynchronous.

And the same discipline problem remains: one method that touches `value` without going through the queue, and you are unsafe. The queue is a convention, not a rule.

## 2.3 The fatal flaw in all of it

Both tools work. Both have been used to ship correct software for thirty years. They share one defect, and it is the reason actors exist:

> **The compiler does not know what you intended.** `NSLock` is just a class. `DispatchQueue` is just a class. Nothing in the type system says "`value` may only be touched while `lock` is held" or "only from `queue`". The connection between the data and the thing protecting it exists nowhere except in your head and, if you are lucky, a comment.

So the failure mode of lock-based code is: *it is correct on the day it is written, and it decays.* A new teammate adds a method. A refactor moves a property. A convenience getter skips the queue "just to read". Each change is individually reasonable, none of them trips a warning, and the class is now racy in a way that will surface as an unreproducible crash in three months.

What you actually want is for the protection to be **part of the type**, so that it is checked rather than remembered. That is an actor.

---

# Part 3 — The new answer: actors

## 3.1 The same counter, as an actor

```swift
actor Counter {
    private var value = 0

    func increment() {
        value += 1          // no lock, no queue, no discipline required
    }

    func current() -> Int {
        value
    }
}
```

No lock. No queue. No completion handler on the getter. And it is impossible to race `value` — not unlikely, *impossible*, and the compiler will prove it.

Run the 2000-increment test against this and you get 2000, every time, on every device.

## 3.2 What an actor is

An `actor` is a reference type, like a class — you create one, you share the reference, several places can hold it. Three things make it different:

1. Its **mutable state is isolated**: only code running *on* the actor may touch it.
2. It runs **one piece of work at a time**, so "on the actor" means there is never a second accessor.
3. The compiler **enforces** both of the above, at compile time.

So an actor is, roughly, "a class that comes with its own serial queue, where the compiler knows about the queue". That is a useful first approximation — and §6 is about the place where the approximation stops being true.

## 3.3 The analogy: the mailbox

Imagine a specialist in an office with no door — just a slot in the wall and a mailbox beside it.

You cannot walk in and rearrange their files. You write what you want on a card and post it. The specialist takes one card at a time, does the work, and posts the answer back. While they are working on a card, the other cards wait in the box.

Three consequences, each of which is a real actor rule:

- **Nobody else touches the files.** The specialist's filing cabinet is only ever handled by the specialist — so the two-writers-at-once problem cannot arise. *That is isolation.*
- **One card at a time.** Requests do not overlap. *That is serial execution.*
- **You post and get on with your day.** You do not stand at the slot blocking a corridor. *That is `await` instead of a lock — you suspend, you do not block.*

And one more, which matters later: **what you write on the card leaves your hands.** If you post a card saying "update the Henderson file" and keep editing your own copy of the Henderson file at your desk while the specialist works on theirs, the system is broken again. Whatever you post has to be safe to hand over. *That is `Sendable`, and it is Part 7.*

> **Where the analogy stops.** A real specialist finishes a card before taking the next one. An actor, if a card says "and wait for the archive to send you something", can put that card aside *mid-task* and start the next one. That is reentrancy, and it is the single most important thing to understand about actors (Part 6). Hold the simple picture until then.

## 3.4 The rule that follows: calls from outside must `await`

This is the one syntactic consequence you will hit in the first five minutes:

```swift
let counter = Counter()

counter.increment()          // ERROR: actor-isolated instance method
                             // 'increment()' can not be referenced from
                             // a non-isolated context

await counter.increment()    // correct
let v = await counter.current()
```

Why? Because the actor might be busy. Your call may have to wait in the mailbox. Waiting is a suspension, and IOS025 established that every suspension point must be visible in the source. So calling *into* an actor from *outside* it is an `async` operation, and `await` is mandatory.

Two important details:

**Inside the actor, no `await` is needed.**

```swift
actor Counter {
    private var value = 0
    func increment() { value += 1 }

    func incrementTwice() {
        increment()          // no await — already on the actor
        increment()
    }
}
```

Code that is already running on the actor is already the specialist. It is not posting a card to itself; it is just doing work. So actor-internal calls are ordinary synchronous calls, with no suspension and no cost.

**`await` on an actor call does not mean "slow".** It means "this *may* need to wait in the mailbox". If the actor is idle, the call proceeds almost immediately — the runtime does not even need a thread hop in the common case. `await` marks *possibility*, never cost.

## 3.5 Reading a property from outside is also `await`

```swift
actor Account {
    var balance: Decimal = 0
}

let b = await account.balance        // reading needs await
account.balance = 100                // ERROR — never allowed from outside
```

Reading is asynchronous for the same reason as calling. And writing a property from outside is **not permitted at all**, even with `await`. The reason is §1.2: an external `balance -= 10` would be a read-modify-write split across the actor boundary, and the actor could process something else in the gap. Mutation has to happen inside, in one piece:

```swift
actor Account {
    private var balance: Decimal = 0

    func withdraw(_ amount: Decimal) throws {
        guard balance >= amount else { throw AccountError.insufficientFunds }
        balance -= amount                       // check and mutate, atomically,
    }                                           // because no await separates them
}
```

> **The design lesson, and it is a senior-level one.** Actors push you towards **coarse-grained, intention-revealing methods** (`withdraw(100)`) instead of fine-grained property access (`get balance`, `set balance`). That is not a syntactic inconvenience; it is the correct design, and it is the same lesson as "don't expose your mutable internals" from object-oriented design. The difference is that concurrency makes it mandatory rather than tasteful.

## 3.6 `nonisolated` — opting out, safely

Not everything in an actor needs protection. Something that touches no mutable state does not need the mailbox:

```swift
actor ImageStore {
    let cacheDirectory: URL                  // let, never changes
    private var index: [String: URL] = [:]   // var, needs protecting

    nonisolated func path(for name: String) -> URL {
        cacheDirectory.appendingPathComponent(name)    // only touches a let
    }

    func register(_ name: String, at url: URL) {
        index[name] = url                              // touches the var
    }
}

let store = ImageStore(cacheDirectory: dir)
let p = store.path(for: "a.png")        // no await — nonisolated
await store.register("a.png", at: p)    // await — isolated
```

`nonisolated` says: *this member does not participate in the actor's isolation.* It becomes callable synchronously from anywhere. In exchange, the compiler forbids it from touching any isolated mutable state — try it and you get an error. The guarantee is kept either way; you have just told the compiler this member does not need it.

Use it for: pure computations, `let` constants, `Hashable`/`Equatable`/`CustomStringConvertible` conformances, and `id` properties. Note that `nonisolated` members may only reference immutable state, which is why `let` properties of an actor are implicitly readable from outside with no `await`.

## 3.7 Checkpoint — what you can already do

You can take any class that is shared across tasks, change `class` to `actor`, make its state `private`, add `await` at the call sites, and you have eliminated a category of bug that lock-based code could only reduce.

Before going further, be able to say these four sentences:

1. A data race needs shared mutable state, concurrent access and a writer; actors remove the concurrent access.
2. An actor's mutable state can only be touched by code running on the actor, and the compiler checks this.
3. Calls from outside are `await` because they may have to queue; calls from inside are not, because they are already there.
4. `await` on an actor means *may wait*, not *slow*.

---

# Part 4 — `@MainActor` and global actors

## 4.1 The UI thread, reconsidered

Back in IOS025 §1.2: only the main thread may touch the UI. That is a rule about *one specific shared mutable state* — the view hierarchy — accessed from many places. Which is exactly the problem actors solve.

So Swift models it as an actor. `MainActor` is a **global actor**: an actor there is exactly one of, process-wide, whose executor is the main thread's run loop ([IOS031](../IOS031/revision.md)).

```swift
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published var name = ""
    @Published var isLoading = false

    func load(id: String) async {
        isLoading = true                             // main thread
        let user = try? await api.fetchUser(id)      // suspends; thread released
        name = user?.name ?? ""                      // main thread again, guaranteed
        isLoading = false
    }
}
```

Read that again and notice what is *absent*: no `DispatchQueue.main.async`. The annotation on the type means every member is main-actor-isolated, so after the `await` the function is guaranteed to resume on the main actor. That is the mechanism behind the claim in IOS025 §3.6.

## 4.2 Where `@MainActor` can go

| Applied to | Effect |
|---|---|
| A type | Every property and method is main-actor-isolated |
| A single method | Only that method; the rest of the type is unaffected |
| A property | Only that property's accessors |
| A closure / function type | The closure must run on the main actor |
| A protocol | Conforming types become main-actor-isolated |

Most of the time, **annotate the type**. Per-method annotation on a type that is mostly main-actor leads to a confetti of `await`s inside your own class for no benefit.

Things that are *already* `@MainActor` without you asking, because the SDK declares them so: `UIView`, `UIViewController`, `UIApplication`, and in SwiftUI `View.body`, `@StateObject`, `@ObservedObject`, `@EnvironmentObject`. This is why a SwiftUI view body can set state without ceremony, and why a stray `Task.detached` that touches a view model produces an isolation error.

## 4.3 `MainActor.run` — the explicit hop

When you are *not* main-actor-isolated and need to be, briefly:

```swift
let thumbnail = await heavyImageWork()        // somewhere off the main actor
await MainActor.run {
    self.imageView.image = thumbnail          // one hop, explicitly
}
```

Treat this as a smell detector. A single `MainActor.run` at a boundary with legacy code is fine. Several of them inside one method means the isolation of that method is wrong — annotate the method `@MainActor` and push the *heavy* work out instead. The general principle:

> **Isolate the type to where its state belongs, and move the exceptional work out — rather than leaving the type unisolated and hopping in and out.**

## 4.4 Writing your own global actor

A global actor is useful whenever a resource is genuinely process-wide and single-threaded by nature — a database handle, a file index, an audio engine:

```swift
@globalActor
actor DatabaseActor {
    static let shared = DatabaseActor()
}

@DatabaseActor
final class MigrationRunner {
    func run() { /* guaranteed serialised against all other @DatabaseActor code */ }
}
```

The payoff over an ordinary actor: isolation can be applied to *many types and free functions* that all share one serialisation domain, without threading a single actor instance through everything.

The cost: a global actor is a process-wide bottleneck by construction. Choose it when serialisation is the *point* (one database connection), not as a convenient place to put things.

## 4.5 What `Task { }` inherits — the part that trips everyone

From IOS025 §6.3: `Task { }` inherits isolation; `Task.detached { }` inherits nothing. Now you can say what that *means*.

```swift
@MainActor
final class ViewModel {
    var items: [Item] = []

    func refresh() {
        Task {
            items = await loadItems()        // fine — this Task is on the main actor
        }

        Task.detached {
            self.items = []                  // ERROR: main actor-isolated property
                                             // 'items' can not be mutated from a
                                             // non-isolated context
        }
    }
}
```

`Task { }` written inside main-actor code *is* main-actor code. It is not "a background thread"; it is a new task on the same actor. Which leads to the single most common misunderstanding in this whole topic:

> **`Task { }` does not get you off the main actor, and `Task.detached` is not how you get off it either.** If you need work off the main actor, call an `async` function that is isolated somewhere else (an actor method) or is `nonisolated`. Isolation comes from *where the function is declared*, not from how you launched the caller. Reaching for `Task.detached` to "go to the background" throws away priority, task-locals and cancellation to achieve something a correctly-isolated function does for free.

---

# Part 5 — Reading the isolation map

Four kinds of context exist. Almost every confusing compiler error in Swift 6 is a disagreement about which one you are in.

```
    ┌─────────────────────────────────────────────────────────────────┐
    │  @MainActor      the main thread. UI, view models.              │
    │                  one per process.                               │
    ├─────────────────────────────────────────────────────────────────┤
    │  actor Foo       one isolation domain per instance.              │
    │                  caches, stores, connection managers.           │
    ├─────────────────────────────────────────────────────────────────┤
    │  nonisolated     belongs to no actor. runs wherever the caller   │
    │                  is. must touch no isolated mutable state.       │
    ├─────────────────────────────────────────────────────────────────┤
    │  @SomeGlobalActor   a named, process-wide domain you declared.   │
    └─────────────────────────────────────────────────────────────────┘
```

Rules for moving between them:

- Within one domain: ordinary synchronous calls. No `await`, no suspension, no cost.
- Between domains: `await`. The call is enqueued on the destination's executor.
- Anything that crosses a domain boundary must be `Sendable` (Part 7).

**`isolated` parameters** let a function borrow a caller's isolation instead of hopping:

```swift
func addAll(_ items: [Item], to store: isolated ItemStore) {
    for item in items { store.append(item) }    // no await per item
}
```

The function body runs *on* `store`'s isolation domain. Without this you would pay a boundary crossing per item; with it, one crossing for the whole loop. That is also why `deinit` and the default-isolation changes in recent Swift versions are expressed in terms of `isolated` parameters — it is the primitive the rest is built from.

---

# Part 6 — Reentrancy: the exact limit of what actors protect

This is the most important part of this file. Everything so far has been mechanics. This is the idea that separates someone who has read the documentation from someone who has shipped actor-based code.

## 6.1 Two different words that everyone uses interchangeably

| | Definition | Can an actor stop it? |
|---|---|---|
| **Data race** | Two threads touching the same memory simultaneously, one of them writing | **Yes. Completely and provably.** |
| **Race condition** | A program whose *correctness* depends on the relative timing of operations | **No.** |

Actors eliminate data races. They do not eliminate race conditions. A program can be entirely free of data races and still be wrong, and actors are specifically where that happens.

> **Keep this sentence.** *Actors guarantee that your state is never corrupted. They do not guarantee that your logic is correct.*

## 6.2 The mechanism: actors are reentrant

Recall the mailbox: one card at a time. Now suppose a card says *"download this image, then file it."*

The specialist starts the card, sends the download request to the archive... and now has nothing to do for two seconds. Should they sit idle with a full mailbox?

Swift's answer is no. **At an `await` inside an actor method, the actor is released and may start another card.** The suspended method's state is kept with its task (IOS025 §3.3), and it is resumed on the actor later.

```
  ┌──── actor's single executor ────────────────────────────────────────┐
  │                                                                     │
  │  card A: check cache  ──await download──┐                           │
  │                                          ╎  (A is suspended;         │
  │  card B: check cache  ────────────────   ╎   the actor is FREE)       │
  │  card B: store result ────────────────   ╎                           │
  │                                          └──► card A: store result   │
  └─────────────────────────────────────────────────────────────────────┘
```

**Why the design is right.** The alternative — holding the actor across the `await` — means any actor that does I/O becomes a lock held across a network round trip. Every other caller queues behind it. Worse, if the awaited work itself needs the same actor, you deadlock. Reentrancy is what makes actors usable for real work; it is a deliberate trade of simplicity for throughput and deadlock-freedom.

**What it costs you.** The guarantee shrinks from *"one call at a time"* to:

> **An actor executes one call at a time, but only between suspension points.** Each `await` inside an actor method is a point where other calls may run and change the state you were looking at.

This is the generalisation of the trap in IOS025 §8. There it was one bug. Here is the rule behind it.

## 6.3 The bug, now that you know why

```swift
actor ImageCache {
    private var cache: [URL: UIImage] = [:]

    func image(for url: URL) async throws -> UIImage {
        if let hit = cache[url] { return hit }       // ① decide
        let image = try await download(url)           // ② SUSPEND — actor released
        cache[url] = image                            // ③ act
        return image
    }
}
```

No data race: every access to `cache` happens on the actor. Still wrong: ten views asking for the same URL produce ten downloads, because all ten run step ① while the first is parked at step ②.

The fridge from IOS025: you check, there's no milk, you walk to the shop, your flatmate checks, there is still no milk — *because you haven't come back yet* — so they go too. The fridge recorded **results**, never **intentions**.

## 6.4 The fix: store the intention, not just the result

Pin the note to the door *before* you leave. Concretely: cache the in-flight `Task` rather than only the finished image.

```swift
actor ImageCache {
    private enum Entry {
        case inProgress(Task<UIImage, Error>)
        case ready(UIImage)
    }
    private var entries: [URL: Entry] = [:]

    func image(for url: URL) async throws -> UIImage {
        // No await above this line, so this whole check-and-record is atomic.
        if let entry = entries[url] {
            switch entry {
            case .ready(let image):   return image
            case .inProgress(let t):  return try await t.value   // join the existing one
            }
        }

        let task = Task { try await download(url) }
        entries[url] = .inProgress(task)        // the note on the door

        do {
            let image = try await task.value
            entries[url] = .ready(image)
            return image
        } catch {
            entries[url] = nil                  // don't cache the failure forever
            throw error
        }
    }
}
```

Three things to be able to point at when explaining this:

1. **The check and the record happen with no `await` between them**, so no other caller can interleave. That is the entire fix.
2. The second caller **awaits the first caller's task** rather than starting its own, so N callers produce one download and N results.
3. The `catch` removes the entry, or one network blip poisons that URL for the lifetime of the process.

**The general shape, worth memorising:** *check-then-await-then-act is a bug; make the check-and-claim atomic by recording the in-flight work before suspending.*

## 6.5 The second form: stale writes after resuming

The other reentrancy shape, which shows up in every app with a pull-to-refresh:

```swift
@MainActor
final class FeedViewModel: ObservableObject {
    @Published var items: [Item] = []

    func reload() async {
        let fresh = try? await api.fetchItems()   // suspends
        items = fresh ?? []                        // clobbers whatever is there now
    }
}
```

The user pulls to refresh twice. Request 1 is slow, request 2 is fast. Request 2 lands and shows fresh data; request 1 lands a second later and overwrites it with older data. Single-threaded, main actor, no data race whatsoever — and visibly wrong.

Note carefully: **`@MainActor` does not protect you here.** Being single-threaded is irrelevant, because the problem is not simultaneity, it is that your decision was made before a suspension and acted on after it.

Three remedies, in increasing order of rigour:

```swift
// 1. Generation token — ignore results from a superseded request.
private var generation = 0
func reload() async {
    generation += 1
    let mine = generation
    let fresh = try? await api.fetchItems()
    guard mine == generation else { return }     // a newer reload started
    items = fresh ?? []
}

// 2. Cancel the previous request — don't just discard its result.
private var reloadTask: Task<Void, Never>?
func reload() {
    reloadTask?.cancel()
    reloadTask = Task { [weak self] in
        guard let fresh = try? await api.fetchItems(), !Task.isCancelled else { return }
        self?.items = fresh
    }
}

// 3. Serialise properly — one reload at a time, by construction.
//    An AsyncStream of requests consumed by a single task, so overlap is impossible.
```

Pick by requirement: (1) if duplicate work is cheap and you only care about the display, (2) if the work costs the user data or battery — this is the usual right answer, (3) if ordering is a correctness requirement rather than a display concern.

## 6.6 The review discipline

This is the practical takeaway, and the thing to say in an interview when asked how you keep actor code correct:

> **At every `await`, ask: what did I read before this line that I am about to use after it?** If the answer is anything at all, that is a reentrancy bug waiting for a slow network.

And the corollary, which is a design rule rather than a review rule: **prefer one coarse actor method that does the whole job over several fine-grained ones the caller composes.** Every seam you leave between actor calls is a place another caller can interleave. `withdraw(100)` is safe; `let b = await account.balance; await account.setBalance(b - 100)` is the §1.2 race rebuilt by hand across an actor boundary — data-race free, and still wrong.

---

# Part 7 — `Sendable`: what is allowed to cross a boundary

## 7.1 The hole actors leave

Actors protect what is *inside* them. But something has to go in and come out, and that is a gap big enough to drive a data race through:

```swift
class Settings {           // an ordinary class: reference type, mutable
    var theme = "light"
}

actor ConfigStore {
    private var settings: Settings?
    func store(_ s: Settings) { settings = s }
}

let s = Settings()
await store.store(s)       // the actor now holds a reference...
s.theme = "dark"           // ...and I just mutated it from outside. Race.
```

Nothing was violated syntactically. The actor's property was only ever written on the actor. But the *object it points at* is now reachable from two isolation domains, and either side can write to it. The actor's wall has a window in it.

Back to the mailbox: posting a card is safe only because the card leaves your hands. Posting your *desk key* and then continuing to rifle through the same drawer is not.

So the compiler needs to know, for every value crossing a boundary: **is it safe to hand this over?** The answer is the `Sendable` protocol.

## 7.2 What `Sendable` means

`Sendable` is a marker protocol — no methods, no requirements you implement. Conforming is a *claim*, which the compiler then tries to verify:

> **This type can be safely transferred between isolation domains.**

A type is safe to transfer if it is one of:

| Category | Why it is safe |
|---|---|
| **Value types of `Sendable` parts** (`Int`, `String`, `Bool`, structs/enums of those, `Array`/`Dictionary`/`Optional` of those) | Transferring makes a copy. Two domains, two independent values, nothing shared. |
| **Immutable classes** — `final class` with only `let` properties of `Sendable` type | Shared, but nobody can write. Condition 3 of §1.3 is gone. |
| **Actors** | Every actor is implicitly `Sendable`. Its state is isolated by definition, so sharing the reference is safe. |
| **Classes isolated to a global actor** (`@MainActor final class`) | Shared, writable, but all access is serialised by the actor. |
| **Classes with manual synchronisation** — a lock around every access, declared `@unchecked Sendable` | Safe because *you* say so. The compiler stops checking. |

And the thing that is **not** `Sendable`, which is most of your existing code: a plain `class` with `var` properties.

## 7.3 How conformance happens

Mostly automatically:

```swift
struct User: Sendable {                   // explicit — a public API contract
    let id: String
    let name: String
}

struct Point { var x, y: Double }          // IMPLICITLY Sendable: internal/fileprivate
                                           // struct, all members Sendable

final class Config: Sendable {
    let apiKey: String                     // all lets, final class → verified safe
    init(apiKey: String) { self.apiKey = apiKey }
}
```

Rules worth knowing precisely, because they explain errors you will see:

- Non-public structs and enums whose members are all `Sendable` get conformance **inferred**. Public ones do **not** — for a public type, sendability is an API promise you must make deliberately (it constrains what you may add later).
- A `final class` can be `Sendable` if every stored property is an immutable `let` of `Sendable` type. A **non-final** class cannot, because a subclass could add mutable state.
- Generic types conform conditionally and automatically: `Array<T>: Sendable where T: Sendable`.
- An `actor` is always `Sendable`.

## 7.4 `@unchecked Sendable` — the escape hatch and what it costs

```swift
final class LRUCache: @unchecked Sendable {
    private let lock = NSLock()
    private var storage: [String: Data] = [:]

    func value(for key: String) -> Data? {
        lock.lock(); defer { lock.unlock() }
        return storage[key]
    }
}
```

`@unchecked` means: *I am asserting this type is safe to transfer, and the compiler must take my word for it.* Here the word is good — every access is behind the lock, so the type genuinely is safe, it is just safe in a way the compiler cannot see.

It is legitimate in exactly two situations:

1. The type is **actually** synchronised internally by a lock or a queue (as above), and that is genuinely enforced for every member.
2. You are wrapping an Objective-C or C type that is documented thread-safe but has no Swift annotation.

It is illegitimate as a way to make a warning go away, and that is overwhelmingly what it gets used for.

> **The interview-grade framing.** `@unchecked Sendable` is not a compiler flag. It is a **code review event**. Someone has written a proof obligation into the codebase and the compiler has stopped checking it, so the only remaining enforcement is the review. The questions to ask: which lock protects which property, is *every* member covered, and is the type `final`? If a teammate adds one unlocked accessor later, nothing will warn anyone. In most app code, "turn it into an actor" is the right answer and `@unchecked` is the wrong one; reserve it for performance-critical types where the actor's `async` boundary is genuinely unacceptable.

## 7.5 `@Sendable` closures

Closures capture, and captured variables cross boundaries with the closure. So closures that run elsewhere are marked:

```swift
func perform(_ work: @Sendable @escaping () -> Void) { … }
```

A `@Sendable` closure must capture only `Sendable` values, and may not capture a mutable local variable by reference. Which explains an error that otherwise looks arbitrary:

```swift
var count = 0
Task {
    count += 1       // ERROR: mutation of captured var 'count' in concurrently-
}                    // executing code
```

`Task`'s operation is `@Sendable` — it runs somewhere else, so the local `count` on your stack frame cannot be mutated from inside it. The fix is not to fight the error; it is to notice you asked for shared mutable state and put it somewhere that owns it (an actor, or a value returned out of the task).

## 7.6 The practical workflow

When the compiler says *"type 'X' does not conform to the 'Sendable' protocol"*, work through this in order. The first question is the one people skip, and it is the one that fixes most cases.

1. **Does this actually need to cross a boundary?** Often the answer is no, and the real fix is to pass a small `Sendable` snapshot — the three fields you need — rather than the whole mutable model object.
2. **Can it be a `struct`?** Most DTOs, responses and configuration types should have been value types to begin with. This is the most common correct fix.
3. **Can it be immutable?** `final class` + all `let` is `Sendable` for free.
4. **Does it own mutable state that several places legitimately share?** Then it is an **actor**. This is what actors are for.
5. **Is it UI-related?** `@MainActor final class`. A view model is not supposed to be `Sendable`; it is supposed to be main-actor-isolated.
6. **Only then**, and with a lock you can point at, `@unchecked Sendable`.

---

# Part 8 — Swift 6: from warnings to errors

## 8.1 What actually changed

Everything above existed from Swift 5.5. What Swift 6 changed is **enforcement**. In Swift 6 language mode, data-race safety violations are **compile errors** rather than warnings.

The migration path is per-module and deliberately incremental:

```
   Swift 5 mode, minimal checking    →  almost nothing reported
   -strict-concurrency=targeted      →  checks code that already uses concurrency
   -strict-concurrency=complete      →  checks everything, as WARNINGS
   Swift 6 language mode             →  the same checks, as ERRORS
```

> **The migration advice that matters, and the thing to say if asked.** Turn on `complete` checking as warnings, **one module at a time, starting from the leaves of the dependency graph** — models and utilities first, UI last. Fix, then flip that module to Swift 6 mode and move up. Turning it on everywhere at once in a large app produces thousands of warnings, no safe order to address them in, and a team that reaches for `@unchecked Sendable` to clear the noise — which leaves you *less* safe than before you started, because now the obligations are undocumented. Enabling it repo-wide on day one is a political mistake as much as a technical one.

## 8.2 Global variables

A `var` at file scope is reachable from every thread in the process. It is the purest possible data race, and Swift 6 rejects it:

```swift
var sharedCache: [String: Data] = [:]     // ERROR in Swift 6

// The fixes, in order of preference:
let sharedConfig = Config()                      // immutable, Sendable
@MainActor var currentUser: User?                // isolated to an actor
actor Cache { static let shared = Cache() }      // owned by an actor
nonisolated(unsafe) var legacyFlag = false       // "I know; don't check this"
```

`nonisolated(unsafe)` is the `@unchecked Sendable` of variables: an explicit, greppable, reviewable marker that you have taken responsibility. Its virtue over the old situation is precisely that it is *visible* — an auditor can find every one of them.

Note that a `static let` of a `Sendable` type is fine, and lazily initialised safely — Swift's global initialisation has always been thread-safe via `swift_once`. The singleton pattern is not the problem; the mutable global is.

## 8.3 `sending` and isolation regions

The Swift 5 model had a hard edge: to move a non-`Sendable` object from one domain to another you had to make the *type* `Sendable`, even if you were genuinely handing over the only reference and never touching it again.

Swift 6 added **region-based isolation**: the compiler tracks which values may reach which domains, and allows a transfer when it can prove the sender has given the value up.

```swift
func process(_ image: sending UIImage) async { … }

let image = makeImage()
await process(image)
// image.doSomething()   ← ERROR: used after being sent
```

`sending` means *ownership moves across the boundary*. The compiler then enforces that you do not use it afterwards — which is the real safety requirement, and a far more honest model than demanding sendability from a type that was only ever going to be held by one domain at a time.

Practical consequence: much of the `Sendable` churn that made early Swift 6 migrations miserable is unnecessary on recent compilers. If you are fighting a wall of warnings on an older toolchain, upgrading is part of the fix.

## 8.4 "Approachable concurrency" (Swift 6.1–6.2)

The recent direction is worth being able to characterise, because it tells an interviewer you have followed the language rather than learned a snapshot of it.

The observation Apple acted on: **most app code is single-threaded, and the early model made you prove that constantly.** A plain function in a UI-adjacent file was treated as potentially-concurrent, so values flowing through it needed sendability for no benefit. So:

- **Default main-actor isolation** (an opt-in build mode): unannotated code in a module is main-actor-isolated by default. Your view models and helpers stop needing `@MainActor` everywhere, and `Sendable` requirements mostly evaporate because nothing is crossing a boundary.
- **`@concurrent`**: the explicit opt-*out* — this function really does run off the main actor. Concurrency becomes something you ask for at a named point rather than the ambient assumption.
- **`nonisolated(nonsending)`**: a `nonisolated` async function runs on the *caller's* actor rather than hopping to the generic pool, removing surprise hops and surprise sendability requirements.

> **The trend, in one sentence — the useful answer to "where is Swift concurrency going?"** *The runtime shipped first (5.5), the compiler then spent several versions learning to prove your code safe (5.6–6.0), and the current work is about making single-threaded the default again so you only pay for concurrency where you explicitly asked for it.*

---

# Part 9 — When not to use an actor

Knowing the limits is most of what distinguishes a senior answer. Actors are not free and are not always right.

**They cost a boundary crossing.** Every cross-domain call is an enqueue plus a possible thread hop. For a hot path called tens of thousands of times a second, that overhead can dominate the work itself. Measure before assuming an actor is cheap.

**An over-shared actor is a bottleneck.** One actor serialising all network parsing in the app means your eight-core device parses one response at a time. Serialisation is the feature; applied to work that did not need it, it is a performance bug. If the work is independent, give each unit its own state instead of one shared actor.

**They do not help CPU-bound work.** An actor says "one at a time", which is the opposite of what parallel computation wants. Use a task group over independent data for that.

**They make everything `async`.** Introducing an actor low in a call stack pushes `async` up through every caller — and `async` is viral and ABI-visible (IOS025 advanced reference §2.3). For a shipped framework that is a major-version decision, not a refactor.

**`deinit` cannot `await`.** So an actor cannot asynchronously flush or close anything during deallocation. Resources needing async teardown need an explicit `shutdown()` method and a caller who remembers to call it.

Reach for the alternative when it fits:

| Situation | Better tool |
|---|---|
| Data is never mutated after creation | An immutable `Sendable` value type. No synchronisation needed at all. |
| State belongs to the UI | `@MainActor`, not a bespoke actor |
| Independent parallel computation | Task group over separate inputs |
| Extremely hot path, tiny critical section, must stay synchronous | A lock behind a reviewed `@unchecked Sendable` type, or `OSAllocatedUnfairLock` |
| A one-shot value several awaiters need | The cached-`Task` pattern from §6.4 |

> **The best actor is often the one you did not need.** Before adding one, ask whether the state has to be mutable, and whether it has to be shared. Removing either removes the problem outright — and that is the first thing a strong candidate says when handed a "make this thread-safe" question.

---

# Part 10 — What to take away

In the order you would explain it to someone else:

`value += 1` is a **read-modify-write**, and two threads can interleave inside it and lose an update. That is a **data race**: shared mutable state, concurrent access, at least one writer. Remove any one of the three and it is gone.

Data races are worth special treatment because they are non-deterministic, silent at the point of failure, misattributed in crash reports, and genuinely undefined behaviour for compound types. You cannot test them away, which is why Swift made them a compiler problem.

**Locks and serial queues** work, but the compiler does not know what they protect, so the mapping between data and its guard lives only in your head. Such code is correct the day it is written and decays afterwards.

An **actor** makes isolation part of the type. Its mutable state is reachable only from code running on it, one call at a time, enforced at compile time. Calls from outside are `await` because they may queue; calls from inside are ordinary synchronous calls. `nonisolated` opts a member out, in exchange for touching no isolated state.

**`@MainActor`** is a global actor whose executor is the main thread — which is what removes `DispatchQueue.main.async` from modern code. `Task { }` inherits the enclosing isolation; `Task.detached` inherits nothing, and neither is how you "get off the main thread" — isolation comes from where a function is declared.

**Actors are reentrant.** At each `await` inside an actor method, the actor is released and other calls may run. So actors eliminate **data races** but not **race conditions**: the state you read before an `await` may have changed after it. Check-then-await-then-act is the bug shape; the fix is to record the in-flight work before suspending, atomically.

**`Sendable`** closes the hole at the boundary: it marks types safe to transfer between isolation domains — value types, immutable final classes, actors, globally-isolated classes, or manually-locked types under `@unchecked`. `@unchecked Sendable` is a review event, not a compiler flag.

**Swift 6** turns these checks into errors. Migrate module by module from the leaves of the dependency graph, with `complete` checking as warnings first. `sending` and the recent "approachable concurrency" work exist to make single-threaded code the cheap default again.

And the summary sentence for all of it: **reason about isolation, not about threads.** Which thread you are on is an implementation detail; which actor owns the state is the contract.

## What to do next

**Practise it.** From `Practice/swift-concurrency-programs.csv`, the three programs for this concept are `SWC041` (prove what `Task { }` inherits inside a `@MainActor` class), `SWC061` (watch an actor interleave two calls at an `await` — this is reentrancy with your own eyes, and it is worth more than re-reading Part 6), and `SWC083` (`MainActor.assertIsolated` and `assumeIsolated`). Also redo `SWC062` from IOS025 — the duplicate download — now that you can explain *why* it happens, and then fix it with §6.4.

**Then do one thing in a real project.** Take one shared class in an app you have written, turn on `-strict-concurrency=complete`, and work through the warnings on that one type with §7.6 in hand. Twenty minutes of that teaches more than this file does.

**Then learn GCD** ([IOS027](../IOS027/revision.md)) if you have not — not because it is current, but because actors and the cooperative pool are built on it, and interviewers who learned concurrency before 2021 will ask you to compare them.

**Don't read `advanced-reference.md` yet.** It is about how isolation is implemented — executors, the `swift_task_switch` path, how `@MainActor` maps onto the main queue, what the ABI commits to. Read it in week three or four, once Part 6 feels obvious.
