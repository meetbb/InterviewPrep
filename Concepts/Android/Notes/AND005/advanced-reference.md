# AND005 — Android Intent System and Intent Resolution (Advanced / Platform Reference)

> Concept_ID: AND005 | Quick revision: [revision.md](./revision.md) | Core depth: [deep-dive.md](./deep-dive.md)

For **Technical Lead / Architect** preparation: framework-level intent-resolution internals and senior-architecture interview scenarios. Section 1 describes **implementation detail**, not public API contract, unless marked otherwise.

---

## Table of Contents

1. Framework Internals — How Intent Resolution Actually Works
2. Package Visibility Internals and Its Platform Rationale
3. Technical Lead / Architect Interview Questions
4. Challenging Follow-Up Questions
5. References

---

## Section 1: Framework Internals — How Intent Resolution Actually Works

**Public API vs. implementation detail**: this section describes how the framework is implemented internally, useful for building intuition but **not** a documented contract — these classes/flows can and do change across AOSP versions.

### `PackageManagerService` and `IntentResolver`

Intent-filter matching is owned by `PackageManagerService`, which internally maintains an `IntentResolver`-based index (historically `ActivityIntentResolver`, `ServiceIntentResolver`, `BroadcastIntentResolver`) — effectively a set of hash-bucketed lookup structures keyed by action string and MIME-type/scheme, built from every installed app's parsed manifest `<intent-filter>` declarations at install/scan time. Resolution is **not** a linear scan of every filter on every device — the indexing exists specifically so resolution stays fast as installed-app count grows.

### `IntentFilter.match()` and Priority

Each candidate filter's match is ultimately computed by `IntentFilter.match()` (action/category/data checks as described in the deep-dive), returning a match quality constant (e.g., exact data match vs. wildcard/type-only match) rather than a simple boolean — this quality, combined with a filter's declared `android:priority` (default 0; higher values are preferred, though apps **cannot** set priorities above certain system-reserved ranges for non-system apps on modern Android versions) and whether the user has a persistent "Always" default recorded, together determine `resolveActivity()`'s single best-match choice versus when a chooser is shown.

### Binder Call Path

Resolving and launching an Intent crosses into the system process (`system_server`) via Binder regardless of explicit/implicit — explicit intents skip the *filter-matching* work but still go through `ActivityTaskManagerService`/`ActivityManagerService` (see [AND016](../AND016/advanced-reference.md) if covered) to actually perform the component launch, permission checks, and process start-up if needed.

### Data Structure Lifecycle

The resolver index is rebuilt (incrementally, per-package) on package install/update/uninstall, and more broadly during the system's package-scan pass at boot — this is part of why a freshly-installed app's intent filters can take a brief moment to become resolvable system-wide immediately after install, in edge-case timing scenarios.

---

## Section 2: Package Visibility Internals and Its Platform Rationale

### Why the Restriction Was Introduced

Prior to Android 11, any app could call `getInstalledApplications()`/`queryIntentActivities()` freely and enumerate the user's entire installed-app list — a meaningful fingerprinting/privacy signal (installed apps can reveal sensitive inferences: health conditions, religion, financial status, etc., via which specialized apps are present). Android 11 flipped the default to **visibility must be declared**, treating the installed-app list itself as sensitive, queryable-on-a-need-to-know-basis data.

### Automatic Visibility Exemptions

Certain categories are visible **without** declaring `<queries>` — notably: apps the calling app has an existing Binder/content-provider connection to, apps that share the same `android:sharedUserId` (legacy mechanism, now discouraged), the calling app's own package, and components explicitly granted visibility via a content/file URI grant (e.g., via `FLAG_GRANT_READ_URI_PERMISSION`). The exact exemption list has evolved across releases — **verify current exemptions against official documentation** rather than relying on a fixed enumerated list in an interview answer.

### `QUERY_ALL_PACKAGES` Permission

A privileged, Play-Store-policy-gated permission exists for apps with a legitimate, broad need to see all installed packages (e.g., device-management/launcher/antivirus apps) — granting it bypasses the filtering, but Play Store review scrutinizes its declared justification specifically because of the privacy rationale behind the restriction it bypasses.

---

## Section 3: Technical Lead / Architect Interview Questions

1. How would you design a cross-app "share" integration surface for a suite of sibling apps from the same company, balancing discoverability against the Android 11+ package-visibility restriction?
2. A security review flags several exported Activities across a large app with many feature modules. How would you establish an organization-wide policy to prevent this recurring?
3. How would you decide between a plain data-based deep-link intent filter and full Android App Links verification for a new feature, considering engineering cost versus the ambiguity risk?
4. Explain the architectural implications of relying on implicit intents for critical business logic (e.g., payment hand-off) versus an explicit, versioned API contract between two apps you control.
5. How would you structure automated tests to catch a package-visibility regression (missing `<queries>`) before it reaches production, given it may not manifest on a developer's own device?
6. What's your framework for deciding when a component genuinely needs `exported="true"` versus when it's a leftover default that should be locked down?
7. How would you explain to a privacy/legal stakeholder what the Android 11 package-visibility change does and doesn't protect against?
8. Design a `PendingIntent` usage policy for a team shipping notifications across many feature modules, to avoid request-code collisions and stale-extras bugs.

### Answer Key

