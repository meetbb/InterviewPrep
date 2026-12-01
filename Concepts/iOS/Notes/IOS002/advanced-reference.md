# IOS002 — UIViewController Lifecycle: Advanced Reference

Where the deep dive explains the four clocks and which callback to use, this file explains **the machinery that produces them** — what a view controller is structurally, the appearance state machine that parents drive on their children, where the layout callbacks sit inside the run loop, why a sheet silently broke everyone's `viewWillAppear` refresh in iOS 13, and which parts of all this are contractual versus merely observed.

It marks the boundaries with [IOS004](../IOS004/revision.md) (navigation and presentation), [IOS008](../IOS008/revision.md) (the Auto Layout engine inside the layout pass), [IOS012](../IOS012/revision.md) (SwiftUI interop) and [IOS035](../IOS035/revision.md) (the render pipeline the layout pass feeds).

---

## 1. What a view controller structurally is

A `UIViewController` is a node in **three** structures at once, and most of this concept's surprises come from the three not agreeing.

**1. The containment tree** — `parent`, `children`, `presentedViewController`, `presentingViewController`. This is the tree that *drives the lifecycle*: appearance callbacks, trait propagation, status-bar and home-indicator preferences, rotation support, and `preferredContentSize` all flow along it.

**2. The view tree** — `view`, `superview`, `subviews`. This is what gets laid out and composited.

**3. The responder chain** — a `UIViewController` *is* a `UIResponder`. A view's `next` responder is its superview, except that **a view which is a controller's root view points at the controller**, which then points at its parent controller or its presenting controller. This is why a view controller can implement `UIResponder` actions, receive keyboard notifications meaningfully, and participate in `becomeFirstResponder` chains.

The three can legitimately diverge, and the divergence is a diagnosis tool:

| Symptom | Likely divergence |
|---|---|
| Child screen visible but inert — no appearance callbacks | View added to the view tree; **never added to the containment tree** (`addChild` skipped) |
| Child gets callbacks but isn't visible | In the containment tree; its view was never added, or has zero size |
| Rotation/status-bar/trait overrides ignored | Containment tree intact but the preference query walks a path you didn't expect (`childForStatusBarStyle` and friends) |
| Responder actions / first-responder behaviour wrong | View tree reparented without the controller relationship following it |

> **The lifecycle rides on the containment tree, not on the view tree.** `addSubview` makes something visible; `addChild` makes it *alive*. Conflating them is the single most common containment bug, and this is the sentence that explains why.

---

## 2. The appearance state machine

Appearance callbacks are not emitted by observation. UIKit maintains, per view controller, an **appearance state** — effectively *disappeared → appearing → appeared → disappearing → disappeared* — and the callbacks are the transitions of that machine. A parent (or `present`/`dismiss`) drives the machine on its children.

```
                 beginAppearanceTransition(true)         endAppearanceTransition()
   disappeared ────────────────────────────► appearing ──────────────────────────► appeared
        ▲            (emits viewWillAppear)                 (emits viewDidAppear)      │
        │                                                                              │
        │        endAppearanceTransition()        beginAppearanceTransition(false)      │
        └──────────────────────── disappearing ◄────────────────────────────────────────┘
              (emits viewDidDisappear)              (emits viewWillDisappear)
```

Three properties of this design that matter in practice:

**The callbacks are effects, not causes.** `beginAppearanceTransition(_:animated:)` and `endAppearanceTransition()` are the real API; `viewWillAppear` is what UIKit emits as the machine moves. Standard containers call these for you. That is the whole of the "contract, not observation" claim from the deep dive, stated mechanically.

**It is a state machine, so redundant transitions are absorbed.** Driving it to a state it is already in emits nothing. This is why a half-correct custom container sometimes appears to work — and why `beginAppearanceTransition` calls must be **balanced** with `endAppearanceTransition`, or a controller is left parked in `appearing` forever, never to receive `viewDidAppear` again.

**Forwarding composes down the containment tree.** A tab bar controller inside a navigation controller inside your custom container works because each parent forwards to its children, each honouring `shouldAutomaticallyForwardAppearanceMethods`. Set that to `false` and you have taken responsibility for **the entire subtree below you**, not just your immediate children — which is why the manual route is worth taking only when you genuinely animate your own transitions.

**Interactive cancellation is reconciliation, not prediction.** UIKit drives the machine to the intended end state when the gesture begins, and drives it back if the gesture is cancelled. There is no "maybe appearing" state, which is precisely why `viewWillAppear` cannot be a promise and why `UIViewControllerTransitionCoordinator.notifyWhenInteractionChanges` exists as the authoritative source of "did it actually happen".

