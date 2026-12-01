# IOS003 — Scene Lifecycle and Multi Window Support: Deep Dive

## 1. Configuration: how UIKit decides what to create

### Info.plist declaration

```xml
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <true/>
    <key>UISceneConfigurations</key>
    <dict>
        <key>UIWindowSceneSessionRoleApplication</key>
        <array>
            <dict>
                <key>UISceneConfigurationName</key>
                <string>Default Configuration</string>
                <key>UISceneDelegateClassName</key>
                <string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
                <key>UISceneStoryboardFile</key>
                <string>Main</string>
            </dict>
        </array>
    </dict>
</dict>
```

Two independent switches that interviewers conflate:

- **Presence of `UIApplicationSceneManifest`** = the app is scene-based at all. Without it, the app uses the legacy single-window `UIApplicationDelegate` lifecycle.
- **`UIApplicationSupportsMultipleScenes`** = whether the app may have more than one window simultaneously. `false` + scene manifest = still fully scene-driven lifecycle, but capped at one scene. On iPhone, multi-window is unavailable regardless (except external display / CarPlay roles).

### Programmatic configuration

When a scene is needed, UIKit asks the AppDelegate:

```swift
func application(_ application: UIApplication,
                 configurationForConnecting connectingSceneSession: UISceneSession,
                 options: UIScene.ConnectionOptions) -> UISceneConfiguration {

    // Branch on role or on the incoming activity to pick a different UI per window type.
    if connectingSceneSession.role == .windowExternalDisplayNonInteractive {
        return UISceneConfiguration(name: "External", sessionRole: connectingSceneSession.role)
    }
    if options.userActivities.first?.activityType == "com.app.editor" {
        return UISceneConfiguration(name: "Editor", sessionRole: connectingSceneSession.role)
    }
    return UISceneConfiguration(name: "Default Configuration", sessionRole: connectingSceneSession.role)
}
```

This is the hook for **heterogeneous windows** — e.g. a main browser window and a separate compose window with a different root UI and a different delegate class. The returned configuration's name must match a plist entry, or you must set `delegateClass`/`storyboard` on the configuration object directly.

### Session roles

| Role constant | Use |
|---|---|
| `UIWindowSceneSessionRoleApplication` | Normal app windows |
| `UIWindowSceneSessionRoleExternalDisplayNonInteractive` | AirPlay / connected display mirror-independent content (iOS 16+; replaced the deprecated `...RoleExternalDisplay`) |
| `CPTemplateApplicationSceneSessionRoleApplication` | CarPlay (template UI, separate delegate protocol) |

CarPlay is the clearest demonstration of why scenes exist: the same process drives a phone UI and a CarPlay UI simultaneously, each with its own lifecycle, each backgrounding independently.

## 2. Scene creation path, step by step

