# UIViewController Lifecycle and View Appearance Callbacks — From the Beginning

This file assumes you have written plenty of view controllers and have put code in `viewDidLoad` and `viewWillAppear` because that is where code goes. It builds up from one bug you have definitely written, and nothing is assumed along the way. Read it top to bottom; each part needs the one before it.

---

# Part 1 — The problem

## 1.1 Start with something you have already written

You want a circular avatar. You write the obvious thing:

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    avatarView.layer.cornerRadius = avatarView.bounds.width / 2
    avatarView.clipsToBounds = true
}
```

You run it. The avatar is a **square**, or a rectangle with faintly rounded corners, or — worse — a perfect circle on your simulator and a lemon on an iPad.

Nothing is misspelled. The view exists, the outlet is connected, the maths is right. Print the value and you'll see why:

```
viewDidLoad:  avatarView.bounds = (0.0, 0.0, 1000.0, 1000.0)   // from the storyboard
viewDidLoad:  avatarView.bounds = (0.0, 0.0, 0.0, 0.0)         // if created in code
```

Either way, **not the size it will be on screen**. You asked a view how big it was before anybody had decided how big it was.

## 1.2 What that bug is actually telling you

The instinct is to learn a rule — "don't read bounds in `viewDidLoad`" — and move on. That rule is correct and it is also the least useful way to learn this, because the next five bugs of this family each need their own rule.

Here is the thing underneath it:

> **A view controller does not have one lifecycle. It has four, running at different rates, and the callback list you memorised interleaves all four into one misleading line.**

The four:

| Clock | Runs | What it's about |
|---|---|---|
| **The object** | once | `init` → `deinit`. The controller exists |
| **The view tree** | once (per load) | `loadView` → `viewDidLoad`. The views exist; **nothing has a size** |
| **The geometry** | **many times** | `viewWillLayoutSubviews` / `viewDidLayoutSubviews`. Sizes are decided, and re-decided |
| **The visibility** | once per navigation | `viewWillAppear` → `viewDidDisappear`. The user can/can't see this |

Your square avatar is a geometry question asked on the view-tree clock. The analytics event that fires twice is a visibility question treated as a one-time question. The table view that scrolls to the wrong row is a geometry question asked on the visibility clock.

**Nearly every bug in this concept is code placed on the wrong clock.** Learn the clocks and you stop needing the rules — you can derive them.

## 1.3 Why this is worth your time

**It's the most-touched API in UIKit.** You will write these callbacks every working day of an iOS career. Putting things in the wrong one is not an exotic failure; it is the single most common source of "it works on my device" layout bugs.

**Because it's where UIKit's one genuinely surprising design shows up.** Appearance callbacks are not observations of reality — they are a **contract between a container and its children**, which means they can be *wrong* if a container doesn't hold up its end. That's Part 7, and it is the part that separates interview answers.

**Because "walk me through the view controller lifecycle" is the most asked iOS interview question there is.** Everyone can recite the list. The question behind the question is whether you know what is guaranteed, what repeats, what fires speculatively, and what UIKit will silently not do for you.

**Because it's the layer below app lifecycle.** [IOS001](../IOS001/revision.md) was "is my process alive." This is "is this screen loaded, laid out, visible" — the same shape of question one level down. Together they cover almost all "when does my code run" questions in UIKit.

---

# Part 2 — Why it's split up at all

Before learning the callbacks, it's worth asking why UIKit doesn't just give you one `setup()` method. The answer is the reason the four clocks exist.

## 2.1 The three facts that force the split

**Building views is expensive; you may never need them.** A navigation stack can hold ten view controllers, a tab bar five, a page controller a queue of them. Constructing a whole view hierarchy for a screen the user never reaches is wasted work and wasted memory. So view construction is **deferred until someone actually asks for the view** — and that deferral is why `view` is a lazy property and why `viewDidLoad` exists as a separate moment from `init`.

**Sizes cannot be known when views are created.** Your view's size comes from its *superview* — which depends on whether it's in a navigation controller, a split view, a popover, a sheet, an iPad in Stage Manager, or a half-height keyboard-adjusted container. At the moment your views are being built, none of that is settled. Worse, it doesn't stay settled: rotation, keyboard, Dynamic Type and multitasking all change it later. So geometry has to be its **own repeating clock**, not a one-time event.

**Being on screen is the user's decision, and it repeats.** The user pushes, pops, switches tabs, swipes halfway back and changes their mind. A screen is visible, then isn't, then is again — with the same objects and the same views. So visibility needs its own clock too, and that clock has **no fixed relationship to the other two**.

Three independent rates of change, three sets of callbacks. The design is not arbitrary; it's the minimum honest answer to those facts.

## 2.2 A touring play

A theatre company takes one play on tour.

- **The company is formed.** Contracts signed, nothing built. (`init` — the object exists.)
- **The set is built, once, in a workshop.** Flats, furniture, props, all assembled before the tour starts — in a workshop that is *not* the stage, so nobody yet knows the exact dimensions they'll be playing on. (`loadView` / `viewDidLoad` — the view tree exists, with no real geometry.)
- **At each venue the set is adjusted to the actual stage** — and again if the venue moves the lighting rig or opens a balcony. Repeatedly, as often as the building changes. (The layout pass.)
- **Every night the curtain goes up, and comes down.** Same set, same company, many performances. (Appear / disappear.)

The analogy earns its place on one point: **the set is built before anyone has seen the stage.** That is exactly, literally why your `bounds` is wrong in `viewDidLoad`, and it's the reason the fix is "do it when the stage is measured", not "do it harder".

Two places it breaks, and both matter:

- **No theatre raises the curtain and then changes its mind.** UIKit does — an interactive swipe-back tells the incoming screen "you're appearing", and if the user cancels, tells it "you're disappearing" again. Appearance callbacks are **speculative**. Part 5.
- **A touring company doesn't need the venue's permission to raise its own curtain.** Your child view controllers do. Appearance callbacks are forwarded to children *by the parent*, and a badly written parent simply never raises their curtain. Part 7.

---

# Part 3 — Clock 1 and 2: the object, and the view tree

## 3.1 The object exists before anything else does

`init(nibName:bundle:)`, `init(coder:)` or your own initialiser runs. At this moment you have a controller and **no views at all**. Not empty views — none. `isViewLoaded` is `false`.

So: set up dependencies here (that's what initialisers are for), and **do not touch `self.view`** — which brings us to the trap.

## 3.2 `view` is a lazy property, and reading it has consequences

```swift
// Looks harmless. Is not.
if someFlag { print(view.subviews.count) }
```

`UIViewController.view` is a getter. If the view isn't loaded, the getter **loads it** — calls `loadView()`, then `viewDidLoad()`, right there, inline, on whatever line happened to mention `view`.

That's fine when you meant it. It is a real bug when you didn't:

- A model-update callback (Combine subscription, notification observer, delegate) arrives for a controller that is cached off-screen and has never been shown. Touching `view` to "just update the label" constructs an entire view hierarchy for a screen nobody is looking at.
- `deinit` that touches `view` can load a view hierarchy *during deallocation*. Which is as bad as it sounds.

The guard is one property:

```swift
guard isViewLoaded else { return }      // don't force a load
label.text = model.title
```

And the deliberate opposite, when you *do* want the load now (measuring, snapshotting, prewarming a push):

```swift
loadViewIfNeeded()
```

**The principle:** in UIKit, reading a property can build an object graph. `isViewLoaded` is how you ask the question without causing the answer.

## 3.3 `loadView()` — the one you almost never override

`loadView()` has exactly one job: **make `self.view` exist**. Three cases:

**Storyboard or nib-backed.** UIKit's implementation inflates the nib, hooks up your outlets, and assigns `view`. **Overriding `loadView()` here is a bug**: you replace the root view with your own, the nib is never loaded, every outlet is `nil`, and your first `viewDidLoad` line crashes. The error message points at the outlet, which is not where the problem is.

**Programmatic, ordinary case.** Don't override. UIKit gives you a plain `UIView` and you add subviews in `viewDidLoad`. This is the normal path for code-based UI.

**Programmatic, and you want a specific root view class.** This is the legitimate override — when the root view itself needs to be your subclass (so it can own its own `layoutSubviews`, draw itself, or be a `UIScrollView`):

```swift
override func loadView() {
    view = ProfileRootView()       // assign; do NOT call super
}
```

Two rules: **never call `super.loadView()`** in an override (you'd create a view only to throw it away), and **never call `loadView()` yourself** — it's a method UIKit calls, not one you invoke. If you want the view loaded, that's `loadViewIfNeeded()`.

## 3.4 `viewDidLoad()` — build once, know nothing about size

The view tree now exists. This is where one-time construction goes:

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    view.addSubview(tableView)                      // build the tree
    NSLayoutConstraint.activate(constraints)        // describe relationships
    tableView.dataSource = dataSource               // wire things up
    title = "Profile"
    bindViewModel()                                 // subscribe once
}
```

