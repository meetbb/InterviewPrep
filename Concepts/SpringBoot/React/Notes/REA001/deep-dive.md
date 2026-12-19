# REA001 — React Mental Model and Declarative UI (Deep Dive)

> Revision: [revision.md](./revision.md) · Internals: [advanced-reference.md](./advanced-reference.md) · Interview questions: [interview-questions.md](./interview-questions.md)

---

## 1. Start Here: The Problem React Solves

You are an iOS developer, so you already know the pain. In **UIKit** you did this:

```swift
// Imperative: you tell the UI HOW to change, step by step
if user.isLoggedIn {
    loginButton.isHidden = true
    welcomeLabel.text = "Hi \(user.name)"
    welcomeLabel.isHidden = false
    logoutButton.isHidden = false
} else {
    loginButton.isHidden = false
    welcomeLabel.isHidden = true
    logoutButton.isHidden = true
}
```

Every time data changes you must remember **every view that depends on it** and update each one. Miss one and the screen shows stale or contradictory data. As screens grow, the number of state combinations explodes and bugs appear ("the badge count didn't clear when I logged out").

The web had the same problem with raw JavaScript and the DOM (`document.getElementById(...).style.display = 'none'`). React (Facebook, 2013) was created to fix it.

**React's idea:** stop describing *changes*. Describe *what the screen should look like for a given state*, and let the library work out the changes.

If you have used **SwiftUI**, you already know this idea. SwiftUI was heavily inspired by React.

| Concept | UIKit | SwiftUI | React |
|---|---|---|---|
| Style | Imperative | Declarative | Declarative |
| UI definition | Mutate views | `body` returns a view | Component returns JSX |
| State | Properties you manually sync | `@State` | `useState` |
| Update trigger | You call setters | State change re-evaluates `body` | State change re-calls the function |

---

## 2. Analogy: The Restaurant Order Slip

Imagine two ways to tell a kitchen what to do.

- **Imperative:** you stand over the chef: "Take the pan off. Add salt. Turn the heat down. Flip the egg." You manage every step, and if you forget one, dinner is ruined.
- **Declarative:** you hand over an order slip: "One medium-rare steak with fries." The chef decides the steps.

In React you hand the order slip (your component's output for the current state). React is the chef: it compares what is on the table now with what the slip says and does the minimum work to make them match.

**Where the analogy stops:** a real chef is a person using judgment. React follows a fixed algorithm (reconciliation), and the "slip" must be a pure description. It cannot have side effects like calling the kitchen's phone mid-order.

---

## 3. The Core Formula

```
UI = f(state)
```

A component is a function. Given the same state and props, it returns the same description of UI. When state changes, React calls the function again, gets a new description, compares it to the previous one, and updates only what differs.

### What a Component Looks Like

```jsx
function Greeting({ name }) {          // props come in
  return <h1>Hello, {name}!</h1>;       // UI description comes out
}
```

`<h1>...</h1>` here is **JSX**, a syntax that compiles to plain JavaScript objects describing UI. (Covered in REA002.)

### A Stateful Example

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);   // state: remembered between renders

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```

You never write "find the button and change its text." You only say: *the button text is "Clicked {count} times"*. When `setCount` runs, React re-calls `Counter`, gets a new description with the new count, and updates the text.

---

## 4. What Happens Step by Step

```
1. First load
   React calls Counter()          -> returns description (count = 0)
   React builds real DOM          -> <button>Clicked 0 times</button>

2. User clicks
   onClick runs setCount(1)
   React schedules a re-render

3. Re-render
   React calls Counter() again    -> returns description (count = 1)
   React compares old vs new      -> only the text differs
   React updates only that text node in the real DOM
```

Three terms you must keep separate:

| Term | Meaning |
|---|---|
| **Render** | React *calls your component function* to get a description. It does NOT mean "paint to screen." |
| **Commit** | React applies the differences to the real DOM. |
| **Paint** | The browser draws pixels. Not controlled by React. |

A component can render many times without any DOM change (if the output is identical, nothing is committed).

---

## 5. Why Components Must Be "Pure"

React may call your function **more than once**, at times you do not control (re-renders, StrictMode double-invocation in development, concurrent rendering). So the function body must behave like a pure function:

- Same inputs, same output.
- No changing outside variables.
- No network calls or timers directly in the body.

```jsx
// BAD: mutates something outside, result depends on hidden state
let clicks = 0;
function Bad() {
  clicks++;                      // side effect during render
  return <p>{clicks}</p>;
}

