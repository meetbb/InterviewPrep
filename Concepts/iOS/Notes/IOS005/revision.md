# IOS005 — URL Schemes, Universal Links and App Deep Linking

> Depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md) · Questions: [interview-questions.md](./interview-questions.md)

---

## Simple Definition

Deep linking is **turning an external link into a specific screen inside your app**. A link like `https://shop.com/product/42` should not open a website and should not drop the user on your home screen — it should open your app showing product 42, with a sensible back path.

iOS gives you two ways to claim links, and they differ in exactly one thing that matters: **whether the system can verify you own the link**.

- **Custom URL scheme** — `myapp://product/42`. You invent the scheme. Nobody verifies it.
- **Universal link** — `https://shop.com/product/42`. A file on your web server proves the app and the domain belong together, so the system verifies it.

## Why It Exists

A link is a **promise about content**. When someone shares a product, a chat message or an invoice, the recipient expects to land on that exact thing. Three problems had to be solved for that promise to hold:

1. **How does the OS know which app owns a link?** Custom schemes answered this badly — any app can claim `myapp://`, so the first installed wins and a malicious app can impersonate yours.
2. **What if the app isn't installed?** A custom scheme simply fails (nothing happens, or Safari shows an error). An `https://` link always has a working fallback — the website.
3. **Who honours the promise when the app is cold?** The link can arrive before your app has a UI, before data is loaded, and before you know whether the user is signed in.

Universal links solve 1 and 2. Your own routing layer has to solve 3, and that is where most real bugs live.

**Analogy.** A custom URL scheme is a **nickname shouted down a hallway** — whoever answers first gets the message, and anyone can answer to your nickname. A universal link is a **verified street address**: the post office holds a registry entry proving the building is yours (that registry entry is the `apple-app-site-association` file on your server), so mail cannot be intercepted by a building that merely claims your address. Once the letter is inside the building, a **mailroom** decides which desk it goes to — that mailroom is your routing layer, and it is code you write.

Where the analogy breaks: unlike real mail, the registry is **cached on the device** (so a fresh registry entry may not take effect for up to ~24 hours), and the letter can be **delivered before the mailroom staff arrive for work** (cold launch). Both of those are why deep-link code needs caching awareness and a queue.

## The one mental model: four stages

Every fact in this topic belongs to exactly one of these stages. If you can say which stage a bug lives in, you've nearly diagnosed it.

