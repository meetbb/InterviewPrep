# IOS004 — UIKit Navigation and Modal Presentation: Deep Dive

## 1. The architectural split: containment vs. presentation

Every multi-screen UIKit app is built out of exactly two composition primitives. Confusing them is the root cause of most navigation bugs, so it's worth being precise about what each one actually does to the view hierarchy.

**Containment.** A container view controller (`UINavigationController`, `UITabBarController`, `UISplitViewController`, `UIPageViewController`, or your own) declares itself the *parent* of child view controllers and inserts their views into its own view. The child's view is a genuine subview; traits, layout margins, safe areas and appearance callbacks flow down through the parent. The relationship is a **tree**: `parent`, `children`.

**Presentation.** Any view controller can present another. UIKit creates a `UIPresentationController` that owns a **container view** inserted above the presenter at the window level, places the presented controller's view inside it, and runs a transition. The relationship is a **chain**: `presentingViewController` ↔ `presentedViewController`, one link deep per controller.

Why does this matter concretely?

- A presented controller is **not** a subview of its presenter, so it isn't clipped by the presenter's bounds, isn't affected by the presenter's transforms, and doesn't inherit its layout.
- Layout and trait changes propagate down the *containment* tree automatically; across a *presentation* boundary they are mediated by the presentation controller and the adaptive-presentation delegate.
- Containment is how you build reusable screen composition; presentation is how you interrupt a flow.

```
Window
 └── UINavigationController.view            (containment)
      ├── UINavigationBar
      └── DetailViewController.view          ← child's view IS a subview
 └── UITransitionView                        (presentation, system-owned)
      └── UISheetPresentationController container
           └── ComposeNavigationController.view
```

## 2. UINavigationController internals and contracts

### The stack is the state

`viewControllers` is the single source of truth. `pushViewController` and `popViewController` are conveniences over mutating it; `setViewControllers(_:animated:)` lets you rewrite it wholesale, which is the right tool for deep links ("land the user three levels in, with a correct back path") and for login/logout flow resets.

```swift
// Deep link: construct the full back path rather than pushing three times.
nav.setViewControllers([
    HomeViewController(),
    CategoryViewController(id: categoryID),
    ProductViewController(id: productID)
], animated: false)
```

Pushing three controllers in a row animated produces visible stuttering and three overlapping transitions; a single `setViewControllers` is atomic.

### Hard rules enforced by exceptions

- A controller instance may appear in a stack **once**. Pushing a duplicate raises `NSInvalidArgumentException`.
- You cannot push a `UINavigationController` or `UITabBarController` onto a navigation stack — containers of that kind are designed to be roots or presented, not nested in a stack.
- Mutating the stack while a transition is in flight is undefined in practice: pops get dropped, or you get "Unbalanced calls to begin/end appearance transitions." Serialize navigation through a coordinator/router, or guard on the transition-coordinator state.

### navigationItem ownership

Each `UIViewController` lazily creates its own `navigationItem`. The navigation controller renders the item belonging to its `topViewController`.

```swift
final class DetailViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        navigationItem.title = "Detail"
        navigationItem.rightBarButtonItem = UIBarButtonItem(systemItem: .action, primaryAction: action)
        navigationItem.largeTitleDisplayMode = .never
        navigationItem.backButtonDisplayMode = .minimal       // iOS 14+
    }
}
```

The **back button** is a special case that trips people up: the button shown while B is on top is derived from **A's** `navigationItem.backBarButtonItem` (falling back to A's title, then "Back"). So to shorten the back title you configure the *previous* controller. iOS 14+ gives a long-press history menu built from the stack automatically, and `backButtonDisplayMode` (`.default`/`.generic`/`.minimal`) to control the label without faking a custom button.

Replacing the back button with a custom `leftBarButtonItem` has a side effect: it **disables `interactivePopGestureRecognizer`**. Users experience that as "swipe back stopped working on this one screen." If you must use a custom left item, re-enable the gesture and set yourself as its delegate carefully — re-enabling it while the stack has one controller can crash or wedge the stack, so guard on `viewControllers.count > 1`.

### Appearance callback choreography

Push A → B:

```
B.viewWillAppear(true)
A.viewWillDisappear(true)
   … animation runs …
A.viewDidDisappear(true)
B.viewDidAppear(true)
```

