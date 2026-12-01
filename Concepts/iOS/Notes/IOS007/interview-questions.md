# IOS007 — Senior Engineer Interview Questions

Grouped by the machinery, then by the cross-cutting skills this concept actually tests: **explaining why declarative beats imperative without slogans**, **predicting identity consequences**, and **separating a body-count problem from a rendering problem**.

## Declarative versus imperative

1. What specific class of bug does declarative UI eliminate? Describe the mechanism, not the slogan — and say why the compiler could not catch it before.

2. "In imperative UI the screen's appearance is not stored anywhere." Defend that sentence with a concrete UIKit example.

3. Why does the number of code paths you must get right grow faster than the number of states in imperative UI? What is the equivalent growth in SwiftUI?

4. State the declarative model as an equation and say which half is yours.

5. Name three things you give up by adopting SwiftUI's model. For each, say what you do instead.

6. Is "SwiftUI is faster than UIKit" a defensible claim? Argue both sides and then give the accurate statement.

## What a `View` is

7. `Text("Hello")` — what has been created, and what is on screen?

8. Why is `View` a `struct` and not a `class`? Give three distinct consequences.

9. Someone writes `[weak self]` inside a `Button` action in a SwiftUI view. What is wrong with that, conceptually?

10. What is the actual type of `HStack { Image(…); Text(…) }`? Why does that matter?

11. Why does every SwiftUI signature say `some View`? What exactly does `some View` promise, and what does it forbid?

12. Why does this fail to compile, and why does the same code inside `body` succeed?
    ```swift
    func make(_ flag: Bool) -> some View {
        if flag { return Text("a") } else { return Button("b") {} }
    }
    ```

13. `Body` must be a `View`, which must have a `Body`. Where does the recursion stop, and how?

14. You conform a type to `View` with `typealias Body = Never` and no `body`. What happens at runtime, and why?

15. Beyond `body`, what does the `View` protocol actually require? Name the requirements and say what each is for.

16. Distinguish the static tree, the value tree, and the view graph. Which one owns `@State`?

## `@ViewBuilder`

17. Write out, by hand, what the compiler produces for `VStack { Image(…); Text(…) }`.

18. What does `if`/`else` in a builder desugar to? Why is the resulting type significant in two separate ways?

19. Why is `@ViewBuilder` not SwiftUI-specific? What language feature is it, and what would you use it for outside SwiftUI?

20. Why can't you write a `for` loop inside a `ViewBuilder`? Note that result builders *do* support loops — so this is a design decision. Explain the decision.

21. What is `ForEach`, structurally? Why does it demand an `id`?

22. `ForEach(items, id: \.self)` where `items` are editable structs. Predict the bugs and explain each.

23. `ForEach(0..<n)` where `n` comes from state. What is wrong, and what is the fix?

24. Why does the eleventh view in a stack fail to compile? Give three fixes and rank them.

25. `if #available(iOS 17, *) { … }` inside a builder — what type does that branch become, and what does it cost?

26. Design an API with two content slots (`title` and `actions`) that reads like a built-in container at the call site. Show the declaration.

27. In a container that stores caller content, when should you store the `Content` value and when the `() -> Content` closure?

## Composition

28. "Extract small views" — give the performance reason, not the readability reason.

29. Compare a computed `var header: some View` with an extracted `struct Header: View`. When does each one's `body` run?

30. What does "a `struct` is an invalidation boundary" mean mechanically? What must be true of the view's inputs for the boundary to actually work?

31. A view holds a closure parameter and re-renders on every parent update even though its data is unchanged. Diagnose it and give two fixes.

32. What is `.equatable()` / `EquatableView` for? Why is it a measurement-driven tool rather than a default?

33. Does `.padding()` modify the view it is applied to? Answer precisely and name the resulting type.

34. Explain the difference between `.padding().background(.red)` and `.background(.red).padding()` using only the rule from (33).

35. Write a `ViewModifier` and the `extension View` that exposes it. Why is the extension not merely cosmetic?

36. Name the three composition tools SwiftUI gives you and the situation each is for.

37. Why is `AnyView` expensive? Answer in terms of what the static type carries.

38. Give three alternatives to `AnyView` and one case where `AnyView` is genuinely correct.

39. Why is `AnyView` at the leaves of a decision cheaper than `AnyView` wrapping a screen?

## Identity

40. What determines a SwiftUI view's identity by default?

41. These two look equivalent. Predict every behavioural difference, and explain each.
    ```swift
    // A
    if isExpanded { Detail(item: i).frame(height: 300) } else { Detail(item: i).frame(height: 80) }
    // B
    Detail(item: i).frame(height: isExpanded ? 300 : 80)
    ```

42. A `TextField`'s contents vanish when the user toggles an unrelated switch. Diagnose from first principles.

43. An animation "jumps" instead of sliding. Give the identity explanation and the fix.

44. A `.task` runs twice for what the user perceives as one screen. Why?

45. Enumerate everything that changes when a view's identity changes rather than its value.

46. What is `.id(_:)` for? Give one correct use, one dangerous use, and one unrelated second purpose it serves.

47. `.id(UUID())` written inline in a `body`. What happens, and how would you catch this in review?

48. Distinguish identity, lifetime and dependencies. Which of the three does a `body` call tell you about?

49. "My body ran, so my view was recreated, so my state is gone." Three claims. Which are true?

50. You want to reset an entire profile subtree when the signed-in account changes, clearing every nested `@State`. How, and what are you also destroying?

## The update cycle

51. Where does `@State`'s value physically live? Give three consequences of your answer.

