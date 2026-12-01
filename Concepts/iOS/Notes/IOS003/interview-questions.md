# IOS003 — Senior Engineer Interview Questions

1. Explain the difference between `UIScene`, `UISceneSession` and `UISceneDelegate`. Which one survives a process relaunch, and which one can exist without the others?

2. `sceneDidDisconnect(_:)` vs `application(_:didDiscardSceneSessions:)` — what triggers each, and which one is the correct place to delete a window's persisted data? What's the user-visible bug if you get this backwards?

3. An app adopts the scene lifecycle but keeps its save logic in `applicationDidEnterBackground`. What happens, and why?

4. Walk through the exact callback order for a cold launch of a scene-based app up to the first window being interactive. Where does `didFinishLaunchingWithOptions` fit, and what should *not* go in it?

5. How does per-scene state restoration work? What exactly do you put in the `NSUserActivity`, and what happens if you put a decoded model object in there?

6. A deep link works when the app is already running but does nothing on cold launch. Diagnose it.

7. On iPad, the user has two windows of your app side by side and taps into the left one. What activation state does the right one enter? Why does it matter for a video player or a timer?

8. Your app's "open document in new window" button does nothing on iPhone. Why, and what's the correct implementation?

9. A team flips `UIApplicationSupportsMultipleScenes` to `true` and suddenly both windows always show the same document. What's the root cause, and how do you restructure the app?

10. What's the correct way to obtain the currently active window in a multi-scene app, and why is `UIApplication.shared.keyWindow` wrong?

11. Two windows are open on the same document. A notification arrives for that document. How do you make sure it routes to the window already showing it rather than opening a third?

12. Which resources are process-wide versus per-scene? Name a hardware resource that causes conflicts in multi-window and explain how you'd arbitrate it.

13. In SwiftUI, how does `@Environment(\.scenePhase)` map onto the UIKit scene states, and what does it *not* give you? How do you handle window-discard cleanup in a pure SwiftUI app?

14. How do you programmatically change a window's orientation or size on modern iOS, and why is the API designed to be able to refuse your request?

15. You need to verify your state restoration actually works. How do you force the system to disconnect a scene, and why do many restoration bugs only appear in that scenario?

16. Walk through migrating a legacy single-window UIKit app to the scene lifecycle with multi-window support. What's the ordering of steps, and which step is most likely to expose latent bugs?