| Stage | Question it answers | Who owns it |
|---|---|---|
| **1. Declare** | "This app claims these links." | Info.plist + entitlement + a file on your web server |
| **2. Resolve** | "Which app should this link open, if any?" | iOS (`swcd` daemon + Apple's CDN) — you cannot influence it at runtime |
| **3. Deliver** | "Here is the link; your app is now running." | UIKit, via scene callbacks — two paths, cold and warm |
| **4. Route** | "This link means *that* screen." | Your code: parse → intent → navigate |

Stages 1 and 2 are **configuration**, and when they're wrong the app never opens at all. Stages 3 and 4 are **code**, and when they're wrong the app opens on the wrong screen or on the home screen. That split is the first thing to establish when debugging: *did the app open?*

---

## Stage 1 — Declare

### Custom URL scheme

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLName</key>    <string>com.shop.app</string>
    <key>CFBundleURLSchemes</key> <array><string>shopapp</string></array>
  </dict>
</array>
```

That's the whole declaration — which is precisely the problem. There is no proof of ownership, so a scheme is **first-come, first-served and impersonable**. Use schemes only for things that are inherently local and low-trust: OAuth callbacks, your own app-to-app handoff, test harnesses.

To *check* whether another app is installed you need `canOpenURL`, and since iOS 9 you must pre-declare every scheme you'll ask about (max 50) — otherwise `canOpenURL` always returns `false`:

```xml
<key>LSApplicationQueriesSchemes</key>
<array><string>whatsapp</string><string>maps</string></array>
```

### Universal link

Two halves that must agree, and both are required:

**(a) In the app** — the Associated Domains entitlement:

```
applinks:shop.com
applinks:*.shop.com              // wildcard subdomains
applinks:shop.com?mode=developer // bypasses Apple's CDN during development
```

**(b) On the server** — a JSON file served at **`https://shop.com/.well-known/apple-app-site-association`**:

```json
{
  "applinks": {
    "details": [{
      "appIDs": ["ABCDE12345.com.shop.app"],
      "components": [
        { "/": "/product/*",        "comment": "product pages" },
        { "/": "/admin/*", "exclude": true },
        { "/": "/search", "?": { "q": "?*" } }
      ]
    }]
  }
}
```

Non-negotiable server requirements (each one is a real-world failure):

- Served over **HTTPS with a valid certificate**, and **no redirects** — a 301 from `shop.com` to `www.shop.com` breaks it.
- `Content-Type: application/json`. No `.json` file extension on the path.
- `appIDs` entries are `TeamID.BundleID` — a mismatch here is the single most common setup error.
- Must be reachable **without authentication**, and under 128 KB.
- `exclude: true` is how you *keep* links in the browser (marketing pages, `/admin`, password resets).

The entitlement says "I claim this domain"; the file says "that app may claim me." **Verification is both directions agreeing** — that's the registry entry in the analogy.

---

## Stage 2 — Resolve

This stage is entirely the system's, and understanding it explains almost every "universal links don't work" report.

- At install (and periodically), iOS fetches your AASA **through Apple's CDN**, not directly from your server, and caches the result. A fix on your server can take **up to ~24 hours** to reach devices. `?mode=developer` in the entitlement forces a direct, uncached fetch on a development device.
- Verification happens **on device at install time**. If the fetch fails then (server down, bad cert, device offline during install), links stay broken until the next refresh — reinstalling the app is the reliable way to re-verify.
- iOS also deliberately **keeps the user in the browser** in several cases, which look identical to a broken setup but are not bugs:
  - The user tapped **"Open in Safari"** from the banner at the top of the page — iOS remembers that choice per domain until they tap the "Open in App" breadcrumb again.
  - The URL was **typed into the address bar** (never opens an app, by design).
  - The link was tapped on a page **already on the same domain**.
  - The navigation was **JavaScript-initiated without a direct user gesture** (`window.location = …` in a timer).

When you can't open the app from a web page, test by putting the link in **Notes or Messages and tapping it there** — that removes every one of those special cases at once.

---

## Stage 3 — Deliver

Two entry points, and **each has a cold path and a warm path**. Implementing only the warm path produces the single most common deep-link bug: *"the link works when the app is already open, and does nothing from a cold start."*

| | Cold launch (app wasn't running) | Already running |
|---|---|---|
| **Universal link** | `options.userActivities` in `scene(_:willConnectTo:options:)` | `scene(_:continue:)` |
| **Custom scheme** | `options.urlContexts` in `scene(_:willConnectTo:options:)` | `scene(_:openURLContexts:)` |

A universal link arrives as an `NSUserActivity` of type `NSUserActivityTypeBrowsingWeb`, and the URL is in `activity.webpageURL`:

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
           options: UIScene.ConnectionOptions) {
    // … build window …
    options.userActivities.forEach(handle)      // cold: universal link / Handoff
    options.urlContexts.forEach { handle($0.url) }  // cold: custom scheme
}

func scene(_ scene: UIScene, continue activity: NSUserActivity) {
    handle(activity)                            // warm: universal link
}

func scene(_ scene: UIScene, openURLContexts contexts: Set<UIOpenURLContext>) {
    contexts.forEach { handle($0.url) }         // warm: custom scheme
}

private func handle(_ activity: NSUserActivity) {
    guard activity.activityType == NSUserActivityTypeBrowsingWeb,
          let url = activity.webpageURL else { return }
    handle(url)
}

private func handle(_ url: URL) {
    router.open(DeepLink(url: url))             // one funnel, four callers
}
```

In a scene-based app the **AppDelegate's `application(_:open:options:)` is never called** — a trap carried over from pre-iOS-13 tutorials. (See [IOS003](../IOS003/revision.md) for why.)

The structural rule: **all four callbacks funnel into one function.** If routing logic appears in more than one callback, the paths will drift.

---

## Stage 4 — Route

Routing is a three-step pipeline, and separating the steps is what makes it testable:

```swift
// 1. PARSE — URL → typed intent. Pure function, no UIKit, trivially unit-tested.
enum DeepLink {
    case product(id: String)
    case order(id: String)
    case unknown(URL)

    init(url: URL) {
        let parts = url.pathComponents.filter { $0 != "/" }
        switch parts.first {
        case "product" where parts.count > 1: self = .product(id: parts[1])
        case "order"   where parts.count > 1: self = .order(id: parts[1])
        default:                              self = .unknown(url)
        }
    }
}

// 2. RESOLVE — can we honour it *right now*?
func open(_ link: DeepLink) {
    guard isReady else { pending = link; return }   // not signed in / data not loaded
    navigate(to: link)
}

// 3. NAVIGATE — build the whole stack, don't push onto whatever is there.
func navigate(to link: DeepLink) {
    nav.dismiss(animated: false)                    // a modal may be covering the UI
    switch link {
    case .product(let id):
        nav.setViewControllers([HomeVC(), ProductVC(id: id)], animated: false)
    …
    }
}
```

Four properties a senior answer must mention:

- **Queue, don't drop.** A link that arrives before the app is ready (cold launch, sign-in required, onboarding incomplete) must be held and replayed once it is. Dropping it is why "the link works on the second tap."
- **Clear the way.** A link arriving while a modal is up must dismiss it; otherwise the push happens invisibly behind the sheet.
- **Rebuild the stack, don't push.** `setViewControllers` gives a correct back path in one atomic step (see [IOS004](../IOS004/revision.md)).
- **Never trust the payload.** A URL is attacker-controlled input: validate IDs, and never perform a destructive or state-changing action straight from a link without confirmation.

---

## Choosing between them

| | Custom scheme | Universal link |
|---|---|---|
| Ownership verified | No — impersonable | Yes, via AASA |
| If app not installed | Fails silently | Opens your website |
| Works in Mail/Messages/Safari | Unreliably | Yes |
| Server work required | None | AASA file + HTTPS |
| Propagation delay | Instant | Up to ~24 h (CDN cache) |
| Right use | OAuth callbacks, app-to-app, debug | **All user-facing links** |

Ship universal links for anything a user can see or share. Keep a custom scheme only as an internal/OAuth mechanism — and expect an interviewer to ask you to justify it.

## Common mistakes

1. Implementing only the warm callbacks, so cold-launch links do nothing.
2. Routing logic duplicated across all four callbacks instead of one funnel.
3. Keeping deep-link handling in `application(_:open:options:)` in a scene-based app (never called).
4. Wrong `TeamID.BundleID` in `appIDs`, or AASA served through a redirect / with the wrong content type.
5. Dropping a link that arrives before auth/data is ready instead of queueing it.
6. Pushing a screen while a modal is presented, so nothing appears to happen.
7. Declaring the entitlement but never publishing the file (or the reverse) — verification needs both.
8. Treating "Open in Safari was tapped" as a broken setup and debugging the server for hours.
9. Trusting URL parameters: acting on `?userID=` or performing a delete from a link.

## Rapid-revision checklist

- [ ] Named the four stages and which are configuration vs. code.
- [ ] Explained why custom schemes are insecure and universal links are not.
- [ ] Listed the AASA requirements: HTTPS, no redirect, JSON content type, `TeamID.BundleID`, `.well-known`.
- [ ] Explained CDN caching, the ~24 h delay and `?mode=developer`.
- [ ] Gave the four legitimate reasons iOS keeps the user in Safari.
- [ ] Named the cold and warm callbacks for both link types and the one-funnel rule.
- [ ] Described parse → resolve → navigate, with queueing and `setViewControllers`.
- [ ] Stated that URL payloads are untrusted input.
