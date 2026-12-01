# Swift Concurrency — From the Beginning

This file assumes you have built iOS apps but have never thought carefully about what happens underneath them. It builds up from one thing you have definitely seen, and nothing is assumed along the way. Read it top to bottom; each section needs the one before it.

---

# Part 1 — The problem

## 1.1 Start with something you have already seen

You tap a button in your app. The screen freezes. The spinner stops spinning, scrolling stops responding, and nothing happens for a second or two. Then everything springs back to life and the data appears.

You have probably also written the code that *avoids* that freeze, maybe without thinking too hard about why it works:

```swift
URLSession.shared.dataTask(with: url) { data, response, error in
    DispatchQueue.main.async {
        self.name = parseName(data)
    }
}.resume()
```

Swift Concurrency is a replacement for that second piece of code. But it will not make any sense until you understand what the freeze in the first paragraph actually *is*. So let's start there, because everything in this file follows from it.

## 1.2 What a thread is

A **thread** is a worker that executes your code, one line after another.

That's genuinely all it is. If you have one thread, you have one worker, and it can only be doing one thing at any moment. Line 1, then line 2, then line 3.

Your app is given one thread to start with, called the **main thread**. It is the only thread allowed to touch the user interface — to read a label, set a colour, or draw anything on screen. That rule exists because UIKit and SwiftUI are not built to survive two workers editing the same view at the same time.

## 1.3 Why the app freezes

The main thread has a lot to do. It handles your taps, runs your view code, and redraws the screen — 60 times a second on most devices, 120 on a ProMotion display.

Sixty frames a second means the main thread has about **16 milliseconds** to finish all its work for one frame. At 120 frames a second, about 8 milliseconds.

Now imagine you ask the main thread to download a file that takes two seconds:

```swift
// On the main thread. Please don't do this.
let data = try Data(contentsOf: url)   // takes 2 seconds
self.name = parseName(data)
```

For those two seconds, the main thread is sitting inside `Data(contentsOf:)` waiting for the network. It is one worker, and it is busy. It cannot handle your taps. It cannot draw a frame. That is the freeze — about 120 frames that never got drawn.

Notice this is not a bug or a mistake in the framework. It's just one worker being occupied.

There is a word for "occupying a thread so that it cannot do anything else": **blocking**. The main thread was *blocked* for two seconds.

> **Remember this word.** Blocking is the villain of this entire story. Almost every rule in Swift Concurrency exists to avoid it.

So we have our first rule, and it's one you have probably already internalised: **never block the main thread.**

## 1.4 The obvious fix, and the real problem hiding behind it

If the main thread shouldn't do slow work, do the slow work on a different thread. Fine. That's what `DispatchQueue.global().async { }` has always been for.

But now a new problem appears, and this one is the actual problem that Swift Concurrency was invented to solve:

> **How does the answer get back to you?**

Think about how a normal function hands you an answer. It returns it:

```swift
func addTwo(_ x: Int) -> Int {
    return x + 2        // the answer comes back here
}
let result = addTwo(3)  // and lands here
```

The crucial detail: `addTwo` **does not return until it has the answer**. The line `let result = addTwo(3)` does not finish until the value exists. That's how every normal function you have ever written behaves.

Now try to write a function that fetches a name from the network and returns it:

```swift
func loadName() -> String {
    // start a download on another thread...
    // ...and then what? We have to return a String right now.
}
```

You are stuck. To return the `String`, the function has to still be running when the download finishes. But if it stays running, it's sitting there waiting — which means it's **blocking** the thread it's on. The exact thing we're trying to avoid.

So a function that does slow work *cannot* return its answer the normal way. It has to deliver the answer **later**, somehow.

**That "somehow" is the whole subject.** Callbacks were the old answer. `async`/`await` is the new answer. Everything else in this file is detail on top of that one sentence.

---

# Part 2 — The old answer, and what was wrong with it

## 2.1 Callbacks

The old solution: don't return the answer. Instead, take a closure, and call it when the answer arrives.

```swift
func loadName(completion: @escaping (String) -> Void) {
    URLSession.shared.dataTask(with: url) { data, _, _ in
        completion(parseName(data))     // here's your answer, later
    }.resume()
}
```

This works. It genuinely works, and millions of lines of shipped iOS code do exactly this. But it has problems that go beyond style, and they're worth seeing in a realistic example rather than a one-liner.

## 2.2 Our running example

Here's the example we'll use for the rest of the file. A profile screen needs three things:

1. the user's details,
2. their avatar image (the URL for it comes from the user details),
3. their recent posts.

