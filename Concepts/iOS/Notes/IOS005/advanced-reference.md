# IOS005 — Advanced Reference: The Association System, Delivery Machinery and Routing at Scale

**How this file connects to the others.** The revision and deep-dive notes follow a link forward through four stages (Declare → Resolve → Deliver → Route). This file goes **underneath** that path and explains the machinery each stage sits on: which system components exist, why they exist, how they talk to each other, and where the public guarantees end and implementation details begin.

---

## 1. Architecture of the association system

### 1.1 Why it is built this way

The design problem Apple had: let an app claim web URLs, with **no central app-to-domain registry**, while guaranteeing that a malicious app cannot claim someone else's domain, and without requiring every device to hammer every developer's web server.

That produces three requirements, and each requirement produced one component:

| Requirement | Component it created |
|---|---|
| Ownership must be provable without a registry | A file only the **domain owner** can publish (`apple-app-site-association`) + a claim only the **app owner** can sign into a binary (the entitlement). Verification = both agreeing. |
| Millions of devices must not fetch from origin servers directly | An **Apple-operated CDN** between devices and your server |
| Resolution must be instant at tap time, and offline-safe | An **on-device daemon and database** (`swcd`, Shared Web Credentials daemon) consulted synchronously on every tap |

The security property follows from the first row alone: an attacker can declare `applinks:yourbank.com` in their entitlement all day, but they cannot publish a file on `yourbank.com` listing their App ID, so verification fails and the association never exists.

### 1.2 Components and how they communicate

```
  your web server                Apple infrastructure                 the device
┌──────────────────┐         ┌────────────────────────┐      ┌──────────────────────────┐
│ /.well-known/    │  fetch  │ app-site-association   │ sync │ swcd (daemon)            │
│ apple-app-site-  │ ──────► │ .cdn-apple.com         │ ───► │  ├─ validates appIDs     │
│ association      │  (CDN,  │ (normalises + caches)  │      │  │   against the         │
│ (JSON, ≤128 KB)  │   not   └────────────────────────┘      │  │   installed app's     │
└──────────────────┘  device)                                │  │   TeamID.BundleID     │
                                                             │  └─ writes association DB │
   app binary                                                │                           │
┌──────────────────┐   at install                            │ ◄── consulted on every    │
│ entitlement:     │ ───────────────────────────────────────► │     link tap by           │
│ applinks:shop.com│                                          │     SpringBoard / Safari  │
└──────────────────┘                                          └──────────────────────────┘
```

**Execution sequence at install time:**

1. `installd` installs the app; its entitlements are read, including `com.apple.developer.associated-domains`.
2. For each `applinks:` domain, `swcd` requests the association document — from the CDN normally, or **directly from the origin** when the entitlement carries `?mode=developer`.
3. `swcd` parses the JSON and checks whether any `appIDs` entry equals the installed app's `TeamID.BundleID`. The Team ID comes from the code signature, which is why this cannot be spoofed.
4. On success, the domain's `components` patterns are stored in the local association database.
5. On failure (bad cert, redirect, non-JSON, timeout, App ID mismatch), **nothing is stored and no error surfaces to the app**. Silence is the designed failure mode — which is exactly why this topic needs system-level diagnostics rather than app-level debugging.

**Execution sequence at tap time:** Safari/Messages/Mail asks the system to open a URL → the association database is consulted → components are matched in order, first match wins, `exclude` means "stay on the web" → either the app is launched/foregrounded with an `NSUserActivity`, or the URL proceeds to the browser.

Note what is *absent* from the tap-time path: any network request, and any code of yours. Resolution is local, synchronous and uninfluenceable at runtime. That is the whole reason Stage 2 has no API.

### 1.3 Caching and propagation, stated precisely

There are **two** caches in the path, and conflating them is why "I fixed it an hour ago" conversations go in circles:

- **The CDN's copy** of your file. Refreshed on Apple's schedule; this is why the fix isn't instant even for a device installing the app for the first time right now.
- **The device's association database**, written at install/update and refreshed periodically thereafter.

Practical rules that follow:

- Budget **up to ~24 hours** for an AASA change to be live everywhere. Treat the file as infrastructure with a deploy lead time, not as something you tweak during a release.
- **Delete-and-reinstall** is the only reliable device-side way to force re-verification, because it re-runs the install-time flow.
- `?mode=developer` removes the CDN from the path (direct origin fetch, uncached) and requires Developer Mode on iOS 16+. It must never ship: you lose the CDN's caching and availability, and you point every user's device at your origin.
- Query the CDN directly to see what devices are actually being told:

```bash
curl -s "https://app-site-association.cdn-apple.com/a/v1/shop.com" | python3 -m json.tool
```

A difference between this output and `https://shop.com/.well-known/apple-app-site-association` **is** your bug.

---

## 2. Diagnostics: tools mapped to stages

The discipline that saves time: identify the stage first, then pick the tool. A tool from the wrong stage gives a confident, wrong answer.

### Stage 1 — is the file correct and correctly served?

```bash
# Redirects, status, content type — all three at once.
curl -sIL "https://shop.com/.well-known/apple-app-site-association"
# Look for: exactly one 200 (no 301/302 hops), Content-Type: application/json

# What the app actually claims (from a built .app or .ipa payload):
codesign -d --entitlements :- /path/to/Shop.app | plutil -p -
```

### Stage 2 — does the device believe the association exists?

```bash
# macOS (and the canonical reference for the format): dump the association database.
sudo swcutil dumpl
sudo swcutil show --domain shop.com

# iOS device: stream the daemon's own reasoning while installing the app.
log stream --device --predicate 'subsystem == "com.apple.swcd"' --level debug
# Or: Console.app ▸ select device ▸ filter "swcd"
```

`swcd`'s log is the authoritative answer to "why didn't the association install" — it states the failure (fetch error, App ID mismatch, malformed JSON) that the app never sees. On device, `Settings ▸ Developer ▸ Associated Domains Development` enables the development path without rebuilding.

### Stage 3/4 — does your code handle the URL correctly?

```bash
xcrun simctl openurl booted "https://shop.com/product/42"
xcrun simctl openurl booted "shopapp://product/42"
```

**What this does and does not prove.** `simctl openurl` hands the URL straight to your app, bypassing Stages 1 and 2 completely. It validates delivery and routing. It cannot validate association, and a passing `simctl openurl` alongside a non-working real-device link is the *normal* signature of a Stage 1/2 problem — not a contradiction.

For Stage 3 specifically, remember the cold path needs a genuinely cold app: force-quit (or stop from Xcode) before testing, because an app in the background takes the warm callback and will mask a missing `connectionOptions` implementation. To debug the cold path under the debugger, use **Xcode ▸ Scheme ▸ Run ▸ Wait for the executable to be launched**.

### Symptom → stage lookup

| Symptom | Stage | Likely cause |
|---|---|---|
| Link opens Safari, always, on all devices | 1 or 2 | AASA unreachable, redirected, wrong content type, or `appIDs` ≠ `TeamID.BundleID` |
| Link opens Safari on one device only | 2 | That device's association failed at install (offline/server down) → reinstall |
| Worked, then stopped after a server change | 1 + caching | AASA edited; CDN still serving the old copy, or new copy is broken |
| Opens the app from Messages, not from your own website | 2 | Same-domain navigation — by design |
| Opened the app once, now never does | 2 | User tapped "Open in Safari"; per-domain preference remembered |
| Opens the app, lands on the home screen | 4 | Link parsed as unknown, or dropped before readiness |
| Works warm, does nothing cold | 3 | `connectionOptions` path not implemented |
| Nothing at all, any state, scene-based app | 3 | Handling left in `application(_:open:options:)` |
| Works on second tap only | 4 | No pending-link queue; first link arrived before readiness |
| Screen is pushed but invisible | 4 | A modal was presented and not dismissed first |
| `canOpenURL` false for an installed app | 1 | Scheme missing from `LSApplicationQueriesSchemes` |

---

## 3. Delivery machinery under Stage 3

### 3.1 `NSUserActivity` is the general-purpose carrier

Universal links reuse the **Handoff** payload type rather than introducing a link-specific one, which is why the same callback serves half a dozen features. The relevant members:

| Member | Meaning for a universal link |
|---|---|
| `activityType` | `NSUserActivityTypeBrowsingWeb` — **always check this**; Handoff/Spotlight/Siri arrive in the same callback with other types |
| `webpageURL` | The tapped URL. Non-nil for browsing-web activities; this is your payload |
| `referrerURL` | The page the link was tapped on (iOS 11+) — useful for attribution, untrustworthy for authorisation |
| `userInfo` | Your own dictionary for Handoff/custom activities; **empty** for universal links |
| `targetContentIdentifier` | Used for scene activation matching in multi-window — ties into `UISceneActivationConditions` |

The `activityType` check is not defensive boilerplate; without it a Spotlight activity (`CSSearchableItemActionType`, whose URL lives in `userInfo[CSSearchableItemActivityIdentifier]`, not `webpageURL`) silently produces a nil URL and a dropped link.

### 3.2 `UIOpenURLContext` for schemes

```swift
func scene(_ scene: UIScene, openURLContexts contexts: Set<UIOpenURLContext>) {
    for context in contexts {
        let url = context.url
        let opener = context.options.sourceApplication      // bundle ID or nil
        let inPlace = context.options.openInPlace           // document-opening semantics
        let annotation = context.options.annotation         // legacy passthrough payload
        router.open(DeepLink(url: url))
    }
}
```

`sourceApplication` is **not authentication.** It is supplied by the system based on the opening app's bundle ID, but any app can be installed with any bundle ID it was signed with, and the value is absent in several legitimate cases (opened by the system, by a web page, by `simctl`). Use it for analytics and nothing else.

`openInPlace` matters for document-based apps: `false` means you were handed a copy in your Inbox that you must move or delete; `true` means you have a coordinated reference to the original and must use `NSFileCoordinator`.

### 3.3 Multi-window: which scene gets the link

With `UIApplicationSupportsMultipleScenes`, delivery becomes a *choice* the system makes, and left alone it will often open a redundant window for content already on screen. The steering mechanism is the same one covered in [IOS003](../IOS003/advanced-reference.md):

```swift
// On the scene that is currently showing product 42:
scene.activationConditions.canActivateForTargetContentIdentifierPredicate =
    NSPredicate(format: "self BEGINSWITH 'product/'")
scene.activationConditions.prefersToActivateForTargetContentIdentifierPredicate =
    NSPredicate(format: "self == %@", "product/42")
```

And in the router, set `activity.targetContentIdentifier` to the same canonical string you use in the predicates. The practical rule: **a deep link's canonical identifier should be one string derived from the parsed intent**, used for scene matching, analytics and deduplication alike — not re-derived from the raw URL in three places.

---

## 4. Routing at scale

### 4.1 Where a table-driven router earns its place

The `switch` in the deep-dive notes is correct for a few dozen routes. Past that, the pressure is that marketing, email, push and widgets all invent URLs faster than the app ships, and an unknown path must degrade to the web rather than nowhere.

```swift
struct Route {
    let pattern: [PathToken]                        // [.literal("product"), .parameter("id")]
    let build: ([String: String]) -> DeepLink?
}

final class RouteTable {
    private let routes: [Route]

    func match(_ url: URL) -> DeepLink {
        for route in routes {
            if let params = route.pattern.match(url.pathComponents),
               let link = route.build(params) { return link }
        }
        return .unsupported(url)                    // → web fallback, never a dead end
    }
}
```

Properties that matter in review:

- **Order is explicit and testable**, mirroring the first-match-wins semantics of AASA `components` so app and server agree on precedence.
- **`.unsupported` carries the URL**, so an older binary receiving a newer link opens the web page — the only acceptable behaviour given App Store review latency.
- The table is data, so the route list can be asserted against the server's AASA components in a test, catching the "server says the app handles `/gift/*`, the app has no such route" drift that silently sends users to a blank screen.

### 4.2 Readiness as an explicit state machine

The pending-link mechanism in the deep-dive notes is the minimum. At scale, "ready" isn't boolean — a link may need the session restored, the feature flags fetched, onboarding complete, *and* the required content accessible to that account.

```swift
enum Readiness { case launching, needsOnboarding, needsAuth, ready }

func open(_ link: DeepLink) {
    switch (readiness, link.requirement) {
    case (.ready, _):                      navigate(to: link)
    case (.needsAuth, .authenticated):     pending = link; presentSignIn()
    case (.needsAuth, .public):            navigate(to: link)      // public content needs no gate
    case (.needsOnboarding, _):            pending = link          // replay after onboarding
    case (.launching, _):                  pending = link
    }
}
```

