# AND002 — Activity Lifecycle and Configuration Changes (Deep Dive)

> Concept_ID: AND002 | Quick revision: [revision.md](./revision.md) | Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md)
> Related: [AND001 — Android Application Lifecycle](../AND001/deep-dive.md) (process lifecycle, Application class) · [AND003 — Fragment Lifecycle](../AND003/deep-dive.md)

This document assumes the **process-level** lifecycle covered in [AND001/deep-dive.md](../AND001/deep-dive.md) — specifically that the OS can kill an app's process without warning, and that Activity destruction and process termination are different events. It focuses on what happens **inside** a living process, at the Activity level.

---

## Table of Contents

1. Introduction
2. Complete Activity Lifecycle
3. Activity State Transitions
4. Configuration Changes
5. State Preservation
6. Activity Launch and Back Stack
7. Production Scenarios
8. Testing and Debugging
9. Senior Engineer Interview Questions
References

---

## Section 1: Introduction

### What is an Activity?

An `Activity` is a single, focused thing a user can do — almost always backed by one screen of UI. It is an **entry point** the Android system can start directly (via an Intent), unlike a plain class or a Fragment, which cannot be launched by the system on its own.

### How does Activity relate to Application and Process?

A process can host many Activities. Exactly one `Application` object exists per process, created before any Activity. Activities are created and destroyed constantly within a single process's lifetime — an Activity being destroyed says nothing by itself about whether the process is still alive. See [AND001, Section 3](../AND001/deep-dive.md#section-3-activity-lifecycle-process-vs-component) for the process-vs-component distinction in full.

### Activity Lifecycle vs. Application Lifecycle

| | Application lifecycle | Activity lifecycle |
|---|---|---|
| Scope | Entire process | One screen/component |
| Instances per process | Exactly one | Zero to many, simultaneously (e.g., multi-window) |
| Key callback | `onCreate()` — once per process | `onCreate()` → ... → `onDestroy()` — repeatedly, per instance |
| Controlled by | OS process management | OS + user navigation + OS process management |

### Activity Lifecycle vs. Fragment Lifecycle

An Activity's lifecycle drives the lifecycle of the Fragments it hosts, but a Fragment also has its **own, finer-grained** lifecycle (including a separate View lifecycle) layered on top. Full depth: [AND003, Section 3](../AND003/deep-dive.md#section-3-fragment-lifecycle-versus-view-lifecycle).

### Analogy

Think of an Activity as **a single scene in a live stage play**, and the lifecycle as the stage manager's cues:

- **"Get ready" (`onCreate`)** — set is built, curtain still down.
- **"Curtain's opening" (`onStart`)** — visible, not yet performing.
- **"You're live" (`onResume`)** — fully in the spotlight.
- **"Hold" (`onPause`)** — a brief interruption; the actor pauses but stays on stage.
- **"Step back" (`onStop`)** — curtain closes; the actor leaves the spotlight but may stay backstage.
- **"Encore" (`onRestart`)** — called back for the same scene.
- **"Struck for good" (`onDestroy`)** — the set is torn down; finished.

A **configuration change** (e.g., rotation) is the stage manager rebuilding the entire set with different lighting — the actor leaves and a **new actor instance** redoes the scene, rather than adjusting in place.

---

## Section 2: Complete Activity Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: onCreate()
    Created --> Started: onStart()
    Started --> Resumed: onResume()
    Resumed --> Started: onPause()
    Started --> Stopped: onStop()
    Stopped --> Started: onRestart() -> onStart()
    Created --> Destroyed: onDestroy()
    Stopped --> Destroyed: onDestroy()
    Destroyed --> [*]
