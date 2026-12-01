# IOS006 — App Extensions and Shared Containers

> Depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md) · Questions: [interview-questions.md](./interview-questions.md)

---

## Simple Definition

An **app extension** is a small, single-purpose binary that your app ships with, but that **the system runs inside someone else's screen** — a share sheet, the keyboard, the Lock Screen, Safari, Siri.

The one sentence that generates every other fact in this topic:

> **An extension is a separate process with its own bundle, its own sandbox and its own lifecycle. It is not your app. It cannot talk to your app directly, and your app is not running.**

Everything that feels surprising about extensions — why `UIApplication.shared` is unavailable, why your singleton cache is empty, why you need App Groups, why it dies after a few seconds — follows from that one fact.

A **shared container** (App Group) is the fix for the resulting isolation: a directory and a `UserDefaults` suite that two sandboxes are both allowed to open.

## Why It Exists

Before iOS 8, apps were **islands**. The only ways to move data between apps were custom URL schemes (see [IOS005](../IOS005/revision.md)) and the system pasteboard. You could not add a share target, a custom keyboard, or a widget — those were Apple's alone.

Apple needed to let third-party code run inside system UI **without** giving up the security model that makes iOS iOS. Three constraints had to hold simultaneously:

1. **Third-party code must run in a trusted context** — your share extension renders inside Mail's share sheet. Mail must not be compromised by your bug or your crash.
2. **The host app's data must stay private** — your share extension sees only what the host explicitly offers, not Mail's mailbox.
3. **Your own app's data must be reachable** — a share extension that cannot write into your app's database is useless.

The answer is **process separation plus narrow, declared channels**: the extension runs in its own process (constraint 1 and 2), and App Groups open exactly one explicitly-entitled door back to your app's data (constraint 3).

**Analogy.** Think of your app as a **shop** and an extension as a **pop-up stall your shop operates inside someone else's department store**.

- The stall has your branding and sells your goods, but it **stands on the host's floor** and must obey the host's rules (it gets a small footprint, a short lease, and it can be shut down at any moment if it blocks the aisles).
- The stall staff **cannot walk into the department store's back office** — they see only what the store hands them at the counter (the host's items).
- The stall also **cannot walk into your own shop's stockroom** — different building. So you rent a **shared warehouse unit** that both the shop and the stall hold a key to. That warehouse is the App Group container, and the key is the entitlement.

Where the analogy breaks: two real staff can shout to each other, but the two processes genuinely cannot — there is **no shared memory and no live messaging**; they communicate only by **leaving things in the warehouse** and discovering them later. And the stall's lease is enforced by a jailer: exceed the memory budget and the process is killed outright, not warned.

## The one mental model: four questions

Every fact about extensions answers exactly one of these. Naming the right question is most of the diagnosis.

| # | Question | Owns |
|---|---|---|
| **1. Host** | Who is running me, and what did they give me? | `NSExtensionContext`, `NSExtensionItem`, the activation rules |
| **2. Sandbox** | What am I allowed to touch? | Entitlements, App Group container, keychain group |
| **3. Lifecycle** | How long do I live and how much memory do I get? | System-imposed budgets; `completeRequest` / `cancelRequest` |
| **4. Handoff** | How do I get work to my containing app? | Shared container, `openURL`, background `URLSession`, server |

Questions 1 and 3 are about the **host relationship** — get them wrong and the extension is killed or hangs. Questions 2 and 4 are about **data** — get them wrong and the extension works but the data never arrives.

---

## 1. Host — extension types and what each receives

| Type | Runs inside | Typical lifetime | Hard constraint to remember |
|---|---|---|---|
| **Share** | Any app's share sheet | Seconds to a minute | Must `completeRequest`; upload via background session or App Group hand-off |
| **Action** | Share sheet / text selection | Seconds | Transforms content and returns it to the host |
| **Widget (WidgetKit)** | Home/Lock Screen, StandBy | Not interactive in the old sense; timeline-driven | No live UI loop; you supply **timeline entries**, system renders snapshots |
| **Notification Content / Service** | Notification UI / delivery path | **Service: ~30 s** | Service extension must call the handler; mutable content required |
| **Custom Keyboard** | Any text field | As long as keyboard is up | No network **unless** `RequestsOpenAccess`; heaviest privacy scrutiny |
| **Siri / App Intents** | Siri, Shortcuts, Spotlight | Short | Resolve → confirm → handle phases |
| **Safari Web Extension** | Safari | Page-scoped | JS content scripts + native handler |
| **Share/File Provider** | Files app, other apps' pickers | Long-ish, repeated | Must be stateless across invocations |
| **Broadcast Upload (ReplayKit)** | System screen recording | Long | **~50 MB memory cap** — the tightest in the system |

