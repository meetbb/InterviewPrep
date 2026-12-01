# SwiftUI Navigation and State Driven Routing — From the Beginning

This file assumes you have shipped UIKit navigation and have either never used `NavigationStack` or have used it without knowing why its API looks the way it does. It builds up from one thing you have definitely written, and nothing is assumed along the way. Read it top to bottom; each part needs the one before it.

Prerequisite: [IOS007](../IOS007/revision.md) (declarative views, `@ViewBuilder`, identity — this file is that model applied to *where the user is*).

Companions, deliberately not duplicated here: [IOS004](../IOS004/revision.md) (UIKit navigation and presentation mechanics) and [IOS005](../IOS005/revision.md) (how a URL reaches your app at all — associated domains, the four delivery callbacks, parsing and security). This file starts where [IOS005](../IOS005/revision.md) §4.1 ends: you are holding a typed intent, and now you must *be* somewhere.

---

# Part 1 — The problem

## 1.1 Start with something you have already written

A UIKit app with a product catalogue. Navigation looks like this:

```swift
// In the category list
func tableView(_ tv: UITableView, didSelectRowAt indexPath: IndexPath) {
    let category = categories[indexPath.row]
    let vc = ProductListViewController(categoryID: category.id)
    navigationController?.pushViewController(vc, animated: true)
}

// In the product list
func tableView(_ tv: UITableView, didSelectRowAt indexPath: IndexPath) {
    let product = products[indexPath.row]
    let vc = ProductDetailViewController(productID: product.id)
    navigationController?.pushViewController(vc, animated: true)
}
```

Fine. Now a push notification arrives and you must land the user on a specific product, two levels deep, from a cold launch. The handler ends up looking something like this — and if you have shipped this feature, you have written something close:

```swift
func handleDeepLink(categoryID: String, productID: String) {
    guard let nav = window?.rootViewController as? UINavigationController else { return }
    nav.popToRootViewController(animated: false)

    let list = ProductListViewController(categoryID: categoryID)
    nav.pushViewController(list, animated: false)

    // The detail screen needs data the list was going to load.
    DispatchQueue.main.asyncAfter(deadline: .now() + 0.3) {
        let detail = ProductDetailViewController(productID: productID)
        nav.pushViewController(detail, animated: false)
    }
}
```

Everything wrong with that function is worth naming, because `NavigationStack` is a direct response to it: it reaches into the view hierarchy and casts, it replays the user's journey as a sequence of imperative pushes, it cannot express "be here" except as "do these things in this order", and the `asyncAfter` is a timing guess standing in for a missing piece of information.

## 1.2 The actual problem: your model does not know where the user is

Be precise about the defect, because the obvious statement of it is wrong.

The obvious statement is "UIKit has no navigation state." That is false. `UINavigationController` has a perfectly good `viewControllers` array, and you can assign to it wholesale — `nav.setViewControllers([list, detail], animated: false)` is the correct version of the function above, and [IOS004](../IOS004/revision.md) §2 makes the point that the stack *is* the state. So the problem is not an absence of state.

The problem is **what that state is made of**:

```swift
nav.viewControllers   // [UIViewController] — live objects, each with a view,
                      // a layer tree, child controllers and a parent pointer
```

The stack holds **view controllers** — heavy reference objects, each constructed by you and then owned by UIKit. Four consequences follow, and all four are the reason this concept exists:

**You cannot store it.** "The user is on product 42 inside category 7" is a sentence about two strings. But the thing holding that fact is an array of objects with views and layers. To save it you must invent a parallel representation, write the mapping by hand, and keep the two in sync — which is exactly what `encodeRestorableState` and `NSUserActivity` are, and why nobody enjoys them.

**You cannot compare it.** There is no useful `==` on two navigation stacks. So "did we end up where the deep link intended?" is not a question you can ask in code, which means it is not a question you can write a test for.

**You cannot construct it without building the screens.** To be two levels deep you must instantiate both view controllers, which means both must be constructible *now*, which is why the function above needed `asyncAfter` — the detail screen wanted data the list screen had not fetched yet. The heaviness of the state is what forced a timing guess.

**And in the common style, your model is not told at all.** Each `pushViewController` call sits in a delegate method in a view controller. Nothing in your model layer learns that it happened. Ask "where is the user?" and the only honest answer is "walk the view hierarchy and find out".

> **The diagnosis: the user's location is represented as a pile of live objects owned by the framework, rather than as a value owned by you.** Everything you want to do with a location — save it, compare it, test it, receive it from a URL, hand it to another device — is a thing you can do with a value and cannot do with a pile of objects.

Compare with [IOS007](../IOS007/revision.md) Part 1, where the screen's *appearance* was the residue of every mutation since launch. This is the same defect one level up: the user's *location* is the residue of every push and pop since launch.

## 1.3 Why this is worth your time

**Deep linking stops being a special case.** In the imperative model, "arrive at a screen normally" and "arrive by link" are two different code paths, and the second one is the one with the `asyncAfter` in it. In the state-driven model they are the same path: something sets the location. Most deep-link bugs are the gap between those two paths, and the gap closes.