Two consequences for real code:

- The *will* callbacks **interleave**. Code in `B.viewWillAppear` that assumes A has released a shared resource (camera session, audio session, large caches) runs while A is still live.
- An **interactive pop that the user cancels** emits a full `viewWillAppear`/`viewWillDisappear` pair with no actual navigation. Screen-view analytics logged from `viewWillAppear` over-count; log from `viewDidAppear` and/or deduplicate, or use `transitionCoordinator`'s completion with `isCancelled`.

`UINavigationControllerDelegate` gives the authoritative hooks:

```swift
func navigationController(_ nav: UINavigationController,
                          willShow vc: UIViewController, animated: Bool)
func navigationController(_ nav: UINavigationController,
                          didShow vc: UIViewController, animated: Bool)
```

`didShow` is not called if the transition was cancelled, which makes it a better analytics anchor than appearance callbacks.

## 3. Presentation mechanics

### present / dismiss and the forwarding rules

```swift
present(composeVC, animated: true) { /* after transition */ }
dismiss(animated: true) { /* after transition */ }
```

Three forwarding behaviours you must be able to state:

1. **Presentation context forwarding.** When a child inside a navigation or tab controller presents, UIKit walks up the containment tree to the nearest ancestor that "defines a presentation context" and presents from there. That's why a sheet presented from a pushed detail controller covers the navigation bar and tab bar too. `definesPresentationContext` on the container controls this, and `.currentContext` / `.overCurrentContext` styles respect it — use it when you deliberately want a modal confined to one pane of a split view.
2. **Dismiss forwarding.** `dismiss(animated:)` on a controller that isn't presenting anything is forwarded to its `presentingViewController`. So calling `self.dismiss()` from a controller pushed inside a presented navigation controller tears down the **entire** modal, not just that screen. This is usually what you want — and occasionally dismisses far more than intended.
3. **One presentation per controller.** `presentedViewController` is a single optional. Presenting while already presenting logs *"Attempt to present … which is already presenting …"* and does nothing. To stack modals, present from the top of the chain:

```swift
var topMost: UIViewController {
    var vc = self
    while let presented = vc.presentedViewController { vc = presented }
    return vc
}
```

Relying on this walk in app code is a smell — it means something is presenting without knowing the current UI state, which a router/coordinator would own.

### Style-by-style behaviour

| Style | Presenter's view | Dismissible by user | Typical use |
|---|---|---|---|
| `.automatic` → `.pageSheet` | stays in hierarchy, visible, dimmed | yes (swipe) | default, most modals |
| `.fullScreen` | **removed** from window | no | immersive flows, media, onboarding |
| `.overFullScreen` | stays | no | translucent/blur overlays, custom HUDs |
| `.currentContext` | removed, within context bounds | no | modal inside one split-view pane |
| `.overCurrentContext` | stays, within context bounds | no | transparent overlay inside a pane |
| `.formSheet` | stays | yes | short forms on iPad |
| `.popover` | stays | yes (tap outside) | contextual controls on regular widths |
| `.custom` | your decision | your decision | bespoke presentation controller |

The crucial distinction: **`.fullScreen` removes the presenter's view from the window**, so a transparent presented view shows *black*, not the previous screen. "My transparent modal is black" is always this. `.overFullScreen` keeps it.

### Appearance callbacks across a presentation

| Style | Presenter gets `viewWillDisappear`/`viewDidDisappear` | Presenter gets `viewWillAppear`/`viewDidAppear` on dismiss |
|---|---|---|
| `.fullScreen`, `.currentContext` | yes | yes |
| `.pageSheet`, `.formSheet`, `.overFullScreen`, `.popover` | **no** | **no** |

This single table explains the most common iOS 13 migration regression: `viewWillAppear`-based refresh logic stopped running because the default style changed from `.fullScreen` to `.pageSheet`. The durable fix is not to force `.fullScreen` — it's to stop using appearance callbacks as a data-refresh mechanism and use an explicit completion handler, delegate callback, or an observable model the screen is bound to.

## 4. Swipe-to-dismiss: the contract you must implement

iOS 13 handed users a dismissal path your buttons don't control. Three APIs cover it.

