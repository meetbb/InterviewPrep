# AND003 — Fragment Lifecycle and FragmentManager (Deep Dive)

> Concept_ID: AND003 | Quick revision: [revision.md](./revision.md) | Tech-lead scenarios: [advanced-reference.md](./advanced-reference.md)
> Related: [AND001 — Android Application Lifecycle](../AND001/deep-dive.md) (process lifecycle) · [AND002 — Activity Lifecycle and Configuration Changes](../AND002/deep-dive.md) (the host lifecycle that drives Fragments)

This document assumes the Activity lifecycle covered in [AND002/deep-dive.md](../AND002/deep-dive.md) — a Fragment's lifecycle is driven by, and layered on top of, its host Activity's lifecycle, and this document does not re-explain Activity callbacks from scratch.

---

## Table of Contents

1. Introduction
2. Complete Fragment Lifecycle
3. Fragment Lifecycle versus View Lifecycle
4. FragmentManager Internals
5. Fragment Back Stack and Navigation
6. Fragment Lifecycle Scenarios
7. State Preservation and Dependency Management
8. Memory Management and Common Bugs
9. Fragment and Jetpack Compose
10. Production Scenarios
11. Testing and Debugging
12. Senior Engineer Interview Questions
References

---

## Section 1: Introduction

### What is a Fragment?

A `Fragment` is a reusable, self-contained piece of UI and behavior that must live inside a host — an Activity, or another Fragment. Unlike an Activity, a Fragment **cannot** be launched directly by the Android system via an Intent; it only exists because something (a `FragmentManager`) explicitly created and placed it.

### Why Were Fragments Introduced?

Fragments were introduced to let a single Activity host multiple, independently manageable UI regions — originally driven by the need to build UIs that adapted to large screens (e.g., a tablet showing a list Fragment and a detail Fragment side-by-side from one Activity, versus a phone showing them as two separate screens). They also enabled reusing a self-contained chunk of UI+logic across multiple Activities without duplicating code.

### Fragment vs. Activity

| | Activity | Fragment |
|---|---|---|
| System-launchable via Intent | Yes | No |
| Has its own window | Yes | No — draws into its host's window |
| Can exist without a host | Yes | No — always requires a host |
| Has a View lifecycle separate from its own instance lifecycle | No | Yes — the single most important distinction, covered in Section 3 |

### Fragment vs. View

A plain `View`/`ViewGroup` has no lifecycle of its own — it's purely a drawing/layout unit. A Fragment wraps a View with lifecycle callbacks, state saving/restoration, and its own `FragmentManager` for nesting.

### Fragment vs. Compose UI

A `@Composable` function has no independent lifecycle of its own in the Fragment/Activity sense — it relies on the hosting Activity/Fragment's `Lifecycle` (via `LocalLifecycleOwner`). This does not make Fragments obsolete — see Section 9.

### Fragment Lifecycle Ownership

A Fragment is a `LifecycleOwner` **and**, separately, exposes a second, distinct `LifecycleOwner` for its View (`viewLifecycleOwner`) once a View exists. This dual-ownership model is unique to Fragments among core Android components — the subject of Section 3.

### When Fragments Are Appropriate in Modern Android Applications

Fragments remain appropriate when: the app already uses the View system with Navigation-Component-driven, Fragment-based destinations; multi-pane/adaptive layouts need to swap UI regions within one Activity; or an existing large codebase has significant Fragment investment where a full Compose rewrite isn't justified. A new, Compose-first app can often skip Fragments entirely — but "less necessary" is different from "forbidden" or "deprecated."

### Analogy

If an Activity is a stage, a **Fragment is like a movable set piece** — e.g., a food truck window — that can be wheeled on, swapped, or wheeled off without closing the whole stage. Crucially: **the food truck itself (the Fragment instance) can be kept in storage backstage even after its window/counter display (the View) has been dismantled** — it's not destroyed, just not currently displaying anything. When needed again, a *new* window (View) is built for the *same* truck (Fragment instance), not rebuilt from scratch. This is exactly the View-vs-instance distinction in Section 3.

---

