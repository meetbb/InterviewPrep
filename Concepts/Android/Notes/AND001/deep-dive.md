# AND001 — Android Application Lifecycle (Deep Dive)

> Concept_ID: AND001 | Quick revision: [revision.md](./revision.md) | Platform internals: [advanced-reference.md](./advanced-reference.md)
> Related concepts: [AND002 — Activity Lifecycle](../AND002/deep-dive.md) (full Activity-level depth lives there, not duplicated here) · [AND003 — Fragment Lifecycle](../AND003/deep-dive.md)

This document preserves the technical depth of the original AND001 documentation, reorganized for focused study rather than linear reading. If you only have a few minutes, use [revision.md](./revision.md) instead. For AOSP source-level internals (zygote, LMKD, Binder, oom_adj), use [advanced-reference.md](./advanced-reference.md) — this document stays at the "informed senior engineer" level, not platform-engineer depth.

---

## Table of Contents

1. Application Fundamentals
2. Application Lifecycle Walkthrough
3. Activity Lifecycle — Process vs. Component (summary; full depth in AND002)
4. Process Management
5. State Preservation
6. Practical Kotlin Implementation
7. Architecture and Engineering Considerations
8. Performance, Reliability and Security
9. Business and Management Perspective
10. Production Scenarios
References

---

## Section 1: Application Fundamentals

### Entity Relationships

| Entity | What it is | Who manages it |
|---|---|---|
| **Android Application** | The installed package — a package name, manifest, compiled code, resources | Package manager |
| **Application process** | A live Linux process hosting one ART VM instance | `ActivityManagerService` (system process), via zygote |
| **Application class** | One instance per process, created before any component | Android Runtime |
| **Activity / Service / Broadcast Receiver / Content Provider** | Components declared in the manifest | `ActivityManagerService` / `ActivityTaskManagerService` |

### Application vs. Process

These are **not the same thing** — the most commonly tested distinction in this concept.

- **Application** = static: package name, manifest, code, resources. Exists whether or not it's running.
- **Process** = dynamic: a live Linux process with allocated memory and a running VM.

**Does one application always mean one process?** No. A single app can declare **multiple processes** via `android:process` on individual manifest components (e.g., a `:sync` process isolated from the main UI process). Each such process gets its **own** `Application` instance, its own memory, its own statics — nothing is automatically shared across that boundary; cross-process communication needs explicit IPC.

**Can multiple apps share one process?** Essentially no in normal design — each app is sandboxed into its own process for security. The narrow, legacy `android:sharedUserId` mechanism is the only exception and should not be treated as a usable pattern in new design.

### Role of AndroidManifest.xml

The manifest is the app's **declaration to the OS** — it runs no code itself. It tells the system which components exist, how they can be launched (intent filters), what permissions apply, which process each component runs in, and which `Application` subclass to instantiate.

```mermaid
flowchart TB
    subgraph OS["Android OS"]
        AMS["ActivityManagerService / System Server"]
    end
    subgraph Process["Application Process (Linux process + ART VM)"]
        AppClass["Application instance (one per process)"]
        Act["Activities"] 
        Svc["Services"]
        BR["Broadcast Receivers"]
        CP["Content Providers"]
    end
    Manifest["AndroidManifest.xml"]
    OS -- "creates/destroys" --> Process
    Manifest -. "describes" .-> Process
    AppClass --> Act
    AppClass --> Svc
    AMS -- "Binder IPC lifecycle calls" --> Act
```

---

## Section 2: Application Lifecycle Walkthrough

```mermaid
flowchart LR
    Install["Installed"] --> Launch["User Launches"] --> ProcCreate["Process Created\n(zygote fork)"]
    ProcCreate --> AppInit["Application.onCreate()\n(once per process)"]
    AppInit --> ActCreate["Launch Activity created"]
    ActCreate --> Foreground["Foreground Execution"]
    Foreground --> Background["Background\n(onPause -> onStop)"]
    Background -- "OS needs memory" --> Termination["Process Killed\n(no guaranteed callback)"]
    Background -- "user returns" --> Foreground
    Termination --> Relaunch["Relaunch: new process"]
    Relaunch --> AppInit
```

