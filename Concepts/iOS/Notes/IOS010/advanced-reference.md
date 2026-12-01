# IOS010 — SwiftUI Navigation and State Driven Routing: Advanced Reference

Where the deep dive explains the state model, this file explains **how it is actually realised** — what a `NavigationStack` is underneath, how your path binding is reconciled against a hosted UIKit container, how the destination registry really works, what `NavigationPath`'s type erasure costs mechanically, how the split view collapses, and which of all this is contractual versus merely current.

It marks boundaries with [IOS004](../IOS004/revision.md) (the `UINavigationController` this sits on), [IOS005](../IOS005/revision.md) (URL delivery), [IOS003](../IOS003/revision.md) (scenes and restoration), [IOS007](../IOS007/revision.md) (the identity and update machinery it depends on) and [IOS012](../IOS012/revision.md) (hosting).

The standing warning from [IOS007](../IOS007/revision.md)'s advanced reference applies doubly here: **SwiftUI's navigation implementation is closed, largely private, and has changed materially across iOS 16, 17 and 18.** What follows is reconstructed from the public interface, symbol names, view-debugger output, crash traces and observed behaviour. §7 separates what you may build on from what you may only know. Describing these mechanisms by *function* is a strong senior signal; asserting the internals as guaranteed is not.

---

## 1. What a `NavigationStack` is underneath

### 1.1 It is a hosted UIKit container

`NavigationStack` does not implement navigation. On iOS it is backed by UIKit's navigation container, reached through SwiftUI's hosting machinery ([IOS007](../IOS007/revision.md) advanced reference §3.1):

```
NavigationStack(path:)
└── a SwiftUI representable wrapping a UINavigationController-shaped container
    ├── viewControllers[0]  ← UIHostingController hosting the stack's root content
    ├── viewControllers[1]  ← UIHostingController hosting destination(for: path[0])
    └── viewControllers[2]  ← UIHostingController hosting destination(for: path[1])
```

Pause the debugger in a pushed SwiftUI screen and `print(view.window!.rootViewController!.value(forKey: "_printHierarchy")!)`, or just use the view debugger, and you will see navigation controllers and hosting controllers — not a tree of your structs.

Three things follow, and each explains an otherwise odd behaviour:

- **You get UIKit's transition, UIKit's bar and UIKit's swipe-back**, because they are literally UIKit's. That is why Part 10 of the deep dive is a short list of *presentation* limits rather than state limits: the state model is SwiftUI's, the presentation is inherited.
- **Appearance callbacks happen in a hosted controller.** Each pushed screen is a `UIHostingController`, so `viewDidAppear` choreography ([IOS004](../IOS004/revision.md) §"Appearance callback choreography") is still running underneath your `.onAppear`. Ordering between the two is not specified.
- **`UINavigationController`'s hard rules still apply underneath** — notably that it will not tolerate an inconsistent stack. Your path is translated into `setViewControllers` calls, which is where a few iOS 16 defects lived.

### 1.2 The path is reconciled, not replayed

This is the mechanical heart of the concept. When your `path` changes, SwiftUI does **not** issue a sequence of pushes. It diffs:

```
old path: [A, B]          new path: [A, C, D]
                          ↓
common prefix: [A]        → keep viewControllers[0...1] untouched
divergence at index 1     → build destination(for: C), destination(for: D)
                          → one setViewControllers([root, A, C, D], animated:) call
```

Four observable consequences of diffing rather than replaying:

- **A ten-element assignment is one animated transition**, not ten. This is why "rebuild, don't append" (deep dive 6.2) is cheaper as well as more correct.
- **Unchanged prefix screens are not rebuilt.** Their hosting controllers persist, so their `@State` survives. `path = [.category("7"), .product("42")]` while already at `[.category("7")]` keeps the category screen alive — identity by position, exactly as [IOS007](../IOS007/revision.md) Part 6 describes.
- **The diff is by position and value.** Two equal values at different positions are different screens; the same value staying at the same position is the same screen. There is no key beyond `Hashable` equality plus index.
- **Insertion in the middle is expressible but strange.** `[A, B] → [A, X, B]` keeps A, rebuilds from index 1, and animates as one transition to a three-deep stack. Legal; rarely what a user should experience.