## Section 2: Complete Fragment Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Attached: onAttach()
    Attached --> Created: onCreate()
    Created --> ViewCreated: onCreateView() -> onViewCreated()
    ViewCreated --> ViewStateRestored: onViewStateRestored()
    ViewStateRestored --> Started: onStart()
    Started --> Resumed: onResume()
    Resumed --> Started: onPause()
    Started --> StoppedState: onStop()
    StoppedState --> SavedState: onSaveInstanceState()
    SavedState --> ViewDestroyed: onDestroyView()
    ViewDestroyed --> Destroyed: onDestroy()
    Destroyed --> Detached: onDetach()
    Detached --> [*]

    note right of ViewDestroyed
        Fragment instance still alive here.
        View is gone. viewLifecycleOwner's
        lifecycle has ended; Fragment's own
        lifecycle has not.
    end note
```

| Callback | When it executes | Initialize here | Release here | Instance alive? | View exists? |
|---|---|---|---|---|---|
| `onAttach(context)` | Fragment associated with its host context | Context-dependent setup, no arguments yet | — | Yes | No |
| `onCreate(savedInstanceState)` | Instance created/recreated | Non-view state, reading `arguments` | — | Yes | No |
| `onCreateView(...)` | View hierarchy needs to be created | Inflate layout, return root View | — | Yes | Being created |
| `onViewCreated(view, savedInstanceState)` | Immediately after `onCreateView()` | View binding, click listeners, adapter wiring | — | Yes | Yes |
| `onViewStateRestored(savedInstanceState)` | After the View hierarchy's own saved state is restored | Logic depending on restored View state (e.g., scroll position) | — | Yes | Yes |
| `onStart()` | View becoming visible | UI-visibility-dependent start work | — | Yes | Yes |
| `onResume()` | Interactive | Resume sensors/animations | — | Yes | Yes |
| `onPause()` | Losing focus | — | Fast, critical commits; pause camera/sensors | Yes | Yes |
| `onStop()` | No longer visible | — | Visibility-dependent listeners | Yes | Yes |
| `onSaveInstanceState(outState)` | Before possible destruction | — | Write small View/Fragment state | Yes | Yes (at call time) |
| `onDestroyView()` | View hierarchy torn down (instance is NOT) | — | **All View references** — the single most important release point (Section 8) | Yes | No, after this returns |
| `onDestroy()` | Instance itself torn down | — | Non-view resources tied to the instance | No, after this | No |
| `onDetach()` | Losing association with the host | — | Context-dependent references | No | No |

**Common mistake**: assuming `onDestroy()` is "the" Fragment teardown callback, by analogy with Activity. **`onDestroyView()` is destroyed far more often** — every hide/backstack/certain-transaction event can destroy the View while the instance survives, ready for a new View later.

---

## Section 3: Fragment Lifecycle versus View Lifecycle

This is the most important section of this document.

### The Core Problem

A Fragment has **two separate `LifecycleOwner`s**:

1. **The Fragment itself** (`this`) — lifecycle spans `onAttach()` through `onDetach()`.
2. **`viewLifecycleOwner`** — spans only `onViewCreated()` through `onDestroyView()`.

The Fragment instance can be alive with **no View at all** — e.g., backstacked, or before its View has been (re)created after a prior `onDestroyView()`.

### Why Observing with the Fragment Itself Is Dangerous

If you observe `LiveData`/collect a `Flow` using the Fragment's own lifecycle instead of `viewLifecycleOwner`, the observer **stays registered past `onDestroyView()`**. A new emission then tries to update a destroyed View — crashing, or silently leaking the old View reference through the closure.

### Incorrect Example

```kotlin
class ArticleListFragment : Fragment(R.layout.fragment_article_list) {
    private val viewModel: ArticleListViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // WRONG: uses the Fragment's own lifecycle ("this"), which outlives the View.
        viewModel.articles.observe(this) { articles ->
            view.findViewById<RecyclerView>(R.id.recycler).adapter = ArticleAdapter(articles)
            // If this fires after onDestroyView(), 'view' is stale/detached.
        }
    }
}
```

### Correct Example

```kotlin
class ArticleListFragment : Fragment(R.layout.fragment_article_list) {
    private val viewModel: ArticleListViewModel by viewModels()
    private var binding: FragmentArticleListBinding? = null

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        binding = FragmentArticleListBinding.inflate(inflater, container, false)
        return binding!!.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // CORRECT: tied to viewLifecycleOwner, which ends exactly at onDestroyView().
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.articles.collect { articles ->
                    binding?.recycler?.adapter = ArticleAdapter(articles)
                }
            }
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        binding = null // release the View reference explicitly — see Section 8
    }
}
```

### Why This Matters Architecturally

- `viewLifecycleOwner.lifecycleScope`/`repeatOnLifecycle` guarantees collection stops before `onDestroyView()` completes, eliminating a class of post-View-destruction crashes.
- `LiveData.observe(this, ...)` instead of `viewLifecycleOwner` is flagged by lint in modern tooling precisely because it's such a common, serious mistake.
- `LifecycleRegistry` is the underlying class `Fragment`/`viewLifecycleOwner` use internally — relevant mainly if building your own custom `LifecycleOwner`.

---

## Section 4: FragmentManager Internals

### What Is FragmentManager?

`FragmentManager` is responsible for adding, removing, and tracking Fragments within a host. It owns the Fragment back stack, drives each managed Fragment's lifecycle in sync with its host's lifecycle, and participates in state save/restore.

### FragmentTransaction Operations

| Operation | Effect on View | Effect on Fragment instance |
|---|---|---|
| `add()` | Creates and adds a new View | Creates a new instance |
| `replace()` | Removes current View, adds new one | Old View destroyed; if not on back stack, old instance fully destroyed too |
| `remove()` | Removes the View | Destroys the instance entirely |
| `show()` | Makes an already-added View visible | No change to instance; View already exists |
| `hide()` | Makes the View invisible (NOT destroyed) | No change to instance; View still exists |
| `attach()` | Re-associates a detached Fragment, recreating its View | Instance already existed |
| `detach()` | Destroys the View, keeps instance + state in the FragmentManager | Instance survives |

**Critical distinction**: `hide()`/`show()` never touch the View's existence; `detach()`/`attach()` does destroy and recreate it; `replace()`/`remove()` without back-stack retention can destroy the instance entirely.

### Committing Transactions

| Method | Behavior | Risk |
|---|---|---|
| `commit()` | Asynchronous, scheduled on the main thread's next opportunity | Safe default |
| `commitNow()` | Synchronous, executes immediately; cannot be combined with `addToBackStack()` | Blocks until complete |
| `commitAllowingStateLoss()` | Like `commit()`, but doesn't throw if state has already been saved | **Risk**: can genuinely lose state — suppresses the safety check, not the problem |
| `executePendingTransactions()` | Forces scheduled async `commit()`s to run synchronously immediately | Useful in tests |

### Fragment Instance Management vs. View Management

The FragmentManager tracks Fragment **instances** independently of whether each instance's View currently exists. A Fragment can be "known" to the FragmentManager (included in state-saving) while having no View at all.

### FragmentManager's Role in State Restoration

On Activity recreation, `FragmentManager` recreates its tracked Fragment instances and reattaches saved state automatically for Fragments added via the FragmentManager (including via Navigation Component) — why Navigation-based Fragment navigation "just works" across rotation without extra code.

---

## Section 5: Fragment Back Stack and Navigation

### `addToBackStack(name)`

When the user presses Back, the transaction is **reversed** (the previous Fragment's View/instance is recreated via `attach()`/re-`add()`-equivalent logic) rather than the host Activity finishing.

### Nested FragmentManagers

- **`childFragmentManager`**: hosts a Fragment's own child Fragments — essential for nested UI (e.g., a `ViewPager2` inside a Fragment).
- **`parentFragmentManager`**: the FragmentManager hosting *this* Fragment (Activity's, or another Fragment's `childFragmentManager`).

Mixing these up is a common source of a Fragment appearing at the wrong hierarchy level, or interfering with an unrelated sibling's back stack.

### Navigation Component

`NavController` + a navigation graph provide a higher-level abstraction over raw `FragmentTransaction` calls. **Safe Args** generates type-safe argument-passing classes. **Deep links** can be declared on a destination, letting Navigation construct the correct back stack from an external link.

**Multiple back stacks**: relevant for bottom-navigation-style UIs with several independent graphs (one per tab) — current APIs support preserving each tab's own back stack independently. Verify exact API shape against current official documentation, as this has evolved across releases.

```kotlin
supportFragmentManager.commit {
    setReorderingAllowed(true)
    replace(R.id.fragment_container, DetailFragment.newInstance(itemId))
    addToBackStack("detail")
}
```
```kotlin
findNavController().navigate(ListFragmentDirections.actionListToDetail(itemId))
```

---

## Section 6: Fragment Lifecycle Scenarios

| Scenario | Callback sequence (summarized) | Notes |
|---|---|---|
| Fragment added (`add()`, first time) | Full creation: `onAttach → onCreate → onCreateView → onViewCreated → onViewStateRestored → onStart → onResume` | |
| Replaced, **not** on back stack | Old: `onPause → onStop → onDestroyView → onDestroy → onDetach` | Old instance fully gone |
| Replaced, **added to back stack** | Old: `onPause → onStop → onDestroyView` only | Instance survives, returns without fresh `onCreate` |
| Removed (`remove()`) | `onPause → onStop → onDestroyView → onDestroy → onDetach` | Instance fully gone regardless of back stack |
| Hidden (`hide()`) | `onPause` possibly; **no** `onDestroyView()` | View stays inflated, just invisible |
| Shown again (`show()`) | Reverses visibility; no `onCreateView()` | View was never destroyed |
| Detached (`detach()`) | `onPause → onStop → onDestroyView` | Instance + saved state survive in the FragmentManager |
| Re-attached (`attach()`) | `onCreateView → onViewCreated → onViewStateRestored → onStart → onResume` | Same instance, new View |
| Configuration change | Host recreated; FragmentManager recreates/reattaches Fragments, restoring saved state largely automatically | Each Fragment also goes through its own View teardown/recreate |
| Process death | Same as above, but FragmentManager itself reconstructed from Activity's restored `savedInstanceState` | |
| Nested Fragments | Child lifecycles driven by parent's lifecycle | Child's `onResume()` can't precede parent's |
| ViewPager2 + `FragmentStateAdapter` | Off-screen pages beyond retention policy: View destroyed (`onDestroyView`), instance retained, recreated when scrolled back | `detach()`/`attach()`-like, automatic |

**Be precise**: `hide()`/`show()` never call `onCreateView()`/`onDestroyView()`. `detach()`/`attach()` and back-stacked `replace()` do call `onDestroyView()`/recreate the View but preserve the instance. Only `remove()` or a non-back-stacked `replace()` destroys the instance.

---

## Section 7: State Preservation and Dependency Management

| Mechanism | Scope | Rotation | Process death | Use case |
|---|---|---|---|---|
| Fragment `arguments` Bundle | Per-instance, set at creation | Yes | Yes | Immutable input data |
| `onSaveInstanceState()` (Fragment) | Per-instance, small | Yes | Yes (Bundle-sized) | Small transient UI state |
| `SavedStateHandle` (Fragment-scoped ViewModel) | ViewModel-bound | Yes | Yes (Bundle-sized) | Same role as Activities, ViewModel-mediated |
| Fragment Result API | One-time, via shared FragmentManager | N/A | N/A | One-off result (a picker returning a value) |
| Shared Activity-scoped ViewModel | All Fragments of one Activity | Yes | No (plain) / Yes (w/ `SavedStateHandle`) | Ongoing two-way sharing between siblings |
| Fragment-scoped ViewModel | This Fragment only | Yes | No (plain) / Yes (w/ `SavedStateHandle`) | Private state |
| Nav-graph-scoped ViewModel | One graph/sub-graph | Yes | No (plain) / Yes (w/ `SavedStateHandle`) | Bounded multi-step flow sharing |
| Hilt Fragment scopes | DI-managed, matching Fragment/ViewModel lifetime | N/A | N/A | Preventing dependency leaks into a broader scope |

**Comparing mechanisms**: Fragment Result API for a single one-shot result; Activity-scoped shared ViewModel for ongoing bidirectional sharing between a known, bounded sibling set; nav-graph-scoped ViewModel when sharing should be bounded to one flow, not Activity-wide. Prefer the **narrowest** scope that satisfies the actual requirement — mirrors the ViewModel-scoping principle in [AND002, Section 7, Scenario 10](../AND002/deep-dive.md#section-7-production-scenarios).

---

## Section 8: Memory Management and Common Bugs

### Binding Reference Leaks (ViewBinding)

**Incorrect:**
```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {
    private lateinit var binding: FragmentProfileBinding // never nulled out
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        binding = FragmentProfileBinding.inflate(inflater, container, false)
        return binding.root
    }
    // Missing onDestroyView() cleanup — 'binding' keeps the old View hierarchy
    // alive until this Fragment INSTANCE is destroyed, which can be much
    // later than onDestroyView() (e.g., while backstacked).
}
```

**Correct:**
```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {
    private var _binding: FragmentProfileBinding? = null
    private val binding get() = _binding!!

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        _binding = FragmentProfileBinding.inflate(inflater, container, false)
        return binding.root
    }
    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null // breaks the reference exactly when the View is torn down
    }
}
```

### Fragment Transaction After State Saving

**Problem**: `commit()` after the host Activity's state has already been saved throws `IllegalStateException: Can not perform this action after onSaveInstanceState`.

**Incorrect "fix" (masking, not solving)**: `fragmentManager.commitAllowingStateLoss { ... }` — suppresses the crash but can silently lose the transaction's effect.

**Correct**: check `lifecycle.currentState.isAtLeast(Lifecycle.State.STARTED)` before committing, or defer the transaction — fix the *timing*, don't just suppress the safety check.

### Duplicate Fragments After Recreation

**Problem**: calling `add()` inside the host Activity's `onCreate()` without checking `savedInstanceState == null`, duplicating the Fragment the FragmentManager already restored.

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
    if (savedInstanceState == null) {
        supportFragmentManager.commit { add(R.id.fragment_container, HomeFragment()) }
    }
    // If savedInstanceState != null, FragmentManager already restored the
    // previous Fragment — adding it again here creates a duplicate.
}
```

