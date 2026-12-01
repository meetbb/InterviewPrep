# AND005 — Android Intent System and Intent Resolution (Deep Dive)

> Concept_ID: AND005 | Quick revision: [revision.md](./revision.md) | Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md)
> Related: [AND004 — Activity Launch Modes and Task Management](../AND004/deep-dive.md) (what happens to the targeted Activity once resolved) · [AND007 — Broadcast Receivers and Broadcast Restrictions](../AND007/deep-dive.md) (implicit-intent delivery via broadcasts)

This document assumes familiarity with Activities/tasks from [AND004](../AND004/deep-dive.md) — it focuses on **how an Intent finds its target**, not what happens inside the target once launched.

---

## Table of Contents

1. Introduction — What an Intent Actually Is
2. Explicit Intents
3. Implicit Intents and Intent Filters
4. Intent Matching Rules in Detail
5. Intent Resolution and the Chooser
6. Package Visibility (Android 11+)
7. `PendingIntent`
8. Security Considerations
9. Production Scenarios
10. Testing and Debugging
11. Senior Engineer Interview Questions
References

---

## Section 1: Introduction — What an Intent Actually Is

An `Intent` is a **passive data structure** describing an operation to be performed — it is not itself executable. It carries:

- A **component** (optional) — explicit target.
- An **action** (e.g., `ACTION_VIEW`, `ACTION_SEND`) — what to do.
- A **category** (e.g., `CATEGORY_DEFAULT`, `CATEGORY_LAUNCHER`) — additional context about how/where it can be invoked.
- A **data URI** and/or **MIME type** — what to act on.
- **Extras** — a `Bundle` of additional key-value data.
- **Flags** — behavior modifiers (task/launch flags, grant-permission flags, etc.).

The system (or, for explicit intents, direct dispatch) takes this description and routes it to a concrete Activity, Service, or set of BroadcastReceivers.

### Why This Model Exists

- It separates **intent** (what should happen) from **implementation** (which component does it) — the same design philosophy as dependency inversion, applied at the OS/IPC level.
- It lets third-party apps **extend** system-level actions (share, open-with, view) without any central registry or special system privilege.
- It gives the system one declarative mechanism — the manifest `<intent-filter>` — to know, ahead of time (without running any code), what a component is willing to handle.

---

## Section 2: Explicit Intents

An explicit Intent names its target directly, via `ComponentName` (package + class) or by constructing `Intent(context, TargetActivity::class.java)`.

```kotlin
val intent = Intent(this, DetailActivity::class.java)
intent.putExtra("id", itemId)
startActivity(intent)
```

**No resolution step occurs** — the system dispatches directly to that component. This is the correct default for:

- Navigation within your own app.
- Launching a component you know by name in another app you control/trust (e.g., a companion app from the same publisher, with its component name hard-coded) — still requires that component to be `exported`.
- Any operation carrying sensitive data, where you don't want the system's resolution/chooser process to even consider other apps.

---

## Section 3: Implicit Intents and Intent Filters

An implicit Intent omits the target component and instead describes **what** should happen:

```kotlin
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://example.com"))
startActivity(intent)
```

The system resolves this against every installed, visible app's declared `<intent-filter>` entries to find candidate components.

### Declaring an Intent Filter

```xml
<activity android:name=".ArticleActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="example.com" android:pathPrefix="/articles" />
    </intent-filter>
</activity>
```

A component can declare **multiple** `<intent-filter>` blocks — each is evaluated independently; a match against *any one* of them is sufficient for the component to be considered a candidate.

---

## Section 4: Intent Matching Rules in Detail

For an implicit Intent to match a given `<intent-filter>`, **all three** of the following must independently pass:

### Action Test

The Intent's action must be present in the filter's `<action>` list (or the filter must have **no** action requirement for action to trivially pass — though in practice almost every real filter declares at least one). A filter can list multiple actions; the Intent needs to match only one of them.

### Category Test

**Every** category in the Intent must be present in the filter (the reverse of the action test — the Intent's categories are a subset check against the filter's declared categories, not the other way around). `startActivity()` implicitly adds `CATEGORY_DEFAULT` to the Intent, so filters meant to be reachable via `startActivity()` must declare `CATEGORY_DEFAULT` — this is the single most common reason a seemingly-correct filter silently never matches.

### Data Test

If the Intent specifies a data URI and/or MIME type, the filter must declare a compatible `<data>` element:

- **Scheme** (`https`, `content`, `mailto`, a custom scheme) — must match if the filter restricts it.
- **Host** / **port** — must match if the filter restricts them (host matching is exact, not wildcard, except an explicit `*` wildcard host).
- **Path** / **pathPrefix** / **pathPattern** — must match if specified.
- **MIME type** — supports `type/subtype` wildcards (e.g., `image/*`); if the Intent sets a MIME type but no filter `<data>` element declares a compatible one (or `*/*`), the filter doesn't match on data.
- If the Intent has **neither** a URI nor a MIME type, a filter is only a data-match if it **also** declares no `<data>` element at all.

**All three tests must pass.** Failing any one (action, category, or data) excludes that filter from the candidate set.

---

## Section 5: Intent Resolution and the Chooser

### `queryIntentActivities()` / `resolveActivity()`

`PackageManager.queryIntentActivities(intent, flags)` returns every component across every visible, installed app whose declared filters match. `resolveActivity()` returns the single best match (or `null`), using the system's own disambiguation rules (explicit user "always" preference, filter priority, etc.).

### The Chooser vs. Silent Resolution

- If exactly **one** matching component exists (or the user has previously set a persistent default via "Always"), the system launches it directly — no UI shown.
- If **multiple** components match and no persistent default is set, the system shows the **disambiguation dialog** ("Open with…") letting the user pick, optionally "Always"/"Just once."
- `Intent.createChooser(intent, title)` **forces** the chooser to appear every time, bypassing any "Always" default — appropriate for share/send actions where the user's intended target genuinely varies call to call.

### Guarding Against No Match

```kotlin
if (intent.resolveActivity(packageManager) != null) {
    startActivity(intent)
} else {
    // fall back — no app installed can handle this
}
```

Without this guard, `startActivity()` on an implicit Intent with zero matches throws `ActivityNotFoundException` at runtime — a crash that's easy to miss in testing if the developer's own device happens to have a matching app installed.

---

## Section 6: Package Visibility (Android 11+)

Starting with **Android 11 (API 30)**, apps have a **filtered view** of other installed packages by default — `queryIntentActivities()`, `getInstalledPackages()`, and similar `PackageManager` calls silently omit packages the app hasn't declared visibility into. This was introduced to reduce fingerprinting of a user's installed-app list by apps that don't actually need that visibility.

### Declaring Visibility: `<queries>`

```xml
<queries>
    <intent>
        <action android:name="android.intent.action.SEND" />
        <data android:mimeType="text/plain" />
    </intent>
    <package android:name="com.example.companionapp" />
    <provider android:authorities="com.example.provider" />
</queries>
```

- `<intent>` — declares visibility into any app whose filters match this intent shape (the common case for "I send/view generic content").
- `<package>` — declares visibility into one specific app by package name.
- `<provider>` — declares visibility into a specific content provider authority.

### Practical Impact

An app that forgets `<queries>` will see `resolveActivity()` return `null` or `queryIntentActivities()` return an empty list **even though the target app is genuinely installed** — a frequent, confusing regression when an app is updated to target API 30+ without auditing its implicit-intent/package-query usage.

---

## Section 7: `PendingIntent`

A `PendingIntent` is a token wrapping an `Intent` (plus request code and flags) that grants **another process** — system UI, the notification tray, a home-screen widget host, AlarmManager — the right to execute that Intent **using your app's identity and permissions**, at a later time, without that other process needing your app's own permissions.

```kotlin
val intent = Intent(context, MainActivity::class.java)
val pendingIntent = PendingIntent.getActivity(
    context, requestCode, intent,
    PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
)
notificationBuilder.setContentIntent(pendingIntent)
```

### Mutability Flags

- **API 31+ requires** either `FLAG_IMMUTABLE` or `FLAG_MUTABLE` to be specified explicitly — there is no longer a safe implicit default.
- `FLAG_IMMUTABLE` (recommended default): the receiving process **cannot** modify the wrapped Intent's action/data/component/extras before it fires — closes an injection vector where a malicious holder of the `PendingIntent` alters it before execution.
- `FLAG_MUTABLE` is required only in specific cases (e.g., certain `RemoteInput`/inline-reply notification actions) where the system genuinely needs to fill in data before firing — use it narrowly, never as a default.

### Request Code and `FLAG_UPDATE_CURRENT` / `FLAG_NO_CREATE`

Two `PendingIntent`s with the same request code **and** equivalent underlying Intent (component, action, data, categories — extras are *not* part of equality) are considered the same `PendingIntent` object; `FLAG_UPDATE_CURRENT` replaces its extras in place, while omitting it can silently reuse stale extras from the first-created instance — a common notification-content bug.

---

## Section 8: Security Considerations

### Exported Components and Intent Spoofing

