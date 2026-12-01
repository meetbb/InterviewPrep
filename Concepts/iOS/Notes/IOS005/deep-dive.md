# IOS005 — URL Schemes, Universal Links and App Deep Linking: Deep Dive

**How to read this file.** It follows the same four stages as the revision notes, in the order a tapped link actually travels through them. Each section ends by stating what the *next* stage receives, so the pieces join up instead of standing alone.

```
  user taps a link
        │
  ①  DECLARE   what the app claims        → Info.plist, entitlement, AASA on your server
        │                                   (static: nothing happens at runtime here)
        ▼
  ②  RESOLVE   who gets the link          → iOS decides: your app, or the browser
        │                                   hands over: a URL + a launch reason
        ▼
  ③  DELIVER   where your code hears it   → one of four scene callbacks
        │                                   hands over: a URL, at some app lifecycle moment
        ▼
  ④  ROUTE     what the link means        → parse → resolve → navigate
        │
  correct screen, correct back stack
```

---

# Stage 1 — Declare

## 1.1 Custom URL schemes, and the honest case for still using them

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleTypeRole</key>   <string>Editor</string>
    <key>CFBundleURLName</key>    <string>com.shop.app</string>
    <key>CFBundleURLSchemes</key> <array><string>shopapp</string></array>
  </dict>
</array>
```

The declaration is complete and the OS asks for nothing more — no server, no entitlement, no proof. That single fact drives every property of custom schemes:

- **Impersonation is trivial.** Any app can declare `shopapp://`. iOS does not prompt the user, and the resolution rule between competing claimants is undefined in practice (historically the first installed wins, and it is not something you can rely on). A hostile app that registers your scheme receives links intended for you — including **OAuth authorization codes**, which is exactly why the OAuth spec's native-app guidance (RFC 8252) prefers claimed `https` redirects over custom schemes and requires PKCE when you must use one.
- **No fallback.** If the app isn't installed, nothing happens. The link is dead, and from the user's perspective your product is broken.
- **Nothing to parse reliably.** `myapp://product/42` is ambiguous: is `product` the host or the first path component? It is the **host**, and `/42` is the path, which surprises people who assume a web-like shape. Design for it: use `myapp:///product/42` (three slashes, empty host) if you want path-only parsing, or always read `url.host` first.

Where a scheme is still the right tool: OAuth/ASWebAuthenticationSession callbacks (with PKCE), app-to-app handoff within your own suite, and QA/debug entry points you don't ship to users.

### Querying other apps

`canOpenURL(_:)` used to be a free capability-detection mechanism, which made it a fingerprinting vector — an app could enumerate which apps you had installed. Since iOS 9 you must declare, up front and in the binary, every scheme you will ever ask about:

```xml
<key>LSApplicationQueriesSchemes</key>
<array><string>whatsapp</string><string>comgooglemaps</string></array>
```

Undeclared schemes return `false` **even when the app is installed**, with no error — a silent failure that looks like "the other app isn't there." The cap is 50 entries. The modern alternative is to skip detection and just attempt the open, using the completion handler as your detection:

```swift
UIApplication.shared.open(url, options: [:]) { success in
    if !success { self.showWebFallback() }
}
```

This is better design anyway: it has no privacy cost, can't go stale, and forces you to write the fallback you needed regardless.

### Opening a universal link *as* a universal link

```swift
UIApplication.shared.open(url,
    options: [.universalLinksOnly: true]) { opened in
        if !opened { /* app not installed — present the web view yourself */ }
    }
```

Without `.universalLinksOnly`, an `https` URL opens Safari when the app isn't installed. With it, the call *fails* instead, handing you the decision. Use it when you want an in-app `SFSafariViewController` rather than kicking the user out to the browser.

## 1.2 Universal links: the two halves of the handshake

Verification is **mutual**, and that mutuality is the entire security property. Neither half alone does anything.

**App side — the Associated Domains entitlement.** Enabled as a capability, which also registers it on the App ID in your developer account; a mismatch between the local entitlement and the provisioning profile is a build-time failure, not a runtime one.

```
applinks:shop.com                   // this domain's AASA may claim this app
applinks:*.shop.com                 // wildcard: all subdomains (iOS 13+)
applinks:shop.com?mode=developer    // skip Apple's CDN on a development device
webcredentials:shop.com             // unrelated feature (shared passwords) — same entitlement
appclips:shop.com                   // App Clip invocations — same entitlement
```