---

## 3. Where the layout callbacks sit in the run loop

The layout callbacks are not called when you change something. They are called later, in a defined phase of the run loop, and knowing that phase explains both the batching and the thrash.

```
main run loop iteration
  │
  ├─ events, timers, your code  ──►  setNeedsLayout() marks views dirty
  │                                  (constraint changes, bounds changes,
  │                                   safe-area changes all mark dirty)
  │
  ├─ run loop observer, before CATransaction commit:
  │     deferred LAYOUT pass, top-down over dirty views:
  │        viewWillLayoutSubviews()
  │        Auto Layout solves the subtree        → [IOS008]
  │        UIView.layoutSubviews() for each view
  │        viewDidLayoutSubviews()
  │
  ├─ display pass (draw(_:) for views needing it)
  │
  └─ CATransaction commit → layer tree to the render server  → [IOS035]
```

What follows from the diagram:

**Changing ten constraints causes one layout pass, not ten.** Invalidation is marking; work is deferred to the phase. This is the entire reason `setNeedsLayout` exists as a distinct call from `layoutIfNeeded`.

**`layoutIfNeeded()` forces the pass to happen *now*, synchronously, out of phase.** It is the right tool when you must measure before the frame ends (animating a height change, measuring text) and the wrong tool everywhere else — each call is a synchronous layout you've taken out of the batch.

**Layout runs before the commit, so it runs every frame of an animation that changes geometry.** An interactive swipe or a keyboard animation is a sequence of frames, each with a bounds change, each therefore with a layout pass. That is the mechanism behind "dozens of times a second".

**A layout loop is a real failure mode, not a slowdown.** Mutating a constraint inside `viewDidLayoutSubviews` re-marks the subtree dirty, so the phase runs again, mutates again, and UIKit will eventually complain about an unsatisfiable or non-converging layout. Guard with an equality check against the last applied value.

**Top-down matters.** The pass walks parents before children, so a parent that resizes a child in `viewDidLayoutSubviews` has already had its own callback — which is why "my child's `viewDidLayoutSubviews` sees a stale size" is usually a parent that changes geometry too late in the phase.

---

## 4. Presentation style changes which callbacks you get

The most expensive single piece of knowledge in this concept, because it broke a large fraction of shipping apps once and still trips people.

**The setup.** For years, a modal edit screen was presented full-screen. The presenter's view was removed from the window, so it received `viewWillDisappear`/`viewDidDisappear`; on dismissal it received `viewWillAppear`/`viewDidAppear`. Everyone put "refresh the list after editing" in `viewWillAppear`. It worked.

**What changed.** In iOS 13 the **default `modalPresentationStyle` became `.pageSheet`**, which presents a card that leaves the presenter visible underneath.

**The consequence.** The presenter never disappears, so:

| Presentation style | Presenter gets disappear/appear callbacks? |
|---|---|
| `.fullScreen`, `.currentContext` (covering) | **Yes** — its view leaves the hierarchy |
| `.pageSheet` / `.formSheet` (iOS 13 default) | **No** — it stays visible behind the card |
| `.overFullScreen`, `.overCurrentContext` | **No** — deliberately non-covering |
| `.popover` | **No** |
| Custom (`UIPresentationController`) | **Whatever your presentation controller declares** |

So apps that recompiled against the iOS 13 SDK found their post-edit refresh silently stopped running. No crash, no warning, no diff in their own code.

**The lessons, in order of generality:**

1. **"My view appeared" is not "a modal above me was dismissed".** They coincided for years by accident of presentation style.
2. **The correct mechanism is an explicit result**, not a lifecycle callback: a completion handler, a delegate callback, a closure, a view-model observation — something that says *the edit finished*, which is what you actually cared about. Lifecycle callbacks as a proxy for "something else finished" is the design error.
3. **For the sheet-specific case** — including the user dragging a card down — the hook is `UIAdaptivePresentationControllerDelegate` (`presentationControllerDidDismiss(_:)`), because a swipe-dismissed sheet never runs your dismissal completion block.

A related lazy-loading fact from the same family: a `UITabBarController` does not load the views of unselected tabs. Tab 3's `viewDidLoad` runs the first time the user selects it, not at launch — so "I loaded the data in `viewDidLoad`" behaves differently per tab, and launch-time measurements change when a tab's default selection changes.