**Navigation becomes testable without a UI test.** `router.open(url)` then `XCTAssertEqual(router.path, [.category("7"), .product("42")])` is a unit test that runs in milliseconds. That assertion is impossible to write against a stack of view controllers, which is why UIKit navigation is usually only covered by slow, flaky XCUITests.

**State restoration becomes nearly free** rather than a project. An array of small `Codable` values is something you can write to disk in one line ([IOS003](../IOS003/revision.md)).

**You can explain the API's shape instead of fighting it.** Why is there a `navigationDestination(for:)` separate from the link? Why did `NavigationView` need a `Bool` per screen? Why does `NavigationLink(value:)` do nothing outside a stack? All three are consequences of one design decision, and Part 3 makes it visible.

---

# Part 2 — Navigation as state

## 2.1 The reformulation

Imperative navigation: *you own the transitions.* `push`, `pop`, `popToRoot` — instructions that move the user from one place to another.

State-driven navigation: *you own the location.* You hold a value describing where the user is; the framework works out which screens that implies and what to animate.

```swift
@State private var path: [Route] = []

NavigationStack(path: $path) {
    CategoryList()
        .navigationDestination(for: Route.self) { route in
            switch route {
            case .category(let id): ProductList(categoryID: id)
            case .product(let id):  ProductDetail(productID: id)
            }
        }
}
```

> **The equation, inherited from [IOS007](../IOS007/revision.md):** if `UI = f(state)`, then navigation is just the part of `state` that says where you are. `screens = f(path)`.

And every navigation operation becomes an operation on an array:

| Operation | Imperative | State-driven |
|---|---|---|
| Push | `nav.pushViewController(vc, animated: true)` | `path.append(.product("42"))` |
| Pop | `nav.popViewController(animated: true)` | `path.removeLast()` |
| Pop to root | `nav.popToRootViewController(animated: true)` | `path.removeAll()` |
| Pop two | `nav.popToViewController(target, animated: true)` | `path.removeLast(2)` |
| Replace the stack | `nav.setViewControllers([a, b], animated: false)` | `path = [.category("7"), .product("42")]` |
| Deep link, two deep | the function in 1.1 | **the line above** |

That last row is the whole concept. The feature that needed a cast, a `popToRoot`, two constructions and a 300 ms timing guess is one assignment to an array of two small values.

## 2.2 The analogy: a browser's address bar

A web browser holds your location as **text**. The page you see is a function of that text, and the back button is a function of a list of previous texts.

Four things follow in the browser, and all four are the things you want and could not have:

- **You can read where you are.** Glance at the bar. (Ask your model for `path`.)
- **You can type a location and arrive there,** without visiting the intervening pages. No page has to "push" you there. (Assign the array.)
- **You can send it to someone,** and they arrive at the same place. (A deep link, or Handoff.)
- **You can restore it.** Reopen the browser and the tabs come back, because the thing to save was short text. (`Codable` path.)

**Where the analogy breaks, and each break teaches something:**

**There is no canonical text form of a SwiftUI path.** A browser's state representation *is* the URL, and that is why the web got deep linking for free. In your app, `[Route]` and the URL format are two separate representations, and **you own the function between them** — which is Part 6, and which is why URL parsing is a thing you write and test rather than a thing you get.

**A browser has one history; your app has several.** Each tab in a `TabView` has its own stack, a sheet is not on any stack, and an iPad split view is not a stack at all. The analogy covers a single `NavigationStack`; Part 7 is about the fact that real apps have more than one axis of "where am I".

**The browser's back button is the only consumer; yours is not.** In an app, the same location may be reached by a tap, a link, a notification, a restored session, or a Handoff payload. The value-based design matters *because* there are five producers, not one.

## 2.3 What this does not change

Be clear about the limit, because the enthusiasm is easy to overrun. `NavigationStack` changes **who owns the record of where the user is**. It does not change what the screens are, how they are laid out, or how the push is animated. Underneath, a UIKit-shaped navigation container is still doing the work, and the transition you see is the system's. Part 10 is where that matters.

---

# Part 3 — The history: `NavigationView`, and why it was replaced

Skipping this part is tempting and a mistake. Every strange-looking corner of `NavigationStack`'s API is an answer to a specific `NavigationView` failure, and interviewers at senior level ask about the migration precisely because it separates people who learned the API from people who understand the problem.

## 3.1 What iOS 13–15 gave you

Two ways to navigate. A link with a destination:

```swift
NavigationView {
    List(categories) { category in
        NavigationLink(destination: ProductList(categoryID: category.id)) {
            Text(category.name)
        }
    }
}
```

…and, for programmatic control, a link driven by a `Bool` or a selection:

```swift
@State private var showsDetail = false

NavigationLink(destination: ProductDetail(), isActive: $showsDetail) { EmptyView() }
Button("Go") { showsDetail = true }
```

## 3.2 The four failures

**One `Bool` per screen, and no value for the stack.** Where the user is was spread across a `Bool` here, a `tag`/`selection` pair there — each living in whichever view declared the link. There was no expression anywhere in your program whose value was "the stack". So you could not save it, compare it, or construct it.

