# REA001 — Senior Engineer Interview Questions

> Concept: React Mental Model and Declarative UI. Supporting notes: [deep-dive.md](./deep-dive.md), [advanced-reference.md](./advanced-reference.md).

---

## Q1. What does "declarative UI" mean, and how does it differ from imperative UI?

**Answer:** In imperative UI you write the steps that mutate views when data changes (UIKit, raw DOM). In declarative UI you describe what the UI should look like for a given state, and the framework computes the changes. `UI = f(state)`. It removes the bug class where hand-written update code misses a dependent view.

**Follow-up:** Which iOS technology uses the same idea? SwiftUI.

---

## Q2. Does "render" in React mean the browser paints the screen?

**Answer:** No. Render means React calls your component function to get a description. Commit applies diffs to the DOM. Paint is done by the browser. A component can render without any DOM change.

---

## Q3. Why must component rendering be pure?

**Answer:** React may call a component multiple times, pause it, restart it or discard the result (concurrent rendering, StrictMode double invocation). Side effects in render would run unpredictably or leak. Side effects belong in event handlers or `useEffect`.

---

## Q4. Why does `setCount(count + 1)` called twice add only 1?

**Answer:** State is a snapshot per render. Both calls read the same `count`. Use the updater form `setCount(c => c + 1)` so each update is applied to the latest pending value.

---

## Q5. Why shouldn't you mutate state directly (`arr.push(x); setArr(arr)`)?

**Answer:** React detects changes by reference comparison. The array reference is unchanged, so React may skip the re-render, and memoized children comparing by reference will not update. Create a new array: `setArr([...arr, x])`.

---

## Q6. Is the Virtual DOM the reason React is fast?

**Answer:** Not exactly. The Virtual DOM is a strategy that enables the declarative model with acceptable performance. It is not faster than carefully hand-written DOM updates. Its value is correctness and productivity. Frameworks like Svelte and Solid can be faster by avoiding the diff.

---

## Q7. Why are keys needed in lists, and why is array index a poor key for dynamic lists?

**Answer:** Keys let reconciliation match old and new items. With index keys, inserting or reordering shifts identities, so state (such as input text) attaches to the wrong item and unnecessary DOM work occurs. Use stable unique IDs from the data.

---

## Q8. When does a component's state get reset?

**Answer:** State belongs to a position in the tree identified by component type and key. It resets when the type at that position changes, when the key changes, or when the component unmounts. Using `key={entityId}` is the standard way to reset a form on entity change.

---

## Q9. Where should data live: props, state, or derived?

**Answer:** Props for data owned by a parent, state for data that changes over time and is owned by this component, and derived values computed during render from those. Do not store derived values in state because that creates two sources of truth.

---

## Q10. You join a project where an AI agent wrote components that call `fetch` directly in the function body. What is wrong and how do you fix it?

**Answer:** The body runs on every render, so it triggers repeated requests and possibly infinite loops (the response updates state, which re-renders, which refetches). Move the fetch into `useEffect` with the right dependency array, or better use a data-fetching library such as TanStack Query (REA010, REA025).