And the hard rule, now derivable rather than memorised:

> **Nothing has a final size in `viewDidLoad`.** Constraints exist; nobody has solved them. The view isn't in a window yet. Its eventual superview hasn't told it anything.

So no `bounds`, no `frame`, no `safeAreaInsets`, no `cornerRadius` from a width, no "scroll to the bottom", no manual frame maths. Those belong on the geometry clock (Part 4) or, if they must happen before the user sees anything, on `viewIsAppearing` (Part 6).

**How many times does it run?** Once per **view load**, which is a subtly different claim from once per controller.

Historically iOS could unload the views of an off-screen view controller under memory pressure and reload them later — there was even a `viewDidUnload` callback. **That was removed in iOS 6 and UIKit no longer does it**, so in practice, on any iOS you will ship to, `viewDidLoad` runs once per controller instance. It isn't *strictly* once — assigning `view = nil` forces a reload on next access — but you have to do that deliberately.

The reason to keep the distinction in your head is the inverse error, which is common and expensive: treating `viewDidLoad` as *once per screen the user sees*. Push the same screen twice and you have two instances and two `viewDidLoad` calls. Pop back to an existing one and you get **none**. Which is exactly what the visibility clock is for.

---

# Part 4 — Clock 3: geometry, which repeats

## 4.1 The layout pass

