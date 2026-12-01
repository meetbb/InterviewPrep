# AND009 — Jetpack Compose Internals and Recomposition (Advanced / Platform Reference)

> Concept_ID: AND009 | Quick revision: [revision.md](./revision.md) | Core depth: [deep-dive.md](./deep-dive.md)

For **Technical Lead / Architect** preparation: Compose runtime internals and senior-architecture interview scenarios. Section 1 describes **implementation detail**, not public API contract, unless marked otherwise.

---

## Table of Contents

1. Framework Internals — The Compose Runtime Beneath the Compiler
2. Performance Architecture at Scale
3. Technical Lead / Architect Interview Questions
4. Challenging Follow-Up Questions
5. References

---

## Section 1: Framework Internals — The Compose Runtime Beneath the Compiler

**Public API vs. implementation detail**: this section describes how the Compose runtime is implemented internally — useful for building intuition but **not** a documented contract; the `androidx.compose.runtime` internals have changed across releases and may continue to.

### The Slot Table as a Gap Buffer

The slot table (`SlotTable`/`SlotWriter`/`SlotReader` internally) is implemented as a flat, linear array with gap-buffer-style insertion/deletion semantics rather than a tree of objects — this is a deliberate design choice for cache-friendly, low-allocation traversal during composition, trading some insertion complexity for fast linear reads during recomposition. Each "group" (a composable call, a `remember`, a control-flow branch) occupies a contiguous region, addressed by position plus a group key (derived from source location, or an explicit `key()`), which is how positional memoization (deep-dive Section 2) is actually realized at the data-structure level.

### The Snapshot System as MVCC

Compose's state observation (`Snapshot`, `SnapshotMutableState`, `SnapshotStateObserver`) is a general-purpose, **multi-version concurrency control (MVCC)**-style system — not something Compose-UI-specific. Each thread can hold its own snapshot of state values; writes are recorded against the current snapshot and only become globally visible when that snapshot is applied, with conflict detection if two snapshots race to mutate the same state. This is why Compose state is safely readable/writable across threads in controlled ways (e.g., from a background coroutine updating a `MutableState` consumed on the main thread) without manual locking — the snapshot system provides the necessary consistency guarantees. `Snapshot.withMutableSnapshot { }` and related APIs expose this directly for advanced use (e.g., batching multiple state writes as one atomic unit).

### `Applier`, `Composer`, and the Node Tree

The `Composer` is the runtime object composable function calls interact with implicitly (injected by the compiler as a hidden parameter) to record groups, remember calls, and emitted nodes. An `Applier` is the abstraction that actually materializes emitted descriptions into a real node tree — for Compose UI, this means `LayoutNode` instances; Compose's runtime is intentionally **platform-agnostic** at this layer (the same `Composer`/slot-table machinery backs Compose for Desktop, Compose Multiplatform, and non-UI uses of the Compose runtime), with the `Applier` implementation being the pluggable part that's platform-specific.

### `Recomposer` Scheduling and `MonotonicFrameClock`

The `Recomposer` collects invalidated scopes into a pending set and drains them on the next available frame pulse, delivered via a `MonotonicFrameClock` (on Android, tied to the `Choreographer`/VSYNC signal — see [AND035](../AND035/advanced-reference.md) if covered). This is why rapid, repeated state writes within a single frame are naturally coalesced into one recomposition pass rather than one pass per write — recomposition is frame-rate-bounded by design, not write-rate-bounded.

### Why Compose Avoids a Virtual-DOM-Style Full Diff

Unlike frameworks that diff an entire previous/next virtual tree, Compose's model never constructs two full trees to compare — the snapshot system already knows precisely which state changed and which scopes read it, so invalidation is **targeted from the start** rather than discovered via tree comparison. This is a meaningfully different (and generally cheaper at scale) architecture than a React-style VDOM diff, despite surface-level similarity in the "declarative UI, efficient updates" pitch.

---

## Section 2: Performance Architecture at Scale

### Baseline Profiles and Compose

Compose composable functions are, at the bytecode level, still regular JVM/ART methods — [AND036](../AND036/advanced-reference.md)'s Baseline Profile mechanism applies to them the same way it does to any other method, and is particularly impactful for Compose-heavy startup paths since cold JIT compilation of deeply nested composable call chains can otherwise be a measurable startup-time cost.

