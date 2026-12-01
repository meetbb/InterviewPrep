# IOS025 — Async/Await and Structured Concurrency: Advanced Reference

Where the deep dive explains how to *use* structured concurrency, this file explains **how it is actually implemented** — what a task is as a data structure, where its stack lives, how the compiler lowers `await` through SIL, how the scheduler decides what runs, and what the ABI commits Apple to.

It also marks the boundary with [IOS026](../IOS026/revision.md) (actor internals and the data-race model), [IOS027](../IOS027/revision.md) (libdispatch underneath) and [IOS021](../IOS021/revision.md) (the Swift compiler pipeline this lowering belongs to).

---

## 1. What a task actually is

A task is not a thread and not a closure. It is a **heap-allocated object** owned by the runtime, holding everything needed to stop and restart a computation.

```
   ┌──────────────────── AsyncTask (heap) ─────────────────────┐
   │ ResumeContext      where to continue (function pointer +   │
   │                    the async context frame)                │
   │ Status flags       running / enqueued / complete,          │
   │                    CANCELLED, escalated, has-children      │
   │ Priority           current (may be escalated above base)   │
   │ ChildList          for structured children                 │
   │ TaskLocals         a linked list, walked parent-ward        │
   │ ExecutorRef        the executor it must run on (actor, MainActor, or generic) │
   │ AsyncContext ───┐  the task's own STACK, in slabs          │
   └─────────────────┼──────────────────────────────────────────┘
                     ▼
         ┌───────────────────────────────┐
         │ frame for loadProfile()       │  ← locals that must survive a suspension
         ├───────────────────────────────┤
         │ frame for fetchUser()         │
         └───────────────────────────────┘
```

Design decisions worth being able to justify:

| Decision | Reason |
|---|---|
| The async stack is **heap-allocated in slabs**, not a thread stack | A thread stack is only valid while the thread is executing you; a suspended task must keep its frames while owning no thread |
| Slabs grow on demand | Async call depth isn't known up front, but most tasks are shallow — so start small (hundreds of bytes) instead of reserving 512 KB |
| Status flags are **one word, updated atomically** | `isCancelled` is read constantly in hot loops; it must be a relaxed atomic load, not a lock |
| Task-locals are a **linked list walked upward** | Reads are rarer than creation; this makes task creation O(1) and inheritance free |
| The executor is a **property of the task** | "Where must this run" is data, so an actor-isolated task can be re-enqueued on its actor without the caller knowing |

**The size comparison that makes the model land:** a thread reserves ~512 KB of stack plus kernel bookkeeping; a task is on the order of hundreds of bytes plus its async frames. That ratio is why "ten thousand concurrent tasks" is a reasonable sentence and "ten thousand threads" is not.

---

## 2. How `await` is lowered

This is Swift's **coroutine splitting**, performed in SIL. The pipeline context is [IOS021](../IOS021/revision.md); here is the part specific to concurrency.

### 2.1 The calling convention

An `async` function does not use the ordinary call convention. It takes an extra **async context pointer** and, instead of returning on the machine stack, it **tail-calls a continuation**:

```
   sync  call:  push frame → body → return value in a register → pop frame
   async call:  allocate context in the task's slab
                → body may return control without a value
                → when complete, TAIL-CALL the caller's continuation
```

Tail-calling matters: it means an arbitrarily long chain of async resumptions does **not** grow the machine stack. Without it, a deeply chained async pipeline would blow the thread stack at resume time.

### 2.2 The split, in SIL terms

```
   before:   func f() async {
                 let a = await g()        // suspension point
                 use(a)
             }

   after (conceptually two entry points sharing one context):
             f.part1:  store locals into context
                       call g, passing "resume at f.part2"
                       return   // the thread is free
             f.part2:  load locals from context
                       bind `a` from the context
                       use(a)
                       call the caller's continuation
```

The compiler must decide, for every local, whether it lives in a register (dead across the suspension) or in the async context (live across it). That analysis is why **adding an `await` can change performance measurably**: more live values across the suspension means a bigger context and more stores/loads.

