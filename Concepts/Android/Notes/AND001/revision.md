# AND001 — Android Application Lifecycle (Daily Revision)

> **Target reading time: 5–10 minutes.** For depth: [deep-dive.md](./deep-dive.md). For AOSP/platform internals: [advanced-reference.md](./advanced-reference.md).

---

## Simple Definition

The Android Application Lifecycle = how the OS creates, prioritizes, and kills an app's **process** to manage limited memory/battery, combined with the **component** lifecycle (Activity, Service, etc.) inside that process.

## Why It Exists

- Phones have limited RAM/battery; many apps must "run" at once.
- The OS, not the app, decides when a process is created or killed.
- Lifecycle callbacks give apps a structured way to react before being interrupted.

## How It Works (One Paragraph)

User launches app → OS forks a new process from **zygote** → `Application.onCreate()` runs once → the launch `Activity` is created and resumed → user backgrounds the app → process importance drops → if the OS needs memory, it **kills the process, often with no callback** → user returns → OS creates a **new** process and restores saved state, if any was saved.

## Important Lifecycle Callbacks

| Callback | Fires | Guaranteed on kill? |
|---|---|---|
| `Application.onCreate()` | Once per process | N/A — this is process *start*, not end |
| `onTrimMemory(level)` | Memory pressure (preferred, API 14+) | **No** — best-effort hint |
| `onLowMemory()` | Legacy, coarse memory signal | **No** — best-effort hint |
| *(no `Application.onDestroy()` exists)* | — | — |

## Essential Technical Facts

- **App ≠ Process.** One app → usually one process, but can declare multiple via `android:process`.
- Android **does not guarantee** background processes stay alive.
- There is **no universal `Application.onDestroy()`**.
- `onLowMemory()`/`onTrimMemory()` are **hints**, not pre-kill guarantees.
- Process death wipes **all in-memory state**: statics, singletons, plain `ViewModel` fields.

## Important Comparisons

| | Survives config change | Survives process death |
|---|---|---|
| Plain `ViewModel` | ✅ | ❌ |
| `ViewModel` + `SavedStateHandle` | ✅ | ✅ (small data only) |
| Room / DataStore | ✅ | ✅ |

| | Component-level | OS-level |
|---|---|---|
| Activity destruction (`onDestroy()`) | ✅ Can happen with process alive | — |
| Process termination | — | ✅ Destroys everything, often silently |

## One Practical Example

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Runs ONCE per process — init DI, crash reporting here.
    }
    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)
        if (level >= ActivityManager.RunningAppProcessInfo.TRIM_MEMORY_BACKGROUND) {
            imageCache.evictAll() // best-effort — may never be called before a kill
        }
    }
}
```

## Five Common Interview Questions (Concise Answers)

1. **Does `onDestroy()` always run?** No — skipped on a direct process kill under memory pressure.
2. **Does ViewModel survive process death?** No, unless backed by `SavedStateHandle` (and only for Bundle-sized data).
3. **Can one app have multiple processes?** Yes, via `android:process` in the manifest.
4. **What triggers `Application.onCreate()`?** New process creation — once per process, not once per screen.
5. **What's the difference between Activity destruction and process termination?** Activity destruction can happen with the process alive (e.g., config change); process termination destroys the whole process, usually with no callback at all.

## Five Common Mistakes

1. Treating `onLowMemory()`/`onTrimMemory()` as a guaranteed pre-kill warning.
2. Assuming a plain `ViewModel` survives a kill.
3. Storing auth tokens only in memory, with no secure persistent backing.
4. Assuming a background Service keeps the process safe from being killed.
5. Writing `Application.onCreate()` logic that isn't safe to run more than once.

## Rapid-Revision Checklist

- [ ] App vs. process — stated the difference out loud.
- [ ] Named what survives config change but not process death, and why.
- [ ] Explained why `onDestroy()`/`onLowMemory()` aren't guaranteed.
- [ ] Gave one real scenario where unsaved data is lost.
- [ ] Named the process importance order: foreground > visible > service > cached.

---
Full depth: [deep-dive.md](./deep-dive.md) · Platform internals: [advanced-reference.md](./advanced-reference.md)
