# IOS003 — Advanced Reference: Scenes, Sessions, Geometry and Platform Behaviour

## 1. Object graph

```
UIApplication
 ├── connectedScenes: Set<UIScene>            // live, currently connected only
 │     └── UIWindowScene
 │           ├── session: UISceneSession       // persistent record
 │           ├── windows: [UIWindow]           // usually one
 │           ├── keyWindow: UIWindow?          // iOS 15+
 │           ├── screen: UIScreen
 │           ├── activationState               // .unattached/.foregroundActive/.foregroundInactive/.background
 │           ├── activationConditions          // UISceneActivationConditions
 │           ├── sizeRestrictions              // Catalyst/iPadOS resizable windows; nil where unsupported
 │           ├── interfaceOrientation
 │           └── delegate: UIWindowSceneDelegate?
 └── openSessions: Set<UISceneSession>         // includes sessions whose scenes are disconnected
```

`connectedScenes` ≠ `openSessions`. A window the user left open but that the OS disconnected appears in `openSessions` with no corresponding entry in `connectedScenes`. Code that enumerates windows to, say, dismiss an alert everywhere must tolerate sessions with no live scene.

## 2. Geometry requests (iOS 16+)

Programmatic resizing/orientation went through `UIWindowScene` once per-VC rotation locking was deprecated:

```swift
guard let scene = view.window?.windowScene else { return }
scene.requestGeometryUpdate(.iOS(interfaceOrientations: .landscape)) { error in
    // Request can be refused — e.g. conflicting supported orientations in Info.plist
}
```

- `UIWindowScene.GeometryPreferences.iOS(interfaceOrientations:)` — orientation on iPhone/iPad.
- `.Mac(systemFrame:)` — window frame on Mac Catalyst.
- visionOS has its own size preference variant.
- The request is **advisory**: the system validates it against the app's declared supported orientations and the current environment, and calls your error handler on refusal. Pair it with `UIViewController.setNeedsUpdateOfSupportedInterfaceOrientations()` when the VC's own `supportedInterfaceOrientations` changed.
- This replaced the old `UIDevice.setValue(_:forKey:"orientation")` hack, which was private-API abuse and is now non-functional.

## 3. `sizeRestrictions` and resizable windows

```swift
if let restrictions = windowScene.sizeRestrictions {
    restrictions.minimumSize = CGSize(width: 400, height: 500)
    restrictions.maximumSize = CGSize(width: 1200, height: 900)
    // iOS 16+: allow the user to resize below the system's default minimum
    restrictions.allowsFullScreen = true
}
```

`sizeRestrictions` is `nil` on platforms/configurations where windows aren't freely resizable. With Stage Manager and the newer iPadOS windowing model, iPad windows became genuinely resizable to arbitrary sizes, so size-class assumptions baked into layout code (e.g. "iPad means `.regular` horizontally") break. Correct practice is to drive layout purely from the trait collection and `view.bounds`, never from `UIDevice.current.userInterfaceIdiom`.

## 4. Scene-specific trait and environment behaviour

- Each `UIWindowScene` carries its own `traitCollection`. Two windows of the same app can simultaneously have different size classes (one narrow in Split View, one full-width).
- `UIScreen.main` is deprecated/misleading in multi-scene contexts — use `windowScene.screen`, and prefer `window.bounds` or the trait collection for layout decisions.
- Dark mode, Dynamic Type and accessibility traits are device-wide, but a scene can locally override `overrideUserInterfaceStyle` on its window, so don't read appearance from `UITraitCollection.current` outside a view context.

## 5. Persisted per-window storage pattern

```swift
private func stateDirectory(for session: UISceneSession) -> URL {
    let base = FileManager.default.urls(for: .applicationSupportDirectory,
                                        in: .userDomainMask)[0]
    return base.appendingPathComponent("Scenes/\(session.persistentIdentifier)", isDirectory: true)
}

// AppDelegate — the only correct place to delete it
func application(_ application: UIApplication,
                 didDiscardSceneSessions sceneSessions: Set<UISceneSession>) {
    for session in sceneSessions {
        try? FileManager.default.removeItem(at: stateDirectory(for: session))
    }
}
```

Details that matter:
- `persistentIdentifier` is a system-generated string, stable for the session's whole life, and **not** reused after discard.
- `didDiscardSceneSessions` may arrive **after a cold launch** for sessions discarded while the app wasn't running, so the handler must work with no UI present and no scene connected.
- It can deliver a *set* of multiple sessions (user closes several windows from the app switcher, or "Close All").
- Failing to clean up leaks a directory per closed window forever — a slow storage leak that only shows up in long-lived installs.
- `session.userInfo` ([String: Any]?, plist-compatible) is a lighter alternative for a few values, persisted with the session and available in `willConnectTo`.

