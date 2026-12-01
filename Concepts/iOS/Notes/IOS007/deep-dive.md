# SwiftUI Declarative UI and View Composition — From the Beginning

This file assumes you have built iOS apps with UIKit and have either never used SwiftUI or have used it without knowing what it is doing underneath. It builds up from one thing you have definitely written, and nothing is assumed along the way. Read it top to bottom; each part needs the one before it.

Useful background: [IOS013](../IOS013/revision.md) (where UIKit, SwiftUI and Core Animation sit relative to each other).

---

# Part 1 — The problem

## 1.1 Start with something you have already written

Here is a profile screen in UIKit. Nothing exotic — you have written this screen, or something close enough, many times.

```swift
final class ProfileViewController: UIViewController {
    private let nameLabel = UILabel()
    private let spinner = UIActivityIndicatorView()
    private let retryButton = UIButton()
    private let errorLabel = UILabel()

    func load() {
        spinner.startAnimating()
        spinner.isHidden = false
        nameLabel.isHidden = true
        errorLabel.isHidden = true
        retryButton.isHidden = true

        api.fetchProfile { [weak self] result in
            guard let self else { return }
            DispatchQueue.main.async {
                self.spinner.stopAnimating()
                self.spinner.isHidden = true
                switch result {
                case .success(let profile):
                    self.nameLabel.text = profile.name
                    self.nameLabel.isHidden = false
                case .failure(let error):
                    self.errorLabel.text = error.localizedDescription
                    self.errorLabel.isHidden = false
                    self.retryButton.isHidden = false
                }
            }
        }
    }
}
```

This works. It also has a specific, structural problem, and it is worth naming precisely because the whole of SwiftUI is a response to it.

## 1.2 The actual problem: you are maintaining transitions, not states

Two words first, because the whole of SwiftUI turns on the difference between them.

- A **state** is *what the screen should look like right now.* "We are loaded."
- A **transition** is *the instructions that get the screen from one look to another.* "We just finished loading, so switch these four things around."

The code above contains only the second kind. Here is why that is a problem.

**The screen has three states.** Write them out as a table — this is the thing you actually have in your head when you design the screen:

| State | spinner | nameLabel | errorLabel | retryButton |
|---|---|---|---|---|
| loading | on | off | off | off |
| loaded | off | **on** | off | off |
| failed | off | off | **on** | **on** |

Three rows. Now go back and look at the code, and notice something: **that table appears nowhere in it.** There is no line in `ProfileViewController` that says "loaded means spinner off, name on, error off, retry off." What you wrote instead is a set of instruction blocks:

```swift
// Block A — "we are starting to load"
spinner.isHidden = false;   nameLabel.isHidden  = true
errorLabel.isHidden = true; retryButton.isHidden = true

// Block B — "it succeeded"
spinner.isHidden = true;    nameLabel.isHidden = false

// Block C — "it failed"
spinner.isHidden = true;    errorLabel.isHidden = false
retryButton.isHidden = false
```

Each of those blocks is an **arrow between rows**, not a row. You have written the arrows and left the rows implicit. Three things follow from that, and they are the whole problem.

**First: there are more arrows than rows, and the gap widens.** From loading you can reach loaded or failed. From failed you can go back to loading (retry). From loaded you can go back to loading (pull to refresh). Now add a fourth state — the user is logged out — and a fifth — offline with cached data. The rows grew by two. The arrows grew far faster, because in principle any state can follow any other, so arrows grow roughly with the *square* of the row count.

**Second: every arrow has to remember to turn things off, and that is the part people forget.** Look at Block B. It turns the spinner off and the name on. It never mentions `errorLabel`. That is fine the first time through. But send the user down this path:

```
loading → failed → (retry) loading → loaded
```

Block C switched the error label **on**. Block A would have switched it back off — but on a retry you may well call only part of that setup, and Block B never mentions the error label at all. So the user ends up looking at a name *and* a stale error message underneath it.

Now notice the shape of that bug: **Block B is wrong because of what it does not say.** The bug is a missing line. And no compiler in existence can flag a line that is not there — `errorLabel.isHidden = true` is a valid statement whether or not it belongs, and so is its absence. There is nothing for a type system to check, because the correctness condition is "every arrow sets every property", and that condition is not written down anywhere in the program.

**Third: "what does this screen look like when the request fails?" has no answer in the code.** To answer it you must work out which blocks ran, in which order, since launch — and then replay them in your head. A reviewer cannot do that reliably. Neither can you, six months later.

> **The diagnosis: in imperative UI code, the screen's appearance is not stored anywhere. It is the accumulated residue of every mutation you have performed since launch.** There is no single place that says what the screen should look like. There is only a history of instructions you hope was complete.

The real UIKit bugs in this family all have the identical shape — **one arrow forgot to reset one property**:

- You retry after a failure and the error text sits underneath the spinner, because the retry path never hid it.
- The request fails, then succeeds, and a retry button sits on a loaded screen, because Block B does not mention `retryButton`.
- A table view cell is reused and `prepareForReuse` resets four of the five properties you set.

Not one of those is a missing state. The rows were right. The arrows between them were incomplete.

> **The one-liner worth carrying into Part 2:** imperative UI means you write the arrows and hope they are complete. Declarative UI means you write the rows, and the arrows are computed for you.

## 1.3 Why this is worth your time

Four concrete payoffs, and they are the reason this concept is rated Advanced rather than "learn the syntax":

**You stop writing a class of bug entirely.** The stale-label, leftover-spinner, wrong-state-after-retry family of bugs does not exist in a correctly written declarative view. Not "is rarer" — is structurally impossible, for reasons Part 2 makes precise.

**You can explain SwiftUI's surprising behaviour instead of working around it.** Why does my `@State` reset when I toggle that boolean? Why does my animation jump instead of sliding? Why does wrapping this in `AnyView` make scrolling stutter? All three have the same answer — view identity, Part 6 — and without the model you will fix them by trial and error.

**You can tell cheap composition from expensive composition.** "Extract small views" is advice everyone repeats. Knowing *why* a separate `struct` behaves differently from a computed `var` returning the same content is the difference between following the advice and understanding it.

**It is the foundation for four other concepts.** State management ([IOS043](../IOS043/revision.md)), navigation ([IOS010](../IOS010/revision.md)), UIKit interoperability ([IOS012](../IOS012/revision.md)) and SwiftUI performance work are all questions about the machinery in this file. Learn this first and those have somewhere to live.

---

# Part 2 — What "declarative" actually means

## 2.1 The reformulation

Imperative UI: *you own the transitions.* You hold references to view objects, and when something changes you issue the instructions that mutate them from the old appearance to the new one.

Declarative UI: *you own the states.* You write one function that, given the current state, describes the complete appearance for that state. You never write a transition. Something else works out what changed and performs the mutations for you.

