# IOS025 — Senior Engineer Interview Questions

Grouped by mechanism, then by the cross-cutting skills this concept actually tests: **separating the two ideas** (non-blocking waiting vs. scoped concurrency), **reasoning about reentrancy**, and **choosing the right tool and defending the choice**.

## Foundations

1. Distinguish concurrency, parallelism and asynchrony. Give an example that is two of the three but not the third.

2. Swift Concurrency bundles two independent ideas. Name them and say which language features belong to each.

3. Why is a thread the wrong unit of work for an app that mostly waits? Quantify the cost.

4. What is thread explosion? Why does GCD cause it and why can Swift Concurrency not?

5. Why is the cooperative thread pool deliberately fixed at roughly the core count?

## async/await mechanics

6. What does `async` claim about a function, and why can't you call one from a synchronous context?

7. What exactly happens at an `await`? Walk through suspension and resumption.

8. Where do a suspended function's local variables live? Why can't they stay on the thread stack?

9. Does `await` always suspend? Does it always hop threads? Be precise.

10. Why does Swift *force* you to write `await` at every suspension point? What would be lost if it were implicit?

11. What does the compiler do to an `async` function containing three `await`s? Describe the transform.

12. Is adding `async` to a public framework function a source-breaking change? An ABI-breaking one? Explain.

13. Name four language features that callbacks took away and `await` gives back.

14. With completion handlers, what happens if you forget to call the completion? Why is that structurally impossible with `async`?

15. Why does the async calling convention use tail calls for resumption?

## The runtime and blocking

16. Why is calling `DispatchSemaphore.wait()` inside an `async` function dangerous rather than merely wasteful?

17. Construct a scenario where blocking inside async code deadlocks the whole pool. Why can't the runtime recover?

18. List five things you must never do on a cooperative thread, with the replacement for each.

19. You have a 500 ms CPU-bound computation. It doesn't *block* — why is it still a problem, and what are your two options?

20. What is `Task.yield()` for, and when does it genuinely help?

21. Can a high-priority task preempt a running low-priority one? Explain what "cooperative" actually constrains.

22. Is task starvation possible in Swift Concurrency? Defend your answer.

23. Where does Swift Concurrency get its threads and priority bands from? Is that contractual?

## Reentrancy — expect several of these

24. Define reentrancy in the context of `async` functions. Why does it exist at all?

25. Why is nothing atomic across an `await`? Could a lock fix it?

26. An actor caches downloaded images: check the cache, `await` the download, store the result. Is it data-race free? Is it correct? Explain the difference.

27. Fix the above so two concurrent callers for the same URL produce one download.

28. State the general rule that fix embodies, in one sentence.

29. A user taps Refresh twice; the slower response lands last and overwrites newer data. Give three remedies in increasing order of rigour.

30. What review discipline would you apply at every `await` in a code review?

31. Why does `await` inside a `@MainActor` method not protect you from stale state, even though it's single-threaded?

## Structured concurrency

32. Why is it called *structured* concurrency? Make the analogy to structured programming precise.

33. State the four guarantees of structured concurrency and the mechanism behind each.

34. What is the task tree, and what does each task carry?

35. "A child cannot outlive its parent's scope." How is that enforced on a `throw` path?

36. Which direction do errors travel, and which direction does cancellation travel? Why is that asymmetry the right design?

37. What is priority escalation and which classic GCD problem does it solve automatically? Why can Swift do it when GCD can't?

38. Why does structured concurrency make "who is still running?" an answerable question?

## `async let`

39. When does an `async let` child begin executing — at the binding or at the `await`?

40. Why does this run sequentially, and what's the fix?
    ```swift
    async let a = f(); let x = try await a
    async let b = g(); let y = try await b
    ```

41. What happens if you leave a scope without awaiting an `async let` binding? By throwing?

42. Why can't you create `async let` bindings in a loop?

43. Why does `try` attach to the `await` rather than the binding?

44. When is `async let` strictly better than a task group? When is it unusable?

45. Does binding an `async let` guarantee the child is running concurrently right now? Explain.

## Task groups

46. Name the four task-group variants and what distinguishes them.

47. In what order do results arrive from a group? How do you re-associate them with their inputs?

48. What happens when one child of a throwing group throws? Trace the full sequence.

49. How would you collect per-item successes and failures instead of failing the whole batch?

50. Why do the discarding task groups exist? What bug do they fix?

