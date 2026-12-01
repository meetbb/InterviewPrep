# IOS007 — SwiftUI Declarative UI and View Composition: Revision

A quick recap, for after you've read [deep-dive.md](./deep-dive.md). If you haven't read that yet, start there — this file is a reminder, not an explanation.

Useful background: [IOS013](../IOS013/revision.md) (where UIKit, SwiftUI and Core Animation sit relative to each other).

Practice programs: `Practice/swiftui-views-navigation-programs.csv` → `SWU001`–`SWU067` (harness, view-as-value, `@ViewBuilder`, composition, identity, update cycle, layout) plus capstones `SWU120`–`SWU121`.

---

## The problem

A UIKit screen with five subviews and three states does not contain three states. It contains **transitions**, written out by hand — and every transition must remember to turn on everything now visible and turn off everything that is not.

> **In imperative UI code the screen's appearance is not stored anywhere. It is the residue of every mutation you have performed since launch.**

**Rows and arrows.** The three states are *rows* of a table (loading: spinner on, name off, error off, retry off; and so on). That table appears nowhere in the code. What you wrote is instruction blocks — "we just succeeded, so switch these four things" — and each block is an **arrow between rows**, not a row. Rows grow by one; arrows grow with the square, since any state can follow any other.

Hence the bug family: stale error label under a spinner, retry button on a loaded screen, a reused cell that reset four of five properties. Always the same shape — **one arrow forgot to reset one property**. And note *where* the bug is: the success block is wrong because of what it **does not say**. The bug is a missing line, and no compiler can flag a line that is not there — the correctness condition is "every arrow sets every property", and that is written down nowhere in the program.

> **The one-liner:** imperative UI means you write the arrows and hope they are complete. Declarative UI means you write the rows, and the arrows are computed for you.

## What declarative means

Imperative: *you own the transitions.* Declarative: *you own the states.*

> `UI = f(state)`. You write `f`. The framework calls it when state changes and makes the screen match.

The `switch` over three cases is total — a state that does not mention the error label does not contain the error label. There is no reset code because there is nothing to reset. **The bugs didn't get rarer; the place they lived was removed.**

**Sat-nav, not directions.** Turn-by-turn directions are relative to the position the previous instruction was supposed to produce, so one missed turn makes everything after it meaningless — exactly the stale-label bug. A destination is recomputed continuously from wherever you actually are.

Where it breaks, all three mattering: the sat-nav *decides*, SwiftUI only diffs mechanically; re-routing is free, whereas `body` runs on the main thread inside your 8–16 ms; and a route has no **identity** to preserve, whereas re-describing a view can destroy half-typed text, scroll position and in-flight animations.