Here is the UIKit screen again, declaratively:

```swift
struct ProfileView: View {
    @State private var state: LoadState = .loading

    var body: some View {
        switch state {
        case .loading:
            ProgressView()
        case .loaded(let profile):
            Text(profile.name)
        case .failed(let error):
            VStack {
                Text(error.localizedDescription)
                Button("Retry") { load() }
            }
        }
    }
}
```

Read what changed. There are no `isHidden` lines, because nothing needs hiding — a state that does not mention the error label does not contain the error label. There is no reset code, because there is nothing to reset. The three states are three cases, and adding a fourth state means adding a fourth case, not adding four transitions.

And now the question from 1.2 is answerable by reading: *what does this screen show when the request fails?* The `.failed` case. That is the whole answer.

> **The equation worth memorising:** `UI = f(state)`. Your job is to write `f`. The framework's job is to call `f` whenever `state` changes and to make the screen match the result.

## 2.2 Why the bug class disappears

In the imperative version, correctness required that every transition set every property. There were many transitions and many properties, and nothing checked the pairing.

In the declarative version, the appearance for a given state is written in exactly one place, and it is total — the `switch` must cover every case or it will not compile. There is no transition in which something could be forgotten, because there are no transitions in your code at all.

In the language of 1.2: **you have written the rows, and you no longer write arrows at all.** The framework works out what changed between the row you described last time and the row you are describing now.

That is the structural claim, and it is worth stating carefully: **the bugs have not been made less likely by discipline; the place they used to live has been removed.**

## 2.3 The analogy: turn-by-turn directions versus a destination

**Imperative UI is a list of directions.** "Left at the lights, third exit, right after the bridge." It works perfectly as long as you start exactly where the author assumed and nothing changes. Miss one turn and every subsequent instruction is wrong — not slightly wrong, *meaninglessly* wrong, because each instruction is relative to the position the previous one was supposed to produce. That is precisely the stale-label bug: one missed mutation and every later assumption about the screen's state is invalid.

**Declarative UI is giving a sat-nav a destination.** You say where you want to be. The device works out, continuously, how to get there from wherever you actually are. Miss a turn and nothing breaks — it simply recomputes. You never specify a manoeuvre, and you never need to know the current position, because the system reads it and does the differencing.

Three places this analogy breaks, and each matters:

**The sat-nav is making decisions; SwiftUI is not.** There is no cleverness in the framework's choice of what to change. It compares the description you just produced against the description from last time and applies the difference mechanically. Calling it "smart" invites you to expect judgement it does not have.

**Recomputation in a sat-nav is free; in SwiftUI it is your budget.** The route is recalculated on a processor doing nothing else. SwiftUI calls your `body` on the main thread inside a frame you have roughly 8–16 ms to produce. Almost every SwiftUI performance problem is "`f` was called more often, or was more expensive, than you thought". Parts 6 and 7 are about controlling exactly that.

**A sat-nav route has no identity to preserve.** Re-routing destroys nothing. Re-describing a view *can* destroy things — the text a user half-typed, a scroll position, an in-flight animation — depending on whether the framework decides the new description refers to the same view as the old one. That decision is called identity, it is the subject of Part 6, and it is the single most common source of genuine SwiftUI bugs.

## 2.4 What you give up

Be clear-eyed about this, because interviewers probe it and because it tells you when to stay in UIKit ([IOS012](../IOS012/revision.md)).

**You lose the handle.** In UIKit you hold a `UILabel` and can ask it anything and tell it anything, at any moment. In SwiftUI there is no object for you to hold — `Text("Hi")` is a value that is thrown away moments after you create it. Anything you wanted to do by reaching for the view must instead be expressed as state the description reads.

**You lose control of timing.** You do not decide when `body` runs. The framework decides, and it may run it far more often than you expect, or coalesce several state changes into one run. Code that assumes "this executes once, now" is wrong.

**You lose easy introspection.** There is no view hierarchy to dump, because the thing on screen is not made of your structs. Debugging shifts from "inspect the object" to "reason about the inputs", with tooling to match (Part 9).

---

# Part 3 — What a `View` really is

This part is where the mental model is won or lost. Almost every SwiftUI misconception comes from importing the UIKit assumption that a view is an object that exists on screen.

## 3.1 The protocol is three lines

```swift
protocol View {
    associatedtype Body: View
    @ViewBuilder var body: Self.Body { get }
}
```

That is essentially the whole public contract. A `View` is a type that can produce another `View`. No `frame`, no `addSubview`, no `layoutSubviews`, no lifecycle callbacks. It is a description that can describe itself in terms of simpler descriptions.

## 3.2 A `View` is a value, not a thing on screen

`Text("Hello")` does not create anything on screen. It creates a small struct holding a string. If you never return it from a `body`, nothing whatsoever happens.

```swift
let t = Text("Hello")      // a value. Nothing is on screen. Nothing was allocated on screen.
```

This is the blueprint-versus-building distinction, and it is the only comparison needed: your struct is the blueprint. The building is made of something else entirely (eventually `CALayer`s and GPU commands — see [IOS013](../IOS013/revision.md)). You never touch the building. You hand over blueprints.

The consequences are worth spelling out, because each one is a UIKit habit that has to go:

- **Creating views is cheap.** They are small structs, usually stack-allocated, with no `init` side effects. Creating a thousand in a loop is a thousand small struct initialisations, not a thousand `UIView` allocations with layers and gesture recognisers attached.
- **Views have no identity of their own.** Two `Text("Hi")` values are indistinguishable. Which on-screen element a description corresponds to is decided by *where it sits in the tree*, not by the value itself — Part 6.
- **Views have no lifecycle.** There is no `viewDidLoad`. The struct you returned from `body` is discarded; next time, a fresh one is created. Anything that must outlive that is stored outside the struct (`@State`, Part 7).
- **`self` is not a thing to capture.** Writing `[weak self]` inside a SwiftUI view's closure is a category error — `self` is a value type with no reference count and nothing to leak.
- **Mutating `self` is forbidden by default,** because `body` is a `get` on a struct. This is not an inconvenience the framework is working around; it is the point. A description that mutated itself while being read would not be a function of state.

## 3.3 The type is the structure

Here is the fact that makes SwiftUI click for most people. Ask Swift what type a trivial body actually has:

```swift
struct Row: View {
    var body: some View {
        HStack {
            Image(systemName: "star")
            Text("Hello")
        }
    }
}
```

The real type of that `body` is:

```
HStack<TupleView<(Image, Text)>>
```

Add a `.padding()` to the `Text` and it becomes:

```
HStack<TupleView<(Image, ModifiedContent<Text, _PaddingLayout>)>>
```

Look at what that means. **The structure of your view tree is encoded in the static type, at compile time.** Not in a runtime graph of objects — in the type. The nesting of the type mirrors the nesting of the braces you wrote.