Sometime after `viewDidLoad`, and from then on whenever anything changes, UIKit runs a layout pass over your view's subtree. Around it you get two callbacks:

```
viewWillLayoutSubviews()      ← bounds are set; subviews not yet positioned
      ↓   (Auto Layout solves; view.layoutSubviews() runs; subviews get frames)
viewDidLayoutSubviews()       ← everything in this subtree now has a real frame
```

`viewDidLayoutSubviews` is the first moment the question "how big is this?" has a true answer.

## 4.2 How often "repeats" really means

This is the part people underestimate. All of these trigger a layout pass:

- the first appearance, and the appearance transition itself
- **rotation**, Split View / Stage Manager resizing, a window resize on a Mac
- the **keyboard** appearing, moving or dismissing (safe area insets change)
- activating, deactivating or mutating a constraint; anything calling `setNeedsLayout()`
- Dynamic Type or any other trait change that alters an intrinsic content size
- a `UIScrollView` adjusting its content inset
- **every frame of an interactive transition or an animation that changes geometry**

That last one is the bite. During a swipe-back or a keyboard animation, `viewDidLayoutSubviews` can be called **dozens of times a second**.

Two consequences, and they are not style advice:

**It must be idempotent.** Anything that appends, adds a subview, installs a gesture recogniser, starts an animation or increments a counter in `viewDidLayoutSubviews` will do it again and again — forty subviews deep by the end of one keyboard animation.

```swift
override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()

    // idempotent: assigning the same value twice is harmless
    avatarView.layer.cornerRadius = avatarView.bounds.width / 2

    // NOT idempotent: guard anything that should happen once
    if !hasScrolledToInitialRow {
        hasScrolledToInitialRow = true
        tableView.scrollToRow(at: startIndex, at: .middle, animated: false)
    }
}
```

**It must be cheap.** You are on the main thread inside a layout pass that is itself inside a frame. Expensive work here is dropped frames during exactly the moments the user is most likely to notice — transitions and scrolling. And a classic self-inflicted wound: changing a constraint in `viewDidLayoutSubviews` can invalidate layout and trigger another pass, which changes the constraint again. Guard with an equality check against the value you last applied, or you have written an infinite layout loop.

## 4.3 So: the square avatar, fixed four ways

Now the bug from Part 1 has four honest answers, and choosing between them is an actual engineering decision.

**1. Move it to the geometry clock.** Correct, and the smallest change:

```swift
override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()
    avatarView.layer.cornerRadius = avatarView.bounds.height / 2
}
```

**2. Put it where it belongs — in the view.** A view that must be circular should know that about itself, rather than depending on every controller that hosts it remembering:

```swift
final class AvatarView: UIImageView {
    override func layoutSubviews() {
        super.layoutSubviews()
        layer.cornerRadius = bounds.height / 2
        clipsToBounds = true
    }
}
```

This is the better design: it survives being reused on another screen, and it removes the whole class of bug rather than this instance of it.

