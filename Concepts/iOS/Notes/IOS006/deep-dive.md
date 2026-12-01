# IOS006 — App Extensions and Shared Containers: Deep Dive

**How to read this file.** It follows the life of one real invocation — a user taps *Share* in Safari and picks your app — and stops at each of the four stages from the revision notes. Each stage ends by stating what the next one receives, so the pieces join rather than stand alone. Sections 5 and 6 then widen out to the extension types that behave differently, and to the failure modes a senior engineer is expected to have met.

```
   user taps Share in Safari
          │
   ①  HOST        who launches me, with what payload
          │        → a new process, an NSExtensionContext, NSExtensionItems
          ▼
   ②  SANDBOX     what I am permitted to read and write
          │        → my own container + the App Group container + keychain group
          ▼
   ③  LIFECYCLE   how long I live, how much memory I get
          │        → a budget and a hard kill; completeRequest ends me
          ▼
   ④  HANDOFF     how the work reaches my containing app
          │        → shared file, background session, deep link, or server
   work is durable; host UI dismissed
```

---

# Stage 1 — Host: who runs you, and what they hand over

## 1.1 An extension is a bundle inside a bundle

On disk, an extension is not code linked into your app. It is a **separate signed bundle with the `.appex` extension**, living inside your app's `PlugIns/` directory:

```
MyApp.app/
├── MyApp                       ← your app's executable
├── Info.plist
└── PlugIns/
    ├── ShareExtension.appex/
    │   ├── ShareExtension      ← a DIFFERENT executable
    │   └── Info.plist          ← declares NSExtension
    └── MyWidget.appex/
```

Consequences that follow immediately, and that interviewers probe:

- **Separate bundle ID**, which must be prefixed by the app's: `com.company.app.share`. This is enforced; it is how the system knows which app contains the extension.
- **Separate provisioning profile and App ID.** Every entitlement (App Groups, push, keychain) must be enabled on *each* target independently. "It works in the app but not the widget" is very often a missing capability on the second target.
- **Separate version/build numbers that must match** the app's, or App Store validation rejects the submission.
- The extension is **discovered by the system at install time**, not at runtime. The system reads every `.appex`'s `Info.plist`, registers its `NSExtensionPointIdentifier` and activation rules into a system database, and from then on *the system*, not your app, decides when to launch it.

That last point is the heart of it: **you never launch your extension and your app never launches it either.** The system does, in response to a user action in a host app.

## 1.2 What `NSExtension` declares

```xml
<key>NSExtension</key>
<dict>
  <key>NSExtensionPointIdentifier</key>
  <string>com.apple.share-services</string>          <!-- which socket I plug into -->
  <key>NSExtensionPrincipalClass</key>
  <string>$(PRODUCT_MODULE_NAME).ShareViewController</string>
  <key>NSExtensionAttributes</key>
  <dict>
    <key>NSExtensionActivationRule</key>
    <dict>
      <key>NSExtensionActivationSupportsWebURLWithMaxCount</key><integer>1</integer>
    </dict>
  </dict>
</dict>
```

- **`NSExtensionPointIdentifier`** is the contract. It determines the protocol you must implement, the base class you inherit, the memory budget you get, and which hosts can invoke you. `com.apple.share-services`, `com.apple.widgetkit-extension`, `com.apple.usernotifications.service`, `com.apple.keyboard-service`, `com.apple.broadcast-services-upload`, and so on.
- **`NSExtensionPrincipalClass`** (UI extensions) or **`NSExtensionMainStoryboard`** names the entry point. Note the `$(PRODUCT_MODULE_NAME).` prefix — Swift classes are namespaced by module, and omitting it produces a launch failure with a nearly useless log line.
- **`NSExtensionAttributes`** holds point-specific configuration. For share/action extensions, the activation rule.

## 1.3 Activation rules: predicates, not code

Activation is evaluated **before your process starts**. If the rule does not match, your extension is simply absent from the share sheet and no code of yours ever runs — which is why "my share extension doesn't appear" is a *plist* debugging session, not a breakpoint session.

Two forms. The dictionary form is a set of convenience keys:

```xml
<key>NSExtensionActivationRule</key>
<dict>
  <key>NSExtensionActivationSupportsWebURLWithMaxCount</key>      <integer>1</integer>
  <key>NSExtensionActivationSupportsWebPageWithMaxCount</key>     <integer>0</integer>
  <key>NSExtensionActivationSupportsImageWithMaxCount</key>       <integer>10</integer>
  <key>NSExtensionActivationSupportsMovieWithMaxCount</key>       <integer>0</integer>
  <key>NSExtensionActivationSupportsFileWithMaxCount</key>        <integer>0</integer>
  <key>NSExtensionActivationSupportsText</key>                    <true/>
  <key>NSExtensionActivationSupportsAttachmentsWithMinCount</key>  <integer>1</integer>
</dict>
```

Two traps live here. **A key set to `0` means "I do not accept this type"** — and critically, in older OS behaviour, the presence of a `0` for one type alongside a non-zero for another is how you express exclusivity; omitting a key entirely is also "no". And **`SupportsWebURL` vs `SupportsWebPage` are different things**: `WebURL` gives you the page's URL; `WebPage` additionally runs a JavaScript preprocessing file in the page and hands you a dictionary of scraped values. Asking for `WebPage` when you only need the URL adds a JS file requirement and a failure mode for no benefit.

The second form is a raw `NSPredicate` string over `extensionItems`, for anything the keys cannot express:

```xml
<key>NSExtensionActivationRule</key>
<string>
SUBQUERY (
  extensionItems, $item,
  SUBQUERY (
    $item.attachments, $att,
    ANY $att.registeredTypeIdentifiers UTI-CONFORMS-TO "public.url"
  ).@count == 1
).@count == 1
</string>
```

This is powerful and brittle in equal measure: it is a string, it is not type-checked, a syntax error yields silent non-activation, and you cannot test it except by installing and looking at a share sheet. Use the dictionary form unless you genuinely need predicate logic — for example "a URL whose host is `github.com`", which the convenience keys cannot express.

**What the next stage receives:** if the predicate matched, the system spawns your process, instantiates the principal class, and sets `extensionContext` with the host's items.

## 1.4 `NSExtensionItem` and the promise model

```swift
class ShareViewController: SLComposeServiceViewController {
    override func didSelectPost() {
        guard let item = extensionContext?.inputItems.first as? NSExtensionItem else {
            extensionContext?.cancelRequest(withError: ShareError.noInput); return
        }
        Task {
            do {
                let url = try await loadURL(from: item)
                try await PendingShareStore.shared.enqueue(url: url,
                                                           comment: contentText)
                extensionContext?.completeRequest(returningItems: nil)
            } catch {
                extensionContext?.cancelRequest(withError: error)
            }
        }
    }
}
```

The shape of the payload:

- `inputItems: [Any]` — cast to `[NSExtensionItem]`. Usually one item; **do not assume one**, a multi-photo share gives several.
- Each item has `attributedTitle`, `attributedContentText` and **`attachments: [NSItemProvider]`**.
- An `NSItemProvider` is a **promise**, and this is the most important design fact in the stage. It advertises `registeredTypeIdentifiers` (UTIs) and will *produce* the data when asked. Producing it may require downloading from iCloud, transcoding a video, or rendering a preview — so it is asynchronous, it can fail, and it can be slow enough to matter against your wall-clock budget.

```swift
func loadURL(from item: NSExtensionItem) async throws -> URL {
    for provider in item.attachments ?? [] {
        if provider.hasItemConformingToTypeIdentifier(UTType.url.identifier) {
            return try await withCheckedThrowingContinuation { cont in
                provider.loadItem(forTypeIdentifier: UTType.url.identifier,
                                  options: nil) { value, error in
                    if let url = value as? URL { cont.resume(returning: url) }
                    else { cont.resume(throwing: error ?? ShareError.wrongType) }
                }
            }
        }
    }
    throw ShareError.wrongType
}
```

Two refinements a senior answer should include:

- **Prefer `loadFileRepresentation` / `loadInPlaceFileRepresentation` over `loadDataRepresentation` for media.** A data representation materialises the whole asset in your heap — the fastest way to hit the memory ceiling in Stage 3. A file representation gives you a URL you can copy or stream, and the in-place variant may avoid a copy entirely. The file it hands you is **valid only inside the completion block**; copy it into your App Group container before returning.
- **Negotiate types, don't assume.** Walk `registeredTypeIdentifiers` in your own order of preference. Safari may offer a URL *and* a page snapshot *and* plain text for the same share; which you pick changes what the user gets.

## 1.5 The return trip

Three ways out, and exactly one must happen:

| Call | Meaning to the host |
|---|---|
| `completeRequest(returningItems:completionHandler:)` | Success. Items you return replace the input — this is what makes an **Action extension** a transformer (e.g. translate selected text in place). Share extensions return `nil`. |
| `cancelRequest(withError:)` | Failure. The host may surface the error. Also the correct call for "user tapped Cancel". |
| `open(_:completionHandler:)` | Ask the system to open a URL — **only available to some extension points**, and notably *not* share extensions. |

If you call none of them, the host's UI stays up and your process stays alive until the system reaps it. The user's experience is a frozen share sheet. If you call one **twice**, behaviour is undefined and in practice you get a crash or a log complaint — guard with a flag if your completion paths can race.

The completion handler of `completeRequest` fires *after* the host has been told, and your process is torn down immediately after; **do not start work there**. Anything that must survive goes to Stage 4.

---

# Stage 2 — Sandbox: what you are allowed to touch

## 2.1 Three containers, not one

Your app and your extension each get their own private container, and the App Group adds a third that both may open:

```
Data containers on device
├── <app-uuid>/                         ← app only
│     Documents/  Library/  tmp/
├── <appex-uuid>/                       ← extension only  (yes, it has its own)
│     Documents/  Library/  tmp/
└── Shared/AppGroup/<group-uuid>/       ← both, IF both are entitled
      Library/Preferences/group.com.company.app.plist
      <whatever you create>
```

Reading this picture answers several interview questions at once:

- **`UserDefaults.standard` in the extension is a different plist file** from the app's. Nothing is shared. The widget that "lost the auth token" read `.standard`.
- **`FileManager.default.urls(for: .documentDirectory, ...)` in the extension** points at the extension's own container — real, writable, and invisible to your app. Also wiped unpredictably, since nothing manages it.
- The shared container has **no `Documents` directory by default** and is not backed up the way `Documents` is; you create the structure and you choose exclusion from backup via `isExcludedFromBackup`.

```swift
enum SharedStorage {
    static let groupID = "group.com.company.app"

    static var container: URL {
        guard let url = FileManager.default
                .containerURL(forSecurityApplicationGroupIdentifier: groupID) else {
            // nil means: entitlement missing on THIS target, or ID typo,
            // or provisioning profile doesn't include the group.
            preconditionFailure("App Group not configured for this target")
        }
        return url
    }

    static let defaults = UserDefaults(suiteName: groupID)!
}
```

`containerURL(forSecurityApplicationGroupIdentifier:)` returning `nil` is the canonical "entitlement missing" signal, and it is worth crashing loudly in debug: a silent fallback to `.standard` creates a bug that reproduces only on device, only sometimes.

## 2.2 How the App Group is actually enforced

The group identifier is written into both binaries' **code-signing entitlements**, as `com.apple.security.application-groups`. At launch, the kernel's sandbox (via `sandboxd` and the container manager) grants each process a read/write extension to the group's directory **because the signed entitlement says so**. Two implications:

- **It is signature-based, not runtime-based.** You cannot add a group at runtime, and you cannot guess another app's group. Two apps from *different teams* cannot share a group, because the group ID is namespaced to the Team ID in provisioning. (Two apps from the *same* team can, and this is the legitimate mechanism for an app suite sharing a login.)
- **The grant is directory-wide and symmetrical.** Every target in the group can read and write everything in it. There is no per-file ACL. So an App Group is a **deliberate removal of a trust boundary** — which is why secrets belong in the keychain group with its own access controls, not in a group plist.

## 2.3 Keychain sharing, and the detail people miss

```swift
var query: [String: Any] = [
    kSecClass as String:            kSecClassGenericPassword,
    kSecAttrService as String:      "com.company.app.auth",
    kSecAttrAccount as String:      "accessToken",
    kSecAttrAccessGroup as String:  "ABCDE12345.com.company.shared",  // TeamID-prefixed
    kSecAttrAccessible as String:   kSecAttrAccessibleAfterFirstUnlock
]
```

- The access group is declared in the `keychain-access-groups` entitlement on **both** targets and must be **Team-ID prefixed** in the query (the entitlement value may use the `$(AppIdentifierPrefix)` build variable).
- **`kSecAttrAccessible` is the detail that bites.** A Notification Service extension or a widget timeline refresh can run **before the device has been unlocked since boot**. An item stored as `kSecAttrAccessibleWhenUnlocked` is cryptographically unavailable then, and your keychain read returns `errSecInteractionNotAllowed` — not "not found". Anything background code needs must be `AfterFirstUnlock`. Anything you want gone on passcode removal uses `...ThisDeviceOnly`.
- If you need the item on **only** one target, don't put it in the shared group. Scope deliberately.