You can see this yourself:

```swift
print(type(of: Row().body))
// HStack<TupleView<(Image, Text)>>
```

This is why `some View` exists in every SwiftUI signature. Those types get enormous — a real screen's body type can be thousands of characters — and you clearly cannot write them out. `some View` is an **opaque return type**: it tells callers "this returns one specific concrete `View` type, and it is the same type every time, but you do not get to know which." The compiler knows the full type; you are spared writing it.

And that qualifier — *the same type every time* — is load-bearing. It is why this does not compile:

```swift
var body: some View {
    if isLoggedIn { Text("Hi") } else { Button("Log in") {} }   // fine, see Part 4
}

// but this does not:
func makeView(_ flag: Bool) -> some View {
    if flag { return Text("a") } else { return Button("b") {} }  // ERROR
}
```

A plain function returning `some View` must return one type. The `body` case works only because of `@ViewBuilder`, which is Part 4 — and the mechanism it uses is to build a type that contains *both* branches.

## 3.4 Where the recursion stops

`Body` must itself be a `View`, which must have a `Body`, which must be a `View`. That cannot go on forever, so something must terminate it.

The terminator is `Never`:

```swift
extension Never: View {
    var body: Never { fatalError() }  // conceptually
}

struct Text: View {
    typealias Body = Never
}
```

Views whose `Body` is `Never` are **primitive views** — `Text`, `Image`, `Color`, `Divider`, `Spacer`, `Shape`s, and the layout containers. They do not describe themselves in terms of other views; the framework knows how to realise them directly, through private machinery that is not part of the public protocol (see `advanced-reference.md`).

So the real shape of a SwiftUI screen is: *your* composite views describing themselves in terms of other composite views, bottoming out in a tree of primitives the framework can render. When you write `var body: some View`, you are writing one node of that recursion.

The practical payoff: if you ever see a crash in `Never.body` or a "body called on primitive view" message, you have asked a primitive view for a body — almost always by writing `Text("x").body` or conforming something to `View` with `typealias Body = Never` and no renderer behind it.

## 3.5 Checkpoint

Before continuing, these five should feel settled:

1. A `View` is a value describing an appearance, not an object on screen.
2. `body` is a function from the view's inputs to a description.
3. The structure of the description is carried in the static type.
4. `some View` exists because those types are unwritable, and it promises one concrete type.
5. The recursion ends at primitive views whose `Body` is `Never`.

---

# Part 4 — `@ViewBuilder`: how the braces work

The braces in `VStack { Text("a"); Text("b") }` are not a closure body in the ordinary sense. Two statements in a row, no `return`, no commas, and the result is a single value with a composite type. That needs explaining, and the explanation is a general Swift language feature rather than SwiftUI magic.

## 4.1 The problem the braces solve

A normal Swift closure returns one value. `{ Text("a"); Text("b") }` has two expressions and returns nothing useful. For SwiftUI's syntax to work, something must collect those expressions into one value.

That something is a **result builder** — `@resultBuilder`, a Swift language feature (SE-0289, Swift 5.4; SwiftUI shipped with an earlier private version in 2019). A result builder is a type with static methods that the compiler calls to assemble the statements of a marked closure into a single result.

`ViewBuilder` is one such type, declared roughly as:

```swift
@resultBuilder
struct ViewBuilder {
    static func buildBlock() -> EmptyView
    static func buildBlock<C: View>(_ c: C) -> C
    static func buildBlock<C0: View, C1: View>(_ c0: C0, _ c1: C1) -> TupleView<(C0, C1)>
    // ... and so on
}
```

## 4.2 The transformation, written out

This is the single most clarifying exercise in SwiftUI. What you write:

```swift
VStack {
    Image(systemName: "star")
    Text("Hello")
}
```

What the compiler actually produces:

```swift
VStack(content: {
    return ViewBuilder.buildBlock(
        Image(systemName: "star"),
        Text("Hello")
    )
})
// which returns TupleView<(Image, Text)>
// so the whole expression is VStack<TupleView<(Image, Text)>>
```

Nothing was hidden and nothing was dynamic. The braces are sugar for a function call whose arguments are the statements, and `TupleView` is just a struct holding a tuple of views. There is no array, no type erasure, and no runtime collection — which is exactly why the structure ends up in the type.

## 4.3 `if` without `else`: `buildOptional`

```swift
VStack {
    Text("Always")
    if showsBadge {
        Image(systemName: "bell")
    }
}
```

becomes:

```swift
ViewBuilder.buildBlock(
    Text("Always"),
    ViewBuilder.buildOptional(showsBadge ? ViewBuilder.buildBlock(Image(systemName: "bell")) : nil)
)
// type: TupleView<(Text, Optional<Image>)>
```

So an `if` without an `else` produces an `Optional` view, and `Optional` conforms to `View` when its `Wrapped` does. When it is `nil`, nothing is rendered.

(Older SwiftUI/Swift used a method named `buildIf` for this; `buildOptional` is the modern result-builder spelling. You may see either name in articles. The behaviour is the same.)

## 4.4 `if`/`else` and `switch`: `buildEither` and `_ConditionalContent`

```swift
if isLoggedIn {
    ProfileView()
} else {
    LoginView()
}
```

becomes:

```swift
isLoggedIn
    ? ViewBuilder.buildEither(first: ProfileView())
    : ViewBuilder.buildEither(second: LoginView())
// type: _ConditionalContent<ProfileView, LoginView>
```

Stop and look at that type: **`_ConditionalContent<ProfileView, LoginView>` names both branches.** At runtime only one is rendered, but at compile time the type records that this position in the tree is "either a `ProfileView` or a `LoginView`".

This resolves the puzzle from 3.3. A plain function returning `some View` cannot return two different types — but `@ViewBuilder` never does: it returns *one* type, `_ConditionalContent<A, B>`, which happens to hold one of two things. The opaque-type promise is kept.

It also has a consequence that will matter enormously in Part 6: because both branches are in the type, SwiftUI knows the two branches are **different positions in the tree**. Switching from `first` to `second` is not "the same view changed"; it is "that view went away and a different one appeared". That is why state does not survive an `if`/`else` flip.

A `switch` with four cases nests these: `_ConditionalContent<_ConditionalContent<A, B>, _ConditionalContent<C, D>>`. Same mechanism, applied repeatedly.

## 4.5 Why `for` loops do not work, and what `ForEach` is

This compiles nowhere near:

```swift
VStack {
    for item in items {       // ERROR: Closure containing control flow statement
        Text(item.name)       // cannot be used with result builder 'ViewBuilder'
    }
}
```

Result builders *can* support loops — there is a `buildArray` method for exactly that — and **`ViewBuilder` deliberately does not implement it.** This is a design decision, not an oversight, and the reason is the one thread running through this whole document.

