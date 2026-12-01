# IOS006 — Senior Engineer Interview Questions

Grouped by the four stages, so you can tell which layer a question is really probing.

## Stage 1 — Host

1. What *is* an app extension, structurally? Describe what ships on disk and what the runtime relationship to your app is.

2. Why did Apple choose a separate process rather than loading the extension into the host? Give the two alternative designs and the specific failure of each.

3. Walk through everything that happens between a user tapping Share in Safari and your view controller's `viewDidLoad`. Name the daemons.

4. Your share extension doesn't appear in the share sheet. Why is a breakpoint useless here, and what do you actually inspect?

5. Explain `NSExtensionActivationRule`. When would you drop to the raw `NSPredicate` form, and what do you lose by doing so?

6. What's the difference between `NSExtensionActivationSupportsWebURLWithMaxCount` and `...SupportsWebPageWithMaxCount`? Which do you want for a read-later app, and why is the other one worse?

7. `NSItemProvider` is described as a promise. What does that mean concretely, and name two reasons loading can be slow or fail.

8. Why should you prefer `loadFileRepresentation` over `loadDataRepresentation` for a photo? Tie your answer to Stage 3.

9. The file URL from `loadFileRepresentation` is only valid inside the completion block. Explain the mechanism that makes that true, not just the rule.

10. What are the three ways out of an extension, and what happens if you call none? If you call one twice?

11. An Action extension can change the host's content; a Share extension can't. Which API expresses that difference?

## Stage 2 — Sandbox

12. Describe the container layout for an app with one extension and one App Group. How many containers exist?

13. A colleague stores the auth token in `UserDefaults.standard` from the app and reads it in the widget. It's always nil. Explain precisely why, and what the fix is.

14. How is an App Group actually enforced? Walk the chain from Xcode checkbox to kernel grant.

15. Why can't two apps from different developer teams share an App Group? Is that a policy or a structural limit?

16. `containerURL(forSecurityApplicationGroupIdentifier:)` returns `nil` on device but works in the simulator. List the causes.

17. Why are secrets wrong in an App Group plist but acceptable in a keychain access group? Be specific about what each mechanism enforces.

18. A Notification Service extension reads a token from the keychain and gets `errSecInteractionNotAllowed`, but only occasionally. Diagnose it, and say why retrying won't help.

19. App and share extension both write to one Core Data store. Name everything you must configure, and the specific bug each item prevents.

20. Why does WAL mode matter for a shared store? What does "three files" mean for any code that copies or deletes the database?

21. Does `UserDefaults.didChangeNotification` fire in the app when the extension writes to the shared suite? Defend your answer and say what the correct architecture is.

22. Argue for an append-only pending-directory design over writing directly to a shared Core Data store from a share extension. Then argue the other side.

23. `NSFileCoordinator` is advisory. What does that mean, and when does it fail to protect you?

## Stage 3 — Lifecycle

24. Why is `UIApplication.shared` unavailable in an extension target? Note that it's a compile error, not a runtime one — why is that the better design?

25. Your shared framework's `AnalyticsManager.shared` has a logged-in user in the app and nil in the extension. Explain why, and why this is the single most common extension bug.

26. What does "Require Only App-Extension-Safe API" do, and why would you deliberately turn it on for a framework rather than relying on code review?

27. You need one line of `UIApplication` behaviour in shared code. Compare `#if` conditional compilation with protocol injection and pick one.

28. Rank the extension memory budgets by tightness and give orders of magnitude. Then say which parts of your answer are contractual and which are implementation detail.

29. What exactly happens when you exceed an extension's memory limit? Distinguish it from a jetsam pressure kill, and explain why "the device had 2 GB free" is not a defence.

30. A share extension crashes on large photos. Walk through the fix, including the actual API and roughly why a 12 MP image is fatal.

31. Is there a reliable "about to be terminated" callback for a share extension? What follows for how you structure writes?

32. Describe the kill test you'd run before shipping an extension that writes to a shared store.

## Stage 4 — Handoff

33. Give the four ways an extension can get work to its containing app, and your default choice with justification.

34. In the pending-directory design, why is the manifest written **last** and atomically? What invariant does that buy?

35. Why is `sharedContainerIdentifier` mandatory on a background `URLSession` created in an extension?

36. An upload starts in a share extension and the extension dies. Who completes the transfer, and which process gets the completion callback? What must that process be able to reconstruct?

37. Why upload from a file rather than a `Data` body in an extension?

38. A widget taps through to a detail screen. Which API, and why should the URL carry an ID rather than the payload?

39. Can a share extension open its containing app? What about a notification content extension or a widget? Explain the inconsistency.

40. Your extension and app both refresh the same OAuth token and the app's session keeps dying. Diagnose it and give two fixes of differing ambition.

## Type-specific

41. Why is a WidgetKit widget "not a UI extension"? Describe the timeline model and what it means for interactivity.

42. A user complains their widget is five hours stale. List causes in order of likelihood.

43. `WidgetCenter.shared.reloadTimelines` is a request, not a command. What are the consequences for a widget that wants near-live data, and how do you design around it?

44. What does a Notification Service extension do, what must the push payload contain, and what's the classic bug when `serviceExtensionTimeWillExpire` isn't implemented?

45. Why can't a custom keyboard reach the network by default? Is that enforced by API or by sandbox, and why does the distinction matter?

46. Broadcast Upload gets ~50 MB while handling full-screen video. What architecture does that force?

47. iOS 17 made widgets interactive via App Intents. What changed structurally, and what is the broader direction Apple has been moving extensions in since iOS 14?

## Cross-cutting and design

48. Design a read-later app's share extension end to end: types accepted, what the extension does, how work reaches the app, and what happens offline.

49. You're asked to add a share extension to an app whose startup wires 40 dependencies. What do you change before writing any extension code?

50. Is it safe to cache a parsed config in a static inside a file-provider extension across invocations? Justify from the platform's guarantees, not from observed behaviour.

51. What App Store validation failures are specific to extensions, and what causes each?

52. Someone proposes using an App Group as an IPC channel with a polling timer. Critique it and propose the alternative for each extension type.

53. An App Group removes a trust boundary. Explain what that means, and when you'd deliberately *not* put an extension in the group.
