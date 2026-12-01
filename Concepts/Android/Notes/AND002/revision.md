# AND002 — Activity Lifecycle and Configuration Changes (Daily Revision)

> **Target reading time: 5–10 minutes.** For depth: [deep-dive.md](./deep-dive.md). For framework internals + tech-lead scenarios: [advanced-reference.md](./advanced-reference.md).

---

## Simple Definition

The Activity lifecycle is the documented sequence of callbacks (`onCreate` → ... → `onDestroy`) the OS uses to tell one screen's code when it's becoming visible, interactive, losing focus, or being torn down.

## Why It Exists

- The system — not your code — decides when the user navigates away, rotates the device, or a call interrupts the screen.
- Callbacks are the **contract** for reacting correctly to events whose timing you don't control.

## Important Lifecycle Callbacks

| Callback | Triggers | Belongs here |
|---|---|---|
| `onCreate()` | First creation (fresh launch, config change, or process-death relaunch) | Inflate UI, get ViewModels, restore `savedInstanceState` |
| `onStart()` | Becoming visible | UI-visibility-dependent setup |
| `onResume()` | Becoming interactive | Resume camera/sensors/animations |
| `onPause()` | Losing focus (may still be visible) | Fast, critical commits only |
| `onStop()` | Fully invisible | Release location/camera/expensive listeners |
| `onRestart()` | Returning from Stopped | Redo what `onStop()` tore down |
| `onDestroy()` | Finishing, OR a config-change recreation | Final cleanup — **not guaranteed on process kill** |

## Essential Technical Facts

- **Started ≠ Resumed.** Started = visible, not receiving input (e.g., multi-window, non-focused pane). Resumed = visible **and** interactive.
- Default config-change behavior: **destroy and recreate** the Activity (new instance), because resource qualifiers (`values-land/`, `values-night/`) must be re-resolved.
- `onSaveInstanceState()` fires **before** destruction, but is **not called** on an intentional Back-finish — only on "might come back" paths.
- `isFinishing()` vs `isChangingConfigurations()` — the only reliable way to tell "really gone" from "about to be recreated."

## Important Comparisons

**Config-change sequence**: `onPause → onSaveInstanceState → onStop → onDestroy` (old) → `onCreate(savedInstanceState) → onStart → onRestoreInstanceState → onResume` (new).

| | Config change | Process death |
|---|---|---|
| Plain `ViewModel` | Survives | Lost |
| `ViewModel` + `SavedStateHandle` | Survives | Survives (small data) |
| Room / DataStore | Survives | Survives |

## One Practical Example

```kotlin
class ArticleViewModel(private val savedStateHandle: SavedStateHandle) : ViewModel() {
    val scrollPosition: StateFlow<Int> = savedStateHandle.getStateFlow("scroll", 0)
    fun onScrolled(pos: Int) { savedStateHandle["scroll"] = pos } // survives rotation AND process death
}
```

## Five Common Interview Questions (Concise Answers)

1. **Is `onDestroy()` always called?** No — skipped on a direct process kill.
2. **What triggers `onRestart()`?** Returning to a previously *stopped* (not destroyed) Activity — always followed by `onStart()`.
3. **Why doesn't `onSaveInstanceState()` fire on Back press?** It's an intentional, final exit — no "might return" expectation.
4. **`singleTop` vs `singleTask`?** `singleTop` reuses only if already at the top of the stack; `singleTask` reuses a single instance across the whole task, clearing anything above it.
5. **Can two Activities be visible at once?** Yes, in multi-window — but only one is Resumed; the other sits in Started.

## Five Common Mistakes

1. Treating `onDestroy()` as guaranteed.
2. Fetching data unconditionally in `onCreate()` with no de-duplication.
3. Forgetting `setIntent()` inside `onNewIntent()`.
4. Gating exclusive hardware (camera) on `onStart`/`onStop` instead of `onResume`/`onPause`.
5. Using `android:configChanges` as a blanket fix instead of fixing state preservation.

## Rapid-Revision Checklist

- [ ] Can you state exactly which parts of the config-change callback order are guaranteed vs. implementation detail?
- [ ] Can you explain why `ViewModel` doesn't survive process death, precisely?
- [ ] Can you name a real bug caused by missing `setIntent()`?
- [ ] Can you distinguish Started-visible-not-Resumed from true background, with a multi-window example?
- [ ] Can you justify, out loud, when `android:configChanges` is and isn't appropriate?

---
Full depth: [deep-dive.md](./deep-dive.md) · Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md) · Process-level context: [AND001](../AND001/revision.md) · Fragments: [AND003](../AND003/revision.md)