### 2.3 Things that follow from the lowering

- **`async` is ABI-visible.** Adding `async` to a public function is a **binary-incompatible** change: different convention, different symbol mangling. For a framework author this is a major-version change, not a refactor.
- **`await` with nothing to wait for is nearly free.** If the callee completes without suspending, this is a direct call plus a context store — no scheduling, no thread hand-off. This is what makes "sprinkle `await` everywhere" acceptable in practice.
- **`async` functions cannot be `@inlinable` across modules as freely**, because the split is part of the lowering. (Mechanism; not something to design against.)
- **Reabstraction thunks** appear when an async function is used as a value (stored in a closure, passed to a generic). They show up in stack traces and profiles with `partial apply`/`reabstraction thunk helper` names — recognising them saves confusion when reading a spindump.

---

## 3. The scheduler

### 3.1 Layering on libdispatch

Swift Concurrency does not implement its own kernel-facing scheduler on Apple platforms. It sits on **libdispatch** ([IOS027](../IOS027/revision.md)):

```
   Swift tasks
      │ enqueue(job, on: executor)
      ▼
   Executors
      ├── MainActor executor ────────────▶ the main dispatch queue / run loop → [IOS031]
      ├── Actor executors ───────────────▶ serial, one task at a time per actor → [IOS026]
      └── Global concurrent executor ────▶ COOPERATIVE THREAD POOL
                                               │
                                               ▼
                                        libdispatch workqueue
                                               │
                                               ▼
                                        kernel thread pool (QoS bands)
```

Consequences that are easy to get wrong in an interview:

- **QoS and priority are the same machinery as GCD.** `TaskPriority.high` maps onto dispatch QoS classes; the kernel scheduling bands are shared. There is no second, separate priority system.
- **The main actor is the main thread.** `@MainActor` work is enqueued on the main queue and therefore interleaves with the run loop, touch handling, and Core Animation's commit → [IOS031](../IOS031/revision.md), [IOS035](../IOS035/revision.md). A long `@MainActor` async function drops frames exactly like a long synchronous one.
- **The pool width is ≈ `activeProcessorCount`** and deliberately fixed. GCD widens on blocking; the cooperative pool does not, because its contract is that threads never block.

### 3.2 Priority, escalation, and what is not promised

| Property | Status |
|---|---|
| Children inherit the parent's priority | Guaranteed by the model |
| A high-priority waiter **escalates** the task it awaits | Implemented — the cure for priority inversion |
| Escalation is permanent for that task's lifetime | Observed behaviour; priority is not lowered again |
| Equal-priority tasks run FIFO | **Not** guaranteed |
| A high-priority task preempts a running low-priority one | **No** — tasks are not preempted; they only yield at suspension points |
| Starvation is impossible | **Not** guaranteed. A CPU-bound task that never suspends holds its thread |

The fifth row is the one candidates miss, and it is the essence of "cooperative": the runtime can only reschedule at a suspension point. A tight `while true` loop in a task cannot be taken off its thread. That is why `Task.yield()` exists and why genuinely heavy compute belongs off the cooperative pool.

---

## 4. Cancellation as a data structure

```
   cancel() on a task
     │ 1. atomically set the CANCELLED bit  (idempotent, irreversible)
     │ 2. walk ChildList, recursively set theirs
     │ 3. run any registered cancellation handlers — SYNCHRONOUSLY,
     │    on the calling thread
     └─▶ returns. Nothing was interrupted. Nothing was killed.
```

Properties, stated as invariants:

| Invariant | Implication |
|---|---|
| Cancellation is a **flag**, not a signal | A task must *run* to notice. "Cancelled" never means "stopped now" |
| Irreversible and idempotent | No un-cancel; double-cancel is safe |
| Propagates **down only** | Cancelling a child does not cancel the parent or siblings (a *throwing* child, in a group, is what cancels siblings) |
| `onCancel` runs on the canceller's thread, synchronously | It must not block, and may only touch `Sendable` state. The sharpest edge in the API |
| Cancellation handlers are registered in a list on the task | `withTaskCancellationHandler` is push/pop around the body |