```swift
final class ComposeViewController: UIViewController {
    var hasUnsavedChanges = false

    override func viewDidLoad() {
        super.viewDidLoad()
        isModalInPresentation = hasUnsavedChanges        // block the swipe when dirty
        presentationController?.delegate = self
    }
}

extension ComposeViewController: UIAdaptivePresentationControllerDelegate {
    // 1. Veto a specific attempt.
    func presentationControllerShouldDismiss(_ pc: UIPresentationController) -> Bool {
        !hasUnsavedChanges
    }
    // 2. The user tried and was blocked — explain, don't ignore.
    func presentationControllerDidAttemptToDismiss(_ pc: UIPresentationController) {
        presentDiscardConfirmation()
    }
    // 3. The user's swipe completed. NOT called for dismiss(animated:).
    func presentationControllerDidDismiss(_ pc: UIPresentationController) {
        delegate?.composeDidFinish(self)
    }
    // Also available: presentationControllerWillDismiss(_:)
}
```

Semantics worth stating precisely in an interview:

- `isModalInPresentation = true` blocks swipe-dismiss **unconditionally**; `presentationControllerShouldDismiss` blocks it **per attempt**. Use the property for a persistent state, the delegate method for a decision.
- Blocking without implementing `didAttemptToDismiss` produces a sheet that rubber-bands and does nothing — users read that as a frozen app. Always pair them.
- `presentationControllerDidDismiss` fires **only** for user-driven dismissal. The standard structure is one `finish()` method called from both the delegate and the Done-button handler, so cleanup happens exactly once on either path.
- `isModalInPresentation` must be set on the controller that is actually presented. If you present a `UINavigationController` wrapping your form, set it on the navigation controller (or the nav controller forwards nothing — the sheet belongs to the nav controller) and set the delegate on *its* `presentationController`.

## 5. UISheetPresentationController (iOS 15+)

```swift
let nav = UINavigationController(rootViewController: FilterViewController())
if let sheet = nav.sheetPresentationController {
    sheet.detents = [
        .medium(),
        .large(),
        .custom(identifier: .init("compact")) { context in 0.25 * context.maximumDetentValue } // iOS 16+
    ]
    sheet.selectedDetentIdentifier = .medium
    sheet.prefersGrabberVisible = true
    sheet.prefersScrollingExpandsWhenScrolledToEdge = false  // scroll content, don't grow the sheet
    sheet.largestUndimmedDetentIdentifier = .medium          // content behind stays interactive
    sheet.prefersEdgeAttachedInCompactHeight = true          // landscape iPhone: attach to edge
    sheet.widthFollowsPreferredContentSizeWhenEdgeAttached = true
    sheet.preferredCornerRadius = 20
    sheet.delegate = self                                    // sheetPresentationControllerDidChangeSelectedDetentIdentifier
}
present(nav, animated: true)
```

Properties worth understanding rather than memorising:

- **`largestUndimmedDetentIdentifier`** is what makes a "non-blocking" sheet (map filter panel, playback controls): at or below that detent there's no dimming view, so touches reach the content behind. Above it, the sheet becomes modal. Setting it is the difference between a sheet and a true inspector.
- **`prefersScrollingExpandsWhenScrolledToEdge`** resolves the ambiguity of "I'm scrolling a list inside a medium sheet — do I scroll the list or grow the sheet?" Default `true` grows the sheet; set `false` for sheets whose content should scroll in place.
- Animate detent changes inside `sheet.animateChanges { sheet.selectedDetentIdentifier = .large }`.

Before iOS 15 all of this required a custom `UIPresentationController` plus a pan-gesture-driven interactive transition — several hundred lines, and the reason every app had a slightly different, slightly wrong bottom sheet. Knowing that history is how you justify *not* writing a custom one today.

## 6. Custom transitions

The transition system has three roles. Keep them separate in your head:

| Role | Protocol / class | Responsibility |
|---|---|---|
| Vendor | `UIViewControllerTransitioningDelegate` (or `UINavigationControllerDelegate`) | Supply the animator / interaction controller / presentation controller |
| Animator | `UIViewControllerAnimatedTransitioning` | Perform the animation for one direction |
| Presentation | `UIPresentationController` | Own the container view, chrome, and final frames |

### Minimal animator

