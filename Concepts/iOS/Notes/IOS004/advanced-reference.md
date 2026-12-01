# IOS004 — Advanced Reference: Presentation Architecture, Transition Machinery and Adaptivity

## 1. Architecture before components

UIKit's navigation story is built as **three cooperating layers**, and the reason each exists is worth stating before listing API:

1. **A relationship layer** that records *who shows whom* — `parent`/`children` for containment, `presentingViewController`/`presentedViewController` for modality. This layer is pure bookkeeping, has no animation in it, and is what lets UIKit forward traits, rotation, status-bar appearance and appearance callbacks correctly.
2. **A presentation layer** (`UIPresentationController`) that owns the *chrome and geometry* of a modal: what container view it lives in, what dimming/blur sits behind it, what frame it gets, and how all of that adapts when the environment changes. It is deliberately separate from animation because geometry and chrome must persist for the whole time the modal is on screen, while animation is momentary.
3. **A transition layer** (`UIViewControllerAnimatedTransitioning` + `UIViewControllerContextTransitioning` + optional `UIViewControllerInteractiveTransitioning`) that performs *one* animation from one state to another and then reports completion.

The separation is the whole design: UIKit hands you a **context** object describing the before/after state and a container to animate in, and demands only that you tell it when you're done. That contract is why the same animator object can serve a push, a present, a cancelled interactive swipe and a rotation-interrupted transition without knowing which it is.

### How the components communicate

```
present(vc:)
   │
   ├─ UIKit asks transitioningDelegate (weak) for:
   │     presentationController(forPresented:presenting:source:)   → UIPresentationController
   │     animationController(forPresented:presenting:source:)      → animator
   │     interactionControllerForPresentation(using:)              → interaction controller (optional)
   │
   ├─ UIPresentationController.presentationTransitionWillBegin()
   │     • creates containerView contents (dimming view, shadows, grabber)
   │     • frameOfPresentedViewInContainerView → final geometry
   │
   ├─ UIKit builds a UIViewControllerContextTransitioning
   │     • containerView, viewController(forKey:), view(forKey:),
   │       initialFrame(for:), finalFrame(for:), isInteractive, transitionWasCancelled
   │
   ├─ interactive?  → interactionController.startInteractiveTransition(context)
   │   non-interactive? → animator.animateTransition(using: context)
   │
   ├─ animator calls context.completeTransition(!context.transitionWasCancelled)
   │
   └─ UIPresentationController.presentationTransitionDidEnd(_ completed:)
         • completed == false → tear down chrome, relationship is rolled back
```

Execution sequence for dismissal is the mirror image, through `dismissalTransitionWillBegin` / `dismissalTransitionDidEnd`.

## 2. UIPresentationController: the object that defines a modal

```swift
final class CardPresentationController: UIPresentationController {
    private lazy var dimming: UIView = {
        let v = UIView()
        v.backgroundColor = UIColor.black.withAlphaComponent(0.4)
        v.alpha = 0
        v.addGestureRecognizer(UITapGestureRecognizer(target: self, action: #selector(tapOut)))
        return v
    }()

    // Geometry: where the presented view ends up inside the container.
    override var frameOfPresentedViewInContainerView: CGRect {
        guard let container = containerView else { return .zero }
        let height = container.bounds.height * 0.6
        return CGRect(x: 0, y: container.bounds.height - height,
                      width: container.bounds.width, height: height)
    }

    override func presentationTransitionWillBegin() {
        guard let container = containerView else { return }
        dimming.frame = container.bounds
        container.insertSubview(dimming, at: 0)
        // Ride the same animation timeline as the transition.
        presentingViewController.transitionCoordinator?.animate(alongsideTransition: { _ in
            self.dimming.alpha = 1
        })
    }

    override func presentationTransitionDidEnd(_ completed: Bool) {
        if !completed { dimming.removeFromSuperview() }
    }

    override func dismissalTransitionWillBegin() {
        presentingViewController.transitionCoordinator?.animate(alongsideTransition: { _ in
            self.dimming.alpha = 0
        })
    }

    override func dismissalTransitionDidEnd(_ completed: Bool) {
        if completed { dimming.removeFromSuperview() }
    }

    // Re-layout on rotation / size change.
    override func containerViewWillLayoutSubviews() {
        dimming.frame = containerView?.bounds ?? .zero
        presentedView?.frame = frameOfPresentedViewInContainerView
    }

    // Does the presenter's view stay in the window? (false ⇒ .overFullScreen-like)
    override var shouldRemovePresentersView: Bool { false }
}
```