Note the asymmetry worth volunteering: **cancellation flows down the tree; errors flow up.** Two different directions, two different mechanisms, often conflated into one sentence by candidates. Deeper treatment in [IOS030](../IOS030/revision.md).

---

## 5. `async let` vs. task group: what the compiler actually emits

| | `async let` | Task group |
|---|---|---|
| Arity | **Compile-time** | Runtime |
| Child record | Statically known slot in the parent's context | Dynamically managed list |
| Results | Typed, positional, heterogeneous | One homogeneous `ChildTaskResult` type |
| Cleanup | **Compiler-inserted** `cancel` + `await` on every exit path, including `throw` | The `with…` function's `defer`-equivalent awaits all children |
| Delivery | You await a specific child | Completion-ordered sequence |
| Overhead | Lower — no dynamic bookkeeping | Slightly higher |

The practical selection rule: **heterogeneous and fixed ⇒ `async let`; homogeneous and dynamic ⇒ group.** And if you find yourself writing `async let` in a loop, that is the compiler telling you the arity isn't lexical — use a group.

One subtlety worth knowing because it surprises people: `async let` children are **not** required to have started executing by the time you reach the `await`. Binding makes the child *runnable*; the scheduler decides when it runs. Concurrency is therefore permission, not a promise of immediate parallelism.

---

## 6. Version and evolution map

| Era | Change | Why it matters |
|---|---|---|
| Swift 5.5 / iOS 15 | `async`/`await`, `async let`, task groups, actors, `Task` | The foundation. **Back-deployed to iOS 13** via a shipped concurrency library (Xcode 13.2+) — so the "we support iOS 14" objection is usually obsolete |
| Swift 5.6 | `Sendable` checking tightened; `any` existentials | Migration pain begins in earnest |
| Swift 5.7 | `Clock`/`Duration`: `Task.sleep(for: .seconds(1))` | Replaces nanosecond integer APIs; testable time |
| Swift 5.9 / iOS 17 | `withDiscardingTaskGroup`, custom actor executors | Fixes unbounded-group memory; lets you pin an actor to a known queue |
| Swift 5.10 | Full data-isolation diagnostics under strict checking | The last step before 6 |
| **Swift 6** | Data-race safety **on by default** in Swift 6 language mode; isolation regions / `sending` | Many races become compile errors. Opt in per module — this is the big migration |
| Swift 6.1–6.2 | "Approachable concurrency": `nonisolated(nonsending)`, `@concurrent`, default-main-actor isolation mode | Reduces spurious `Sendable` churn in app code by making single-threaded-by-default the norm and offloading explicit |

How to use this in an interview: don't recite it. Name the **trend** — *the runtime landed first, then the compiler spent several versions learning to prove your code safe, and the most recent work is about making the default feel single-threaded so you only pay for concurrency where you asked for it.* Then cite two rows. That reads as someone who has lived through the migration rather than read a changelog.

Cite exact version numbers sparingly and hedge when unsure; being wrong about a minor version is a worse look than saying "around Swift 5.9".

---

## 7. Public contract vs. implementation detail

Getting this boundary right is what stops a team writing code that breaks each September.

**Contractual — design against these:**
- An `async` function may suspend only at an `await`; between suspension points, execution is uninterrupted on one thread.
- A structured child cannot outlive its scope. Period.
- Cancellation propagates to all descendants; it is cooperative and a task must check.
- Errors from a child surface at the parent's await; a throwing group cancels remaining children.
- Actor-isolated code resumes on that actor; `@MainActor` code resumes on the main thread.
- A continuation must be resumed exactly once.
- `Task {}` inherits isolation, priority and task-locals; `Task.detached` inherits none.
- Priority propagates down and is escalated when a higher-priority task awaits a lower one.

