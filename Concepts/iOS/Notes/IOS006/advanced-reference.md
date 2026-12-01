# IOS006 — App Extensions and Shared Containers: Advanced Reference

This file explains the **platform machinery**: which daemons exist, who decides to launch your extension, how the IPC actually works underneath `NSExtensionContext`, how the sandbox grant is issued, and what jetsam does to you. The goal is that when an interviewer asks "what is actually happening when I tap Share?", you can narrate the system, not just the API.

---

## 1. Architecture before components

The extension system is a **brokered plug-in architecture**. Three parties, and crucially the two you care about never touch each other:

```
 ┌───────────────────────────────┐          ┌───────────────────────────────┐
 │  HOST PROCESS                 │          │  EXTENSION PROCESS (.appex)   │
 │  (Safari, Mail, Photos…)      │          │  your ShareViewController     │
 │                               │          │                               │
 │  UIActivityViewController     │          │  NSExtensionContext            │
 │  NSItemProvider (vends)       │          │  NSItemProvider (consumes)     │
 └──────────────┬────────────────┘          └───────────────┬───────────────┘
                │                                            │
                │        ✗ no direct connection ✗            │
                │                                            │
        ┌───────▼────────────────────────────────────────────▼───────┐
        │                      THE BROKER                            │
        │  pkd (plugin kit daemon) — discovery, matching, launching   │
        │  launchd / xpcproxy      — process spawn                    │
        │  NSXPCConnection         — the actual message channel       │
        │  sandboxd + containermanagerd — entitlement-based grants    │
        │  RunningBoard / jetsam   — budgets, assertions, termination  │
        └─────────────────────────────────────────────────────────────┘
```

**Why a broker at all?** Because the alternative designs all fail one of Apple's three requirements:

- *Load the plug-in into the host's process* (the classic desktop model) — fastest, and rejected outright: a crash in your code takes down Mail, and your code would inherit Mail's sandbox, including its mailbox.
- *Let the apps talk directly over IPC* — requires each to know the other exists and to trust it, and gives you a channel to probe other apps. Both are privacy and security failures.
- *Broker it* — the host says "I need something that can handle a URL", the broker finds candidates, launches the winner in a fresh sandbox, and connects the two ends to **itself**, mediating. Neither side learns anything about the other beyond the declared payload.

The cost of brokering is latency (a process spawn on every share, which is why the share sheet has a perceptible beat before third-party UI appears) and the complete absence of shared state — which is the thing you spend your engineering effort working around, via App Groups.

---

## 2. The components, and why each exists

### 2.1 `pkd` — PlugInKit daemon

The registry and matchmaker. `NSExtension` is a thin Foundation veneer over **PlugInKit** (`PlugInKit.framework`, private), and `pkd` is its daemon.

- **At install time** it scans the app bundle's `PlugIns/` directory, reads each `.appex`'s `NSExtension` dictionary, and records: the extension point identifier, the activation rule, the principal class, the bundle ID, and the containing app. This is why an extension appears only after an install/update, and why deleting and reinstalling the app is a legitimate fix for "my extension vanished".
- **At invocation time** it is given the extension point and the candidate `NSExtensionItem`s, evaluates each registered extension's activation predicate against them, and returns the matching set. The host renders that set as rows in the share sheet.
- **It owns the launch.** When the user picks a row, `pkd` asks `launchd` to spawn the `.appex` and then hands the two ends of an XPC connection to host and extension.

The thing to internalise: **activation is predicate evaluation in a daemon, against metadata, before any of your code exists.** That is why a non-appearing extension can never be debugged with a breakpoint.

### 2.2 `launchd` + `xpcproxy` — the spawn

`.appex` bundles are not launched like apps. `launchd` spawns a generic `xpcproxy` stub which then `exec`s your extension binary with the right identity. During this the process is given:

- its own **PID and address space** (nothing is shared with host or containing app);
- its **code-signing identity**, from which entitlements are read;
- a **sandbox profile** for its extension point — notably different per point, which is where "keyboards have no network without open access" is actually enforced. It is not a library check your code could bypass; it is a kernel-level sandbox denial.