// GOOD: derives output only from props and state
function Good({ items }) {
  return <p>{items.length} items</p>;
}
```

Side effects (fetching, subscriptions) go in **event handlers** or **`useEffect`** (REA010). Backend analogy: a component body is like a stateless service method used for computation; a `@Transactional` write does not belong inside a getter.

---

## 6. One-Way Data Flow and Component Trees

React UIs are trees of components.

```
App
 ├── Header
 │    └── UserMenu
 └── Dashboard
      ├── StatsCard
      └── OrderList
           └── OrderRow (x many)
```

- **Data flows down** as props (parent to child).
- **Events flow up** as callbacks (child calls a function the parent passed).

This makes bugs traceable: if `OrderRow` shows wrong data, you look at the parent that passed the props. Compare to two-way binding in older frameworks (AngularJS), where any view could silently change any model.

---

## 7. State Is a Snapshot, Not a Variable

This is the most common beginner confusion.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    console.log(count);   // still prints the OLD value
  }
  ...
}
```

Each render has its own fixed `count`. `setCount` does not change the current variable; it **requests a new render** where `count` will have the new value. Think of each render as a photograph of state at that moment.

Also: **never mutate state directly.**

```jsx
// BAD: React cannot tell anything changed (same array reference)
items.push(newItem);
setItems(items);

// GOOD: new array, React sees a different reference
setItems([...items, newItem]);
```

React decides "did it change?" by comparing references, not deep contents. Backend analogy: treat state like an immutable value object / Java `record`.

---

## 8. When to Use React, When Not To

**Use it when:**
- The UI is interactive and state-driven (dashboards, forms, admin consoles).
- Many parts of the screen depend on the same data.
- You need a large ecosystem and hiring pool.

**Avoid or reconsider when:**
- Content is mostly static and SEO-critical (plain HTML or a static-site generator may be simpler; or use Next.js).
- A tiny widget on an otherwise server-rendered page (a heavy framework may be overkill).
- The team has no frontend capacity and a server-rendered approach (Thymeleaf with HTMX) meets the need.

---

## 9. Sample Code: A Small Realistic Component

An order status panel such as you might build against a Spring Boot API.

```jsx
import { useState } from "react";

function OrderPanel({ orders }) {                 // props: data from parent
  const [filter, setFilter] = useState("ALL");    // state: user's choice

  // derived data: computed during render, NOT stored in state
  const visible = orders.filter(
    (o) => filter === "ALL" || o.status === filter
  );

  return (
    <section>
      <select value={filter} onChange={(e) => setFilter(e.target.value)}>
        <option value="ALL">All</option>
        <option value="PENDING">Pending</option>
        <option value="SHIPPED">Shipped</option>
      </select>

      {visible.length === 0 ? (
        <p>No orders.</p>
      ) : (
        <ul>
          {visible.map((o) => (
            <li key={o.id}>{o.id}: {o.status}</li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

What to notice:
- Only `filter` is state. `visible` is **derived**, so it can never be out of sync.
- No DOM manipulation anywhere.
- Changing the dropdown calls `setFilter`, React re-calls `OrderPanel`, and only the list changes.

---

## 10. Common Use Cases

| Use case | Why React fits |
|---|---|
| Admin dashboards over Spring Boot APIs | Many widgets reacting to shared filters |
| Forms with live validation | State drives error display |
| Real-time views (Kafka -> WebSocket -> UI) | Incoming data updates state, UI follows |
| Reusable design systems | Components compose and encapsulate |

---

## 11. Failure Scenarios and What Goes Wrong

| Mistake | Symptom | Fix |
|---|---|---|
| Mutating state directly | UI does not update | Create new objects/arrays |
| Storing derived data in state | Two sources of truth drift apart | Compute during render |
| Side effects in render body | Duplicate API calls, infinite loops, double logs in dev | Move to event handler or `useEffect` |
| Expecting `setState` to update immediately | Stale value read right after the call | Use the next render, or functional update `setCount(c => c + 1)` |
| Missing or unstable `key` in lists | Wrong item state after reorder, input values jump | Use stable unique IDs, not array index |
| Treating "re-render" as "slow" | Premature `useMemo` everywhere | Re-render is cheap; measure before optimizing |

---

## 12. How a Senior Engineer Explains It

> "React is a declarative UI library. I describe the UI as a pure function of props and state, and React reconciles that description against the DOM and applies the minimal updates. That removes a whole class of bugs where hand-written update code drifts out of sync with the data. State is immutable and updated through setters, data flows down through props, and events flow up through callbacks, which keeps the system predictable and debuggable."

For practice questions see [interview-questions.md](./interview-questions.md).