1. Prefer explicit intents with hard-coded component names where the sibling apps are co-developed and trusted (no resolution ambiguity, no visibility declaration needed since the package name is known at compile time); reserve implicit intents/chooser flows for genuinely user-facing, variable-target actions, declaring `<queries>` narrowly by package name for the known sibling apps rather than a broad intent-shape query.
2. Add a mandatory code-review checklist item requiring explicit justification (in the PR description or a manifest comment) for any `exported="true"` beyond the launcher Activity, paired with a lint/CI check that flags new exported components for manual security sign-off before merge.
3. Favor a plain intent filter for low-stakes, early-stage features where a chooser is acceptable UX; invest in full App Links verification once the feature is a primary, high-traffic entry point where any ambiguity (another app intercepting the link) would be a material product/business problem — the verification setup (Digital Asset Links hosting, `autoVerify`) is a one-time cost that scales well once done.
4. Implicit intents introduce resolution ambiguity and depend on runtime device state (what's installed, user defaults) that's invisible at compile time and can silently change between releases on either side — critical business logic between two apps you control should use an explicit, versioned contract (explicit intents with a documented extras schema, or a proper IPC/AIDL/API boundary) so both sides can evolve predictably and testably.
5. Add an instrumentation/integration test run specifically with the release `targetSdkVersion` against an API 30+ emulator image, asserting `queryIntentActivities()`/`resolveActivity()` for every implicit-intent code path returns the expected non-empty result — a plain unit test against mocked `PackageManager` won't catch a missing `<queries>` manifest declaration, since that's an OS-enforced manifest-level restriction.
6. A component should be exported only if there's an identified, legitimate external caller (another trusted app, the system itself for launcher/share-target roles, or a documented public integration point) — "it has an intent filter so it must be exported" is exactly the default-driven mistake to catch; absent a named caller, default to `exported="false"`.
7. It restricts which other apps' *presence and declared capabilities* an app can query by default, reducing installed-app-list fingerprinting — it does **not** prevent an app from being reached via Intent if it's genuinely exported and targeted explicitly or matched implicitly in the normal course of use; it protects discovery/enumeration, not invocation.
8. Define a centralized request-code allocation scheme (e.g., a single enum/constants file per module, reviewed for uniqueness) rather than ad hoc literals per call site, mandate `FLAG_IMMUTABLE` unless a documented exception (e.g., `RemoteInput`) applies, and require `FLAG_UPDATE_CURRENT` by default whenever a notification's content can change across re-posts with the same identity.

---

## Section 4: Challenging Follow-Up Questions

1. If two installed apps declare identical, maximum-priority intent filters for the exact same implicit Intent shape, and the user has never set an "Always" default, what determines which one the chooser lists first — and does the system silently auto-pick one?
2. Does setting `exported="false"` fully prevent another app from reaching that component via an explicit Intent, given the other app somehow knows its component name?
3. Can an app with `QUERY_ALL_PACKAGES` see a package that has deliberately tried to hide itself in some other way (e.g., no launcher icon)? What does your answer imply about the actual scope of what package visibility protects?
4. If App A grants App B a content URI with `FLAG_GRANT_READ_URI_PERMISSION`, does that alone make App A visible to App B under Android 11+ package-visibility rules for *all* purposes, or just for that specific URI?
5. Why can't a third-party app simply declare an arbitrarily high `android:priority` on its intent filter to always win resolution over a system app's equivalent filter?

### Answer Key

1. Without a persistent user default, the system shows **both** in the disambiguation chooser rather than silently auto-picking — equal-priority, equal-match-quality candidates do not get an automatic winner; auto-pick only happens when exactly one candidate exists or a sticky user preference has already been recorded. Display ordering among equals is not a documented stable contract and shouldn't be relied upon.
2. No — `exported="false"` blocks it regardless of whether the caller is implicit or explicit; "exported" governs whether **any** external app (by any means) can target the component, not just implicit/filter-based resolution. Explicit targeting by component name does not bypass the export check.
3. Yes for package enumeration/listing purposes (that's exactly what the permission is for), but this is orthogonal to other techniques an app might use to hide presence from a user (e.g., no launcher icon is a UI-level choice, not a package-visibility mechanism) — `QUERY_ALL_PACKAGES` concerns programmatic `PackageManager` visibility, not user-facing discoverability, and the two are independent axes.
4. Just for that specific URI/grant — a URI permission grant does not broadly whitelist the granting app as "visible" for unrelated `PackageManager` queries; visibility exemptions tied to content grants are scoped to the interaction that created them, not a blanket mutual-visibility relationship.
5. Modern Android restricts the effective priority range available to non-system (non-privileged, non-`-system-` partition) apps specifically to prevent this kind of priority-gaming from letting a third-party app hijack resolution that should belong to the OS or another legitimately-matching app — priority is a *tiebreaker signal* constrained by platform policy, not an unrestricted self-declared ranking.

---

## References

- Intents and Intent Filters: https://developer.android.com/guide/components/intents-filters
- Package Visibility (Android 11+): https://developer.android.com/training/package-visibility
- AOSP (framework internals verification): consult current AOSP source for `PackageManagerService` / `IntentResolver` internals, as these are not part of the stable public API and may change.
- Related: [AND004/advanced-reference.md](../AND004/advanced-reference.md) (task/launch-mode internals a resolved Activity Intent feeds into) · [AND007/advanced-reference.md](../AND007/advanced-reference.md) (broadcast-specific resolution internals, if covered)

**Note on verification**: Section 1 (resolver data structures, priority ranges) and Section 2 (automatic visibility exemptions) describe framework *implementation* and policy details that have shifted across AOSP/Play-Store-policy versions — re-confirm against current AOSP source and official package-visibility documentation when precision matters.