### `LazyColumn`/`LazyRow` Internals

Lazy layouts don't compose their entire item set upfront — they compose and measure only items within (and slightly beyond, for prefetch) the visible viewport, reusing composition "slots" for items that scroll out and back in when keys allow it. This is conceptually similar to `RecyclerView`'s view-recycling model (see [AND010](../AND010/advanced-reference.md) if covered) but implemented through the composition/slot-table machinery rather than a separate view-recycling pool — prefetching schedules ahead-of-viewport composition during idle frame time to reduce jank when new items scroll into view.

### Strong Skipping Mode

Newer Compose compiler versions introduced **strong skipping mode**, which makes composable functions skippable by default even when they take unstable parameters, by comparing parameters using instance equality/memoization heuristics rather than requiring full compiler-provable stability — shifting some of the burden that previously fell on manual `@Stable`/immutable-collection discipline onto the compiler/runtime itself. Treat the exact semantics and default-on status as version-dependent and verify against the Compose compiler release notes in use.

---

## Section 3: Technical Lead / Architect Interview Questions

1. How would you establish a team-wide policy for state modeling (stability, immutability) in a large Compose codebase to prevent recomposition performance regressions from accumulating silently?
2. A screen with deeply nested composables shows measurable jank under profiling, but no individual composable looks obviously expensive. How would you lead the investigation?
3. How would you decide, architecturally, what belongs in `ViewModel` state versus Compose-local `remember`ed state for a feature team to follow consistently?
4. Explain the tradeoffs of adopting strong skipping mode (or an equivalent compiler-level mitigation) versus enforcing strict manual stability discipline across a large codebase.
5. How would you incorporate the Compose compiler's stability report into CI to catch regressions before merge?
6. Design a strategy for migrating a large View-system app to Compose incrementally, addressing both UI-level interop and the differing performance-debugging mental model.
7. How would you explain, to engineers new to Compose, why "just wrap everything in `remember`" is not a universal performance fix?

### Answer Key

