# IOS007 — SwiftUI Declarative UI and View Composition: Advanced Reference

Where the deep dive explains how declarative composition works from the outside, this file explains **how it is actually realised** — what the `View` protocol requires beyond `body`, how a tree of throwaway values becomes a long-lived incremental graph, how that graph reaches `CALayer` and the GPU, how layout is computed, and which of all this is contractual versus merely true today.

It marks boundaries with [IOS043](../IOS043/revision.md) (state ownership and data flow), [IOS012](../IOS012/revision.md) (hosting and bridging), [IOS010](../IOS010/revision.md) (navigation) and [IOS035](../IOS035/revision.md) (the Core Animation pipeline this ultimately feeds).

A standing warning for this whole file: **SwiftUI is closed source and much of its machinery is underscored or private.** The mechanisms below are reconstructed from the public interface (`swiftinterface` files in the SDK), symbol names, crash traces, Instruments lanes and Apple's own talks. Section 7 separates what you may build on from what you may only know. In an interview, describing these mechanisms by *function* is a strong signal; asserting the internals as guaranteed is not.

---

## 1. What `View` actually requires

### 1.1 The three underscored requirements

The public `View` protocol you write against has one requirement. The real protocol, visible in the SDK's `swiftinterface`, has more:

```swift
public protocol View {
    associatedtype Body: View
    @ViewBuilder var body: Self.Body { get }

    // Underscored, defaulted, and where the actual work happens:
    static func _makeView(view: _GraphValue<Self>, inputs: _ViewInputs) -> _ViewOutputs
    static func _makeViewList(view: _GraphValue<Self>, inputs: _ViewListInputs) -> _ViewListOutputs
    static func _viewListCount(inputs: _ViewListCountInputs) -> Int?
}
```

Read those signatures carefully, because they contain the whole architecture:

- **`_GraphValue<Self>`** — your view is handed to the framework not as a value but as a *reference into a graph*. The graph is the long-lived thing; your struct is a transient payload inside it.
- **`_ViewInputs` → `_ViewOutputs`** — rendering a view is a function from an inputs bundle to an outputs bundle. Inputs carry the environment, the transaction, the animation context, layout and display context. Outputs carry the attributes the parent needs: how to size this view, how to display it, what preferences it propagates upward.
- **`_makeViewList` and `_viewListCount`** — a second, separate path for views that are *multiple* views. This is the machinery `ForEach` and `TupleView` use, and `_viewListCount` is what lets a lazy container ask "how many rows will this be?" **without building any of them**. That question is unanswerable for an array of opaque closures, which is another reason `ViewBuilder` has no `buildArray`.

For your composite views, `_makeView` has a default implementation: it calls `body`, recursively makes *that* view, and wires the result in. Primitive views (`Text`, `Image`, `Color`, `Shape`, the stacks) have `Body == Never` and supply their own `_makeView`, which is where real rendering nodes are created. That is the precise sense in which the recursion of Part 3 of the deep dive "bottoms out": not in a special case of `body`, but in a type that implements `_makeView` directly.

**The usable consequence:** when you conform a type to `View` and give it `typealias Body = Never` without implementing `_makeView`, you get a runtime trap, because the default `_makeView` will call `body` and `Never.body` is unreachable. That is the "body called on primitive view" family of crashes.

### 1.2 Static tree versus dynamic graph

The distinction that resolves most confusion about "how can it be efficient if views are recreated constantly":

| | What it is | Lifetime |
|---|---|---|
| **The static tree** | The nested *type* — `VStack<TupleView<(Text, ModifiedContent<Image, _FrameLayout>)>>` | Fixed at compile time |
| **The value tree** | The structs produced by one pass of `body` calls | Microseconds; discarded after reconciliation |
| **The view graph** | Long-lived nodes holding state, dependencies, layout results and render state | As long as the identity exists |

Your code produces the second. The framework maintains the third, using the first as its schema. **State and identity belong to the graph, not to your values** — which is the full answer to "where does `@State` live" (deep dive 7.1) and to "why doesn't recreating my struct destroy anything".

