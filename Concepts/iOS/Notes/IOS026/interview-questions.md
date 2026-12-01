# IOS026 — Senior Engineer Interview Questions

Grouped by mechanism, then by the cross-cutting skills this concept actually tests: **distinguishing a data race from a race condition**, **knowing the exact limit of what isolation buys you**, **reading a `Sendable` error as a design signal rather than a syntax problem**, and **having a migration opinion you can defend**.

## Foundations: what a data race is

1. Define a data race precisely. Name the three conditions and say what removing each one buys you.

2. Walk through `value += 1` at the instruction level and show the interleaving that loses an increment.

3. Why is a data race worse than a crash? Give four distinct reasons.

4. A data race on an `Int` loses an update. What can a data race on a Swift `Array` or `Dictionary` do? Why is the resulting crash report misleading?

5. "Swift uses value semantics, so I'm safe." What is right and what is wrong about that?

6. Distinguish a data race from a race condition. Which does an actor eliminate?

7. Why did Swift decide data races should be compile errors rather than something you test for? Make the commercial argument.

8. Can you have a data race in a single-threaded program? Can you have a race condition?

## Locks, queues and why they weren't enough

9. Show a correct `NSLock`-based counter. Now list four ways a teammate can break it without any warning appearing.

10. What is the single structural defect that locks and serial queues share?

11. Why does a serial-queue-protected class end up with asynchronous *getters*? What does that cost the caller?

12. Describe a lock-ordering deadlock. Can actors produce the same bug?

13. "The code was correct when written." Explain how lock-based thread safety decays over a codebase's lifetime.

14. When is a lock still the right tool in a modern Swift codebase?

## Actors: the mechanics

15. What three properties make an actor different from a class?

16. Why must a call into an actor from outside be `await`, while a call from inside the actor is not?

17. Does `await someActor.method()` mean the call is slow? What does it actually mean?

18. Why can you *read* an actor's property from outside with `await` but never *write* it, even with `await`?

19. Why does the inability to write properties from outside push you towards a better API design? Give the before and after.

20. What does `nonisolated` do, what does it forbid, and what does the compiler check?

21. Why are an actor's `let` properties readable from outside without `await`?

22. Is an actor `Sendable`? Why, and what does that let you do?

23. An actor is often described as "a class with its own serial queue". Where does that description break down?

24. What is an `isolated` parameter and what problem does it solve? Give a case where it changes the performance characteristics of a loop.

25. What does a default actor instance actually contain at runtime? Why is it not a `DispatchQueue`?

26. Trace what `swift_task_switch` does on the fast path and the slow path. What does that tell you about where actor cost actually comes from?

27. Why is a 50 ms synchronous method on an actor a design defect rather than just a slow function?

28. Two adjacent `await`s on the same actor may emit one hop instead of two. Does that make them atomic? Explain the distinction being conflated.

## Global actors and `@MainActor`

29. Why is the UI modelled as an actor at all? Which shared mutable state is being protected?

30. What is a global actor and how does it differ from an ordinary actor?

31. `@MainActor` on a type vs. on individual methods — which do you default to and why?

32. Explain, mechanically, why `@MainActor` removes every `DispatchQueue.main.async` from a view model.

33. Which SDK types are already `@MainActor`? What error does that produce when someone writes `Task.detached` around view-model code?

34. Inside a `@MainActor` class, what isolation does `Task { }` have? `Task.detached { }`? Show the error.

35. A teammate uses `Task.detached` "to get work off the main thread". Explain everything wrong with that sentence and what they should do instead.

36. When is `MainActor.run { }` appropriate, and what does it mean if you need several of them in one method?

37. Compare `MainActor.run`, `MainActor.assumeIsolated` and `MainActor.assertIsolated`. Give the correct use case for each.

38. You are handed a synchronous SDK delegate callback documented as main-thread-only. Which tool do you reach for and why is the obvious one wrong?

39. When would you write your own global actor? What is the cost you are accepting?

40. Why does main-actor async work still cause UI jank? What is competing with it?

41. How would you get genuinely CPU-heavy work off the main actor, correctly?

## Reentrancy — expect several of these

42. What does it mean to say actors are reentrant? State the mechanism in terms of suspension points.

43. State the actual guarantee an actor gives, precisely. (Hint: it is not "one call at a time".)

44. Why was reentrancy chosen? Describe the two concrete problems non-reentrant actors would cause.

45. An actor caches images: check the cache, `await` the download, store the result. Is it data-race free? Is it correct? Explain how both answers can differ.

46. Fix the above so N concurrent callers for one URL produce one download. Explain why your fix is atomic.

47. Why must the error path of that fix remove the cache entry?

48. State the general rule your fix embodies, in one sentence.

49. A `@MainActor` view model's `reload()` awaits the network then assigns the result. The user refreshes twice and sees older data win. There is no data race here — explain the bug.

50. Give three remedies for the above in increasing order of rigour, and say which requirement selects each one.

51. Why does being single-threaded on the main actor not protect you from stale state?

52. Is there any language construct that prevents interleaving inside an actor method? If not, how do you get atomicity?

53. What review question would you apply at every `await` in actor code?

54. "Prefer one coarse actor method over several the caller composes." Justify that as a correctness argument, not a style preference.

55. Can two actors deadlock by awaiting each other? What *can* deadlock an actor, and why?