**3. Don't depend on `bounds` at all.** If the shape is a constant, express it as one: a fixed `cornerRadius`, or a mask/shape that scales. Code that never asks "how big am I?" cannot ask at the wrong time.

**4. `viewIsAppearing`** — when you need correct geometry *before the user sees the first frame*. Part 6.

---

# Part 5 — Clock 4: visibility, which repeats and lies a little

## 5.1 The four callbacks

```
viewWillAppear(_:)       about to be visible — not visible yet, geometry still stale
   ↓  [transition animation]
viewDidAppear(_:)        on screen, transition finished
   ...
viewWillDisappear(_:)    about to leave
   ↓  [transition animation]
viewDidDisappear(_:)     gone
```

They fire on push/pop, present/dismiss, tab switches, and container transitions — **every time**, for the life of the controller.

**What goes in each, and why:**

| Callback | Put here | Because |
|---|---|---|
| `viewWillAppear` | Refresh data, reset UI state, re-subscribe, hide/show the nav bar | Runs before the user sees anything, so changes don't flicker in |
| `viewDidAppear` | Start animations, "screen viewed" analytics, start a camera/location session, present something | The transition is over: animations won't be clipped, and presenting mid-transition is undefined |
| `viewWillDisappear` | Resign first responder, commit edits, pause | Last chance before the screen slides away |
| `viewDidDisappear` | Stop timers, tear down expensive sessions, end an analytics session | Definitely off screen; cost no longer justified |

The pairing with the other clocks is the useful summary: **`viewDidLoad` builds, `viewWillAppear` refreshes.** A network fetch in `viewDidLoad` runs once ever and shows stale data forever after; the same fetch in `viewWillAppear` runs on every return, which is usually what the user expects.

## 5.2 `animated` does not mean "visible"

A persistent misreading: the `animated` flag tells you whether a *transition animation* accompanied this change. It is not a statement about visibility, and `viewWillAppear` is not a promise.

## 5.3 The speculative calls

This is the senior detail of the whole concept.

The user starts an interactive swipe-back, drags 20% across, and lets go. UIKit decides the gesture failed and snaps back.

What fired?

```
swipe begins:
    (incoming) A.viewWillAppear       ← UIKit commits to the outcome early
    (outgoing) B.viewWillDisappear
user cancels:
    (incoming) A.viewWillDisappear    ← and takes it back
    (outgoing) B.viewDidAppear
```

Screen A got a `viewWillAppear` and was **never visible**. Screen B got a `viewDidAppear` without having left.

Why does UIKit do this? Because an interactive transition has to start before its outcome is known — A has to be laid out, loaded and visible behind the gesture for the user to drag *to* it. UIKit must commit to a result, then reconcile if the user changes their mind.

Consequences:

- **"Screen viewed" analytics in `viewWillAppear` over-counts**, and the error is invisible in testing because you don't cancel swipes deliberately. Fire it in `viewDidAppear`, which is only reached when the transition actually completed.
- **Anything expensive started in `viewWillAppear` may be started for nothing** — and must be stopped by the matching `willDisappear`, which will arrive, but as a *cancellation* rather than a departure.
- **Appear/disappear callbacks are not reliably paired in the way you'd assume.** They're balanced, but which one you get is decided by a gesture that hasn't finished yet.

If you need to know how the story ended, ask the coordinator rather than guessing:

```swift
override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    transitionCoordinator?.notifyWhenInteractionChanges { context in
        if context.isCancelled {
            // the user did not actually leave
        }
    }
}
```

---

# Part 6 — `viewIsAppearing`, and the gap it closes

For a decade there was a real hole in this API, and a generation of workarounds built around it.

**The hole:** you need correct geometry *before the user sees the first frame*. Scroll a table to a specific row. Set a scroll view's content offset. Position something relative to the safe area. Your options were:

- `viewWillAppear` — runs before the user sees anything, but the **geometry is stale** (it reflects the old context, or nothing at all on first appearance).
- `viewDidLayoutSubviews` — geometry is correct, but it fires **repeatedly** and the first call can land after the first frame is drawn, so the user sees the table jump.

Neither is right, so people wrote flags, `DispatchQueue.main.async` hops, and layout calls in `viewWillAppear` to force an early pass. All of it was working around a missing callback.

**`viewIsAppearing(_:)` is that callback.** It runs in this position:

```
viewWillAppear(_:)        ← geometry stale
   ↓   view is added to the hierarchy; traits and size are now real
viewIsAppearing(_:)       ← geometry ACCURATE, user still hasn't seen anything
   ↓
viewWillLayoutSubviews / viewDidLayoutSubviews
   ↓   [transition animation]
viewDidAppear(_:)
```