### 1.3 The binding is bidirectional, and that needs care

The container writes back: a pop (button, swipe, or a `UINavigationController` delegate-driven pop) mutates your binding. Two implications:

- **A write from the container arrives as an ordinary state change**, so `.onChange(of: path)` sees user-initiated pops. This is the supported way to react to back navigation — there is no `navigationControllerDidPop` equivalent.
- **An interrupted swipe-back is resolved before the binding changes.** A cancelled gesture produces no write, which is why you should never mirror `path` into a second variable and try to keep them in sync; derive instead.

A corollary worth stating because people get it wrong: **you cannot veto a pop by rejecting the write.** There is no "should pop" hook. To gate back navigation (unsaved changes, say) you must suppress the affordance — `.navigationBarBackButtonHidden(true)` plus `.interactiveDismissDisabled()` where applicable, plus your own confirm-then-`dismiss()` — which is markedly weaker than UIKit's `UINavigationControllerDelegate`/`UIAdaptivePresentationControllerDelegate` story ([IOS004](../IOS004/revision.md) §4). This is a real gap, and the honest answer in an interview.

---

## 2. The destination registry

### 2.1 What `navigationDestination(for:)` actually installs

The modifier is a **preference-like registration keyed by type**, propagated to the enclosing stack:

```swift
.navigationDestination(for: Route.self) { route in … }
// conceptually: register [ObjectIdentifier(Route.self) : (Any) -> AnyView-ish]
//               into the nearest enclosing NavigationStack's destination table
```

The table is keyed by the **metatype**, which explains every rule in the deep dive's 4.2–4.3 without appeal to magic:

- **One entry per type** — a dictionary has one value per key, so a second registration overwrites or conflicts; which is why it is unspecified rather than additive.
- **Registration requires rendering**, because the propagation happens while the modified view is evaluated. A view never evaluated (outside the stack, or an unbuilt lazy row) contributes nothing to the table.
- **Scoped to the nearest enclosing stack**, because that is what the value propagates to. Nested stacks therefore have independent tables — and a destination declared in an outer stack is *not* visible to an inner one.
- **Lookup happens when the stack needs screen *n***, which is the laziness in 4.5: the closure is stored, not called.

The runtime warning you get for a missing entry ("…but there is no matching navigationDestination declaration visible from the location of the link") is literally a failed dictionary lookup, and the words "visible from the location of" are the scoping rule talking.

### 2.2 Type erasure at the boundary

The stored closure must accept a value the table cannot statically type, so there is an erasure at the registry boundary regardless of whether you use `[Route]` or `NavigationPath`. The difference is *where* it happens:

| | `[Route]` | `NavigationPath` |
|---|---|---|
| Your storage | typed `Array<Route>` — readable, equatable | type-erased internally |
| Registry lookup | by `Route.self` | by each element's dynamic type |
| What you lose | nothing | reading, equating, pattern-matching |

So `NavigationPath` does not buy a cheaper implementation; the erasure was always there. It only moves erasure into **your** storage as well, which is why 5.1 of the deep dive frames the choice as purely a decoupling-versus-assertability trade.

### 2.3 `NavigationPath`'s codable representation

```swift
var path = NavigationPath()
path.append(Route.product(id: "42"))

if let rep = path.codable {                          // nil if ANY element isn't Codable
    let data = try JSONEncoder().encode(rep)         // CodableRepresentation
}
// restore
let rep = try JSONDecoder().decode(NavigationPath.CodableRepresentation.self, from: data)
path = NavigationPath(rep)
```

Two mechanisms worth knowing, because both bite in production:

- **It stores type names.** The representation records each element's type alongside its encoded value, so decoding needs those types to still exist under the same names. **Renaming or moving a route type breaks saved paths**, and so can changing a module name, since the recorded name is mangled and module-qualified. A typed `[Route]` with explicit `CodingKeys` is far more robust across refactors — another point to the enum.
- **It is all-or-nothing.** One non-`Codable` element makes `.codable` return `nil`, with no indication which. Debugging that means auditing every type you ever append.

### 2.4 Destination identity and `@State` in pushed screens

A pushed screen's identity is **its position in the path plus the destination's view type** — ordinary structural identity ([IOS007](../IOS007/revision.md) 6.2) applied to the stack. Hence:

- Changing `path[1]` from `.product("42")` to `.product("99")` keeps position 1 and the view type `ProductDetail`, so **it is the same view with a new parameter**: `@State` persists, and a scroll position may persist with it. If you want a fresh screen, `.id(productID)` inside the destination is the supported way (deep dive's [IOS007](../IOS007/revision.md) 6.4 reference).
- A route carrying a model whose hash changes mid-session changes the *path element's* value, which the diff in §1.2 sees as a divergence at that index — hence rebuild, hence lost state. That is the mechanism behind the "route carrying a whole model" pitfall in the deep dive's Part 8.

---

## 3. Execution sequence: a deep link, end to end

The sequence that exercises the whole stack, handing off to [IOS005](../IOS005/revision.md) at the top and [IOS004](../IOS004/revision.md) at the bottom.

```
 1. A universal link is tapped; iOS resolves the association           [IOS005 §2]
 2. The app is launched or resumed; the URL is delivered               [IOS005 §3]
       • SwiftUI surfaces it to .onOpenURL on the scene's content
 3. Router.open(url) runs — YOUR code, on the main actor
       • DeepLink.routes(for:) parses                                  pure function
       • authorisation / shape validation                              may park instead
 4. router.path = routes                                              ← one state write
 5. SwiftUI invalidates views that read `path`                          [IOS007 §2.3]
 6. Update pass: NavigationStack's representable sees a new path value
 7. Diff old vs new (§1.2); build destination bodies for divergent indices
       • each becomes a UIHostingController
 8. One setViewControllers([...], animated:) on the backing container   [IOS004 §2]
 9. UIKit runs the push transition and appearance callbacks
10. Layout + CA commit of each hosted view                              [IOS035]
11. First frame of the destination screen
```

Steps 3–4 are yours and are synchronous, value-level and testable. Steps 6–9 are the framework's. **The entire timing problem from the deep dive's 1.1 lives in step 8 and is now the framework's to solve**, which is why no `asyncAfter` appears anywhere in the modern version.

At cold launch the ordering question is whether step 2 can precede the existence of the thing written in step 4. Owning the router on the `App` (deep dive 6.4) makes the answer no, by construction.

---

## 4. `NavigationSplitView`: a different state shape

### 4.1 Columns and the collapse

```swift
NavigationSplitView(columnVisibility: $visibility) {
    Sidebar(selection: $category)          // column 1
} content: {
    List(selection: $product) { … }        // column 2
} detail: {
    NavigationStack(path: $detailPath) { Detail(product) … }
}
```

The navigation state is **one selection per column**, plus optionally a stack in the detail column. On a compact width (iPhone, or a narrow iPad window) the split view **collapses** and behaves stack-like: the selections are translated into pushes so the user gets a drill-down.

That translation is the interesting part, and three facts about it matter:

- **The collapse is a presentation change, not a state change.** Your selections remain selections; the container reinterprets them. So the same code adapts, and your restored snapshot is width-independent.
- **Which column is "the stack" when collapsed is decided by the container**, and the mapping has changed across releases. Do not build logic that assumes a particular collapsed topology.
- **`columnVisibility` is itself state you may own** (`.all`, `.doubleColumn`, `.detailOnly`), and it is worth restoring on iPad where the user's chosen layout is part of "where I am".

### 4.2 Why a split view is not an array

Worth being able to say: a stack's state is a *sequence* because its screens are ordered and each depends on the one before. A split view's state is a *tuple of selections* because its columns are simultaneous and independent — column 2's content depends on column 1's selection, but both are visible at once, so "depth" is not the right abstraction. Picking the wrong one is the usual cause of iPad navigation code that fights the framework.

---

## 5. Observing and debugging navigation

```swift
// 1. The single most useful line: watch the state, not the screens.
.onChange(of: path) { old, new in
    print("path: \(old) → \(new)")
}

// 2. Why did this screen's body run? (IOS007 §2.4)
Self._printChanges()

// 3. What is the real container hierarchy?
//    Debug ▸ View Debugging ▸ Capture View Hierarchy, or in lldb:
(lldb) e -l objc -O -- [[[UIApplication sharedApplication] keyWindow] recursiveDescription]
```

Method, in order:

1. **Log the path.** Most navigation bugs are the path not containing what you think, and this answers it in one line. That the bug is *inspectable at all* is the concept's payoff.
2. **Read the console warning verbatim** for missing destinations — it names the type and hints at the scope.
3. **Only then look at the hierarchy.** If the path is right and the screen is wrong, the question has moved to registration (§2.1) or identity (§2.4), not to navigation.
4. **For launch-path bugs,** test the parse as a unit test rather than by reinstalling the app repeatedly. `xcrun simctl openurl booted "shop://product/42"` drives the real path when you do need the device.

---

## 6. Version landmarks

| Release | Change, and what it moved |
|---|---|
| iOS 13 | `NavigationView`; `NavigationLink(destination:)`; `isActive`/`tag`-`selection` for programmatic control. Navigation state lives in the view hierarchy |
| iOS 14 | `.onOpenURL`; `@SceneStorage`; the `App`/`Scene` lifecycle. Chained `isActive` bugs become notorious |
| iOS 15 | Incremental fixes; `.interactiveDismissDisabled`; sheet detents ([IOS004](../IOS004/revision.md) §5) |
| **iOS 16** | **`NavigationStack`, `navigationDestination(for:)`, `NavigationPath`, `NavigationSplitView`.** `NavigationView` and the `isActive`/`tag` link initialisers deprecated. Navigation state becomes a value you own |
| iOS 16.4 | Most of the early `NavigationStack` defects (nested stacks, split-view collapse, mutation during presentation) resolved |
| iOS 17 | `@Observable` makes a router object cheap and finely-observed ([IOS043](../IOS043/revision.md)); `NavigationPath` and split-view behaviour stabilise; `.navigationDestination` composes more predictably |
| iOS 18 | `.navigationTransition(.zoom(sourceID:in:))` — the first genuinely custom navigation transition; `TabView` rebuilt around a `Tab` type with `.sidebarAdaptable`; `ScrollView` position bindings matured |

Read vertically, two arcs:

1. **Navigation state migrates out of the view hierarchy and into your model.** Booleans in links → an array you own → a router object the system observes per-property. The same arc as the rest of the platform ([IOS013](../IOS013/revision.md) §6): you increasingly *describe* where the user is and let the system realise it.
2. **Presentation control is being handed back, slowly.** iOS 16 took away custom transitions in exchange for a sound state model; iOS 18 began returning them. Expect the gap in §7's "not expressible" list to keep shrinking, and do not over-invest in workarounds that assume it never will.

---

## 7. Public contract versus implementation detail

**Contractual — build on these:**

- `NavigationStack(path:)` with a `RangeReplaceableCollection` of `Hashable`, or `NavigationPath`; that `path.count` is the pushed-screen count and the root is not in it.
- That the binding is **bidirectional** — system back navigation mutates it.
- `navigationDestination(for:)` as **type-keyed** registration; that it must be inside the stack; that one type maps to one destination; and the documented caution against lazy containers.
- `NavigationLink(value:)` appending to the path, and the requirement of a matching destination.
- Lazy destination construction: the closure is called when the screen is needed.
- `NavigationPath`'s API surface (`append`, `removeLast`, `count`, `isEmpty`, `codable`) and that `.codable` is `nil` unless every element is `Codable`.
- `@Environment(\.dismiss)` dismissing the current presentation or popping the current stack screen.
- `NavigationSplitView`'s column model, `columnVisibility`, and that it collapses on compact widths.
- `.onOpenURL`, `@SceneStorage`'s per-scene scope, and scene-based restoration ([IOS003](../IOS003/revision.md)).
- That deprecated API (`NavigationView`, `isActive`, `tag`/`selection`) still functions.

**Implementation detail — know it, never depend on it:**

- **That `UINavigationController` is the backing container**, and anything about the hosting controllers' structure. Describe the *function* ("it's hosted on UIKit's navigation container, which is why you get UIKit's transition"); hedge the specifics.
- **The diffing algorithm** in §1.2. That a common prefix is preserved is reliably observable and is *not* documented as a guarantee; write code that is correct if a screen is rebuilt.
- **Whether an unchanged prefix screen's `@State` survives a particular assignment.** Treat survival as an optimisation, not a contract — the same discipline as [IOS007](../IOS007/revision.md)'s body-skip.
- **Ordering between SwiftUI's `.onAppear` and the hosted controller's `viewDidAppear`.**
- **`NavigationPath`'s internal storage and the exact shape of `CodableRepresentation`** — including the mangled type names it records, which is precisely why renaming a route type breaks saved paths.
- **The collapsed topology of `NavigationSplitView`** — which column becomes the stack, and how selections map to pushes.
- **The exact text of runtime warnings.** Useful for debugging, not for matching.
- **Which iOS 16 point release fixed which defect.**

The senior phrasing, worth rehearsing: *"`NavigationStack` keeps the location in a value I own and diffs it against what's on screen; underneath it's hosted on UIKit's navigation container, which is why the transition is UIKit's and why custom interactive transitions still need hosting."* That is confident about the model, accurate about the mechanism, and appropriately hedged about the parts Apple has not promised.

---

## 8. Reasoned trade-off summary

| Situation | Correct tool | Why |
|---|---|---|
| Push from a tap, in a stack | `NavigationLink(value:)` | goes through the path, so restoration and deep links are right |
| A leaf screen nothing links to, restores to, or tests | `NavigationLink(destination:)` | the exception; know you are making it |
| Programmatic navigation, one screen's worth | `@State` path in the root view | no ceremony needed |
| Deep links, notifications, restoration in play | an `@Observable` router in the environment | several producers live outside the view tree |
| "Go back" from a child screen | `@Environment(\.dismiss)` | works in a stack or a sheet; no depth assumption |
| Arriving from a URL | parse to `[Route]`, then **assign** | a link is a location, not an increment |
| A link the user may not be allowed to follow | park the routes, present sign-in, replay | validating a *value* beats unwinding a built stack |
| A screen that may not exist | let the destination render "not found" | existence is the screen's concern, not the router's |
| Several tabs | one path per tab, plus `selectedTab`, in one router | independent stacks are expected; coalesced writes look like one change |
| A sheet, cover, alert or popover | its own optional / `item:` binding | a different presentation axis; not stack depth |
| iPad two- or three-column layout | `NavigationSplitView` + selections | columns are simultaneous, so depth is the wrong abstraction |
| Routes defined by independent feature modules | `NavigationPath` | the only case erasure is the problem being solved |
| Persisting location across launches | `Codable` route + `@SceneStorage`, validated and versioned | per-scene is the right granularity; restored input is untrusted |
| Custom interactive transition | host UIKit → [IOS012](../IOS012/revision.md) / [IOS004](../IOS004/revision.md) §6 | not expressible; iOS 18's zoom is the one exception |
| Blocking back navigation on unsaved changes | hide the affordance + confirm + `dismiss()` | there is no "should pop" hook; this is weaker than UIKit and worth saying so |
| "Navigation is broken" with no evidence | **log the path first** | most bugs are the path not holding what you assumed — and that it is inspectable at all is the whole point |