```

### `onCreate(savedInstanceState: Bundle?)`
1. **Triggers**: first-ever creation of this Activity instance — fresh launch, config-change recreation, or process-death relaunch.
2. **Internally**: the window/decor view scaffolding already exists; `onCreate()` attaches your own content.
3. **Belongs here**: inflate layout/set Compose content, retrieve ViewModels, restore `savedInstanceState`, one-time construction.
4. **Avoid**: blocking I/O; assuming `savedInstanceState == null` means "truly first launch ever" — it means "fresh launch this process."
5. **Next**: always `onStart()`.
6. **Production example**: a crash loop from a `NullPointerException` in `onCreate()` because a dependency wasn't ready — fires on every relaunch attempt, including the user's own retries.

### `onStart()`
1. **Triggers**: Activity becoming visible.
2. **Internally**: window attached and about to draw; not yet interactive.
3. **Belongs here**: UI-visibility-dependent work (e.g., registering a visibility-only `BroadcastReceiver`).
4. **Avoid**: assuming full interactivity.
5. **Next**: `onResume()`.
6. **Production example**: starting a shimmer/loading animation so it's already running when the screen becomes visible.

### `onResume()`
1. **Triggers**: becomes the foreground, interactive Activity.
2. **Internally**: top of the resumed stack; receives input.
3. **Belongs here**: resuming camera/sensor/location updates, animations.
4. **Avoid**: expensive first-time init — runs every time the user returns, not just once.
5. **Next**: stays until `onPause()`.
6. **Production example**: camera preview must start here, not `onStart()`, to avoid conflicting with another app mid-foreground-transition.

### `onPause()`
1. **Triggers**: losing foreground focus — a dialog appears, another Activity starts, or the user begins leaving.
2. **Internally**: may still be partially visible; time-critical — can block the next component's resume.
3. **Belongs here**: committing small, fast, critical data; pausing camera/sensors.
4. **Avoid**: any slow operation.
5. **Next**: `onResume()` if focus returns immediately, else `onStop()`.
6. **Production example**: a video player must pause playback here or audio keeps playing behind a dialog.

### `onStop()`
1. **Triggers**: no longer visible at all.
2. **Internally**: retained in memory (if process survives) but not drawn; boundary for process-importance purposes.
3. **Belongs here**: releasing location, camera, expensive listeners.
4. **Avoid**: assuming this Activity will definitely resume — the process can be killed while stopped.
5. **Next**: `onRestart()` → `onStart()` if the user returns and the process survived; `onDestroy()` otherwise, eventually.
6. **Production example**: unregistering a location listener here; forgetting it is a classic battery-drain bug.

### `onRestart()`
1. **Triggers**: a previously **stopped** (not destroyed) Activity becoming visible again.
2. **Internally**: distinguishes "returning from stopped" from "created fresh"; always precedes `onStart()` in this path.
3. **Belongs here**: redoing whatever `onStop()` tore down.
4. **Avoid**: duplicating logic that belongs in `onStart()`/`onResume()`.
5. **Next**: `onStart()`.
6. **Production example**: re-registering the location listener released in `onStop()`.

### `onDestroy()`
1. **Triggers**: finishing permanently (`finish()`, root-screen Back press), a config-change recreation, or final process-level cleanup when time permits.
2. **Internally**: `isFinishing()` distinguishes "really going away" from "destroyed for a config-change recreation" (`isChangingConfigurations() == true`).
3. **Belongs here**: final release of anything scoped to this instance.
4. **Avoid**: treating this as a guaranteed "app is closing" signal — under process death it frequently never runs. See [AND001, Section 2](../AND001/deep-dive.md#what-application-class-callbacks-do-not-guarantee).
5. **Next**: nothing; eligible for GC once unreferenced.
6. **Production example**: closing a database cursor or unregistering a listener that would otherwise leak the (now stale) Activity instance.

---

## Section 3: Activity State Transitions

| State | Description | Visible? | Interactive? |
|---|---|---|---|
| **Created** | `onCreate()` ran, `onStart()` hasn't (or stopped, not yet restarted) | No | No |
| **Started** | `onStart()` ran, `onResume()` hasn't | Yes | No |
| **Resumed** | `onResume()` ran, nothing has paused it | Yes | Yes |
| **Paused** | `onPause()` ran | Partially (often) | No |
| **Stopped** | `onStop()` ran | No | No |
| **Destroyed** | `onDestroy()` ran, or never fully created | No | No |

### Lifecycle State vs. Process Importance

These are related but distinct axes. Lifecycle state (Created/Started/Resumed/...) is component-level; **process importance** (foreground/visible/service/cached — see [AND001, Section 4](../AND001/deep-dive.md#process-importance-hierarchy)) is the OS's priority ranking of the whole process. A **Started-but-not-Resumed** Activity elevates its process to at least "visible" importance, not "cached."

### Multi-Window Mode and "Visible but Not Resumed"

In multi-window/split-screen or PiP, more than one Activity can be visible simultaneously, but only **one** can be Resumed at a time. The non-focused-but-visible Activity sits in **Started** — a real, documented, non-edge-case state on modern Android, not merely a transient blip.

---

## Section 4: Configuration Changes

### What Are They, and Why Do They Happen?

A configuration change is any environment change that could require different resources/layout: rotation, screen size (foldables, multi-window resizing), dark/light theme, locale, font scale, display change, UI mode. Default response: **destroy and recreate** the Activity, because resources are selected via **resource qualifiers** (`values-land/`, `values-v31/`, `values-night/`, `values-fr/`) that must be re-resolved against the new configuration.

### Exact Sequence When Android Recreates an Activity

```mermaid
sequenceDiagram
    participant User
    participant OldActivity as Old Activity Instance
    participant System
    participant NewActivity as New Activity Instance

    User->>System: Rotates device
    System->>OldActivity: onPause()
    System->>OldActivity: onSaveInstanceState(outState)
    System->>OldActivity: onStop()
    System->>OldActivity: onDestroy()
    System->>NewActivity: onCreate(savedInstanceState)
    System->>NewActivity: onStart()
    System->>NewActivity: onRestoreInstanceState(savedInstanceState)
    System->>NewActivity: onResume()
