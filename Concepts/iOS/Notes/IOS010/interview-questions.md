# IOS010 — Senior Engineer Interview Questions

Grouped by the machinery, then by the cross-cutting skills this concept actually tests: **arguing the state model without slogans**, **predicting what a path assignment does**, and **separating a registration problem from an identity problem**.

## The problem

1. "UIKit has no navigation state." Is that true? Answer carefully, then state the actual defect.

2. `UINavigationController.viewControllers` is an assignable array. So what exactly is wrong with it as a representation of where the user is? Give four distinct consequences.

3. Why does almost every UIKit deep-link handler end up containing a `DispatchQueue.main.asyncAfter`? Name the structural cause, not the symptom.

4. Relate the defect in imperative navigation to the defect in imperative UI ([IOS007](../IOS007/revision.md) Part 1). What is the same, and what is one level up?

5. In the common UIKit style, how would you answer "where is the user right now?" in code? What does the answer tell you?

## Navigation as state

6. State the state-driven model as an equation. Which half is yours?

7. Give the state-driven equivalent of: push, pop, pop-to-root, pop two, replace the stack, and a two-level deep link.

8. Why is a browser's address bar a good analogy? Name the four capabilities it buys.

9. Where does the browser analogy break? Give three breaks and say what each one teaches.

10. What does `NavigationStack` *not* change about navigation?

11. A colleague says state-driven navigation is "just moving the same code somewhere else". Rebut it with a capability that does not exist in the imperative model at any price.

## `NavigationView` and the migration

12. Name the four specific failures of `NavigationView` that `NavigationStack` was designed to fix.

13. Why did programmatic three-level-deep navigation require chained `isActive` bindings? What is the relationship between that and (3)?

14. `NavigationLink(destination: ProductDetail(id: id))` inside a `List` of 500 rows. What is the cost, and why?

15. How did people implement pop-to-root before iOS 16? What did the technique destroy, and why could it not animate?

16. What single design decision fixed all four failures? Answer in two sentences.

17. Which APIs were deprecated in iOS 16, and what should you do about existing code that uses them?

## `NavigationStack` mechanics

18. Name the three pieces of a `NavigationStack` setup and what each is responsible for.

19. What is the relationship between `path.count` and the number of screens on screen?

20. Who writes to the path binding? Name every writer, and give one thing you can do because of it.

21. Can you veto a pop by rejecting the write? If not, how do you gate back navigation on unsaved changes — and how does that compare to UIKit?

22. What formal requirements does the `path` binding's type have to satisfy?

23. How does `navigationDestination(for:)` decide which view to build? Name three consequences of that mechanism.

24. Why can't you declare two `navigationDestination(for: Route.self)` modifiers in one stack? What do you do if you genuinely need two different screens for the same data?

25. You append a value and get a blank screen. What is the fastest diagnosis?

26. Give three placements of `navigationDestination` that do not work and say why each fails.

27. Why does placement inside a `List` row make navigation depend on scroll position?

28. A destination declared in an outer stack — is it visible to a nested inner stack? Why?

29. Compare `NavigationLink(value:)` and `NavigationLink(destination:)` across five dimensions.

30. Why is a destination-based link a correctness problem and not just a style preference?

31. When is a destination-based link legitimate?

32. A `NavigationLink(value:)` renders greyed out and does nothing. Give two contexts where this happens.

33. 500 value-based links in a list. How many destination views are built? Now assign a ten-element path — how many bodies run?

## Route design and ownership

34. Compare `[Route]` and `NavigationPath` across at least five dimensions. Which is your default and why?

35. When does `NavigationPath` genuinely earn its place? What are you trading away?

36. Why should a route carry `case product(id: String)` rather than `case product(Product)`? Give three reasons.

37. A route carries a whole model. A background refresh updates one field. Trace what happens to the screen and explain the mechanism.

38. Why keep the route enum flat rather than nesting sub-flows?

39. Three tabs, three stacks. One route enum or three? Defend your answer with something the compiler does for you.

40. When is `@State` sufficient for the path, and what forces you to a router object?

41. Why does the router go in the environment rather than through initialisers?

42. A detail screen calls `router.path.removeLast()` to go back. What is wrong with that, and what should it do instead?

43. Design the router for an app with three tabs, a settings sheet, and deep linking. Show the stored properties and justify each.

## Deep linking

44. Where does this concept's responsibility start and [IOS005](../IOS005/revision.md)'s end?

45. Write the `URL → [Route]` function for `/category/7/product/42` and `/product/42`. Why is it significant that it is a pure function?

46. Write the two unit tests you would pair with that function. Why could you not write their equivalent against UIKit navigation?

47. Your parse returns a one-element path for `/product/42` but a two-element path for `/category/7/product/42`. What product decision is that, and why is it good that it lives in one place?

48. Append or assign when handling a link? Give the user-visible consequence of getting it wrong, and the performance consequence.

49. A link arrives for a screen requiring sign-in. Describe the flow. Why is this two lines here and awkward in the imperative model?

50. Should the router verify the product exists before navigating? Argue both ways and give the rule.