So the cost model is: creating value trees is cheap and frequent; mutating the graph is expensive and rare; and the point of the whole design is to make the first absorb most changes so the second happens as little as possible.

---

## 2. The attribute graph

### 2.1 What it is

SwiftUI's update engine is a separate private framework, **AttributeGraph** (`/System/Library/PrivateFrameworks/AttributeGraph.framework`), a C++ implementation of an **incremental computation graph**. You can see it in any SwiftUI crash report and in `image list` in the debugger; symbols are prefixed `AG` (`AGGraphCreate`, `AGAttributeNil`, `AGGraphGetValue`).

The model it implements is ordinary and worth naming, because it is not SwiftUI-specific:

- An **attribute** is a node holding a value plus a rule for computing that value from other attributes.
- **Edges** are dependencies: "attribute X was read while computing attribute Y."
- Reading an attribute returns a cached value if it is **valid**, and recomputes it if it is **invalid**.
- Writing an attribute **invalidates** everything transitively downstream of it.

Your `body` is a rule in that graph. Each `@State` is a source attribute. Layout results, display lists and resolved environment values are all attributes too.

### 2.2 How dependency tracking actually works

The mechanism follows directly: while the graph computes the attribute whose rule is `SomeView.body`, it records every attribute read during that computation as an incoming edge.

```swift
struct RowView: View {
    @State private var isOn = false      // source attribute
    @State private var count = 0         // source attribute, UNREAD below
    @Environment(\.colorScheme) var scheme

    var body: some View {                // a rule
        Toggle(isOn ? "On" : "Off", isOn: $isOn)   // reads isOn, and scheme via Toggle
    }
}
```

This view depends on `isOn` and on the colour scheme. It does **not** depend on `count`, because `body` never read it — so `count += 1` invalidates nothing and calls no body. Dependencies are discovered by execution, not declaration, which is why you cannot determine a SwiftUI view's invalidation behaviour by reading its property list.

Two consequences worth having ready:

- **Conditional reads create conditional dependencies.** `if showsDetail { Text(detail) }` means the view depends on `detail` only while `showsDetail` is true. This is correct and desirable, and it means the dependency set can differ between two runs of the same body.
- **A read through a reference type is invisible to the graph unless something publishes it.** That is the entire reason `ObservableObject`/`@Observable` exist: they convert a property read on a class into a graph-visible dependency. Pre-iOS 17, `@ObservedObject` could only observe `objectWillChange`, so *any* published change invalidated *every* view observing the object. iOS 17's `@Observable` macro installs per-property access tracking, so a view that read only `user.name` is invalidated only by `user.name` — a genuine granularity change, and the main performance reason to migrate. Full treatment in [IOS043](../IOS043/revision.md).

### 2.3 Invalidation, transactions and the update pass

```
 1. A source attribute is written (a @State setter, an @Observable property set)
 2. AttributeGraph marks it and everything transitively downstream INVALID
 3. The host schedules an update — it does NOT recompute now
 4. Writes continuing in this turn land in the same TRANSACTION and coalesce
 5. On the update pass (driven from the main run loop / CA transaction):
       • invalid `body` attributes are recomputed, in dependency order
       • each produces a value tree
       • children whose inputs compare equal are not recomputed  ← the skip
 6. Reconciliation by identity decides update-in-place vs. teardown+build
 7. Layout attributes recompute for affected subtrees
 8. A display list is produced and committed
```

Two details that explain observable behaviour:

**`Transaction` is the carrier for animation**, not a global setting. `withAnimation { … }` sets an `Animation` on the current transaction; the transaction travels with the update through the graph; animatable attributes downstream read it and interpolate instead of snapping. `.transaction { $0.animation = nil }` and `.animation(nil, value:)` work by editing that carrier on the way past — which is why a modifier placed at one point in a chain can suppress an animation requested far away.