1. **Install** — package extracted, registered with `PackageManagerService`. No process exists yet.
2. **Process creation** — `ActivityManagerService` asks zygote to fork a new process (fast, via copy-on-write of preloaded classes).
3. **Application init** — `Application.onCreate()` runs exactly **once per process lifetime**, before any component.
4. **Activity creation** — the launching component is created and resumed.
5. **Background** — `onPause()`/`onStop()` on visible components; process priority drops.
6. **Termination** — the OS may kill the process outright, **often with no callback at all**.
7. **Relaunch** — a brand-new process is created; `Application.onCreate()` runs again; state is restored only if it was explicitly saved.

### The Application Class and Its Callbacks

```kotlin
class MyApplication : Application() {
    override fun onCreate() { super.onCreate() /* once per process */ }
    override fun onConfigurationChanged(newConfig: Configuration) { super.onConfigurationChanged(newConfig) }
    override fun onLowMemory() { super.onLowMemory() /* legacy, coarse signal */ }
    override fun onTrimMemory(level: Int) { super.onTrimMemory(level) /* preferred, granular */ }
}
```

### What Application Class Callbacks Do NOT Guarantee

- They do **not** guarantee the process keeps running afterward.
- `onLowMemory()`/`onTrimMemory()` are **best-effort hints**, not mandatory pre-kill notices — the OS can kill a process without calling either, especially under severe pressure.
- There is **no universal, guaranteed `Application.onDestroy()`** — the `Application` class has no such public method, precisely because no clean-shutdown guarantee exists at this level.

### Process Lifecycle vs. Component Lifecycle

- **Process lifecycle** — whether the Linux process exists at all, and its OS-assigned priority. Fully OS-controlled.
- **Component lifecycle** — the documented state transitions of one Activity/Service/etc. *within* a living process. Partially observable, but still ultimately OS-driven in timing.

A process can die and take every component with it, with no callback. A component can be destroyed and recreated many times without the process ever dying.

---

## Section 3: Activity Lifecycle (Process vs Component)

*(Summary only — full callback-by-callback depth, diagrams, and scenarios live in [AND002 — Activity Lifecycle and Configuration Changes](../AND002/deep-dive.md). This section exists only to anchor the process-vs-component distinction specifically relevant to AND001.)*

An Activity can be destroyed (`onDestroy()`) for reasons entirely unrelated to the process dying — most commonly, a configuration change, where the system deliberately tears down and recreates the Activity instance *while the process stays alive*. Conversely, when the **process** dies, every Activity within it disappears instantly, almost always **without** any lifecycle callback running at all — there's no time or mechanism for a graceful per-component shutdown during an OS-initiated kill.

