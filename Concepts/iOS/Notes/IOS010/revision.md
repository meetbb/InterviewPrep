# IOS010 — SwiftUI Navigation and State Driven Routing: Revision

A quick recap, for after you've read [deep-dive.md](./deep-dive.md). If you haven't read that yet, start there — this file is a reminder, not an explanation.

Prerequisite: [IOS007](../IOS007/revision.md) (declarative views and identity). Companions: [IOS004](../IOS004/revision.md) (UIKit navigation mechanics), [IOS005](../IOS005/revision.md) (how the URL reaches you at all).

Practice programs: `Practice/swiftui-views-navigation-programs.csv` → `SWU070`–`SWU118` (stack basics, destinations, routes, deep linking, multiple axes, restoration, testing) plus capstones `SWU122`–`SWU123`.

---

## The problem

The naive statement — "UIKit has no navigation state" — is **false**. `UINavigationController.viewControllers` exists and is assignable. The defect is what that state is *made of*:

```swift
nav.viewControllers   // [UIViewController] — live objects with views, layers, parents
```

> **The user's location is a pile of live objects owned by the framework, rather than a value owned by you.**

Four consequences, and all four are the concept:

- **Can't store it.** "Product 42 in category 7" is two strings; the thing holding it is an object graph. Hence `encodeRestorableState` and hand-maintained `NSUserActivity`.
- **Can't compare it.** No useful `==`, so "did the deep link land correctly?" isn't a question you can assert.
- **Can't construct it without building the screens.** Both controllers must be constructible *now* — which is what forces the `DispatchQueue.main.asyncAfter(deadline: .now() + 0.3)` in every deep-link handler you've written.
- **And your model is never told.** Each `pushViewController` sits in a delegate method. Ask "where is the user?" and the only honest answer is "walk the view hierarchy".

Same defect as [IOS007](../IOS007/revision.md) Part 1, one level up: there the screen's *appearance* was the residue of every mutation; here the user's *location* is the residue of every push and pop since launch.

## Navigation as state

> **If `UI = f(state)`, navigation is the part of `state` that says where you are. `screens = f(path)`.**

| Operation | Imperative | State-driven |
|---|---|---|
| Push | `nav.pushViewController(vc, animated: true)` | `path.append(.product("42"))` |
| Pop | `nav.popViewController(animated:)` | `path.removeLast()` |
| Pop to root | `nav.popToRootViewController(animated:)` | `path.removeAll()` |
| Replace stack | `nav.setViewControllers([a,b], animated:)` | `path = [.category("7"), .product("42")]` |
| **Deep link, two deep** | cast + popToRoot + 2 constructions + `asyncAfter` | **the line above** |

**The browser's address bar.** Location is held as text; the page is a function of it. So you can *read* where you are, *type* a location and arrive without visiting the intervening pages, *send* it to someone, and *restore* it.

Where it breaks, all three mattering: **there is no canonical text form of a SwiftUI path** — the URL format and `[Route]` are two representations and *you own the function between them*; **a browser has one history, your app has several** (per-tab stacks, sheets off-stack, split-view selections); and **the browser's back button is the only producer, yours has five** (tap, link, notification, restore, handoff) — which is the real reason the location must be a value.

What it does *not* change: who draws the screens or how the push animates. A UIKit-shaped container is still underneath.

## Why `NavigationView` was replaced

Four specific failures, and `NavigationStack`'s shape is the answer to each:

1. **One `Bool` per screen, no value for the stack.** State spread across `isActive` here, `tag`/`selection` there — no expression in the program whose value was "the stack". Unsaveable, uncomparable, unconstructible.
2. **Programmatic depth needed chaining.** Land three deep → `showsA = true`, then A sets `showsB = true`, then B sets `showsC`. The `asyncAfter` problem in declarative clothing, and the top source of iOS 14-era bugs (links firing twice, popping unexpectedly, silently not activating).
3. **Destinations built eagerly.** `NavigationLink(destination:)` constructs the destination in the row's `body` — 500 rows, 500 destination views, to show one.
4. **Pop-to-root had no expression.** The idiom was changing the `NavigationView`'s `.id()` — destroying everything, including state you wanted, and un-animatable.

> **The sentence:** `NavigationView` stored navigation state inside the view hierarchy, one boolean at a time. `NavigationStack` moves it into a value you own and registers destinations as functions of that value. Every other difference follows.

Deprecated in iOS 16: `NavigationView`, `NavigationLink(isActive:)`, `NavigationLink(tag:selection:)`.

## `NavigationStack`, mechanically

```swift
@State private var path: [Route] = []                        // 1. the state

NavigationStack(path: $path) {                               // 2. bound to it
    CategoryList()
        .navigationDestination(for: Route.self) { route in   // 3. the mapping
            destination(for: route)
        }
}
```

**The path:** `count` = pushed screens; **the root is not in it**. Accepts any `MutableCollection & RandomAccessCollection & RangeReplaceableCollection` of `Hashable` — in practice `Array` or `NavigationPath`. **The back button and swipe-back write to your binding** — it's a source of truth, not a command channel, which also makes `.onChange(of: path)` a legitimate place to notice the user going back.