## 6. External display and CarPlay

```swift
// Info.plist declares a second configuration for the external-display role.
func application(_ application: UIApplication,
                 configurationForConnecting session: UISceneSession,
                 options: UIScene.ConnectionOptions) -> UISceneConfiguration {
    if session.role == .windowExternalDisplayNonInteractive {
        return UISceneConfiguration(name: "External", sessionRole: session.role)
    }
    return UISceneConfiguration(name: "Default Configuration", sessionRole: session.role)
}
```

- `UIWindowSceneSessionRoleExternalDisplayNonInteractive` (iOS 16+) supersedes `UIWindowSceneSessionRoleExternalDisplay`. The "non-interactive" naming reflects that this content receives no direct touch input — drive it from the main scene.
- CarPlay uses a distinct delegate protocol (`CPTemplateApplicationSceneDelegate`) and template-based UI; it cannot host arbitrary `UIView` content. Its scene connects and disconnects as the user plugs in/out, entirely independently of the phone scene's lifecycle — the cleanest real-world example of two concurrent, differently-roled scenes in one process.

## 7. Multi-scene and process-level resources

Shared, process-wide (one instance regardless of window count):
- `UIApplication.shared`, AppDelegate, background task budget, URLSession instances, push token/registration, `UNUserNotificationCenter` delegate, Core Data persistent container, audio session, location manager, `UserDefaults`.

Per scene:
- `UIWindow`, view-controller hierarchies, trait collection, state restoration activity, undo manager (if you create one per scene), first responder.

Consequences senior candidates should raise:
- **Audio/camera/location are singular hardware resources.** Two windows both trying to play video or own `AVAudioSession` conflict; arbitrate centrally and designate one scene as owner (typically the `.foregroundActive` one).
- **Memory scales roughly linearly with open windows.** Each scene holds a full view hierarchy and its image caches; jetsam limits are per-process, so a multi-window app is far closer to its ceiling. This is precisely why the OS disconnects backgrounded scenes.
- **`UNUserNotificationCenterDelegate` is app-level**, so a tapped notification must be routed to the right scene manually (via activation conditions or `requestSceneSessionActivation`).
- **Core Data/SwiftData**: one container, but give each scene its own `NSManagedObjectContext`/`ModelContext` child context so edits in one window don't thrash the other's UI before save.

## 8. Diagnostics and testing

```swift
// Inspect live state during debugging
UIApplication.shared.connectedScenes.forEach { scene in
    print(scene.session.persistentIdentifier,
          scene.session.role.rawValue,
          scene.activationState.rawValue)
}
```

- **Simulator**: multi-window is testable on iPad simulators via Split View / Stage Manager; `requestSceneSessionActivation` fails on iPhone simulators exactly as on device, which makes the error-handler fallback easy to verify.
- **Forcing a disconnect** is the hard part of testing: background a window and apply memory pressure (`xcrun simctl spawn booted notifyutil -p com.apple.system.memorystatus` style pressure, or Debug ▸ Simulate Memory Warning repeatedly) until the OS tears the scene down, then reopen and verify restoration. Many restoration bugs only surface here.
- **Verifying discard cleanup**: close a window from the app switcher while the app is terminated, relaunch, and confirm `didDiscardSceneSessions` fires and removes the right directory.
- Unit-testing scene delegates directly is low-value; the testable seams are the routing function (`handle(_ options:)`), the restoration encode/decode pair, and the per-scene state container's construction. Keep those free of UIKit so they can be tested without a scene at all.

## 9. Migration checklist (legacy → scene-based)

1. Add `UIApplicationSceneManifest`; create a `UIWindowSceneDelegate`.
2. Move `window` ownership out of AppDelegate into the scene delegate; switch to `UIWindow(windowScene:)`.
3. Move `applicationDidBecomeActive` / `WillResignActive` / `DidEnterBackground` / `WillEnterForeground` bodies into the scene equivalents — the AppDelegate versions stop firing.
4. Move `application(_:open:options:)` to `scene(_:openURLContexts:)` **plus** the `connectionOptions` path.
5. Replace `keyWindow` and `UIScreen.main` usage with scene-resolved equivalents.
6. Replace legacy `UIStateRestoring` with `stateRestorationActivity(for:)` / `scene(_:restoreInteractionStateWith:)`.
7. Only then flip `UIApplicationSupportsMultipleScenes` to `true` — and audit every singleton holding UI state, because that flag is what turns latent shared-state bugs into visible ones.
