# IOS026 — Actors, Sendable and Data Race Safety: Advanced Reference

Where the deep dive explains how to *use* isolation, this file explains **how it is actually implemented** — what an actor is as a data structure, what the fast path through `swift_task_switch` does, how `@MainActor` maps onto the main dispatch queue, how `Sendable` is checked and then erased, and what the ABI commits Apple to.

It continues [IOS025's advanced reference](../IOS025/advanced-reference.md) (task objects, coroutine splitting, the cooperative pool) and marks boundaries with [IOS027](../IOS027/revision.md) (libdispatch underneath), [IOS031](../IOS031/revision.md) (the main run loop as an executor) and [IOS020](../IOS020/revision.md) (runtime metadata and protocol conformance).

---

## 1. The architecture: actors are a protocol, not a keyword

The `actor` keyword is almost entirely sugar. What the runtime deals with is two protocols and an unmanaged queue of jobs.

```
    ┌──────────────────────────────────────────────────────────────────┐
    │  protocol Actor : AnyObject, Sendable                            │
    │      nonisolated var unownedExecutor: UnownedSerialExecutor      │
    └───────────────────────────┬──────────────────────────────────────┘
                                │ "where do my jobs run?"
                                ▼
    ┌──────────────────────────────────────────────────────────────────┐
    │  protocol SerialExecutor : Executor                              │
    │      func enqueue(_ job: UnownedJob)                             │
    │      func asUnownedSerialExecutor() -> UnownedSerialExecutor     │
    │      func isSameExclusiveExecutionContext(as:) -> Bool           │
    │      func checkIsolated()                                        │
    └──────────────────────────────────────────────────────────────────┘
```

Everything in Part 3–5 of the deep dive reduces to one question the compiler asks at every call site: **is the caller's executor the same as the callee's?** If yes, emit a direct call. If no, emit a switch.

So the whole isolation model is: *a reference-counted object that names a serial executor, plus a compile-time check that you only touch its state while running on that executor.*

### 1.1 The default actor instance

A plain `actor Foo { }` does not allocate a `DispatchQueue`. Its instance layout is:

```
   ┌──────────── Foo (heap object) ──────────────────────────────┐
   │ metadata ptr, refcount          standard Swift object header │
   ├──────────────────────────────────────────────────────────────┤
   │ DefaultActorImpl  (an inline, fixed-size "status record")    │
   │   ┌────────────────────────────────────────────────────────┐ │
   │   │ one atomic word:                                        │ │
   │   │   • state: Idle | Scheduled | Running                   │ │
   │   │   • max priority of queued jobs                         │ │
   │   │   • pointer to the head of the job queue                │ │
   │   ├────────────────────────────────────────────────────────┤ │
   │   │ job queue: an intrusive linked list of pending jobs,    │ │
   │   │   priority-ordered, nodes living IN the task objects    │ │
   │   └────────────────────────────────────────────────────────┘ │
   ├──────────────────────────────────────────────────────────────┤
   │ your stored properties                                       │
   └──────────────────────────────────────────────────────────────┘
```

Design decisions worth being able to justify:

| Decision | Reason |
|---|---|
| The status record is **inline in the object**, not a separate allocation | An actor should cost roughly what a class costs. Creating a million short-lived actors must not mean a million queue allocations. |
| It is **one atomic word** | The common operations — "claim the actor if idle", "release it" — must be a single compare-and-swap, not a lock acquisition. |
| The queue is **intrusive** (links stored in the enqueued tasks) | Enqueueing a job allocates nothing. The task object already exists and already has to be heap-allocated. |
| The queue is **priority-ordered** | Lets priority escalation work through actors: a high-priority caller's job can jump ahead of queued low-priority jobs. |
| An actor is **not** a `DispatchQueue` | A dispatch queue carries kernel-facing machinery and width/target bookkeeping that a logical isolation domain does not need. Actors are scheduled onto the shared cooperative pool instead. |

**The size comparison that makes the model land:** a `DispatchQueue` is a libdispatch object with its own target queue chain and allocation; a default actor is an object header plus one word plus your properties. That ratio is why "give each cache entry its own actor" is a sentence you can say, and "give each cache entry its own serial queue" is not.

### 1.2 Actors are not threads and not queues

Three negatives to be exact about, because interviewers probe them:

- An actor does **not** own a thread. Between jobs it holds nothing at all.
- An actor does **not** guarantee a *consistent* thread. Successive jobs on the same actor may run on different cooperative-pool threads. (`MainActor` is the exception, by construction.)
- Actor **state** is protected; the *objects it references* are not. That gap is exactly what `Sendable` covers (§4).

---

## 2. How a cross-actor call is lowered

### 2.1 The two paths

For `await someActor.method()`, the compiler emits a call to `swift_task_switch` with the target executor. The runtime then takes one of two paths:

```
   swift_task_switch(resumeFn, context, targetExecutor)
     │
     ├── TARGET == CURRENT EXECUTOR?
     │      └── yes → "fast path": tail-call resumeFn directly.
     │                No enqueue. No atomic on the actor. No thread hop.
     │                Cost ≈ a function call.
     │
     └── no → claim or enqueue:
            CAS on the actor's status word
              ├── was Idle   → mark Running, take over the current thread,
              │                run the job inline (still no hop!)
              └── was Running/Scheduled
                             → push the job onto the intrusive queue,
                               return — the thread goes back to the pool
                               and the job runs when the actor drains
```

Four consequences that matter commercially:

- **`await` on an idle actor from a pool thread usually does not hop threads.** The calling thread "becomes" the actor. This is why the boundary crossing is cheap enough to be acceptable in ordinary code, and why measuring actor overhead with an idle actor under-reports it badly.
- **Contention, not the boundary, is what costs.** The expensive path is the enqueue-and-resume-later one, which only happens when the actor is busy. An actor's cost is therefore a function of *how shared it is*, not of how many `await`s you wrote.
- **Actor hopping is not preemption.** A running job runs to its next suspension point. The queue drains only at suspension or completion.
- **A long synchronous actor method is a lock.** No `await` inside means nothing else can run on that actor for its duration — the one place where actors behave exactly like a mutex, and the reason a 50 ms synchronous actor method is a design defect rather than a slow function.

### 2.2 Hop-elision and `@_optimize`

SIL has a dedicated instruction, `hop_to_executor`, and an optimisation pass that removes redundant ones. Two adjacent calls to the same actor emit one hop, not two. This is why

```swift
await store.a()
await store.b()
```

is cheaper than it looks, but **not** equivalent to one method doing both: the elided hop is the *scheduling*, not the isolation window. Another caller can still interleave between `a` and `b` (deep dive §6.6). Performance and atomicity are separate questions here, and conflating them is a classic review error.

### 2.3 `nonisolated` and `nonisolated(nonsending)`

- `nonisolated` (sync): no executor requirement at all. Compiles to an ordinary function; the compiler statically rejects any reference to isolated mutable state.
- `nonisolated` (async), **historically**: ran on the generic cooperative executor, so calling one from `@MainActor` hopped *off* the main actor and back — two hops, and `Sendable` requirements on the arguments for a function that never needed them.
- `nonisolated(nonsending)` (Swift 6.2): the function inherits the **caller's** executor via an implicit isolated parameter. No hop, no sendability demand. This is why adopting it removes large numbers of spurious `Sendable` diagnostics in app code; under the "approachable concurrency" build mode it becomes the default for unannotated async functions.

### 2.4 Custom executors

`unownedExecutor` is a requirement you may satisfy yourself (Swift 5.9+):

```swift
actor DatabaseWriter {
    private let queue = DispatchSerialQueue(label: "db.write")
    nonisolated var unownedExecutor: UnownedSerialExecutor {
        queue.asUnownedSerialExecutor()
    }
}
```

What this buys, and the legitimate reasons to reach for it:

- **Pinning to a known queue** — required when a C or Objective-C library demands all calls from one specific thread/queue (SQLite handles, Core Data contexts, audio render threads).
- **Interoperating with existing GCD code** without a second serialisation domain layered on the first.
- **Deterministic test executors** — a serial, manually-drained executor makes task interleaving reproducible in tests.

The cost: you have taken over scheduling, so you lose the fast path of §2.1 (every hop is now a real `dispatch_async`), and `checkIsolated()` must be implemented correctly or `assertIsolated()` will lie to you.

---

## 3. `MainActor`: how isolation becomes the main thread

`MainActor` is an ordinary global actor whose executor is a special one wired to the main dispatch queue — i.e. ultimately to the main thread's run loop ([IOS031](../IOS031/revision.md)).

```
    @MainActor code
         │  hop_to_executor %mainActor
         ▼
    MainActorExecutor.enqueue(job)
         │
         ▼
    dispatch_async(dispatch_get_main_queue(), …)   ← or inline if already on main
         │
         ▼
    CFRunLoop drains the main queue between event-handling and drawing
```

Points that follow from this, and that explain real production behaviour:

- **The fast path still applies.** `@MainActor` code calling `@MainActor` code is a direct call. Nothing goes through dispatch. Only the *first* hop onto the main actor from elsewhere enqueues.
- **`await MainActor.run { }` from the main actor does not round-trip through the queue.** It is a same-executor call.
- **Main-actor jobs are interleaved with run-loop work** — touch handling, Core Animation's commit, layout. So main-actor async work competes with frame rendering, and a chain of main-actor continuations can push you past the 16 ms budget without any single one being slow. That is the mechanism behind "my app is janky even though everything is `async`" ([IOS035](../IOS035/revision.md)).
- **`MainActor.assumeIsolated { }`** (6.0+) is a *runtime assertion plus a static permission*: it traps if you are not actually on the main actor, and in exchange lets synchronous main-actor code be called without `await`. It is the correct tool for a synchronous delegate callback that the SDK documents as main-thread-only. `MainActor.run` is the wrong tool there — it enqueues, so it changes timing rather than asserting a fact.
- **`@preconcurrency`** on an imported declaration tells the compiler "this API predates concurrency annotations": sendability violations across it are downgraded to warnings in Swift 5 mode. It is the mechanism that keeps a partially-migrated app compiling, and the thing to look for when a diagnostic seems to appear or vanish depending on which module declared a type.

---

## 4. `Sendable`: checked at compile time, erased at runtime

### 4.1 It is a marker protocol

`Sendable` is declared `@_marker`. The consequences are structural, not cosmetic:

- **No witness table is emitted.** There is no runtime representation, no metadata record, nothing to look up.
- **You cannot test for it at runtime.** `x is Sendable` is not a meaningful question; the conformance exists only in the type checker.
- **It is free.** Adding `Sendable` to a type changes no layout, no ABI, no code. Which is why `Sendable` can be applied retroactively to SDK types across releases without breaking binaries.

The design trade this encodes: **data-race safety is a static property or it is nothing.** A runtime check would mean either a cost on every boundary crossing or a diagnostic that arrives after the race.

### 4.2 Where conformance comes from

| Source | Rule |
|---|---|
| Inferred | Non-public structs/enums whose stored properties are all `Sendable` |
| Explicit, verified | `final class` with only immutable `Sendable` `let`s |
| Implicit, by construction | Every `actor`; every type isolated to a global actor |
| Conditional, automatic | `Array`, `Optional`, `Dictionary`, tuples — `Sendable` iff their elements are |
| Asserted, unverified | `@unchecked Sendable`; `nonisolated(unsafe)` for storage |

Public structs deliberately do **not** infer it: sendability is a promise that constrains every future field you may add, so the language makes you state it.

### 4.3 Region-based isolation (`sending`)

The Swift 5 rule was per-*type*: to cross a boundary, the type must be `Sendable`. That is stricter than the actual safety requirement, which is per-*value*: nobody may still be able to reach it.

Swift 6's isolation regions implement the real rule. The compiler partitions values into regions by reachability and tracks which region each may have been sent to:

```
   let image = makeImage()         // region R1 = {image}
   let box = Box(image)            // merge: R1 = {image, box}   (box references image)
   await actor.consume(box)        // R1 is SENT to actor's region
   image.resize()                  // ERROR: value in a region sent to another
                                   //        isolation domain
```

What this gets you in practice: a non-`Sendable` type can be handed over once, which is the overwhelmingly common case (a parsed model object moving from a parsing actor to the main actor). That is why a large share of early Swift 6 `Sendable` churn simply disappears on newer toolchains — **"upgrade the toolchain" is a legitimate first step in a stalled migration**, and worth saying when asked how you would approach one.

---

## 5. Reentrancy, mechanically

Deep dive §6 states the behaviour. The mechanism is one line of the lowering:

> An actor's status word is released at **every suspension point** inside an isolated function, and re-acquired (or re-enqueued) on resumption.

```
   isolated func f() async {
       read state                 ← actor held
       await g()                  ← RELEASE: status word set back toward Idle;
                                    queued jobs become eligible immediately
       write state                ← RE-ACQUIRE, possibly on a different thread,
   }                                after arbitrary other jobs have run
```

Three things that follow, all of them interview material:

- **Non-reentrant actors were considered and rejected.** Holding the actor across an `await` makes any actor that performs I/O a lock held for the duration of a network round trip, and makes self-re-entry (`a → b → a`) an unbreakable deadlock. Reentrancy trades local reasoning for throughput and deadlock-freedom, deliberately.
- **There is no language-level "do not interleave this" construct.** No `@reentrant(never)`, no actor-held-across-await. You get atomicity only by **not suspending**, which is why "one coarse method" is the design answer and not merely a style preference.
- **Deadlock is still possible** — just not from the actor runtime. `DispatchSemaphore.wait()` inside an isolated method blocks the pool thread *while holding the actor*, so no queued job can ever drain it. Mutual `await` between two actors (`A.x` awaits `B.y` which awaits `A.z`) does not deadlock — reentrancy saves you — but it does produce interleavings most people have not reasoned about.

---

## 6. Version and evolution map

| Era | Change | Why it matters |
|---|---|---|
| Swift 5.5 / iOS 15 | `actor`, `@MainActor`, global actors, `Sendable` | The foundation. **Back-deployed to iOS 13** via the shipped concurrency library (Xcode 13.2+), so "we support iOS 14" is usually an obsolete objection |
| Swift 5.6 | `Sendable` checking tightened; `@preconcurrency` | Migration pain begins; the compatibility valve arrives with it |
| Swift 5.7 | `distributed actor` stabilised; isolation diagnostics improved | The actor model generalised beyond one process |
| Swift 5.9 / iOS 17 | **Custom actor executors**; `assumeIsolated` | Pinning an actor to a known queue becomes possible — the fix for C libraries with thread affinity |
| Swift 5.10 | Full data-isolation diagnostics under `complete` | Last step before 6; global-`var` diagnostics land here |
| **Swift 6** | Data-race safety **errors** in Swift 6 language mode; region-based isolation and `sending` | The big migration. Per-module opt-in |
| Swift 6.1–6.2 | "Approachable concurrency": `nonisolated(nonsending)`, `@concurrent`, default main-actor isolation mode | Makes single-threaded the default again; removes most spurious `Sendable` churn in app code |

How to use this in an interview: don't recite it. Name the **trend** — *the runtime landed first, the compiler then spent several versions learning to prove your code safe, and the newest work makes single-threaded the default so you only pay for concurrency where you asked for it* — then cite two rows. Custom executors (5.9) and region-based isolation (6.0) are the two with the most practical consequence.

Cite exact version numbers sparingly and hedge when unsure; being wrong about a minor version reads worse than "around Swift 5.9".

---

## 7. Public contract vs. implementation detail

Getting this boundary right is what stops a team writing code that breaks each September.

**Contractual — design against these:**
- Actor-isolated mutable state is only accessible from that actor's isolation domain.
- An actor executes at most one job at a time, and releases at every suspension point.
- Actor-isolated code resumes on that actor; `@MainActor` code resumes on the main thread.
- `Sendable` is checked statically and has no runtime representation.
- Actors are `Sendable`; `nonisolated` members may not touch isolated mutable state.
- `Task { }` inherits isolation, priority and task-locals; `Task.detached` inherits none.
- `isSameExclusiveExecutionContext` is what makes same-executor calls synchronous — for custom executors, you must implement it honestly.
- `deinit` is `nonisolated` and cannot `await`.

**Implementation detail — do not depend on these:**
- The specific thread an actor's job runs on (except `MainActor`).
- The order queued jobs drain in among equal priorities.
- Whether a given `await` on an actor actually suspends or hops.
- That a default actor's status is one atomic word, or that the queue is intrusive.
- That `MainActor` is implemented over `dispatch_get_main_queue()`.
- Timings and relative speed of the fast path.
- Whether interleaving occurs at a specific `await` in a specific run.

The usable rule: **reason about isolation and the task tree (contract); never about threads and timing (detail).** A test asserting that two actor calls interleave in a particular order is a flaky test you wrote yourself. Assert *outcomes* — one download occurred, the final value is 2000 — never schedules.

---

## 8. Observing and debugging it

| Question | Tool |
|---|---|
| Is this race real? | **Thread Sanitizer** at runtime, plus `-strict-concurrency=complete` at compile time. They find *different* things; you want both |
| Which actor owns this task, and what is it awaiting? | **Instruments → Swift Concurrency** template; Xcode's Task section in the debug navigator |
| Am I actually on the actor I think I'm on? | `MainActor.assertIsolated()`, `actor.assertIsolated()`, `dispatchPrecondition(condition: .onQueue(.main))` |
| Is an actor a bottleneck? | Instruments: look for many tasks in the *enqueued* state on one actor while pool threads are idle — the signature of over-sharing |
| Did reentrancy cause duplicate work? | Count the effects, not the calls: log at the point of the side effect (one download per URL?) rather than at method entry |
| Is a pool thread blocked while holding an actor? | System Trace: a cooperative thread in a blocking syscall, with the actor's queue growing behind it |
| Where did this unexpected main-thread hop come from? | Look for `nonisolated` async functions called from `@MainActor` (§2.3), and for `Task.detached` |

Three debugging heuristics worth internalising:

**A race that TSan reports but the compiler did not is almost always `@unchecked Sendable` or `nonisolated(unsafe)`.** Grep for both first; they are the only places you told the compiler to stop looking.

**An actor with a growing queue and idle CPU is an over-shared actor,** not a slow one. The fix is to split the state, not to optimise the method.

**A hang with no CPU use, inside actor code, is either an unresumed continuation or a semaphore held on an actor.** Reentrancy rules out the naive actor-deadlock story, so look for the two things that genuinely block.

---

## 9. One worked narrative

**Report.** "Scrolling the feed stutters. Instruments shows the main thread mostly idle, and the image cache actor's queue 40 jobs deep."

**Observation.** The Swift Concurrency instrument shows forty tasks enqueued on one `ImageCache` actor while five cooperative pool threads sit idle. Each job's own duration is ~2 ms. The images are also being *downloaded* more than once per URL — the network instrument shows duplicate requests for identical URLs.

**Diagnosis — two defects, and they are independent.**

```swift
actor ImageCache {
    private var cache: [URL: UIImage] = [:]

    func image(for url: URL) async throws -> UIImage {
        if let hit = cache[url] { return hit }
        let data  = try await download(url)
        let image = decode(data)          // 30 ms, CPU-bound, SYNCHRONOUS on the actor
        cache[url] = image
        return image
    }
}
```

1. **Check-then-await-then-act** (§5, deep dive §6.3): all forty callers run the cache check while the first is parked at the download, so forty downloads start. Data-race free; wrong.
2. **A 30 ms synchronous decode inside an isolated method is a mutex held for 30 ms** (§2.1). The actor cannot interleave during it, so the queue backs up — and the queue is deep precisely *because* of defect 1 generating forty jobs. The symptom is a serialisation bottleneck; the cause is partly a correctness bug.

**Fix.**

```swift
actor ImageCache {
    private enum Entry {
        case inProgress(Task<UIImage, Error>)
        case ready(UIImage)
    }
    private var entries: [URL: Entry] = [:]

    func image(for url: URL) async throws -> UIImage {
        if let entry = entries[url] {                 // no await between check
            switch entry {                            // and claim → atomic
            case .ready(let image):  return image
            case .inProgress(let t): return try await t.value
            }
        }
        let task = Task.detached(priority: .utility) { // decode OFF the actor
            let data = try await download(url)
            return try decode(data)
        }
        entries[url] = .inProgress(task)
        do {
            let image = try await task.value
            entries[url] = .ready(image)
            return image
        } catch {
            entries[url] = nil
            throw error
        }
    }
}
```

One download per URL, and the decode runs on the cooperative pool instead of inside the isolation domain — so the actor only ever does dictionary work and its queue stops accumulating. Note this is a defensible use of `Task.detached`: the point is explicitly *not* to inherit the actor's isolation, which is the one thing it is actually for.

**The senior half of the answer** — four things beyond the fix:

1. **Name the two defects separately.** Candidates who see only the duplicate downloads fix the correctness bug and leave a 30 ms mutex in the hot path; candidates who see only the bottleneck move the decode and ship forty redundant downloads on cellular. The queue depth was a *symptom of both*, and saying so is the answer.
2. **Prefer coarse methods, but keep heavy work out of the domain.** These sound contradictory and are not: do the *state transitions* in one uninterrupted stretch, and push the *expensive, stateless* work outside. The decode never touched `entries`, so it never belonged on the actor.
3. **Make the invariant testable.** Assert the effect, not the schedule: a mock downloader counting requests, N concurrent callers for one URL, assert exactly one request. That test is deterministic and does not depend on anything the model doesn't guarantee (§7). A test asserting interleaving order would be flaky by construction.
4. **Prevent the class, not the instance.** "Check, `await`, act" is invisible in a diff — it reads as ordinary cache code. It belongs on the team's review checklist as an explicit item: *does any `await` sit between a decision and the action based on it?* That is the same shape as the IOS025 lesson about sequential awaits, and for the same reason — both are bugs whose evidence is absent from the code that contains them.
