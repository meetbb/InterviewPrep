# IOS025 — Swift Concurrency: Revision

A quick recap, for after you've read [deep-dive.md](./deep-dive.md). If you haven't read that yet, start there — this file is a reminder, not an explanation.

Practice programs: `Practice/swift-concurrency-programs.csv` → start with `SWC001`–`SWC003`, then `SWC010`, `SWC012`, `SWC020`, `SWC021`, `SWC022`.

---

## The problem, in four sentences

Your app has one **main thread**, and it's the only one allowed to touch the UI. It has about 16 milliseconds to draw each frame (8ms on a 120Hz screen).

If you give it slow work, it can't draw or respond until that work finishes — that's a frozen screen. Occupying a thread while doing nothing useful is called **blocking**, and avoiding it is what this whole topic is about.

So slow work has to happen somewhere else. But then it can't *return* its answer the normal way, because returning would mean waiting, and waiting would mean blocking. It has to deliver the answer **later**. Callbacks were the old way of doing that. `async`/`await` is the new way.

## What was wrong with callbacks

Seven things, and `async`/`await` fixes all of them:

1. Each step nests inside the last, so the code drifts right and stops looking like the simple sequence it is.
2. You forward every error by hand, at every level.
3. You can **forget to call `completion`** and the caller waits forever. Nothing warns you.
4. You can call it twice. Nothing warns you about that either.
5. No `return`, no `throw`, no `try`/`catch`, no useful `defer`, no loops over async work.
6. You have to remember `DispatchQueue.main.async` yourself before touching the UI.
7. Cancelling means whatever bespoke mechanism each API happened to invent.

## async / await

```swift
func loadProfile(id: String) async throws -> Profile {
    let user   = try await fetchUser(id)
    let avatar = try await fetchAvatar(user.avatarURL)
    return Profile(user, avatar)
}
```

**`async`** on the signature means: *this function might pause partway through.* Like `throws`, it spreads — you can only call an `async` function from another `async` function, or from a bridge like `Task { }` / SwiftUI's `.task { }`.

**`await`** at the call site means: *it might pause here; carry on when the answer arrives.* You must write it every time, so every pause point is visible in the source.

## The key idea: suspending is not blocking

When an `async` function hits an `await` and the answer isn't ready, it **gives its thread back**. The thread goes off and runs other code. Your function is set aside, using no worker at all, and gets picked back up when the answer arrives. That's **suspension**.

- **Blocking** — the worker stands there holding your job, doing nothing. Wasted.
- **Suspending** — your job is set aside, the worker does something useful, your job resumes later.

**The cashier.** One cashier, one queue. There's no price tag on your item, so they ring the stockroom. A *blocking* cashier holds the phone and waits — the queue stops dead. A *suspending* cashier sets your basket aside, serves the next customer, and finishes your transaction when the stockroom calls back. Same cashier, same phone call, completely different throughput.

Two consequences:

- Your half-finished state (local variables) is stored with your task, not on the thread — which is why `user` is still correct on the line after an `await`.
- You may **resume on a different thread** than you suspended on. For UI code, put **`@MainActor`** on the type and Swift guarantees you resume on the main thread — which is why there's no `DispatchQueue.main.async` anywhere in modern code.