### Incorrect FragmentManager Selection

Committing on `parentFragmentManager` when `childFragmentManager` was intended (or vice versa) places the Fragment at the wrong nesting level, interfering with an unrelated part of the UI's navigation (Section 5).

### Retaining View References Elsewhere

Passing a Fragment's View into a listener held outside the Fragment's own scope — without clearing it in `onDestroyView()` — reproduces the same leak pattern as the binding example, even without ViewBinding specifically.

---

## Section 9: Fragment and Jetpack Compose

### Fragments Hosting Compose UI

```kotlin
override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
    return ComposeView(requireContext()).apply {
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
        setContent { ProfileScreen(viewModel = profileViewModel) }
    }
}
```

### ViewCompositionStrategy

Determines **when the Compose composition is disposed** relative to the Fragment's View lifecycle. `DisposeOnViewTreeLifecycleDestroyed` (tied to `viewLifecycleOwner`) is generally recommended specifically *because* of the View-vs-instance distinction in Section 3 — disposing on the Fragment's own, longer-lived lifecycle can leave stale composition state alive past `onDestroyView()`.

### Fragment Interoperability (`AndroidView`)

Using a classic View/Fragment-hosted component inside Compose generally uses the `AndroidView` composable rather than embedding a Fragment directly — embedding an actual Fragment inside Compose has significant lifecycle-coordination caveats.