**Server side — `https://shop.com/.well-known/apple-app-site-association`.** A JSON document, unsigned since iOS 9 (the old signed-with-CMS form is obsolete).

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["ABCDE12345.com.shop.app", "ABCDE12345.com.shop.app.staging"],
        "components": [
          { "/": "/product/*",       "comment": "product detail" },
          { "/": "/order/*",         "comment": "order detail" },
          { "/": "/search",  "?": { "q": "?*" }, "comment": "search with a query" },
          { "/": "/u/*/settings", "exclude": true, "comment": "stay on the web" },
          { "/": "*", "#": "no_app", "exclude": true, "comment": "escape hatch for marketing" }
        ]
      }
    ]
  },
  "webcredentials": { "apps": ["ABCDE12345.com.shop.app"] }
}
```

### Why `components` replaced `paths`

The old `"paths": ["/product/*", "NOT /admin/*"]` array could only match the **path**. It could not look at the query string or the fragment, so a page that behaved differently based on `?mode=` could not be split between app and web. `components` (iOS 13+) matches on three independent parts:

| Key | Matches | Typical use |
|---|---|---|
| `/` | path | `"/product/*"` |
| `?` | query — a string, or a dict of per-parameter patterns | `{ "q": "?*" }` |
| `#` | fragment | `"no_app"` as a deliberate opt-out marker |

Plus two modifiers: `"exclude": true` (this component **must not** open the app) and `"caseSensitive": false` / `"percentEncoded": false` for matching behaviour. Wildcards are `*` (any number of characters) and `?` (exactly one character).

**Order matters and first match wins.** This is the rule people get wrong: put your specific `exclude` rules **before** broad includes, because once a component matches, evaluation stops.

```json
"components": [
  { "/": "/product/promo", "exclude": true },   ← must come first
  { "/": "/product/*" }                          ← otherwise this swallows it
]
```

For large sites, `substitutionVariables` and `defaults` keep the file small and under the 128 KB limit:

```json
{ "applinks": { "details": [{
    "appIDs": ["ABCDE12345.com.shop.app"],
    "defaults": { "caseSensitive": false, "percentEncoded": false },
    "components": [{ "/": "/$(lang)/product/*" }]
}}],
  "substitutionVariables": { "lang": ["en", "de", "fr"] } }
```

### Server requirements, each tied to a real failure

| Requirement | Failure if violated |
|---|---|
| HTTPS with a valid, trusted certificate | Verification fails silently; links open Safari forever |
| **No redirects** (not even `shop.com` → `www.shop.com`) | Fetch is rejected; the most frequent production cause |
| `Content-Type: application/json` | File is fetched but ignored |
| Path exactly `/.well-known/apple-app-site-association`, no extension | Not found (root-level path is legacy-only; use `.well-known`) |
| Publicly reachable, no auth, no geo-blocking, no WAF challenge | Apple's CDN cannot fetch it — note this is a **CDN**, not the user's device, so "it works in my browser" proves nothing |
| ≤ 128 KB | Truncated/rejected |
| `appIDs` = `TeamID.BundleID` exactly | Verification fails; the single most common configuration error |

**What Stage 1 hands to Stage 2:** a claim, published in two places that must agree, describing exactly which URLs belong to the app.

---

# Stage 2 — Resolve

This stage runs entirely inside iOS and you have **no runtime hook into it**. That is deliberate — if an app could influence resolution, verification would be meaningless. What you *can* do is understand it well enough to stop debugging the wrong layer.

## 2.1 The association flow

1. At install (and on app update, and periodically afterwards), the `swcd` daemon asks **Apple's CDN** for your domain's AASA.
2. The CDN fetches from your server, caches, and serves a normalised copy to devices.
3. The device stores the verified association in a local database and consults it on every link tap thereafter.

Three consequences that explain most support tickets:

- **Propagation lag.** A server-side fix can take **up to ~24 hours** to reach devices, because the delay is the CDN's cache plus the device's own refresh schedule. There is no API to force it on a user's device.
- **"It works in curl" is not evidence.** The fetch is made by Apple's infrastructure from the public internet. A WAF rule, bot filter, or regional block that lets your laptop through can block the CDN.
- **A failed fetch at install time is sticky.** If the device was offline or your server was down during installation, the association doesn't exist and links go to Safari until the next refresh. **Deleting and reinstalling the app** is the reliable developer-side reset.

`?mode=developer` in the entitlement bypasses the CDN entirely and fetches your server directly, uncached — the only practical way to iterate on an AASA file. It requires Developer Mode on the device (iOS 16+) and must **never ship**, because it costs you the CDN's caching and availability.