Points that distinguish a senior answer:

- **`shouldRemovePresentersView`** is the actual mechanism behind the `.fullScreen` vs. `.overFullScreen` difference, and therefore behind whether the presenter receives appearance callbacks. It is not two unrelated facts — it is one property with two visible consequences.
- **`frameOfPresentedViewInContainerView`** is consulted again on every `containerViewWillLayoutSubviews`, so a presentation controller handles rotation and Stage Manager resizing by recomputing geometry, not by animating.
- **`transitionCoordinator.animate(alongsideTransition:)`** is how chrome stays in lockstep with a transition whose duration and curve you don't own — essential when the animator is supplied by someone else, or when the transition is interactive and being scrubbed.
- `presentedView` defaults to `presentedViewController.view`; override it when you wrap the presented view in a decorating container (shadow/corner/handle wrapper).

## 3. UIViewControllerContextTransitioning — what the context actually guarantees

| Member | Guarantee |
|---|---|
| `containerView` | A view you may add subviews to for the duration of the transition. Not a stable superview afterwards. |
| `viewController(forKey: .from/.to)` | Always non-nil for push/pop and present/dismiss. |
| `view(forKey: .from/.to)` | **May be nil** — notably `.from` for `.overFullScreen`-style presentations where the presenter isn't removed. Always `guard`. |
| `initialFrame(for:)` / `finalFrame(for:)` | Correct frames including presentation-controller geometry and safe areas. `.zero` for a view not participating. |
| `isInteractive` | Whether an interaction controller is driving. |
| `transitionWasCancelled` | Valid inside the completion block; pass its negation to `completeTransition`. |
| `targetTransform` | Non-identity during rotation-interrupted transitions; respect it or content appears rotated. |
| `completeTransition(_:)` | Must be called exactly once. UIKit removes the losing view for you based on the flag. |
| `updateInteractiveTransition(_:)` / `finishInteractiveTransition()` / `cancelInteractiveTransition()` | Interactive-only; `UIPercentDrivenInteractiveTransition` calls these for you. |

**Why `completeTransition` is fatal to omit.** UIKit disables user interaction on the window for the duration of a transition and only re-enables it, finalises the relationship bookkeeping, and informs the presentation controller when you report completion. Omitting it leaves the app permanently frozen with no exception and no log line. In production the symptom reported is "the app hangs when I tap this one button."

### Interruptible animators (iOS 10+)

```swift
final class SpringAnimator: NSObject, UIViewControllerAnimatedTransitioning {
    private var animator: UIViewImplicitlyAnimating?

    func transitionDuration(using ctx: UIViewControllerContextTransitioning?) -> TimeInterval { 0.45 }

    func interruptibleAnimator(using ctx: UIViewControllerContextTransitioning) -> UIViewImplicitlyAnimating {
        if let animator { return animator }                  // MUST be cached and identical per transition
        let prop = UIViewPropertyAnimator(duration: transitionDuration(using: ctx),
                                          dampingRatio: 0.85) { /* mutate properties */ }
        prop.addCompletion { _ in ctx.completeTransition(!ctx.transitionWasCancelled) }
        animator = prop
        return prop
    }

    func animateTransition(using ctx: UIViewControllerContextTransitioning) {
        interruptibleAnimator(using: ctx).startAnimation()
    }

    func animationEnded(_ transitionCompleted: Bool) { animator = nil }   // reset for reuse
}
```

`interruptibleAnimator(using:)` is what lets a user grab a running transition mid-flight and reverse it (the behaviour the system uses everywhere). The documented requirement is that it return the **same** object for the lifetime of a given transition — returning a fresh animator per call produces animations that jump or never complete. `animationEnded(_:)` is the correct place to drop state so one animator instance can serve repeated transitions.

## 4. Adaptivity: one flow, many form factors

`UIAdaptivePresentationControllerDelegate` is the mechanism by which the *same* presentation code produces a popover on iPad and a sheet on iPhone.

```swift
extension Router: UIAdaptivePresentationControllerDelegate {
    func adaptivePresentationStyle(for pc: UIPresentationController,
                                   traitCollection: UITraitCollection)
        -> UIModalPresentationStyle {
        traitCollection.horizontalSizeClass == .compact ? .formSheet : .none   // .none = don't adapt
    }

    // Swap the whole controller when adapting, not just the style.
    func presentationController(_ pc: UIPresentationController,
                                viewControllerForAdaptivePresentationStyle style: UIModalPresentationStyle)
        -> UIViewController? {
        style == .formSheet ? UINavigationController(rootViewController: pc.presentedViewController)
                            : nil
    }
}
```