So it is the correct home for **layout-dependent, pre-visible, once-per-appearance** work:

```swift
override func viewIsAppearing(_ animated: Bool) {
    super.viewIsAppearing(animated)
    tableView.scrollToRow(at: lastReadIndex, at: .middle, animated: false)
}
```

No flag, no async hop, no flicker — and no repetition, because it runs once per appearance rather than once per layout pass.

Two practical notes. It was introduced with iOS 17 but **back-deployed to iOS 13 when you build with Xcode 15 or later**, so it is usable in most shipping codebases — check your deployment target rather than assuming it's out of reach. And it does not replace the others: `viewWillAppear` is still where you reset state that mustn't flicker, and `viewDidLayoutSubviews` is still where you react to geometry that *keeps changing*.

---

# Part 7 — Containment: the callbacks are a contract, not an observation

The most important structural idea here, and the one most interview answers miss.

## 7.1 UIKit is not watching your views

It is tempting to assume UIKit observes the view hierarchy and reports what it sees: on screen → `viewDidAppear`. **It doesn't work that way.**

> **Appearance callbacks are delivered to a child view controller by its parent, as a contract.** `UINavigationController`, `UITabBarController` and `present/dismiss` hold up their end. A container that doesn't simply never calls them — and UIKit will not notice, warn you, or compensate.

Which means the callbacks can be **factually wrong**: a child whose view is fully visible, on screen, being tapped by the user, that has never received `viewWillAppear`.

## 7.2 How the bug presents

You write a custom container — a paging carousel, a bottom-sheet host, a segmented switcher, your own navigation. You add the child's view and it looks perfect. Then:

- the child's data never refreshes
- its analytics events never fire
- its timers never start
- `viewWillAppear` has a breakpoint that is never hit

Nothing crashes. The screen looks right. Code "doesn't run" for no visible reason — which is why this costs people a day the first time they meet it.

## 7.3 Doing containment correctly

Adding a child is a four-step protocol, not an `addSubview`:

```swift
func install(_ child: UIViewController) {
    addChild(child)                            // 1. establish the relationship
    containerView.addSubview(child.view)       // 2. add the view
    child.view.frame = containerView.bounds    // (or constraints)
    child.didMove(toParent: self)              // 3. confirm it
}

func remove(_ child: UIViewController) {
    child.willMove(toParent: nil)
    child.view.removeFromSuperview()
    child.removeFromParent()
}
```

Do that, and UIKit forwards appearance callbacks for you, because `shouldAutomaticallyForwardAppearanceMethods` defaults to `true`.

**The case where it isn't enough** is when you run your own animated transition between children. Automatic forwarding fires the callbacks at the moment of view insertion, which is the *start* of your animation — so a child gets `viewDidAppear` while it's still fading in, and "the user can now see this" is false. Take control:

```swift
override var shouldAutomaticallyForwardAppearanceMethods: Bool { false }

func transition(from old: UIViewController, to new: UIViewController) {
    addChild(new)
    old.beginAppearanceTransition(false, animated: true)   // bracket the WHOLE animation
    new.beginAppearanceTransition(true,  animated: true)

    containerView.addSubview(new.view)
    new.view.alpha = 0

    UIView.animate(withDuration: 0.3) {
        new.view.alpha = 1
        old.view.alpha = 0
    } completion: { _ in
        old.view.removeFromSuperview()
        old.endAppearanceTransition()                       // now it's true
        new.endAppearanceTransition()
        old.removeFromParent()
        new.didMove(toParent: self)
    }
}
```

`beginAppearanceTransition` emits the `will` callbacks; `endAppearanceTransition` emits the `did` ones. **Bracket the entire visual transition**, not the `addSubview` line — ending early is the same bug as automatic forwarding, just hand-written.

## 7.4 Why knowing this is the senior answer

Because it reframes the question. "When does `viewDidAppear` fire?" is a lookup. "**Who** calls `viewDidAppear`, and what happens when they don't?" is the real mechanism — and it explains an entire family of silent bugs, tells you where to look when a child screen is inert, and tells you what you take on when you write a container of your own.

---

# Part 8 — Teardown, memory, and `deinit`

## 8.1 Memory warnings, and the history behind them

`didReceiveMemoryWarning()` is a survivor of an older design. Before iOS 6, UIKit would **unload the views** of off-screen view controllers under memory pressure, and `viewDidUnload` existed so you could drop your outlets. That mechanism was removed — modern UIKit keeps the views and relies on you to release *data*, not UI.