Written with callbacks, loading all three looks like this:

```swift
func loadProfile(id: String, completion: @escaping (Result<Profile, Error>) -> Void) {
    fetchUser(id) { userResult in
        switch userResult {
        case .failure(let error):
            completion(.failure(error))
        case .success(let user):
            fetchAvatar(user.avatarURL) { avatarResult in
                switch avatarResult {
                case .failure(let error):
                    completion(.failure(error))
                case .success(let avatar):
                    fetchPosts(id) { postsResult in
                        switch postsResult {
                        case .failure(let error):
                            completion(.failure(error))
                        case .success(let posts):
                            DispatchQueue.main.async {
                                completion(.success(Profile(user, avatar, posts)))
                            }
                        }
                    }
                }
            }
        }
    }
}
```

Take a moment to actually look at that. Now let's name what's wrong with it, because each problem is fixed by a specific feature later on.

## 2.3 What's wrong with it

**The shape.** Each step nests inside the previous one. Three steps means three levels of indentation. Five steps means five. The code drifts to the right and the structure stops reflecting what you're doing, which is actually a simple sequence: get the user, then the avatar, then the posts.

**Errors are relayed by hand.** Count the `completion(.failure(error))` lines — there are three identical ones. Every level has to catch its own failure and pass it up manually. If you forget one, that error vanishes silently and the caller's completion is never called at all.

**You can forget to call `completion`, and nothing warns you.** This is the worst one. Look at the inner-most block. If someone later adds an early `return` in there, or forgets a branch, then `completion` never gets called. The caller sits there forever with a spinner on screen, waiting for an answer that will never come. The compiler cannot help you, because as far as Swift is concerned `loadProfile` returns `Void` and it returned just fine.

**You can also call it twice**, which usually means the UI updates twice or a `continuation`-style assumption breaks. Again, no warning.

**You lose the normal language features.** You cannot `return` a value. You cannot `throw`. You cannot use `try`/`catch`. `defer` is useless because the function exits long before the work finishes. You cannot write a `for` loop over async work without recursion or a `DispatchGroup`.

**You have to remember to get back to the main thread yourself.** See that `DispatchQueue.main.async` buried at the bottom? If you forget it, you're updating the UI from a background thread. Sometimes that works. Sometimes it corrupts the view or crashes, often in a completely different part of the app. Nothing checks this for you.

**Cancelling is bespoke.** If the user navigates away mid-load, how do you stop it? Every API invents its own mechanism — a flag you check, a token you hold, a `URLSessionTask` you keep a reference to. There's no general answer.

Hold on to that list. The rest of this file is, essentially, Swift fixing those seven things one at a time.

---

# Part 3 — The new answer: async/await

## 3.1 The same function, rewritten

Here is the entire `loadProfile` from above, written with Swift Concurrency:

```swift
func loadProfile(id: String) async throws -> Profile {
    let user   = try await fetchUser(id)
    let avatar = try await fetchAvatar(user.avatarURL)
    let posts  = try await fetchPosts(id)
    return Profile(user, avatar, posts)
}
```

That is the same work. Three network calls, errors handled, result returned.

Before explaining how it works, just notice what happened to our list of problems. There's no nesting. There's no manual error forwarding — `try` does it. You cannot forget to deliver a result, because the function has to `return` something or `throw`. You get `return`, `throw`, `try`/`catch` and `defer` back. And there's no `DispatchQueue.main.async` to remember, for reasons we'll get to.

## 3.2 What the two new keywords mean

Only two things are new here. Let's take them one at a time.

**`async` in the signature** means: *this function might need to pause partway through.*

```swift
func loadProfile(id: String) async throws -> Profile
//                          ^^^^^ "I might pause"
```

It's a promise about behaviour, written into the type. And like `throws`, it spreads: if a function is `async`, the only places you can call it from are other `async` functions (and a couple of special bridges we'll cover in Part 7). You cannot call it from an ordinary synchronous function. That restriction is deliberate and we'll see why shortly.

**`await` at the call site** means: *this is a place where the function might pause. Carry on from here once the answer arrives.*

```swift
let user = try await fetchUser(id)
//             ^^^^^ "might pause right here"
```

You are required to write `await` every single time you call an `async` function. It's not optional sugar. Swift wants every pause point visible in the source, and in Part 8 you'll see a class of bug that exists purely because of pausing — being able to see every pause in the code is how you find it.

And that's it. `async` on the declaration, `await` at the call. Those two keywords are the feature.

## 3.3 The one idea that makes it all work