**`navigationDestination(for:)` is type-based dispatch.** Three consequences:

- **One registration per type per stack.** Two for the same type is a programming error. Different screens → different types.
- **Unregistered type** → blank screen + a console warning naming the type. Read the warning; it *is* the fix.
- **It's a registration, not a view** — hence it must go *inside* the stack.

**Where it must live** — the top "my navigation does nothing" cause. Registration happens when the modified view **renders inside the stack**:

```swift
NavigationStack { Root() }.navigationDestination(…)   // WRONG — outside, never registers
NavigationStack { List { … .navigationDestination(…) } }  // WRONG — lazy; depends on scroll
NavigationStack { Root().navigationDestination(…) }   // RIGHT — root content, built once
```

Also scoped to the **enclosing stack**: tab A's destination doesn't exist for tab B. Usually what you want.

**Two kinds of link:**

| | `NavigationLink(value:)` | `NavigationLink(destination:)` |
|---|---|---|
| On tap | **appends to the path** | pushes that view |
| In your `path`? | yes | **no** |
| Needs a `navigationDestination` | yes | no |
| Destination built | on demand | in the row's `body` (eager) |

**Prefer value-based.** A destination-based link pushes a screen your path doesn't know about — reintroducing the whole Part 1 problem for exactly those screens, so restoration and deep linking are wrong there. Legitimate only for a leaf nothing will link to, restore to, or test. Outside a stack, both forms do nothing (a real surprise in previews and in sheets lacking their own stack).

**Laziness:** 500 value-based links build 500 rows and **zero** destinations. Corollary: assigning a ten-element path *does* run ten destination bodies.

## Designing the route

| | `[Route]` enum | `NavigationPath` |
|---|---|---|
| Element types | one | any mixture |
| **Read the contents?** | **yes** | **no** — append/remove/count only |
| Exhaustiveness | `switch` must be total | none; missing destination is a runtime surprise |
| Equatable for tests | **yes** | no |
| All routes in one place | **yes** | scattered across call sites |
| Codable | your conformance | `.codable`, `nil` if any element isn't |

**Default to the enum** — you cannot test, log, validate or restore what you cannot read. `NavigationPath` earns its place only for modular apps where feature modules push their own types and must not depend on a central enum; that's decoupling bought with assertions.

```swift
enum Route: Hashable, Codable {
    case category(id: String)
    case product(id: String)
    case settings
}
```

- **Identifiers, not models.** A model's `Hashable` changes when a background refresh mutates a field → the path element's identity changes → the screen is torn down and rebuilt, losing its state ([IOS007](../IOS007/revision.md) Part 6). Also, a URL can only ever give you identifiers.
- **`Codable`** unless you're certain you'll never restore or hand off.
- **Flat.** The *array* carries the hierarchy; nested route enums are over-design.
- **Per-stack.** Three small enums beat one big one with a comment — and type-based dispatch then catches cross-tab mistakes at compile time.

**Ownership:** `@State` is fine for one screen. With deep links, notifications and restoration there are several producers outside the view tree → an `@Observable` router in the **environment** (passing a binding through six views couples all six to navigation). Children pop with **`@Environment(\.dismiss)`**, never `router.path.removeLast()` — that asserts the child is the top of that stack, false the moment it's reused in a sheet.

## Deep linking — the payoff

**`URL → [Route]` is a pure function.** No dependencies, no view hierarchy, no timing — so it's an ordinary unit test:

```swift
XCTAssertEqual(DeepLink.routes(for: url), [.category(id: "7"), .product(id: "42")])
XCTAssertNil(DeepLink.routes(for: unknownURL))     // unknown link: don't guess
```

It also decides *how deep* a link lands — `/product/42` returning a one-element path is a product decision made in one readable place.

> **Rebuild, don't append.** `path = routes`, never `path.append`. A link means "be here", not "one deeper than wherever you happened to be" — otherwise the user has a seven-screen back stack of unrelated places. One assignment also animates once and runs each destination body once. ([IOS005](../IOS005/revision.md) §4.3 states the same rule from the URL side.)

**Validate before navigating**, because the route is a value and nothing is on screen yet:

```swift
guard session.isSignedIn || routes.allSatisfy(\.isPublic) else {
    pendingRoutes = routes; presentSignIn = true; return    // park, replay after sign-in
}
path = routes
```

Validate **authorisation and shape** here; let each screen handle **existence** (a deleted product shows "not found").

**Cold launch:** own the router at `App` level and `.onOpenURL` on the `WindowGroup` content — the router exists before any view does, so there's no window where the destination has nowhere to go. No `asyncAfter` anywhere.

## More than one axis

> **One source of truth per presentation axis.** One path per stack, one optional per sheet, one selection per tab bar or split-view column. All in the same router object; **never in the same variable.**