So what's left for the callback is narrow but real:

```swift
override func didReceiveMemoryWarning() {
    super.didReceiveMemoryWarning()
    decodedImageCache.removeAll()     // recreatable data: yes
    // scrollPosition, draftText, selection: NEVER — that's state, not cache
}
```

**The distinction being tested is cache versus state.** A cache is something you can rebuild; state is something you'd be destroying. Dropping a cache under pressure is good citizenship and makes you a less attractive jetsam target ([IOS001](../IOS001/revision.md) §; [IOS018](../IOS018/revision.md)). Dropping state is a data-loss bug with a plausible-sounding excuse.

In most modern codebases the observer form is tidier — the caches that matter usually aren't owned by a view controller:

```swift
NotificationCenter.default.addObserver(
    forName: UIApplication.didReceiveMemoryWarningNotification, ...)
```

## 8.2 `deinit`, and the leak that is expensive

A view controller that never deallocates is a bad leak, because it isn't one object — it's the controller, its entire view hierarchy, its images, its view model, and anything they hold.

**The diagnostic is one breakpoint**: put one in `deinit`, dismiss the screen, see whether it hits. If it doesn't, the usual suspects, in order of frequency:

1. **A closure capturing `self` strongly**, held by something long-lived — a network client, a singleton, a Combine `AnyCancellable` stored *elsewhere*, a `@escaping` completion. `[weak self]` at the capture, not a `weak var` afterwards.
2. **A `Timer` with a strong target.** `Timer.scheduledTimer(target: self, ...)` retains its target, and the run loop retains the timer. Nothing can break it but `invalidate()`.
3. **A strong `delegate`.** Delegates are `weak var` for exactly this reason; a `var delegate: FooDelegate?` without `weak` is a cycle waiting for a parent-child relationship.
4. **A child controller added but never removed**, or a strong reference held to a child by a long-lived object.
5. **The classics' modern form:** a `CADisplayLink`, an `NSNotificationCenter` block observer whose token you discarded, a `UIGestureRecognizer` target.

Then confirm with the Memory Graph Debugger rather than reasoning about it — it will show you the retaining chain ([IOS034](../IOS034/revision.md)).

**And one trap in `deinit` itself:** do not touch `self.view` there. If the view was never loaded, you have just built a view hierarchy during deallocation. `guard isViewLoaded` first — the same guard as Part 3, for the same reason, at the other end of the object's life.

---

# Part 9 — Rotation, traits, and the two different "things changed"

A rotation changes two independent things, so it has two independent callbacks, and conflating them is a common mistake.

**Size changed** — the view is a different shape:

```swift
override func viewWillTransition(to size: CGSize,
                                 with coordinator: UIViewControllerTransitionCoordinator) {
    super.viewWillTransition(to: size, with: coordinator)
    coordinator.animate(alongsideTransition: { _ in
        self.layout.columns = size.width > 700 ? 3 : 1    // animates WITH the rotation
    })
}
```

The coordinator is the point: work done inside `animate(alongsideTransition:)` is part of the system's rotation animation instead of a jump at the end of it.

**Traits changed** — the *environment* is different: size class, dark mode, Dynamic Type, accessibility settings, layout direction. That's the trait-change hook, and it fires for things that have nothing to do with rotation (the user turning on dark mode while your screen sits still) and sometimes alongside it (an iPhone rotating from compact to regular width).

> **Size is "how much room do I have"; traits are "what kind of environment am I in".** A rotation can change both, neither, or one.

Two notes. On iOS 17+ the trait callback is deprecated in favour of **trait-change registration** (`registerForTraitChanges`), which is narrower — you say which traits you care about instead of being called for all of them and having to diff. And whichever route you take, remember the geometry clock still runs: `viewDidLayoutSubviews` fires again after the rotation, so anything purely size-derived may not need a rotation hook at all.

---

# Part 10 — Which clock? A decision table

The payoff. Given a task, the question is never "which callback do I remember" — it's "which clock is this on, and does it repeat?"