### 2.3 `NSXPCConnection` — what `extensionContext` really is

`NSExtensionContext` is a **proxy object over an XPC connection** to the host (brokered by `pkd`). This explains behaviours that are otherwise mysterious:

- **Everything is asynchronous and can fail.** `loadItem(forTypeIdentifier:)` crosses a process boundary; the host may be slow, suspended, or gone.
- **Items must be serialisable.** `NSItemProvider` payloads must conform to `NSSecureCoding` or be file-backed, because they travel as XPC messages. You cannot pass a live object graph, a delegate, or a closure.
- **`completeRequest` is a message, not a return.** It tells the host, over XPC, that the activity is finished; the host then dismisses its UI and `pkd` tears you down. If you never send it, the host is still waiting on a connection that is technically healthy — hence a spin rather than an error.
- **File URLs cross the boundary as sandbox extensions.** When the host vends a file, the kernel issues your process a *sandbox extension token* granting access to that one path, often for a limited window. This is exactly why the URL from `loadFileRepresentation` is documented as valid only inside the completion block: outside it, the token may have been revoked, and your read fails with a permission error on a path that visibly exists.

### 2.4 `containermanagerd` + `sandboxd` — how App Groups are granted

The grant chain, in order:

1. You enable the App Groups capability; Xcode writes `com.apple.security.application-groups = [group.com.company.app]` into the target's `.entitlements`.
2. The provisioning profile (issued against your Team ID) must *also* list the group; the group identifier is namespaced to the team, which is why cross-team sharing is impossible by construction.
3. At signing, the entitlement is embedded in the binary's code signature. **It is now immutable** — this is why there is no runtime API to join a group.
4. At launch, the kernel validates the signature, `containermanagerd` creates or locates the group container (`/private/var/mobile/Containers/Shared/AppGroup/<uuid>/`), and `sandboxd` installs a profile granting that process read/write to that path.
5. `containerURL(forSecurityApplicationGroupIdentifier:)` then just asks the container manager for the path. **It returns `nil` when step 2, 3 or 4 did not happen** — which is why `nil` means "configuration problem", never "not created yet".

The grant is **path-level and symmetric**: every entitled target gets full read/write to the whole subtree, with no per-file ACLs. There is no mechanism to let the extension write but not read, or to hide one file from one target. That is the architectural reason secrets belong in the keychain, whose access groups are enforced per-item by `securityd` with its own class-based encryption.

### 2.5 `securityd` and keychain classes

Keychain items are encrypted per-item with keys derived from the device key hierarchy, and the **protection class** determines which key is available when:

| Class | Key available |
|---|---|
| `...WhenUnlocked` | only while the device is unlocked |
| `...AfterFirstUnlock` | from first unlock after boot until shutdown |
| `...Always` (deprecated) | always |
| `...WhenPasscodeSetThisDeviceOnly` | unlocked, passcode set, no backup migration |

A widget timeline refresh or a notification service extension can legitimately run **before first unlock** (right after a reboot, with a push arriving). The `WhenUnlocked` item is then not merely unreadable by policy — the decryption key does not exist in memory. `securityd` returns `errSecInteractionNotAllowed`. No retry inside that process will help; the fix is the protection class, chosen at write time.

### 2.6 RunningBoard and jetsam — the budget enforcers

Modern iOS manages process lifetime through **RunningBoard**, which holds *assertions* describing why a process may live and at what priority. When `pkd` launches your extension for a user-visible share sheet, an assertion exists that says "foreground-ish, user is waiting". When the host dismisses, the assertion drops and you are suspended then killed.

Memory is enforced by **jetsam**, the memory-pressure killer, with a **per-extension-point high-water-mark limit**. Two distinct mechanisms, often conflated:

- **Jetsam pressure kills** — the system is short on memory and evicts by priority. You get `didReceiveMemoryWarning`-style pressure notices if you're in a position to receive them.
- **High-water-mark `EXC_RESOURCE` kills** — your process exceeded *its own* ceiling. This is **not** a pressure event; it fires on a plentiful-memory device. There is **no warning callback**, the crash report shows `EXC_RESOURCE / MEMORY_RESOURCE / high watermark memory limit exceeded`, and in Xcode it can look like a hang-then-disappear rather than a crash.