**Cold launch, user taps icon:**
1. Process starts → `application(_:didFinishLaunchingWithOptions:)` (once per process; **no UI work here** in a scene app — you don't know which or how many scenes are coming).
2. `application(_:configurationForConnecting:options:)` per scene being created.
3. `scene(_:willConnectTo:options:)` — create `UIWindow(windowScene: scene)`, set `rootViewController`, call `makeKeyAndVisible()`, then inspect `session.stateRestorationActivity` and `options`.
4. `sceneWillEnterForeground(_:)` → `sceneDidBecomeActive(_:)`.

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
           options connectionOptions: UIScene.ConnectionOptions) {
    guard let windowScene = scene as? UIWindowScene else { return }

    let window = UIWindow(windowScene: windowScene)   // NOT UIWindow(frame:) — must bind to the scene
    window.rootViewController = buildRootViewController(for: session)
    self.window = window
    window.makeKeyAndVisible()

    if let activity = session.stateRestorationActivity {
        restore(from: activity)
    }
    handle(connectionOptions)
}
```

`UIWindow(frame:)` in a multi-scene app is a bug — the window isn't attached to a scene and either won't appear or attaches to the wrong screen. Always `UIWindow(windowScene:)`.

**Reconnect after a disconnect:** same path (`configurationForConnecting` → `willConnectTo`), but `session.persistentIdentifier` is unchanged and `stateRestorationActivity` carries the saved state. Your code cannot distinguish "fresh window" from "reconnected window" except by the presence of that activity and identifier — which is exactly why the identifier should key any on-disk per-window state.

## 3. Foreground/background transitions in multi-window

Each scene transitions **independently**:

- iPad Split View with two windows of your app: focusing one sends the other to `.foregroundInactive` (visible but not receiving events) — **not** `.background`. Logic that pauses video or stops timers on `sceneWillResignActive` will wrongly pause the still-visible second window. For "is the user actually looking at this?" use `.foregroundActive || .foregroundInactive`, and treat only `sceneDidEnterBackground` as off-screen.
- Stage Manager and the iPadOS 26 windowing model make multiple simultaneously-visible windows the normal case rather than the exception, so inactive-but-visible is a state you must handle correctly, not an edge case.
- Process suspension happens only when **all** scenes are backgrounded. One foreground scene keeps the whole process alive.

Background task time (`beginBackgroundTask`) is a **process-level** budget shared by all scenes, not per-scene.

## 4. Deep links, notifications, shortcuts — per-scene routing

Two code paths for every entry point:

| Entry | Cold launch (in `connectionOptions`) | Already running |
|---|---|---|
| URL / universal link | `options.urlContexts` | `scene(_:openURLContexts:)` |
| `NSUserActivity` (Handoff, Spotlight, Siri) | `options.userActivities` | `scene(_:continue:)` |
| Home-screen quick action | `options.shortcutItem` | `windowScene(_:performActionFor:completionHandler:)` |
| Notification tap | `options.notificationResponse` | `UNUserNotificationCenterDelegate` (app-level) |
| CloudKit share | `options.cloudKitShareMetadata` | `windowScene(_:userDidAcceptCloudKitShareWith:)` |

Factor routing into one function called from both paths:

```swift
private func handle(_ options: UIScene.ConnectionOptions) {
    options.urlContexts.forEach { route(url: $0.url) }
    options.userActivities.forEach { route(activity: $0) }
    if let item = options.shortcutItem { route(shortcut: item) }
}

func scene(_ scene: UIScene, openURLContexts contexts: Set<UIOpenURLContext>) {
    contexts.forEach { route(url: $0.url) }
}
```

Note that the system chooses **which scene** receives a link. By default it may reuse an existing window. To influence that, set activation conditions (see §6) — otherwise a "open this document" link may land in a window already showing a different document.

## 5. Requesting scene activation and destruction

```swift
func openDocumentInNewWindow(_ id: String) {
    let activity = NSUserActivity(activityType: "com.app.document")
    activity.targetContentIdentifier = id          // used for dedup / activation matching
    activity.userInfo = ["documentID": id]

    UIApplication.shared.requestSceneSessionActivation(
        nil, userActivity: activity, options: nil
    ) { error in
        // Called when the request fails — e.g. iPhone, or multi-scene unsupported.
        // Fall back to pushing in-place.
        self.pushDocumentInCurrentWindow(id)
    }
}
```

- First parameter `nil` → create a new session. Passing an existing `UISceneSession` → bring that window forward instead.
- `UIScene.ActivationRequestOptions.requestingScene` should be set to the scene initiating the request so the system can place the new window sensibly (side-by-side with the requester).
- The error handler is **mandatory in practice**: on iPhone the request fails and without a fallback the user taps and nothing happens.
- `requestSceneSessionDestruction` closes a window; the user sees the close animation and the system then calls `didDiscardSceneSessions`.
- `requestSceneSessionRefresh(_:)` asks the system to retake the app-switcher snapshot — call it after the window's content changes meaningfully while backgrounded.

### Drag and drop to create a window
Dragging a `UIDragItem` whose `localObject` carries an `NSUserActivity` to the screen edge lets the system spawn a new scene with that activity. You get the same `configurationForConnecting` → `willConnectTo` path with the activity in `options.userActivities`, so if your routing is already factored out, drag-to-new-window works with no extra code.

## 6. Activation conditions — steering which window handles what

```swift
let conditions = scene.activationConditions
conditions.canActivateForTargetContentIdentifierPredicate =
    NSPredicate(format: "self BEGINSWITH 'com.app.doc.'")
conditions.prefersToActivateForTargetContentIdentifierPredicate =
    NSPredicate(format: "self == %@", currentDocumentID)