56. How would you test that a reentrancy fix works, without asserting anything the concurrency model doesn't guarantee?

## `Sendable`

57. Actors protect their own state. What hole remains, and give a concrete example that exploits it.

58. What exactly does a `Sendable` conformance claim?

59. List the five categories of safely-sendable type and say *why* each is safe, referring back to the three conditions of a data race.

60. Why is a non-final class with `let` properties not `Sendable`?

61. Why do non-public structs infer `Sendable` conformance while public ones do not?

62. `Sendable` is a marker protocol. Name three consequences of that at runtime.

63. Can you check `x is Sendable` at runtime? What does the answer tell you about the design philosophy?

64. Why can `Sendable` be added retroactively to SDK types without breaking binary compatibility?

65. What does `@Sendable` on a closure require? Explain the error in `var count = 0; Task { count += 1 }` and give the right fix.

66. What has a teammate actually asserted by writing `@unchecked Sendable`? What three questions would you ask in review?

67. Give a legitimate use of `@unchecked Sendable` and an illegitimate one. Why is the illegitimate one more common?

68. Walk through your decision procedure when the compiler says a type does not conform to `Sendable`. Which step do people skip?

69. Should a view model be `Sendable`? Defend your answer.

70. A DTO fails sendability checking. Why is "make it a struct" usually the right fix rather than a workaround?

## Swift 6 and migration

71. What did Swift 6 actually change about the concurrency model?

72. Describe the four stages from Swift 5 minimal checking to Swift 6 language mode.

73. You own a 300k-line app. Give your migration order and justify why each step precedes the next.

74. Why is enabling strict checking repo-wide on day one a political mistake as well as a technical one? What specifically goes wrong?

75. Why are global `var`s rejected in Swift 6? Give four ways to fix one, in order of preference.

76. Is `static let shared = Foo()` a problem in Swift 6? What has always made it safe?

77. What is `nonisolated(unsafe)`? Why is it better than the Swift 5 situation it replaces, even though it checks nothing?

78. Explain region-based isolation and `sending`. What is it allowing that the Swift 5 rule forbade?

79. Why is the Swift 5 per-type sendability rule stricter than the actual safety requirement?

80. A migration is stalled under a wall of `Sendable` warnings on an older toolchain. What is your first suggestion and why?

81. What does `@preconcurrency` do, and when does it explain a diagnostic that seems to come and go?

82. Explain `nonisolated(nonsending)`. What two problems did plain `nonisolated` async functions cause?

83. What is `@concurrent` for, and what does its existence tell you about the language's direction?

84. Describe the evolution of Swift's concurrency safety as a *trend* rather than a changelog.

85. Swift Concurrency back-deploys to iOS 13. Why does that matter for the "we can't adopt it yet" argument?

## Custom executors

86. What two protocol requirements make something usable as an actor's executor?

87. Why would you pin an actor to a specific `DispatchSerialQueue`? Give two real cases.

88. What do you lose by supplying a custom executor?

89. Why must `isSameExclusiveExecutionContext` be implemented honestly? What breaks if it isn't?

90. How would a custom executor make task interleaving deterministic in a test?

## Choosing the right tool

91. Give five situations where an actor is the wrong answer, and say what you'd use instead in each.

92. Why is an over-shared actor a performance bug? What does it look like in Instruments?

93. Why don't actors help CPU-bound work? What does?

94. "`async` is viral." Why does that make introducing an actor low in a framework's call stack a major-version decision?

95. `deinit` cannot `await`. What does that break for an actor holding a resource, and how do you restructure?

96. "The best actor is often the one you didn't need." Unpack that into two questions you'd ask first.

## Diagnosis

97. TSan reports a race the compiler never warned about. Where do you look first, and why is that almost always the answer?

98. An actor's job queue is 40 deep while CPU sits idle. Diagnose it. Is the method slow?

99. Your app hangs with no CPU usage inside actor code. Reentrancy rules out one explanation — what are the two that remain?

100. Scrolling stutters; the image cache actor's queue is deep and the network shows duplicate requests for identical URLs. Name both defects, explain how each contributed to the single symptom, and fix them.

101. In that fix, `Task.detached` is the right call. Why — given everything you said in question 35?

102. Which tools find data races at compile time versus runtime? Why do you want both?

103. How do you assert at runtime that you are on the actor you think you are on?

104. Unexpected main-thread hops are appearing in a trace. What two constructs do you look for?

## Judgement and architecture

105. Which facts about actor isolation are contractual and which are implementation details? Give three of each and explain why the distinction has a commercial cost.

106. "Reason about isolation, never about threads." Unpack that instruction.

107. Why is a test that asserts a particular actor interleaving a flaky test you wrote yourself? What should it assert instead?

108. Design the concurrency model for an offline-first sync engine: local store, network client, UI. Say what is an actor, what is `@MainActor`, what is a value type, and defend each boundary.

109. You inherit a class with an `NSLock` and nine methods, three of which forget to lock. Walk through your remediation, and say why you would or wouldn't simply make it an actor.

110. Adding an `async` requirement to a protocol you ship — what breaks for conformers, and how would you stage it?

111. What would you change about Swift's actor design, and what would it cost? (Expect this as a closing question — have a real opinion, e.g. that reentrancy is invisible at the type level, or that `@unchecked Sendable` has no enforcement story.)