```

**Ordering notes (do not assume more than this):**
- `onSaveInstanceState()` is called **before** `onDestroy()`, but its exact position relative to `onStop()` is an implementation detail that has shifted across API levels.
- `onRestoreInstanceState()` is called **after** `onStart()` — but the same Bundle is *also* delivered into `onCreate()`, which is why most code restores state there instead.
- `onSaveInstanceState()` is **not called** when the user explicitly finishes the Activity (e.g., Back) — only for "might come back" paths.

### android:configChanges — Handling Manually

Declaring `android:configChanges="orientation|screenSize"` tells the system: don't recreate me for these — call `onConfigurationChanged(newConfig)` on my existing instance instead.

**Why not always recommended:**
- Full responsibility shifts to you for every resource-qualifier-dependent UI change.
- Easy to silently miss a qualifier dimension (handle rotation, forget font-scale).
- Doesn't scale as new configuration-change types are added across API levels.
- A legitimate, narrow tool (e.g., a game managing its own GL surface) — not a general "avoid the lifecycle" switch.

### Resource Qualifiers

Android resolves `res/layout-land/...` vs. `res/layout/...` based on current configuration at the moment resources are inflated — exactly when the Activity is recreated under default behavior. This is *why* default recreation exists: it's the mechanism that makes qualifier-based resources take effect.

---

## Section 5: State Preservation

| Mechanism | Config change | Process death | Force-stop | Device restart | Use case |
|---|---|---|---|---|---|
| `onSaveInstanceState()` (Bundle) | Yes | Yes (if OS restores the task) | No | No | Small transient UI state |
| Plain `ViewModel` | Yes | No | No | No | Expensive in-memory state, rotation-only |
| `ViewModel` + `SavedStateHandle` | Yes | Yes (Bundle-sized) | No | No | Small UI-critical state |
| `SavedStateRegistry` (direct) | Yes | Yes | No | No | Custom lifecycle-aware components |
| Room | Yes | Yes | Yes | Yes | Structured, durable data |
| DataStore | Yes | Yes | Yes | Yes | Key-value/typed settings |

**Force-stop** clears in-memory saved-instance-state the system might otherwise restore; only genuinely persistent storage survives it. **Device restart** clears anything not written to persistent storage.

### Why ViewModel Survives Configuration Changes but Not Process Death

See [AND001, Section 5](../AND001/deep-dive.md#why-a-viewmodel-alone-does-not-guarantee-state-survival-after-process-death) for the full explanation — the `ViewModelStore` is retained in memory across the specific Activity recreation of a config change, but that retention mechanism is itself in-process memory, gone on process death.

### Practical Kotlin Implementation

```kotlin
class ArticleViewModel(
    private val savedStateHandle: SavedStateHandle,
    private val repository: ArticleRepository
) : ViewModel() {

    // Small, Bundle-safe: survives rotation AND process death.
    val scrollPosition: StateFlow<Int> =
        savedStateHandle.getStateFlow(KEY_SCROLL, 0)

    fun onScrolled(position: Int) {
        savedStateHandle[KEY_SCROLL] = position
    }

    // Larger, in-memory only: survives rotation, NOT process death.
    val article: StateFlow<Article?> = repository
        .observeArticle(savedStateHandle.get<String>(KEY_ARTICLE_ID)!!)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), null)

    companion object {
        private const val KEY_SCROLL = "scroll_position"
        private const val KEY_ARTICLE_ID = "article_id"
    }
}