## 2.2 The four times iOS deliberately keeps the user on the web

These are not bugs, and recognising them saves hours. In each case the system has decided the user's intent was the web, not your app:

1. **The user previously chose "Open in Safari."** When a universal link opens your app, Safari shows a breadcrumb banner in the top-right; tapping it means "stay on the web for this domain," and iOS remembers **per domain** until they tap "Open in App" from the Smart App Banner again.
2. **The URL was typed or pasted into the address bar.** Address-bar navigation never opens an app, by design.
3. **The link was tapped from a page already on the same domain.** Intra-site navigation stays in the browser, so your own website never ejects the user mid-session.
4. **The navigation was JavaScript-initiated without a direct user gesture** (a `window.location` assignment in a timer, an automatic redirect). Only user-initiated navigation can leave the browser — otherwise any page could force-launch apps.

**The diagnostic that cuts through all four:** paste the link into **Notes or Messages and tap it there**. If it opens the app, your Stage 1 and Stage 2 are fine and the problem was one of these behaviours. If it doesn't, the association itself is broken.

**What Stage 2 hands to Stage 3:** a decision to launch (or foreground) your app, carrying the URL and the reason for the launch.

---

# Stage 3 — Deliver

Now the link enters your code. The only real complexity here is that **the app may be in any lifecycle state**, and the callback differs — so this stage is where you build the funnel that makes the rest of your code state-agnostic.

## 3.1 The four callbacks, and why there are four

Two dimensions multiply: *link type* (universal link vs. custom scheme) × *app state* (cold vs. already running).

```swift
final class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    private let router = DeepLinkRouter()

    // COLD — both link types arrive here, inside connection options.
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
               options: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = router.makeRoot()
        window?.makeKeyAndVisible()

        options.userActivities.forEach(ingest)              // universal link, Handoff, Siri, Spotlight
        options.urlContexts.forEach { ingest($0.url) }      // custom scheme
    }

    // WARM — universal link / NSUserActivity.
    func scene(_ scene: UIScene, continue activity: NSUserActivity) { ingest(activity) }

    // WARM — custom scheme.
    func scene(_ scene: UIScene, openURLContexts contexts: Set<UIOpenURLContext>) {
        contexts.forEach { ingest($0.url) }
    }

    // ONE funnel. Every path above converges here and nowhere else.
    private func ingest(_ activity: NSUserActivity) {
        guard activity.activityType == NSUserActivityTypeBrowsingWeb,
              let url = activity.webpageURL else { return }   // other types: Handoff, Spotlight, Siri
        ingest(url)
    }

    private func ingest(_ url: URL) {
        router.open(DeepLink(url: url))
    }
}
```

Details that are easy to get wrong:

- A universal link is **not** delivered as a URL; it is an `NSUserActivity` whose `activityType` is `NSUserActivityTypeBrowsingWeb` and whose payload you read from `webpageURL`. Forgetting the type check means Handoff and Spotlight activities fall into your URL parser.
- `openURLContexts` delivers a **`Set`** — plural, and unordered. Usually one element, but you must not assume exactly one.
- `UIOpenURLContext.options` carries `sourceApplication` (the bundle ID of the opener) and `openInPlace`. `sourceApplication` is a weak signal, not an authentication mechanism — do not gate privileged actions on it.
- **In a scene-based app, `application(_:open:options:)` and `application(_:continue:restorationHandler:)` on the AppDelegate are never called.** Almost every tutorial older than iOS 13 puts deep-link handling there. The symptom is silence (see [IOS003](../IOS003/revision.md)).
- In a **multi-window** app, the system chooses *which scene* receives the link, and may create a new one. Use `UISceneActivationConditions` to steer it to a window already showing that content instead of opening a duplicate.

## 3.2 Everything else that arrives the same way

Universal links are one source of a much larger family, and they all converge into the same funnel — which is the real payoff of building one:

| Source | Arrives as |
|---|---|
| Universal link | `NSUserActivity` (`NSUserActivityTypeBrowsingWeb`) |
| Handoff from another device | `NSUserActivity` (your custom type) |
| Spotlight result | `NSUserActivity` (`CSSearchableItemActionType`) |
| Siri shortcut / App Intent | `NSUserActivity` or an intent handler |
| Widget tap | `widgetURL` / `Link` → `onOpenURL` (a URL, usually a custom scheme) |
| Push notification tap | `UNNotificationResponse` → read a URL out of the payload |
| Home-screen quick action | `UIApplicationShortcutItem` |
| App Clip invocation | `NSUserActivity` with `webpageURL` |