The system keeps only about as many background threads as you have CPU cores. That's plenty, because suspended work holds no thread. It also means you can't get **thread explosion** (GCD's problem, where blocked workers make the system create more and more threads).

## `await` is not concurrency

```swift
let user   = try await fetchUser(id)      // 1 second
let avatar = try await fetchAvatar(url)   // 1 second
let posts  = try await fetchPosts(id)     // 1 second
// total: 3 seconds
```

`await` means "wait for this." Three waits in a column take as long as all three added together. What `await` bought you was *not blocking* and readable code — not speed.

**Ordering food.** Order your dish, wait, eat; then your friend orders theirs, waits, eats — an hour for three dishes. Or all three of you order at the start and everything arrives in twenty minutes. The kitchen didn't change. What changed is *when you started each order relative to when you waited for it.*

To get concurrency you must **start everything before waiting for anything.**

## `async let`

```swift
async let user  = fetchUser(id)      // starts now, does NOT wait
async let posts = fetchPosts(id)     // starts now, does NOT wait
return Profile(try await user, try await posts)   // now wait for both
```

- `let x = await f()` → start it and wait **right now**.
- `async let x = f()` → start it and wait **later**, when you write `await x`.

That's the whole difference. Total time becomes the **slowest** one instead of the **sum**.

**The mistake everyone makes once:** awaiting a binding before creating the next one. That's placing an order, standing there until the food arrives, then placing the second order — modern syntax, identical slow behaviour. Create all the bindings first, then await.

**Use `async let`** when you know how many things you're starting while writing the code. **Use a task group** (`withThrowingTaskGroup` + `group.addTask`) when the count is decided at runtime — and remember group results arrive **in completion order, not the order you added them**, so carry an identifier with each result.

## Structured vs unstructured

**Structured** means: concurrent work started inside a function is a **child** of that function, and the function cannot finish while its children are still running. Even if you forget to await one, Swift cancels it and waits for it before returning.

A function's braces are a boundary in time again — the same guarantee ordinary functions always gave you, which traditional threads destroyed.

**Three colleagues.** You send three people to the archive and wait at your desk until all three are back. So: you know when it's all done (nobody forgotten in the building); if the job's called off you can call everyone back; if one hits a locked door you find out and can recall the others. The unstructured version is sending someone off and then **going home** — they're still in the building, nobody's waiting for them, and there's nobody to hand the document to.

The three guarantees:

1. **A child can't outlive its scope.** The function waits for all children before returning.
2. **Cancellation travels down.** Cancel once at the top; every descendant is cancelled.
3. **Errors travel up.** A child's error surfaces in the parent; in a task group it also cancels the siblings.

**Why it matters in a real app.** The user starts loading a profile screen and taps Back 1.5 seconds in. Without structure, the downloads finish on their mobile data, the image decoding burns battery, and completion handlers update a view model for a screen that no longer exists. With structure, `.task { }` cancels on disappear and that flows down to every child request. One tap, and the whole tree unwinds.

That's why `.task { }` beats `onAppear { Task { } }` — the first cancels itself, the second doesn't.

## Unstructured: `Task { }`

`async let` and `addTask` only work inside an `async` function. Something has to get you *into* async code from a button handler, and that's `Task { }`:

```swift
Button("Refresh") {
    Task { await model.refresh() }
}
```

A `Task { }` has **no parent**, so none of the three guarantees apply: nobody waits for it, nobody cancels it, nobody catches its errors. It's an escape hatch — use it at the **edges** where sync code meets async code, not in the middle of async code. In SwiftUI prefer `.task { }`.

`Task { }` **inherits** the actor it was written in (inside a `@MainActor` class, it runs on the main thread). `Task.detached { }` inherits **nothing**. Detached doesn't mean "faster" — it means "context-free," and you rarely want it.

If you need a `Task { }` to be cancellable, hold it in a property, `cancel()` the old one before starting a new one, and cancel in `deinit`.

## Cancellation is a request, not a command

`cancel()` sets a flag. It does not stop, interrupt, or kill anything. A loop that never checks the flag runs to completion.

```swift
for i in 0..<1_000_000 {
    if Task.isCancelled { return }     // without this, cancelling does nothing
    heavyWork(i)
}
```

The good news: **system `async` APIs check for you.** `URLSession`'s async methods and `Task.sleep` throw `CancellationError` when cancelled. You only need explicit checks in long loops of your own work.

Also: **check again after every `await`.** While you were suspended, the user may have typed another character or left the screen.

## Working with older code

To `await` something that only offers a completion handler, wrap it in a continuation:

```swift
func fetchUser(_ id: String) async throws -> User {
    try await withCheckedThrowingContinuation { continuation in
        fetchUserOldStyle(id) { result in
            continuation.resume(with: result)
        }
    }
}
```

**Resume exactly once.** Twice crashes. Zero times means your function suspends and is never woken — a permanent hang with a spinner on screen and no error anywhere. Always use the `Checked` version; it reports both mistakes in the debug console.

Migrate upward: wrap the lowest-level callback APIs first, then convert their callers.

## The one trap

While you're suspended, other code runs — that's the point. So anything you checked *before* an `await` may have changed *after* it.

The classic case: a cache that checks "is it here?", awaits a download, then stores the result. Two callers at once produce two downloads, because the second one checks the cache while the first is still away downloading.

**The fridge.** You check: no milk. You walk to the shop. Your flatmate comes in, checks, still no milk — you haven't come *back* yet — so they go too. You both come home with milk. Nobody did anything unsafe; the decision and the action were separated by a trip to the shop, and the fridge recorded only *results*, never *intentions*. The fix is a note on the door, pinned before you leave.

> If you check something, then `await`, then act on what you checked — look closely.

## Quick answers

- **Why does Swift Concurrency exist?** Slow work can't block the main thread, so it can't return its answer normally. Callbacks were the old way to deliver later; they lost `return`, `throw`, error propagation, and any guarantee a result arrives.
- **What does `await` do?** Marks a point where the function may pause and **give its thread back**, resuming when the answer arrives.
- **Does `await` make things parallel?** No. Sequential awaits are sequential.
- **What does `async let` do?** Starts work immediately and lets you wait for it later, so several things overlap. Time becomes the max, not the sum.
- **Structured vs unstructured?** Structured work is a child of a scope that must wait for it, cancels it, and receives its errors. Unstructured (`Task { }`) has no parent and gets none of that.
- **Does `cancel()` stop my code?** No. It sets a flag. System APIs check it; your loops must check it themselves.
