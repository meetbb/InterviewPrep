# IOS003 — Scene Lifecycle and Multi Window Support

> Depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md) · Questions: [interview-questions.md](./interview-questions.md)

---

## Simple Definition

A **scene** (`UIScene`, in practice `UIWindowScene`) is one instance of your app's UI. The scene-based lifecycle (iOS 13+) splits what used to be one app lifecycle into **process-level** events (`UIApplicationDelegate`) and **per-window UI** events (`UIWindowSceneDelegate`), so a single process can drive several independent windows at once.

## Why It Exists

- iPadOS multi-window, Split View, Stage Manager, external displays, CarPlay and Mac Catalyst all need **more than one UI instance per process**. The old `UIApplicationDelegate` model assumed exactly one window.
- Each window must background, foreground and restore **independently** — the user can background one window of your app while another stays visible.
- The OS needs to destroy and recreate individual windows under memory pressure without killing the process.

## The three objects to keep straight

| Object | Lifetime | What it is |
|---|---|---|
| `UISceneSession` | Persists across launches until the user closes the window | The **persistent record** of a window: `persistentIdentifier`, `role`, `configuration`, `stateRestorationActivity`, `userInfo` |
| `UIScene` / `UIWindowScene` | Live only while the UI is connected | The **live, in-memory** scene object; holds `windows`, `screen`, `activationState` |
| `UISceneDelegate` | Matches its scene | Your per-window delegate, named in `Info.plist` or returned from `configurationForConnecting` |

**Session is the record; scene is the running instance.** A session can outlive its scene (window exists but got disconnected to reclaim memory); a scene never outlives its session.

## Lifecycle callbacks

| Callback | Where | Fires |
|---|---|---|
| `application(_:configurationForConnecting:options:)` | AppDelegate | System needs a new scene; return a `UISceneConfiguration` |
| `scene(_:willConnectTo:options:)` | SceneDelegate | Scene created/reconnected — build `UIWindow`, set root VC, handle `connectionOptions` |
| `sceneWillEnterForeground(_:)` | SceneDelegate | Scene moving to foreground (cold or from background) |
| `sceneDidBecomeActive(_:)` | SceneDelegate | Scene has focus and receives events |
| `sceneWillResignActive(_:)` | SceneDelegate | Focus lost (another window focused, call banner, app switcher) |
| `sceneDidEnterBackground(_:)` | SceneDelegate | Scene off-screen — **the real save point** |
| `sceneDidDisconnect(_:)` | SceneDelegate | System tore down the UI to reclaim resources; **session survives** |
| `application(_:didDiscardSceneSessions:)` | AppDelegate | User **permanently closed** window(s) — delete that session's persisted data |

`UIScene.ActivationState`: `.unattached`, `.foregroundActive`, `.foregroundInactive`, `.background`.

## Disconnect vs. Discard — the single most-tested distinction

| | `sceneDidDisconnect` | `didDiscardSceneSessions` |
|---|---|---|
| Triggered by | OS reclaiming memory from a backgrounded window | User swiping the window away in the app switcher |
| Session fate | **Kept** — may reconnect later | **Destroyed** permanently |
| Your job | Release UI/resources, **keep** persisted state | **Delete** that session's saved data/files |
| Delivery | While app is running | While running, or at next launch if the app wasn't running |

Deleting user data in `sceneDidDisconnect` is a real bug: the user reopens the window and their draft is gone.

## Critical fact: AppDelegate state callbacks go silent

Once an app adopts scenes, UIKit **stops calling** these on `UIApplicationDelegate`:

- `applicationDidBecomeActive` / `applicationWillResignActive`
- `applicationDidEnterBackground` / `applicationWillEnterForeground`
- `application(_:open:options:)`

The scene equivalents replace them. `didFinishLaunchingWithOptions` still runs once per process; `applicationWillTerminate` remains unreliable. Putting save logic in the AppDelegate methods of a scene app is a silent no-op — a very common interview trap.

## Session handling essentials

```swift
// Open a new window programmatically (iPad / Catalyst; no-op-with-error on iPhone)
let activity = NSUserActivity(activityType: "com.app.document")
activity.userInfo = ["documentID": id]
UIApplication.shared.requestSceneSessionActivation(
    nil,                      // nil = new session; pass a session to bring it forward
    userActivity: activity,
    options: nil,
    errorHandler: { error in print(error) }
)

// Close a window
UIApplication.shared.requestSceneSessionDestruction(session, options: nil, errorHandler: nil)

// Update the app-switcher snapshot after changing content
UIApplication.shared.requestSceneSessionRefresh(session)
```