```swift
final class FadeAnimator: NSObject, UIViewControllerAnimatedTransitioning {
    func transitionDuration(using ctx: UIViewControllerContextTransitioning?) -> TimeInterval { 0.3 }

    func animateTransition(using ctx: UIViewControllerContextTransitioning) {
        guard let to = ctx.viewController(forKey: .to),
              let toView = ctx.view(forKey: .to) else {
            ctx.completeTransition(false); return
        }
        let container = ctx.containerView
        toView.frame = ctx.finalFrame(for: to)
        toView.alpha = 0
        container.addSubview(toView)

        UIView.animate(withDuration: transitionDuration(using: ctx)) {
            toView.alpha = 1
        } completion: { _ in
            // MANDATORY, and must reflect whether the transition was cancelled.
            ctx.completeTransition(!ctx.transitionWasCancelled)
        }
    }
}
```

Non-negotiable rules:

- **You must add the `.to` view to `ctx.containerView` yourself.** UIKit doesn't do it for you.
- **You must call `completeTransition(_:)` exactly once**, passing `!ctx.transitionWasCancelled`. Forget it and UIKit never finishes the transition: the UI stays frozen with touches disabled, with no crash and no log. This is *the* classic custom-transition bug.
- For a cancelled transition, UIKit removes the `.to` view for you when you report `false` — don't remove it manually.
- Use `ctx.finalFrame(for:)` rather than computing frames from bounds; it accounts for the presentation controller's `frameOfPresentedViewInContainerView`.

### Wiring it up

```swift
// Modal
extension Router: UIViewControllerTransitioningDelegate {
    func animationController(forPresented presented: UIViewController,
                             presenting: UIViewController,
                             source: UIViewController) -> UIViewControllerAnimatedTransitioning? { FadeAnimator() }
    func animationController(forDismissed dismissed: UIViewController)
        -> UIViewControllerAnimatedTransitioning? { FadeAnimator() }
    func interactionControllerForDismissal(using animator: UIViewControllerAnimatedTransitioning)
        -> UIViewControllerInteractiveTransitioning? { interactionController }
    func presentationController(forPresented: UIViewController, presenting: UIViewController?,
                                source: UIViewController) -> UIPresentationController? { MyPresentationController(...) }
}
vc.modalPresentationStyle = .custom
vc.transitioningDelegate = router        // NOT retained by UIKit — you must keep it alive

// Push/pop
extension Router: UINavigationControllerDelegate {
    func navigationController(_ nav: UINavigationController,
                              animationControllerFor operation: UINavigationController.Operation,
                              from: UIViewController, to: UIViewController)
        -> UIViewControllerAnimatedTransitioning? { operation == .push ? FadeAnimator() : nil }
}
```

`transitioningDelegate` is **weak**. A very common crash/"my custom transition reverted to the default" is assigning a freshly created delegate object that is immediately deallocated. Hold it on the presenting object or the coordinator.

### Interactive transitions

```swift
final class SwipeDismissInteraction: UIPercentDrivenInteractiveTransition {
    @objc func handlePan(_ gesture: UIPanGestureRecognizer) {
        let progress = min(max(gesture.translation(in: view).y / view.bounds.height, 0), 1)
        switch gesture.state {
        case .changed: update(progress)
        case .ended:   progress > 0.4 || gesture.velocity(in: view).y > 800 ? finish() : cancel()
        case .cancelled, .failed: cancel()
        default: break
        }
    }
}
```

`UIPercentDrivenInteractiveTransition` drives the animator's animations as a paused, scrubbable timeline — which is why animator code should use `UIView.animate` or a `UIViewPropertyAnimator`, not `CADisplayLink`-driven manual stepping. Decide completion on **both** distance and velocity; distance alone feels sluggish and is the main reason custom swipe-backs feel worse than the system one.

### When not to do any of this

iOS 18 added `preferredTransition`:

```swift
detailVC.preferredTransition = .zoom { _ in sourceCell }   // continuous, interruptible zoom
nav.pushViewController(detailVC, animated: true)
```

For the common "tap a thumbnail, it expands into the detail screen" case this replaces a custom animator plus interaction controller with one line, and gets interruptibility and accessibility handling for free. A senior answer should name the system option before describing the manual one.

## 7. View controller containment

Writing your own container is the mechanism behind tab bars, page controllers, onboarding carousels and sliding menus.