| You want to… | Put it in | Why not elsewhere |
|---|---|---|
| Inject dependencies | `init` | No views needed; nothing else is guaranteed to run earlier |
| Create a custom root view class | `loadView` (assign, never `super`) | The only hook that owns root-view creation |
| Add subviews, constraints, wire data sources | `viewDidLoad` | Once per load; cheapest place for construction |
| Subscribe to a view model | `viewDidLoad` (or `willAppear` if it must restart) | Subscribing in `willAppear` without unsubscribing = duplicate subscriptions per navigation |
| Read `bounds` / `safeAreaInsets` | `viewDidLayoutSubviews` | They're meaningless earlier |
| Make something circular from its size | **the view's own `layoutSubviews`** | Belongs to the view, not every controller that hosts it |
| Scroll to a row before the user sees it | `viewIsAppearing` | `willAppear` has wrong geometry; `didLayoutSubviews` flickers and repeats |
| Refresh data on every visit | `viewWillAppear` | `viewDidLoad` runs once — stale forever after |
| Reset UI state so it doesn't flash | `viewWillAppear` | `didAppear` is after the user can see it |
| "Screen viewed" analytics | `viewDidAppear` | `willAppear` fires on cancelled swipe-backs → over-counting |
| Start an animation, haptic, or camera session | `viewDidAppear` | Started earlier it gets clipped by, or competes with, the transition |
| Present another controller | `viewDidAppear` | Presenting mid-transition is undefined and warns |
| Resign first responder, commit an edit | `viewWillDisappear` | Last moment the screen is still there |
| Stop timers, release expensive resources | `viewDidDisappear` | Off screen for certain; `willDisappear` may be a cancelled gesture |
| Animate a layout change alongside rotation | `viewWillTransition(to:with:)` + coordinator | Anywhere else and it jumps at the end |
| React to dark mode / Dynamic Type | Trait-change registration | Not a size change; rotation hooks won't fire |
| Drop a rebuildable cache under pressure | `didReceiveMemoryWarning` (caches only) | State here is a data-loss bug |
| Heavy parsing, decoding, disk or network work | **None of them** — background queue, then hop to main | Every callback here is main-thread, and several are inside a frame |

That last row is worth stating plainly: **all of these callbacks run on the main thread**, by design, and several run inside a layout or transition. Work that takes milliseconds in `viewWillAppear` is visible as a stutter in the push animation. And the inverse — calling `present`, `dismiss` or anything else here from a background queue — is a genuine App Store crash cause, which is what Xcode's Main Thread Checker exists to catch.

---

# Part 11 — See it for yourself

Four experiments, in increasing order of effort.

**1. Print the clocks.** Log every callback — `loadView`, `viewDidLoad`, both layout callbacks, all four appearance callbacks, `viewIsAppearing` — and in each one print `view.bounds`. Then push the screen, rotate, show the keyboard, pop. Watching which values are zero, which are wrong, and which repeat is worth more than this entire document.

**2. Count the layout passes.** Keep a counter in `viewDidLayoutSubviews` and log it. Rotate the device: several. Bring up the keyboard: several. Start an interactive swipe-back and drag slowly: watch it climb continuously. This is what "idempotent and cheap" means, demonstrated.

**3. Cancel a swipe-back.** Log appearance callbacks on both screens, then start the back-swipe gesture and let go without completing it. You will see a `viewWillAppear` on a screen that never appeared. That's Part 5, on your own device.

**4. Break containment deliberately.** Write a container that does `containerView.addSubview(child.view)` **without** `addChild`. The child looks perfect and its `viewWillAppear` never runs. Then add `addChild`/`didMove` and watch the callbacks start arriving. Thirty seconds, and you will never debug this bug slowly again.

---

# Part 12 — Where the tidy list lies

You hold the model now, so it's safe to complicate it. The callback list in every tutorial is a useful simplification. Five places it isn't true.

**It isn't a sequence.** It's four clocks interleaved, and only the first two are in a fixed order relative to each other. Drawn as one vertical list, `viewDidLayoutSubviews` appears once; in life it appears between, during and after everything else, any number of times.

**"`viewDidLoad` runs once" is a convenient near-truth.** It runs once per *view load*. UIKit stopped unloading views in iOS 6, so it's effectively once per instance — but the thing to actually internalise is that it is **not** once per time the user sees the screen, which is the error people make with it.

**Appearance callbacks are not observations.** They're a contract delivered by a parent. A child can be visible without them, which means the callback is sometimes simply wrong about reality, and no part of UIKit will tell you.

**They are speculative.** `viewWillAppear` means "UIKit currently intends for you to appear", not "you are appearing". Cancelled interactive transitions make liars of both `willAppear` and `didDisappear`.