That distinction is a good senior-level answer: extensions are killed by **their own ceiling**, far more often than by system pressure, which is why "the device had plenty of free RAM" is not a defence.

---

## 3. Execution sequence: one share, end to end

```
 1. User taps Share in Safari.
 2. Safari builds NSExtensionItems, vending NSItemProviders (promises, not data),
    and presents UIActivityViewController.
 3. UIActivityViewController asks pkd: "share-services extensions matching these items?"
 4. pkd evaluates every registered NSExtensionActivationRule against the items'
    registeredTypeIdentifiers and counts. → candidate list.
 5. Share sheet renders rows. (Your code has still never run.)
 6. User taps your row.
 7. pkd → launchd → xpcproxy → exec of YourShare.appex.
       • entitlements read from the signature
       • sandbox profile for com.apple.share-services installed
       • App Group path granted by containermanagerd (if entitled)
 8. NSXPCConnection established, brokered by pkd. Foundation wraps the extension
    end as `extensionContext`.
 9. Principal class instantiated; your view controller's lifecycle begins.
10. You call loadFileRepresentation → XPC round trip → host materialises the asset
    (possibly downloading from iCloud) → kernel issues a sandbox extension token
    for the temp path → your completion block runs.
11. You copy bytes into the App Group container (now, while the token is valid)
    and write a manifest atomically.
12. You call completeRequest → XPC message → Safari dismisses its sheet.
13. RunningBoard assertion drops; your process is suspended, then terminated.
14. Later: your app launches, enumerates Pending/, imports, deletes.
    OR: nsurlsessiond finishes a transfer you started and relaunches your APP
        in the background to deliver the completion.
```

Steps 3–5 are the ones people omit, and they are where half the bugs live.

---

## 4. Data flows between app and extension

There are exactly four, and they differ in **who initiates** and **when the other side learns**:

| Flow | Initiator | Delivery | Notification of the other side |
|---|---|---|---|
| App Group file / defaults | either process | immediate on disk | **none** — the other side must poll or be told |
| Core Data + persistent history | either | immediate | `NSPersistentStoreRemoteChange` notification (if enabled) |
| `WidgetCenter.reloadTimelines` | app → widget | system-scheduled | the system calls `getTimeline` again |
| Background `URLSession` | extension → server → app | system-managed | app's `handleEventsForBackgroundURLSession` |

