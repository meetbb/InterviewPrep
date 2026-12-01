# IOS004 — UIKit Navigation and Modal Presentation

> Depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md) · Questions: [interview-questions.md](./interview-questions.md)

---

## Simple Definition

UIKit offers two structurally different ways to move between screens:

- **Navigation (containment)** — a *container* view controller owns child view controllers and makes one of them visible. `UINavigationController` keeps them in a **stack**; `UITabBarController` keeps them side by side; `UISplitViewController` shows several at once. The child's view lives *inside* the container's view hierarchy.
- **Presentation (modality)** — one view controller **presents** another *over* everything, forming a chain rather than a hierarchy. The presented controller's view lives in a system-owned container window layer, not inside the presenter's view.

Everything else — transitions, sheets, popovers, custom animations — is a variation on those two mechanisms.

## Why It Exists

- A phone screen shows one thing at a time, so the OS needs a **single, predictable model of "where am I and how do I get back"**. A stack gives users a guaranteed reverse path and gives the framework a place to own the back button, the swipe-back gesture and the title bar.
- Interruptions (compose a mail, pick a photo, confirm a purchase) must be **self-contained and non-dismissible-by-accident**, and they must be presentable from *anywhere* without the presenter knowing where it sits in the hierarchy. That is modality.
- Both must adapt across iPhone / iPad / Catalyst without the app rewriting its flow, which is why presentation goes through an adaptive, delegate-driven layer rather than hardcoded animations.