---

## 5. `viewIsAppearing` and SDK-conditional behaviour

Worth one section, because it demonstrates a mechanism that explains many iOS behaviour changes.

`viewIsAppearing(_:)` is declared iOS 17, yet it is **called on iOS 13 and later when the app is built with Xcode 15 or newer**. That's not a contradiction — it is UIKit using a *linked-on-or-after* check: the framework asks which SDK the binary was built against and alters behaviour accordingly.

This is the same mechanism behind a long list of "it changed when we updated Xcode" surprises, including the `.pageSheet` default in §4. The practical consequences:

- **A behaviour change can arrive from recompiling, with no code change and no OS upgrade.** Treat an SDK bump as a behavioural change in its own right and read the release notes for "linked on or after" language.
- **Deployment target and build SDK answer different questions.** "Can I call this API?" is availability; "will the framework behave the new way?" is the linked-on-or-after check. For `viewIsAppearing` the answer is that most codebases can use it today — check the build SDK, not just the minimum OS.

Where it lands in the sequence (and why it's useful) is in the deep dive. The structural point here: it closed the gap between *"geometry is now real"* and *"the user can now see it"*, which previously had no callback between them.

---

## 6. State restoration: the part that was replaced

A view controller once participated directly in restoring the UI after termination, via `restorationIdentifier`, `restorationClass`, and `encodeRestorableState(with:)` / `decodeRestorableState(with:)`, finishing with `applicationFinishedRestoringState()`.

It fell out of use for reasons worth being able to state, because they're design lessons rather than trivia:

- **Identification was fragile.** Restoration matched controllers by a *path* of identifiers through the hierarchy, so any refactor of the containment structure silently broke restoration — a failure with no compile error and no runtime complaint.
- **It restored objects, not intent.** You were encouraged to serialise view-controller state, which couples your persistence format to your UI structure. The modern approach records *what the user was doing* (`NSUserActivity`) and lets you rebuild the UI however it currently looks.
- **Scenes changed the unit of restoration.** With multiple windows, "the app's UI state" stopped being a single thing; the per-scene record (`UISceneSession.stateRestorationActivity`) is the right granularity. → [IOS001](../IOS001/revision.md) §6, [IOS003](../IOS003/revision.md)

Know it exists, know why it lost, and recognise it in an old codebase. Don't build new work on it.

---

## 7. `UIHostingController`: two lifecycles in one object

The interop edge most likely to produce a real bug. A hosting controller is a `UIViewController` with a UIKit lifecycle, wrapping a SwiftUI view with **its own, differently-governed** lifecycle.

| UIKit side | SwiftUI side |
|---|---|
| `viewDidLoad` — views constructed | `body` evaluated (possibly many times, possibly before any appearance) |
| `viewWillAppear` / `viewDidAppear` — driven by the containment tree | `.onAppear` — fires when SwiftUI inserts the view into its **render** tree |
| Once per load / once per navigation | Tied to SwiftUI's own identity and diffing rules |

Where they diverge in practice:

- **Lazy containers.** Inside a `UITabBarController`, `List`, or `LazyVStack`, SwiftUI may not insert (and so not `.onAppear`) content the user hasn't reached, even though the hosting controller's `viewDidLoad` has run.
- **Identity-driven re-appearance.** SwiftUI can re-run `.onAppear` because a view's identity changed, with no UIKit appearance transition at all.
- **`body` is not a lifecycle callback.** It can run repeatedly, speculatively, and off the back of unrelated state changes. Side effects there are a bug ([IOS007](../IOS007/revision.md)).

> **Pick one lifecycle per screen as the source of truth for side effects**, and let the other one be purely presentational. Analytics wired to both `viewDidAppear` and `.onAppear` is the standard route to double-counted screen views, and the bug is invisible until someone compares numbers with the backend. → [IOS012](../IOS012/revision.md)

---

## 8. Threading, and why the checker exists

Every callback in this concept is invoked by UIKit **on the main thread**, as part of the main run loop. UIKit's rule is that its objects are main-thread-confined except where documented otherwise (a short list, mostly image decoding and some drawing into your own context).

Two failure modes, with different signatures:

**Calling in from another thread.** `present`, `dismiss`, setting a text property, mutating a data source from a network completion handler. Symptoms are *non-deterministic*: it usually works, then corrupts internal UIKit state, then crashes somewhere unrelated with a stack that implicates UIKit rather than you. The Main Thread Checker exists because that stack is useless for finding the cause; enable it and the complaint arrives at the offending call.

**Blocking the main thread inside a callback.** A synchronous disk read in `viewWillAppear` is a stall inside the push animation. The same read in `viewDidLayoutSubviews` is a stall repeated per frame. At the extreme it becomes a watchdog termination, which arrives in your dashboard as a crash → [IOS001](../IOS001/revision.md) §5.

The modern spelling of the rule is `@MainActor`: annotate the types that own UI, and the compiler enforces at build time what the checker previously caught at runtime → [IOS026](../IOS026/revision.md).

---

## 9. Testing lifecycle-dependent code

Lifecycle callbacks are genuinely awkward to test, and the standard approaches differ in how much they lie to you.

**Calling the callbacks directly** (`vc.viewDidLoad()`, `vc.viewWillAppear(false)`) exercises *your method bodies* and nothing else. No layout runs, no geometry exists, no appearance state machine moves, ordering is whatever you wrote in the test. It gives real coverage of your code and zero evidence about UIKit's sequencing — fine, as long as nobody mistakes it for the latter.

**Attaching to a window** is what actually drives UIKit:

```swift
let window = UIWindow(frame: UIScreen.main.bounds)
window.rootViewController = vc
window.makeKeyAndVisible()
vc.view.layoutIfNeeded()      // force the layout pass; don't wait for a frame
```

Now the real sequence runs. The costs: it needs a host application, it's slower, and it is still not identical to production (no real transitions unless you drive them, and `viewDidAppear` timing depends on animations you probably disabled).

**The architectural answer, and the one to give in an interview:** make the behaviour not depend on the callback.

```swift
// hard to test
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    let items = try? store.fetch()
    tableView.reloadData()
}

// the same logic, testable without UIKit
func refresh() { viewModel.reload() }            // ← unit-test this
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated); refresh()    // ← one line of glue
}
```

The callback becomes a one-line adapter whose only job is choosing the moment. The thing worth testing is the behaviour, and it no longer requires a window, a run loop, or UIKit at all.

---

## 10. Public contract versus implementation detail

**Contractual — build on these:**

- The documented order within one load: `loadView` → `viewDidLoad`, and within one appearance: `viewWillAppear` → `viewIsAppearing` → layout callbacks → `viewDidAppear`.
- That `viewWillLayoutSubviews`/`viewDidLayoutSubviews` may be called **any number of times**, and that `bounds`/`safeAreaInsets` are valid in the latter.
- That geometry and traits are accurate in `viewIsAppearing`.
- That appearance methods are forwarded to children when `shouldAutomaticallyForwardAppearanceMethods` is `true`, and that `beginAppearanceTransition`/`endAppearanceTransition` drive them when it is `false`.
- That `view` is lazily created, that `isViewLoaded` reports it, and that `loadViewIfNeeded()` forces it.
- That non-covering presentation styles do **not** send disappear callbacks to the presenter.
- That all of these are invoked on the main thread.
- `UIViewControllerTransitionCoordinator` semantics, including `isCancelled` and `notifyWhenInteractionChanges`.

**Implementation detail — observe, never depend on:**

- **The exact number and timing of layout passes** for a given interaction. Directionally knowable, never countable. Code that depends on "the second call" is broken by design.
- **The internal appearance-state names and storage.** The transitions are contractual; the machine's representation is not.
- **Exactly when a container loads a child's view** (tab bars, page controllers, nav stacks). Laziness is observable but not promised in detail.
- **Whether `viewDidLoad` can run twice.** UIKit stopped unloading views in iOS 6; don't write code that *requires* a second load, and don't write code that breaks catastrophically if one happens.
- **Where `.onAppear` falls relative to UIKit's appearance callbacks** in a hosting controller. It has moved between releases.
- **The private transition and presentation-controller internals** that custom transitions sit on top of.
- **Memory-warning delivery timing and thresholds** → [IOS018](../IOS018/revision.md).

The senior behaviour is voicing the split: *"geometry is valid in `viewDidLayoutSubviews` and that's contractual — but how many times it's called for one keyboard animation isn't, so the code has to be idempotent rather than counted."*

---

## 11. Version landmarks that reshaped this API

| Release | Change, and what it moved |
|---|---|
| iPhone OS 2–5 | `viewDidUnload` exists; UIKit unloads off-screen views under pressure. Lifecycle code had to tolerate a second `viewDidLoad` |
| iOS 5 | **View controller containment becomes public** (`addChild`, `beginAppearanceTransition`): custom containers become legitimate, and so does getting them wrong |
| iOS 6 | **`viewDidUnload` removed**; views are no longer unloaded. `viewDidLoad` becomes effectively once-per-instance. Auto Layout ships → [IOS008](../IOS008/revision.md) |
| iOS 7 | Custom view controller transitions and **interactive** transitions ship — the origin of speculative appearance callbacks and the transition coordinator |
| iOS 8 | **Trait collections and size classes**: rotation is reframed as a size/trait change (`viewWillTransition(to:with:)` replaces the old rotation trio). Adaptive presentation |
| iOS 11 | **Safe area** replaces top/bottom layout guides; safe-area changes become a routine cause of extra layout passes |
| iOS 13 | **`.pageSheet` becomes the default presentation style** — the silent appearance-callback change of §4. Scenes change where UI state lives → [IOS003](../IOS003/revision.md) |
| iOS 13+ | SwiftUI and `UIHostingController`: a second lifecycle inside a view controller → §7 |
| iOS 16 | `UIViewController` adopts more declarative configuration; `NavigationStack` makes SwiftUI navigation state-driven → [IOS010](../IOS010/revision.md) |
| iOS 17 | **`viewIsAppearing`** closes the pre-visible-geometry gap (back-deployed to iOS 13 via the build SDK). `traitCollectionDidChange` deprecated in favour of **trait-change registration** |

Read vertically, two arcs are worth naming in an interview:

1. **Geometry knowledge moved earlier, in steps.** Frames in `viewDidLoad` → Auto Layout and the layout pass → safe areas → `viewIsAppearing`. Each step narrows the window in which you can ask "how big am I?" and get a wrong answer without being told.
2. **Imperative callbacks gave way to declarative description.** Rotation callbacks → size/trait transitions → trait registration → SwiftUI's view identity and `scenePhase`. You increasingly *describe* what should be true for a given environment rather than being told when to recompute it — and the callback-ordering questions that dominate this concept are, in SwiftUI, largely replaced by state-ownership questions ([IOS043](../IOS043/revision.md)).

---

## 12. Reasoned trade-off summary

| Situation | Correct hook | Why |
|---|---|---|
| One-time view construction | `viewDidLoad` | Cheapest once-per-load moment; no geometry needed |
| Custom root view class | `loadView` (assign, no `super`) | The only hook that owns root-view creation |
| Anything reading `bounds` / insets | `viewDidLayoutSubviews`, idempotent | Earlier values are meaningless; later ones repeat |
| A view's own shape or internal geometry | the **view's** `layoutSubviews` | Encapsulation: survives reuse on other screens |
| Pre-visible, geometry-dependent, once | `viewIsAppearing` | No flicker, no flag, correct geometry |
| Measure before animating a height change | `layoutIfNeeded()` deliberately | The legitimate use of a synchronous out-of-phase pass |
| Refresh on every visit | `viewWillAppear` | Repeats per navigation; before the user can see it |
| "Screen viewed" analytics | `viewDidAppear` | Cancelled interactive transitions make `willAppear` over-count |
| "The modal I presented finished" | **A result callback, not a lifecycle one** | Presentation style decides whether you disappear at all (§4) |
| Sheet dismissed by a drag | `UIAdaptivePresentationControllerDelegate` | No dismissal completion block runs for a user-driven dismissal |
| Expensive session (camera, location, timers) | start `viewDidAppear`, stop `viewDidDisappear` | Pairs with the states that are certain rather than speculative |
| Custom container, no animation of your own | `addChild`/`didMove`, automatic forwarding | Least code, correct callbacks |
| Custom container with its own animated transition | forwarding `false` + begin/end bracketing the whole animation | Automatic forwarding fires at insertion, i.e. too early |
| Animate alongside rotation | `viewWillTransition` + coordinator | Anything else jumps at the end of the system animation |
| React to dark mode / Dynamic Type | trait-change registration (iOS 17+) | Not a size change; narrower than the deprecated blanket callback |
| Drop rebuildable data under pressure | memory-warning hook, **caches only** | Dropping state is data loss wearing a plausible excuse |
| Heavy parsing / decoding / disk / network | a background queue, then a main-thread hop | Every hook here is main-thread, several inside a frame |
| Testing lifecycle-dependent behaviour | extract a lifecycle-agnostic method; test that | Window-attached tests are slow and still not production |
| "It works, but only on my device/size class" | **none — print geometry in each callback first** | The commonest wasted day in this area is guessing which callback instead of measuring which clock |