A loop producing `[Text]` would give you an array of views. An array has order and count, but its elements have no stable identity: if the collection changes from `[a, b, c]` to `[a, c]`, the framework sees position 1 change from `b` to `c` and position 2 disappear. It would then have to assume the view at position 1 is "the same view, with different content" — destroying `c`'s state and animating the wrong element. With 500 rows it also means re-describing all 500 whenever one changes.

So instead you use `ForEach`, which is not a loop at all — it is **a view that holds a collection and a closure**, and it requires you to say how to identify elements:

```swift
ForEach(items) { item in Text(item.name) }               // items: Identifiable
ForEach(items, id: \.serverID) { item in Text($0.name) } // explicit key path
ForEach(0..<5, id: \.self) { i in Text("\(i)") }         // constant range
```

Because `ForEach` knows each element's identity, it can say precisely "the row with id `b` was removed" — which preserves `c`'s state, animates the correct row out, and lets lazy containers (`LazyVStack`, `List`) build only the rows currently needed.

`ForEach(0..<5)` without an `id:` is a special case: ranges of this form are treated as **constant**, and SwiftUI will warn (and misbehave) if you pass a range whose bounds change. If your count is dynamic, iterate the collection, not an index range.

> **The rule to carry:** `ForEach` exists because identity cannot be inferred from position. Every time you reach for a loop in a builder and are stopped, the framework is asking you the question "which element is which?" — and that question has to be answered for correctness, not just for tidiness.

## 4.6 The ten-view limit

```swift
VStack {
    Text("1"); Text("2"); Text("3"); Text("4"); Text("5")
    Text("6"); Text("7"); Text("8"); Text("9"); Text("10")
    Text("11")   // "Extra arguments at positions #11..."
}
```

`buildBlock` was historically written as a set of hand-rolled overloads for 0 through 10 arguments — ten being an arbitrary stopping point, since each arity needs its own generic signature. Pass eleven and no overload matches.

Three fixes, in order of preference:

```swift
// 1. Extract a subview — almost always the right answer (Part 5).
VStack { HeaderSection(); BodySection(); FooterSection() }

// 2. Group — a transparent container that adds one level of nesting and no layout.
VStack {
    Group { Text("1"); /* ... */ Text("10") }
    Text("11")
}

// 3. A @ViewBuilder computed property, which is just (1) without a new type.
@ViewBuilder private var firstTen: some View { Text("1"); /* ... */ Text("10") }
```

Swift 5.9's variadic generics make a single variable-arity `buildBlock` expressible, and recent SDKs include one, so the hard wall is softer than it used to be on new deployment targets. Do not let that change your behaviour: hitting ten is a reliable signal that a view is doing too much, and splitting it improves compile times (large builder expressions are expensive to type-check) as well as readability.

## 4.7 `@ViewBuilder` is yours to use

`@ViewBuilder` is a public attribute, not internal SwiftUI plumbing. Put it on your own parameters and you get the same brace syntax in your own API:

```swift
struct Card<Content: View>: View {
    private let content: Content

    init(@ViewBuilder content: () -> Content) {
        self.content = content()
    }

    var body: some View {
        content
            .padding(16)
            .background(.background.secondary)
            .clipShape(.rect(cornerRadius: 12))
    }
}

// Call site reads exactly like a built-in container:
Card {
    Text("Title").font(.headline)
    Text("Subtitle").foregroundStyle(.secondary)
}
```

Two details in that snippet that are easy to get wrong:

- **`content` is stored as a concrete generic `Content`, not as a closure or an `AnyView`.** The closure is called once in `init` and the resulting value stored. This keeps the real type — and therefore the structure — visible to the framework.
- **The `@ViewBuilder` goes on the parameter, not the property.** It transforms the caller's braces; the property just holds the result.

The same attribute works on a computed property (`@ViewBuilder var footer: some View`) and on a method (`@ViewBuilder func row(for item: Item) -> some View`), which is how you write helpers that contain conditionals.

---

# Part 5 — Composition: the actual skill

Everything so far was mechanism. This part is the engineering: given a screen, how do you break it up, and what difference does the choice make?

SwiftUI gives you exactly three composition tools. Knowing which one a situation calls for is most of what "good SwiftUI" means.

## 5.1 Tool one: extract a view

The baseline move. A chunk of `body` becomes its own `View` struct:

```swift
struct ProfileHeader: View {
    let profile: Profile
    var body: some View {
        HStack {
            AsyncImage(url: profile.avatarURL)
            VStack(alignment: .leading) {
                Text(profile.name).font(.headline)
                Text(profile.handle).foregroundStyle(.secondary)
            }
        }
    }
}
```

In UIKit, extracting a subview means a new class, a new lifecycle, a new object with a layer, and a measurable cost — so you weigh it. In SwiftUI it is a struct with one stored property. The cost is close enough to zero that readability wins by default.

But there is a second, better reason to extract, and it is not about readability at all.

## 5.2 The distinction that matters: a `struct` is an invalidation boundary

Compare two ways of writing the same screen. First, a computed property:

```swift
struct DashboardView: View {
    @State private var tick = 0
    let profile: Profile

    private var header: some View {       // a computed property
        HStack { Text(profile.name); Image(systemName: "star") }
    }

    var body: some View {
        VStack {
            header
            Text("Ticks: \(tick)")
            Button("Tick") { tick += 1 }
        }
    }
}
```

Second, an extracted struct:

```swift
struct DashboardView: View {
    @State private var tick = 0
    let profile: Profile

    var body: some View {
        VStack {
            ProfileHeader(profile: profile)   // a separate View type
            Text("Ticks: \(tick)")
            Button("Tick") { tick += 1 }
        }
    }
}
```

They render identically. They behave differently when `tick` changes.

In the first version, `header` is a computed property *of `DashboardView`*. It is evaluated as part of evaluating `DashboardView.body`. Tapping the button invalidates `DashboardView`, so `body` runs, so `header`'s code runs too — every time, whether or not `profile` changed.

In the second version, `ProfileHeader` is a node in the tree with its own inputs. Tapping the button re-runs `DashboardView.body`, which produces a new `ProfileHeader(profile: profile)` **value** — but producing that value is a struct initialisation, not a body call. SwiftUI then compares the new `ProfileHeader` value against the previous one, finds its stored properties unchanged, and **does not call its `body` at all**.

> **The rule: `body` calls stop at a view whose inputs did not change.** A separate `struct` creates a place for that comparison to happen. A computed property does not — it is textually part of its parent's body and shares its parent's fate.

So "extract small views" is not a style preference. It is how you scope recomputation. A 600-line `body` is not merely hard to read; it is a single invalidation unit, so *any* state change re-runs all of it.

Two qualifications so you do not over-apply this:

- **The comparison needs comparable inputs.** SwiftUI compares a view's stored properties to decide whether to skip its body, using `Equatable` conformance where available and otherwise a structural comparison it performs itself (the exact mechanism is implementation detail — see `advanced-reference.md`). Stored closures and reference types generally compare as unequal, so a view holding a non-escaping-looking closure parameter may re-render regardless. This is why `EquatableView`/`.equatable()` exists, and why it is a measurement-driven tool rather than something to sprinkle.
- **Re-running `body` is not redrawing.** A skipped body call saves CPU; it does not change what is on screen. Conversely a body call whose result is identical to last time costs you a body call and nothing else. Part 7 separates these two costs properly.

Use a computed property when the content genuinely depends on the same inputs as its parent and splitting it would mean threading six parameters through. Use a `struct` when it has its own small set of inputs — which is most of the time.

## 5.3 Tool two: write a `ViewModifier`

When the repetition is *behaviour applied to arbitrary content* rather than content itself, a view is the wrong shape and a modifier is the right one:

```swift
struct CardStyle: ViewModifier {
    func body(content: Content) -> some View {
        content
            .padding(16)
            .background(.background.secondary)
            .clipShape(.rect(cornerRadius: 12))
            .shadow(radius: 2, y: 1)
    }
}

extension View {
    func cardStyle() -> some View { modifier(CardStyle()) }
}

// usage
Text("Hello").cardStyle()
VStack { /* anything */ }.cardStyle()
```

`ViewModifier` is the same idea as `View`, one level up: a function from a view to a view. `content` is an opaque stand-in for whatever it was applied to.

The `extension View` part is not decoration. It is what makes your modifier chain like a built-in one, and it lets you change the implementation (swap the modifier for a different one, add a parameter with a default) without touching call sites.

**The crucial thing to understand about modifiers** — and it is the point most people miss for a long time — is that they do not mutate anything. `.padding()` does not set a property on `Text`. It **wraps** it:

```swift
Text("Hi").padding()
// type: ModifiedContent<Text, _PaddingLayout>
```

A modifier returns a *new view that contains the old one*. Which means modifier order is tree structure, and tree structure is semantics:

```swift
Text("Hi").padding().background(.red)   // red extends under the padding
Text("Hi").background(.red).padding()   // red hugs the text; padding is outside it
```

Both are `ModifiedContent<ModifiedContent<Text, _>, _>` — just nested in opposite orders. Nothing is "applied to the text"; one view is inside the other. Once you see modifiers as wrappers, the entire family of "why does the order of `.frame` and `.padding` matter" questions becomes arithmetic rather than mystery, and Part 8 makes it precise.

## 5.4 Tool three: write a generic container

When the thing you are factoring out is *structure that takes content*, you need a generic view with a `@ViewBuilder` parameter — `Card` from 4.7. This is the tool for sidebars, sheets with standard chrome, labelled form rows, and anything where you own the frame and the caller owns the filling.

Two patterns worth having ready:

```swift
// Multiple content slots, each its own generic parameter.
struct Banner<Title: View, Actions: View>: View {
    @ViewBuilder var title: Title
    @ViewBuilder var actions: Actions      // Swift 5.9+: @ViewBuilder on a stored property

    var body: some View {
        HStack { title; Spacer(); actions }
    }
}

// Content parameterised by data the container owns.
struct Paged<Data: RandomAccessCollection, Row: View>: View where Data.Element: Identifiable {
    let data: Data
    @ViewBuilder let row: (Data.Element) -> Row

    var body: some View {
        TabView {
            ForEach(data) { row($0) }
        }
        .tabViewStyle(.page)
    }
}
```

Note the second one stores the closure rather than its result, because it must be called once per element. That is the legitimate case for holding a `@ViewBuilder` closure; holding one when you only need the value once (as in `Card`) just defers work for no benefit.

## 5.5 `AnyView`, and why it is the exception

`AnyView` erases a view's type:

```swift
let views: [AnyView] = [AnyView(Text("a")), AnyView(Image(systemName: "star"))]
```

It exists because sometimes you genuinely need a heterogeneous collection or a stored `View` of unknown type. It is also the one tool in this file you should reach for last, and the reason follows directly from Part 3.

The structure of a SwiftUI tree lives in the static type. `AnyView` throws that away. So when SwiftUI sees an `AnyView` whose contents changed, it cannot compare types to decide "same kind of view, update it" versus "different view, replace it" — the type is `AnyView` in both cases. It must behave conservatively: tear down what was there and build the new content fresh. That costs the old subtree's `@State`, its animations, and the cheap-update path.

Alternatives, in order:

```swift
// 1. @ViewBuilder with if/else — produces _ConditionalContent, keeps both types.
@ViewBuilder var content: some View {
    if isCompact { CompactRow(item: item) } else { WideRow(item: item) }
}

// 2. A generic parameter — push the decision to the caller.
struct Wrapper<Content: View>: View { let content: Content }

// 3. Group, when you only need to apply a modifier to a conditional block.
Group { if a { A() } else { B() } }.padding()
```

Legitimate uses remain: a router or coordinator that stores destinations of unrelated types, a plugin system, a cache of pre-built views, and breaking a pathological type-checker blow-up in a very large body. In those cases use it deliberately and locally — `AnyView` at the leaves of a decision is far cheaper than `AnyView` wrapping a whole screen.

## 5.6 Checkpoint — composition in one table

| You are factoring out… | Tool | Shape |
|---|---|---|
| A region of the screen with its own inputs | A `View` struct | `struct Header: View` |
| Styling or behaviour applied to arbitrary content | A `ViewModifier` + `extension View` | `content.padding()…` |
| Structure that surrounds caller-supplied content | A generic view with `@ViewBuilder` | `init(@ViewBuilder content:)` |
| A conditional between two shapes | `@ViewBuilder` / `Group`, not `AnyView` | `_ConditionalContent` |
| A truly heterogeneous stored collection | `AnyView`, deliberately and at the leaves | `[AnyView]` |

---

# Part 6 — Identity: the thing that actually matters

Here is the part that turns "I write SwiftUI" into "I can debug SwiftUI". Nearly every genuinely confusing SwiftUI behaviour — vanishing `@State`, animations that jump instead of slide, a `TextField` that loses what the user typed, a scroll position that resets — is one question: **did SwiftUI think this was the same view, or a different one?**

## 6.1 The problem identity solves

Your `body` runs. It produces a tree of values. The previous run also produced a tree of values. SwiftUI must now decide, for every node in the new tree, whether it corresponds to a node in the old tree.

If it corresponds: that is the *same view*, so keep its state, and animate its properties from the old values to the new ones.

If it does not: that is a *different view*, so tear down the old one (losing its state, running its `onDisappear`, applying its removal transition) and build the new one fresh (running `onAppear`, applying its insertion transition).

There is no third option, and the decision is not a heuristic you can override case by case. It follows from two kinds of identity.

## 6.2 Structural identity