**The update pass is tied to the display refresh, not to your write.** Step 3's scheduling is what makes a burst of writes one visual change, and it is also why you cannot write state and then read a layout result in the same statement and expect it to reflect the write.

### 2.4 Observing it

```swift
var body: some View {
    Self._printChanges()     // iOS 15+ / macOS 12+
    return content
}
```

Output takes three forms, and each means something different:

| Output | Meaning |
|---|---|
| `_count changed` | that specific `@State`/wrapper was invalidated |
| `@self changed` | the view **value** itself differs — a stored property changed, often a closure or non-`Equatable` input |
| `@identity changed` | a **new view** — teardown and rebuild happened; state was lost |

`@identity changed` on a view you expected to persist is the direct instrument reading for the deep dive's Part 6 bugs. `@self changed` repeatedly on a view whose data did not change is the signature of a non-comparable input — typically an inline closure or a freshly-constructed reference type being passed down.

Beyond that:

- **Instruments → SwiftUI template.** Lanes for **View Body** (how many bodies ran, and whose, per update) and **View Properties** (how long property resolution took), alongside **Core Animation Commits**. The method: look for a single interaction causing a large body count, then find the view with a wide dependency set or an uncomparable input.
- **`_ViewDebug`** and `.modifier(_TraceModifier())` exist in the private surface; not worth building a workflow on.
- **`XCTAssert` on body counts** is a real technique for regression-testing invalidation in a design system — increment a counter in `body` (accepting the impurity in test builds only) and assert it.

---

## 3. From a value tree to pixels

This is the hand-off into [IOS035](../IOS035/revision.md) and [IOS013](../IOS013/revision.md), and the part most commonly described wrongly.

### 3.1 The host

A SwiftUI tree does not render itself. It is hosted:

```
UIHostingController          (public, UIKit)
└── _UIHostingView           (private UIView subclass)
    └── a ViewGraph instance (AttributeGraph)
        └── produces a DisplayList
            └── realised into CALayers / drawing commands
                └── CA commit → render server → GPU        [IOS035]
```

`UIHostingController` is a `UIViewController` ([IOS002](../IOS002/revision.md)) and therefore participates in ordinary UIKit lifecycle, which is how a SwiftUI app sits inside the UIKit app lifecycle ([IOS001](../IOS001/revision.md)) even when you write `@main struct App: App`. Under the `App` protocol the hosting is done for you; `UIHostingController` is the same mechanism made explicit, and it is the seam [IOS012](../IOS012/revision.md) is about.

### 3.2 The display list, and why it is not one layer per view

The graph produces a **display list**: an ordered description of drawing operations and the subtrees that need their own backing. The framework then decides, per node, whether it needs a real `CALayer` or can be drawn into an ancestor's.

**This is the most important asymmetry with UIKit.** In UIKit there is a `UIView` and therefore a `CALayer` per element, always. In SwiftUI, many views are **flattened** into shared drawing — a `VStack` of twenty `Text`s does not necessarily imply twenty-one layers. Things that force a separate backing store include a layer-level effect (shadow, blur, mask, `drawingGroup`), `compositingGroup`, a transform or opacity that must apply to a subtree, and anything the framework decides to animate independently.

Three practical consequences:

- **Xcode's view debugger shows the rendered result, not your view tree.** You see hosting views and whatever backing the framework chose, with your struct names appearing inconsistently. This is not a tooling defect; there is no object graph of your structs to show.
- **Layer-count-based intuition from UIKit transfers badly.** The fix for "too many layers" in UIKit (flatten the hierarchy) is often already done for you; the SwiftUI equivalent problem is usually "too many *nodes in the graph*", addressed with lazy containers.
- **`.drawingGroup()` rasterises a subtree into one offscreen buffer via Metal.** It can turn dozens of composited effects into one texture — and can equally make things worse by forcing an offscreen pass and defeating independent animation. Measure; same discipline as `shouldRasterize` ([IOS035](../IOS035/revision.md)).

