# AND005 — Android Intent System and Intent Resolution (Daily Revision)

> **Target reading time: 5–10 minutes.** For depth: [deep-dive.md](./deep-dive.md). For framework internals + tech-lead scenarios: [advanced-reference.md](./advanced-reference.md).

---

## Simple Definition

An **Intent** is a messaging object used to request an action from another app component (your own or another app's) — starting an Activity, starting/binding a Service, or delivering a broadcast. **Explicit** intents name the target component directly; **implicit** intents describe the action to perform and let the system find a matching component via **intent filters**.

## Why It Exists

- Decouples the component requesting an action from the component performing it — a camera app doesn't need to know which gallery app will handle the saved photo.
- Enables composability: any app can offer to handle a standard action (share, view a URL, pick a contact) without the caller being hard-coded to it.
- Gives the system a single, declarative mechanism (`<intent-filter>`) to advertise what a component can do, instead of a central registry.

## Explicit vs Implicit

| | Explicit | Implicit |
|---|---|---|
| Target specified by | Component class name (`ComponentName`/class) | Action + optional category/data, no class name |
| Resolution | None needed — direct dispatch | System matches against all apps' intent filters |
| Typical use | Navigating within your own app | Sharing, viewing a URL, picking from gallery, opening settings |
| Risk if misused | — | Can match an unintended/malicious app if not scoped carefully |

## Essential Technical Facts

- An intent filter matches on three things: **action**, **category**, **data** (URI/mimeType) — ALL must match for the filter to match (action/category: filter must contain what's requested; data: scheme/host/path/mimeType rules apply).
- `exported="true"` (or implied by having an intent filter, pre-API 31) lets **other apps'** intents reach your component — a major attack surface if that component trusts the Intent's extras without validation.
- Since **Android 11 (API 30)**, your app must declare a `<queries>` element in the manifest to see other apps' packages/intent filters via `PackageManager` — otherwise queries silently return empty/filtered results (package visibility).
- `PendingIntent` wraps an Intent + the right to execute it **as if from your app**, handed to another process (system UI, notification, widget) — mutability flags (`FLAG_IMMUTABLE`) matter for security since API 31 requires one explicitly.
- Prefer **explicit intents for intra-app and sensitive operations**; implicit intents are for genuinely cross-app, user-choice scenarios (the system can show a disambiguation chooser).

## Important Comparisons

| | Resolved how | Can be intercepted by another app? |
|---|---|---|
| Explicit Intent | Direct component lookup | No |
| Implicit Intent (activity) | `PackageManager.queryIntentActivities()` + filter matching | Yes, if filter overlaps |
| Broadcast (implicit) | Matched against all registered receivers | Yes — unless permission-protected |
| `PendingIntent` | Wraps either; executed later, as the creator | Depends on mutability + target component export |

## One Practical Example

```kotlin
// Implicit intent — let the system/user choose a handler
val shareIntent = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_TEXT, "Check this out")
}
startActivity(Intent.createChooser(shareIntent, "Share via"))
```

## Five Common Interview Questions (Concise Answers)

1. **Explicit vs implicit intent?** Explicit names the target component directly (no resolution needed); implicit declares an action/data and lets the system resolve a matching component via intent filters.
2. **What three things does an intent filter match on?** Action, category, and data (URI scheme/host/path and/or MIME type) — all must match.
3. **Why does `exported="true"` matter for security?** It allows any other app to send an Intent to that component; if the component trusts unvalidated extras, it's an injection/privilege-escalation surface.
4. **What changed in Android 11 for querying other apps?** Apps must declare a `<queries>` element to see other packages/intent filters via `PackageManager` — package visibility is restricted by default.
5. **What is a `PendingIntent` for?** It lets another process (system UI, notification tray, widget host) trigger an Intent later, executing with the originating app's identity/permissions.

## Five Common Mistakes

1. Using an implicit intent for a sensitive, intra-app-only action instead of an explicit one — widening the attack surface unnecessarily.
2. Forgetting `<queries>` on Android 11+ and having `queryIntentActivities()`/`resolveActivity()` silently return nothing.
3. Exporting a component with an intent filter without validating incoming extras, assuming "only my app calls this."
4. Not handling the case where `startActivity()` on an implicit intent finds **no** matching component (unguarded `ActivityNotFoundException`).
5. Creating a mutable `PendingIntent` when immutable would do, or vice versa, without considering the security implication of each.

## Rapid-Revision Checklist

- [ ] Can you state the three things an intent filter matches on, and the match rule for each?
- [ ] Can you explain why `exported` + unvalidated extras is a security risk?
- [ ] Can you explain the Android 11 package-visibility change and the `<queries>` fix?
- [ ] Can you explain what a `PendingIntent` actually grants to the receiving process?
- [ ] Can you justify when to prefer explicit over implicit intents?

---
Full depth: [deep-dive.md](./deep-dive.md) · Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md) · Launch modes & tasks: [AND004](../AND004/revision.md) · Broadcast receivers: [AND007](../AND007/revision.md)
