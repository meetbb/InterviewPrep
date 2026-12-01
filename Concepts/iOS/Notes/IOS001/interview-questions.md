# IOS001 — Senior Engineer Interview Questions

Grouped by area, then by the cross-cutting skills this concept actually tests: **reasoning about guarantees**, **classifying state by what it must survive**, and **diagnosing a failure you cannot reproduce on the cable**.

If you can only answer the "name the states" questions, you are answering at mid level. The sections on guarantees, forensics and scenarios are where the level is decided.

## The model

1. Walk me through the iOS app lifecycle. (Then: which part of your answer was about *your app* and which was about *the operating system*?)

2. Why does the lifecycle exist at all? Derive it from a hardware constraint rather than describing it.

3. iOS has no swap for an app's dirty pages. What follows from that about how the system reclaims memory, and therefore about what your app can rely on?

4. `UIApplication.shared.applicationState` has three cases. Name the five states. Why can't the property have five?

5. What is the difference between background and suspended? What is observable in each?

6. "Inactive" can be produced by at least five different situations. Name them. Can you tell them apart from inside your app, and what does that imply for what you put in `willResignActive`?

7. Reformulate the state diagram in one sentence that is actually true about where the state lives.

8. The card in the app switcher — what is it, and what does it tell you about your process?

## Guarantees: what you can and cannot rely on

9. Does `applicationWillTerminate` always run? Under exactly which terminations does it run?

10. Why can't Apple make `applicationWillTerminate` reliable? Answer with the mechanism, not with "they chose not to".

11. Where is the real save point, and why is it reliable when `willTerminate` is not?

12. Design a draft-saving feature whose correctness does not depend on any lifecycle callback firing. What role does the callback then play?

13. The documentation guarantees that a callback is *unreliable*. Why is a documented absence of a guarantee useful to you?

14. Your app is suspended and a network response arrives for a request you made. What happens?

15. You start a `Task` and the app is backgrounded two lines later. What happens to the task — at background time, and at suspension?

16. A timer is scheduled every second. The user backgrounds the app for five minutes and returns. How many times did it fire, and is there a backlog?

17. Which is more reliable: `sceneDidDisconnect` or `sceneDidEnterBackground`? Why?

## The two-delegate split

18. Why do `AppDelegate` and `SceneDelegate` both exist? Justify it with an event that cannot be reported by process-level callbacks.

19. How many times does `didFinishLaunchingWithOptions` run over an app's installed life? What bug class comes from getting this wrong?

20. Where would you put: the network client, the auth session, the current navigation stack, the Core Data container, the "has seen onboarding" flag? Defend each placement.

21. On iPadOS your app has two windows and both show the same screen after a navigation in one. Diagnose it.

22. What is `UISceneSession`, where does it live, and how is its lifetime different from `UIScene`'s?

23. Why is state restoration coarse — why can it tell you the screen but not the half-finished text field?

24. What does `UIApplicationSceneManifest` select between, and what happens to the UI callbacks if you omit it?

25. Is SwiftUI's `scenePhase` a new lifecycle model? What is it actually, and where does it not reach?

26. `scenePhase` and `applicationState` both have three cases. Give a situation in which they disagree.

27. You need lifecycle-reactive behaviour in a feature (analytics sessions, say). Delegate method, notification observer, or `scenePhase`? Defend the choice on testability grounds.

## State durability

28. Classify these by what they must survive: half-typed message, auth token, scroll position, shopping cart, decoded image cache, in-flight upload. Give the storage for each and the reason.

29. "A suspended process is a cache, not a guarantee." Unpack that sentence.

30. Why is an in-flight background `URLSession` upload unaffected by your app being terminated? What does that tell you about where to put work that must complete?

31. Your app shows stale data after the user returns from two hours away, with no crash and no relaunch. Explain the mechanism and the fix.

32. Why is `UserDefaults` wrong for auth tokens, and wrong for a 4 MB cached payload — two different reasons?

33. Where does `NSUserActivity` fit, and what is it deliberately bad at?

## Budgets, clocks and the watchdog

34. How long do you have in `didEnterBackground`? How do you find out rather than guess?

