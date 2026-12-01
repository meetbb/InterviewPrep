# IOS005 — Senior Engineer Interview Questions

Grouped by the four stages, so you can tell which layer a question is really probing.

## Stage 1 — Declare

1. Compare custom URL schemes and universal links. What is the one structural difference everything else follows from?

2. Why is a custom URL scheme insecure? Walk through how an attacker exploits it against an OAuth callback, and what you'd do if you were forced to keep a custom-scheme redirect.

3. List the server requirements for `apple-app-site-association` and name the real failure each one prevents. Which is the most common mistake in production?

4. Your AASA file loads fine in your browser but universal links don't work. Give two reasons that are consistent with both facts.

5. Why did `components` replace `paths`? Show an AASA snippet that keeps `/product/promo` on the web while `/product/*` opens the app, and explain why the ordering matters.

6. Someone adds `applinks:shop.com` to the entitlement but never deploys the file. What happens, and why does the design require both halves?

7. Why does `canOpenURL` return `false` for an app you can see on the home screen? What's the better modern pattern, and why is it better beyond just working?

## Stage 2 — Resolve

8. Walk through what happens between an app being installed and a universal link opening it. Which components are involved and where does the Team ID come from?

9. You fix your AASA file and redeploy. How long until users' devices pick it up, and why can't you force it? What are the two caches involved?

10. Name the situations where iOS deliberately keeps the user in Safari even though your setup is correct. What single test eliminates all of them at once?

11. A universal link works on your colleague's phone and not yours, same app build. What's your first hypothesis and your first action?

12. What does `?mode=developer` do, what does it require, and why must it never ship?

## Stage 3 — Deliver

13. Name the four delivery callbacks and say which link type and which app state each covers. What's the single most common bug in this stage?

14. A universal link doesn't arrive as a URL. What does it arrive as, where's the payload, and what check must you perform first — and what breaks if you skip it?

15. Deep linking stopped working entirely after a scene-lifecycle migration, with no crash and no log. Diagnose it.

16. Why does `openURLContexts` deliver a `Set`? What's in `UIOpenURLContext.options`, and why is `sourceApplication` unusable for authorisation?

17. Universal links, Handoff, Spotlight, Siri, widgets and notification taps are all entry points. How do you structure delivery so adding a seventh entry point touches no navigation code?

18. In a multi-window iPad app, a link for a document already open creates a third window. How do you fix it?

## Stage 4 — Route

19. Describe your routing pipeline from URL to visible screen. Why separate parsing from navigation, and what does that buy you in tests?

20. A deep link works on the second tap but not the first. What's the cause and what's the fix?

21. A link arrives requiring sign-in. Describe the flow end to end, and explain why "is the app authenticated" is the wrong question to ask.

22. A link lands the user three levels deep. Compare three successive pushes against `setViewControllers`, and explain what each gives you for Back behaviour and idempotency.

23. The screen is clearly constructed — you can see it in the view hierarchy — but the user sees no change. What happened?

24. An old app version receives a link for a route added after it shipped. What should happen, and what does that imply about your parser's return type?

25. The marketing team adds `/gift/*` to the AASA components but the app has no such route. What does the user experience, and how would you catch this in CI?

## Security and cross-cutting

26. Why is a deep-link URL untrusted input? Give three concrete attacks and the defence for each.

27. Your app has `shop.com/account/delete` as a universal link. Critique that design.

28. A magic-link sign-in flow uses universal links. What are the token requirements, and where might the URL leak?

29. Your analytics logs full deep-link URLs. Explain the risk and show what you'd log instead.

30. Can you deep link a user to specific content after they install the app from a link? Explain honestly what's possible on modern iOS and what isn't.

31. `xcrun simctl openurl` works perfectly but real-device links don't. Explain exactly what `simctl openurl` does and does not test, and why this combination is the normal signature of a specific class of problem.

32. Design the deep-linking layer for an app with push notifications, email campaigns, widgets, a watch app and iPad multi-window. Describe ownership, the canonical link identifier, readiness handling and the fallback strategy.