**Programmatic depth required nesting, and the nesting was fragile.** To land three deep you set `showsA = true`, and then the A screen had to set `showsB = true`, and then B had to set `showsC = true` — each one only able to run after the previous screen existed. That is the `asyncAfter` from 1.1 reappearing in declarative clothing. Chained `isActive` bindings across nested views were also the single most notorious source of iOS 14-era bugs: links that fired twice, popped unexpectedly, or silently refused to activate.

**Destinations were built eagerly.** `NavigationLink(destination: ProductDetail(productID: id))` constructs the destination *value* as part of the row's `body`, before the user taps. For a `List` of 500 rows, that is 500 destination views initialised to show one. With a destination whose `init` did real work, this was a measurable scrolling problem — and a symptom of the deeper issue in [IOS007](../IOS007/revision.md) terms: the destination was in the tree when it should have been a *description of what to build on demand*.

**"Pop to root" had no expression.** The idiom was to change the `NavigationView`'s `.id()` and force the whole subtree to be rebuilt ([IOS007](../IOS007/revision.md) 6.4) — which worked by destroying everything, including state you wanted to keep, and could not animate.

## 3.3 The one decision that fixes all four

iOS 16 took the state out of the links and made it a value you hold:

- The stack's contents become **one array you own** → saveable, comparable, constructible.
- Pushing becomes appending, so depth needs no chaining and no timing.
- The destination is registered as a **function from a value to a view**, called on demand → laziness is automatic.
- Pop-to-root is `removeAll()` → no identity trick, and it animates.

`NavigationView` and the `isActive`/`tag`-`selection` initialisers were deprecated in iOS 16. They still work; new code should not use them.

> **The sentence worth being able to say:** `NavigationView` stored navigation state inside the view hierarchy, one boolean at a time. `NavigationStack` moves it into a value you own, and registers destinations as functions of that value. Every other difference follows from that.

---

# Part 4 — `NavigationStack`, mechanically

## 4.1 The three pieces

```swift
struct RootView: View {
    @State private var path: [Route] = []          // 1. the state

    var body: some View {
        NavigationStack(path: $path) {             // 2. the stack, bound to it
            CategoryList()
                .navigationDestination(for: Route.self) { route in   // 3. the mapping
                    destination(for: route)
                }
        }
    }
}
```

1. **The path** — an array of `Hashable` values. Its *count* is the number of pushed screens; the root is not in it. Formally the binding accepts any `MutableCollection & RandomAccessCollection & RangeReplaceableCollection` with `Hashable` elements, which in practice means `Array`, or `NavigationPath` (5.1).
2. **The stack** — renders the root content, plus one screen per path element, and keeps the two in sync in both directions. The system back button and the swipe-back gesture **write to your binding**: popping removes the last element. That bidirectionality is what makes the path a single source of truth rather than a command channel.
3. **The destination mapping** — a function from a value to a view, registered by type.

## 4.2 `navigationDestination(for:)` is type-based dispatch

The path holds values. The stack, for each value, must find a view. It does that by the value's **type**:

```swift
.navigationDestination(for: Route.self)   { route in destination(for: route) }
.navigationDestination(for: Product.self) { product in ProductDetail(product: product) }
.navigationDestination(for: User.self)    { user in UserProfile(user: user) }
```

Three registrations, three types. Append a `Product` and the second builder runs. This is why a heterogeneous path is possible at all (5.1), and it has three consequences you must know:

- **One registration per type per stack.** Two `navigationDestination(for: Route.self)` modifiers in one stack is a programming error; which one wins is not something to rely on. If you need two different screens for the same data, that is two different types, or one type with a discriminator — not two registrations.
- **An unregistered type is a silent-ish failure.** Append a value whose type has no destination and you get a blank screen plus a runtime warning in the console ("A NavigationLink is presenting a value of type X but there is no matching navigationDestination declaration"). Reading that message is the fix; it names the type.
- **It is a registration, not a view.** The modifier does not render anything, which is why it goes on content *inside* the stack rather than wrapping it.

## 4.3 Where the modifier must live

This is the most common "my navigation does nothing" cause, and the rule follows from 4.2.

Registration happens as a side effect of the modified view being **rendered** inside the stack. So:

```swift
// WRONG — outside the stack. Nothing registers it.
NavigationStack(path: $path) { CategoryList() }
    .navigationDestination(for: Route.self) { … }

// WRONG — inside a lazy container. Rows that have not been built register nothing,
// so whether it works depends on scroll position.
NavigationStack(path: $path) {
    List(categories) { c in
        NavigationLink(value: Route.category(c.id)) { Text(c.name) }
            .navigationDestination(for: Route.self) { … }      // ← per row, and lazy
    }
}

// RIGHT — on the stack's root content, built once, not lazily.
NavigationStack(path: $path) {
    CategoryList()
        .navigationDestination(for: Route.self) { … }
}
```

The practical rule: **one `navigationDestination` per type, on the root content of the stack.** Putting it deeper works when the view is reliably rendered, but there is no benefit and a real hazard, and "declare it once at the root" is also what makes the full route table readable in one place.

