# IOS013 — Senior Engineer Interview Questions

Grouped by layer, then by the cross-cutting skills this concept actually tests: **descending the stack**, **locating a bug by altitude**, and **knowing contract from detail**.

## The model itself

1. Name the four layers of iOS and what each is responsible for.

2. Is the four-layer diagram an accurate description of iOS's architecture? Defend your answer with specific evidence.

3. How many *enforced* boundaries exist in the stack, and what enforces each?

4. `UIView` is "Cocoa Touch". Name three layers it directly depends on and what it uses each for. What does that prove about strict layering?

5. How would you empirically determine the real dependency graph rather than trusting the diagram? Give the commands.

6. Reformulate the layer model in a way that is actually true, in two sentences.

7. Why is "iOS runs a microkernel" wrong? What's the correct statement?

## Core OS / Darwin

8. Distinguish Darwin, XNU, Mach, BSD, IOKit and `libSystem`.

9. Why is XNU a hybrid kernel? Describe the two pure designs it rejects and the specific failure of each.

10. What does XNU take from Mach and what from BSD? Why was that split the right compromise?

11. A process on iOS is "a BSD process wrapped around a Mach task". Unpack that — what does each half contribute?

12. Explain Mach ports as a capability model. Then trace how app extensions' security ([IOS006](../IOS006/revision.md)) reduces to port rights.

13. What physically happens when you make a syscall on ARM64? Why does syscall *count* appear in profiles, not just CPU time?

14. iOS has no swap for dirty pages. What are the consequences for how you load a 200 MB asset, and what's the fix?

15. Why is `mmap` of a read-only file "free" against your memory limit while `Data(contentsOf:)` is not? Which layer's knowledge is this, and why does no higher API express it?

16. What is pointer authentication (PAC) on ARM64e, which layer provides it, and what kind of code breaks because of it?

## Core Services

17. What is toll-free bridging, and what historical problem was it built to solve?

18. Why do memory-management rules differ across the CF/ObjC bridge? Explain the Create Rule and what `__bridge_transfer` means.

19. You have a `CGImage` leak in a Swift codebase with ARC. How is that possible?

20. Draw the run loop's iteration stages. Which stage does Core Animation hook, and why does that matter?

21. Why does an idle iOS app consume essentially no CPU? Be precise about what the main thread is doing.

22. A `Timer` fires reliably until the user scrolls, then stops. Diagnose it from the run loop model and give the fix.

23. What problems did GCD solve that manual thread creation could not? Include at least one the *system* gains, not just the developer.

24. Queues are not threads. Explain what a queue actually is and why thousands of queues are fine but thousands of threads are not.

25. Explain priority inversion and how `libdispatch` resolves it. Why can hand-rolled threads not do this?

26. Describe GCD thread explosion: cause, symptom, and why it looks like a deadlock. What's the rule that prevents it?

27. How does Swift Concurrency's cooperative pool structurally prevent thread explosion? What does that cost you?

28. "The system can make scheduling decisions you cannot." Name three APIs across different layers that are instances of this one idea.

## Media

29. "Your app does not draw to the screen." Explain what actually happens instead, and name the three requirements that force this design.

30. Why do animations keep running when an app's main thread is completely blocked? What does that tell you about process boundaries?

31. Compare `UIView` and `CALayer`: what does each own? Why don't layers participate in touch handling?

32. How does `UIView.animate` actually work? Write the Core Animation equivalent and explain what UIKit contributes.

33. A `CABasicAnimation` completes and the view snaps back to its original state. Why, and what are the three values a layer property has?

34. A user taps a button mid-animation and the tap registers somewhere unexpected. Explain using model versus presentation values.

35. Write out the CA transaction commit sequence. Which steps are in your process and which are not?

36. At 120 Hz you have ~8.3 ms. Which parts of that budget are yours? If frames drop but Time Profiler shows nothing in your code, where is the problem and which tool finds it?

37. What is offscreen rendering? Name three things that trigger it and explain why `shouldRasterize` can make things worse.

38. Why does setting `isOpaque = true` improve scrolling performance? What is the compositor able to skip?

39. Compare Core Graphics and Metal: where each runs, what you produce, and the cost model.

40. Why is implementing `drawRect:` "opting out of the cheap path"? Quantify roughly for a full-screen retina view.

41. Give the correct ordering of rendering approaches from cheapest to most controlled, and the rule for when to move down it.

42. Inside a Core Audio render callback you may not allocate, lock, or do I/O. Why? What does this example prove about the layering trade-off generally?

## Cocoa Touch

43. What does Cocoa Touch really provide, beyond a widget library? Name the three substantive things.

44. Trace a touch from the digitiser to your `touchesBegan`. Name every layer and process it crosses.

45. A subview is visible outside its parent's bounds but taps on it do nothing. Explain and fix.

46. Give four distinct reasons a tap might not reach your handler, each from a different part of the event path.

47. Why is UIKit main-thread-only? Give three reasons in order of importance — "thread safety" alone is insufficient.

48. What is the cost of the main-thread UI design, and why did Apple accept it?

49. Is SwiftUI a layer above UIKit? Answer structurally, and say what actually differs between them.

50. Why was SwiftUI strategically important to Apple across five platforms? Tie it to where the layer model diverges.

## Physical realisation

51. What is a framework, physically? What are `__TEXT` and `__DATA` and why does the distinction matter for memory?

52. What is the dyld shared cache, and what four costs does it eliminate?

53. Why does embedding many dynamic frameworks slow cold launch? Which part of launch, and how do you measure it?

54. What is "pre-main" time, what happens in it, and why can't you fix it by lazy-loading view controllers?

55. Name five system daemons and what each owns. Then argue that the daemon model describes iOS better than the layer model.

56. Walk app launch from the SpringBoard tap to the first visible frame, naming layers and processes.

57. Why do extension memory limits and App Group entitlement failures reproduce only on device? What is the simulator actually doing?

## Contract versus detail

58. Which of these are contractual and which are implementation detail: the render server's existence; the name `backboardd`; GCD's 64-thread pool; `CALayer` model/presentation semantics; jetsam limits; toll-free bridging; `objc_msgSend` internals.

59. How should you *phrase* an answer about the render server to be both confident and accurate?

60. Why is depending on `objc_msgSend` internals or tagged pointers a bad engineering decision even when your code works today?

## Diagnosis — the real skill

61. UI is frozen but a spinner still animates. What's happening, in which process, and what do you check?

62. Scrolling stutters. Give a decision procedure that distinguishes CPU-bound from GPU-bound, with the tool for each and the fixes that follow.

63. An app is killed under memory pressure with `EXC_RESOURCE`. Which layer, which tools, and what are the structural fixes?

64. A hang under load, with a thread list full of blocked threads. Diagnose and fix.

65. "Most wasted optimisation effort is a correct fix at the wrong altitude." Give two concrete examples.

66. Describe your general method for locating an unfamiliar performance bug by layer. What do you establish first?

## Synthesis

67. "Work at the highest layer that solves your problem." Make the argument, then give three situations where descending is correct.

68. Enumerate what you give up when you descend a layer — at least four distinct costs.

69. Across iOS 4 → 18, describe the long arc in how scheduling authority has moved, and name four APIs on that arc.

70. Describe the arc from `drawRect:` to App Intents. What is the single idea, and why does it matter for multi-platform support?

71. Pick any iOS feature you've built and locate every layer it touched. Where did you descend, and was it justified by measurement?