By default, a view's identity is **its position in the view tree, together with its type**. No names, no keys — just "the second child of the `VStack` that is the body of `ProfileView`, and it is a `Text`".

This is why the type-level structure from Part 3 matters so much. The type *is* the position description. `HStack<TupleView<(Image, Text)>>` says the `Image` is at position 0 and the `Text` at position 1, permanently, for as long as that `HStack` exists at that place in the tree.

Structural identity is why this works with no effort from you:

```swift
Text(verbatim: name)      // name changes from "Ann" to "Bea"
```

Same position, same type, so same view — SwiftUI updates the string in place. Nothing is created or destroyed.

## 6.3 The `if`/`else` trap

Now the consequence that bites everyone. These two look equivalent and are not:

```swift
// Version A — two identities
if isExpanded {
    DetailPane(item: item).frame(height: 300)
} else {
    DetailPane(item: item).frame(height: 80)
}

// Version B — one identity
DetailPane(item: item).frame(height: isExpanded ? 300 : 80)
```

Version A desugars to `_ConditionalContent<A, B>` (Part 4.4). The two branches are **different positions in the tree**. Toggling `isExpanded` therefore destroys the first `DetailPane` and creates a second one. Everything that lived in the first one goes with it: its `@State`, its `@StateObject`, its in-flight `.task`, the text in any `TextField` inside it, its scroll offset. And because it is a removal plus an insertion, you get a fade or a transition, never a smooth height animation — there is nothing to interpolate between, because the old view no longer exists.

Version B has one `DetailPane` at one position. Toggling changes the value of a parameter on a view that persists. State survives, and `.animation` has two heights to interpolate, so you get the smooth resize you expected.

> **The rule: express a change of *appearance* as a change of *value* on one view, not as a choice between two views.** Reach for `if`/`else` when the two states are genuinely different things; reach for a modifier parameter when they are the same thing looking different.

The same trap in its other common disguises:

```swift
// Loses state every time the flag flips
if useGrid { GridLayoutView(items: items) } else { ListLayoutView(items: items) }
// ^ here it is probably correct: these really are two different views.

// Almost always a bug: the "same" view in both branches
if isLoading { ContentView().opacity(0.5) } else { ContentView() }
// fix:
ContentView().opacity(isLoading ? 0.5 : 1)
```

## 6.4 Explicit identity

Sometimes position is not enough, and you supply identity yourself. There are two mechanisms.

**`ForEach` identity** — covered in 4.5. The `id` tells SwiftUI which element is which across updates, so insertions, deletions and reorderings are tracked precisely rather than inferred from index.

The classic bug here:

```swift
ForEach(items, id: \.self) { … }        // items are structs that change when edited
```

If `id` is derived from the element's *contents*, then editing an element changes its identity. SwiftUI sees the old item vanish and a new item appear: state lost, insert/remove animation instead of an update. Use a stable identifier — a server ID, a `UUID` created once and stored — and never one computed from mutable data. `id: \.self` is safe for genuinely immutable values (a `String` in a static list, an `Int` in a constant range) and dangerous for anything editable.

**`.id(_:)`** — attaches an explicit identity to any view:

```swift
ContentView().id(selectedTabID)
```

When the value passed to `.id` changes, SwiftUI treats it as a *different view* — full teardown and rebuild. That sounds like only a hazard, and it is also a legitimate tool: `.id()` is the idiomatic way to deliberately reset a subtree. Changing accounts and want the whole profile screen rebuilt from scratch, with every nested `@State` cleared? `.id(account.id)` does exactly that in one line.

Two cautions:

- `.id()` is a sledgehammer. Everything below it is destroyed, including scroll positions and in-flight tasks you may not have thought about.
- `.id()` whose value changes every time `body` runs (a `UUID()` written inline, a `Date()`) rebuilds the subtree on every update. This is a real and frequently-shipped performance bug.

`.id()` also serves a second, unrelated purpose as a scroll target for `ScrollViewReader.scrollTo(_:)`. Same modifier, same identity value, different consumer.

## 6.5 What identity controls, in full

Worth memorising as a list, because interview answers about "weird SwiftUI behaviour" almost always reduce to one of these:

| Identity decision | Consequence |
|---|---|
| Same identity | `@State`, `@StateObject` and `@FocusState` persist; `.task`/`.onAppear` do not re-run; property changes animate by interpolation |
| New identity | State is reinitialised; `onDisappear` then `onAppear` run; `.task` is cancelled and restarted; change is a transition (insert/remove), not an interpolation |

So: "my `@State` keeps resetting" means you created a new identity. "My animation jumps instead of sliding" means you created a new identity. "My `.task` runs twice" means you created a new identity. One cause, three symptoms.

## 6.6 Lifetime, dependencies, identity — three different words

These get used interchangeably and should not be:

- **Identity** — *which* view this is. Determined by structure or by `.id`/`ForEach(id:)`.
- **Lifetime** — *how long* that identity exists, and therefore how long its `@State` lives. A consequence of identity.
- **Dependencies** — *what inputs* a view reads, and therefore what makes its `body` re-run. Independent of identity: a view can keep its identity while re-running `body` a hundred times.

Mixing them up produces the most common wrong mental model in SwiftUI: "my body ran, so my view was recreated, so my state is gone." It was not, and it is not. Body runs are frequent and cheap and change no identity at all; identity changes are rare, deliberate, and destructive. Part 7 is about the first; this part was about the second.

---

# Part 7 — The update cycle: what happens when state changes

You now know what a view is, how the braces build one, how to compose them, and how identity decides what persists. The remaining question is mechanical: you mutate a `@State` and something happens. What, exactly, and in what order?

(Full treatment of the state property wrappers themselves — `@State` versus `@Binding` versus `@Observable` versus `@Environment`, and how to choose — belongs to [IOS043](../IOS043/revision.md). Here we need only enough to explain the cycle.)

## 7.1 Where state actually lives

`@State` looks like a stored property of your struct. It is not:

```swift
struct CounterView: View {
    @State private var count = 0     // the Int does NOT live in this struct
    var body: some View {
        Button("Tapped \(count)") { count += 1 }
    }
}
```

`@State` is a property wrapper. The struct stores a `State<Int>`, which is a small handle; the `Int` itself is stored by the framework, in storage attached to **this view's identity**, outside your value. That is what makes it survive — your struct is created and discarded constantly (Part 3), so nothing kept inside it could last.

Three consequences that drop out immediately:

- `@State` must be initialised with a default, because SwiftUI needs a value the first time that identity appears.
- Writing to `@State` from a view's `init` is meaningless — the storage does not exist yet.
- When identity changes (Part 6), the storage is thrown away and the default used again. That *is* the "state resets" bug, now fully explained.

## 7.2 Dependency tracking

When `body` runs and **reads** `count`, the framework records that this view depends on that storage. Nothing is registered by declaring `@State`; the dependency is created by the read, during the body call.