### 3.3 Where the frame budget goes

For one update inside a 16.7 ms (60 Hz) or 8.3 ms (120 Hz) frame:

| Phase | Yours? | Typical cause of a blowup |
|---|---|---|
| Body evaluation | **yes** | expensive work in `body`; too many invalidated views |
| Value comparison / reconciliation | partly | huge non-lazy trees; uncomparable inputs forcing full recompute |
| Layout | partly | deep nesting; `GeometryReader` churn; many flexible children |
| Display list production | no | — |
| CA commit + render server + GPU | no | offscreen passes, blurs, large `drawingGroup`s → [IOS035](../IOS035/revision.md) |

The diagnostic order follows the table: if Instruments' View Body lane is busy, the problem is invalidation scope or body cost and the fix is composition and state granularity. If View Body is quiet but Core Animation Commits are long, the problem is below SwiftUI and the fix is a rendering one. Mistaking one for the other is the commonest wasted effort in SwiftUI performance work.

---

## 4. The layout algorithm in more detail

### 4.1 Proposals

```swift
public struct ProposedViewSize {
    public var width: CGFloat?       // nil == "unspecified: return your ideal"
    public var height: CGFloat?
    public static let zero: ProposedViewSize        // (0, 0)
    public static let unspecified: ProposedViewSize // (nil, nil)
    public static let infinity: ProposedViewSize    // (.infinity, .infinity)
}
```

The three special proposals are not decoration — containers use them to *interrogate* children before placing them:

- **`.zero`** asks for the minimum size the child can accept.
- **`.unspecified`** asks for the ideal size. This is what `fixedSize()` forces, and what `.frame(idealWidth:)` feeds.
- **`.infinity`** asks for the maximum the child will take.

A flexible container that must divide space among children of unknown appetite can measure each child at zero, ideal and infinity, then allocate. That is why the ordering rule in the deep dive (8.3) is "in order of increasing flexibility": flexibility is *measured*, as the spread between a child's minimum and maximum, not declared.

### 4.2 The `Layout` protocol (iOS 16+)

Public, and worth reading precisely because it documents the algorithm:

```swift
protocol Layout: Animatable {
    associatedtype Cache = Void
    func sizeThatFits(proposal: ProposedViewSize,
                      subviews: Subviews,
                      cache: inout Cache) -> CGSize
    func placeSubviews(in bounds: CGRect,
                       proposal: ProposedViewSize,
                       subviews: Subviews,
                       cache: inout Cache)
    func makeCache(subviews: Subviews) -> Cache
    func spacing(subviews: Subviews, cache: inout Cache) -> ViewSpacing
}
```

Four things it reveals:

- `Subviews` is a **proxy collection** of opaque handles. You can ask each `subview.sizeThatFits(_:)` — repeatedly, with different proposals — and read its `priority`, `spacing` and `LayoutValueKey`s. You cannot see what it *is*. Measurement is the only introspection, which is exactly the contract described in 4.1.
- `makeCache`/`inout Cache` exist because a container may measure children **many times per layout pass**, and the framework is explicit that you should memoise. Treat that as a statement about the implementation's cost model: measurement is assumed cheap and repeated.
- `Layout: Animatable` means a custom container's own parameters animate like any other animatable property.
- `AnyLayout` allows swapping layouts (`HStack` ↔ `VStack`) **without changing children's identity**, which is the supported way to do a responsive reflow that preserves state — a direct application of deep dive Part 6.

### 4.3 Alignment, and why cross-subtree layout needs machinery

Alignment is implemented with **alignment guides**: each view can expose named values (`.leading`, `.firstTextBaseline`, or your own `AlignmentID`), and a container aligns children by matching the guides rather than by computing absolute positions. Because guides propagate through the tree, they are the mechanism for in-container alignment but cannot relate views in *different* containers.

Crossing subtrees requires one of three things, in ascending cost:

1. **Preferences** — `PreferenceKey` plus `.anchorPreference`/`.onPreferenceChange`, the supported upward channel (the environment is the downward one). Values flow child → ancestor during the update pass.
2. **`matchedGeometryEffect`** — a namespace plus an id; the framework matches two views' geometry across a change and interpolates between them. This is how hero transitions are expressed declaratively.
3. **`GeometryReader`** — greedy, and therefore a layout change rather than a measurement. On iOS 16+ prefer `ViewThatFits` for the common "pick whichever fits" case, and `onGeometryChange` (iOS 18+) for measurement without the greedy container.

**A note on feedback loops:** reading geometry and writing it back into state that affects the same geometry is the standard way to produce layout oscillation or an "undefined behaviour / modifying state during update" warning. The preference and anchor APIs exist precisely so measurement can travel upward *within* the pass instead of becoming a second pass through your state.

---

## 5. `@ViewBuilder` and the type system, precisely

### 5.1 The full method set

```swift
@resultBuilder public struct ViewBuilder {
    static func buildBlock() -> EmptyView
    static func buildBlock<C: View>(_ c: C) -> C
    static func buildBlock<C0: View, C1: View>(_ c0: C0, _ c1: C1) -> TupleView<(C0, C1)>
    // ... through 10 arities; plus a variadic-generic form on recent SDKs

    static func buildOptional<C: View>(_ c: C?) -> C?
    static func buildEither<T: View, F: View>(first: T)  -> _ConditionalContent<T, F>
    static func buildEither<T: View, F: View>(second: F) -> _ConditionalContent<T, F>
    static func buildLimitedAvailability<C: View>(_ c: C) -> AnyView
    static func buildExpression<C: View>(_ c: C) -> C
    // buildArray: DELIBERATELY ABSENT
}
```

Three observations that are genuinely useful:

- **`buildLimitedAvailability` returns `AnyView`.** So `if #available(iOS 17, *) { … }` inside a builder *does* type-erase that branch — one of the few places `AnyView` appears without you writing it. Cost is usually irrelevant (an availability check rarely flips at runtime), but it explains the type if you print it, and it is a reason to keep availability checks tight around the smallest possible view rather than wrapping a whole screen.
- **The absence of `buildArray` is a design statement, not a gap.** Combined with `_viewListCount` from §1.1, the picture is complete: a lazy container must be able to count and address children without building them, and a closure-produced array supports neither.
- **`buildExpression` is why a bare `Text(…)` statement is accepted** as a builder expression, and the hook that lets a *custom* result builder accept non-`View` statements (a `String`, say) and lift them into views. Useful if you ever write a DSL of your own.

### 5.2 Type-checking cost, concretely

A body's type grows with its structure, and type inference over a large builder expression is superlinear. Symptoms and remedies:

| Symptom | Cause | Remedy |
|---|---|---|
| "The compiler is unable to type-check this expression in reasonable time" | one very large body, often with inferred numeric literals or ternaries | split into subviews; annotate types |
| A file that takes 30 s to compile | several large bodies | same; measure with `-Xfrontend -warn-long-function-bodies=500` |
| "Extra arguments at positions #11…" | >10 statements in one builder | extract, `Group`, or a `@ViewBuilder` property |

The build-time flags worth knowing:

```
-Xfrontend -warn-long-function-bodies=500
-Xfrontend -warn-long-expression-type-checking=500
```

This is the second, less-discussed reason to extract subviews: not only runtime invalidation scope (deep dive 5.2) but compile-time type-checking cost. Both point the same way.

### 5.3 Why `AnyView` costs what it costs, mechanically

With §1 in hand the explanation is no longer hand-waving. `AnyView` erases the static type, so:

- The **static tree** (§1.2) loses its schema at that point: the framework cannot know from the type what the children are or how many.
- `_viewListCount` cannot answer, so lazy containers lose the ability to count without building.
- On update, the framework has an `AnyView` before and an `AnyView` after and no cheap way to prove the underlying type is unchanged, so the conservative path — teardown of the old subtree, build of the new — is taken, discarding its graph nodes and therefore its `@State`.