class ArticleActivity : AppCompatActivity() {
    private val viewModel: ArticleViewModel by viewModels {
        ArticleViewModelFactory(this, intent.getStringExtra(EXTRA_ARTICLE_ID)!!)
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_article)

        binding.scrollView.setOnScrollChangeListener { _, _, scrollY, _, _ ->
            viewModel.onScrolled(scrollY)
        }

        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.scrollPosition.collect { pos ->
                    binding.scrollView.scrollTo(0, pos)
                }
            }
        }
    }
}
```

---

## Section 6: Activity Launch and Back Stack

| Launch Mode | Behavior | Typical use |
|---|---|---|
| `standard` (default) | Always creates a new instance | Most screens |
| `singleTop` | Reuses the top-of-stack instance (via `onNewIntent()`) if already there | Search results re-triggered from itself |
| `singleTask` | Reuses a single instance across the task; clears Activities above it | App "home"/root screens |
| `singleInstance` | Like `singleTask`, but the **only** Activity in its task | Rare today; discouraged for typical screens |

**Intent flags** (`FLAG_ACTIVITY_NEW_TASK`, `FLAG_ACTIVITY_CLEAR_TOP`, `FLAG_ACTIVITY_SINGLE_TOP`) achieve similar effects at call-site, useful when behavior depends on runtime context.

**Task affinity** groups Activities into the same task, by default by package name; matters mainly when launching another app's Activity.

### `onNewIntent(intent: Intent)`

Called instead of a fresh `onCreate()` when an existing instance is reused. **Common mistake**: forgetting `setIntent(intent)` — later `getIntent()` calls return the **stale original intent**.

```kotlin
override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    setIntent(intent) // without this, getIntent() later returns the OLD intent
    handleDeepLink(intent)
}
```

### Predictive Back

Recent Android versions can preview the back-navigation target before the gesture completes. This is a UI/animation consideration and does not change the Activity lifecycle callback sequence — but verify back-navigation logic against current predictive-back API guidance rather than legacy `onBackPressed()` assumptions.

---

## Section 7: Production Scenarios

**1. Rotation during a network request**
- *Problem*: request completes after the Activity instance that started it is gone.
- *Root cause*: not scoped to anything lifecycle-aware.
- *Incorrect*: a raw callback holding `this@Activity` directly.
- *Correct*: own the request in a `ViewModel` (`viewModelScope`) so it survives rotation and re-attaches to the new instance.
- *Impact*: crashes or dropped responses correlated with rotation.

**2. Rotation during form submission**
- *Problem*: the submit action re-fires or is lost on recreation.
- *Root cause*: submission state in a transient `var`.
- *Correct*: track submission state in the ViewModel (`StateFlow`), driven by `viewModelScope`.
- *Impact*: duplicate orders, or a submission the user believes failed.

**3. Duplicate API requests after recreation**
- *Problem*: `onCreate()` unconditionally re-fetches on every rotation.
- *Root cause*: fetch logic lives in the Activity, not the ViewModel.
- *Correct*: fetch once in the ViewModel's `init{}`; the Activity only *observes*.
- *Impact*: wasted bandwidth/battery, possible backend rate-limiting.

**4. Activity destroyed while a coroutine is executing**
- *Problem*: `lifecycleScope`-launched coroutine touches a View after `onDestroy()`.
- *Root cause*: long-running work launched in `lifecycleScope` instead of `viewModelScope`.
- *Correct*: move the call to `viewModelScope`, expose the result as state, collect with `repeatOnLifecycle(STARTED)`.
- *Impact*: crash reports around fast back-navigation.

**5. User presses Home**
- *Expected*: `onPause → onStop`; process typically survives.
- *Mistake*: releasing a resource in `onPause()` that's fine until `onStop()`, delaying the transition.
- *Impact*: "Home button feels slow" if `onPause()` work is too heavy.

**6. User presses Back**
- *Expected*: `onPause → onStop → onDestroy`, **no** `onSaveInstanceState()` call — intentional, final exit.
- *Mistake*: expecting saved state on a hypothetical return.
- *Impact*: users expecting "resume where I left off" aren't served by instance-state-only persistence.

**7. Application process killed in the background**
- *Expected*: no guaranteed callbacks; relaunch restores `savedInstanceState` if one was saved before death.
- *Mistake*: assuming `ViewModel` data is intact.
- *Correct*: `SavedStateHandle` for critical small state; re-fetch everything else.
- *Impact*: visible "data reset" if unhandled; seamless if handled — see [AND001, Section 10](../AND001/deep-dive.md#section-10-production-scenarios).

**8. Multi-window behavior**
- *Problem*: code assumes only one Activity can ever be Resumed/visible system-wide.
- *Correct*: gate exclusive resources (camera) on `onResume()`/`onPause()`, not `onStart()`/`onStop()`.
- *Impact*: resource contention bugs on multi-window-capable devices only.

**9. Memory leaks caused by Activity references**
- *Problem*: a long-lived singleton retains an Activity past destruction.
- *Root cause*: `this` passed instead of `applicationContext`.
- *Correct*: pair every registration with symmetric unregistration, or use a `LifecycleObserver`.
- *Impact*: cumulative memory growth, eventual OOM crashes.

**10. Incorrect ViewModel ownership**
- *Problem*: a screen-specific ViewModel is accidentally shared (or vice versa).
- *Root cause*: wrong scope (`by viewModels()` vs. `by activityViewModels()`).
- *Correct*: default to the narrowest scope; widen deliberately.
- *Impact*: subtle cross-screen state corruption, visible only in specific navigation sequences.

**11. State restoration after process death**
- *Problem*: a multi-field form restores only some fields.
- *Root cause*: only part of the state wired to `SavedStateHandle`/`onSaveInstanceState()`.
- *Correct*: audit all user-modifiable state against the Section 5 matrix.
- *Impact*: partial data loss, worse for trust than losing everything.

**12. Incorrect handling of `onNewIntent()`**
- *Problem*: a deep link opened while the app is running doesn't update the screen.
- *Root cause*: forgetting `setIntent(intent)`.
- *Correct*: always call `setIntent()` and re-run intent-dependent logic inside `onNewIntent()`.
- *Impact*: deep links (e.g., from push notifications) silently failing — hard to detect since it only happens when the Activity is already running.

---

## Section 8: Testing and Debugging

- **`ActivityScenario`** (AndroidX Test): launches an Activity in a controllable state; can drive it through lifecycle states (`moveToState()`) without manual rotation.
- **Espresso**: UI interaction/assertion testing, often combined with `ActivityScenario`.
- **JUnit**: unit tests for ViewModel/SavedStateHandle logic directly — fastest, most isolated way to verify state-preservation.
- **Configuration-change testing**: `ActivityScenario.recreate()` destroys and recreates the Activity, simulating a config change precisely.
- **"Don't keep activities"**: aggressively destroys every Activity the instant it's stopped — essential manual QA for state-restoration bugs that only appear under real process death.
- **ADB**: `adb shell am kill <package>` / `am force-stop` to simulate a real OS-initiated kill beyond "Don't keep activities."
- **Logcat**: filtering by a consistent tag across lifecycle callbacks (as in [AND001/deep-dive.md, Section 6](../AND001/deep-dive.md#section-6-practical-kotlin-implementation)) remains the most reliable way to build ground-truth intuition.
- **Debugging**: correlate crash stack traces with `isFinishing()`/`isChangingConfigurations()` at crash time to distinguish "destroyed for real" from "destroyed for a config change."

---

## Section 9: Senior Engineer Interview Questions

1. Walk through the exact callback sequence during a configuration change, and state which parts are guaranteed versus implementation-dependent.
2. Why is `onSaveInstanceState()` not called when the user presses Back on the root Activity?
3. Explain why `android:configChanges` is not a general-purpose replacement for default recreation.
4. How does `ViewModel` survive a configuration change internally, and why doesn't that mechanism help with process death?
5. What's the difference between the Started state and the Resumed state, and when does it matter in production?
6. Describe a bug you'd expect from forgetting `setIntent()` inside `onNewIntent()`.
7. Why should expensive camera/sensor initialization happen in `onResume()`/`onPause()` rather than `onStart()`/`onStop()`?
8. How would you test that a ViewModel correctly restores state after simulated process death?
9. Explain `singleTop` vs. `singleTask` with a scenario where choosing the wrong one causes a visible bug.
10. What's the risk of launching a long-running coroutine directly in `lifecycleScope` instead of `viewModelScope`?
11. How does `isFinishing()` help distinguish different causes of `onDestroy()`?
12. Why might two Activities both be visible but only one Resumed, and what's the design implication for exclusive hardware?
13. What's wrong with triggering a network fetch directly inside `onCreate()` with no de-duplication?
14. Explain task affinity and when you'd need to think about it explicitly.
15. How would you debug a crash that only occurs when a network response returns after rapid back-navigation?

### Answer Key

1. `onPause → onSaveInstanceState → onStop → onDestroy` (old), then `onCreate(savedInstanceState) → onStart → onRestoreInstanceState → onResume` (new); only "save before destroy" and "restore after start" are strictly guaranteed — adjacency to `onStop()` is implementation detail.
2. Back-finishing is a deliberate, final exit with no expectation of return, so the system doesn't bother saving unused state.
3. It shifts full responsibility for every resource-qualifier dimension onto the developer and doesn't scale as new configuration dimensions are added across API levels.
4. The `ViewModelStore` is retained in memory specifically across the in-process recreation for a config change; process death destroys that memory entirely.
5. Started = visible, not receiving input; Resumed = visible and receiving input. Matters in multi-window/split-screen, where two Activities can be visible but only one Resumed.
6. The Activity keeps acting on the old Intent (e.g., ignoring a new deep-link target) because `getIntent()` still returns the original one.
7. `onStart()`/`onStop()` can overlap with another Activity partially using the same hardware (split-screen); gating on `onResume()`/`onPause()` ties resource use to genuine exclusive focus.
8. Use `ActivityScenario`, set state via `SavedStateHandle`, call `scenario.recreate()`, assert restored state without touching a real device.
9. `singleTop` for a search-results screen re-triggered from itself prevents a stack of duplicates; `standard` there would stack duplicates, confusing Back.
10. The coroutine is tied to the Activity instance and cancelled on every rotation, potentially discarding in-flight work repeatedly; `viewModelScope` survives rotation and completes once.
11. `isFinishing() == true` = genuine final destroy; `isChangingConfigurations() == true` = config-change recreation — distinguishes "really gone" from "about to be recreated."
12. In multi-window/split-screen; exclusive hardware (camera) should gate on Resumed/Paused, not Started/Stopped, to avoid both panes fighting over the resource.
13. It unconditionally re-fetches on every recreation, wasting bandwidth and risking rate-limiting; fetch logic belongs in the ViewModel, triggered once.
14. Task affinity determines which task an Activity joins by default, mainly relevant when launching another app's Activity; most single-app code never touches it explicitly.
15. Correlate crash timing with navigation events in logs/analytics; reproduce by triggering a slow network call and navigating back quickly, checking whether the callback was scoped to a cancellable, lifecycle-aware coroutine.

---

## References

- Activity Lifecycle: https://developer.android.com/guide/components/activities/activity-lifecycle
- Handling Configuration Changes / State Changes: https://developer.android.com/guide/components/activities/state-changes
- ViewModel: https://developer.android.com/topic/libraries/architecture/viewmodel

**Verification note**: Predictive-back API specifics (Section 6) should be checked against current official guidance for the target `minSdk`/`targetSdk`.