Any component with `exported="true"` (or, pre-API 31, any component with an `<intent-filter>` and no explicit `exported="false"`) can receive an Intent from **any other app on the device**, not just your own. A component that trusts its Intent's extras without validation — e.g., assuming only your own app ever sends it a "mark as paid" action — is vulnerable to **intent spoofing**: a malicious app crafts a matching Intent and triggers privileged behavior.

**Mitigations**:
- Set `exported="false"` on any component not genuinely meant for external/implicit invocation.
- Validate and treat all incoming extras on an exported component as **untrusted input**, same as any other IPC/network boundary.
- Prefer custom **signature-level permissions** (`android:permission` + `<permission android:protectionLevel="signature">`) to restrict an exported component to apps signed by your own key, when cross-app access is needed but should stay within your own app family.

### Implicit Intents Leaking Sensitive Data

Sending sensitive data (auth tokens, PII) via an implicit Intent risks it being delivered to — or at minimum, offered as a chooser option to — an app the user didn't intend, or logged by any app on the device that happens to match a broad filter. Use explicit intents (or a narrowly-scoped custom permission) for anything sensitive.

### Returning Data via `setResult()`

The calling Activity (via `startActivityForResult()`/`ActivityResultContracts`) receives whatever `Intent` the called Activity sets via `setResult()` — if the called component is itself reachable via an implicit intent from other apps, validate that result data defensively too, since in principle another misbehaving app could have been the one actually launched.

---

## Section 9: Production Scenarios

**1. "Open with…" never appears, system launches the wrong app silently**
- *Problem*: the user previously tapped "Always" for a given link type, and a different, newly-installed app that should now also match is never offered.
- *Root cause*: a persistent user default is sticky until manually cleared in system Settings.
- *Correct*: document for users (or add in-app guidance) to clear the "Open by default" setting for the old app in system Settings.
- *Impact*: support tickets claiming "my new app never opens links," when the real cause is a stale OS-level default.

**2. Share target silently missing after targeting API 30+**
- *Problem*: `Intent.createChooser()` shows fewer apps (or none) than before after a `targetSdkVersion` bump.
- *Root cause*: missing `<queries>` declaration for the relevant intent shape under package-visibility restrictions.
- *Correct*: add an `<intent>` entry under `<queries>` matching the actual share Intent's action/MIME type.
- *Impact*: a regression that only appears after a target-SDK upgrade, easy to miss without explicit regression testing against that change.

**3. Deep link hijacked by an unintended app**
- *Problem*: an `https` deep link meant for your app occasionally opens a different app instead.
- *Root cause*: another app declared an overlapping `<data>` host/path in its own intent filter (or your filter is broader than intended, e.g., missing `pathPrefix`).
- *Correct*: use **Android App Links** (`autoVerify="true"` + Digital Asset Links verification) to make your app the OS-verified, exclusive handler for your domain, removing ambiguity/chooser entirely.
- *Impact*: broken deep-link funnels, hard to reproduce without a device that has the conflicting app installed.

**4. Exported Activity exploited via crafted Intent**
- *Problem*: a security review (or real incident) finds an exported Activity performs a privileged action based solely on an unvalidated extra.
- *Root cause*: the developer assumed the Activity would only ever be reached from within the same app.
- *Correct*: set `exported="false"` if no genuine external caller exists, or add explicit permission checks/extra validation if it does.
- *Impact*: a real vulnerability — potentially a CVE-worthy finding depending on what the action does.

**5. Notification tapped opens stale content**
- *Problem*: tapping an updated notification opens content from an earlier version of that notification.
- *Root cause*: reused `PendingIntent` request code without `FLAG_UPDATE_CURRENT`, so the original Intent's extras were never refreshed.
- *Correct*: use `FLAG_UPDATE_CURRENT` (and a request code scheme that's actually unique per distinct notification where that's the real intent).
- *Impact*: users seeing outdated information after tapping a notification, reported as "notifications don't work."

**6. `ActivityNotFoundException` crash in production**
- *Problem*: a small percentage of users crash when tapping a "share" or "open maps" button.
- *Root cause*: no app on their device matches the implicit Intent (e.g., no maps app installed) and the code didn't guard with `resolveActivity()`.
- *Correct*: always guard implicit `startActivity()` calls and show a graceful fallback/message.
- *Impact*: crash-rate regressions concentrated on specific device configurations/markets with different default-app sets.

---

## Section 10: Testing and Debugging