**The exam-relevant takeaway:** "Activity destroyed" and "process terminated" are different events, at different levels, with different guarantees. Confusing them is the single most common AND001 misconception (see [revision.md](./revision.md) and [advanced-reference.md](./advanced-reference.md#misconceptions-worth-re-testing)).

---

## Section 4: Process Management

Android runs on the Linux kernel; each app process is a genuine Linux process. (Mechanics of zygote forking, UID sandboxing, and `oom_adj` scoring are platform-engineer depth — see [advanced-reference.md](./advanced-reference.md#linux-and-android-process-management).)

### Process Importance Hierarchy

| Importance (high → low) | Description | Kill priority |
|---|---|---|
| **Foreground** | Hosts the Activity the user is directly using, or a tied Service | Last to be killed |
| **Visible** | Visible but not focused (e.g., multi-window) | Very low |
| **Service** | Hosts a running Service, nothing visible | Moderate |
| **Cached** | Nothing active — kept alive speculatively for fast relaunch | Killed first (LRU order) |

A broadcast receiver or content provider actively executing temporarily elevates its process's importance for that duration.

### Process Death and Its Consequences

Android does **not** guarantee a background process stays alive. On death:

- Every in-memory variable — statics, singletons, caches — is gone.
- A plain `ViewModel` is gone too. (It survives *configuration changes* because its `ViewModelStore` is deliberately retained across that specific in-process recreation — not because it survives process death, which it does not.)
- Any state that existed only in memory, with no persistence, is unrecoverable.

### Practical Scenario

A user fills a long support ticket form, switches to a browser, and the OS kills the ticketing app's process for memory. On return: if the text lived only in a local `var`, it's gone — blank form, frustrated user. If it was written into `onSaveInstanceState()`/`SavedStateHandle` or a local Room draft, the form reappears exactly as left, and the process restart is invisible.

---

## Section 5: State Preservation

| Mechanism | Config change | Process death | Use case |
|---|---|---|---|
| `onSaveInstanceState()` (Bundle) | Yes | Yes | Small transient UI state |
| Plain `ViewModel` | Yes | No | Expensive in-memory state, rotation-only |
| `ViewModel` + `SavedStateHandle` | Yes | Yes (Bundle-sized) | Small critical UI state |
| Room | Yes | Yes | Structured, durable data (drafts, cart) |
| DataStore | Yes | Yes | Key-value/typed settings |
| SharedPreferences | Yes | Yes | Legacy key-value; DataStore preferred for new code |

### Why a ViewModel Alone Does Not Guarantee State Survival After Process Death

A `ViewModel`'s `ViewModelStore` is deliberately retained **in process memory** across the in-process Activity recreation of a configuration change — that's its entire design purpose. If the **process** dies, that memory — store and all — disappears with it; there is nothing left to retain. On relaunch, a fresh process means a fresh `ViewModel`. Only `SavedStateHandle` (Bundle-backed, restored by the system before the ViewModel is even constructed) bridges this gap, and only for Bundle-appropriate data sizes.

### Decision Table

| Data | Mechanism | Why |
|---|---|---|
| Form input in progress | `SavedStateHandle` (+ Room draft if long-form) | Small, transient, must survive both rotation and short kills |
| Scroll position | `onSaveInstanceState()` | Tiny, purely transient |
| Auth tokens | Encrypted persistent storage | Must survive death and restarts; never store secrets in a Bundle |
| Shopping cart | Room (or backend-synced) | Must survive death; too structured for a Bundle |
| Temporary UI flags | Plain `ViewModel` field | Cheap to lose |

---

## Section 6: Practical Kotlin Implementation

```kotlin
class MyApplication : Application() {
    lateinit var appContainer: AppContainer
        private set

    override fun onCreate() {
        super.onCreate()
        Log.d("LifecycleDemo", "Application.onCreate — process starting")
        appContainer = AppContainer(this)
    }

    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)
        if (level >= ActivityManager.RunningAppProcessInfo.TRIM_MEMORY_BACKGROUND) {
            appContainer.imageCache.evictAll()
        }
    }
}

class TicketFormViewModel(private val savedStateHandle: SavedStateHandle) : ViewModel() {
    // Survives rotation AND process death (Bundle-sized).
    val subjectText: StateFlow<String> = savedStateHandle.getStateFlow("subject", "")

    fun onSubjectChanged(text: String) { savedStateHandle["subject"] = text }

    fun submit() = viewModelScope.launch {
        // viewModelScope is cancelled automatically when the ViewModel is cleared —
        // no leaked work after the screen is gone for good.
    }
}
```

**What this demonstrates**: `Application.onCreate()` runs once, before any Activity; `onTrimMemory()` (not legacy `onLowMemory()`) proportionally releases a cache; `SavedStateHandle` survives both rotation and process death for small fields; `viewModelScope` prevents leaked coroutines.

---

## Section 7: Architecture and Engineering Considerations

### Lifecycle-Aware Components

`LifecycleOwner`/`LifecycleObserver` let objects react to lifecycle state without the host manually forwarding every callback — decoupling lifecycle-reactive logic (location, analytics sessions) from the Activity/Fragment class, making it independently testable.

```kotlin
class LocationTracker(lifecycle: Lifecycle, private val client: LocationClient) : DefaultLifecycleObserver {
    init { lifecycle.addObserver(this) }
    override fun onStart(owner: LifecycleOwner) = client.startUpdates()
    override fun onStop(owner: LifecycleOwner) = client.stopUpdates()
}
```

### Common Architectural Mistakes

| Mistake | Consequence |
|---|---|
| Treating `Application` as a place for screen-specific state | State becomes effectively global, hard to reason about |
| Assuming a background Service protects the process from being killed | Regular Services get no such protection under current execution limits |
| Holding an Activity reference in a singleton | Classic memory leak |
| `GlobalScope` for networking/DB coroutines instead of a lifecycle-scoped one | Coroutines outlive the screen, crash on stale UI updates |
| Large objects in `onSaveInstanceState()`'s Bundle | Risk of `TransactionTooLargeException`-class failures |

### Dependency Injection Scope Management

In Hilt/Dagger, scope objects to the narrowest lifetime that's correct. An Activity/ViewModel-scoped dependency consumed by a `@Singleton`-scoped component effectively leaks for the process's entire lifetime.

---

## Section 8: Performance, Reliability and Security

- **Startup performance**: cold start (fresh process) is the slowest path — heavy `Application.onCreate()` work directly delays first frame.
- **Main-thread blocking / ANR**: blocking the main thread for too long during a lifecycle callback (commonly `onCreate()`/`onResume()`) risks an ANR and possible kill.
- **Background execution restrictions**: modern Android versions restrict what non-foreground apps can reliably do; code assuming indefinite background Service execution increasingly fails on current OS versions — use `WorkManager` or a correctly declared foreground Service instead.
- **Battery**: lifecycle mistakes (unreleased wake locks, sensors not stopped in `onStop()`) show up directly as battery drain, which then triggers further OS-level restrictions — a self-reinforcing problem.
- **Sensitive data in background**: task-switcher thumbnails can expose sensitive UI unless protected (`FLAG_SECURE`); never store auth tokens as plain in-memory variables or in a savable Bundle.
- **Session restoration**: re-validate authentication state on process recreation — never assume in-memory auth state survived.

---

## Section 9: Business and Management Perspective

Lifecycle mistakes are the direct cause of several user-visible "quality" complaints:

- **Lost unsaved data** — the OS reclaimed memory with no warning, and no durable save existed.
- **Unexpected "restarts"** — a killed-and-recreated process that wasn't restored smoothly.
- **Background features silently failing** — execution-limit violations with no crash at all, just quiet feature failure.
- **Higher maintenance cost** — lifecycle bugs are timing- and memory-condition-dependent, making them expensive to reproduce and prone to resurfacing in new forms.

**Business impact examples**: a checkout flow that loses cart contents on an interrupting phone call costs sales directly; a support app that discards a long-typed message increases abandoned support contacts; a finance app with poor session restoration is a trust and compliance risk, not just a UX annoyance.

---

## Section 10: Production Scenarios

| # | Scenario | Root cause | Correct approach |
|---|---|---|---|
| 1 | User rotates device mid-form | Form text in local `var`, no save hook | `SavedStateHandle`/`onSaveInstanceState()` |
| 2 | OS kills app in background | In-memory singleton assumed persistent | Persist important data; re-derive the rest on relaunch |
| 3 | Network response arrives after Activity destroyed | Unscoped callback | `viewModelScope`/`lifecycleScope`, cancelled with the scope |
| 4 | Low-memory signal received | Signal ignored | Release caches proportional to `onTrimMemory` level; still plan for a silent kill |
| 5 | Singleton retains Activity reference | `this` passed instead of `applicationContext` | Unregister listeners symmetrically; prefer `applicationContext` |
| 6 | Process restarts after system kill | `Application.onCreate()` assumed "runs once ever" | Make init idempotent — it runs once **per process**, not once ever |
| 7 | Multi-step workflow interrupted mid-flow | Progress tracked only in memory | Persist flow-step checkpoints durably |
| 8 | Payment flow interrupted by navigation | No durable, idempotent transaction state | Server-side/local idempotent state so the flow can resume safely |

*(Four additional scenarios, each with full problem/root-cause/mistake/fix/impact breakdown, are in the original full-length treatment — condensed here to keep this document scannable. See [advanced-reference.md](./advanced-reference.md) for platform-level incident scenarios such as LMKD-driven kill storms.)*

---

## References

- Activity Lifecycle: https://developer.android.com/guide/components/activities/activity-lifecycle
- Process Lifecycle: https://developer.android.com/guide/components/activities/process-lifecycle
- State Changes: https://developer.android.com/guide/components/activities/state-changes
- Saving UI States: https://developer.android.com/topic/libraries/architecture/saving-states
- `Application` reference: https://developer.android.com/reference/android/app/Application
- Processes and Threads (AOSP): https://source.android.com/docs/core/architecture/processes-and-threads

**Verification note**: exact `onTrimMemory` level semantics and background-execution-limit specifics vary by API level and have evolved across Android releases — confirm against current docs for your target `minSdk`/`targetSdk`.
