# IOS002 — Senior Engineer Interview Questions

Grouped by clock, then by the cross-cutting skills this concept actually tests: **knowing what repeats**, **knowing what is a guarantee versus a contract someone else must honour**, and **diagnosing a screen whose code silently never runs**.

"Walk me through the view controller lifecycle" is the most-asked iOS question there is, and reciting the list is a mid-level answer. The sections on containment, speculative callbacks and presentation styles are where the level is decided.

## The model

1. Walk me through the view controller lifecycle. (Then: which of the callbacks you listed can run more than once, and which can run zero times?)

2. Why does UIKit split this into so many callbacks instead of one `setup()` method? Derive the split from the facts that force it.

3. Reframe the callback list as something other than a sequence. What is actually going on?

4. You set `cornerRadius` from `bounds.width / 2` in `viewDidLoad` and get a square. Explain precisely why, then give three different correct fixes and say which you'd ship.

5. Which callbacks are guaranteed to run exactly once per controller instance, and how confident are you in the word "exactly"?

6. Where does a view controller's size actually come from? Why can't UIKit tell you earlier?

## The object and the view tree

7. What happens when you read `self.view`? Give a realistic bug caused by reading it incidentally.

8. What does `isViewLoaded` protect against? Where else in the object's life does the same guard matter, and why?

9. When is overriding `loadView()` correct, and when is it a bug? What exactly goes wrong in the bug case, and why is the error message misleading?

10. Why must you not call `super.loadView()` in an override? What should you call if you want the view loaded right now?

11. What belongs in `viewDidLoad` and what does not? Justify the boundary with a rule rather than a list.

12. A network fetch in `viewDidLoad` versus in `viewWillAppear` — what behaviour does the user actually experience in each case?

13. Why did `viewDidUnload` exist, why was it removed, and what does its removal change about how you write `viewDidLoad`?

## Geometry

14. List the things that cause `viewDidLayoutSubviews` to be called. Roughly how many times can it run in one second, and during what?

15. Why must code in `viewDidLayoutSubviews` be idempotent? Give a concrete example of a non-idempotent mistake and its symptom.

16. You change a constraint inside `viewDidLayoutSubviews`. What can go wrong, and how do you prevent it?

17. Where in the run loop does the layout pass actually happen? Why does changing ten constraints cause one pass?

18. What is `layoutIfNeeded()` for, when is it the right tool, and why is it usually the wrong one?

19. Does the layout pass run parents-first or children-first? Give a bug that the answer explains.

20. Something must be circular. Argue for putting the code in the view rather than the view controller.

## Visibility

21. `viewWillAppear` vs `viewDidAppear` — give one thing that must go in each and would be wrong in the other, and say why.

22. `viewWillDisappear` vs `viewDidDisappear` — same question. Which one is unreliable as "the user left", and why?

23. Does `viewWillAppear` mean the view will appear? Prove your answer with a user interaction.

24. A user starts a swipe-back, drags 20%, and lets go. List the appearance callbacks on both screens, in order.

25. Why does UIKit call appearance methods speculatively? What would break if it waited for certainty?

26. Your "screen viewed" analytics over-counts in production but never in testing. Diagnose it.

27. How do you find out whether an interactive transition actually completed?

28. What does the `animated` parameter tell you, and what do people wrongly think it tells them?

## `viewIsAppearing`

29. What problem does `viewIsAppearing(_:)` solve that neither `viewWillAppear` nor `viewDidLayoutSubviews` could?

30. Where does it fall in the sequence, and why is that position the useful one?

31. It's declared iOS 17. Why can an app with an iOS 14 deployment target still receive it? What general mechanism is that an instance of?

32. Name another behaviour change that arrived through the same mechanism, and what it broke.

33. Does `viewIsAppearing` replace `viewWillAppear` or `viewDidLayoutSubviews`? What stays in each?

## Containment

34. Who calls `viewWillAppear` on a child view controller? What follows from your answer?

35. A child screen is visible, tappable, looks perfect — and its `viewWillAppear` breakpoint never hits. Diagnose it.

36. Write the correct sequence for adding and removing a child view controller. What does each line buy you?

37. What is `shouldAutomaticallyForwardAppearanceMethods`, when would you set it to `false`, and what do you take on when you do?

38. Why is `beginAppearanceTransition` / `endAppearanceTransition` required for a custom animated transition when automatic forwarding already exists?

39. You bracket only the `addSubview` call rather than the whole animation. What is now wrong, and what will break because of it?

40. Explain the difference between `addSubview` and `addChild` in terms of what each makes true.