35. Write the correct `beginBackgroundTask` usage. Why is the expiration handler not optional, and what happens if you never call `endBackgroundTask`?

36. `beginBackgroundTask` is for *finishing* work, not *doing* work. Explain the distinction and name what you'd use instead.

37. What is `0x8badf00d`? Why is it misleading to count it alongside exceptions in a crash dashboard?

38. The main thread is blocked on a synchronous network call when the user backgrounds the app. Trace what happens and name the likely termination.

39. Which lifecycle transitions are timed? Why are they timed — what is waiting for you?

40. Why are the specific time budgets not worth memorising, and what should you do instead?

## Launching without a user

41. Name four ways your process can be created with no user present.

42. During a background launch, what is `applicationState` in `didFinishLaunching`, and what must your launch code therefore not assume?

43. A background launch reads a Core Data store and fails — but only on a locked device that hasn't been unlocked since boot. Diagnose it and name the callback that exists for this.

44. What is prewarming, and which measurement does it invalidate?

45. Why is heavy work in `didFinishLaunching` worse on a background launch than on a user-initiated one?

## Platform mechanism

46. Where does the lifecycle state actually live? Defend the claim that it is not in your app.

47. Name the daemons involved in your app being launched, backgrounded and killed, and what each contributes. Which of those names would you hedge in an interview, and why?

48. Explain the assertion model. What is suspension, expressed in terms of assertions?

49. How does `applicationDidEnterBackground` physically reach your code? Name the IPC, the thread, and the delivery mechanism.

50. Why does the app-switcher snapshot's timing follow from the IPC model rather than being an arbitrary API rule?

51. Why can't you reproduce a suspended-then-jetsam'd bug with Xcode attached? Answer in terms of assertions.

52. What is `0xdead10cc`, what causes it, and what general principle does it teach about suspension?

53. How does jetsam choose a victim, directionally? What can you actually do about your odds?

54. A user reports that your app "loses its state for no reason", and it correlates with them using a camera-heavy app. Explain it, and say honestly what you can and cannot fix.

## Diagnosis and forensics

55. Given a crash list containing `0x8badf00d`, a jetsam report, `0xdead10cc` and an `EXC_BAD_ACCESS` — who owns each problem, and which is not a crash at all?

56. Your app loses user data in the field and you cannot reproduce it. Describe your investigation, in order.

57. How would you empirically prove that your app's timers do not fire while suspended? Describe the experiment and the expected output.

58. How would you prove on your own device that `applicationWillTerminate` does not run for a memory-pressure kill?

59. Which parts of this concept are public contract and which are implementation detail? Give three of each.

## Scenario questions

60. A banking app shows account balances in the app switcher. Diagnose, fix, and say exactly where in the sequence the fix must happen.

61. Checkout flow: the user is interrupted by a call mid-payment and returns ten minutes later to a relaunched process. Design for this. What makes the design correct rather than merely careful?

62. A messaging app loses a long message the user composed. Walk through every point in the lifecycle where the data could have been saved, and pick the design.

63. An app with a widget sharing a Core Data store in an App Group is being killed with `0xdead10cc` in the field. Diagnose and fix.

64. Your team puts all setup in `AppDelegate` and the app now ships on iPad with multi-window support. What will break, and what is the refactor?

65. Analytics report session counts far higher than the product team expects. How might the lifecycle explain it, and what are you measuring instead of what you meant to measure?

66. A feature must sync every hour in the background. The PM asks you to guarantee it. What do you tell them, and what do you build?

67. Launch time regressed 400 ms after a release that added three SDKs, and the regression does not appear in your in-app launch timing. Explain both facts.

68. You are asked to "make the app resume faster". Where do you look, and which of those places is not actually resume at all?

## The one-sentence answers

69. In one sentence each: why the lifecycle exists; why `willTerminate` can't be fixed; where the save point is; what a suspended process is; and what the first question is for any lifecycle bug.

70. Someone says "iOS multitasking means my app keeps running in the background." Correct them in two sentences, accurately and without being rude about it.

---

Source material: [deep-dive.md](./deep-dive.md) (questions 1–45, 60–70) · [advanced-reference.md](./advanced-reference.md) (questions 46–59) · [revision.md](./revision.md) for the pre-interview pass.