A second rule in the same family: the registration is scoped to its **enclosing stack**. A destination declared inside tab A's stack does not exist for tab B. That is correct and usually what you want — see 7.1.

## 4.4 Two kinds of `NavigationLink`

```swift
NavigationLink(value: Route.product(p.id)) { ProductRow(product: p) }   // value-based
NavigationLink { ProductDetail(productID: p.id) } label: { … }          // destination-based
```

The difference is not stylistic:

| | Value-based `NavigationLink(value:)` | Destination-based `NavigationLink(destination:)` |
|---|---|---|
| What it does on tap | **appends the value to the path** | pushes that view |
| Appears in your `path` | yes | **no** |
| Needs a `navigationDestination` | yes, for that type | no |
| Destination built | on demand, when shown | as part of the row's `body` |
| Outside a `NavigationStack` | does nothing (disabled) | does nothing |

**Use value-based links.** A destination-based link pushes a screen your path does not know about, which quietly reintroduces the whole problem from Part 1 — your state no longer describes where the user is, so restoration and deep linking are wrong for exactly those screens. It also re-creates the eager-construction cost from 3.2.

The destination-based form remains legitimate for a one-off leaf screen that nothing will ever link to, restore to, or test — an "About" page, say. Treat it as the exception and know why you are making it.

## 4.5 Laziness, stated precisely

`navigationDestination`'s closure is a `@ViewBuilder` the stack calls when it needs that screen. So a `List` of 500 value-based links builds 500 *rows* and zero destinations. The destination value for row 300 is constructed only when row 300 is tapped.

This is [IOS007](../IOS007/revision.md) Part 3 doing real work: because a view is a cheap description and the closure is a function, "the destination" can be a rule rather than an object. In the `NavigationView` model the destination had to be a value in the tree, and the cost was unavoidable.

One corollary that surprises people: appending two values at once builds both screens, because both are now on the stack — but only the top one is visible and only it is laid out in full. Assigning a ten-element path does mean ten destination bodies run.

---

# Part 5 — Designing the route, and who owns it

The API is now in hand. This part is the engineering.

## 5.1 `[Route]` or `NavigationPath`?

```swift
@State private var path: [Route] = []        // homogeneous, one type
@State private var path = NavigationPath()   // heterogeneous, type-erased
```

`NavigationPath` is a type-erasing container: it accepts any `Hashable` value, of mixed types, and offers `append`, `removeLast`, `count`, `isEmpty` — but **no reading of its elements**. You cannot inspect it, iterate it, or pattern-match on it.

| | `[Route]` (enum) | `NavigationPath` |
|---|---|---|
| Element types | one | any mixture |
| Can you read the contents? | **yes** | no — append/remove/count only |
| Exhaustiveness | `switch` must cover every case | none; a missing destination is a runtime surprise |
| Equatable for tests | **yes** | no |
| All routes visible in one place | **yes** — the enum declaration | no — scattered across call sites |
| Codable restoration | your enum conforms | `.codable` representation, if every element is `Codable` |
| Feature modules adding routes | needs the enum to know them | works without the enum knowing |

**Default to the enum.** The readability of the path is the entire benefit of state-driven navigation: you cannot test, log, validate or restore what you cannot read. `NavigationPath` earns its place in one real situation — a modular app where independent feature modules push their own types and no module may depend on a central route enum — and in that case you give up assertions in exchange for decoupling, deliberately.

## 5.2 A route type that scales

```swift
enum Route: Hashable {
    case category(id: String)
    case product(id: String)
    case review(productID: String, reviewID: String)
    case settings
}
```

Four properties worth being deliberate about:

**Carry identifiers, not models.** `case product(id: String)`, not `case product(Product)`. Three reasons: a `Route` holding a model is a copy of data that can go stale while the screen is open; `Hashable` on a whole model makes path equality depend on every field, so a background refresh can change your path's identity ([IOS007](../IOS007/revision.md) Part 6 applies here exactly); and a route carrying a model cannot come from a URL, since a URL only ever gives you identifiers. The screen loads what it needs from the id.

**Make it `Codable` too,** unless you are sure you will never restore or hand off. It costs a conformance and buys Part 9.

**Keep it flat.** `Route` is a position, not a tree. Nested enums describing sub-flows are a common over-design; the *array* already carries the hierarchy.

**Keep it per-stack.** If the app has three tabs each with its own stack, three small enums are clearer than one big one with a comment saying which cases belong where — and the type-based dispatch in 4.2 then stops cross-tab mistakes at compile time.

## 5.3 Who owns the path

For one screen's worth of navigation, `@State` in the root view is correct and sufficient. An app with deep links, notifications and restoration has more than one producer of navigation changes, and they are not all inside the view tree. Then the path belongs in a model object:

```swift
@Observable                      // iOS 17+; ObservableObject before that
final class Router {
    var path: [Route] = []

    func push(_ route: Route)        { path.append(route) }
    func pop()                       { guard !path.isEmpty else { return }; path.removeLast() }
    func popToRoot()                 { path.removeAll() }
    func replace(with routes: [Route]) { path = routes }
}
```