### When to Use Fragment-Based UI vs. Compose-First Navigation

Fragments remain relevant for incrementally migrating a large View/Fragment codebase to Compose screen-by-screen, apps with heavy Fragment+Navigation-Component investment, and hybrid migration-period screens. A new, Compose-first app can skip Fragments entirely — a project-level architectural choice, not a statement that Fragments are deprecated.

---

## Section 10: Production Scenarios

**1. Fragment View destroyed while Fragment instance remains**
- *Root cause*: confusing Fragment-instance lifetime with View lifetime (Section 3).
- *Correct*: null out View/binding references in `onDestroyView()`; use `viewLifecycleOwner` for all View-touching observation.
- *Impact*: crashes or silent no-ops on back-stack navigation patterns.

**2. RecyclerView inside Fragment**
- *Root cause*: adapter assigned in `onViewCreated()`, never cleared in `onDestroyView()`.
- *Correct*: null the adapter (or the whole binding) in `onDestroyView()`.
- *Impact*: memory growth across repeated list navigation.

**3. API response arrives after `onDestroyView()`**
- *Root cause*: collection not scoped to `viewLifecycleOwner`.
- *Correct*: `viewLifecycleOwner.lifecycleScope` + `repeatOnLifecycle(STARTED)`.
- *Impact*: crash spikes tied to fast navigation.