**Analogy.** A navigation controller is a **corridor in a hotel**: you walk deeper room by room, and every room you entered is still behind you — you can only leave by walking back out (or teleporting to the lobby with `popToRootViewController`). A modal presentation is a **meeting room door that opens on top of wherever you are standing**: it covers the corridor, you finish your business, you close it, and the corridor is exactly as you left it. The analogy breaks down in one important place: the corridor is physically part of the building (containment — the child's view is a subview), while the meeting room is a separate structure dropped in front of you (presentation — a separate window-level container). That difference is the source of nearly every subtle bug in this topic.

## The two relationships in code

| | Containment (navigation) | Presentation (modal) |
|---|---|---|
| API | `pushViewController`, `setViewControllers`, `addChild` | `present(_:animated:)`, `dismiss(animated:)` |
| Parent link | `vc.parent` → container; `vc.navigationController` | `vc.presentingViewController` / `presentedViewController` |
| View hierarchy | Child's view is a **subview** of the container's view | Presented view is in a **separate container view** managed by a `UIPresentationController` |
| Shape | Tree (one parent, many children) | Chain (each VC presents at most **one** VC at a time) |
| Ownership | Container **strongly retains** children (`viewControllers`) | Presenter **strongly retains** the presented VC |

## UINavigationController essentials

```swift
nav.pushViewController(detail, animated: true)
nav.popViewController(animated: true)
nav.popToRootViewController(animated: true)
nav.popToViewController(someVC, animated: true)
nav.setViewControllers([a, b, c], animated: true)   // arbitrary stack rewrite
```

- `viewControllers` is the stack, index 0 = root, last = `topViewController`. `visibleViewController` is `topViewController` **unless the nav controller is presenting a modal**, in which case it's the modal.
- **Titles and bar buttons belong to the child, not the container.** You configure `self.navigationItem` on the pushed controller; the navigation controller reads it. Setting bar items on the nav controller is a common beginner error.
- The **back button is owned by the previous controller's** `navigationItem.backBarButtonItem`, not by the one being shown. iOS 14+ adds `backButtonDisplayMode` and long-press back-history menu for free.
- Nothing is pushed without a nav controller: `self.navigationController` is `nil` and the push silently does nothing — check this first when "the push does nothing."
- Pushing the **same instance twice** onto one stack throws an exception. So does pushing a `UINavigationController` or `UITabBarController` onto a nav stack.

## Modal presentation styles

| Style | Behaviour |
|---|---|
| `.automatic` | **Default since iOS 13** — resolves to `.pageSheet` for most controllers |
| `.pageSheet` | Card sheet, swipe-to-dismiss, presenter stays visible behind |
| `.formSheet` | Centered inset sheet on regular widths; sheet on compact |
| `.fullScreen` | Covers everything; presenter's view is **removed from the window** |
| `.overFullScreen` / `.overCurrentContext` | Covers, but presenter's view **stays in the hierarchy** — required for translucent overlays |
| `.currentContext` | Covers only the *context* VC's area (e.g. inside a split view pane) |
| `.popover` | Anchored bubble on regular widths; adapts to sheet on compact |
| `.custom` | You supply a `UIPresentationController` via `transitioningDelegate` |

## The iOS 13 default change — most-tested single fact

Before iOS 13 the default was `.fullScreen`. Since iOS 13 it is `.automatic` → `.pageSheet`. Two consequences:

1. **Appearance callbacks stop firing on the presenter.** With a sheet the presenter is still visible, so it receives **no** `viewWillDisappear` / `viewDidDisappear`, and **no** `viewWillAppear` / `viewDidAppear` on dismissal. Code that refreshed data in `viewWillAppear` after dismissing a modal silently stopped working on iOS 13. With `.fullScreen` those callbacks *do* fire.
2. **The user can swipe the sheet away**, bypassing your "Done"/"Cancel" buttons entirely. Any cleanup in the button handler is skipped.

Fixes: set `modalPresentationStyle = .fullScreen` explicitly if you need the old behaviour, use `isModalInPresentation = true` to block the swipe, and implement `UIAdaptivePresentationControllerDelegate` for the dismissal you can't control.

## Controlling and observing sheet dismissal

```swift
vc.isModalInPresentation = true         // disables swipe-to-dismiss (iOS 13+)
vc.presentationController?.delegate = self

func presentationControllerDidAttemptToDismiss(_ pc: UIPresentationController) {
    // User swiped but it's blocked — show "Discard changes?"
}
func presentationControllerShouldDismiss(_ pc: UIPresentationController) -> Bool {
    return !hasUnsavedChanges
}
func presentationControllerDidDismiss(_ pc: UIPresentationController) {
    // Swipe-dismiss completed — your only hook; dismiss(animated:) does NOT call this
}
```

`presentationControllerDidDismiss` fires for **user-driven** dismissal only. Programmatic `dismiss(animated:)` does not call it — which is why "cleanup runs twice or not at all" bugs appear. Route both paths into one method.

## Sheet detents (iOS 15+)

```swift
if let sheet = vc.sheetPresentationController {
    sheet.detents = [.medium(), .large()]
    sheet.prefersGrabberVisible = true
    sheet.prefersScrollingExpandsWhenScrolledToEdge = false
    sheet.largestUndimmedDetentIdentifier = .medium   // interact with content behind
    sheet.selectedDetentIdentifier = .medium
}
```

`UISheetPresentationController` turned what used to be a custom-presentation-controller project into four lines. iOS 16 adds `.custom { context in 0.3 * context.maximumDetentValue }`.

## Who presents whom

```swift
present(vc, animated: true)   // self becomes presentingViewController... usually
```

- A `UIViewController` inside a navigation or tab controller **forwards the presentation up** to the nearest controller whose `definesPresentationContext` is true — normally the nav/tab controller, so the sheet covers the whole thing, bars included.
- Presenting from a VC that is already presenting is a **no-op with a console warning**. You must present from the topmost presented controller.
- `dismiss(animated:)` called on a VC that isn't presenting anything is **forwarded to its presenting controller** — so `self.dismiss()` from inside a pushed VC inside a presented nav controller dismisses the whole modal. Convenient, and a frequent source of "too much got dismissed."

## Essential technical facts

- **Retain semantics:** `present` makes the presenter strongly hold the presented VC; `push` makes the nav controller hold the child. You never need to retain them yourself, and doing so plus a delegate back-reference is a classic retain cycle.
- **`interactivePopGestureRecognizer`** is enabled by default and disabled when you set a custom `leftBarButtonItem` or hide the bar — users notice. Re-enable deliberately, and be aware that cancelling a swipe-back part-way sends a `viewWillAppear`/`viewWillDisappear` pair that your analytics will double-count.
- **Appearance callback order on push:** `B.viewWillAppear` → `A.viewWillDisappear` → (animation) → `A.viewDidDisappear` → `B.viewDidAppear`. The *will* pairs interleave; never assume A is fully gone when B appears.
- **`UIViewController.preferredTransition = .zoom(...)`** (iOS 18) gives the system continuous zoom transition for push and present with no custom-transition code.
- **Containment requires the full dance**: `addChild` → `view.addSubview` → constraints → `didMove(toParent:)`. Skipping `didMove`/`willMove` breaks appearance-callback forwarding and rotation.

## Common mistakes

1. Relying on `viewWillAppear` to refresh after dismissing a modal — doesn't fire for sheets.
2. Treating "Done button tapped" as the only dismissal path, ignoring swipe-to-dismiss.
3. Setting `navigationItem` properties on the navigation controller instead of the child.
4. Presenting from a controller that is already presenting (silent failure).
5. Using `.overCurrentContext` and `.currentContext` interchangeably — only the `over*` variants keep the presenter's view alive for transparency.
6. Strongly capturing the presenting VC from the presented VC (retain cycle; use `weak` delegates or closures).
7. Building a custom transition and forgetting `completeTransition(_:)` — leaves the UI permanently unresponsive.
8. Pushing an already-on-stack instance, or pushing a container controller (exceptions).

## Rapid-revision checklist

- [ ] Distinguished containment from presentation at the view-hierarchy level.
- [ ] Explained the iOS 13 default-style change and both of its consequences.
- [ ] Named the three `UIAdaptivePresentationControllerDelegate` dismissal hooks and when each fires.
- [ ] Stated who owns the title, back button and swipe-back gesture.
- [ ] Explained presentation-context forwarding and the already-presenting no-op.
- [ ] Listed the four required steps of view-controller containment.
- [ ] Sketched the custom-transition contract (`transitionDuration`, `animateTransition`, `completeTransition`).