The pattern to carry into an interview: **the host decides when you run, what you see, and when you die.** You never decide.

### What you get handed

```swift
// Inside a Share extension
guard let item = extensionContext?.inputItems.first as? NSExtensionItem,
      let provider = item.attachments?.first else { return }

if provider.hasItemConformingToTypeIdentifier(UTType.url.identifier) {
    provider.loadItem(forTypeIdentifier: UTType.url.identifier) { data, error in
        let url = data as? URL
        // ... do work, then ALWAYS finish:
        self.extensionContext?.completeRequest(returningItems: nil)
    }
}
```

Three things to notice:
- Input arrives as **`NSItemProvider`s, loaded asynchronously** — a provider is a *promise* of data, not the data. The host may materialise it lazily (a photo may still be in iCloud).
- You must call **`completeRequest(returningItems:)` or `cancelRequest(withError:)`** exactly once. Forget it and the host's UI hangs until the system tears you down.
- `extensionContext` is your **only** channel to the host. There is no `UIApplication.shared`.

### Activation rules — why your extension doesn't appear

Declared in `Info.plist` under `NSExtensionActivationRule`. The common bug is claiming the wrong type or a count of zero:

```xml
<key>NSExtensionActivationRule</key>
<dict>
  <key>NSExtensionActivationSupportsWebURLWithMaxCount</key><integer>1</integer>
  <key>NSExtensionActivationSupportsImageWithMaxCount</key><integer>10</integer>
</dict>
```

A missing extension in the share sheet is almost always **activation rules**, not code — the code never ran.

---

## 2. Sandbox — App Groups and shared containers

### Setup (both targets)

1. Enable **App Groups** capability on the **app** and the **extension**.
2. Use the identical identifier, `group.com.company.app`.
3. Both must be signed with the same Team ID.

### The three things an App Group shares

```swift
let id = "group.com.company.app"

// 1. A shared directory on disk
let dir = FileManager.default
    .containerURL(forSecurityApplicationGroupIdentifier: id)!

// 2. A shared UserDefaults suite
let defaults = UserDefaults(suiteName: id)!

// 3. (via a separate entitlement) a shared keychain access group
```

**Critical:** `UserDefaults.standard` in the extension is **not** your app's standard defaults — extensions get their own. Reading a token from `.standard` in a widget is the single most common extension bug. There is **no** shared `.standard`.

### What App Groups do NOT give you

- **Not shared memory.** Two processes, two heaps.
- **Not notification.** Writing a file does not wake the other side. Widgets need `WidgetCenter.shared.reloadTimelines(ofKind:)`; apps need to re-read on foreground.
- **Not concurrency safety.** Both processes can write simultaneously. Core Data/SQLite need coordination (see below).

### Core Data / SQLite in a shared container

Put the store in the App Group directory, and then handle the fact that **two processes may open it at once**:

- Use **WAL** mode (Core Data's default) so a reader doesn't block a writer.
- Use `NSFileCoordinator` for plain-file reads/writes, or `NSPersistentStoreRemoteChangeNotificationPostOptionKey` + **persistent history tracking** for Core Data so each process can catch up on the other's changes.
- Expect `SQLITE_BUSY` and design retries; don't hold long write transactions in an extension that may be killed mid-flight.

The data-corruption story to be able to tell: an extension killed by the memory limiter **mid-write**, with no WAL and no coordination, leaves a store that the app then fails to open. That is why coordination is not optional.

### Keychain sharing

A separate mechanism from App Groups: `keychain-access-groups` entitlement, plus `kSecAttrAccessGroup` on every query. Use this — not `UserDefaults` — for tokens and credentials. Also mind `kSecAttrAccessible`: a widget refreshing before first unlock cannot read `WhenUnlocked` items; use `AfterFirstUnlock` for anything background code needs.

---

## 3. Lifecycle — budgets and termination

| Extension | Approximate memory ceiling |
|---|---|
| Broadcast Upload | ~50 MB |
| Notification Service | ~24 MB (and ~30 s wall clock) |
| Widget | ~30 MB |
| Share / Action | ~120 MB (higher, still far below an app) |

Numbers vary by OS version and device — **know the ordering and the order of magnitude, not exact figures**, and say so. The behaviour to be certain about: **exceeding the limit is an immediate `EXC_RESOURCE` kill, not a warning.** There is no `didReceiveMemoryWarning` rescue.

Practical consequences:
- Never decode a full-resolution image. Use `CGImageSourceCreateThumbnailAtIndex` / `ImageIO` downsampling.
- Stream to disk; don't build a `Data` in memory.
- Don't initialise your app's whole DI graph, analytics SDK and image cache in an extension. Factor a small shared framework.

And the hard rule: **your containing app is not running** while the extension runs, and launching it is not permitted from most extension types. `UIApplication.shared` is unavailable at compile time in extension targets for this reason. Only `UIViewController.extensionContext?.open(_:)` exists, and only some types may use it (notably **not** share extensions; widgets use `widgetURL`/`Link`).

---

## 4. Handoff — getting the work home

Four patterns, in order of preference:

1. **Shared container + flag, app does the work.** Extension writes a pending record and returns instantly. The app, on next launch, drains the queue. Simplest and most robust — the extension's job becomes "persist the intent."
2. **Background `URLSession` from the extension.** For uploads that must happen even if the app is never opened. Requires `sharedContainerIdentifier` on the configuration so the file lives where both can see it, and a **unique session identifier per extension**. If the extension dies, the system continues the transfer and wakes the **containing app's** `handleEventsForBackgroundURLSession`.
3. **`open(_:)` deep link into the app.** Only for types allowed to do it (widgets, notification content). Pairs directly with [IOS005](../IOS005/revision.md).
4. **Server as the meeting point.** Extension posts to your API; app syncs. Decouples entirely, costs a round trip, needs auth available to the extension (keychain group).

```swift
// Pattern 2: upload that survives the extension's death
var cfg = URLSessionConfiguration.background(withIdentifier: "com.app.share.upload")
cfg.sharedContainerIdentifier = "group.com.company.app"   // ← without this it fails
let session = URLSession(configuration: cfg, delegate: self, delegateQueue: nil)
session.uploadTask(with: request, fromFile: fileInSharedContainer).resume()
extensionContext?.completeRequest(returningItems: nil)     // safe to finish now
```

---

## Trade-offs to state out loud

**Use an extension when** the value is in being present in someone else's context: appearing in a share sheet, on the Lock Screen, in Siri, in the Files app.

**Avoid / be careful when**
- The work is heavy (large media processing) — the memory cap will kill you; hand off instead.
- You need your app's full object graph — the startup cost alone can exceed the budget.
- You need live two-way communication with the app — it does not exist; redesign around persistence.
- The data is sensitive — an App Group is readable by **every** target in the group; it is a trust boundary you are deliberately removing.

**If implemented poorly:** the share sheet spins and the user force-quits (missing `completeRequest`); the widget shows stale or empty data (read `.standard`, or never reloaded timelines); the database corrupts (no coordination + mid-write kill); the extension is rejected in review (keyboard with full access and no justification); or app launch slows because the extension's framework pulled in the world.

## 60-second recall

- Extension = **separate process, separate sandbox, separate bundle**; your app is **not** running.
- `extensionContext` is the only channel to the host; **always** `completeRequest` / `cancelRequest`.
- Inputs are `NSItemProvider` **promises**, loaded async.
- Missing from the share sheet → **activation rules**.
- App Group gives **directory + `UserDefaults(suiteName:)` + (separately) keychain group**. Never `.standard`.
- No shared memory, no notification, no concurrency safety — add WAL, file coordination, persistent history.
- Memory kills are **immediate**; broadcast ≈ 50 MB is the tightest.
- Handoff: prefer **persist-the-intent**; use background `URLSession` with `sharedContainerIdentifier` when it must complete without the app.