The row to memorise is the first: **a shared container is storage, not a message bus.** `UserDefaults` does post `didChangeNotification`, but **only within the process that changed it** — it is not cross-process for app-group suites, and relying on it is a classic incorrect assumption. (`NSUbiquitousKeyValueStore` and `NSFileCoordinator`'s `NSFilePresenter` callbacks *do* cross boundaries, with their own caveats and costs.)

So the correct architecture is: **the reader re-reads at a moment it controls** — app foreground, widget timeline request, app launch — rather than expecting a push.

---

## 5. Public API guarantees versus implementation detail

Interviewers reward knowing which is which, because it tells them whether you'd build something that breaks next September.

**Guaranteed public contract** — build on these:
- `NSExtensionContext` (`inputItems`, `completeRequest`, `cancelRequest`, `open` where available), `NSExtensionItem`, `NSItemProvider`.
- `FileManager.containerURL(forSecurityApplicationGroupIdentifier:)`, `UserDefaults(suiteName:)`, `kSecAttrAccessGroup`.
- `NSFileCoordinator`, Core Data persistent-history and remote-change options.
- `URLSessionConfiguration.background(withIdentifier:)` + `sharedContainerIdentifier`.
- The *existence* of a memory limit per extension point, and that exceeding it terminates you.
- `WidgetCenter`, `TimelineProvider`, `UNNotificationServiceExtension` including `serviceExtensionTimeWillExpire()`.

**Implementation detail — observe, never depend on:**
- **The numeric limits** (~50 MB broadcast, ~24 MB notification service, ~30 MB widget, ~120 MB share). They have moved across releases and vary by device. Quote them as approximate.
- **The ~30 s notification service window.** The *callback* is contractual; the number is not.
- **Widget reload frequency.** Entirely at the system's discretion, adaptive to user behaviour and battery. There is no guaranteed minimum interval.
- **PlugInKit itself** (`pkd`, `PKService`, `PKHost`) — private framework. Linking against it or reading its databases is a rejection.
- **Container UUID paths.** Always resolve via `FileManager`; never persist an absolute container path across launches, since the UUID can change on restore or reinstall. (This is also true inside the app, and a classic Core Data "store missing after restore" bug.)
- **Which app wins a duplicate claim**, ordering within the share sheet (the user reorders it), and whether the host materialises an asset eagerly or lazily.
- **Whether your extension process is reused** between invocations. Sometimes it is warm. **Never assume either way**: always reset per-invocation state, and never cache across invocations as if it were a guarantee.

That last point deserves emphasis because it is a real production bug class. A file-provider or keyboard extension that holds state in a static and gets reused will serve the previous invocation's data; the same code with a cold spawn works fine. The design rule is **idempotent, stateless invocation handling** — read what you need from the shared container at the start of each request.

---

## 6. Version landmarks

| Release | Change, and why it mattered |
|---|---|
| iOS 8 | App extensions introduced (share, action, today, photo editing, custom keyboard, document provider) plus App Groups. The first crack in app isolation. |
| iOS 9 | `LSApplicationQueriesSchemes` required for `canOpenURL` — closed an app-enumeration fingerprinting vector (see [IOS005](../IOS005/revision.md)). |
| iOS 10 | Notification **service** and **content** extensions; `UserNotifications` framework. Rich/decrypted notifications become possible. |
| iOS 11 | File Provider extensions reworked around the Files app; document browser. |
| iOS 12 | Siri Shortcuts / `INIntent`; broadcast upload maturity. |
| iOS 13 | Scene-based lifecycle, which changes how the **containing app** receives deep links from extensions. `ASWebAuthenticationSession`. |
| iOS 14 | **WidgetKit replaces Today extensions** — the model shifts from "a running view controller" to "a timeline of rendered snapshots". App Clips. |
| iOS 15 | Safari **Web Extensions** on iOS; notification summary/interruption levels. |
| iOS 16 | Lock Screen widgets, Live Activities (`ActivityKit` — an extension-like process with its own tight budget), WidgetKit on watchOS complications. |
| iOS 17 | **Interactive widgets** via App Intents (buttons and toggles without launching the app); StandBy. The first real break in "widgets aren't interactive". |
| iOS 18+ | Controls (Control Center / Lock Screen / Action button) as a widget-family extension point; continued App Intents consolidation as the universal "expose your app's capabilities" mechanism. |

The trajectory worth naming in an interview: Apple has moved from **"extensions are small UI processes"** toward **"extensions declare intents and timelines, and the system renders and schedules them."** WidgetKit and App Intents are both instances of that shift — you describe capability and data, the system owns execution. It gives the platform control over battery and memory, and it removes the long-lived third-party process from system UI.

---

## 7. Reasoned trade-off summary

| Decision | Choose this | Because |
|---|---|---|
| Heavy media work in a share extension | Copy bytes, hand off to the app | ~120 MB budget and a waiting user; the app has orders of magnitude more headroom |
| Upload must happen without the app opening | Background `URLSession` + `sharedContainerIdentifier` | `nsurlsessiond` owns the transfer and survives your death |
| Share data between app and extension | App Group container | Only mechanism with a signed, kernel-enforced grant |
| Share **secrets** | Keychain access group, `AfterFirstUnlock` | Per-item encryption and class-based availability; group plists have neither |
| Shared Core Data store | WAL + persistent history + remote-change notifications | Two writers, and the reader must learn about the other's commits |
| Pending work queue | Append-only directories, manifest written last | Survives an unannounced kill at any instruction |
| Need two-way live comms | Redesign — it does not exist | No shared memory, no direct IPC between app and extension |
| Code shared by both | Framework with app-extension-safe API required | Compile-time failure beats a runtime surprise on a user's device |
