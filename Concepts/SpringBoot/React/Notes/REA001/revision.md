# REA001 — React Mental Model and Declarative UI (Revision)

> Depth: [deep-dive.md](./deep-dive.md) · Internals: [advanced-reference.md](./advanced-reference.md) · Questions: [interview-questions.md](./interview-questions.md)

---

## One-Line Definition

React is a library where you describe the UI as a **function of state** (`UI = f(state)`), and React works out the minimal DOM updates.

## Why It Exists

- Imperative UI code (UIKit, raw DOM) requires manually syncing every view with every data change, so bugs creep in as screens grow.
- Declarative: describe the result, not the steps.

## Mapping to What You Know

| UIKit | SwiftUI | React |
|---|---|---|
| Mutate views | `body` returns views | Component returns JSX |
| Manual sync | `@State` | `useState` |
| Delegates/closures up | Bindings/closures | Callback props |

## Core Rules

1. Component = function: props + state in, UI description out.
2. Render must be **pure** (no side effects, no mutation).
3. Data flows **down** (props), events flow **up** (callbacks).
4. State is a **snapshot** per render; `setState` requests a new render, it does not change the current variable.
5. **Never mutate** state; create new objects/arrays.
6. **Derive** values during render instead of storing them in state.

## Render vs Commit vs Paint

| Phase | Meaning |
|---|---|
| Render | React calls your function (no DOM change yet) |
| Commit | React applies diffs to the real DOM |
| Paint | Browser draws pixels |

## Minimal Example

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Clicked {count}</button>;
}
```

## Top Mistakes

| Mistake | Result |
|---|---|
| `items.push(x); setItems(items)` | No re-render |
| Derived data stored in state | Out-of-sync UI |
| API call in component body | Repeated calls, loops |
| Array index as `key` | Wrong state after reorder |
| `console.log(count)` after `setCount` | Old value |

## Analogy

Order slip to a chef: you state the desired dish (UI for the state); the chef (React) decides the steps. It breaks down because React follows a fixed algorithm and the slip must be a pure description.

## 30-Second Interview Answer

"React is declarative: UI is a pure function of props and state. On a state change React re-calls the component, diffs the new output against the previous one, and commits only the minimal DOM changes. State is immutable, data flows down via props, and events flow up via callbacks."