What you give up: the **handle** (no object to hold or ask), **timing** (you don't decide when `body` runs), **introspection** (nothing on screen is made of your structs).

## What a `View` is

```swift
protocol View {
    associatedtype Body: View
    @ViewBuilder var body: Self.Body { get }
}
```

That is nearly the whole public contract. A `View` is a value that describes an appearance — **a blueprint, not the building**. `Text("Hi")` on its own puts nothing on screen.

Therefore: creating them is cheap (small structs, no side effects); they have **no identity of their own** (two `Text("Hi")` are indistinguishable); they have **no lifecycle** (no `viewDidLoad`; the struct is discarded after each `body`); `[weak self]` in a SwiftUI view is a category error; and `body` being a `get` on a struct is the point, not an inconvenience.

**The type is the structure.** The real type of a two-child `HStack` body is:

```
HStack<TupleView<(Image, Text)>>
```

Add `.padding()` to the `Text`:

```
HStack<TupleView<(Image, ModifiedContent<Text, _PaddingLayout>)>>
```

The nesting of the type mirrors the nesting of your braces, **at compile time**. That is why `some View` exists — the types are unwritable — and `some View` promises *one concrete type, the same every time*. A plain function cannot `return Text` in one branch and `Button` in another; `body` can only because `@ViewBuilder` builds a type containing both.

The recursion ends at **primitive views** whose `Body` is `Never` — `Text`, `Image`, `Color`, `Spacer`, `Shape`s, the stacks. The framework realises those directly.

## `@ViewBuilder`

A **result builder** (`@resultBuilder`, a general Swift feature), not SwiftUI magic. The braces are sugar for a function call whose arguments are the statements.

```swift
VStack { Image(systemName: "star"); Text("Hello") }
// → VStack(content: { ViewBuilder.buildBlock(Image(…), Text(…)) })
// → VStack<TupleView<(Image, Text)>>
```

| You write | Compiler calls | Resulting type |
|---|---|---|
| two or more statements | `buildBlock(_:_:)` | `TupleView<(A, B)>` |
| `if` with no `else` | `buildOptional` (older: `buildIf`) | `Optional<A>` |
| `if`/`else`, `switch` | `buildEither(first:/second:)` | `_ConditionalContent<A, B>` |
| `if #available` | `buildLimitedAvailability` | erased to the common type |
| `for` loop | **nothing — unsupported** | — |

**`_ConditionalContent<A, B>` names both branches.** One type, holding one of two things — so the opaque-return promise is kept. And because both branches are in the type, the framework knows they are **different positions in the tree**, which is why state does not survive an `if`/`else` flip.

**`for` loops are deliberately unsupported.** Result builders have a `buildArray`; `ViewBuilder` does not implement it. An array of views has order and count but its elements have no stable identity, so `[a,b,c] → [a,c]` would look like "position 1 changed content" — destroying `c`'s state and animating the wrong row. `ForEach` is **not a loop**: it is a view holding a collection plus a closure, and it makes you answer *which element is which*.

```swift
ForEach(items) { … }                       // Identifiable
ForEach(items, id: \.serverID) { … }       // stable key path
ForEach(0..<5, id: \.self) { … }           // CONSTANT ranges only
```

**The ten-view limit:** `buildBlock` was hand-rolled as overloads for 0–10 arguments. Fix by extracting a subview (best), `Group`, or a `@ViewBuilder` computed property. Swift 5.9 variadic generics soften the wall on new SDKs — hitting ten is still a signal the view does too much, and splitting also helps type-check time.

`@ViewBuilder` is public: put it on your own parameter and get the same syntax. Store the **concrete generic `Content`**, not a closure or an `AnyView`.

## Composition — three tools, and why extraction matters

| Factoring out | Tool |
|---|---|
| A region with its own inputs | a `View` struct |
| Styling/behaviour over arbitrary content | a `ViewModifier` + `extension View` |
| Structure surrounding caller content | a generic view with `@ViewBuilder` |
| A conditional between two shapes | `@ViewBuilder` / `Group`, **not** `AnyView` |
| A genuinely heterogeneous stored collection | `AnyView`, deliberately, at the leaves |

> **A `struct` is an invalidation boundary. `body` calls stop at a view whose inputs did not change.**

A computed `var header: some View` is textually part of its parent's body and shares its parent's fate — it re-runs whenever the parent does. An extracted `ProfileHeader(profile:)` is a node with its own inputs: the parent's body creates a new *value* (a struct init, not a body call), SwiftUI compares it to the previous one, finds the stored properties unchanged, and **does not call its `body` at all**.

So "extract small views" is how you scope recomputation. A 600-line `body` is one invalidation unit — any state change re-runs all of it.

Two qualifications: the comparison needs comparable inputs (stored closures and reference types generally compare unequal — hence `.equatable()`, a measurement-driven tool), and **a skipped body saves CPU but changes nothing on screen**.

**Modifiers wrap, they do not mutate.** `Text("Hi").padding()` is `ModifiedContent<Text, _PaddingLayout>` — a *new view containing the old one*. Therefore modifier order is tree structure, and tree structure is semantics:

```swift
Text("Hi").padding().background(.red)   // red extends under the padding
Text("Hi").background(.red).padding()   // red hugs the text; padding outside it
```

**`AnyView` erases the type, and the type is where the structure lives.** With both old and new content typed `AnyView`, the framework cannot cheaply prove it is the same kind of view, so it behaves conservatively: teardown and rebuild, costing the subtree's `@State`, its animations and the cheap update path.

## Identity — the thing that actually matters

Every confusing SwiftUI behaviour is one question: **did SwiftUI think this was the same view, or a different one?**

**Structural identity** = position in the tree + type. No names, no keys. The static type *is* the position description. `Text(name)` with `name` changing from "Ann" to "Bea" is same position, same type → same view, updated in place.

**The `if`/`else` trap:**

```swift
// A — two identities. State destroyed on toggle; a transition, not an animation.
if isExpanded { DetailPane(item: item).frame(height: 300) }
else          { DetailPane(item: item).frame(height: 80)  }

// B — one identity. State survives; two heights to interpolate.
DetailPane(item: item).frame(height: isExpanded ? 300 : 80)
```

> **Express a change of *appearance* as a change of *value* on one view, not as a choice between two views.** Use `if`/`else` when the branches are genuinely different things.

**Explicit identity:** `ForEach(id:)` and `.id(_:)`.

- `id: \.self` on **editable structs** is the classic bug — editing an element changes its identity, so state is lost and you get insert/remove instead of an update. Use a stable server ID or a stored `UUID`; `\.self` is fine for genuinely immutable values.
- `.id(value)` means "when this changes, it's a different view" — a sledgehammer, and also the idiomatic **deliberate reset**: `.id(account.id)` rebuilds a whole profile subtree on account switch. `.id(UUID())` written inline rebuilds every update — a real, frequently-shipped bug. (`.id` doubles as a `ScrollViewReader.scrollTo` target.)

| Decision | Consequence |
|---|---|
| Same identity | `@State`/`@StateObject`/`@FocusState` persist; `.task`/`.onAppear` don't re-run; properties **interpolate** |
| New identity | State reinitialised; `onDisappear` → `onAppear`; `.task` cancelled and restarted; **transition**, not interpolation |

So "my `@State` resets", "my animation jumps", "my `.task` runs twice" are **three symptoms of one cause**.

**Three words to keep apart:** **identity** (which view this is) → **lifetime** (how long that identity, and its state, lives) → **dependencies** (what inputs make `body` re-run — independent of identity). The commonest wrong model is "my body ran, so my view was recreated, so my state is gone." Body runs are frequent, cheap, and change no identity.

## The update cycle

`@State` is **not** stored in your struct. The struct holds a small `State<Int>` handle; the value lives in framework storage attached to **this view's identity**. Hence: it needs a default; writing it in `init` is meaningless; and when identity changes the storage is thrown away — *that is* the state-reset bug.

Dependencies are registered by the **read** during a `body` call, not by the declaration.

```
1. count += 1                → write to storage for this identity
2. mark every view that READ that storage dirty   (not the whole screen)
3. coalesce — 10 writes in one run-loop turn → ONE update
4. call each dirty view's `body`                  → new description VALUES
5. compare child values: unchanged → body NOT called, subtree skipped
6. reconcile by IDENTITY: same → update in place + interpolate
                          new  → teardown + build + transitions
7. layout over what changed
8. commit to the render layer (CALayer / display list / GPU — IOS013)
```

Two facts to carry: **updates are coalesced** (you cannot observe intermediate states and need not batch), and **a `body` call is not a redraw** — steps 4 and 8 are far apart, so "body ran 40 times" is a CPU observation, not a rendering claim.

**`body` must be a pure function of its inputs** — it is called at times you don't control, as often as the framework likes, possibly for views never shown. Never in `body`: analytics or logging, mutation of a model, `.random`/`Date()`/`UUID()`, a `sorted()` over 10,000 items, `.id(UUID())`. Instead: `.onAppear`, `.task`, `.onChange(of:)`, and expensive derivations outside `body` entirely.

`print` in `body` misleads. Use `Self._printChanges()` (iOS 15+) — it names *which input* caused the call.

**The trade, stated plainly:** purity is the price of the framework being *allowed* to recompute freely, and that freedom is what makes "describe the whole screen for this state" affordable. You lose knowing when your code runs; you lose the entire "impossible state because a transition was missed" category.

## Layout

**Parent proposes → child chooses → parent places.** A proposal's width/height is each a number, `nil` ("tell me your ideal"), or `.infinity`. **The parent cannot override the child's chosen size.**

Versus Auto Layout ([IOS008](../IOS008/revision.md)): no solver, no global constraint system — one recursive top-down pass with bottom-up replies. So **SwiftUI layout cannot have conflicting constraints** (there are none), and it also cannot relate two views in different subtrees without alignment guides, `matchedGeometryEffect`, or the `Layout` protocol.

**`.frame` does not set a frame.** It adds a 200×100 view that *proposes* 200×100 to its child and centres whatever the child chooses. Prove it in ten seconds:

```swift
Text("Hi").border(.red)            // hugs the text
    .frame(width: 200, height: 100)
    .border(.blue)                 // 200×100 — two views, not one with properties
```

Stacks: spacing is subtracted, then space is offered in order of **increasing flexibility** — rigid children size first, flexible ones (`Text`, `Spacer`, `Color`, `maxWidth: .infinity`) divide the rest. `layoutPriority` reorders that. `fixedSize()` ignores the proposal and takes the ideal size — the usual fix for a `Text` squeezed into truncation. **`GeometryReader` is greedy** (takes the whole proposal regardless of content), so measuring with it changes the layout you meant to observe; prefer `ViewThatFits`, the `Layout` protocol, or anchor preferences. iOS 16's `Layout` protocol lets you implement `sizeThatFits`/`placeSubviews` yourself — the same two steps, supported.

## Where the model leaks

- **"`body` is cheap" is an assumption you can violate.** The framework's licence to recompute rests on it. A date formatter built in `body` makes the core strategy a per-frame cost.
- **Diffing scales with the tree you build.** A 5,000-row `VStack` builds and compares 5,000 nodes; `LazyVStack`/`List` build what's near the viewport. Biggest single perf decision on most screens. State granularity matters for the same reason.
- **No object graph to inspect.** Xcode's view debugger shows the *rendered* result, not your structs. Three tools instead: `Self._printChanges()` (why a body ran), the Instruments SwiftUI template (where time goes), Previews (isolate with hand-made inputs).
- **Modifiers differ in kind.** Layout-affecting (`.frame`, `.padding`, `.fixedSize`), draw-affecting (`.clipped`, `.drawingGroup`), subtree-wide (`.environment`, `.animation`, `.transaction`). "Order matters" is true; *why* differs — use the border trick, not a remembered list.
- **SwiftUI isn't always right.** Custom text interaction, complex gesture arbitration, huge non-lazy grids, media pipelines, exact `UIScrollView` control. The move is to host UIKit inside it → [IOS012](../IOS012/revision.md). The line moves every September.

A model you know the edges of is worth far more than one you believe uncritically.

## See it for yourself

```swift
print(type(of: Row().body))   // HStack<TupleView<(Image, Text)>> — the structure, in the type
```

```swift
Text("Hi").border(.red).frame(width: 200, height: 100).border(.blue)   // two rectangles
```

```swift
var body: some View {
    Self._printChanges()      // "ProfileView: @self, _count changed."
    return content
}
```

Then reproduce 6.3 on purpose: a `TextField` bound to `@State`, in both branches of an `if`/`else` with different heights. Type, toggle, watch the text vanish. Rewrite as Version B and watch it survive **and** animate.

## Quick answers

- **What's wrong with imperative UI?** You maintain transitions, not states; the appearance is stored nowhere, so one missed mutation is unverifiable by any compiler.
- **What does declarative buy?** `UI = f(state)`. One total description per state, differencing done for you — the bug class's home is removed, not merely made rarer.
- **What is a `View`?** A cheap, identity-less, lifecycle-less **value** describing an appearance. The blueprint, not the building.
- **Where is the tree's structure?** In the **static type** — `HStack<TupleView<(Image, Text)>>`. Hence `some View`, hence `AnyView` being expensive.
- **Why `some View`?** The real types are unwritable, and it promises one concrete type each time.
- **Where does the `Body` recursion stop?** Primitive views with `Body == Never`.
- **What is `@ViewBuilder`?** A result builder: braces → `buildBlock` → `TupleView`; `if`/`else` → `_ConditionalContent<A, B>`, which names both branches.
- **Why no `for` loops?** `ViewBuilder` omits `buildArray` on purpose: an array of views has no stable element identity. `ForEach` makes you supply it.
- **Why extract subviews?** A `struct` is an invalidation boundary — body calls stop where inputs didn't change. A computed property shares its parent's fate.
- **Does `.padding()` modify the view?** No — it wraps it. `ModifiedContent<Text, _PaddingLayout>`. Order is tree structure.
- **Why avoid `AnyView`?** It erases the type that carries the structure, so the framework must tear down and rebuild rather than update.
- **What is identity?** Position + type by default; `.id()`/`ForEach(id:)` explicitly. It decides state lifetime, whether `.task` restarts, and transition-versus-interpolation.
- **Why does my `@State` reset?** You changed identity — usually an `if`/`else`, a content-derived `ForEach` id, or an unstable `.id()`.
- **Is a `body` call a redraw?** No. Body produces values; most compare equal and never reach the screen.
- **Why must `body` be pure?** Because the framework is allowed to call it whenever and however often it likes — that licence is what makes the model affordable.
- **How does layout work?** Parent proposes, child chooses, parent places. No solver, so no conflicts — and no cross-subtree relationships for free.
- **First question when SwiftUI misbehaves?** Is this an **identity** problem or a **dependency** problem?