That is also why `AnyView` **at the leaves** is far cheaper than `AnyView` **at the root**: the erased region is exactly the region that loses incremental updating.

---

## 6. Version landmarks

| Release | Change, and what it moved |
|---|---|
| iOS 13 | SwiftUI 1. `View`/`body`, `@ViewBuilder`, `@State`/`@Binding`/`@ObservedObject`/`@EnvironmentObject`, AttributeGraph ships |
| iOS 14 | `App`/`Scene` protocols (a SwiftUI app without a `UIApplicationDelegate`); `LazyVStack`/`LazyHStack`/`LazyVGrid`; `matchedGeometryEffect`; `@StateObject` (fixing `@ObservedObject`'s lifetime trap); `WidgetKit` |
| iOS 15 | `AsyncImage`; `.task` (structured concurrency tied to view lifetime → [IOS025](../IOS025/revision.md)); `.refreshable`, `.searchable`; `@FocusState`; `Self._printChanges()`; materials; button/control styles |
| iOS 16 | **`Layout` protocol** and `AnyLayout` — the layout algorithm becomes public API; `NavigationStack` ([IOS010](../IOS010/revision.md)); `Grid`; `ViewThatFits`; `Charts`; `ShapeStyle` overhaul; `@ViewBuilder` on stored properties lands with Swift 5.7-era features |
| iOS 17 | **`@Observable` macro** — per-property dependency tracking replaces object-wide `objectWillChange`; animation completion handlers; `PhaseAnimator`/`KeyframeAnimator`; `scrollTransition`, scroll position APIs; `ContentUnavailableView`; SwiftData |
| iOS 18 | `@Entry` macro (environment/preference keys in one line); `@Previewable`; `onGeometryChange`; mesh gradients; zoom navigation transitions; `ScrollView` position bindings matured |
| Swift 5.9 | Variadic generics make a variable-arity `buildBlock` expressible; macros (which is what `@Observable` is built from) |

Read vertically, there are **three arcs** worth naming in an interview:

1. **Dependency tracking gets finer.** Object-wide `objectWillChange` → per-property `@Observable`. The same arc as the rest of the platform: the system takes over a decision (what to invalidate) that you previously made coarsely by hand.
2. **Private algorithms become public protocols.** Layout was opaque in iOS 13 and is a protocol you can implement in iOS 16. Each such move converts "a framework behaviour you reverse-engineer" into "a contract you can build on" — and is the clearest signal of which parts Apple considers settled.
3. **Imperative escape hatches are replaced by declarative equivalents.** `GeometryReader` → `ViewThatFits`/`onGeometryChange`; manual animation driving → `PhaseAnimator`/`KeyframeAnimator`; `UIViewRepresentable` for scroll position → native bindings. The pattern of the whole platform ([IOS013](../IOS013/revision.md) §6): you increasingly *describe* and let the system decide when to realise.

---

## 7. Public contract versus implementation detail

**Contractual — build on these:**

- `View`, `body`, `@ViewBuilder` and the documented result-builder transformations; `ViewModifier`; `some View` as an opaque type.
- That `body` **may be called at any time, any number of times**, and must therefore be a pure function of the view's inputs. Apple states this; it is the foundation of everything else.
- **Identity semantics**: structural identity, `.id(_:)`, `ForEach(id:)`, and the documented consequences for state lifetime, `onAppear`/`onDisappear`, `.task` cancellation and transition-versus-interpolation.
- **Layout**: parent proposes / child chooses / parent places; `ProposedViewSize` and its `nil`/`zero`/`infinity` semantics; the `Layout` protocol; alignment guides; `PreferenceKey` as the upward channel and `EnvironmentKey` as the downward one.
- That updates are **coalesced into transactions**, and that `withAnimation` works by setting an animation on the transaction.
- `@State` storage being owned by the framework and tied to identity, and the ownership rules of the state wrappers ([IOS043](../IOS043/revision.md)).
- That SwiftUI is hosted (`UIHostingController`) and interoperates via `UIViewRepresentable`/`UIViewControllerRepresentable` ([IOS012](../IOS012/revision.md)).

**Implementation detail — know it, never depend on it:**

- **AttributeGraph**: its existence, name, API and that SwiftUI uses it at all. Describe the *behaviour* (incremental recomputation with dependency tracking) with confidence; hedge the component.
- **Everything underscored**: `_makeView`, `_ViewInputs`/`_ViewOutputs`, `_ConditionalContent`, `_PaddingLayout`, `_FrameLayout`, `_ViewDebug`, `_printChanges`. These are useful for understanding and for debugging; `Self._printChanges()` in shipping code is a (minor) bet on a private symbol.
- **The exact type a body produces.** `ModifiedContent<Text, _PaddingLayout>` is today's spelling of `.padding()`. Printing it is a great teaching tool; matching on it is not code.
- **How many `CALayer`s a given tree produces**, and which views get their own backing store. It has changed across releases and GPU generations.
- **Whether a particular body call happens.** The skip in §2.3 step 5 is an optimisation, not a promise: SwiftUI may call a body you expected it to skip, and *must* be allowed to. Code whose correctness depends on a body not running is broken code.
- **How equality of view values is determined** when the type is not `Equatable`. There is a structural comparison; its rules are unspecified. Hence `EquatableView` as the supported way to take control, used after measurement.
- **The number of overloads on `buildBlock`** and therefore the exact arity limit.
- **Diffing and layout algorithmic complexity.** Observed, not specified.

The senior behaviour is stating the split out loud. *"SwiftUI maintains an incremental dependency graph — on current releases that's AttributeGraph, though the component isn't API — and it records a dependency when your body reads a state value"* is a materially better answer than either naming it with false certainty or not knowing the mechanism exists.

---

## 8. Reasoned trade-off summary

| Situation | Correct tool | Why |
|---|---|---|
| A region of a screen with its own small input set | an extracted `View` struct | creates an invalidation boundary **and** cuts type-check cost |
| Content that genuinely depends on all of the parent's inputs | a `@ViewBuilder` computed property | a struct would just mean threading six parameters through |
| Reusable styling or behaviour over arbitrary content | `ViewModifier` + `extension View` | composes, and the call site stays swappable |
| Structure wrapping caller-supplied content | generic view with a `@ViewBuilder` init | preserves the real child type, so structure stays visible |
| Choosing between two shapes of view | `if`/`else` in a builder (`_ConditionalContent`) | both types preserved; no erasure |
| Changing one view's appearance | a parameter on one view, **not** two branches | keeps identity → state survives, change interpolates |
| Deliberately resetting a subtree | `.id(stableValue)` | the supported teardown; nothing else expresses it |
| A heterogeneous stored collection, a router's destinations | `AnyView`, at the leaves | the one case erasure is the problem being solved |
| Swapping `HStack` ↔ `VStack` responsively | `AnyLayout` | reflow without changing children's identity |
| Long or unbounded lists | `List` / `LazyVStack` / `LazyVGrid` | bounds the tree built and compared — biggest single win |
| Many views reading one big model, one property at a time | `@Observable` (iOS 17+) | per-property invalidation instead of object-wide |
| Measuring a child to lay out a parent | preferences / anchors / `ViewThatFits` / `onGeometryChange` | `GeometryReader` is greedy, so it changes what it measures |
| Collapsing an expensive composited subtree | `.drawingGroup()`, after measuring | one offscreen texture can beat many effects — or lose to them |
| Custom text interaction, gesture arbitration, exact scroll control | host UIKit → [IOS012](../IOS012/revision.md) | the supported seam; don't fight the framework |
| "SwiftUI is slow" with no measurement | **none — instrument first** | View Body busy → invalidation/composition; CA Commits long → rendering ([IOS035](../IOS035/revision.md)). The wrong-layer fix is the commonest wasted effort here |