If your router takes a typed `DeepLink`, every one of these becomes a three-line adapter, and a new entry point never touches navigation code.

## 3.3 SwiftUI

```swift
@main struct ShopApp: App {
    @StateObject private var router = Router()

    var body: some Scene {
        WindowGroup {
            NavigationStack(path: $router.path) { HomeView() }
                .onOpenURL { router.open(DeepLink(url: $0)) }              // custom scheme + universal link
                .onContinueUserActivity(NSUserActivityTypeBrowsingWeb) { activity in
                    activity.webpageURL.map { router.open(DeepLink(url: $0)) }
                }
        }
    }
}
```

`onOpenURL` handles both cold and warm cases, which removes the four-callback problem — but note that SwiftUI's convenience hides the cold/warm distinction rather than removing the *readiness* problem of Stage 4. The natural fit is a `NavigationStack` with a bound `path`: routing becomes assigning an array, which is the cleanest expression of "rebuild the stack, don't push."

**What Stage 3 hands to Stage 4:** a URL, at an arbitrary moment in the app's lifecycle, through exactly one function.

---

# Stage 4 — Route

Stages 1–3 are the platform's problem and are either configured correctly or not. Stage 4 is **your architecture**, and it's where interviews spend their time, because this is where judgement shows.

## 4.1 Parse: URL → typed intent

Keep this a pure function with no UIKit import. It then costs nothing to unit-test exhaustively, which matters because URLs are the one input your users can hand-edit.

```swift
enum DeepLink: Equatable {
    case product(id: String)
    case order(id: String)
    case search(query: String)
    case unsupported(URL)          // keep the URL: it's your web-fallback payload
}

extension DeepLink {
    init(url: URL) {
        guard let comps = URLComponents(url: url, resolvingAgainstBaseURL: false) else {
            self = .unsupported(url); return
        }
        let path = comps.path.split(separator: "/").map(String.init)
        switch path.first {
        case "product" where path.count >= 2 && Self.isValidID(path[1]):
            self = .product(id: path[1])
        case "order" where path.count >= 2 && Self.isValidID(path[1]):
            self = .order(id: path[1])
        case "search":
            let q = comps.queryItems?.first { $0.name == "q" }?.value ?? ""
            self = .search(query: q)
        default:
            self = .unsupported(url)
        }
    }

    private static func isValidID(_ s: String) -> Bool {
        s.count <= 36 && s.allSatisfy { $0.isLetter || $0.isNumber || $0 == "-" }
    }
}
```

Why the validation sits *here*: a URL is **untrusted, attacker-controlled input** (§4.4). Validating at the boundary means the rest of the app handles a type that cannot be malformed, instead of passing a raw string around and hoping.

An `unsupported` case rather than a `nil` return is a deliberate choice: an older app version will inevitably receive links it doesn't understand (your website ships faster than App Store review), and the correct behaviour is **open the web page**, not silently do nothing.

## 4.2 Resolve: can we honour this *now*?

This is the step people omit, and it is the cause of "the deep link only works the second time."

A link can arrive when: the app is cold and the UI doesn't exist yet; the user isn't signed in; onboarding isn't finished; the data the screen needs isn't loaded; or a modal is covering the screen. None of those are errors — they're just "not yet."

```swift
final class DeepLinkRouter {
    private var pending: DeepLink?
    private var isReady = false

    func open(_ link: DeepLink) {
        guard isReady else { pending = link; return }   // hold it
        navigate(to: link)
    }

    /// Called once the app can actually show content: session restored,
    /// root UI installed, onboarding complete.
    func appBecameReady() {
        isReady = true
        pending.map(navigate)
        pending = nil
    }

    func didSignIn()           { appBecameReady() }
    func didFinishOnboarding() { appBecameReady() }
}
```

Design decisions worth defending out loud:

- **Keep only the latest pending link, not a queue of them.** If three links arrive before readiness, the user's intent is the last one. A FIFO queue would navigate three times.
- **Links that require auth should survive the login flow.** Hold the link, present sign-in, replay after success — that's the difference between a magic-link flow that works and one that dumps users on the home screen.
- **Don't hold a link forever.** Attach a timestamp and discard stale ones (minutes, not hours); replaying a day-old link after a background relaunch is confusing.

## 4.3 Navigate: rebuild, don't append