- Returning `.none` means "do not adapt" — the popover stays a popover even in compact width. That is usually wrong on iPhone, where a popover degrades badly.
- `viewControllerForAdaptivePresentationStyle` exists because adapting a popover into a sheet removes the "tap outside to dismiss" affordance, so the sheet version needs a navigation bar with a Done button. Wrapping in a navigation controller at adaptation time is the canonical use.
- Adaptation is re-evaluated on **trait changes while presented** — iPad multitasking, Stage Manager resize, rotation. A presentation that only looks right in the size class it was created in is a bug that only surfaces on iPad.

### Popover specifics

```swift
vc.modalPresentationStyle = .popover
if let pop = vc.popoverPresentationController {
    pop.sourceView = button                        // or sourceItem (iOS 16+) for bar buttons
    pop.sourceRect = button.bounds
    pop.permittedArrowDirections = [.up, .down]
    pop.delegate = self
    pop.passthroughViews = [toolbar]               // keep these tappable while the popover is up
}
```

A popover with neither `sourceView`/`sourceRect` nor `barButtonItem`/`sourceItem` **raises an exception** — UIKit has nowhere to anchor the arrow. On compact widths a popover adapts to a sheet by default, which is why `popoverPresentationController` may be non-nil while the thing on screen is visibly a sheet.

## 5. UISplitViewController and multi-column navigation

```swift
let split = UISplitViewController(style: .tripleColumn)      // iOS 14+
split.setViewController(sidebar,  for: .primary)
split.setViewController(list,     for: .supplementary)
split.setViewController(detail,   for: .secondary)
split.setViewController(compactNav, for: .compact)           // the collapsed-state hierarchy
split.preferredDisplayMode = .twoBesideSecondary
split.preferredSplitBehavior = .tile
split.showsSecondaryOnlyButton = true
```

The conceptual point: a split view controller is **two different navigation topologies for one app**, and the framework switches between them when the size class collapses. On regular widths navigation means "replace the secondary column"; on compact widths the same action means "push onto a stack."

- `.compact` column (iOS 14+) lets you supply an explicit collapsed hierarchy instead of relying on the legacy automatic collapse/expand merge, which was notoriously unpredictable.
- `showDetailViewController(_:sender:)` is the adaptive primitive: it *replaces the secondary* when expanded and *pushes* when collapsed. Calling `pushViewController` directly defeats the adaptivity.
- Legacy collapse/expand hooks remain for finer control: `splitViewController(_:collapseSecondary:onto:)` and `separateSecondaryFrom:`. State that survives collapse must live in the model, not in the column's controller, because columns are rebuilt.

## 6. Status bar, orientation and appearance ownership across boundaries

These are decided by *which controller UIKit asks*, and the answer differs for containment vs. presentation:

| Property | Who decides |
|---|---|
| `preferredStatusBarStyle` / `prefersStatusBarHidden` | The presented controller once presented full-screen; otherwise the root/container. Containers forward via `childForStatusBarStyle`. |
| `supportedInterfaceOrientations` | The topmost full-screen presented controller, else the container (`UINavigationController` asks its `topViewController` only if you subclass to forward). |
| `preferredScreenEdgesDeferringSystemGestures` | Same resolution as status bar, via `childForScreenEdgesDeferringSystemGestures`. |
| `childForHomeIndicatorAutoHidden` | Container forwarding hook for the home indicator. |

Two practical consequences:

- `UINavigationController` does **not** forward `supportedInterfaceOrientations` to its top child by default. The standard fix is a subclass overriding it to return `topViewController?.supportedInterfaceOrientations`. Forgetting this is why "only this screen should be landscape" doesn't work.
- A `.pageSheet` presentation does **not** take over status-bar appearance, because it isn't full-screen; a `.fullScreen` one does. Status-bar style flickering when presenting is almost always this.
- Call `setNeedsStatusBarAppearanceUpdate()` / `setNeedsUpdateOfSupportedInterfaceOrientations()` (iOS 16+) after changing the value; the properties are pulled, not pushed.

## 7. Memory and lifetime semantics

Shared/owning relationships, stated precisely:

- `UINavigationController` **strongly retains** everything in `viewControllers`. A popped controller is released unless something else holds it — so a controller kept alive after a pop means a stray strong reference (a closure, a notification observer block, a delegate assigned strongly).
- A presenting controller **strongly retains** `presentedViewController` until dismissal completes.
- `transitioningDelegate`, `navigationController.delegate`, `presentationController.delegate` and `popoverPresentationController.delegate` are all **weak**. Transition objects created inline and not stored are deallocated before use; the symptom is silently getting the default animation.
- A deep navigation stack holds every screen's full view hierarchy and its caches. Views of off-screen controllers are **not** automatically unloaded on modern iOS (the old `viewDidUnload` mechanism was removed in iOS 6), so a 10-deep stack of image-heavy screens is 10 live hierarchies. Release large payloads in `viewDidDisappear` and rebuild in `viewWillAppear` for screens that hold decoded images or video.
- Retain-cycle shapes specific to this topic: child VC strongly holding its coordinator/router; presented VC strongly holding `presentingViewController`; a custom animator holding the context; a `UIPercentDrivenInteractiveTransition` subclass holding the view it gestures on while that view's controller holds it.

## 8. Diagnostics

```swift
// Dump the current structure: containment tree plus presentation chain.
func dumpHierarchy(_ vc: UIViewController, depth: Int = 0) {
    let pad = String(repeating: "  ", count: depth)
    print("\(pad)\(type(of: vc)) presented=\(vc.presentedViewController.map { "\(type(of: $0))" } ?? "nil")")
    vc.children.forEach { dumpHierarchy($0, depth: depth + 1) }
    vc.presentedViewController.map { dumpHierarchy($0, depth: depth + 1) }
}
```

- **"Attempt to present X on Y which is already presenting Z"** — the already-presenting no-op. Something is presenting without knowing the UI state.
- **"Unbalanced calls to begin/end appearance transitions"** — a navigation mutation during an in-flight transition, or manual appearance forwarding with `shouldAutomaticallyForwardAppearanceMethods = false` done wrong.
- **UI frozen after a custom transition** — missing `completeTransition(_:)`.
- **Transparent modal shows black** — `.fullScreen` instead of `.overFullScreen`.
- **Custom transition silently not used** — `transitioningDelegate` deallocated (weak), or `modalPresentationStyle` not set to `.custom`.
- **Swipe-back dead on one screen** — custom `leftBarButtonItem` disabled `interactivePopGestureRecognizer`.
- Debug View Hierarchy in Xcode shows the system `UITransitionView` / presentation container layers explicitly, which is the fastest way to confirm whether something is contained or presented.
- `_printHierarchy()` on `UIViewController` (private, debugger-only) prints the full containment+presentation tree in one line — useful at a breakpoint, never in shipped code.

## 9. Version differences worth naming

| Version | Change |
|---|---|
| iOS 7 | Custom view controller transitions API introduced (`UIViewControllerAnimatedTransitioning`, `UIPresentationController` arrives in iOS 8) |
| iOS 8 | `UIPresentationController`, adaptive presentation, size classes, `UIAlertController` replaces action sheets/alert views |
| iOS 10 | Interruptible, reversible animators (`interruptibleAnimator(using:)`, `UIViewPropertyAnimator`) |
| iOS 11 | Large titles, `UINavigationBar` safe-area/scroll integration, search controller in the bar |
| iOS 13 | **Default modal style becomes `.automatic`/`.pageSheet`**; swipe-to-dismiss; `isModalInPresentation`; `UIAdaptivePresentationControllerDelegate` dismissal hooks; `UINavigationBarAppearance`/`UIBarAppearance` |
| iOS 14 | `UISplitViewController` multi-column styles and `.compact` column; back-button long-press history; `backButtonDisplayMode` |
| iOS 15 | `UISheetPresentationController` with detents; `scrollEdgeAppearance` behaviour changes |
| iOS 16 | Custom detents; `sourceItem` for popovers; `UIWindowScene.requestGeometryUpdate` for orientation; `navigationItem.style`/`renameDelegate` |
| iOS 18 | `UIViewController.preferredTransition` (`.zoom`, `.coverVertical`) — system interruptible zoom for push and present; tab bar/sidebar unification on iPad |

Public-API guarantee vs. implementation detail: the **protocol contract** (supply an animator, animate into `containerView`, call `completeTransition`) is stable and documented. The **class names and layering UIKit inserts** (`UITransitionView`, `UIDropShadowView`, dimming view classes) are private implementation and have changed repeatedly — never reach into the presented view's superview chain to style a modal; override `presentedView` or supply your own presentation controller instead.
