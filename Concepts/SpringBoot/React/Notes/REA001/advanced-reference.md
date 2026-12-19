# REA001 — React Mental Model and Declarative UI (Advanced Reference)

> Foundations first: [deep-dive.md](./deep-dive.md). This note explains *how React actually delivers the declarative model* and where the model has limits.

---

## 1. Architecture Overview

React is split into layers. Understanding the split explains why React Native, server rendering and the browser all share the same mental model.

```
┌──────────────────────────────────────────────────────┐
│  Your components (functions returning JSX)           │
├──────────────────────────────────────────────────────┤
│  react           : API (useState, createElement...)  │
├──────────────────────────────────────────────────────┤
│  react-reconciler: Fiber tree, diffing, scheduling   │
├──────────────────────────────────────────────────────┤
│  Renderer (host-specific)                            │
│   react-dom | react-native | react-dom/server        │
├──────────────────────────────────────────────────────┤
│  Host platform: browser DOM / native views / HTML str│
└──────────────────────────────────────────────────────┘
```

Why the split exists: the hard problem (deciding *what changed*) is platform-independent, so it lives in the reconciler. Only the last step (*apply the change*) is platform-specific. This is the same separation as a Spring `DispatcherServlet` delegating to pluggable handlers.

---

## 2. From JSX to Elements

JSX is syntax sugar. The compiler (Babel, SWC, esbuild) turns:

```jsx
<h1 className="title">Hi {name}</h1>
```

into a call that produces a plain object, a **React element**:

```js
{
  type: "h1",
  props: { className: "title", children: ["Hi ", name] },
  key: null
}
```

Key insight: an element is a **lightweight, immutable description**, not a DOM node. Creating thousands of them is cheap. A component's return value is a tree of these descriptions.

`type` may be a string (`"h1"`, a host element) or a function (`Counter`, a component). The reconciler calls function types to expand them further.

---

## 3. Execution Sequence of an Update

```
setCount(1)  (inside event handler)
     │
     ▼
Update queued on the component's fiber; lane (priority) assigned
     │
     ▼
Scheduler picks work when the main thread is available
     │
     ▼
RENDER PHASE (interruptible in concurrent mode, no side effects allowed)
   - call Counter() with the new state
   - compare returned elements to the previous fiber tree
   - mark fibers needing insert / update / delete
     │
     ▼
COMMIT PHASE (synchronous, cannot be interrupted)
   - apply DOM mutations
   - run layout effects (useLayoutEffect)
   - browser paints
   - run passive effects (useEffect)
```

Why the render phase must be pure: React may **pause, restart or discard** a render (for example when a higher-priority update arrives). If your render function had side effects, discarded renders would leak them. Purity is what makes concurrent rendering safe. This is the engineering reason behind the "keep render pure" rule, not a style preference.

---

## 4. Reconciliation: Deciding What Changed

React compares the previous and next element trees using two heuristics that reduce an O(n³) general tree-diff to O(n):

1. **Different `type` at the same position:** tear down the old subtree and build a new one (state is lost).
2. **Same `type`:** keep the instance (and its state), update props, and recurse into children.
3. **Lists:** match children by `key`.

Consequences you can reason about:

```jsx
// Switching the component type at the same spot RESETS state
{isAdmin ? <AdminForm /> : <UserForm />}   // different types: state discarded

// Same type, different data: state is PRESERVED unless you change the key
<Profile userId={id} />                     // add key={id} to force reset
```

State is therefore **attached to a position in the tree** (identified by type and key), not to the function itself. This is why `key={userId}` is the idiomatic way to reset a form when the entity changes.

---

## 5. Where State Actually Lives

State is not stored in your function (it is re-created on every call). It lives on the **fiber**, React's internal per-component record. Hooks are stored as a linked list on the fiber, and each `useState` call reads the next slot in order.

```
Fiber for <Counter>
  memoizedState: hook1(useState) -> hook2(useEffect) -> hook3(...)
```

This is the technical reason for the **Rules of Hooks**: hooks must be called in the same order on every render, because React identifies them by call order, not by name. A hook inside an `if` would shift the list and corrupt state mapping.

This is an implementation detail; the public guarantee is only "call hooks unconditionally at the top level."

---

## 6. Batching and the Snapshot Model

Since React 18, state updates are **automatically batched** everywhere (event handlers, promises, timeouts). Multiple `setState` calls in one tick produce a single render.

```jsx
function handle() {
  setA(1);
  setB(2);       // one re-render, not two
}
```

Updater functions queue and apply in order against the latest pending value:

```jsx
setCount(c => c + 1);
setCount(c => c + 1);   // count increases by 2 in the next render
```

versus `setCount(count + 1)` twice, which both read the same snapshot and add only 1.

---

## 7. Limits and Version Differences

| Topic | Detail |
|---|---|
| React 16 | Introduced Fiber (incremental rendering foundation) |
| React 16.8 | Hooks; function components became first-class with state |
| React 17 | Event delegation moved from `document` to the root container |
| React 18 | Concurrent rendering, automatic batching everywhere, `createRoot`, transitions |
| React 19 | Actions, `use`, improved form handling, ref as prop; Server Components stable in supporting frameworks (verify exact details against current release notes) |
| StrictMode (dev) | Double-invokes render and effects to expose impurity; has no production effect |

Declarative does not mean "free":
- React still re-renders a component **and all its children by default** when state changes. Cheap per component, but large trees need care (REA013, REA033).
- The Virtual DOM is not inherently faster than hand-tuned DOM code. Its value is **correctness and developer productivity** with acceptable performance. Frameworks like Svelte and Solid compile away or avoid the virtual diff and can be faster.

---

## 8. Public Guarantees vs Implementation Details

| Public contract (rely on it) | Internal detail (do not depend on it) |
|---|---|
| Components should be pure | Fiber node shape and fields |
| Hooks run in consistent order | Linked-list hook storage |
| State updates may be batched/async | Exact scheduling lanes and timing |
| Keys identify list items | The precise diff heuristics beyond documented behavior |
| Effects run after commit | Whether a render is paused/restarted (it may be) |

---

## 9. Senior-Level Takeaways

- The declarative model is made possible by **pure render + reconciliation + a commit phase that owns all mutations**.
- Purity is required not for style but because React may call, pause or discard renders.
- State belongs to a **tree position**; keys and types control its lifetime.
- Treat the Virtual DOM as an implementation strategy, not the selling point; the selling point is the predictable `UI = f(state)` model.