51. A group does not throttle. Write the sliding-window pattern that bounds concurrency to N.

52. How would you choose N for network work? For CPU work? For full-size image processing?

53. Why is `addTaskUnlessCancelled` not the same as `addTask`?

54. A group is an `AsyncSequence`. What does that let you do, and what does `waitForAll()` add?

## Unstructured tasks

55. Why must unstructured tasks exist at all, given the guarantees they give up?

56. Compare `Task { }` and `Task.detached { }` across all four inherited properties.

57. Inside a `@MainActor` class, what actor does `Task { }` run on? What about `Task.detached { }`?

58. Someone uses `Task.detached` "to get off the main thread". What's wrong with that reasoning?

59. What guarantee do you lose with `Task { }`, and how do you restore it by hand?

60. Write a search-as-you-type controller with debounce and cancellation. Explain every cancellation check and capture.

61. Why is SwiftUI's `.task { }` preferable to `onAppear { Task { … } }`? What does `.task(id:)` add?

62. `Task {}` retains its captures until completion. What leak does that enable?

## Cancellation

63. What does `cancel()` actually do? What does it not do?

64. Give three ways to observe cancellation and say when each is appropriate.

65. Is a cancelled task a failed task? How do you decide between a partial result and throwing?

66. What are the hazards of `withTaskCancellationHandler`'s `onCancel` closure? Be specific about threading.

67. A cancelled task still has to be scheduled. Why, and what does that imply about "it stopped"?

68. Which SDK async APIs check cancellation for you? Which code must check itself?

## Bridging and migration

69. Convert a delegate-based or completion-handler API to `async`. What is the exact contract you must honour?

70. What happens if a continuation is resumed zero times? Twice? How would you detect each?

71. When is `withUnsafeContinuation` justified over `withCheckedContinuation`?

72. A delegate may deliver both an error and a value. Why is a continuation the wrong shape, and what do you use instead?

73. What two things must you get right when building an `AsyncStream`? What goes wrong if you don't?

74. Compare `AsyncStream` backpressure with Combine's demand model. When would you still choose Combine?

75. You are migrating a 300k-line app. Give your migration order and justify why each step precedes the next.

76. Why is turning on strict concurrency checking *first* a political as well as a technical mistake?

77. A teammate silences a warning with `@unchecked Sendable`. What have they actually asserted, and what would you ask for?

78. Why does `async` migration naturally proceed bottom-up?

## Choosing the right tool

79. When would you still choose `OperationQueue` over structured concurrency?

80. When is Combine still the better answer than `AsyncStream`?

81. When is GCD still appropriate in a modern codebase?

82. Sequential `await`s for genuinely dependent work — is that a smell? Defend your answer.

83. You need five independent fetches, one of which is decorative and allowed to fail. Design it and justify the error semantics.

## Diagnosis

84. The app hangs with no CPU usage. What are your two leading hypotheses and how do you distinguish them?

85. The app hangs with every pool thread at 100% CPU. What do you look for?

86. A feed screen takes 4 s although every endpoint responds in 400 ms. Diagnose, fix, and name the regression class.

87. Why is "a sequence of awaits on independent work" a performance bug that is invisible in a code review diff? What would you add to the checklist?

88. The UI is janky even though everything is `async`. Explain why async does not help, and where you'd look.

89. Which tools find data races at compile time versus runtime? Why do you want both?

90. How do you assert, at runtime, that you are on the main actor?

91. Write a test that proves work runs concurrently rather than sequentially — without asserting anything the model doesn't guarantee.

## Judgement and architecture

92. Which facts about Swift Concurrency are contractual and which are implementation details? Give three of each and say why it matters commercially.

93. "Reason about isolation, never about threads." Unpack that instruction.

94. Describe the evolution of Swift Concurrency from 5.5 to now as a *trend* rather than a changelog. What problem has each phase been solving?

95. Swift Concurrency back-deploys to iOS 13. Why does that matter for the "we can't adopt it yet" argument?

96. `deinit` cannot `await`. What does that break, and how do you restructure around it?

97. Adding an `async` requirement to a protocol you ship — what breaks for conformers, and how would you stage it?

98. What would you change about Swift Concurrency's design, and what would it cost? (Expect this as a closing question — have a real opinion, e.g. reentrancy being invisible at the type level, or the cost of `Sendable` churn in large apps.)
