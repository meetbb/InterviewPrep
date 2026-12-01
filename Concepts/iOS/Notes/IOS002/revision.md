# IOS002 — UIViewController Lifecycle and View Appearance Callbacks: Revision

A quick recap, for after you've read [deep-dive.md](./deep-dive.md). If you haven't read that yet, start there — this file is a reminder, not an explanation.

---

## The thing being explained

You write `avatarView.layer.cornerRadius = avatarView.bounds.width / 2` in `viewDidLoad` and get a square. Nothing is misspelled — you asked a view how big it was before anybody had decided how big it was.

> **A view controller doesn't have one lifecycle. It has four, running at different rates**, and the callback list everyone memorises interleaves all four into one misleading line.

| Clock | Runs | About |
|---|---|---|
| **Object** | once | `init` → `deinit` |
| **View tree** | once per load | `loadView` → `viewDidLoad`. Views exist; **nothing has a size** |
| **Geometry** | **many times** | `viewWillLayoutSubviews` / `viewDidLayoutSubviews` |
| **Visibility** | once per navigation | `viewWillAppear` → `viewDidDisappear` |

**Nearly every bug here is code placed on the wrong clock.** Learn the clocks and you can derive the rules instead of memorising them.

## Why it's split up

Three facts force it. **Views are expensive and may never be needed** — hence a lazy `view` and a `viewDidLoad` separate from `init`. **Sizes come from a superview that hasn't decided yet, and will change again** (nav controller, split view, sheet, keyboard, rotation) — hence geometry is a repeating clock, not an event. **Visibility is the user's decision and repeats** — hence its own clock with no fixed relation to the other two.

**The touring play.** The company forms (`init`). The set is built once **in a workshop, not on the stage** — so nobody yet knows the real dimensions (`viewDidLoad`). At each venue the set is adjusted to the actual stage, again whenever the venue changes anything (layout). Every night the curtain goes up and down, same set (appear/disappear).

The set being built before anyone saw the stage *is* the square-avatar bug. Where it breaks, twice: **no theatre raises the curtain and then changes its mind** (UIKit does — cancelled swipe-backs), and **a touring company doesn't need the venue's permission to raise its own curtain** (child view controllers do).

## Object and view tree

**`view` is lazy, and reading it builds it.** The getter calls `loadView()` then `viewDidLoad()` inline, on whatever line mentioned `view`. A model-update callback that touches `view` constructs an entire hierarchy for a screen nobody is looking at.

```swift
guard isViewLoaded else { return }   // ask without causing the answer
loadViewIfNeeded()                   // the deliberate opposite
```

**`loadView`** has one job: make `self.view` exist. Nib-backed → **never override** (the nib never loads, every outlet is nil, and the crash points at the outlet rather than the cause). Programmatic → override only to supply a custom root view class, **assign, never call `super`**, and never call `loadView()` yourself.

**`viewDidLoad`** — add subviews, activate constraints, wire data sources, subscribe. And: **nothing has a final size here.** Constraints exist; nobody has solved them; the view isn't in a window.

**How often?** Once per *view load*. UIKit stopped unloading views in iOS 6 (`viewDidUnload` is gone), so effectively once per instance. The error that matters is the other direction: it is **not** once per time the user sees the screen — push twice, two instances, two calls; pop back, none.

## Geometry, which repeats

`viewWillLayoutSubviews` → Auto Layout solves → `viewDidLayoutSubviews`, the first moment "how big is this?" has a true answer.

Triggered by: first appearance, rotation, Split View/Stage Manager, **the keyboard** (safe-area insets), constraint changes, `setNeedsLayout`, Dynamic Type, scroll-view insets, and **every frame of an interactive transition** — dozens of times a second.

