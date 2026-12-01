# AND009 — Jetpack Compose Internals and Recomposition (Daily Revision)

> **Target reading time: 5–10 minutes.** For depth: [deep-dive.md](./deep-dive.md). For framework internals + tech-lead scenarios: [advanced-reference.md](./advanced-reference.md).

---

## Simple Definition

**Jetpack Compose** is a declarative UI toolkit where the UI is described as a tree of **composable functions**. **Composition** is the process of running those functions to produce a tree describing the UI; **recomposition** is re-running only the composable functions whose inputs changed, to keep that tree up to date — without re-rendering the whole screen.

## Why It Exists

- Imperative View-system UI (manually mutating `TextView.setText()`, etc.) scales poorly — state and UI easily drift out of sync.
- A declarative model ("UI = f(state)") makes the UI a pure function of state, eliminating a whole class of stale-view bugs.
- Fine-grained recomposition (only re-running what actually changed) is what makes a declarative model performant enough for production, instead of re-rendering everything on every state change.

## Core Mental Model

| Concept | What it is |
|---|---|
| Composable function | A function marked `@Composable` that *emits* UI nodes when run — not a traditional return-a-value function |
| Composition | The tree of emitted nodes + the "slot table" tracking them, produced by running composables |
| Recomposition | Re-running only the composable functions affected by a state change, to update the existing composition |
| `State<T>` / `MutableState<T>` | An observable value; reading it inside a composable subscribes that composable's scope to future changes |
| Snapshot system | The underlying transactional state-observation mechanism that `State` is built on |

## Essential Technical Facts

- Reading a `State` inside a composable's body **subscribes** the smallest enclosing "recomposition scope" to that state — only that scope (not the whole function, not the whole screen) re-runs when it changes.
- `remember { ... }` stores a value **across recompositions** (survives re-running the function) but **not** across configuration changes by itself — use `rememberSaveable` for that.
- The Compose **compiler plugin** rewrites composable functions to track parameters, insert "group" markers in the slot table, and determine whether a composable can be **skipped** (inputs unchanged) — this happens at compile time, not runtime reflection.
- **Stability** of a type determines whether Compose can safely skip recomposition when its value is "equal" — unstable types (e.g., a mutable `List`, or any class the compiler can't prove is stable) force recomposition even when nothing meaningfully changed.
- Recomposition is **not guaranteed to run top-down in order**, and a composable **can be skipped entirely** — never put side effects directly in a composable body; use `LaunchedEffect`/`SideEffect`/`DisposableEffect`.

## Important Comparisons

| | Composition | Recomposition |
|---|---|---|
| When | Initial run, building the tree from scratch | Subsequent runs, updating an existing tree |
| Scope | Whole composable tree | Only scopes whose read `State` changed |
| Cost | One-time per screen/subtree entry | Should be cheap and frequent — the whole point of fine-grained tracking |

## One Practical Example

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    Button(onClick = { count++ }) {
        Text("Clicked $count times") // only this Text's scope recomposes on click
    }
}
```

## Five Common Interview Questions (Concise Answers)

1. **Composition vs recomposition?** Composition builds the UI tree the first time; recomposition re-runs only the parts whose read state changed, to update that existing tree.
2. **Why can't you call `remember` conditionally/in a loop with varying iteration count?** Compose tracks remembered values by **call-site position** (positional memoization/group keys) — changing the shape of calls between recompositions misaligns the slot table, corrupting state. Use `key()` to disambiguate when needed.
3. **What does "stability" mean in Compose?** Whether the compiler can guarantee a type's equality implies no meaningful change, letting Compose safely skip recomposition for composables whose only changed input is such a value.
4. **Where do side effects go, and why not directly in the composable body?** In effect APIs (`LaunchedEffect`, `DisposableEffect`, `SideEffect`) — because a composable function can run multiple times, be skipped, or run out of order; a side effect in the body would run unpredictably.
5. **What's a recomposition scope?** The smallest unit of re-execution Compose can isolate — typically a lambda the compiler inserts around a composable's body — determined by where `State` is actually read, not by function boundaries alone.

## Five Common Mistakes

1. Creating a `List`/mutable collection as UI state directly (unstable — triggers unnecessary recomposition) instead of an immutable `List` or `SnapshotStateList`.
2. Doing side-effectful work (logging, network calls, mutating external state) directly inside a composable body instead of inside `LaunchedEffect`/`SideEffect`.
3. Passing a non-stable lambda/object as a parameter to a `@Composable` that otherwise could be skipped, defeating skipping.
4. Using `remember` without `rememberSaveable` for state that should survive a configuration change.
5. Reading a large state object deep in a hierarchy, forcing a large subtree to recompose instead of narrowing to `derivedStateOf` or hoisting more granularly.

## Rapid-Revision Checklist

- [ ] Can you explain, precisely, what triggers a recomposition scope to re-run?
- [ ] Can you explain positional memoization and why conditional `remember` calls are dangerous?
- [ ] Can you define "stable" and give one unstable-by-default type?
- [ ] Can you name the three common side-effect APIs and when each is used?
- [ ] Can you explain why recomposition order/skipping means side effects don't belong in the function body?

---
Full depth: [deep-dive.md](./deep-dive.md) · Framework internals & tech-lead scenarios: [advanced-reference.md](./advanced-reference.md) · View rendering comparison: [AND010](../AND010/revision.md) · Coroutines/Flow (effect APIs build on these): [AND025](../AND025/revision.md)