**4. Navigation while an asynchronous operation is running**
- *Root cause*: operation scoped to the View/Fragment lifecycle instead of a ViewModel that can outlive the View swap, or not cancelled at all.
- *Correct*: decide deliberately — survive navigation (shared ViewModel) or cancel (Fragment-scoped ViewModel).
- *Impact*: wasted resources, or a confusing "stale result pops up later."

**5. Shared ViewModel between Fragments**
- *Root cause*: over-broad scope (Activity-scoped where Fragment-scoped was intended).
- *Correct*: default to Fragment-scoped; widen deliberately.
- *Impact*: subtle state-bleed bugs across screens.

**6. Nested Fragment navigation**
- *Root cause*: committing to the wrong `FragmentManager`.
- *Correct*: be deliberate about `childFragmentManager` vs. `parentFragmentManager` at every commit site.
- *Impact*: confusing Back-button behavior ("Back skipped a screen").

**7. Rotation during Fragment transaction**
- *Root cause*: committing from a callback that may fire during/after `onSaveInstanceState()`.
- *Correct*: guard commits with a lifecycle-state check.
- *Impact*: `IllegalStateException` crashes correlated with rapid rotation during background operations.

**8. Fragment restoration after process death**
- *Root cause*: relying on instance fields instead of `arguments`/`onSaveInstanceState()`/`SavedStateHandle`.
- *Correct*: audit all Fragment-held state against the Section 7 table.
- *Impact*: identical business impact pattern to the Activity-level version in [AND002, Section 7, Scenario 11](../AND002/deep-dive.md#section-7-production-scenarios).

**9. Memory leak caused by ViewBinding**
- As detailed in Section 8's binding example — cumulative memory growth concentrated on frequently navigated list-detail screens.

**10. Transaction after `onSaveInstanceState()`**
- As detailed in Section 8 — crashes hard to reproduce manually since they depend on exact backgrounding timing.

**11. Duplicate Fragment after recreation**
- As detailed in Section 8's `savedInstanceState == null` guard — duplicated UI or duplicate analytics/network calls.

**12. ViewPager2 lifecycle behavior**
- *Root cause*: not accounting for `FragmentStateAdapter`'s off-screen View recycling.
- *Correct*: design each page assuming its View can be destroyed/recreated multiple times across scrolling — never assume `onCreateView()` means "first appearance ever."
- *Impact*: a page "forgets" scroll/interaction state when scrolled away and back, if state wasn't preserved per Section 7.

---

## Section 11: Testing and Debugging

- **`FragmentScenario`** (AndroidX Test): launches a Fragment in isolation; can drive it through lifecycle states, including `recreate()` to simulate configuration changes at the Fragment level.
- **Fragment testing**: prefer testing ViewModel/business logic via JUnit where possible; use `FragmentScenario` for lifecycle-and-View-wiring-specific behavior.
- **Fragment lifecycle logging**: log each callback with a consistent tag, explicitly logging both the Fragment's own lifecycle and `viewLifecycleOwner`'s state to make the dual-lifecycle behavior directly observable.
- **Navigation testing**: `TestNavHostController` lets you assert on expected destinations/back-stack state without a full UI test.
- **Espresso**: UI-level assertions once a Fragment's View is on screen.
- **Testing configuration changes**: `FragmentScenario.recreate()` or `ActivityScenario.recreate()` on the host.
- **Testing state restoration**: combine `FragmentScenario` with explicit `Bundle` construction to simulate process-death-style restoration.
- **Debugging transaction failures**: `IllegalStateException` messages are generally explicit about the cause ("state loss," "duplicate ID") — read them before reaching for `commitAllowingStateLoss()`.

---

## Section 12: Senior Engineer Interview Questions

1. Explain precisely why observing `LiveData` with the Fragment itself (`this`) instead of `viewLifecycleOwner` is dangerous, with a concrete failure scenario.
2. Walk through the callback sequence difference between a back-stacked `replace()` and a non-back-stacked `replace()`.
3. Why does `commitAllowingStateLoss()` "fix" a crash without necessarily fixing the underlying problem?
4. What is the difference between `childFragmentManager` and `parentFragmentManager`, and what bug results from confusing them?
5. How does `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed` relate to the Fragment View-vs-instance lifecycle distinction?
6. Explain why ViewBinding references must be nulled in `onDestroyView()` specifically, not `onDestroy()`.
7. How would you decide between a Fragment-scoped ViewModel, an Activity-scoped shared ViewModel, and a navigation-graph-scoped ViewModel for a given sharing requirement?
8. What's the risk of calling `add()` on a FragmentManager inside `onCreate()` without checking `savedInstanceState == null`?
9. How does `FragmentStateAdapter` (ViewPager2) affect what you can assume about `onCreateView()`/`onDestroyView()` call frequency per page?
10. Explain the difference between `commit()` and `commitNow()`, and when `commitNow()` is actually necessary.
11. Why is `onSaveInstanceState()` timing important for deciding whether a transaction commit is safe?
12. What's the architectural risk of embedding a Fragment lifecycle-naively inside a RecyclerView item?
13. How does a nested Fragment's lifecycle relate to its parent Fragment's lifecycle — can a child reach `onResume()` before its parent?
14. Describe a bug caused by using the Fragment's own `lifecycleScope` instead of `viewLifecycleOwner.lifecycleScope` for a Flow collection tied to View updates.
15. How would you test that a Fragment correctly restores its state after a simulated configuration change, without a real device?

### Answer Key

1. The observer stays registered past `onDestroyView()` since the Fragment instance's lifecycle hasn't ended; a later emission can try to update a destroyed View — e.g., a network response arriving just after the user backstacks away from the screen.
2. Back-stacked `replace()`: old Fragment gets `onPause → onStop → onDestroyView` only, instance survives. Non-back-stacked `replace()`: additionally `onDestroy → onDetach`, instance is gone.
3. It suppresses the `IllegalStateException` safety check without addressing *why* the commit happened after state was saved — the transaction's effect may not be reflected when state is restored, silently losing the intended change.
4. `childFragmentManager` hosts this Fragment's own children; `parentFragmentManager` is the FragmentManager hosting this Fragment. Confusing them places a Fragment at the wrong nesting level, potentially corrupting an unrelated back stack.
5. It ties Compose's composition lifetime to `viewLifecycleOwner` rather than the Fragment's own, longer-lived lifecycle, preventing stale composition state from lingering past View destruction.
6. The View (and anything referencing it, like a ViewBinding instance) is torn down at `onDestroyView()`, which happens far more often and far earlier than `onDestroy()` — nulling only in `onDestroy()` would leak every intervening View.
7. Default to Fragment-scoped; use Activity-scoped only for genuine bidirectional sharing between a known, bounded sibling set; use nav-graph-scoped when sharing should be bounded to one flow without leaking Activity-wide.
8. It can add a duplicate Fragment on top of the one already restored from `savedInstanceState`, since the check distinguishes "fresh creation" from "recreation."
9. Off-screen pages beyond the adapter's retention window have their View destroyed and later recreated while scrolling, so these callbacks can fire multiple times per page across the instance's lifetime — never assume once-only.
10. `commit()` is asynchronous; `commitNow()` executes synchronously immediately and cannot combine with `addToBackStack()` — necessary when subsequent code depends on the transaction having already applied.
11. A commit attempted after `onSaveInstanceState()` has run throws `IllegalStateException` by default, since the state that would need to reflect the new transaction has already been captured.
12. RecyclerView items have no natural Fragment-hosting lifecycle boundary matching view recycling, so a lifecycle-naive embedded Fragment risks leaking or mismatching state across recycled item views.
13. Yes, nested — a child Fragment cannot reach `onResume()` before its parent, since the parent's lifecycle state gates the child's.
14. Using the Fragment's own `lifecycleScope` causes the collection to keep running (and potentially crash/update a stale View) past `onDestroyView()`, since the Fragment's own lifecycle outlives the View.
15. Use `FragmentScenario`, call `.recreate()`, and assert that Fragment/ViewModel-held state (via `SavedStateHandle`/`onSaveInstanceState()`) matches expectations, without touching a physical device.

---

## References

- Fragment Lifecycle: https://developer.android.com/guide/fragments/lifecycle
- FragmentManager: https://developer.android.com/guide/fragments/fragmentmanager
- Navigation: https://developer.android.com/guide/navigation
- ViewModel: https://developer.android.com/topic/libraries/architecture/viewmodel
- Compose-in-Views Interoperability: https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views

**Verification note**: Navigation Component's multiple-back-stack API and exact `FragmentStateAdapter` retention behavior have evolved across library releases — confirm against current official documentation for the version in use.