- **Tabs:** one path per tab (users expect independent stacks; it's free here). `selectedTab` is navigation state too. A cross-tab link is two assignments that coalesce into one transaction, so the user sees one change — not a tab switch followed by a visible push.
- **Sheets are not stack depth.** A sheet opens over any depth, often contains its own `NavigationStack`, and dismissing it must not pop the stack behind it. Prefer `.sheet(item:)` over `isPresented:` + a separate value — one optional can't be "presented but nil".
- **`NavigationSplitView`** is selections, not an array — one optional per column, with its own `NavigationStack` in the detail column, collapsing to stack behaviour when compact.

## Pitfalls

| Symptom | Mechanism | Fix |
|---|---|---|
| Navigation does nothing | `navigationDestination` outside the stack or in a lazy container | one per type, on root content |
| Unpredictable destination | two registrations for one type | one type, one destination |
| Blank screen + console warning | appended a type with no destination | read the warning; it names the type |
| Link renders disabled | `NavigationLink(value:)` with no enclosing stack | give the sheet/preview its own stack |
| Screen resets mid-session | route carries a whole model; a refresh changed a field | carry identifiers |
| "Modifying state during view update" | navigated from inside `body` | navigate from an event, never `body` |
| Odd multi-step animation | `removeAll()` then three appends | build the array, assign once |
| Code assumes `path` only changes when it says | back button/swipe **write** to the binding | treat it as bidirectional |
| Expecting uniqueness | `[.product("42"), .product("42")]` is two valid screens | position distinguishes; `Hashable` ≠ unique |
| Heavy jump | a ten-element assignment runs ten destination bodies | keep destination `init`s cheap |

## Restoration and testing

The two capabilities that only exist once the location is a value — and the strongest arguments for the restructuring.

```swift
@SceneStorage("homePath") private var storedPath: Data?

.onChange(of: path) { _, new in storedPath = try? JSONEncoder().encode(new) }
.task { if let d = storedPath, let r = try? JSONDecoder().decode([Route].self, from: d) { path = r } }
```

`@SceneStorage` is **per scene** — two iPad windows are in two places and each restores to its own ([IOS003](../IOS003/revision.md)). `NavigationPath` offers `.codable`, `nil` if any element isn't `Codable`. **Validate what you restore** (a saved path may point at a deleted product or a now-gated screen — same check as a deep link) and **version it**; a decode failure starts at the root, it doesn't crash.

```swift
func testDeepLinkReplacesRatherThanAppends() {
    let router = Router()
    router.path = [.settings, .category(id: "1")]
    router.open(URL(string: "https://shop.example.com/category/7/product/42")!)
    XCTAssertEqual(router.path, [.category(id: "7"), .product(id: "42")])
}
```

Milliseconds, no simulator, no animation waits. **The location became a value, so it became assertable** — the capability the imperative model cannot buy at any price.

## Where the model leaks

- **You don't own the transition.** Custom interactive transitions ([IOS004](../IOS004/revision.md) §6) aren't expressible. iOS 18's `.navigationTransition(.zoom(sourceID:in:))` added one good one — evidence the gap is intended to close and hasn't. A screen whose transition *is* the product stays UIKit, hosted ([IOS012](../IOS012/revision.md)).
- **Bar and gesture customisation is thinner** than UIKit's; some needs appearance proxies or hosting.
- **iOS 16.0–16.3 was rough** — nested stacks, split-view collapse, paths mutated during presentation. Mostly fixed by 16.4/17.
- **Deep assignments aren't free** (every destination body runs).
- **Modular routing is a genuine trade-off** — exhaustiveness is exactly what a decoupled module can't have.

The limits are concentrated in **presentation** (animation, chrome), not in the state model — which is the part that was broken before.

## Quick answers

- **What's actually wrong with UIKit navigation?** Not missing state — state made of **live view controllers**, so it can't be stored, compared, or built without constructing the screens.
- **What's the equation?** `screens = f(path)`.
- **How do you deep link two levels in?** One assignment: `path = [.category("7"), .product("42")]`.
- **Append or assign for a link?** **Assign.** A link means "be here".
- **Is the root in the path?** No. `path.count` is the number of *pushed* screens.
- **Who writes to the path?** You *and* the framework — back button and swipe-back pop by mutating your binding.
- **How does `navigationDestination` pick a view?** By the value's **type**. One registration per type per stack, scoped to that stack.
- **Where must it go?** On the stack's root content — never outside the stack, never in a lazy container.
- **Which `NavigationLink`?** `value:` — the `destination:` form pushes a screen your path doesn't know about.
- **Enum or `NavigationPath`?** Enum, for readability/exhaustiveness/testability. `NavigationPath` only to decouple feature modules.
- **Why identifiers and not models in a route?** A background refresh changes the model's hash → identity changes → the screen is rebuilt and loses state.
- **Where do sheets go?** Their own optional. A sheet isn't stack depth.
- **How does a child screen go back?** `@Environment(\.dismiss)`.
- **How is restoration done?** `Codable` route + `@SceneStorage`, per scene, validated and versioned on read.
- **Why did `NavigationView` need a `Bool` per screen?** Its state lived in the links, inside the view hierarchy — there was no value representing the stack.
- **What can't `NavigationStack` do?** Custom interactive transitions, deep bar/gesture control — presentation, not state.
- **First question when SwiftUI navigation misbehaves?** Is the destination **registered** for that type, in that stack, on a non-lazy view?