1. Mandate immutable data classes (`val`-only, immutable collection types from `kotlinx.collections.immutable` or custom wrappers) for anything exposed as Compose state, require `@Immutable`/`@Stable` annotations only with documented justification and review, and bake a stability-report check (Section 2 of the deep-dive's compiler metrics) into CI rather than relying on ad hoc awareness.
2. Start with the Compose compiler's stability/skippability report to see which composables in that subtree are marked non-skippable, cross-reference with the Layout Inspector's recomposition-count overlay to find which ones actually recompose excessively at runtime, then trace the specific unstable parameter or over-broad state read causing it — avoid guessing from "looks expensive" intuition alone, since Compose jank is very often caused by *unnecessary* recomposition of cheap work repeated often, not one genuinely expensive operation.
3. Model survives-configuration-change, survives-process-death, or business-logic-owned state in `ViewModel` (or an equivalent state holder scoped beyond the composition); model purely transient, UI-presentation-only state (e.g., whether a tooltip is currently expanded, a local animation flag with no business meaning) as `remember`/`rememberSaveable` local to the composable — the dividing line is "does losing/resetting this state on recomposition or rotation matter to the product," not a blanket rule.
4. Strong skipping mode reduces the cost of a team not perfectly following immutability discipline (fewer accidental non-skippable composables from unstable parameters), at the cost of being a compiler-version-dependent behavior that's less transparent/explicit than manually-verified stability — teams should still default to actually-immutable state modeling as the primary discipline, treating strong skipping as a safety net rather than a replacement for it.
5. Run the Compose compiler with its metrics/reports flag enabled in a CI build variant, diff the resulting stability/skippability report against a committed baseline, and fail the build (or flag for review) on newly-introduced non-skippable or unstable classes in performance-sensitive modules.
6. Start interop at clear boundaries (`ComposeView` inside existing View-system screens, or `AndroidView` for legacy Views inside new Compose screens) rather than a big-bang rewrite, migrate screen-by-screen prioritizing high-traffic or high-maintenance-cost screens first, and retrain the team's performance-debugging habits specifically around recomposition/stability concepts (Layout Inspector, stability reports) rather than only the View system's profiling tools (layout/draw pass analysis), since the failure modes are different in kind.
7. `remember` only avoids re-computing a value *across recompositions of the same composable instance* — it doesn't make a composable skippable (that depends on parameter stability), doesn't prevent the composable from being invalidated in the first place (that depends on what state it reads), and indiscriminate use can itself retain unnecessary objects/memory across the composition's lifetime; the actual fix for unwanted recomposition is almost always narrowing state reads and ensuring stability, not wrapping more things in `remember`.

---

## Section 4: Challenging Follow-Up Questions

1. If a composable is marked skippable but one of its lambda parameters captures a changing local `var` by reference, does skipping still work correctly? Why or why not?
2. Can recomposition be triggered without any `MutableState` write at all? Give a concrete mechanism.
3. Does `derivedStateOf` eliminate the underlying input-state reads from being tracked, or only gate whether readers of the *derived* value are invalidated?
4. If two unrelated composables both read the same `CompositionLocal`, and a `CompositionLocalProvider` further up the tree changes its value, do both necessarily recompose at the same time, in the same recomposition pass?
5. Why doesn't `LaunchedEffect`'s coroutine surviving a recomposition (when keys haven't changed) contradict the earlier claim that a composable function can run multiple times?

### Answer Key

1. No — a lambda that captures a changing local `var` by reference is itself typically inferred unstable (or at best, equal-by-reference across recompositions only if the compiler can memoize it, which it generally cannot for a raw captured mutable local) — skipping based on "unchanged parameters" breaks down because the lambda instance's logical behavior changed even if the compiler can't always detect that from equality alone; this is exactly why passing stable, `remember`ed lambdas (or method references bound to stable state) matters.
2. Yes — `CompositionLocal` value changes, `derivedStateOf` output changes, and some internal recomposer-driven re-executions (e.g., certain animation-driving `State` objects like `Animatable`'s internal state) all invalidate scopes through the same snapshot-write mechanism without the developer directly calling `mutableStateOf(...).value = x` at the call site in question — any snapshot-tracked `State` write anywhere in that dependency chain is the actual trigger, not literally a `MutableState` assignment visible in the reader's own code.
3. Only the latter — `derivedStateOf`'s block still reads (and is tracked against) its input states every time one of them changes, so the block itself still re-executes on every input change; the optimization is that *readers of the derived State* are only invalidated/recomposed if the block's computed output is actually different from before, not on every input-state write.
4. Not necessarily in the exact same microscopic recomposition pass — both are invalidated by the same underlying state write and both will be scheduled, but recomposition scheduling/batching by the `Recomposer` (deep-dive Section 3, advanced Section 1) determines actual grouping and ordering; "same CompositionLocal change" guarantees both *get* invalidated, not that they're coalesced into one indivisible unit guaranteed to complete together before anything else runs.
5. It doesn't contradict it — `LaunchedEffect`'s coroutine is tied to its **composition's lifetime and key**, not to "how many times the enclosing composable function body executes": the function body can re-run (recompose) multiple times without changing `LaunchedEffect`'s key, in which case the effect API's own remembered-coroutine machinery (itself built via `remember`/positional memoization) recognizes "same key, don't relaunch" and lets the existing coroutine keep running — the effect's stability is a property the effect API deliberately provides on top of an underlying function body that itself has no such execution-count guarantee.

---

## References

- Compose Runtime source (AOSP/Google Git): consult current `androidx.compose.runtime` source for `SlotTable`, `Snapshot`, `Composer`, and `Recomposer` internals, as these are not part of the stable public API and have changed across releases.
- Compose Phases: https://developer.android.com/develop/ui/compose/phases
- Stability in Compose: https://developer.android.com/develop/ui/compose/performance/stability
- Related: [AND010/advanced-reference.md](../AND010/advanced-reference.md) (View-system rendering internals Compose's layout phase parallels) · [AND035/advanced-reference.md](../AND035/advanced-reference.md) (VSYNC/Choreographer frame scheduling the Recomposer relies on, if covered)

**Note on verification**: Section 1 (slot table, snapshot system, `Composer`/`Applier` internals) and Section 2 (strong skipping mode, lazy-layout prefetch specifics) describe runtime *implementation* details and version-dependent compiler behavior — re-confirm against current Compose runtime source and compiler release notes when precision matters.