```swift
@main
struct ShopApp: App {
    @State private var router = Router()

    var body: some Scene {
        WindowGroup {
            RootView()
                .environment(router)
        }
    }
}

struct RootView: View {
    @Environment(Router.self) private var router

    var body: some View {
        NavigationStack(path: Bindable(router).path) {
            CategoryList()
                .navigationDestination(for: Route.self) { destination(for: $0) }
        }
    }
}
```

Two decisions in there that are worth defending:

**The router is in the environment, not threaded through initialisers.** A product row six levels deep needs to navigate; passing a binding through six views couples every one of them to navigation. The environment is the supported downward channel ([IOS007](../IOS007/revision.md) advanced reference §4.3).

**Children should not usually reach for the router to go back.** For "dismiss me", use the environment's `dismiss` action, which pops the stack or dismisses the sheet without the child knowing which it is in, or how deep it is:

```swift
struct ProductDetail: View {
    @Environment(\.dismiss) private var dismiss
    var body: some View {
        Button("Done") { dismiss() }
    }
}
```

A child that calls `router.path.removeLast()` is asserting it is the top of that particular stack — true today, false the moment the screen is reused inside a sheet.

---

# Part 6 — Deep linking: the payoff

This is where the design pays for itself, and where this file meets [IOS005](../IOS005/revision.md). That concept covers everything up to and including "a URL arrived and here is how you parse it safely". This part is only about the last step: turning a parsed intent into a location.

## 6.1 `URL → [Route]` is a pure function

```swift
enum DeepLink {
    /// shop://product/42  ·  https://shop.example.com/category/7/product/42
    static func routes(for url: URL) -> [Route]? {
        guard let comps = URLComponents(url: url, resolvingAgainstBaseURL: false) else { return nil }
        let parts = comps.path.split(separator: "/").map(String.init)

        switch parts {
        case ["category", let categoryID]:
            return [.category(id: categoryID)]
        case ["category", let categoryID, "product", let productID]:
            return [.category(id: categoryID), .product(id: productID)]
        case ["product", let productID]:
            return [.product(id: productID)]          // deliberately no category level
        case ["settings"]:
            return [.settings]
        default:
            return nil                                 // unknown link: do not guess
        }
    }
}
```

Look at what that function is: **`URL` in, `[Route]` out, no dependencies, no view hierarchy, no timing.** So it is testable in the ordinary way, with no UI at all:

```swift
func testCategoryProductLink() {
    let url = URL(string: "https://shop.example.com/category/7/product/42")!
    XCTAssertEqual(DeepLink.routes(for: url), [.category(id: "7"), .product(id: "42")])
}

func testUnknownLinkIsRejected() {
    XCTAssertNil(DeepLink.routes(for: URL(string: "https://shop.example.com/nope")!))
}
```

That pair of tests is the thing the Part 1 function could not have. Note also that the function decides *how deep* a link lands you — `/product/42` returning a one-element path is a product decision ("no back button into a category") made in one readable place.

## 6.2 Rebuild, don't append

```swift
RootView()
    .onOpenURL { url in
        guard let routes = DeepLink.routes(for: url) else { return }
        router.path = routes          // ← assignment, not append
    }
```

[IOS005](../IOS005/revision.md) §4.3 states this rule from the URL side; here is the mechanical reason from the navigation side. A link means "be here", not "go one deeper from wherever you happened to be". Appending gives you a user who tapped a link about product 42 and now has a seven-screen back stack of unrelated places they were earlier. Assigning replaces the location, which is what the word *location* means.

One assignment also animates as one transition and runs each destination body once; a sequence of appends animates several times and is the declarative version of the 1.1 timing problem.

## 6.3 Validate before you navigate

A link is attacker-controlled input ([IOS005](../IOS005/revision.md) §4.4), and separately it may be stale. Because the route is a value, both checks happen *before* anything is on screen:

```swift
func open(_ url: URL) {
    guard let routes = DeepLink.routes(for: url) else { return }

    guard session.isSignedIn || routes.allSatisfy(\.isPublic) else {
        pendingRoutes = routes        // park it; replay after sign-in
        presentSignIn = true
        return
    }

    path = routes
}
```

The "park it and replay after sign-in" pattern is a two-line feature here and a genuinely awkward one in the imperative model, because the thing being parked is a value rather than a half-built stack of view controllers.

A screen whose data turns out not to exist is a separate concern, and it belongs to the screen: `ProductDetail` for a deleted product shows a "not found" state. Do not try to validate the whole world before navigating — validate *authorisation and shape* here, and let each screen handle *existence*.

## 6.4 Cold launch timing

The one piece of real timing subtlety left. At a cold launch, a URL may be delivered before the stack exists. Because the destination is state rather than a command, the fix is to write to state that already exists and let the view pick it up when it appears:

```swift
@main
struct ShopApp: App {
    @State private var router = Router()

    var body: some Scene {
        WindowGroup {
            RootView()
                .environment(router)
                .onOpenURL { router.open($0) }     // router exists before any view does
        }
    }
}
```