```

- `canActivate...` — this window is *capable* of showing that content.
- `prefersToActivate...` — this window is *already* showing it, so route here.

Without these, "open document X" from a notification or Handoff may open a redundant second window for a document already on screen, or hijack a window the user had on something else. This is the API senior candidates are expected to name when asked "how do you avoid duplicate windows for the same content?"

## 7. State restoration in depth

```swift
func stateRestorationActivity(for scene: UIScene) -> NSUserActivity? {
    let activity = NSUserActivity(activityType: "com.app.restore")
    activity.userInfo = [
        "documentID": currentDocumentID,
        "scrollOffset": tableView.contentOffset.y,
        "selectedTab": selectedTabIndex
    ]
    return activity
}
```

- Called when the system is about to disconnect/suspend the scene. Returning `nil` means no restoration.
- The activity is stored on `session.stateRestorationActivity` and persisted by the system across process launches, for as long as the session exists.
- There is also `scene(_:restoreInteractionStateWith:)`, invoked after `willConnectTo` with the same activity — a cleaner place to restore UI once your hierarchy exists, so you aren't restoring mid-construction.
- **Keep it small.** Only property-list-compatible types; IDs and offsets, not model graphs, images, or decoded JSON. Oversized activities are dropped or truncated by the system, and the failure is silent.
- This replaces the legacy `UIStateRestoring` / `restorationIdentifier` mechanism, which was identifier-path-based, fragile against view-hierarchy refactors, and had no concept of independent windows.

## 8. Architecture: what multi-window actually demands

The lifecycle API is the easy half. The hard half is that **per-window state must not live in process-wide storage**.

| Anti-pattern | Multi-window symptom | Fix |
|---|---|---|
| `AppState.shared.currentDocument` | Both windows jump to the same document | One state/coordinator object per scene, created in `willConnectTo` |
| `static var selectedTab` | Tab selection mirrors across windows | Per-scene view model |
| Singleton holding `UIWindow` / root VC | Second window gets no UI, or steals the first's | Window owned by its scene delegate |
| Shared mutable `@Published` store driving all UI | Edits in one window visibly fight the other | Shared *model* layer (DB/cache) + per-scene *UI* state, reconciled through notifications or the persistence layer |

The correct split: **data is shared** (one source of truth — Core Data/SwiftData/SQLite/network cache, deliberately observed by every scene) while **UI/navigation state is per scene**. Senior answers call this out explicitly — "each scene gets its own view-model/coordinator tree over a shared repository."

Dependency injection matters here too: a per-scene DI container built in `scene(_:willConnectTo:)` makes the boundary structural rather than a convention people forget.

## 9. SwiftUI specifics

```swift
@main
struct MyApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    @Environment(\.scenePhase) private var scenePhase

    var body: some Scene {
        WindowGroup { ContentView() }
            .handlesExternalEvents(matching: ["document"])
        WindowGroup(id: "inspector") { InspectorView() }
    }
}

// Inside a view:
@Environment(\.openWindow) private var openWindow
openWindow(id: "inspector")
openWindow(value: documentID)     // WindowGroup(for: String.self) { ... }
```

- `WindowGroup` can be instantiated multiple times (multi-window); `Window` is explicitly single-instance.
- `scenePhase` read at `App` level reflects an aggregate across scenes; read inside a view it reflects **that view's** scene. Reading it at the wrong level produces lifecycle logic that fires once for the whole app when you wanted per-window behavior.
- `.handlesExternalEvents(preferring:allowing:)` is the SwiftUI analogue of activation conditions.
- SwiftUI gives you no `sceneDidDisconnect` / discard hook — mixing in a `UIApplicationDelegateAdaptor` for `didDiscardSceneSessions` is the standard workaround for per-window cleanup.

## 10. Interview-relevant contrasts

- **`UISceneSession` vs `UIScene`**: persistent record vs live instance.
- **`sceneDidDisconnect` vs `didDiscardSceneSessions`**: reclaim (keep data) vs permanent close (delete data).
- **`.foregroundInactive` vs `.background`**: visible-but-unfocused vs off-screen — matters for pausing work.
- **Scene-based vs legacy lifecycle**: whether AppDelegate state callbacks fire at all.
- **`UIApplicationSupportsMultipleScenes` true vs false**: multi-window capability, independent of being scene-based.
- **Shared model vs per-scene UI state**: the architectural line that makes multi-window correct.
