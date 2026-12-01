# IOS004 — Senior Engineer Interview Questions

1. Explain the structural difference between view-controller containment and modal presentation. Where does each one put the second controller's view, and what does that difference cause in practice?

2. iOS 13 changed the default `modalPresentationStyle`. What did it change to, and name the two user- and code-visible consequences. How did it break existing apps?

3. After dismissing a modal, your screen's `viewWillAppear` doesn't fire and the list shows stale data. Diagnose it, then give a fix that doesn't rely on appearance callbacks at all.

4. Walk through the exact appearance-callback order when pushing B onto A. Why does the interleaving matter for a screen that owns a camera or audio session?

5. A user swipes a sheet away instead of tapping Cancel, and your unsaved draft is lost silently. Which APIs do you use to block, detect and respond to that, and what fires for a programmatic `dismiss(animated:)` versus a user swipe?

6. Your transparent overlay modal renders as a black screen. What's the cause, and what's the one-property fix? Explain the underlying mechanism in the presentation controller.

7. A detail controller inside a pushed navigation stack presents a sheet, and the sheet covers the navigation bar and tab bar. Explain why, and how you'd confine it to one pane of a split view instead.

8. What happens when you call `present` on a controller that is already presenting something? How would you structure an app so you never have to ask that question at runtime?

9. You need a deep link to land the user three levels deep with a working back path. Compare pushing three controllers against `setViewControllers`, and say which you'd ship and why.

10. Implement the minimum correct `UIViewControllerAnimatedTransitioning`. Which two steps are mandatory and what is the exact production symptom of omitting each?

11. Your custom transition silently falls back to the system animation in some builds. Give two independent causes.

12. How does an interactive dismissal work end to end? What does `UIPercentDrivenInteractiveTransition` actually do to the animator, and what should decide whether the gesture finishes or cancels?

13. What is `interruptibleAnimator(using:)` for, and what is the documented requirement about the object you return? What breaks if you ignore it?

14. iOS 18 added `preferredTransition = .zoom`. When does that replace a custom animator, and what do you get for free that a hand-written transition typically lacks?

15. Walk through the four steps of installing a child view controller. What specifically misbehaves if you skip `didMove(toParent:)`, and when would you set `shouldAutomaticallyForwardAppearanceMethods` to `false`?

16. Who owns the title, the right bar button, and the back button text in a navigation stack? If a designer asks you to shorten only the back button label, what do you change?

17. Swipe-back stopped working on exactly one screen. What's the most likely cause, and what's the risk in blindly re-enabling `interactivePopGestureRecognizer`?

18. "Only the video screen should allow landscape" doesn't work inside a navigation controller. Explain why and fix it.

19. Which navigation- and presentation-related delegates are weak, and what retain-cycle shapes are specific to routing code? How does a coordinator pattern avoid them?

20. A sheet should let the user interact with the map behind it at half height but become modal at full height. Which `UISheetPresentationController` properties achieve this, and what did you have to build before iOS 15?

21. You present a popover from a bar button on iPad and the app crashes on iPhone. Explain both the crash and the adaptation behaviour, including why you'd return a different view controller from the adaptive delegate.

22. A 10-screen-deep navigation stack of image-heavy screens is getting jetsam-killed. What is UIKit actually holding, why doesn't it unload off-screen views, and what's your mitigation?

23. Your screen-view analytics over-report on screens users swipe back from. Explain the mechanism and give the correct instrumentation point.

24. Design the navigation layer for an app that must support push flows, modal flows, deep links and an iPad split view with the same screens. Describe ownership, what a screen is allowed to know, and how a screen communicates "the user selected this item."