`router` is created with the `App`, so there is no window in which the destination has nowhere to go. That is the structural answer, and it is why no `asyncAfter` appears anywhere in this part. (Which callbacks a URL can arrive through at launch, and in what order, is [IOS005](../IOS005/revision.md) §3.1.)

---

# Part 7 — More than one axis: tabs, sheets and split views

Real apps are not one stack, and the commonest architectural mistake in SwiftUI navigation is trying to put everything into one path.

## 7.1 One path per tab

```swift
@Observable
final class AppRouter {
    var selectedTab: Tab = .home
    var homePath: [HomeRoute] = []
    var searchPath: [SearchRoute] = []
    var profilePath: [ProfileRoute] = []
}
```

```swift
TabView(selection: Bindable(router).selectedTab) {
    NavigationStack(path: Bindable(router).homePath)    { HomeRoot()    … }.tag(Tab.home)
    NavigationStack(path: Bindable(router).searchPath)  { SearchRoot()  … }.tag(Tab.search)
    NavigationStack(path: Bindable(router).profilePath) { ProfileRoot() … }.tag(Tab.profile)
}
```

Each tab keeps its own stack — which is the behaviour users expect, and is free here because each path is just another stored property. Note that `selectedTab` is navigation state too: it is part of "where the user is", so it belongs in the same object and the same restored snapshot.

A cross-tab deep link is then two assignments, in one update:

```swift
func open(_ link: ParsedLink) {
    switch link {
    case .product(let categoryID, let productID):
        homePath = [.category(categoryID), .product(productID)]
        selectedTab = .home
    case .savedSearch(let query):
        searchPath = [.results(query)]
        selectedTab = .search
    }
}
```

Both writes land in one transaction ([IOS007](../IOS007/revision.md) 7.3), so the user sees one change rather than a tab switch followed by a visible push.

## 7.2 Sheets are not stack positions

A sheet, a full-screen cover, an alert and a popover are **presentations**, not stack depth. They get their own state:

```swift
@State private var editingProduct: Product?        // nil == not presented

content
    .sheet(item: $editingProduct) { product in
        EditProduct(product: product)
    }
```

Why keep them separate rather than adding a `.editSheet` case to `Route`? Because they are a different *axis*. A sheet can be open over any stack depth; a sheet has its own navigation inside it (frequently its own `NavigationStack`); and dismissing a sheet must not pop the stack behind it. Encoding both axes in one array means every path operation has to reason about whether element *n* is a push or a presentation — and `NavigationStack` will not render it as a sheet anyway.

> **The rule: one source of truth per presentation axis.** One path per stack, one optional per sheet, one selection per tab bar. All of them can live in the same router object; none of them should live in the same variable.

The `item:`-based `sheet` is worth preferring over `isPresented:` plus a separate value, because one optional cannot be in the inconsistent state "presented, but the value is nil" — the same reason an enum beats parallel booleans.

## 7.3 `NavigationSplitView` is a different shape

For iPad and Mac layouts, two or three columns with **selections**, not a stack:

```swift
NavigationSplitView {
    SidebarList(selection: $selectedCategory)      // column 1
} content: {
    ProductList(categoryID: selectedCategory, selection: $selectedProduct)
} detail: {
    NavigationStack(path: $detailPath) { ProductDetail(id: selectedProduct) … }
}
```

The navigation state here is `selectedCategory` and `selectedProduct` — two optionals rather than an array — because a split view's "where am I" genuinely is a selection per column. Note the detail column can still contain its own `NavigationStack` for pushing deeper, and that on compact widths the split view collapses to stack-like behaviour, so the same code adapts.

The principle survives: *where the user is* is still a value you own. Only its shape changed to match the container.

---

# Part 8 — The pitfalls, with mechanisms

Every item here is something you will hit, and each has a cause you now have the model to understand.

**`navigationDestination` outside the stack, or in a lazy container.** Registration happens when the modified view renders inside the stack. Outside it, never; in a `List` row, only if that row has been built. *Fix:* one per type, on the stack's root content (4.3).

**Two registrations for the same type in one stack.** Not a supported configuration; behaviour is not something to depend on. *Fix:* one type, one destination. Different screens mean different types.

**Appending a type with no destination.** Blank screen, plus a console warning naming the type. *Fix:* read the warning; it tells you exactly which registration is missing.

**`NavigationLink(value:)` with no enclosing stack.** The link renders disabled and does nothing — a common surprise when a view is previewed or reused inside a sheet that has no `NavigationStack` of its own. *Fix:* give the sheet its own stack, or use a destination-based link for that context.

**A route carrying a whole model.** A background refresh changes a field, the route's `Hashable` value changes, and the path element's identity changes under you — so the screen is torn down and rebuilt, losing its state ([IOS007](../IOS007/revision.md) Part 6). *Fix:* carry identifiers (5.2).