52. Why must `@State` have a default value? Why is assigning to it from `init` meaningless?

53. How does SwiftUI know which views to invalidate when a state value changes? Be precise about *when* the dependency is recorded.

54. A view declares three `@State` properties and reads one in `body`. What does it depend on? What does that imply about reading a view's code to predict invalidation?

55. `if showsDetail { Text(detail) }` — describe this view's dependency set. Is it the same on every run?

56. Walk the full update cycle from `count += 1` to a pixel changing. Name every step and say which are yours.

57. Ten state writes happen in one turn of the run loop. How many body passes, and why does that matter?

58. "A body call is not a redraw." Explain, and say what each of those two things costs.

59. Why must `body` be a pure function of its inputs? Derive the requirement rather than asserting it.

60. For each of these in a `body`, say why it is wrong and where it belongs: an analytics call; `viewModel.hasAppeared = true`; `Color(hue: .random(in: 0...1), …)`; `items.sorted { … }`; `.id(UUID())`.

61. Why is `print` inside `body` misleading? What do you use instead, and what do its three output forms mean?

62. `Self._printChanges()` reports `@self changed` repeatedly on a view whose data has not changed. What is the likely cause?

63. What is a `Transaction`, and how does `withAnimation` actually work? Why can a modifier placed elsewhere in a chain suppress an animation?

64. Pre-iOS 17 `@ObservedObject` versus iOS 17 `@Observable`: what changed about invalidation granularity, and why is it a performance argument rather than a syntax one?

## Layout

65. State SwiftUI's layout protocol in three steps. Who has the final say over a view's size?

66. Contrast with Auto Layout. Why can SwiftUI layout not have conflicting constraints — and what can it therefore not express for free?

67. Does `.frame(width: 200, height: 100)` set the view's size? Answer precisely, then describe a ten-second experiment that proves your answer.

68. What do the three special `ProposedViewSize` values mean, and why does a container need all three?

69. How does an `HStack` divide space among its children? Define "flexibility" the way the framework effectively measures it.

70. A `Text` in a stack truncates when it should not. Give three different fixes and say what each one changes.

71. Why is `GeometryReader` a problem for measurement? What are the modern alternatives?

72. What does the public `Layout` protocol (iOS 16) tell you about the layout implementation that was previously only inferable? Mention `Subviews` and `Cache`.

73. You need two views in different subtrees to share a width. What are your options, in ascending cost?

74. What is `AnyLayout` for, and why is it better than an `if`/`else` between `HStack` and `VStack`?

75. Reading geometry into state that affects that geometry. What goes wrong, and what are the preference APIs for?

## Rendering and performance

76. Does each SwiftUI view get its own `CALayer`? Answer and name three things that force a separate backing store.

77. Why does Xcode's view debugger not show your view structs? Is that a tooling defect?

78. Scrolling a long screen stutters. Give a decision procedure that separates a body-count problem from a rendering problem, with the tool for each.

79. Instruments shows a busy View Body lane for a single tap. What are you looking for, and what are the candidate fixes?

80. Instruments shows a quiet View Body lane but long Core Animation commits. Where is the problem, and which concept does the fix belong to?

81. A 5,000-row screen is slow. What is almost certainly wrong, and why is the fix the single biggest win available in most SwiftUI screens?

82. What does `.drawingGroup()` do? Give a case where it helps and a case where it makes things worse.

83. Your SwiftUI file takes 30 seconds to compile. Diagnose it, name the compiler flags that help, and connect the fix to the runtime advice in (28).

## Contract versus detail

84. Which of these may you build on, and which may you merely know: `body` being callable at any time; AttributeGraph; `_ConditionalContent`; `ProposedViewSize` semantics; the number of `CALayer`s a tree produces; `ForEach(id:)` identity rules; `Self._printChanges()`; the exact type `.padding()` returns.

85. SwiftUI "skips the body of a view whose inputs did not change." Is that a guarantee? What follows for code whose correctness depends on it?

86. How should you phrase an answer about SwiftUI's update engine to be both confident and accurate?

87. The `Layout` protocol was private behaviour in iOS 13 and public API in iOS 16. What does that pattern tell you about which parts of a framework to depend on?

## Synthesis

88. Take the UIKit profile screen from the deep dive's Part 1 and argue the migration to SwiftUI on engineering grounds — including the costs.

89. Someone on your team says "SwiftUI recreates the whole screen on every state change, so it must be slower than UIKit." Correct them precisely, naming each mechanism that makes the claim false.

90. Across iOS 13 → 18, describe the arc in how SwiftUI tracks dependencies, and name the APIs on that arc.

91. "Private algorithms become public protocols." Give two SwiftUI examples and say what each conversion bought you.

92. Review this view and name every problem.
    ```swift
    struct FeedView: View {
        @State private var items: [Item] = []
        @ObservedObject var store = Store()
        var body: some View {
            analytics.log("feed")
            return VStack {
                ForEach(items, id: \.self) { item in
                    if item.isPinned {
                        AnyView(Row(item: item).background(.yellow))
                    } else {
                        AnyView(Row(item: item))
                    }
                }
            }
            .id(UUID())
        }
    }
    ```

93. Design the composition for a settings screen with twelve sections, three of which are conditionally shown and one of which contains an editable list. Justify every structural decision in terms of identity and invalidation.

94. When would you not use SwiftUI for a screen in 2026? Give three concrete cases and the supported way to mix.

95. Pick a SwiftUI screen you have built. Name where you lost state unintentionally, where you re-rendered more than necessary, and what you would restructure now.