This is why dependencies are per-view and automatic, and it is why you cannot reason about invalidation by looking at declarations alone — you have to look at what each body actually reads. A view that declares three `@State` properties but reads one in `body` depends on one.

## 7.3 The cycle, in order

Mutate the state and this happens:

```
1. count += 1
      → the write goes to framework-managed storage for this identity

2. SwiftUI marks every view that READ that storage as invalid (dirty)
      → not the whole screen; just the recorded dependents

3. The change is scheduled, not applied
      → coalesced into the current transaction / next update pass.
        Ten writes in one turn of the run loop produce ONE update.

4. On the update pass, each dirty view's `body` is called
      → producing new description VALUES

5. Child views are compared to their previous values
      → inputs unchanged  → child's body is NOT called (Part 5.2); its subtree is skipped
      → inputs changed    → recurse into step 4 for that child

6. The resulting value tree is reconciled against the previous tree using identity
      → same identity → update in place, interpolate animatable properties
      → new identity  → teardown + build, run transitions

7. Layout runs over what changed (Part 8)

8. The result is committed to the render layer
      → CALayers / display lists / GPU commands — see IOS013 and advanced-reference.md
```

Two facts from that sequence are worth pulling out and keeping.

**Updates are coalesced.** Steps 2–3 mean a burst of state writes produces one `body` pass, not one per write. You do not need to batch changes yourself, and you cannot observe the intermediate states.

**A `body` call is not a redraw.** Steps 4 and 8 are far apart. `body` produces values; most of those values turn out to be equal to last time; nothing reaches the screen for those. So "my body ran 40 times" is a CPU observation, and "my screen re-rendered 40 times" is a different claim that does not follow from it. Keeping these separate is what lets you profile SwiftUI sensibly instead of chasing body counts.

## 7.4 `body` must be a pure function

This is the one hard rule of the whole model, and it follows from everything above: `body` is called at times you do not control, as often as the framework likes, and possibly for views that are never shown.

Therefore `body` must read its inputs and return a description. Nothing else.

```swift
var body: some View {
    // ALL WRONG

    // 1. Side effect: runs an unknown number of times, possibly off-screen.
    analytics.log("profile_viewed")

    // 2. Mutation: the description changes what it describes. Undefined.
    viewModel.hasAppeared = true

    // 3. Non-determinism: a new value each run, so nothing can be compared or animated.
    let shade = Color(hue: .random(in: 0...1), saturation: 1, brightness: 1)

    // 4. Expensive work: on the main thread, inside your frame budget.
    let sorted = items.sorted { $0.score > $1.score }

    // 5. Unstable identity: a new UUID every run rebuilds the subtree every update.
    return Row().id(UUID())
}
```

Where each of those belongs instead:

```swift
.onAppear { analytics.log("profile_viewed") }   // once per appearance of this identity
.task { await viewModel.load() }                // async work, cancelled on disappear
.onChange(of: query) { _, new in … }            // react to a specific change
```

…and expensive derivations belong outside `body` entirely: computed once in the model, cached, or produced on a background actor and stored as state ([IOS025](../IOS025/revision.md), [IOS026](../IOS026/revision.md)).

A diagnostic habit worth adopting: `print` inside `body` is misleading rather than helpful, because body runs do not correspond to anything the user saw. Use `Self._printChanges()` (iOS 15+) instead — it names *which input* caused this body call, which is the question you actually have:

```swift
var body: some View {
    Self._printChanges()     // prints e.g. "ProfileView: @self, _count changed."
    return content
}
```

## 7.5 Why this design, and what it costs

The honest trade, stated the way you would state it in an interview:

**What the framework gets.** Because `body` is pure and views are values, the framework is free to call `body` whenever it likes, discard the result, call it speculatively, compare results, and skip subtrees. That freedom is exactly what makes "describe the whole screen for this state" affordable. The purity requirement is not pedantry; it is the price of the framework being allowed to recompute.

**What you pay.** You give up knowing when your code runs. Any logic whose correctness depends on running once, or at a particular moment, has to be moved out of the description and into an explicit lifecycle or reaction modifier. In exchange, the entire category of "screen is in an impossible state because a transition was missed" (Part 1) ceases to exist.

---

# Part 8 — Layout, because composition is layout

Composition in SwiftUI is not just about where code lives; nesting views *is* how layout is expressed. So you cannot claim to understand composition without understanding what happens to space as it travels down the tree.

## 8.1 The three-step protocol

SwiftUI's layout is a conversation, repeated at every level of the tree:

1. **The parent proposes a size.** "You may have 320 × 480." A proposal is a `ProposedViewSize` whose width and height are each either a number, `nil` (meaning "no preference — tell me your ideal"), or `.infinity`.
2. **The child chooses its own size.** It may take all of the proposal, part of it, or more than it. **The parent cannot override this.** A `Text` takes the width it needs for its content, up to the proposal, and then the height required for however many lines result.
3. **The parent places the child** within its own bounds, having been told the child's chosen size.

Compare with Auto Layout ([IOS008](../IOS008/revision.md)), where you declare constraints into a global system and a solver computes a consistent assignment for every view at once — and reports conflicts when no assignment exists. SwiftUI has no solver and no global system: it is a single recursive top-down pass of proposals and bottom-up replies. Which is why **SwiftUI layout cannot have conflicting constraints** — there are no constraints — and why it also cannot express "these two unrelated views in different subtrees must be the same width" without extra machinery (alignment guides, `matchedGeometryEffect`, or the `Layout` protocol).

## 8.2 `.frame` does not set a frame

The single most important consequence of "modifiers wrap" (Part 5.3):

```swift
Text("Hello").frame(width: 200, height: 100)
// ModifiedContent<Text, _FrameLayout>
```

You have not set the text's size. You have created a **new view, 200 × 100, that proposes 200 × 100 to the `Text` inside it and centres whatever size the text chooses.** The `Text` is still free to be smaller. If you add a border you can see this directly:

```swift
Text("Hi")
    .border(.red)                        // hugs the text — this is the Text's own size
    .frame(width: 200, height: 100)
    .border(.blue)                       // 200×100 — this is the frame view's size
```

Two red-and-blue rectangles of different sizes, which is unambiguous evidence that these are two views, not one view with properties.

Everything else about modifier order follows from the same reading. `.padding()` makes a view that proposes *less* space to its child and reports a *larger* size to its parent. `.background()` makes a view that sizes itself to its primary content and then draws the secondary content behind it at that size. So:

```swift
Text("Hi").padding().background(.red)    // background sized to (text + padding) → red includes padding
Text("Hi").background(.red).padding()    // background sized to text → padding is outside the red
```

No special rules. Just: which view is inside which.

## 8.3 How stacks divide space

A `VStack` or `HStack` has to split a finite proposal among children that each want some of it. The behaviour you need to be able to predict:

- The stack subtracts spacing, then offers the remaining space to children in order of **increasing flexibility** — rigid children (`Image` at natural size, a fixed `.frame`) are sized first and take what they need; flexible children (`Text`, `Spacer`, `Color`, `.frame(maxWidth: .infinity)`) divide what is left.
- `layoutPriority(_:)` changes the order in which children get to choose, which is how you resolve "the wrong label is the one that truncated".
- `Spacer()` is a view that takes all the space offered to it, which is why it pushes siblings apart.
- `fixedSize()` makes a view ignore the proposal in one or both axes and take its ideal size — the usual fix for a `Text` that has been squeezed into truncation by a stingy parent.
- `GeometryReader` is **greedy**: it accepts the entire proposal regardless of its content, then reports that geometry to its closure. Putting one inside a stack to measure a child therefore changes the layout it was meant to observe. Reach for it last; on iOS 16+ prefer `ViewThatFits`, the `Layout` protocol, or `onGeometryChange`/anchor preferences for measurement.

When none of that is enough, iOS 16's `Layout` protocol lets you write a container with your own `sizeThatFits` and `placeSubviews` — the same two steps as above, now implemented by you. That is the supported escape hatch, and its existence is a good sign: the layout system is a public contract, not a private algorithm you have to trick.

---

# Part 9 — Where the model leaks

You now hold the model, so it is safe to complicate it. Five places the neat story in Parts 2–8 is not the whole truth.

**"`body` is cheap" is an assumption you can violate.** The framework's licence to call `body` freely rests on `body` being a fast, pure description. Put a `sorted()` over 10,000 elements, a date formatter construction, a JSON decode, or an image resize in there and you have made the framework's core strategy into a per-frame cost. The model does not protect you from this; it depends on you not doing it.

**Diffing is work, and your state's shape determines how much.** Reconciliation is proportional to the tree being compared. A 5,000-row `VStack` builds and compares 5,000 nodes; `LazyVStack` and `List` build only what is near the viewport, which is the single biggest performance decision in most SwiftUI screens. Similarly, state granularity matters: one `@Observable` object whose every property change invalidates one enormous view is a worse design than several small views each depending on less.

**You cannot inspect the result the way you can inspect UIKit.** There is no hierarchy of your structs on screen to walk. Xcode's view debugger shows the *rendered* result (hosting views, layers, and a flattened display structure), not your view tree — so debugging shifts to reasoning about inputs, plus three specific tools: `Self._printChanges()` for why a body ran, the SwiftUI template in Instruments (body and property lanes, plus Core Animation commits) for where time goes, and Xcode Previews for isolating a view with hand-made inputs.

**Modifiers are not uniformly cheap or uniformly ordered.** Most are plain wrappers, but some are *not* layout-neutral (`.frame`, `.padding`, `.fixedSize`), some change how children are drawn rather than sized (`.clipped`, `.drawingGroup`), and a few are conceptually applied to a whole subtree rather than one node (`.environment`, `.animation`, `.transaction`). "Order matters" is true, but the *reason* it matters differs by modifier, and the way to find out is the border trick from 8.2 rather than a remembered list.

**SwiftUI is not always the right answer.** Views with highly custom text interaction, complex gesture arbitration, very large non-lazy data grids, camera and media pipelines, and anything requiring exact control of a `UIScrollView`'s behaviour still have better UIKit answers. The supported move is not to fight SwiftUI but to host the UIKit view inside it, which is [IOS012](../IOS012/revision.md)'s subject. Knowing where that line currently is — and that it moves every September — is itself a senior signal.

None of this makes the model wrong. Parts 2–8 are how SwiftUI actually works. These five are the places where knowing *only* the model leads you to be surprised, and a model you know the edges of is worth far more than one you believe uncritically.

---

# Part 10 — What to take away

In the order you would explain it to someone else:

**Imperative UI makes you maintain transitions.** Your states are the *rows* of a table ("loaded means: spinner off, name on, error off, retry off"), but that table appears nowhere in the code — what you write are instruction blocks, each an *arrow between rows*. Rows grow by one, arrows by the square. The screen's appearance is therefore nowhere in the code; it is the residue of every mutation since launch. The bug class that follows — stale labels, leftover spinners, wrong state after retry — is always "one arrow forgot to reset one property", the bug is a **missing line**, and no compiler can flag a line that is not there.

> **Imperative: you write the arrows and hope they are complete. Declarative: you write the rows, and the arrows are computed for you.**

**Declarative UI makes you maintain states.** `UI = f(state)`. You write one total description per state; the framework computes the difference. The bugs do not get rarer; the place they lived is gone. The cost is that you no longer control when your code runs or hold a handle to anything on screen.

**A `View` is a value, not an object on screen.** A struct, cheap to create, immediately discarded, with no lifecycle and no identity of its own. The structure of the tree lives in its **static type** — `HStack<TupleView<(Image, Text)>>` — which is why `some View` exists and why type erasure is expensive. The recursion ends at primitive views whose `Body` is `Never`.

**`@ViewBuilder` is a result builder, not magic.** Braces become `buildBlock` calls producing `TupleView`. `if`/`else` becomes `_ConditionalContent<A, B>`, which names *both* branches — that is why opaque return types still work, and why flipping between branches changes identity. `for` loops are deliberately unsupported, because an array of views has no identity; `ForEach` exists to make you answer "which element is which?".

**Composition has exactly three tools:** extract a `View` struct, write a `ViewModifier`, write a generic container with a `@ViewBuilder` parameter. Extracting a struct is not a style choice — **a struct is an invalidation boundary**, so `body` calls stop at a view whose inputs did not change, while a computed property shares its parent's fate. Modifiers **wrap** rather than mutate, so modifier order is tree structure and tree structure is semantics.

**Identity decides what persists.** Position-plus-type by default; `.id()` and `ForEach(id:)` explicitly. Same identity means state survives and changes interpolate; new identity means teardown, rebuild, lost state and a transition instead of an animation. Vanishing `@State`, jumping animations and double-running `.task`s are three symptoms of one cause. Express a change of appearance as a change of value on one view, not a choice between two views.

**The cycle is: write → invalidate recorded dependents → coalesce → call dirty bodies → skip unchanged children → reconcile by identity → layout → commit.** A `body` call is not a redraw, and `body` must be a pure function of its inputs, because the framework's freedom to recompute is what makes the whole model affordable.

**Layout is parent proposes, child chooses, parent places** — no solver, no constraints, and therefore no conflicts, but also no cross-subtree relationships without extra machinery. `.frame` does not set a frame; it adds a view that proposes one.

**And know the edges:** `body` is only cheap if you keep it cheap, diffing cost scales with the tree you build (hence `Lazy` containers), introspection is reasoning-about-inputs rather than inspecting-objects, and some screens are still better in UIKit.