**Mutating the path from inside a view update.** Writing to `path` while a body is being evaluated gets you "Modifying state during view update" and undefined behaviour — the general rule from [IOS007](../IOS007/revision.md) 7.4 applied to navigation. *Fix:* navigate from an event (`.onChange`, a button action, `.task`, `.onOpenURL`), never from `body`.

**Several sequential mutations where one assignment would do.** `path.removeAll()` then three `append`s is four state changes; they may coalesce, and may not animate the way you intend. *Fix:* build the array and assign once (6.2).

**Forgetting the path is written *to*, as well as read.** The back button and swipe-back mutate your binding. Code that assumes `path` only changes when it says so is wrong — which is also what makes `.onChange(of: path)` a legitimate place to react to the user going back.

**Duplicate values in the path.** `[.product("42"), .product("42")]` is two legitimate, distinct screens; position distinguishes them, so there is no conflict. Worth knowing, because people assume `Hashable` implies uniqueness. It does not.

**A child popping by index.** `router.path.removeLast()` inside a detail screen asserts that screen is the top of that stack. *Fix:* `@Environment(\.dismiss)` (5.3).

**Assuming a path assignment is cheap.** A ten-element assignment runs ten destination bodies. Usually irrelevant; worth knowing if a destination's `init` is heavy — which, per [IOS007](../IOS007/revision.md), it should not be.

---

# Part 9 — Restoration and testing

These two belong together, because they are the two capabilities that only exist once the location is a value — and they are the strongest arguments in the concept's favour.

## 9.1 Restoration is a conformance and a line

With a `Codable` route, persisting the location is nearly trivial:

```swift
enum Route: Hashable, Codable { … }

struct RootView: View {
    @SceneStorage("homePath") private var storedPath: Data?
    @State private var path: [Route] = []

    var body: some View {
        NavigationStack(path: $path) { … }
            .onChange(of: path) { _, new in
                storedPath = try? JSONEncoder().encode(new)
            }
            .task {
                if let data = storedPath,
                   let restored = try? JSONDecoder().decode([Route].self, from: data) {
                    path = restored
                }
            }
    }
}
```

`@SceneStorage` is per-scene, which is the correct granularity: two windows of the same iPad app are in two different places, and each should restore to its own ([IOS003](../IOS003/revision.md)). `NavigationPath` offers `path.codable` for the type-erased case, returning `nil` if any element is not `Codable`.

Two cautions. **Validate what you restore** — a saved path may point at a product that has since been deleted, or at a screen that now requires sign-in, so run it through the same check as a deep link (6.3). And **version it** if routes may change shape between releases; a decode failure should start at the root, not crash.

Compare the UIKit equivalent — `encodeRestorableState`/`decodeRestorableState` per view controller, or an `NSUserActivity` whose `userInfo` you maintain by hand — and the asymmetry is the whole argument of this concept, stated in one diff.

## 9.2 Testing navigation without a UI

```swift
func testDeepLinkReplacesRatherThanAppends() {
    let router = Router()
    router.path = [.settings, .category(id: "1")]          // user was somewhere else

    router.open(URL(string: "https://shop.example.com/category/7/product/42")!)

    XCTAssertEqual(router.path, [.category(id: "7"), .product(id: "42")])
}

func testUnauthorisedLinkIsParkedNotNavigated() {
    let router = Router(session: .signedOut)
    router.open(URL(string: "https://shop.example.com/orders")!)

    XCTAssertTrue(router.path.isEmpty)
    XCTAssertTrue(router.presentSignIn)
    XCTAssertEqual(router.pendingRoutes, [.orders])
}
```

Milliseconds, no simulator, no view hierarchy, no waiting for animations. This is the capability that does not exist in the imperative model at any price, and it is the answer to "why bother restructuring navigation?" that lands hardest in a review or an interview: **the location became a value, so it became assertable.**

---

# Part 10 — Where the model leaks

Five honest limits. Knowing them is what separates advocacy from engineering.

**You do not own the transition.** `NavigationStack` gives you the system push. Custom transitions — the interactive, gesture-driven, fully custom animations that `UIViewControllerAnimatedTransitioning` makes possible ([IOS004](../IOS004/revision.md) §6) — are not expressible. iOS 18's `.navigationTransition(.zoom(sourceID:in:))` added one specific, very good custom transition, which tells you both that Apple intends this gap to close and that it has not closed yet. A screen whose transition is the product is still a UIKit screen, hosted ([IOS012](../IOS012/revision.md)).

**Fine control of the bar and the gesture is limited.** Deep customisation of the navigation bar, the back-button behaviour, and conditional disabling of the interactive pop gesture are all easier in UIKit, and some of it requires reaching for `UINavigationBar` appearance proxies or hosting.

**iOS 16's implementation was rough.** The early releases had real bugs around nested stacks, split-view collapse, and paths mutated during presentation. If you must support iOS 16.0–16.3, expect to work around specific defects; most were fixed by 16.4 and 17.

**A path assignment is not free,** and a very deep programmatic path runs every destination body (4.5). Fine for three screens; worth measuring for twenty.

**Modular routing forces a real trade-off.** The enum's exhaustiveness is its value, and it is exactly what a feature module cannot have without depending on the app's route type. `NavigationPath` decouples at the cost of everything in 5.1's table. There is no free answer; pick knowingly.

