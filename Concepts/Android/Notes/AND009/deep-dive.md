# AND009 — Jetpack Compose Internals and Recomposition (Deep Dive)

> Concept_ID: AND009 | Quick revision: [revision.md](./revision.md) | Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md)
> Related: [AND010 — View Measure Layout and Draw Passes](../AND010/deep-dive.md) (how Compose's layout phase ultimately reaches the screen) · [AND025 — Kotlin Coroutines and Structured Concurrency](../AND025/deep-dive.md) (effect APIs are built on coroutine scopes)

This document assumes basic familiarity with writing composables — it focuses on **why Compose behaves the way it does under the hood**, not composable syntax itself.

---

## Table of Contents

1. Introduction — The Declarative Model
2. Composition, the Slot Table, and Positional Memoization
3. State, Snapshots, and Recomposition Scopes
4. The Compose Compiler and Skippability
5. Stability in Depth
6. Phases: Composition, Layout, Draw
7. Side Effects — The Correct APIs and Why They Exist
8. `CompositionLocal`
9. Production Scenarios
10. Testing and Debugging
11. Senior Engineer Interview Questions
References

---

## Section 1: Introduction — The Declarative Model

Compose inverts the traditional imperative UI model. Instead of writing code that *mutates* existing views (`textView.text = newValue`), you write a function that *describes* what the UI should look like given the current state:

```kotlin
@Composable
fun Greeting(name: String) {
    Text("Hello, $name")
}
```

Calling `Greeting("Alice")` doesn't "render" anything by itself in the traditional sense — it **emits** a description of a `Text` node into the current composition. The Compose runtime is responsible for turning that emitted description into actual on-screen pixels, and for efficiently updating it later when inputs change.

### Why This Model Exists

- It makes the UI a (nearly) pure function of state — eliminating an entire class of bugs where a view's displayed value silently drifts from the underlying data because some code path forgot to update it.
- It allows the framework, not the developer, to decide *how* to efficiently reconcile what changed — similar in spirit to React's virtual DOM diffing, but Compose's mechanism (positional memoization + the snapshot system) is different in important ways (Section 2–3).
- It composes naturally — a composable function is just a regular function, so UI can be built from smaller composables the same way any code is decomposed, without a separate templating/XML layer.

---

## Section 2: Composition, the Slot Table, and Positional Memoization

### The Slot Table

As composable functions run, the Compose runtime records what they emit into a data structure called the **slot table** — a flat, gap-buffer-like array that stores composition data (emitted nodes, `remember`ed values, state subscriptions) indexed by position and nesting depth, not by name or object identity.

### Positional Memoization

`remember { ... }` — and the broader mechanism for retaining values across recompositions — works by **call-site position**: the compiler inserts a unique, stable *group key* for each composable call site, and the slot table uses that key (plus structural position) to know "this is the same logical call as last time, reuse what's stored here."

```kotlin
@Composable
fun Example(showExtra: Boolean) {
    if (showExtra) {
        val a = remember { mutableStateOf(0) } // group A
    }
    val b = remember { mutableStateOf(0) } // group B
}
```

If `showExtra` toggles, the slot table correctly associates `a`'s remembered state with its own group — this is precisely why **conditionally calling composables (or `remember`) in a way that changes call order/count between recompositions** is dangerous: without a stable `key()`, the runtime can misattribute slot-table entries to the wrong logical call, corrupting state or triggering apparent "it reset for no reason" bugs.

### `key()`

```kotlin
items.forEach { item ->
    key(item.id) {
        ItemRow(item)
    }
}
```

`key()` lets you explicitly disambiguate slot-table identity (e.g., for list items whose order/count can change) instead of relying purely on structural call position — the direct analog to React's `key` prop on list children.

---

## Section 3: State, Snapshots, and Recomposition Scopes

### `MutableState<T>` and the Snapshot System

`mutableStateOf(value)` returns a `MutableState<T>` backed by Compose's **snapshot system** — a transactional, MVCC-like mechanism (`Snapshot`/`SnapshotMutableState`) that tracks reads and writes so the runtime knows exactly which code *read* a given piece of state. This is the same underlying mechanism that powers Compose's state observation regardless of whether the state is UI-related — it's a general-purpose observable-state system, not something special-cased to `Text`/`Button`.

### Recomposition Scopes

When a composable function's body runs, the compiler wraps the *smallest re-runnable unit* in a **restart scope** — conceptually a lambda the runtime can re-invoke in isolation. Reading a `State` value anywhere inside that scope **subscribes** the scope to future changes of that state. When the state changes, **only the subscribed scope(s) are scheduled to recompose** — not the entire enclosing function, and not unrelated sibling composables that never read that state.

```kotlin
@Composable
fun Screen(viewModel: ScreenViewModel) {
    val count by viewModel.count.collectAsStateWithLifecycle()
    Column {
        Header() // does NOT recompose when count changes — doesn't read it
        Text("Count: $count") // DOES recompose — reads count directly
    }
}
```

### The Recomposer

A `Recomposer` is the coroutine-based driver that collects invalidated scopes (from state writes) and schedules them to re-run, batched to the next frame via the associated `Clock`/`MonotonicFrameClock`. Recomposition is **not synchronous** with a state write — it's scheduled, batched, and can coalesce multiple writes into a single recomposition pass.

---

## Section 4: The Compose Compiler and Skippability

The Compose **compiler plugin** (a Kotlin compiler plugin, not an annotation-processor/reflection mechanism) transforms every `@Composable` function at compile time to:

- Insert group-key tracking calls for the slot table (Section 2).
- Generate parameter **comparison logic** so the runtime can decide, on recomposition, whether this call's inputs actually changed.
- Mark the function as **skippable** if all its parameters are stable (Section 5) and restartable — meaning if none of its parameters changed since last composition, the runtime can skip re-running its body entirely and reuse the prior result.

### Skipping vs. Not Skipping

A composable is skipped when **every** parameter is either unchanged (by `equals()`, for stable types) or the composable has been marked non-restartable/always-recompose for some reason (e.g., it directly reads unstable state). Skipping is Compose's primary performance lever — the entire "fine-grained recomposition" value proposition depends on most of the tree being skippable most of the time.

---

## Section 5: Stability in Depth

### What Makes a Type "Stable"

The Compose compiler infers stability per type:

- **Primitives** (`Int`, `Boolean`, `String`, etc.) are always stable.
- A class is inferred stable if **all** its properties are stable `val`s (immutable) and it has no mutable public state.
- `@Stable` and `@Immutable` are annotations you can apply to **assert** stability to the compiler when it can't infer it automatically (e.g., a class from another module compiled without visibility into its internals) — misusing these to lie about actual mutability causes **silent, hard-to-diagnose skipped updates**, since the runtime will trust the assertion and skip recomposition even when the value truly changed.
- A plain `List<T>`/`Map<K,V>` (standard Kotlin collection interfaces) is **inferred unstable by default**, because the compiler cannot prove the underlying implementation is immutable (it could be a `MutableList` in disguise) — this is one of the most common, surprising sources of unwanted recomposition in real codebases. Prefer `kotlinx.collections.immutable`'s `ImmutableList`/`ImmutableMap`, or wrap mutable collections behind a truly immutable data class copy.

### Consequence of Instability

If a composable's only changed parameter is of an unstable type, the compiler **cannot** safely skip it — even if the actual value is logically unchanged — because it can't prove equality is meaningful. This forces recomposition of that composable (and potentially children) on every recomposition of its parent, regardless of whether anything the user would call "changed" actually did.

---

## Section 6: Phases: Composition, Layout, Draw

Compose's frame production runs in three logical phases, each able to feed the next incrementally:

1. **Composition** — run composable functions, emit/update the node tree (Sections 1–4).
2. **Layout** — measure and place each node (parallels [AND010](../AND010/deep-dive.md)'s measure/layout passes in the View system, but Compose's `Layout`/`Modifier` based measurement is its own single-pass-oriented system rather than the View system's measure-spec recursion).
3. **Draw** — each node issues its actual drawing instructions (via `Canvas`/`DrawScope`) to produce pixels.

**Phases can be partially independent**: a state read only inside a `Modifier.offset { }` lambda (layout phase) or `Modifier.drawBehind { }` (draw phase) can trigger **just that phase** to redo its work, without re-running composition at all — a deliberate, important performance optimization (e.g., animating an offset via a lambda-based modifier avoids recomposition entirely, only re-triggering layout/draw).

---

## Section 7: Side Effects — The Correct APIs and Why They Exist

Because a composable function:

- Can be **skipped** entirely.
- Can run **more than once** for the same logical "instance" (e.g., during certain recomposition passes).
- Does **not** guarantee strict top-down execution order across a recomposition pass.

...placing a side effect (network call, logging, mutating a shared external object) directly in a composable's body is unsafe — it might run zero, one, or multiple times unpredictably. Compose provides dedicated APIs instead:

| API | Use |
|---|---|
| `LaunchedEffect(keys)` | Launches a coroutine scoped to the composition, re-launched (cancelling the prior one) when `keys` change — the standard way to trigger suspend work tied to entering composition or a key change |
| `DisposableEffect(keys)` | Like `LaunchedEffect` but for non-coroutine resources needing explicit cleanup (listeners, callbacks) — must return an `onDispose { }` block |
| `SideEffect { }` | Runs **after every successful recomposition** — for publishing Compose state out to a non-Compose system (e.g., updating an analytics property) |
| `derivedStateOf { }` | Computes a derived value that only triggers recomposition of its readers when the **computed result** changes, not every time an input state changes — avoids over-invalidation when a cheap input changes often but the derived output rarely does |
| `produceState { }` | Converts a non-Compose async source (callback API, Flow without a direct `collectAsState`) into Compose `State` |

```kotlin
@Composable
fun UserProfile(userId: String, viewModel: ProfileViewModel) {
    LaunchedEffect(userId) {
        viewModel.loadUser(userId) // re-runs only when userId changes, cancels prior load
    }
}
```

---

## Section 8: `CompositionLocal`

`CompositionLocal` provides **implicit, tree-scoped** data (theme colors, `LocalContext`, text styles) without threading a parameter through every composable call explicitly — any composable under a `CompositionLocalProvider` can read the current value via `.current`.

- It is **not** a general-purpose dependency-injection replacement for app architecture — overusing it for business-logic dependencies (instead of explicit parameters or a DI framework) makes data flow harder to trace and is widely considered a Compose anti-pattern outside genuinely cross-cutting, UI-tree-scoped concerns (theming, density, layout direction).
- Reading a `CompositionLocal` subscribes the reading scope to recomposition the same way reading any other `State` does, if its value changes.

---

## Section 9: Production Scenarios

**1. Unexpected full-screen recomposition on every keystroke**
- *Problem*: typing into one text field causes visibly janky recomposition of unrelated parts of the screen.
- *Root cause*: a single hoisted `MutableState` (e.g., one large UI-state data class) is read broadly across the screen, so any field update invalidates every scope reading that whole object.
- *Correct*: narrow state reads (read only the specific field each composable needs, e.g. via `derivedStateOf` or splitting state into smaller independent `State` holders).
- *Impact*: visible jank/dropped frames on every keystroke, worse on lower-end devices.

**2. List item state "resets" when items are reordered/filtered**
- *Problem*: scroll position, expanded/collapsed state, or per-item `remember`ed values appear to jump to the wrong item after a list mutation.
- *Root cause*: `LazyColumn`/`forEach` items without a `key()`, so positional memoization misattributes slot-table state after reordering.
- *Correct*: always supply a stable `key` (e.g., item ID) to `LazyColumn`'s `items()` or `key()` blocks.
- *Impact*: confusing, hard-to-reproduce "state leaks between items" bug reports.

**3. Side effect silently runs twice**
- *Problem*: an analytics event or network call inside a composable's body fires more often than expected.
- *Root cause*: side-effectful code placed directly in the composable body instead of `LaunchedEffect`, and the composable recomposed more than once for reasons unrelated to the developer's mental model.
- *Correct*: move the call into `LaunchedEffect(key)`, which has well-defined, documented re-execution semantics.
- *Impact*: duplicated analytics/business events, hard to catch without recomposition-count logging.

**4. Lambda-driven parameter prevents skipping**
- *Problem*: a child composable never gets skipped despite its "data" parameters never changing.
- *Root cause*: a non-stable lambda (capturing changing state) or an unstable object is also passed as a parameter, forcing recomposition regardless of the other, truly-unchanged parameters.
- *Correct*: hoist/remember the lambda (`remember(key) { { ... } }` or a stable method reference) and ensure other parameters are stable types.
- *Impact*: silent performance regression — nothing crashes, but recomposition work scales with screen complexity unnecessarily.

**5. `@Immutable`/`@Stable` misapplied to a genuinely mutable class**
- *Problem*: UI silently fails to update after a state change.
- *Root cause*: a class annotated `@Stable` (asserting stability to the compiler) actually has mutable public fields that changed — the compiler trusts the annotation and skips recomposition.
- *Correct*: only annotate genuinely immutable/stability-respecting types; prefer compiler-inferred stability where possible.
- *Impact*: a stale UI bug that's very hard to trace back to an incorrect stability annotation.

---

## Section 10: Testing and Debugging

- **Layout Inspector (Compose mode)**: visualizes the live composition tree, recomposition counts per composable, and semantics tree.
- **`Modifier.composed { }` / recomposition counters**: adding visible recomposition-count overlays (a common debug utility, e.g. via a custom `Modifier` or the "Show Recomposition Counts" Layout Inspector option) pinpoints exactly which composables are recomposing more than expected.
- **Compose Compiler Metrics/Reports**: the Compose compiler can emit a stability report (`-P plugin:androidx.compose.compiler.plugins.kotlin:reportsDestination=...`) listing which classes/composables are inferred stable, unstable, skippable, or restartable — essential for auditing a real codebase's recomposition behavior beyond guesswork.
- **`compose-rules`/lint checks**: static-analysis rule sets (e.g., from the `twitter/compose-rules` family or built-in Android Studio lint) flag common anti-patterns (unstable collection parameters, missing `key()`, side effects in composable bodies).
- **Snapshot/UI testing**: `createComposeRule()` + `ComposeTestRule` for semantics-based UI assertions and interaction testing, independent of the underlying View system.

---

## Section 11: Senior Engineer Interview Questions

1. Explain precisely what triggers a recomposition scope to be invalidated and re-run.
2. Why is `remember`'s behavior tied to call-site position, and what bug class does that create if composable calls are conditional without `key()`?
3. What does "stable" mean to the Compose compiler, and why is a plain `List<T>` unstable by default?
4. Walk through what happens, phase by phase, when a `Modifier.offset { }` lambda's captured state changes versus when a composable's own state changes.
5. Why must side effects live in `LaunchedEffect`/`DisposableEffect`/`SideEffect` rather than directly in a composable's body?
6. Explain `derivedStateOf` and give a concrete scenario where omitting it causes excess recomposition.
7. What's the risk of misapplying `@Stable`/`@Immutable` to a class that isn't actually immutable?
8. Why is `CompositionLocal` not a good general-purpose dependency injection mechanism?
9. How would you diagnose, in a real app, which composable is causing an unnecessary full-screen recomposition?
10. Explain the difference between composition, layout, and draw phases, and why some state changes can skip composition entirely.

### Answer Key

1. A scope is invalidated when a `State` value it read during its last execution is written to (via the snapshot system) — the write propagates to every scope that previously read that specific state instance, scheduling each for recomposition on the next frame.
2. Compose identifies `remember`ed values by call-site position in the slot table (a group key per call site), not by name or object identity; if the number/order of composable calls (and therefore `remember` calls) changes between recompositions without a `key()` to disambiguate, the slot table misattributes stored values to the wrong logical call, corrupting or "resetting" state unexpectedly.
3. A type is stable if the compiler can prove its equality check reliably signals "nothing meaningfully changed" — enabling safe skipping. `List<T>` is an interface that could be backed by a mutable implementation the compiler can't see into, so it can't guarantee that equal-by-reference instances haven't had their contents mutated out-of-band.
4. A `Modifier.offset { }` lambda reading state only affects the layout phase — Compose can re-run just layout/draw for that node without re-running composition at all; a composable's own state change invalidates its recomposition scope, which re-runs composition for that scope (and then proceeds through layout/draw for whatever it emits) — the former is strictly cheaper because it skips composition entirely.
5. Composable functions can be skipped, re-run multiple times, or run out of strict top-down order across a recomposition pass — a side effect placed directly in the body would then run an unpredictable number of times; the effect APIs have explicit, documented semantics for when they run and how they're cancelled/cleaned up.
6. `derivedStateOf` recomputes its block whenever an input `State` changes, but only notifies/invalidates its *readers* if the computed output actually differs — e.g., exposing "is the list scrolled past item 10" derived from a frequently-changing scroll-offset state avoids recomposing every reader on every pixel of scroll, only when the boolean result flips.
7. The compiler trusts the annotation and will skip recomposition for composables whose only changed parameter is of that type, even when the value's actual mutable state changed — causing a silent stale-UI bug that's hard to trace back to the incorrect annotation.
8. It makes data dependencies implicit and tree-position-dependent rather than explicit function parameters, making it harder to trace where a value comes from, harder to test in isolation, and easy to misuse for business logic that should be explicit and testable — it's intended for genuinely cross-cutting, UI-tree-scoped concerns like theme/density/layout direction.
9. Use the Layout Inspector's recomposition-count overlay (or a custom counting `Modifier`/debug utility) to visually identify which composables recompose more often than expected, then trace back which state they read and whether that state (or an unstable parameter) is broader in scope than necessary.
10. Composition runs composable functions and updates the emitted node tree; layout measures and places nodes; draw issues actual drawing instructions. A state read only inside a layout- or draw-phase lambda (e.g., `Modifier.offset { }`, `Modifier.drawBehind { }`) can invalidate just that later phase without re-running composition, because the dependency never touched the composition phase's tracked scopes.

---

## References

- Thinking in Compose: https://developer.android.com/develop/ui/compose/mental-model
- Compose Phases: https://developer.android.com/develop/ui/compose/phases
- Lifecycle of Composables: https://developer.android.com/develop/ui/compose/lifecycle
- Stability in Compose: https://developer.android.com/develop/ui/compose/performance/stability
- Side Effects in Compose: https://developer.android.com/develop/ui/compose/side-effects

**Verification note**: Exact compiler-inferred stability rules, the recomposer's batching/scheduling behavior, and Layout Inspector tooling specifics have evolved across Compose compiler/runtime versions — confirm against current official documentation for the Compose BOM version in use.