**Implementation detail — do not depend on these:**
- The specific thread any non-isolated code resumes on.
- Pool width, and that it equals `activeProcessorCount`.
- Ordering between equal-priority tasks; whether `async let` children have begun before you await them.
- That Swift Concurrency sits on libdispatch (true today; an implementation choice).
- Async-stack slab sizes, task object layout, symbol names in backtraces.
- How many threads a given workload will actually use.
- Whether a given `await` suspends.

The usable rule: **reason about isolation and the tree (contract); never about threads and timing (detail).** Any test that asserts an ordering the model doesn't guarantee is a flaky test you wrote yourself.

---

## 8. Observing and debugging it

| Question | Tool |
|---|---|
| What tasks exist, what are they awaiting, what's the tree? | **Instruments → Swift Concurrency** template (Task Forest view) |
| Which tasks are alive right now, and their hierarchy? | Xcode debugger: the **Task** section in the debug navigator; `swift_task_*` in LLDB |
| Is my pool saturated / are threads blocked? | Instruments System Trace + Swift Tasks; look for all pool threads in a blocking syscall |
| Did I leak a continuation? | Debug builds log *"… leaked its continuation"* — `withChecked…` only |
| Am I on the main actor when I think I am? | `MainActor.assertIsolated()`, `dispatchPrecondition(condition: .onQueue(.main))` |
| Is a race real? | **Thread Sanitizer** (runtime), plus `-strict-concurrency=complete` (compile time). They find *different* things and you want both |
| Why is my UI janky despite async? | Instruments Time Profiler on the main thread — async does not make main-actor work cheap → [IOS035](../IOS035/revision.md) |

Two debugging heuristics worth internalising:

**A hang with no CPU use is a continuation that was never resumed**, or a mutual `await` between two actors. Start by looking for a `withUnsafeContinuation` and for an actor method that awaits another actor which awaits back.

**A hang with full CPU use on every pool thread is a blocked or spinning cooperative pool.** Check for semaphores, synchronous I/O, and CPU-bound loops in async code — the §3.3 forbidden list in the deep dive.

---

## 9. One worked narrative

**Report.** "The feed screen takes 4 seconds to appear. Networking says each of the five endpoints responds in under 400 ms."

**Observation.** Instruments' Swift Tasks view shows a single task chain: five sequential suspensions, each ~400–900 ms, strictly one after another. No fan-out in the task forest.

**Diagnosis.** The code was:

```swift
let profile  = try await api.profile()
let feed     = try await api.feed()
let badges   = try await api.badges()
let settings = try await api.settings()
let promos   = try await api.promos()
```

`await` is not concurrency. Five independent calls, awaited in sequence, cost the **sum**. The "async rewrite" removed the callback nesting and *also* removed the `DispatchGroup` that had been giving the old code its parallelism — a very common regression during migration, because the new code looks more modern while being strictly slower.

**Fix.**

```swift
async let profile  = api.profile()
async let feed     = api.feed()
async let badges   = api.badges()
async let settings = api.settings()
async let promos   = api.promos()
return Feed(try await profile, try await feed, try await badges,
            try await settings, try await promos)
```

≈900 ms, the slowest endpoint, instead of 4 s.

**The senior half of the answer** — three things beyond the fix:

1. **Failure semantics changed and that is a product decision.** `async let` with five `try await`s is now all-or-nothing: one failing endpoint throws and the screen shows nothing. If promos are decorative, they should not be able to fail the feed — make that child non-throwing (`try?`, or a `Result`) so a partial render is possible. The fast version is only correct once someone has decided what "partially loaded" means.
2. **Prevent the regression, don't just fix it.** Add a test that asserts wall-clock duration is closer to max than to sum using a mock client with controlled delays. Without it, the next refactor re-serialises it silently.
3. **The general lesson for review.** A sequence of `await`s on independent work is a performance smell that is *invisible* in a diff — it looks like clean modern code. Worth an explicit item on the team's review checklist: *"are these awaits actually dependent on each other?"*