None of this makes the model wrong. It is how SwiftUI navigation genuinely works, and the limits are concentrated in *presentation* — animation and chrome — rather than in the state model, which is the part that was broken before.

---

# Part 11 — What to take away

In the order you would explain it to someone else:

**The defect in imperative navigation is not missing state — it is state made of the wrong material.** `UINavigationController.viewControllers` exists, but it holds live view controllers: heavy objects owned by the framework. So the location cannot be stored, compared, constructed without building screens, or (in the usual push-from-a-delegate style) even known by your model. The user's location ends up as the residue of every push and pop since launch — the same defect as [IOS007](../IOS007/revision.md) Part 1, one level up.

**State-driven navigation makes the location a value you own.** `screens = f(path)`. Push is `append`, pop is `removeLast`, pop-to-root is `removeAll`, and a two-deep deep link is **one assignment** — replacing a function that needed a cast, a pop-to-root, two constructions and a 300 ms timing guess.

**It's the browser's address bar.** The page is a function of the text; you can read it, type it, send it, restore it. Where it breaks matters too: there is no canonical text form of your path, so *you* own the `URL ↔ [Route]` function; your app has several histories, not one; and a location has five producers (tap, link, notification, restore, handoff), which is the real reason it must be a value.

**`NavigationView`'s four failures explain `NavigationStack`'s shape:** state spread across one `Bool` per link with no value for the stack; programmatic depth needing fragile chained bindings; destinations built eagerly for every row; and no expression for pop-to-root. One decision fixed all four — take the state out of the links and make it an array you hold, and register destinations as functions of its values.

**Three pieces:** a path of `Hashable` values (count = pushed screens; the root is not in it; the back button **writes to it**), a `NavigationStack(path:)` bound to it, and `navigationDestination(for:)` doing **type-based dispatch** — one registration per type, on the stack's root content, never outside the stack or in a lazy container. Prefer `NavigationLink(value:)`: a destination-based link pushes a screen your path does not know about, which reintroduces the original problem for exactly those screens.

**Design the route as a value:** carry **identifiers, not models** (a model's `Hashable` changes under a refresh and silently changes identity), make it `Codable`, keep it flat, keep it per-stack. Prefer an enum over `NavigationPath` — you cannot test, log, validate or restore what you cannot read — and reach for `NavigationPath` only to decouple feature modules, knowingly. Own the path in an `@Observable` router in the environment; children pop with `@Environment(\.dismiss)`, not by index.

**Deep linking becomes `URL → [Route]`, a pure function** you unit-test with no UI, and then **one assignment: rebuild, don't append** — a link means "be here", not "one deeper than wherever you were". Validate authorisation before navigating (parking a value for replay after sign-in is two lines); let each screen handle non-existence. Own the router at `App` level and cold-launch timing stops being a problem.

**One source of truth per presentation axis.** One path per tab, one optional per sheet, one selection per tab bar or split-view column — all in the same router, never in the same variable. Sheets are not stack depth.

**Restoration is a `Codable` conformance plus `@SceneStorage`** (per scene, because two windows are in two places), and **navigation becomes unit-testable** — which is the capability the imperative model cannot buy at any price, and the strongest argument for the restructuring.

**And know the edges:** you do not own the transition, bar and gesture customisation are thinner than UIKit's, iOS 16.0–16.3 was buggy, a deep assignment runs every destination body, and modular routing is a genuine trade-off. The limits are in *presentation*, not in the state model.

## What to do next

**Do the one-line experiment.** In an app you already have, add a `Button("Jump")` that assigns a two-element path. Watch two screens appear with a working back button, with no pushes, no timing and no knowledge of the intervening screen. That is the concept in five seconds.

**Then write the two tests from 9.2.** Not for the coverage — to feel that a navigation assertion is an ordinary unit test. If you have ever debugged a deep link with breakpoints and a fresh install each time, this is the part that will change how you work.

**Then audit one existing screen for the route-carrying-a-model bug** (Part 8). Find a route or a `NavigationLink(value:)` carrying a whole model and ask what happens when a background refresh mutates one of its fields. Most codebases that use SwiftUI navigation have at least one.

**The natural next concepts** are [IOS043](../IOS043/revision.md) (state management and unidirectional data flow — the router here is a small instance of its subject), [IOS005](../IOS005/revision.md) (the other half of deep linking: how the URL reaches you, and why it might not), [IOS003](../IOS003/revision.md) (scenes and multi-window, which is why restoration is per-scene) and [IOS004](../IOS004/revision.md) (the UIKit mechanics this replaces, and still the right tool for custom transitions).

**Read `advanced-reference.md` in week three or four,** once the material above feels obvious. It covers what `NavigationStack` is underneath, how the path binding is reconciled against the hosted container, the destination registry's actual mechanics, `NavigationPath`'s codable representation and its failure modes, the compact-collapse behaviour of `NavigationSplitView`, and which of all this is contractual versus merely current. `interview-questions.md` is pitched above where this file leaves you.