- `UIApplicationSupportsMultipleScenes` (in `UIApplicationSceneManifest`) must be `true` for multi-window; otherwise activation requests bring the single existing scene forward instead of creating one.
- `session.persistentIdentifier` is stable across launches — use it as the key for per-window persisted state (e.g. a directory or DB row per window).

## State restoration (scene-based)

```swift
// Save: return a lightweight activity describing what this window was showing
func stateRestorationActivity(for scene: UIScene) -> NSUserActivity? {
    return currentDocumentActivity()
}

// Restore: read it back on reconnect
func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
           options: UIScene.ConnectionOptions) {
    if let activity = session.stateRestorationActivity {
        restore(from: activity)
    }
}
```

Restoration is **per scene**, carried by an `NSUserActivity`. Store small identifiers (IDs, paths, scroll position), never model objects or large blobs — the payload is archived by the system and should stay in the low-kilobyte range.

## `connectionOptions` — launch reasons arrive per scene

`UIScene.ConnectionOptions` tells you *why* this scene opened: `urlContexts`, `shortcutItem`, `notificationResponse`, `userActivities`, `cloudKitShareMetadata`. Handle them in `scene(_:willConnectTo:options:)` for a cold open, and in `scene(_:openURLContexts:)` / `scene(_:continue:)` while already running. Missing the `willConnectTo` path is why "deep link works when app is open, does nothing from cold launch" bugs happen.

## SwiftUI mapping

| UIKit | SwiftUI |
|---|---|
| `UIWindowScene` | `WindowGroup` (multiple instances) / `Window` (single) |
| Activation state | `@Environment(\.scenePhase)` → `.active`, `.inactive`, `.background` |
| `requestSceneSessionActivation` | `@Environment(\.openWindow)` |
| `requestSceneSessionDestruction` | `@Environment(\.dismissWindow)` |
| AppDelegate hooks | `@UIApplicationDelegateAdaptor` |

`scenePhase` has **no `.unattached`** and no disconnect/discard distinction — for discard cleanup in SwiftUI you still need an adaptor AppDelegate implementing `didDiscardSceneSessions`.

## Essential technical facts

- `UIApplication.shared.keyWindow` is deprecated and **wrong** in multi-scene apps. Resolve the foreground-active scene instead:
  ```swift
  let window = UIApplication.shared.connectedScenes
      .compactMap { $0 as? UIWindowScene }
      .first { $0.activationState == .foregroundActive }?
      .keyWindow
  ```
- `connectedScenes` includes scenes in `.background` and `.foregroundInactive` — always filter by `activationState`, never take `.first`.
- **Singletons are per-process, not per-scene.** Any UI state in a singleton (current document, selected tab, navigation path) becomes shared mutable state across windows. This is the #1 architectural failure when adding multi-window support.
- Scene-based lifecycle applies even when multi-window is disabled — iPhone apps still get exactly one scene and must use scene callbacks.
- Each scene owns its own view-controller hierarchy and `UIWindow`; memory scales per open window.

## Common mistakes

1. Saving/restoring or clearing data in `sceneDidDisconnect` instead of `didDiscardSceneSessions`.
2. Leaving save logic in `applicationDidEnterBackground` in a scene-based app (never called).
3. Holding per-window UI state in a singleton or `static` property.
4. Using `keyWindow` / `connectedScenes.first` to find "the" window.
5. Handling deep links only in `scene(_:openURLContexts:)` and missing the cold-launch `connectionOptions` path.
6. Putting full model objects into the restoration `NSUserActivity`.

## Rapid-revision checklist

- [ ] Stated session (persistent record) vs. scene (live instance) vs. delegate.
- [ ] Explained disconnect vs. discard and which one deletes data.
- [ ] Named the AppDelegate callbacks that stop firing under scenes.
- [ ] Described per-scene state restoration via `NSUserActivity`.
- [ ] Explained why singletons break multi-window and what replaces them.
- [ ] Showed the correct way to get the active window without `keyWindow`.