Here's the question you should be asking: *if the function pauses while waiting for the network, isn't it blocking the thread? Isn't that the exact thing we said never to do?*

No. And understanding why not is the single most important thing in this document.

When an `async` function hits an `await` and the answer isn't ready yet, it does something a normal function cannot do: **it gives the thread back.**

Not "holds the thread and waits." Gives it back. The thread is now completely free to go and run other code — other parts of your app, other downloads, drawing the next frame. Your function is set aside, inert, not occupying any worker at all. When the network answer arrives, your function is picked back up and continues from exactly where it stopped.

The technical word for this is **suspension**. Your function *suspends*, and later *resumes*.

So there are two completely different ways of waiting, and the whole design rests on the difference:

- **Blocking** — the worker stands there holding your work, doing nothing, until the answer comes. The worker is wasted.
- **Suspending** — your work is set aside, the worker goes off and does something useful, and your work is picked up again when the answer is ready.

## 3.4 The cashier

Picture a shop with one cashier and a queue of customers.

You get to the front, and there's no price tag on your item. The cashier has to ring the stockroom to ask for the price.

**The blocking cashier** stands at the till holding the phone to their ear, waiting. The queue behind you does not move. Nobody gets served. The cashier is physically present but producing nothing for everyone else. This is what `Data(contentsOf:)` on the main thread does — one worker, stuck, and your frames are the queue.

**The suspending cashier** puts your basket to one side, says "I'll call you back up when stockroom replies," and starts serving the next customer. The queue keeps moving. When the stockroom calls back, the cashier finishes your transaction from where it left off — your basket is still there, your half-finished total is still on the till.

Same single cashier. Same single phone call taking the same amount of time. Completely different throughput, because the waiting no longer occupies the worker.

Two places this analogy is worth pushing on, because both correspond to something real:

**Your basket has to go somewhere.** When the cashier sets your transaction aside, the half-finished state — what you'd scanned so far, the running total — has to be stored somewhere other than the till. In the code, the same thing is true: when your function suspends, its local variables (`user`, in our example, which already exists when we're awaiting `fetchAvatar`) have to be stored somewhere other than the thread. Swift keeps them in a little storage area belonging to your task, and hands them back when you resume. This is why `user` is still correct on the next line.

**It might not be the same cashier.** If the shop has three cashiers and one of them is free when the stockroom calls back, that one can finish your transaction. In the code: when your function resumes, it may be running on a **different thread** than before. We'll come back to this in 3.6, because it has a consequence.

## 3.5 Where does the thread come from?

Your app doesn't just have the main thread. The system keeps a small pool of background threads ready for `async` work — roughly as many as your device has CPU cores, so maybe 6 on a modern iPhone.

Six threads doesn't sound like many. But remember: a suspended function isn't using a thread at all. So those six threads can be shepherding hundreds or thousands of in-flight operations, because at any moment the vast majority of those operations are suspended, waiting on a network or a disk, holding nothing.

This is a genuinely different model from what came before. If you start 200 downloads with `DispatchQueue.global().async` where each one *blocks* while waiting, the system sees 200 stuck workers and responds by creating more and more threads — each with its own memory for its stack. That's a well-known problem with a name: **thread explosion**. With suspension it simply cannot happen, because waiting doesn't consume a worker in the first place.

## 3.6 The consequence: you can change threads mid-function

Since you may resume on a different thread than you suspended on, this is true:

```swift
func example() async throws {
    print(Thread.current)       // maybe thread 5
    try await Task.sleep(for: .seconds(1))
    print(Thread.current)       // maybe thread 2. Totally normal.
}
```

In practice this almost never bothers you, but there's one case where it matters a lot: **UI code**.

UI must run on the main thread. So how does Swift know to put you back there? With an annotation:

```swift
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published var profile: Profile?

    func load(id: String) async {
        profile = try? await loadProfile(id: id)   // back on the main thread here
    }
}
```

`@MainActor` on the type means "all of this runs on the main thread." Now when `load` suspends at the `await` and later resumes, Swift guarantees it resumes **on the main thread**. Setting `profile` is safe, and there's no `DispatchQueue.main.async` anywhere.

This is the fix for problem number six from our list. Previously "am I on the main thread?" was something you had to track in your head. Now it's written on the type, and the compiler checks it.

(There's a lot more to say about `@MainActor` and actors generally — that's a separate concept, and it's genuinely the next thing you should learn after this file. For now: `@MainActor` means main thread, put it on your view models, and the compiler will tell you when you've got it wrong.)