## 2.4 Concurrency: the part App Groups do not solve

Two processes, one directory, no coordination. Everything below is on you.

**Plain files — `NSFileCoordinator`.** It is the system's advisory lock, respected by all processes that use it (and ignored by those that don't, so it only works if every writer participates):

```swift
let coordinator = NSFileCoordinator(filePresenter: nil)
var coordError: NSError?
coordinator.coordinate(writingItemAt: url, options: .forReplacing,
                       error: &coordError) { target in
    try? data.write(to: target, options: .atomic)
}
```

Note the two layers: `NSFileCoordinator` serialises **across processes**; `.atomic` makes the write **crash-safe within** the process (write to temp, then rename). You want both, because the extension can be killed between any two instructions.

**Core Data / SQLite — WAL plus history.** Put the store in the group container and keep three things true:

1. **WAL journal mode** (Core Data's default since iOS 7). A reader does not block the writer, which is what makes concurrent app + extension access viable at all. Remember that WAL means **three files** — `store.sqlite`, `-wal`, `-shm` — so any code that copies or deletes "the database" must handle all three or you corrupt it.
2. **Persistent history tracking**, so each process can discover what the other wrote:

```swift
let desc = container.persistentStoreDescriptions.first!
desc.setOption(true as NSNumber,
               forKey: NSPersistentHistoryTrackingKey)
desc.setOption(true as NSNumber,
               forKey: NSPersistentStoreRemoteChangeNotificationPostOptionKey)
// then observe .NSPersistentStoreRemoteChange and merge transactions
```

   Without this, the app's in-memory context happily serves stale objects after the extension wrote new ones — a bug that looks like "my share didn't save" when in fact it saved and the app can't see it.
3. **Short write transactions and `SQLITE_BUSY` tolerance.** An extension that opens a transaction and is then memory-killed leaves a hot journal; the next opener must recover it. Keep extension writes to a single small save, and never hold a transaction across an `await` on network I/O.

**The honest alternative.** For a share extension, the most robust design is often to avoid shared-database writes entirely: the extension appends one **immutable file per pending item** (a JSON blob plus any copied media) into a `Pending/` directory, with an atomic write and a UUID filename. Nothing can conflict, because nothing is ever mutated; the app enumerates the directory, imports into Core Data in its own process, and deletes. This trades a little latency for the elimination of an entire class of corruption bug — and it is the design I would defend in an interview.

**What the next stage receives:** a process that knows where it may write, and a payload already copied somewhere durable.

---

# Stage 3 — Lifecycle: budgets, kills, and the app that isn't running

## 3.1 Your containing app is not running

This deserves its own statement because so much follows from it:

- **`UIApplication.shared` is unavailable in extension targets** — it is marked unavailable, so this is a compile error, not a runtime surprise. There is no app delegate, no `applicationState`, no `openURL` on the shared app, no `beginBackgroundTask`.
- **Your singletons are empty.** The extension's process has its own copy of every `static let shared`. Any cache, logged-in user, or feature-flag snapshot you expect to be warm is cold. This is the number-one source of "works in the app, nil in the extension".
- **Code shared between app and extension must be extension-safe.** In a shared framework target, set **"Require Only App-Extension-Safe API" = YES**. The build then fails if the shared code touches `UIApplication`, which is exactly what you want — it finds the problem at compile time in CI rather than at runtime on a user's device.

```swift
// A shared framework compiled for both must guard app-only paths:
#if !EXTENSION                  // custom flag on the app target only
    UIApplication.shared.isIdleTimerDisabled = true
#endif
```

Prefer, though, to **architect the dependency away**: have the shared layer expose a protocol and let the app inject the `UIApplication`-backed implementation. Conditional compilation that multiplies gets unreadable fast.

## 3.2 The budgets, and what exceeding them does

| Extension point | Memory, order of magnitude | Wall clock |
|---|---|---|
| Broadcast Upload (ReplayKit) | **~50 MB** — the tightest | long-lived |
| Notification Service | **~24 MB** | **~30 s**, then your fallback content ships |
| Widget / timeline provider | **~30 MB** | short, and reload budget is rationed by the system |
| Share / Action (UI) | **~120 MB** | until `completeRequest`, but the user is waiting |
| Keyboard | modest | lifetime of the keyboard |

State these as approximate and version-dependent — they have changed across OS releases and differ by device class. What does **not** change is the behaviour: **crossing the limit produces an immediate `EXC_RESOURCE` / jetsam kill with no warning callback.** `didReceiveMemoryWarning` is not a lifeline here; by the time you would react, you're dead. You must *design* under the budget rather than respond to pressure.

The practical rules that follow:

```swift
// NEVER: UIImage(data:) on a camera-resolution photo in an extension.
// A 12 MP HEIC decodes to roughly 48 MB of bitmap — over budget on its own.

// DO: let ImageIO decode straight to the size you need.
func thumbnail(from url: URL, maxPixel: CGFloat) -> CGImage? {
    guard let src = CGImageSourceCreateWithURL(url as CFURL, nil) else { return nil }
    return CGImageSourceCreateThumbnailAtIndex(src, 0, [
        kCGImageSourceCreateThumbnailFromImageAlways: true,
        kCGImageSourceThumbnailMaxPixelSize: maxPixel,
        kCGImageSourceCreateThumbnailWithTransform: true
    ] as CFDictionary)
}
```

And the structural one: **don't boot your app in your extension.** A share extension that initialises the analytics SDK, the crash reporter, the image cache, the full DI container and a Core Data stack with thirty entities can spend most of its budget before showing UI. Factor the shared framework so an extension can pull in *persistence and models* without *networking, UI kit and SDKs*.

## 3.3 Termination, and designing for being killed

Your process can disappear at any instant: memory kill, user swiping the host away, host app crash, system pressure. There is **no guaranteed "you are about to die" callback** — `viewWillDisappear` is not that, and nothing fires on a jetsam kill.

So: **every write must be individually survivable.** That means atomic writes, append-only pending records, and no multi-step state machines whose intermediate states are invalid. The test to run is the brutal one: kill the extension's process from Xcode at a random moment during a share, then launch the app and confirm the user sees either "nothing happened" or "it worked" — never a half-imported record or an unopenable store.

**What the next stage receives:** durable intent on disk, and possibly a system-managed transfer already in flight.

---

# Stage 4 — Handoff: getting the work home

## 4.1 Pattern 1 — persist the intent, let the app do the work (default choice)

```swift
struct PendingShare: Codable {
    let id: UUID
    let url: URL?
    let comment: String
    let mediaFilenames: [String]
    let createdAt: Date
}

// In the extension — fast, small, atomic:
func enqueue(_ pending: PendingShare, media: [URL]) throws {
    let dir = SharedStorage.container.appendingPathComponent("Pending/\(pending.id)",
                                                             isDirectory: true)
    try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
    for src in media {
        try FileManager.default.copyItem(
            at: src, to: dir.appendingPathComponent(src.lastPathComponent))
    }
    let json = try JSONEncoder().encode(pending)
    try json.write(to: dir.appendingPathComponent("manifest.json"), options: .atomic)
}
```

Write the manifest **last**, atomically. That single ordering choice makes the record self-validating: a directory without a manifest is an incomplete share the app can safely delete, and a directory with one is guaranteed complete. The app drains `Pending/` on launch and on foreground, imports, and removes each directory.

Why this is usually right: the extension's budget problem disappears (it copies bytes and exits), there is no concurrent database writer, and a mid-flight kill leaves garbage that is trivially identifiable. The cost is **latency** — nothing reaches your server until the user next opens the app. If that is unacceptable, layer pattern 2 on top; don't replace pattern 1 with it.

## 4.2 Pattern 2 — background `URLSession` that outlives the extension

For "the upload must happen even if the app is never opened":

```swift
let id = "com.company.app.share.upload"       // unique per extension
var cfg = URLSessionConfiguration.background(withIdentifier: id)
cfg.sharedContainerIdentifier = SharedStorage.groupID   // mandatory in an extension
cfg.isDiscretionary = false
let session = URLSession(configuration: cfg, delegate: self, delegateQueue: nil)

// Upload FROM A FILE in the shared container — not from Data, not from a temp URL.
session.uploadTask(with: request, fromFile: fileInSharedContainer).resume()
extensionContext?.completeRequest(returningItems: nil)   // safe: the system owns the transfer
```

The mechanics worth knowing precisely:

- **`sharedContainerIdentifier` is required.** Without it, a background session created in an extension fails — the `nsurlsessiond` daemon must be able to reach both the source file and its bookkeeping, and the extension's private container is not a stable place for either.
- **The session identifier must be unique per process type.** Two different extensions, or an extension and the app, sharing one identifier produces undefined delegate routing.
- **The transfer survives your death.** `nsurlsessiond` performs it. When it completes, the system relaunches your **containing app** in the background and calls `application(_:handleEventsForBackgroundURLSession:completionHandler:)` — the *app* gets the completion, not the extension. So the app must be able to recreate a session with the same identifier and handle results for work it never started. Store the bookkeeping (which upload corresponds to which pending record) in the shared container.
- **Upload from a file, not `Data`.** A `Data` body is held in memory and does not survive process death.

## 4.3 Pattern 3 — open the containing app

```swift
// Allowed for some extension points (notification content, today-style, keyboards
// with open access via a responder walk). NOT share extensions.
extensionContext?.open(URL(string: "myapp://import?id=\(pending.id)")!)

// WidgetKit uses the declarative form instead — no extensionContext at all:
Link(destination: URL(string: "myapp://order/\(order.id)")!) { OrderRow(order) }
// or, for a whole-widget tap target:
.widgetURL(URL(string: "myapp://summary")!)
```

This is a direct bridge to [IOS005](../IOS005/revision.md): the extension produces a deep link, the app routes it. The important discipline is that the URL should carry an **identifier, not a payload** — pass the pending record's UUID and let the app read the record from the shared container. URLs are length-limited, visible in logs, and a terrible place for user content.

## 4.4 Pattern 4 — the server as the meeting point

The extension posts to your API and the app learns about it through normal sync. Fully decoupled, works across devices, no shared-container concurrency at all. The costs: a network round trip inside your time budget, auth credentials must be reachable from the extension (keychain access group, `AfterFirstUnlock`), and token refresh must be safe to perform from two processes at once — a detail people forget, and it causes the "extension refreshed the token and invalidated the app's" bug. Make refresh idempotent, or keep refresh in the app and let the extension tolerate a 401 by falling back to pattern 1.

---

# 5. The types that behave differently

Everything so far generalises from the share extension. Four extension points break the pattern enough to need their own notes.

## 5.1 WidgetKit — not a UI extension at all

A widget is **not** a view controller that runs. You supply a **timeline** of entries; the system renders them into static snapshots *in your process*, archives them, and displays them later with your process dead.

```swift
struct Provider: TimelineProvider {
    func placeholder(in: Context) -> Entry { .preview }
    func getSnapshot(in: Context, completion: @escaping (Entry) -> Void) { ... }
    func getTimeline(in: Context, completion: @escaping (Timeline<Entry>) -> Void) {
        let entries = nextSixHoursOfEntries()
        completion(Timeline(entries: entries, policy: .after(Date().addingTimeInterval(3600))))
    }
}
```

Consequences:

- **No interactivity beyond links and (iOS 17+) App Intents.** There is no `UIView` event loop, no animation driven by your code, no network call at tap time.
- **Reloads are rationed.** `WidgetCenter.shared.reloadTimelines(ofKind:)` is a *request*. The system budgets refreshes per widget per day based on usage, battery and frequency. A widget that assumes minute-fresh data is misdesigned; it should render correctly from whatever the shared container last held, and say when that was.
- **Data comes from the App Group** (or an App Intent query), and the app must call `reloadTimelines` after it writes. Writing without reloading is the stale-widget bug; reloading on every keystroke burns the budget and the system starts ignoring you.
- Memory is tight (~30 MB) and the view must render **synchronously** from the entry — no async image loading in the body.

## 5.2 Notification Service extension — 30 seconds, then the fallback ships

```swift
override func didReceive(_ request: UNNotificationRequest,
                         withContentHandler handler: @escaping (UNNotificationContent) -> Void) {
    self.handler = handler
    self.best = request.content.mutableCopy() as? UNMutableNotificationContent
    // decrypt, localise, download an attachment...
    handler(best!)
}

override func serviceExtensionTimeWillExpire() {
    // Called just before the ~30 s guillotine. Ship the best you have.
    handler?(best ?? UNNotificationContent())
}
```

This is the one extension point with an **explicit expiry callback**, and failing to implement `serviceExtensionTimeWillExpire` is the classic bug: the system delivers the *original, unmodified* payload, so the user sees `"New message"` instead of the decrypted text. Also required: the push payload must set `"mutable-content": 1`, and it must have a visible `alert` — a silent push does not invoke the service extension.

## 5.3 Custom keyboard — the privacy-maximal case

- **No network access by default.** `RequestsOpenAccess = false` keyboards are denied network, shared container access *and* the ability to read most things. Setting it to `true` requires the user to grant "Full Access" in Settings, and App Review will ask why.
- Even with open access, you cannot read the text field's full contents — only the limited `UITextDocumentProxy` context around the insertion point.
- It lives as long as the keyboard is up, in **any** app, which makes it the extension where a memory leak or a hang is most visible and most damaging.

## 5.4 Broadcast Upload — ~50 MB while handling video

ReplayKit hands you `CMSampleBuffer`s of the whole screen at display rate, inside roughly 50 MB. You cannot buffer frames; you must encode or discard in real time, and `CMSampleBuffer`s must be released promptly or the pool starves and frames drop. This is the extension where the memory budget is the entire engineering problem, and the usual architecture is a tiny extension that does nothing but hand encoded chunks to a shared-container ring buffer or a socket.

---

# 6. Debugging and failure modes

## 6.1 How to attach a debugger

Extensions don't launch from the Run button in the usual way. Three approaches, in order of usefulness:

1. **Select the extension scheme and Run.** Xcode asks which host app to launch; pick Safari/Photos/Messages. Xcode installs, waits, and attaches when the system spawns your `.appex`.
2. **Debug → Attach to Process by PID or Name**, then trigger the extension manually. Necessary when the launch is system-initiated (a widget refresh, a push arriving).
3. **For widgets and notification extensions, add `os_log` generously and read Console.app**, filtering by subsystem. Breakpoints distort the timing of things that are on a wall clock, and a 30-second budget is easy to blow by stepping.

## 6.2 The failure table

| Symptom | Most likely cause |
|---|---|
| Extension absent from share sheet | Activation rule doesn't match, predicate syntax error, or extension not installed (reinstall the app) |
| Launches then immediately crashes, useless log | `NSExtensionPrincipalClass` missing the `$(PRODUCT_MODULE_NAME).` prefix |
| `containerURL(forSecurityApplicationGroupIdentifier:)` returns `nil` | App Group capability missing **on this target**, ID typo, or stale provisioning profile |
| Share sheet spins forever | No `completeRequest`/`cancelRequest` on some code path (usually the error path) |
| Widget empty or stale | Read `UserDefaults.standard` instead of the suite; or app never called `reloadTimelines`; or reload budget exhausted |
| `EXC_RESOURCE` in crash logs | Memory ceiling — almost always full-size image decode or `Data`-buffered media |
| Keychain read fails only in background | `kSecAttrAccessibleWhenUnlocked` on an item needed before first unlock |
| Core Data store won't open after a share | Mid-write kill without WAL/coordination, or a copy/delete that handled `.sqlite` but not `-wal`/`-shm` |
| Notification shows the raw/original payload | `serviceExtensionTimeWillExpire` not implemented, handler never called, or `mutable-content` missing |
| Upload from extension fails silently | `sharedContainerIdentifier` not set on the background configuration, or uploading from `Data`/temp URL |
| Shared framework won't compile for the extension | Touches `UIApplication`; that's "Require Only App-Extension-Safe API" doing its job |
| App Store validation rejects the build | Extension version/build doesn't match the app's, or bundle ID isn't prefixed by the app's |

## 6.3 The review and architecture checklist

- Every exit path calls `completeRequest` or `cancelRequest`, exactly once. Guard against double-calling.
- Media loaded as **file representations**, downsampled with ImageIO, never `UIImage(data:)`.
- Shared container access goes through **one** type (`SharedStorage` above) so the group ID exists in one place and a missing entitlement fails loudly.
- Secrets in the **keychain access group** with `AfterFirstUnlock`, never in the group plist.
- Pending work is **append-only and atomic**, manifest written last.
- Shared framework builds with app-extension-safe API required; no `#if` sprawl where injection would do.
- The kill test: terminate the extension mid-operation and confirm the app sees a clean all-or-nothing state.
- The entitlement test: run on a **device** with a fresh profile, not just the simulator, which is laxer about group containers.
