# AND004 — Activity Launch Modes and Task Management (Daily Revision)

> **Target reading time: 5–10 minutes.** For depth: [deep-dive.md](./deep-dive.md). For framework internals + tech-lead scenarios: [advanced-reference.md](./advanced-reference.md).

---

## Simple Definition

A **Task** is a back stack of Activities the user navigates through as one cohesive unit (what you see as one entry in the Recents screen). **Launch modes** and **Intent flags** control whether starting an Activity creates a new instance, reuses an existing one, and which task it lands in.

## Why It Exists

- Users expect Back to feel coherent — undoing one logical flow, not jumping between unrelated app histories.
- Different screens need different reuse behavior (a root dashboard vs. a search-results screen vs. a deep-link target).
- The system needs a predictable model to render the Recents/overview screen and to decide what to resume when switching apps.

## Important Launch Modes

| Mode | Behavior | Typical use |
|---|---|---|
| `standard` (default) | Always creates a new instance | Most screens |
| `singleTop` | Reuses the top-of-stack instance (via `onNewIntent()`) if already there | Search results re-triggered from itself |
| `singleTask` | One instance per task; clears everything above it when relaunched | App root/home screens |
| `singleInstance` | Like `singleTask`, but the **only** Activity allowed in its task | Rare, special-purpose; generally discouraged |

## Essential Technical Facts

- **Task ≠ Activity ≠ App.** A task can span multiple apps' Activities (via task affinity); one app can also run multiple tasks.
- **Task affinity** determines which task an Activity *prefers* to join — default is the app's package name.
- `onNewIntent()` fires **instead of** a fresh `onCreate()` when an existing instance is reused — and you must call `setIntent(intent)` yourself, or `getIntent()` keeps returning the stale original.
- Intent flags (`FLAG_ACTIVITY_NEW_TASK`, `FLAG_ACTIVITY_CLEAR_TOP`, `FLAG_ACTIVITY_SINGLE_TOP`) achieve launch-mode-like effects at the call site, without a fixed manifest declaration.
- The Recents screen shows **tasks**, not raw Activities — one task can represent several Activities deep.

## Important Comparisons

| | Reuses existing instance? | Clears Activities above it? | Scope |
|---|---|---|---|
| `standard` | No | No | — |
| `singleTop` | Only if already on top | No | Top of stack only |
| `singleTask` | Yes, anywhere in its task | Yes | Whole task |
| `FLAG_ACTIVITY_CLEAR_TOP` (runtime) | Yes, if present in the stack | Yes | Whole task, call-site controlled |

## One Practical Example

```kotlin
override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    setIntent(intent) // without this, getIntent() later returns the OLD intent
    handleDeepLink(intent)
}
```

## Five Common Interview Questions (Concise Answers)

1. **`singleTop` vs `singleTask`?** `singleTop` only reuses if the instance is already at the top of the stack; `singleTask` reuses one instance anywhere in the task and clears everything above it.
2. **What does task affinity control?** Which task an Activity prefers to join when launched with `FLAG_ACTIVITY_NEW_TASK` — default is the app's package name.
3. **What breaks if you forget `setIntent()` in `onNewIntent()`?** `getIntent()` keeps returning the original, stale Intent — deep links silently fail to update the visible screen.
4. **Is one task always one app?** No — a task can span Activities from multiple apps if task affinity allows it.
5. **What's the risk of `singleInstance`?** It isolates the Activity as the *only* one in its task — architecturally heavy, rarely appropriate for ordinary screens.

## Five Common Mistakes

1. Forgetting `setIntent(intent)` inside `onNewIntent()`.
2. Using `singleTask` for an ordinary screen "to prevent duplicates" instead of fixing the actual navigation logic.
3. Assuming `FLAG_ACTIVITY_CLEAR_TOP` alone prevents `onCreate()` from running again (it doesn't, unless paired with `singleTop`/`SINGLE_TOP`).
4. Not testing deep links against an already-running app instance (only testing cold-start deep links).
5. Treating task affinity as something that needs constant manual tuning, when most single-app code never needs to touch it.

## Rapid-Revision Checklist

- [ ] Can you state the exact reuse/clearing behavior of all four launch modes?
- [ ] Can you explain why `onNewIntent()` needs `setIntent()`?
- [ ] Can you explain what task affinity actually controls, with an example?
- [ ] Can you distinguish "task" from "Activity" from "app" out loud?
- [ ] Can you name one intent flag and the manifest launch mode it approximates?

---
Full depth: [deep-dive.md](./deep-dive.md) · Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md) · Activity lifecycle: [AND002](../AND002/revision.md) · Process context: [AND001](../AND001/revision.md)