So it must be **idempotent** (never append, add subviews or start animations unguarded) and **cheap** (you're on the main thread inside a frame). Changing a constraint here can trigger another pass that changes it again — guard with an equality check or you've written an infinite layout loop.

**The square avatar, four honest fixes:** move it to `viewDidLayoutSubviews`; **better, put it in the view's own `layoutSubviews`** so the view knows this about itself; don't depend on `bounds` at all; or `viewIsAppearing` if it must be right before the first frame.

## Visibility, which repeats and lies a little

| Callback | Put here |
|---|---|
| `viewWillAppear` | Refresh data, reset UI state so nothing flickers |
| `viewDidAppear` | Animations, haptics, "screen viewed" analytics, camera/location, presenting |
| `viewWillDisappear` | Resign first responder, commit edits, pause |
| `viewDidDisappear` | Stop timers, release expensive sessions |

**`viewDidLoad` builds, `viewWillAppear` refreshes.** A fetch in `viewDidLoad` runs once ever and is stale forever after.

**`animated` doesn't mean "visible"** — it says a transition animation accompanied the change.

**The speculative calls — the senior detail.** User starts a swipe-back, drags 20%, lets go:

```
begins:  A.viewWillAppear      ← UIKit commits early
         B.viewWillDisappear
cancels: A.viewWillDisappear   ← and takes it back
         B.viewDidAppear
```

Screen A got `viewWillAppear` and was **never visible**. UIKit has to commit before the gesture's outcome is known, because A must be laid out and visible behind the gesture to drag toward.

Consequences: **analytics in `viewWillAppear` over-counts** (and never in testing, because you don't cancel swipes deliberately) → fire in `viewDidAppear`. Expensive work started in `willAppear` may be for nothing. Ask `transitionCoordinator?.notifyWhenInteractionChanges { $0.isCancelled }` if you need to know how the story ended.

## `viewIsAppearing`

The decade-old gap: you need **correct geometry before the first frame**. `viewWillAppear` has stale geometry; `viewDidLayoutSubviews` is correct but repeats and can land after the first frame, so the user sees a jump. People wrote flags and `DispatchQueue.main.async` hops around the missing callback.

```
viewWillAppear        geometry stale
   ↓  view added to hierarchy; size and traits now real
viewIsAppearing       geometry ACCURATE, nothing shown yet, once per appearance
   ↓
will/didLayoutSubviews → [transition] → viewDidAppear
```

Correct home for scroll-to-row, content offset, safe-area-relative positioning. **iOS 17, but back-deployed to iOS 13 when built with Xcode 15+** — check your deployment target before assuming it's unavailable.

## Containment: a contract, not an observation

> **Appearance callbacks are delivered to a child by its parent.** `UINavigationController`, `UITabBarController` and `present/dismiss` hold up their end. A container that doesn't simply never calls them — and UIKit won't notice, warn, or compensate.

So the callbacks can be **factually wrong**: a child fully visible and being tapped that has never received `viewWillAppear`.

**Symptom:** a child screen whose data never refreshes, whose analytics never fire, whose timers never start, with a breakpoint in `viewWillAppear` that is never hit. Nothing crashes; the screen looks right.

```swift
addChild(child); containerView.addSubview(child.view); child.didMove(toParent: self)
// removal: child.willMove(toParent: nil); removeFromSuperview(); child.removeFromParent()
```

That's enough, because `shouldAutomaticallyForwardAppearanceMethods` is `true`. **When you animate between children yourself**, automatic forwarding fires at view insertion — the *start* of your animation — so override it to `false` and bracket the **entire** visual transition with `beginAppearanceTransition(_:animated:)` / `endAppearanceTransition()`. Ending early is the same bug, hand-written.

**Why this is the senior answer:** "when does `viewDidAppear` fire" is a lookup; "**who** calls it, and what happens when they don't" is the mechanism, and it explains a whole family of silent bugs.

## Teardown and memory

**`didReceiveMemoryWarning` is for caches, never state.** Pre-iOS 6 UIKit unloaded off-screen views and `viewDidUnload` existed; that's gone. What's left is "drop what you can rebuild" — dropping scroll position or a draft is a data-loss bug with a plausible excuse.

**A leaked view controller is expensive** — the controller plus its whole view hierarchy, images and view models. **Diagnostic: one breakpoint in `deinit`.** Causes in frequency order: a closure capturing `self` strongly held by something long-lived; a `Timer` with a strong target (only `invalidate()` breaks it); a non-`weak` delegate; a child added and never removed; a `CADisplayLink` or discarded observer token. Then confirm with the Memory Graph Debugger → [IOS034](../IOS034/revision.md).

**Never touch `self.view` in `deinit`** unguarded — you'd build a view hierarchy during deallocation.

## Rotation versus traits

> **Size is "how much room do I have"; traits are "what kind of environment am I in".** A rotation can change both, neither, or one.

`viewWillTransition(to:with:)` + `coordinator.animate(alongsideTransition:)` makes your change part of the system's rotation animation instead of a jump at the end. Trait changes (dark mode, size class, Dynamic Type) are separate and fire when nothing moved — on iOS 17+ prefer `registerForTraitChanges` over the deprecated blanket callback. And remember `viewDidLayoutSubviews` fires after rotation anyway, so purely size-derived work may need no rotation hook at all.

## Which clock? (the short table)

| Want to… | Put it in |
|---|---|
| Read `bounds` / `safeAreaInsets` | `viewDidLayoutSubviews` |
| Make something circular from its size | **the view's own `layoutSubviews`** |
| Scroll to a row before the user sees it | `viewIsAppearing` |
| Refresh data on every visit | `viewWillAppear` |
| "Screen viewed" analytics | `viewDidAppear` |
| Start an animation / camera / present something | `viewDidAppear` |
| Stop timers, release resources | `viewDidDisappear` |
| Animate alongside rotation | `viewWillTransition` + coordinator |
| Dark mode / Dynamic Type | trait-change registration |
| Heavy parsing, decoding, disk, network | **none of them** — background queue, hop back to main |

**All of these run on the main thread**, several inside a layout or transition. Milliseconds in `viewWillAppear` are a visible stutter in the push animation; calling `present`/`dismiss` off-main is a real crash cause (hence the Main Thread Checker).

## Where the tidy list lies

- **It isn't a sequence** — four interleaved clocks, only the first two fixed relative to each other.
- **"`viewDidLoad` runs once" is a near-truth** (once per *load*), and the error that matters is thinking it's once per time the user sees the screen.
- **Appearance callbacks aren't observations** — a contract a parent can fail to honour, so they're sometimes simply wrong.
- **They're speculative** — `viewWillAppear` means "UIKit currently intends you to appear".
- **SwiftUI's `.onAppear` is not `viewDidAppear`.** Inside a `UIHostingController` it fires when SwiftUI inserts the view into its render tree, which can lead or lag. **Pick one lifecycle per screen as the source of truth for side effects** — wiring analytics to both is the standard way to double-count. → [IOS012](../IOS012/revision.md)

Still the right *mental* model, because it makes you ask: **which clock is this on, and does it repeat?** When the answer is "none of them", that's usually the signal the work belongs off the main thread or inside a view — which is also correct.

## See it for yourself

1. **Log every callback and print `view.bounds` in each.** Push, rotate, show the keyboard, pop. Which values are zero, which are wrong, which repeat.
2. **Count `viewDidLayoutSubviews`.** Rotate: several. Keyboard: several. Drag a slow swipe-back: watch it climb continuously.
3. **Cancel a swipe-back** and watch a `viewWillAppear` land on a screen that never appeared.
4. **Break containment deliberately** — `addSubview(child.view)` with no `addChild`. Child looks perfect, `viewWillAppear` never runs. Add `addChild`/`didMove` and watch them arrive.

## Quick answers

- **Why is `bounds` wrong in `viewDidLoad`?** Constraints exist, nobody has solved them, and the view isn't in a window — its size comes from a superview that hasn't decided.
- **Where does layout-dependent code go?** `viewDidLayoutSubviews` (repeats, must be idempotent), or the view's own `layoutSubviews`, or `viewIsAppearing` if it must be right before the first frame.
- **How many times does `viewDidLayoutSubviews` run?** Unbounded — dozens per second during transitions and keyboard animations.
- **`viewDidLoad` vs `viewWillAppear`?** Build once vs refresh every visit.
- **`viewWillAppear` vs `viewDidAppear`?** Before the user sees anything (no flicker) vs after the transition finished (safe for animations, analytics, presenting).
- **Does `viewWillAppear` mean the view appeared?** No — a cancelled swipe-back proves it.
- **What does `viewIsAppearing` solve?** Accurate geometry, before the first frame, once per appearance.
- **Why does my custom container's child never get `viewWillAppear`?** You skipped `addChild`/`didMove`; appearance is forwarded by the parent, not observed by UIKit.
- **Can I override `loadView` on a storyboard VC?** No — the nib never loads and every outlet is nil.
- **What does `isViewLoaded` protect against?** Forcing a view load by incidentally reading `view` — including in `deinit`.
- **`deinit` never fires. What do you check?** Closures capturing `self`, `Timer` targets, non-`weak` delegates, unremoved children; then the Memory Graph Debugger.
- **First question for any "where does this code go" decision?** Which clock is it on, and does it repeat?

---

Full depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md) · Practice: [interview-questions.md](./interview-questions.md)