51. At a cold launch the URL may arrive before the stack exists. How does the state-driven design remove the timing problem rather than working around it?

52. An unknown URL path. What should `routes(for:)` return, and why not guess?

## More than one axis

53. State the "one source of truth per presentation axis" rule and give four axes with the state shape for each.

54. Why shouldn't a sheet be a case in your `Route` enum? Give three reasons.

55. Why prefer `.sheet(item:)` over `.sheet(isPresented:)` plus a separate value? Relate it to enums-versus-parallel-booleans.

56. Write the cross-tab deep-link handler. Why does the user see one change rather than a tab switch followed by a push?

57. Is `selectedTab` navigation state? What follows for restoration?

58. Why is a split view's state a tuple of selections rather than an array? What goes wrong if you model it as a stack?

59. What happens to a `NavigationSplitView` on a compact width? Is that a state change or a presentation change, and why does the distinction matter?

60. Is `columnVisibility` part of "where the user is"? Defend your answer.

## Restoration and testing

61. What does it take to persist and restore a navigation location? Write it.

62. Why `@SceneStorage` rather than `@AppStorage`? Tie it to [IOS003](../IOS003/revision.md).

63. Name two things you must do to a restored path before using it, and what happens if you skip each.

64. `NavigationPath.codable` returns `nil`. What are the possible causes, and how do you find the culprit?

65. You rename your `Route` type in a refactor. What breaks for users who had a saved `NavigationPath`? Why, mechanically?

66. Write a test proving a deep link replaces rather than appends. Why is this the strongest argument for the whole approach?

67. Compare restoring navigation state in UIKit and in SwiftUI. Be specific about what you have to maintain by hand in each.

## Internals

68. What is a `NavigationStack` underneath on iOS? Name three behaviours that follow from your answer.

69. When the path changes from `[A, B]` to `[A, C, D]`, what does SwiftUI do? Walk the mechanism.

70. Why is a ten-element assignment one transition rather than ten?

71. You assign `[.category("7"), .product("42")]` while already at `[.category("7")]`. Does the category screen's `@State` survive? Answer, then say whether you may rely on it.

72. What is the identity of a pushed screen? What follows when you change `path[1]` from `.product("42")` to `.product("99")`?

73. How would you force a genuinely fresh screen in that situation?

74. Describe what `navigationDestination(for:)` installs, and explain the exact wording of the missing-destination warning in terms of that mechanism.

75. Is there type erasure with `[Route]`? Where, and how does that change the `[Route]`-versus-`NavigationPath` argument?

76. Walk a universal link from the tap to the first frame of the destination screen, naming which steps are yours and which are the framework's.

77. In that sequence, where did the old `asyncAfter` problem go?

78. How do SwiftUI's `.onAppear` and the hosting controller's `viewDidAppear` relate? What may you assume?

## Contract versus detail

79. Which may you build on and which merely know: the path binding being bidirectional; that `UINavigationController` backs the stack; type-keyed destination registration; that a common path prefix is preserved; `.codable` being `nil` for non-`Codable` elements; which column becomes the stack on collapse; the text of runtime warnings.

80. "A common prefix is preserved, so my state survives." Critique that as an engineering assumption.

81. How should you phrase an answer about what `NavigationStack` is underneath, to be both confident and accurate?

82. iOS 16 removed custom transitions and iOS 18 began returning them. What should that pattern change about how you write workarounds?

## Diagnosis

83. Navigation does nothing when you tap a row. Give an ordered decision procedure.

84. The path is correct but the wrong screen is showing. Where has the question moved to?

85. A screen loses its scroll position and `@State` partway through a session, with no user navigation. Diagnose.

86. A deep link works from a warm app and fails from a cold launch. Name three candidate causes and how you would distinguish them.

87. Describe your general method for debugging a navigation bug, and say which single step you do first and why.

88. How do you drive a real deep link against the simulator without reinstalling the app each time?

## Synthesis

89. Make the full engineering case for migrating a UIKit coordinator-based app to state-driven navigation — including the costs and what you would keep in UIKit.

90. "Rebuild, don't append" — justify it from the user's perspective, the code's perspective, and the framework's.

91. Across iOS 13 → 18, describe the arc in where navigation state lives, and name the APIs on it.

92. Review this and name every problem.
    ```swift
    struct RootView: View {
        @State private var path = NavigationPath()
        var body: some View {
            NavigationStack(path: $path) {
                List(products) { p in
                    NavigationLink(value: p) { ProductRow(product: p) }
                        .navigationDestination(for: Product.self) { ProductDetail(product: $0) }
                }
            }
            .navigationDestination(for: Category.self) { CategoryView(category: $0) }
            .onOpenURL { url in
                path.append(Route.product(id: url.lastPathComponent))
            }
        }
    }
    ```

93. Design navigation for an app with: three tabs, each with its own stack; a globally presentable paywall sheet; universal links into any tab; and full state restoration on iPad with two windows. Justify every state property.

94. When would you keep a screen's navigation in UIKit in 2026? Give three concrete cases and the supported way to mix.

95. Pick a deep-link feature you have shipped. Where did your implementation diverge from the normal navigation path, and what bug did that divergence cause or risk?