```swift
func install(_ child: UIViewController, in container: UIView) {
    addChild(child)                                  // 1. establishes parent/child, calls willMove(toParent:)
    container.addSubview(child.view)                 // 2. view hierarchy
    child.view.frame = container.bounds              // 3. layout (or constraints)
    child.view.translatesAutoresizingMaskIntoConstraints = false
    NSLayoutConstraint.activate([
        child.view.topAnchor.constraint(equalTo: container.topAnchor),
        child.view.bottomAnchor.constraint(equalTo: container.bottomAnchor),
        child.view.leadingAnchor.constraint(equalTo: container.leadingAnchor),
        child.view.trailingAnchor.constraint(equalTo: container.trailingAnchor),
    ])
    child.didMove(toParent: self)                    // 4. completes the handshake
}

func remove(_ child: UIViewController) {
    child.willMove(toParent: nil)
    child.view.removeFromSuperview()
    child.removeFromParent()                         // calls didMove(toParent: nil)
}
```

- `addChild`/`removeFromParent` manage the relationship and **retain** the child; `willMove`/`didMove` bracket the change so the child can react.
- Skipping `didMove(toParent:)` leaves the child in a half-attached state: appearance callbacks, trait propagation and rotation forwarding misbehave in ways that look random.
- By default the container forwards appearance callbacks automatically. Override `shouldAutomaticallyForwardAppearanceMethods` to `false` only if you manually call `beginAppearanceTransition(_:animated:)` / `endAppearanceTransition()` — the "Unbalanced calls to begin/end appearance transitions" warning comes from getting that wrong.

## 8. Routing architecture: who decides where to go

The dangerous default is for each view controller to construct and present the next one. That couples every screen to every other screen, makes deep links impossible to implement consistently, and makes screens untestable in isolation.

```swift
protocol ProductListDelegate: AnyObject {
    func productList(_ vc: ProductListViewController, didSelect id: String)
}

final class ProductListViewController: UIViewController {
    weak var delegate: ProductListDelegate?          // weak — the coordinator owns the VC
}

final class ShopCoordinator: ProductListDelegate {
    private let nav: UINavigationController

    func productList(_ vc: ProductListViewController, didSelect id: String) {
        let detail = ProductViewController(id: id)
        detail.delegate = self
        nav.pushViewController(detail, animated: true)
    }

    func handle(deepLink: DeepLink) {
        switch deepLink {
        case .product(let id):
            nav.dismiss(animated: false)              // clear any modal first
            nav.setViewControllers([makeList(), ProductViewController(id: id)], animated: false)
        }
    }
}
```

What this buys, and what an interviewer is listening for:

- Screens emit **intent** ("item selected"), the coordinator decides **presentation** (push? sheet? replace?). The same screen then works inside a push flow, a sheet, or an iPad split view.
- Deep links become a single function that can rebuild an arbitrary stack with `setViewControllers`, instead of a chain of pushes racing each other.
- Modal state is knowable: the coordinator knows whether something is presented, so you never need the `topMost` walk or hit the already-presenting no-op.
- Ownership is explicit: coordinators own child coordinators, view controllers hold **weak** delegates. The reverse (VC strongly holding the coordinator that holds the VC) is a textbook retain cycle, and it leaks an entire screen graph per flow.

## 9. Interview-relevant contrasts

- **Containment vs. presentation**: subview in a tree vs. separate container in a chain.
- **`.fullScreen` vs. `.overFullScreen`**: presenter's view removed vs. retained — decides whether transparency works and whether appearance callbacks fire.
- **`.currentContext` vs. `.overCurrentContext`**: same distinction, scoped to the presentation context instead of the window.
- **`isModalInPresentation` vs. `presentationControllerShouldDismiss`**: persistent block vs. per-attempt veto.
- **`presentationControllerDidDismiss` vs. `dismiss(animated:)` completion**: user-driven only vs. programmatic only — you need both.
- **`pushViewController` vs. `setViewControllers`**: incremental vs. atomic stack rewrite (the deep-link tool).
- **Custom animator vs. `preferredTransition = .zoom`**: full control vs. system-quality interruptible transition for free.
- **Appearance callbacks vs. `UINavigationControllerDelegate.didShow`**: fire on cancelled interactive pops vs. only on committed navigation.