41. A view controller is a node in three structures. Name them, say which one drives the lifecycle, and give a symptom for each way they can diverge.

42. Your custom container sets forwarding to `false` and hosts a `UINavigationController`. What is your responsibility now?

## Presentation, and the callbacks that stopped firing

43. Your app refreshes a list in `viewWillAppear` after a modal edit screen is dismissed. It stops working after an Xcode upgrade with no code change. Explain.

44. Which presentation styles send disappear callbacks to the presenting view controller, and which don't? Why?

45. Given that, what is the correct way to react to "the screen I presented finished"? Why is a lifecycle callback the wrong mechanism for that question in the first place?

46. The user drags a sheet down to dismiss it. Which of your callbacks and completion blocks run? Which hook do you actually need?

47. When does the `viewDidLoad` of a tab bar controller's third tab run? What does that change about launch-time measurement?

## Teardown and memory

48. Is `didReceiveMemoryWarning` still meaningful? What belongs in it and what absolutely does not?

49. Explain the cache-versus-state distinction and why dropping state in a memory warning is a bug rather than a trade-off.

50. A view controller's `deinit` never runs after dismissal. Walk through your diagnosis, in order of likelihood.

51. Why is a leaked view controller a more expensive leak than most?

52. `Timer.scheduledTimer(target: self, ...)` in `viewDidLoad`. What have you created, and what is the only thing that breaks it?

53. Why must you not touch `self.view` in `deinit`?

## Rotation and traits

54. What is the difference between a size change and a trait change? Give a user action that causes one but not the other, in each direction.

55. What does the transition coordinator buy you that doing the work in `viewDidLayoutSubviews` does not?

56. On iOS 17+, how should you observe trait changes, and why is the newer API narrower by design?

57. Does rotation require a rotation callback at all? When is `viewDidLayoutSubviews` sufficient on its own?

## SwiftUI interop

58. Is `.onAppear` equivalent to `viewDidAppear`? Describe what each is actually tied to.

59. Inside a `UIHostingController` in a tab bar controller, why might `viewDidLoad` have run with no `.onAppear` in sight?

60. Why are side effects in `body` a bug?

61. You wire analytics to both `viewDidAppear` and `.onAppear`. What happens, and when will you find out?

62. State the rule you'd give a team for side effects in a mixed UIKit/SwiftUI codebase.

## Threading, performance, testing

63. On which thread are all of these callbacks invoked, and what guarantees does UIKit make about its objects?

64. You call `present` from a network completion handler. What are the symptoms, why is the crash stack unhelpful, and what tool finds it?

65. Why is a synchronous disk read worse in `viewDidLayoutSubviews` than in `viewDidLoad`? Push it to the extreme — what termination do you get?

66. How do you test lifecycle-dependent behaviour? Compare calling the callbacks directly, attaching a window, and restructuring the code — and say what each one proves.

67. Rewrite a `viewWillAppear` that fetches and reloads so that the behaviour is testable without UIKit.

## Guarantees and judgement

68. Which parts of this concept are public contract and which are implementation detail? Give three of each.

69. Someone writes code that depends on "the second `viewDidLayoutSubviews` call". What do you tell them?

70. In one sentence each: why `bounds` is wrong in `viewDidLoad`; what `viewWillAppear` actually promises; who calls a child's appearance methods; and what the first question is for any "where does this code go" decision.

71. A junior engineer says "I'll just put it in `viewDidAppear`, that's where it works." What are you actually worried about, and how do you redirect them without being unhelpful?

## Scenario questions

72. A screen's table view visibly jumps to the right row a moment after it appears. Diagnose and fix, and name every callback you considered on the way.

73. A paging carousel built on a custom container shows the right content but never refreshes it. Walk from symptom to fix.

74. After adding keyboard avoidance, your screen's layout code starts behaving erratically and the CPU spikes while typing. Diagnose.

75. A screen works on iPhone and is visibly wrong on iPad in Split View. Which clock is implicated, and what do you check first?

76. Your analytics team reports screen views roughly 1.4× what the backend sees for the same sessions. Give at least three lifecycle-level explanations and say how you'd distinguish them.

77. A legacy codebase does all its setup in `loadView` overrides on storyboard-backed controllers and mostly works. What is going on, what is fragile, and what's your refactor order?

78. You inherit a 2,000-line view controller. Using only this concept, describe the first three things you'd move and where.

---

Source material: [deep-dive.md](./deep-dive.md) (questions 1–42, 48–57, 70–78) · [advanced-reference.md](./advanced-reference.md) (questions 17–19, 31–32, 41–47, 58–69) · [revision.md](./revision.md) for the pre-interview pass.