```swift
private func navigate(to link: DeepLink) {
    // 1. Clear whatever is in the way.
    nav.presentedViewController?.dismiss(animated: false)

    // 2. Build the whole stack atomically, so Back works correctly.
    switch link {
    case .product(let id):
        nav.setViewControllers([makeHome(), makeProduct(id)], animated: false)
    case .order(let id):
        nav.setViewControllers([makeHome(), makeOrders(), makeOrder(id)], animated: false)
    case .search(let q):
        nav.setViewControllers([makeHome(), makeSearch(query: q)], animated: false)
    case .unsupported(let url):
        presentWebFallback(url)           // never a dead end
    }
}
```

The three rules, with their reasons:

- **Dismiss first.** `pushViewController` while a sheet is presented succeeds *behind* the sheet. The user sees nothing happen, taps the link again, and now you have two copies on the stack.
- **`setViewControllers`, not repeated pushes.** One atomic update, one animation, and a back path you designed rather than inherited (see [IOS004](../IOS004/deep-dive.md)).
- **Make it idempotent.** Delivering the same link twice must land in the same place, not stack two product screens. Rebuilding the stack gives you this for free; pushing does not.

For a tab-based app the same logic applies one level up: select the tab, *then* rebuild that tab's stack — and remember each tab owns a separate navigation controller.

## 4.4 Security: a link is attacker-controlled input

Anyone can send your user a URL. Treat every component as hostile:

- **Validate and bound every parameter.** IDs through a strict character/length check (as in §4.1). An unvalidated identifier interpolated into a path or predicate is an injection vector.
- **Never perform a destructive or state-changing action directly from a link.** `shop.com/account/delete` must land on a confirmation screen, never execute. A link is a *navigation* instruction, not a *command*.
- **Never trust identity from a link.** `?userID=…` or `?role=admin` is the attacker's choice, not yours; identity comes from your session.
- **Treat tokens in links as single-use and short-lived.** Magic-link / password-reset tokens must expire quickly and be invalidated on first use, because URLs leak into clipboards, screenshots, browser history and `Referer` headers.
- **Don't log full deep-link URLs.** They routinely carry tokens and IDs, and analytics payloads are a real exfiltration route.
- **Prefer universal links for anything sensitive**, precisely because Stage 1's mutual verification is what stops another app from receiving the link at all. For an OAuth callback that must use a custom scheme, PKCE is mandatory.
- **`sourceApplication` is a hint, not authentication.**

## 4.5 Testing each stage

Matching the test to the stage is the point — most wasted debugging is testing the wrong layer:

```bash
# Stage 3+4 only (bypasses Declare and Resolve entirely — the app is launched directly):
xcrun simctl openurl booted "https://shop.com/product/42"
xcrun simctl openurl booted "shopapp://product/42"

# Stage 1+2 on a real device — what the system actually believes:
sudo swcutil dumpl                 # macOS: dump the association database
# Device: Settings ▸ Developer ▸ Associated Domains Development, then reinstall

# Stage 1 — what Apple's CDN actually serves (not your origin):
curl -v "https://app-site-association.cdn-apple.com/a/v1/shop.com"
curl -sI "https://shop.com/.well-known/apple-app-site-association"   # check redirects + content type
```

- `simctl openurl` **cannot test universal links properly** — it bypasses association entirely and effectively tests your routing code. Passing it proves Stage 3 and 4 work; it says nothing about Stage 1 or 2. This false confidence is extremely common.
- For Stage 1/2, the honest test is **a real device, a reinstall, and tapping the link from Messages or Notes.**
- The parser (§4.1) is where automated test value concentrates: table-driven tests over good URLs, malformed URLs, missing components, hostile IDs, and unknown paths. The router's readiness logic is next: assert that a link arriving before `appBecameReady()` is replayed exactly once.

---

# Interview-relevant contrasts

- **Custom scheme vs. universal link** — unverified claim vs. mutually verified association; no fallback vs. the website.
- **Entitlement vs. AASA file** — the app's claim vs. the domain's consent; verification needs both.
- **`paths` vs. `components`** — path-only matching vs. path + query + fragment, with `exclude` and first-match-wins ordering.
- **Cold vs. warm delivery** — `connectionOptions` vs. `scene(_:continue:)`/`openURLContexts`; implementing one and not the other is the classic bug.
- **`NSUserActivity` vs. `URL`** — universal links arrive as activities (`webpageURL`); schemes arrive as URL contexts.
- **Stage 2 (system, no hook) vs. Stage 4 (your architecture)** — tells you whether to debug configuration or code.
- **Parse vs. resolve vs. navigate** — pure mapping, readiness/queueing, and atomic stack construction; collapsing them is why deep-link code becomes untestable.
- **`simctl openurl` vs. a real device** — tests routing vs. tests association.