**And SwiftUI's versions are not these callbacks.** `.onAppear` is not `viewDidAppear`. Inside a `UIHostingController`, SwiftUI runs its own lifecycle: `.onAppear` fires when SwiftUI inserts the view into its render tree, which can lead or lag the hosting controller's appearance callbacks — an off-screen tab's hosted content may have run `viewDidLoad` with no `.onAppear` in sight. The practical rule: **pick one lifecycle per screen as the source of truth for side effects.** Analytics wired to both is the standard way to get double-counted screen views. → [IOS012](../IOS012/revision.md)

So why learn the four-clock model, given all that?

Because it makes you ask the right question. *Which clock is this on, and does it repeat?* answers the overwhelming majority of "where does this code go" decisions correctly, and it degrades gracefully: when the answer is "none of them", that's usually the signal the work belongs off the main thread or inside a view, which is also right. A model being a simplification isn't the same as being wrong — just know which parts are the simplification, so you're not surprised when a screen that's plainly on your display insists it never appeared.

---

# Part 13 — What to take away

In the order you'd explain it to someone else:

**The square avatar is the whole concept in miniature.** `bounds` in `viewDidLoad` is wrong because you asked a geometry question on the view-tree clock.

**A view controller has four lifecycles, not one.** The **object** (once: `init`/`deinit`), the **view tree** (once per load: `loadView`/`viewDidLoad`, with no geometry), the **geometry** (**many times**: the layout callbacks), and the **visibility** (once per navigation, repeatedly over the object's life). Nearly every bug here is code on the wrong clock.

**They're split because the three things change at different rates** — views are expensive and may never be needed, sizes come from a superview that hasn't decided yet and will change again, and visibility is the user's decision and repeats.

**`view` is lazy, and reading it builds it.** Guard incidental access with `isViewLoaded`; force a deliberate one with `loadViewIfNeeded()`; never touch `view` in `deinit` unguarded.

**`loadView` makes the view; `viewDidLoad` configures it.** Overriding `loadView` on a nib-backed controller breaks every outlet. Never call `super` in a `loadView` override, and never call `loadView` yourself.

**The layout callbacks repeat — dozens of times a second during transitions.** Everything there must be idempotent and cheap, and anything one-shot needs a flag.

**`viewDidLoad` builds, `viewWillAppear` refreshes.** A fetch in `viewDidLoad` is stale forever; the same fetch in `viewWillAppear` matches what users expect.

**`viewWillAppear` is speculative.** A cancelled swipe-back gives a screen `viewWillAppear` without ever showing it, which is why "screen viewed" analytics belong in `viewDidAppear`.

**`viewIsAppearing` closes the decade-old gap**: correct geometry, before the first frame, once per appearance — and it back-deploys to iOS 13 when built with Xcode 15+.

**Appearance callbacks are a contract from parent to child, not an observation of the screen.** Custom containers must `addChild`/`didMove`, and must bracket their own animated transitions with `beginAppearanceTransition`/`endAppearanceTransition`, or their children are silently inert.

**Memory warnings are for caches, never state.** `viewDidUnload` is long gone; what remains is "drop what you can rebuild".

**A leaked view controller is an expensive leak.** One breakpoint in `deinit` is the diagnostic; closures, timers, strong delegates and unremoved children are the causes.

**Everything here runs on the main thread** — several of them inside a frame. Heavy work belongs on another queue; UIKit calls from another queue are a crash.

## What to do next

**Do experiments 1 and 4 in Part 11.** Printing `view.bounds` in seven callbacks, and breaking containment on purpose, convert two of the hardest parts of this document into things you have seen.

**Then audit one real screen.** List everything your largest view controller does and which callback it does it in, and check each against the table in Part 10. The rows you want to look at hardest are anything non-idempotent in a layout callback and anything measuring geometry before `viewIsAppearing`.

**Natural next concepts:** [IOS008 — Auto Layout](../IOS008/revision.md) (what actually happens inside the layout pass this file treats as one step), [IOS004 — Navigation and Modal Presentation](../IOS004/revision.md) (who is calling these appearance methods and when), and [IOS012 — UIKit/SwiftUI Interoperability](../IOS012/revision.md) (the two-lifecycle problem from Part 12, in full).

**Don't read `advanced-reference.md` yet.** It covers the responder/containment machinery, the exact layout and appearance-transition sequence UIKit runs, state restoration's history, hosting-controller edge cases, and which parts of all this are contractual versus merely observed. It's for week three or four, once the material above feels obvious. `interview-questions.md` is pitched at the level this file leaves you.