The distinction being drawn is **"does this specific link need auth"** rather than "is the app authenticated" — gating public content behind a login wall is a conversion bug, and it's the kind of nuance that separates a senior answer from a working one.

Also worth stating: entitlement failures are a *routing* outcome, not an error. A link to an order the signed-in account cannot see must land on a clear "not available on this account" screen; silently showing the home screen reads as a broken link.

### 4.3 Deferred deep linking and why it's hard now

"User taps a link, doesn't have the app, installs it, and lands on the right screen" cannot be solved by universal links alone — the install breaks the chain, and iOS passes nothing from the pre-install tap to the fresh app.

The historical solution was **fingerprinting** (match IP + device characteristics between web visit and first launch), which is now both restricted by App Store policy and unreliable. The defensible options today:

- **App Clips** (`appclips:` in the same entitlement) — the invocation URL is available to the Clip immediately, and transfers to the full app on upgrade, keeping the user's context.
- **A pasteboard or user-entered code** — explicit and privacy-respecting, at the cost of a step.
- **Post-install attribution via SKAdNetwork / AdAttributionKit** — aggregate, privacy-preserving, and deliberately *not* capable of per-user content routing.
- Third-party SDKs still offer it, with correspondingly weaker reliability than their marketing implies.

A senior answer names the limitation honestly rather than promising deferred deep linking works.

### 4.4 Analytics without leaking secrets

Deep-link URLs carry tokens, order IDs, email addresses and reset codes. Log the **parsed intent**, never the raw URL:

```swift
analytics.track("deep_link_opened", [
    "route": link.analyticsName,      // "product_detail" — not the URL
    "id_hash": link.identifier.sha256Prefix(8),
    "source": referrerHost ?? "unknown",
    "cold_start": wasColdStart
])
```

Raw-URL logging is a genuine exfiltration path: analytics payloads leave the device, are retained by a third party, and are frequently readable by a wide internal audience.

---

## 5. Public guarantees vs. implementation details

Worth separating, because the second category changes and should never be depended on:

**Guaranteed, documented API:** the entitlement format; the AASA JSON schema (`applinks`, `details`, `appIDs`, `components`, `exclude`, `substitutionVariables`); the `.well-known` path; the requirement for HTTPS without redirects; the four delivery callbacks and `NSUserActivityTypeBrowsingWeb`/`webpageURL`; `UIApplication.open(_:options:completionHandler:)` and `.universalLinksOnly`; first-match-wins component evaluation.

**Implementation detail — observable, but not contractual:** the CDN hostname and its URL shape; cache durations and refresh cadence (hence "~24 hours," never an exact number); `swcutil` and `swcd` log formats; the on-device association database's location and schema; the resolution order among multiple apps claiming one custom scheme; the exact heuristics for "user gesture" in Safari.

Anything in the second list is fine as a **diagnostic**, and unacceptable as a **dependency**.

---

## 6. Version timeline

| Version | Change |
|---|---|
| iOS 2 | Custom URL schemes (`CFBundleURLTypes`) |
| iOS 9 | **Universal links** introduced; AASA no longer needs to be CMS-signed; `canOpenURL` gated behind `LSApplicationQueriesSchemes`; `SFSafariViewController` |
| iOS 11 | `referrerURL` on browsing-web activities |
| iOS 12 | Siri Shortcuts donate `NSUserActivity`, reusing the same delivery funnel |
| iOS 13 | **`components` replaces `paths`**; wildcard subdomains (`applinks:*.shop.com`); scene-based delivery — AppDelegate URL/activity callbacks stop firing; AASA fetched via Apple's CDN |
| iOS 14 | App Clips (`appclips:`), with invocation URLs on the same association mechanism; widget `widgetURL` |
| iOS 16 | `?mode=developer` + Developer Mode requirement for direct AASA fetches |
| iOS 17+ | App Intents increasingly supersede bespoke `NSUserActivity` donation for Siri/Spotlight entry points, while universal-link delivery is unchanged |

The shape of the timeline is itself the summary: **declaration and matching got stricter and more expressive, delivery moved from the AppDelegate to scenes, and the verification model has not changed since iOS 9** — because that's the part that was right the first time.