- **`adb shell am start -a android.intent.action.VIEW -d "<uri>" [<package>]`**: launch an implicit (or explicit, with package) Intent from the command line to reproduce resolution behavior directly.
- **`adb shell pm resolve-activity --brief -a <action> -d "<uri>"`** (or inspecting via `dumpsys package`): shows what the system would currently resolve a given Intent shape to.
- **`adb shell dumpsys package <your.package>`**: confirms exported status and declared intent filters for your own components as the system sees them.
- **Testing package visibility**: explicitly test on an API 30+ device/emulator with the *actual* `targetSdkVersion` your release uses — package-visibility filtering only engages based on the querying app's target SDK, not the testing device's API level alone.
- **App Links verification**: `adb shell pm get-app-links <package>` shows whether Android has verified your app as the approved handler for declared domains — essential for debugging deep-link "wrong app opens" issues.

---

## Section 11: Senior Engineer Interview Questions

1. Walk through, step by step, what the system checks to decide whether an implicit Intent matches a given `<intent-filter>`.
2. Why must a filter declare `CATEGORY_DEFAULT` to be reachable via a plain `startActivity()` call?
3. Explain the Android 11 package-visibility change and how `<queries>` resolves it.
4. What's the security risk of an exported component that trusts unvalidated Intent extras?
5. Explain `PendingIntent` mutability flags and why `FLAG_IMMUTABLE` is the safer default.
6. How do Android App Links differ from a plain `<data>` intent-filter-based deep link, and what problem do they solve?
7. What happens if you call `startActivity()` on an implicit Intent with zero matching components?
8. Why are a `PendingIntent`'s extras not part of its equality check, and what bug does that cause if `FLAG_UPDATE_CURRENT` is omitted?
9. When would you deliberately choose an implicit intent over an explicit one, and why?
10. How would you debug a deep link that opens the wrong app on a specific user's device?

### Answer Key

1. The system checks action (Intent's action must be among the filter's declared actions), category (every category on the Intent must be declared on the filter), and data (scheme/host/path and/or MIME type must satisfy the filter's `<data>` constraints, or the filter must declare no `<data>` if the Intent specifies none) — all three must pass.
2. `startActivity()` implicitly adds `CATEGORY_DEFAULT` to the Intent being resolved; a filter without that category fails the category test against any Intent sent that way, regardless of how well action/data match.
3. Android 11+ restricts `PackageManager` queries (e.g., `queryIntentActivities()`) to only the packages an app has declared visibility into via `<queries>` (by intent shape, package name, or provider authority) — without it, a genuinely installed matching app can appear invisible to resolution/query calls.
4. Any other app on the device can send a matching Intent to it; if the component acts on extras without validating their source/content, a malicious app can trigger privileged behavior it was never meant to invoke — classic intent spoofing.
5. `FLAG_IMMUTABLE` prevents the process holding the `PendingIntent` (e.g., system UI) from altering the wrapped Intent's component/action/data/extras before firing it, closing an injection vector; `FLAG_MUTABLE` is needed only in narrow cases (like inline-reply `RemoteInput`) where the system must fill in data itself.
6. App Links add OS-level Digital Asset Links domain verification (`autoVerify="true"`), making your app the exclusive, non-ambiguous handler for a verified domain with no chooser shown; a plain data-based intent filter only expresses *interest* in a URI shape and can be outmatched or ambiguously chosen among multiple apps.
7. `ActivityNotFoundException` is thrown at runtime — an unguarded call crashes; the correct pattern checks `resolveActivity()` (or catches the exception) and falls back gracefully.
8. Equality for request-code matching is based on component/action/data/categories, not extras — so a second `PendingIntent` created with the same request code and same underlying Intent shape is treated as "the same" one; without `FLAG_UPDATE_CURRENT`, the original extras persist and the new extras are silently discarded.
9. When the action is genuinely meant to be fulfilled by any capable app chosen by the user (share, view a URL/file, pick a contact) — i.e., when cross-app flexibility is the actual product requirement, not an incidental side effect.
10. Check `adb shell pm get-app-links <package>` for verification status, inspect installed apps' declared intent filters for overlapping `<data>` hosts/paths via `dumpsys package`, and confirm whether the user has a sticky "Always" default set for a different app in system Settings.

---

## References

- Intents and Intent Filters: https://developer.android.com/guide/components/intents-filters
- Package Visibility (Android 11+): https://developer.android.com/training/package-visibility
- `PendingIntent` reference: https://developer.android.com/reference/android/app/PendingIntent
- Verify Android App Links: https://developer.android.com/training/app-links/verify-android-applinks

**Verification note**: Package-visibility default exemptions and exact `<queries>` element behavior have evolved across Android releases — confirm current exemption rules and element syntax against official documentation for the specific API level under discussion.