## 3.7 Checkpoint — you can already use this

Stop here for a second, because with just what's above you can write real app code. Here's a complete SwiftUI screen:

```swift
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published var profile: Profile?
    @Published var errorMessage: String?

    func load(id: String) async {
        do {
            profile = try await loadProfile(id: id)
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}

struct ProfileView: View {
    @StateObject private var model = ProfileViewModel()
    let userID: String

    var body: some View {
        Group {
            if let profile = model.profile {
                ProfileDetails(profile: profile)
            } else if let message = model.errorMessage {
                Text(message)
            } else {
                ProgressView()
            }
        }
        .task {
            await model.load(id: userID)
        }
    }
}
```

`.task { }` is SwiftUI's door from ordinary code into `async` code — it's how you call an `async` function when the view appears. (It does something else useful too, which we'll get to in Part 6.)

That screen never freezes, handles its errors, and has no thread management in it anywhere. If you only ever learn the material up to this point, you can already write better code than the callback version.

Everything from here on is about doing **more than one thing at a time**.

---

# Part 4 — Doing several things at once

## 4.1 A surprise: what we wrote is not concurrent

Look at our function again, and this time think about timing:

```swift
func loadProfile(id: String) async throws -> Profile {
    let user   = try await fetchUser(id)          // 1 second
    let avatar = try await fetchAvatar(user.avatarURL)  // 1 second
    let posts  = try await fetchPosts(id)         // 1 second
    return Profile(user, avatar, posts)
}
```

How long does this take? **Three seconds.**

```
   fetchUser    ████████
   fetchAvatar          ████████
   fetchPosts                   ████████
                ─────────────────────────▶ 3 seconds
```

Each `await` means "stop here until this is done." So the second call doesn't even start until the first has finished. The three calls happen strictly one after another.

This surprises almost everyone, so let me say it as plainly as I can:

> **`await` is not concurrency.** `await` means "wait for this." Waiting for three things one after another takes as long as all three added together.

What `await` gave us in Part 3 was *not* speed. It was the ability to wait **without blocking a thread**, and code that reads like ordinary code. Those are big wins. But the three downloads are still sequential.

## 4.2 Does it have to be sequential?

Look at the dependencies between our three pieces of work:

- `fetchUser(id)` — needs only the id. Can start immediately.
- `fetchAvatar(user.avatarURL)` — needs the URL, which comes from the user. **Must** wait for `fetchUser`.
- `fetchPosts(id)` — needs only the id. Can start immediately.

So `fetchAvatar` genuinely has to wait. But `fetchPosts` doesn't — we made it wait for no reason at all. It only needs `id`, which we had before the function even started.

This is worth checking in your own code, because it's extremely common and completely invisible when you read the file. A column of `await` lines looks tidy and modern. It can also be three times slower than necessary.

## 4.3 Think about ordering food

You sit down with two friends and you each want a different dish.

**One way:** you order your dish, wait for it to arrive, eat. Then your friend orders theirs, waits, eats. Then the third person orders. If each dish takes 20 minutes, you're there an hour.

**The other way:** all three of you order at the start. The kitchen cooks all three at once. Twenty minutes later, three dishes arrive.

Nothing about the kitchen changed. The *cooking* took 20 minutes either way. What changed is **when you started each request relative to when you waited for it.**

That's the whole idea. To do things concurrently you have to **start them all before you wait for any of them.**

## 4.4 `async let` — ordering everything up front

`async let` is how you start work without waiting for it yet:

```swift
func loadProfile(id: String) async throws -> Profile {
    async let user  = fetchUser(id)      // starts now. Does NOT wait.
    async let posts = fetchPosts(id)     // starts now. Does NOT wait.

    let avatar = try await fetchAvatar(try await user.avatarURL)

    return Profile(try await user, avatar, try await posts)
}
```

Let's read that slowly, because the behaviour of those first two lines is the point.

**`async let user = fetchUser(id)`** starts the fetch and immediately moves to the next line. It does not pause. There's no `await`, so there's no waiting. Think of it as placing an order.

**`async let posts = fetchPosts(id)`** does the same. Now both downloads are in flight simultaneously.

**`try await user`** is where we actually collect the result. *Now* we wait — but by this point the download has already been running, so we wait for whatever is left of it rather than all of it.

Timing:

```
   fetchUser    ████████
   fetchPosts   ████████            ← started at the same time
   fetchAvatar          ████████    ← genuinely had to wait for user
                ─────────────────▶ 2 seconds instead of 3
```

And if `fetchAvatar` hadn't depended on `user`, all three would overlap and the whole thing would take one second — the duration of the *slowest* one, not the sum of all of them.

So:

| | what it means |
|---|---|
| `let x = await f()` | start it, and wait right now |
| `async let x = f()` | start it, and wait later (when you write `await x`) |

That's the entire difference, and it's the answer to "what difference does `async let` make."

## 4.5 The mistake everyone makes once

This looks like it uses `async let`, and it is completely sequential:

```swift
async let user = fetchUser(id)
let u = try await user                 // ← waited immediately

async let posts = fetchPosts(id)       // ← only starts now
let p = try await posts                // ← waited immediately
```

You placed an order, stood there until the food came, *then* placed the second order. The syntax is modern and the behaviour is identical to the slow version.

The rule: **create all your `async let` bindings first, then await them.** If an `await` appears between two `async let` lines, stop and check whether it needed to.

## 4.6 When `async let` doesn't fit

`async let` works when you know, while writing the code, exactly how many things you're starting — two, three, five. You write one line per piece of work.

But what if the count is decided at runtime?

```swift
// Download thumbnails for however many posts we got back.
// Could be 3. Could be 200. We don't know while writing the code.
```

You can't write `async let` in a loop — each one would be a separate variable that dies at the end of its iteration. For this, Swift has **task groups**:

```swift
func thumbnails(for posts: [Post]) async throws -> [UUID: UIImage] {
    try await withThrowingTaskGroup(of: (UUID, UIImage).self) { group in

        for post in posts {
            group.addTask {                              // one piece of work per post
                (post.id, try await renderThumbnail(post))
            }
        }

        var result: [UUID: UIImage] = [:]
        for try await (id, image) in group {             // collect them as they finish
            result[id] = image
        }
        return result
    }
}
```

Two things to notice, and then we'll leave groups alone:

**`group.addTask { }`** adds one piece of concurrent work. Called in a loop, it starts as many as you need. This is `async let`'s dynamic cousin.

**The `for try await` loop collects results as they complete** — which means **not in the order you added them**. A thumbnail that renders quickly arrives before a slow one, regardless of position in the array. That's why the example returns `(post.id, image)` tuples and builds a dictionary: if you need to know which result belongs to which input, you have to carry the identifier along with it. Relying on array order here is a real bug that people hit.

For now, that's enough: **`async let` for a fixed, known number of things; a task group when the number is decided at runtime.**

---

# Part 5 — What "structured" means

This is the part you said didn't land, so let's build it from scratch rather than defining it.

## 5.1 A question about the code we just wrote

Go back to this:

```swift
func loadProfile(id: String) async throws -> Profile {
    async let user  = fetchUser(id)
    async let posts = fetchPosts(id)
    let avatar = try await fetchAvatar(try await user.avatarURL)
    return Profile(try await user, avatar, try await posts)
}
```

Here's a question that sounds trivial and isn't: **when `loadProfile` returns, is `fetchPosts` finished?**

Yes. Guaranteed. Always.

It has to be — we awaited `posts` in order to build the `Profile`. But here's the stronger claim, and this is the actual feature: **even if we had never awaited it, it would still be finished before `loadProfile` returned.**

Try it. Delete the `posts` from the `Profile` and never await it:

```swift
func loadProfile(id: String) async throws -> Profile {
    async let user  = fetchUser(id)
    async let posts = fetchPosts(id)      // started, and now... ignored
    let avatar = try await fetchAvatar(try await user.avatarURL)
    return Profile(try await user, avatar)   // never awaited posts
}
```

Swift will not let that download outlive the function. When `loadProfile` reaches its `return`, it tells the forgotten `fetchPosts` to stop, waits for it to actually stop, and only then returns. Same if the function throws an error partway through. Same if the whole thing gets cancelled.

**That property is what "structured" means.** Concurrent work you start inside a function is tied to that function. The function cannot finish while its work is still going.

## 5.2 Why that's called "structure"

Think about what a function already guarantees you in ordinary, non-concurrent code. When `foo()` returns, `foo` is *done*. Nothing from inside `foo` is still happening. Its local variables are gone, its loops have finished. The function's braces are a boundary in time.

Concurrency traditionally destroyed that guarantee. You start a thread inside `foo`, `foo` returns, and the thread is still running — doing who knows what, for who knows how long, with nobody waiting for it and nobody responsible for it.

Structured concurrency puts the guarantee back. The braces mean something again: **work started inside this scope finishes inside this scope.**

## 5.3 Three colleagues

You need three documents from the archive, so you send three colleagues to fetch one each. You wait at your desk until all three are back.

That's structured. Specifically, three things are true because of how you set it up:

**You know when everything is done.** When all three are back, you're done — there's no fourth person still wandering around the building that you've forgotten about.

**If the job is called off, you can call everyone back.** Your manager says the meeting is cancelled. You have the list of who you sent, so you can tell all three. You don't need to remember each person individually or hope they notice on their own.

**If one of them hits a problem, you find out.** The archive is locked and colleague two comes back and tells you. You now know the whole job is going to fail, so you can call the other two back rather than letting them finish work whose results you'll throw away.

Compare that to the unstructured version: you ask someone to fetch a document and then **go home**. They're still in the building. Nobody is waiting for them, nobody knows they're there, and when they get back with the document there's nobody to give it to.

Where the analogy stops being accurate — and this one matters, so don't skip it:

> **Calling your colleagues back is a request, not a remote control.** You can shout "come back!" but if someone has their headphones in, they'll keep working. In Swift, cancelling a task sets a flag on it. Code that never checks the flag keeps running to the end. Nothing is forcibly killed. Section 6.4 covers what this means in practice.

## 5.4 The three guarantees, in plain words

Those three things from the analogy are the three guarantees structured concurrency gives you. In Swift's terms, work you start with `async let` or `group.addTask` becomes a **child** of the function that started it, and:

**1. A child cannot outlive the scope that started it.** The function waits for all of its children before returning, whether you asked it to or not.

**2. Cancellation travels downward.** Cancel a piece of work, and every child it started is also cancelled — and their children, all the way down. You cancel once, at the top.

**3. Errors travel upward.** If a child throws, the error surfaces in the parent. In a task group, a throwing child also causes its siblings to be cancelled, since their results are about to be discarded anyway.

## 5.5 Why this matters in a real app

Here's the scenario, and it's an ordinary one.

Your profile screen starts loading. It kicks off three network requests and some image decoding. One and a half seconds in, the user taps Back.

**Without structure**, all of that work keeps running. The downloads complete, using the user's mobile data for a screen that no longer exists. The image decoding burns CPU and battery. Then the completion handlers fire and try to update a view model belonging to a dismissed screen — which at best does nothing, and at worst crashes or shows stale data on whatever screen is now visible. And the work you started *inside* those handlers keeps going too, because nobody told it otherwise.

**With structure**, SwiftUI's `.task { }` cancels its work when the view disappears. That cancellation flows down to every child: the three requests, the image decoding, everything below them. `URLSession`'s `async` methods notice the cancellation and stop. Nothing updates a dead view model. One tap on Back, and the entire tree of work unwinds.

That's the thing you actually get. Not a faster download — a system where "this screen is gone, stop everything it was doing" is one line and works all the way down.

And this is why `.task { }` is strongly preferred over doing it yourself in `onAppear`:

```swift
// Good: cancelled automatically when the view goes away.
.task { await model.load(id: userID) }

// Risky: nothing cancels this. It runs on after the view is gone.
.onAppear { Task { await model.load(id: userID) } }
```

Which brings us to what `Task { }` actually is.

---

# Part 6 — Unstructured concurrency

## 6.1 Why it has to exist

Structured concurrency needs a parent — `async let` and `addTask` only work *inside* an `async` function. But something has to get you into `async` code in the first place, from the ordinary synchronous world of a button handler:

```swift
Button("Refresh") {
    // This closure is NOT async. We cannot write `await` here.
    // But we want to call an async function. Now what?
}
```

`Task { }` is the bridge:

```swift
Button("Refresh") {
    Task {
        await model.refresh()
    }
}
```

`Task { }` creates a new piece of async work with **no parent**. It's a root, standing on its own. That's what **unstructured** means: it isn't a child of anything, so none of the three guarantees apply to it.

## 6.2 What you give up

Walk back through the guarantees and remove the parent:

**Nobody waits for it.** The button's closure finishes immediately, long before `refresh()` does. There's no scope that will hold the door open.

**Nobody cancels it.** There's no parent to propagate cancellation from. If you want it cancelled, you must keep a reference and cancel it yourself.

**Nobody receives its errors.** An error thrown inside a `Task { }` that nothing awaits goes nowhere.

So `Task { }` is an escape hatch. It's necessary and you will use it, but it's where the safety net ends, and it should appear at the *edges* of your code — the point where synchronous meets asynchronous — not scattered through the middle.

> **The rule of thumb:** inside `async` code, use `async let` or a task group. Use `Task { }` only where you're crossing from non-async code into async code. In SwiftUI, prefer `.task { }`, which is `Task { }` with the lifetime handled for you.

## 6.3 The two forms, and the one that trips people up

There are two ways to make an unstructured task, and the difference catches people out:

```swift
Task { }              // inherits the context it was created in
Task.detached { }     // inherits nothing
```

Both are unstructured — neither is a child, neither is cancelled by the surrounding scope. The difference is what they inherit from where they were written.

`Task { }` inherits the **actor** it was created in. In practice that means: written inside a `@MainActor` class, the work inside `Task { }` runs on the main thread. So this is safe:

```swift
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published var profile: Profile?

    func reloadButtonTapped() {
        Task {
            profile = try? await loadProfile(id: userID)   // fine, on the main actor
        }
    }
}
```

`Task.detached { }` deliberately throws that away. It doesn't inherit the actor, so it's *not* on the main thread, and the compiler will stop you from touching `profile` directly.

The common misunderstanding is thinking `Task.detached` means "do this in the background, which is faster." It doesn't mean faster — it means *context-free*. You genuinely rarely want it. If you reach for it, you should be able to say out loud why discarding the context is correct.

## 6.4 Cancellation is a request, not a command

This is the part the colleague analogy warned about, and it surprises people.

```swift
let task = Task {
    for i in 0..<1_000_000 {
        heavyWork(i)
    }
    print("Finished all million")
}

task.cancel()      // we cancelled it
```

That loop runs all million iterations and prints "Finished all million."

`cancel()` does one thing: it sets a flag on the task. It does not stop anything, interrupt anything, or kill anything. Code that never looks at the flag never notices.

So to be cancellable, your code has to check:

```swift
let task = Task {
    for i in 0..<1_000_000 {
        if Task.isCancelled { return }      // ← now it can stop
        heavyWork(i)
    }
}
```

The good news: **the system's `async` APIs already check for you.** `URLSession`'s async methods, `Task.sleep`, and most framework calls throw a `CancellationError` when their task is cancelled. So if your function is mostly `await`s on system APIs, cancellation already works without you writing anything.

You only need explicit checks when you've written a long loop of your own work.

## 6.5 Managing an unstructured task's lifetime by hand

When you do need a `Task { }` and you need it cancellable, the pattern is to hold it in a property:

```swift
@MainActor
final class SearchViewModel: ObservableObject {
    @Published var results: [Result] = []
    private var searchTask: Task<Void, Never>?

    func search(for query: String) {
        searchTask?.cancel()                  // abandon the previous search

        searchTask = Task {
            // wait a moment, in case the user is still typing
            try? await Task.sleep(for: .milliseconds(300))
            guard !Task.isCancelled else { return }

            let found = (try? await api.search(query)) ?? []
            guard !Task.isCancelled else { return }   // check again after awaiting

            results = found
        }
    }

    deinit { searchTask?.cancel() }
}
```

This is the search-as-you-type pattern, and it's worth understanding line by line because it uses nearly everything in this file.

Each keystroke cancels the previous search before starting a new one, so only the latest one survives. The 300ms sleep means that if the user is still typing, this task gets cancelled before it ever hits the network — that's debouncing, and it falls out naturally from cancellation being cheap.

Notice there are **two** `Task.isCancelled` checks. The first catches cancellation during the sleep. The second catches cancellation that happened *during the network call* — because while we were suspended at that `await`, the user may well have typed another character. Any time you resume after an `await`, the world may have moved on.

---

# Part 7 — Using async functions with older code

You will hit this constantly in a real codebase: a library or an older part of your own app that only offers a completion handler, and you want to `await` it.

The tool is a **continuation**:

```swift
// What you have: an old-style function.
func fetchUserOldStyle(_ id: String, completion: @escaping (Result<User, Error>) -> Void)

// What you want: an async version.
func fetchUser(_ id: String) async throws -> User {
    try await withCheckedThrowingContinuation { continuation in
        fetchUserOldStyle(id) { result in
            continuation.resume(with: result)
        }
    }
}
```

Read it as: *suspend here, and hand me an object I can use to wake you back up.* `withCheckedThrowingContinuation` suspends your function and gives you a `continuation`. When the old callback eventually fires, you call `continuation.resume(...)`, and your function picks up where it left off with that value.

There is one rule, and it is absolute: **resume exactly once.**

If you resume **twice**, your app crashes. If you resume **zero times** — say there's a branch in the callback where you forget — then your function suspends and is never woken up again. That's not a crash; it's a permanent hang, with a spinner on screen forever and no error anywhere. The `Checked` in the name means Swift watches for both mistakes and reports them in the debug console, which is the only reason they're findable. Always use the `Checked` version.

This is how you migrate a codebase gradually: wrap the lowest-level callback APIs first, then convert their callers, working upward. You don't need to change everything at once.

---

# Part 8 — One trap worth knowing about now

Everything above is enough to write good code. There's one bug that's specific to `await`, though, and knowing it exists will save you a confusing afternoon.

Remember that while your function is suspended, **other code runs**. That's the entire point — the thread went off and did something else. So between the line before an `await` and the line after it, the world can change.

Here's the classic version. An image cache that tries not to download the same image twice:

```swift
actor ImageCache {
    private var cache: [URL: UIImage] = [:]

    func image(for url: URL) async throws -> UIImage {
        if let cached = cache[url] { return cached }   // ① is it already here?
        let image = try await download(url)            // ② no — go get it (SUSPENDS)
        cache[url] = image                             // ③ save it
        return image
    }
}
```

That looks airtight. It isn't. If two parts of your screen ask for the same image at the same time, you get **two downloads**.

Think about the fridge. You check it: no milk. You walk to the shop. While you're out, your flatmate walks into the kitchen and checks the fridge — still no milk, because you haven't *come back* yet. So they go to the shop too. You both come home with milk.

Nobody did anything unsafe. You never both touched the fridge at the same moment. The problem is that **the decision and the action were separated by a trip to the shop**, and the fridge only ever recorded *results* ("there is no milk"), never *intentions* ("someone is already getting milk").

In the code, step ② is the trip to the shop. The first caller suspends there, and the second caller runs step ① and quite correctly finds nothing in the cache — because the first caller hasn't reached step ③ yet.

The fix is a note on the fridge door, pinned **before you leave**: store the in-progress download itself, so the second caller finds it and waits for it instead of starting its own. The mechanical rule is:

> If you check something, then `await`, then act on what you checked — look closely. The thing you checked may have changed while you were suspended.

That's as far as you need to go with this for now. It's the one thing about `await` that doesn't behave the way intuition suggests, and it's worth recognising the shape so you spot it later.

---

# Part 9 — What to take away

In the order you'd explain it to someone else:

Your app has one main thread, and it has about 16 milliseconds per frame. Slow work on it means a frozen screen. The word for occupying a thread doing nothing is **blocking**, and it's what we're avoiding.

Slow work therefore has to happen elsewhere and report back later. **Callbacks** were the old way of reporting back, and they cost you nesting, manual error forwarding, the ability to `return` and `throw`, and any guarantee that a result arrives at all.

**`async`** on a function means it may pause. **`await`** marks where. When it pauses, it **gives its thread back** rather than holding it — that's **suspension**, and it's the difference between a cashier who stands holding the phone and one who serves the next customer. Your code reads top to bottom, with `try`/`catch` and `return` working normally.

**`await` is not concurrency.** Three `await`s in a column take as long as all three added together. To overlap work you must start it before you wait for it: **`async let`** for a number of things you know while writing the code, a **task group** for a number decided at runtime.

**Structured** means work started inside a scope cannot outlive that scope. The function waits for its children, cancellation flows down to them, errors flow up from them. Practically, this is what makes "the user left the screen, stop everything" work with one line.

**Unstructured** (`Task { }`) is the bridge from ordinary code into async code, and it gives up all three guarantees — nobody waits for it, nobody cancels it, nobody catches its errors. Use it at the edges. In SwiftUI, `.task { }` is the same bridge with cancellation handled for you.

**Cancellation is cooperative.** `cancel()` sets a flag; nothing is forcibly stopped. System APIs check it for you; your own long loops must check `Task.isCancelled` themselves.

## What to do next

**Practise it.** There's a list of small programs in `Practice/swift-concurrency-programs.csv`. The ones that match this file are `SWC001`–`SWC003` (set up a logger first — you cannot learn this by reading), then `SWC010`, `SWC012`, `SWC020`, `SWC021`, `SWC022`. Those six will show you suspension, thread switching, and the sequential-versus-concurrent difference with your own eyes. Skip the rest for now.

**Then learn actors**, which is the natural next concept: what `@MainActor` actually is, and how Swift stops two pieces of concurrent code corrupting the same data.

**Don't read `advanced-reference.md` yet.** It's about how this is implemented under the hood — compiler transforms, scheduler internals. It's for week three or four, when the material above feels obvious. It will only be noise before then.
