# React — Complete Reference Notes
### Beginner Foundations → Advanced Production Patterns

---

## Table of Contents

**PART 1 — Foundations**
1. What React Actually Is (Mental Model)
2. JSX Deep Dive
3. Components & Props
4. Rendering Lists & Conditional Rendering
5. Event Handling

**PART 2 — State & Hooks Core**
6. useState In Depth
7. useEffect In Depth (the one everyone gets wrong)
8. useRef In Depth
9. Forms & Controlled Inputs

**PART 3 — Intermediate**
10. Component Composition Patterns
11. Context API
12. useReducer
13. Custom Hooks

**PART 4 — Performance**
14. Re-renders: How React Actually Decides
15. useMemo & useCallback
16. React.memo
17. Code Splitting & Lazy Loading

**PART 5 — Ecosystem (What's Used in Production Today)**
18. React Router v6/v7
19. Data Fetching: TanStack Query
20. State Management: Redux Toolkit vs Zustand vs Context
21. TypeScript + React

**PART 6 — Modern React (2024–2026 era)**
22. Server Components (RSC)
23. Suspense & Concurrent Features
24. The `use()` Hook
25. React 19 Actions, `useActionState`, `useOptimistic`
26. Testing Basics (React Testing Library)

---

# PART 1 — FOUNDATIONS

## 1. What React Actually Is (Mental Model)

Before syntax, get this straight — it'll save you months of confusion:

**React is a JavaScript library for building UI by describing "what the UI should look like for a given state" — not "how to change the DOM step by step."**

This is the core paradigm shift from vanilla JS (which you already know well):

| Vanilla JS (imperative) | React (declarative) |
|---|---|
| "Find this div, change its text, add a class" | "When count is 5, render a div that says 5" |
| You manually track DOM changes | React tracks *state*, and re-renders UI to match it |
| `document.querySelector(...).innerText = x` | `<div>{count}</div>` — React handles the update |

**Key concept — the render cycle:**
```
State changes → React re-runs your component function → 
React compares new output to old (Virtual DOM diffing) → 
React updates only the changed parts of the real DOM
```

You never manipulate the DOM directly in React (well — 99% of the time). You just describe the UI as a function of state:

```
UI = f(state)
```

That's the entire mental model. Every hook, every pattern in this doc exists to manage **state** and **side effects** cleanly.

**Virtual DOM (brief, because it's overhyped in interviews but you should know it):**
- React keeps a lightweight JS object representation of the DOM tree (Virtual DOM).
- On state change, it builds a new Virtual DOM tree, diffs it against the previous one (reconciliation), and applies only the minimal set of real DOM changes.
- Why: real DOM operations are expensive; diffing JS objects is cheap.

---

## 2. JSX Deep Dive

JSX = JavaScript XML. It's syntactic sugar — **not HTML**, it *compiles* to function calls.

```jsx
const element = <h1 className="title">Hello, {name}</h1>;

// Compiles to (roughly):
const element = React.createElement("h1", { className: "title" }, "Hello, ", name);

// Modern JSX transform (React 17+) actually compiles to:
import { jsx as _jsx } from "react/jsx-runtime";
const element = _jsx("h1", { className: "title", children: ["Hello, ", name] });
```

**Rules of JSX you must internalize:**

1. **Must return a single root element** (or Fragment).
```jsx
// ❌ Error: Adjacent JSX elements must be wrapped
return (
  <h1>Title</h1>
  <p>Text</p>
);

// ✅ Wrap in a Fragment
return (
  <>
    <h1>Title</h1>
    <p>Text</p>
  </>
);
// <>...</> is shorthand for <React.Fragment>...</React.Fragment>
// Use the full form when you need a `key` prop (e.g., in lists)
```

2. **`className` not `class`, `htmlFor` not `for`** — because these are reserved JS words.

3. **camelCase for attributes**: `onClick`, `onChange`, `tabIndex`, `strokeWidth`.

4. **`{}` embeds JS expressions** (not statements — no `if`, `for` loops directly inside).
```jsx
<p>{2 + 2}</p>                          // ✅ expression
<p>{isLoggedIn ? "Hi" : "Login"}</p>    // ✅ ternary (expression)
<p>{if (x) { return "a" }}</p>          // ❌ statement — not allowed
```

5. **Self-closing tags are mandatory** for elements with no children: `<img />`, `<br />`, `<input />`.

6. **Comments inside JSX** need `{}`:
```jsx
{/* This is a comment */}
```

7. **Boolean, null, undefined render nothing** — useful for conditional rendering:
```jsx
{false}       // renders nothing
{null}        // renders nothing
{isLoading && <Spinner />}  // renders Spinner only if isLoading is truthy
```
> ⚠️ Beginner trap: `{count && <p>{count}</p>}` — if `count` is `0`, React renders the literal `0` on screen (since `0` is falsy but not `null`/`false`/`undefined`). Fix: `{count > 0 && ...}` or `{Boolean(count) && ...}`.

---

## 3. Components & Props

A **component** is just a JavaScript function that returns JSX. That's it — no magic.

```jsx
// Function component (the only kind you'll write in 2026 — class components are legacy)
function Greeting({ name, isVIP }) {
  return <h1>Hello, {name}{isVIP && " 👑"}</h1>;
}

// Usage
<Greeting name="Saad" isVIP={true} />
```

**Props (properties) = how data flows INTO a component from its parent.**

Core rules:
- Props are **read-only** (immutable) inside the child. Never mutate `props` directly.
- Data flow in React is **one-directional / top-down**: parent → child. A child cannot directly change a parent's props (it can only call a function passed down as a prop — see "lifting state up" below).
- Destructure props for readability:
```jsx
// Instead of:
function Card(props) {
  return <div>{props.title}</div>;
}
// Prefer:
function Card({ title, description, onDelete }) {
  return <div><h3>{title}</h3><p>{description}</p></div>;
}
```

**`children` prop** — special, implicit prop for whatever's nested between opening/closing tags:
```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Title</h2>
  <p>Some content</p>
</Card>
// children = [<h2>Title</h2>, <p>Some content</p>]
```
This is huge for composition (covered in Part 3).

**Default props:**
```jsx
function Button({ label, variant = "primary" }) {
  return <button className={variant}>{label}</button>;
}
```

**Prop drilling** (a problem you'll hit fast): passing props through many layers of components that don't need them, just to reach a deeply nested child. Solved by Context API or state managers (Part 3 & 5).

---

## 4. Rendering Lists & Conditional Rendering

**Lists — use `.map()`, always with a `key` prop:**
```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

**Why `key` matters (interview favorite):**
React uses `key` to track which items changed/added/removed between renders, so it can update the DOM efficiently and preserve component state correctly per item.

- ✅ Use a **stable, unique ID** (`todo.id` from your data).
- ❌ Never use array `index` as key if the list can be reordered, filtered, or items can be inserted/removed — it causes state to attach to the wrong item and subtle bugs (inputs showing wrong values, animations glitching, etc.). Index-as-key is only "safe" for static lists that never reorder/change.

**Conditional rendering — 4 common patterns:**
```jsx
// 1. Ternary (for either/or)
{isLoggedIn ? <Dashboard /> : <LoginForm />}

// 2. Logical AND (render or nothing)
{hasError && <ErrorBanner message={error} />}

// 3. Early return (whole component conditional)
function Profile({ user }) {
  if (!user) return <p>Loading...</p>;
  return <div>{user.name}</div>;
}

// 4. Switch-like via object map (cleaner than long if/else chains)
const statusComponents = {
  loading: <Spinner />,
  error: <ErrorMessage />,
  success: <DataView />,
};
return statusComponents[status];
```

---

## 5. Event Handling

React wraps native DOM events in **SyntheticEvents** — a cross-browser wrapper with the same API as native events, for consistency.

```jsx
function Button() {
  function handleClick(e) {
    e.preventDefault(); // works just like native
    console.log("clicked", e.target);
  }
  return <button onClick={handleClick}>Click</button>;
}
```

**Critical rule: pass the function reference, don't call it:**
```jsx
<button onClick={handleClick}>Click</button>   // ✅ correct — passes the function
<button onClick={handleClick()}>Click</button> // ❌ WRONG — calls it immediately on render, not on click
<button onClick={() => handleClick(id)}>Click</button> // ✅ correct way to pass arguments
```

**Event pooling note:** In React 17+, synthetic events are no longer pooled (this used to trip people up in older React — `e.persist()` isn't needed anymore).

---

# PART 2 — STATE & HOOKS CORE

> **Rules of Hooks (non-negotiable, asked in every interview):**
> 1. Only call hooks at the **top level** of a component/custom hook — never inside loops, conditions, or nested functions.
> 2. Only call hooks from **React function components** or **custom hooks** — never regular JS functions.
> Why: React relies on the *call order* of hooks being identical on every render to correctly match state to the right `useState`/`useEffect` call internally (it uses a linked list indexed by call order, not by variable name).

```jsx
// ❌ WRONG
if (condition) {
  const [x, setX] = useState(0); // breaks hook order between renders
}

// ✅ CORRECT
const [x, setX] = useState(0);
if (condition) { /* use x here */ }
```

---

## 6. useState In Depth

```jsx
const [count, setCount] = useState(0);
```
- Returns an array: `[currentValue, setterFunction]`.
- Calling the setter **schedules a re-render** — it does NOT mutate the variable immediately.

**State updates are asynchronous & batched:**
```jsx
function handleClick() {
  setCount(count + 1);
  console.log(count); // still logs OLD value — state hasn't updated yet in this render cycle
}
```

**Functional updates — use when new state depends on old state:**
```jsx
// ❌ Risky with multiple rapid updates (stale closure issue)
setCount(count + 1);
setCount(count + 1); // both use the SAME stale `count` — only +1 total, not +2!

// ✅ Correct — functional form always gets the latest state
setCount(prev => prev + 1);
setCount(prev => prev + 1); // now correctly +2
```

**Lazy initial state** — for expensive initial computations, pass a function so it only runs once (on mount), not every render:
```jsx
// ❌ runs expensiveCalculation() on EVERY render, even though result is thrown away after first
const [data, setData] = useState(expensiveCalculation());

// ✅ only runs once
const [data, setData] = useState(() => expensiveCalculation());
```

**State with objects/arrays — immutability is mandatory:**
React compares state via reference equality (`Object.is`) to decide whether to re-render. Mutating an object/array in place keeps the same reference, so React won't detect the change.

```jsx
// ❌ WRONG — mutates existing object, React won't re-render
const [user, setUser] = useState({ name: "Saad", age: 21 });
function updateAge() {
  user.age = 22;
  setUser(user); // same reference — React thinks nothing changed
}

// ✅ CORRECT — create a new object
function updateAge() {
  setUser(prev => ({ ...prev, age: 22 }));
}

// Arrays — same principle
setTodos(prev => [...prev, newTodo]);              // add
setTodos(prev => prev.filter(t => t.id !== id));   // remove
setTodos(prev => prev.map(t => t.id === id ? {...t, done: true} : t)); // update one
```

**`useState` vs `useRef` for storing values** — covered in section 8, but preview: use `useState` when the value's change should trigger a re-render/UI update; use `useRef` when it shouldn't.

---

## 7. useEffect In Depth (the one everyone gets wrong)

`useEffect` handles **side effects** — anything that reaches "outside" React's rendering: API calls, subscriptions, timers, manually touching the DOM, logging, localStorage, etc.

```jsx
useEffect(() => {
  // effect logic
  return () => {
    // cleanup (optional)
  };
}, [dependencies]);
```

**The dependency array controls WHEN the effect runs:**

```jsx
useEffect(() => { ... });           // runs after EVERY render (rarely what you want)
useEffect(() => { ... }, []);       // runs ONCE after initial mount only
useEffect(() => { ... }, [a, b]);   // runs on mount + whenever `a` or `b` changes
```

**Full lifecycle mental model:**
```jsx
useEffect(() => {
  console.log("mounted or dependency changed");
  const timer = setInterval(() => console.log("tick"), 1000);

  return () => {
    console.log("cleanup — runs before next effect run, and on unmount");
    clearInterval(timer);
  };
}, [dep]);
```
Order of operations: **mount → effect runs** → (dep changes) → **cleanup runs → effect runs again** → ... → **unmount → cleanup runs one final time**.

**Why cleanup matters — prevents memory leaks & bugs:**
```jsx
// Classic bug: fetching data, component unmounts before fetch resolves,
// then you try to setState on an unmounted component
useEffect(() => {
  let ignore = false;
  fetch(`/api/user/${id}`)
    .then(res => res.json())
    .then(data => {
      if (!ignore) setUser(data); // guard against setting state after unmount
    });
  return () => { ignore = true; };
}, [id]);

// Modern approach with AbortController (you already know this from your speed test tool!)
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/user/${id}`, { signal: controller.signal })
    .then(res => res.json())
    .then(setUser)
    .catch(err => { if (err.name !== "AbortError") console.error(err); });
  return () => controller.abort();
}, [id]);
```

**The #1 beginner mistake — the "exhaustive-deps" trap:**
```jsx
// ❌ Missing dependency — `count` used inside but not listed
useEffect(() => {
  console.log(count);
}, []); // ESLint's react-hooks/exhaustive-deps rule will warn you here

// ✅ Include everything the effect reads from component scope
useEffect(() => {
  console.log(count);
}, [count]);
```
Always install and obey the `eslint-plugin-react-hooks` exhaustive-deps rule — 90% of "why is my effect using stale data" bugs come from ignoring it.

**When NOT to use useEffect (React docs explicitly warn about this — very common beginner over-use):**
```jsx
// ❌ Unnecessary effect for derived state — causes an extra re-render
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(firstName + " " + lastName);
}, [firstName, lastName]);

// ✅ Just calculate it directly during render — no effect needed
const fullName = firstName + " " + lastName;
```
Rule of thumb: if you can calculate something during render from existing props/state, do NOT put it in an effect. `useEffect` is for **synchronizing with something outside React** (server, browser API, third-party widget) — not for computing derived values or responding to events (use event handlers for that).

---

## 8. useRef In Depth

Two main use cases:

**1. Accessing DOM nodes directly:**
```jsx
function TextInput() {
  const inputRef = useRef(null);
  useEffect(() => {
    inputRef.current.focus(); // direct DOM access, like vanilla JS
  }, []);
  return <input ref={inputRef} />;
}
```

**2. Storing a mutable value that does NOT trigger re-render when changed:**
```jsx
function Stopwatch() {
  const [time, setTime] = useState(0);
  const intervalRef = useRef(null); // doesn't need to cause re-renders

  function start() {
    intervalRef.current = setInterval(() => setTime(t => t + 1), 1000);
  }
  function stop() {
    clearInterval(intervalRef.current);
  }
  return <button onClick={start}>{time}s</button>;
}
```

**`useState` vs `useRef` — the interview-favorite comparison:**

| | `useState` | `useRef` |
|---|---|---|
| Triggers re-render on change? | ✅ Yes | ❌ No |
| Value persists across renders? | ✅ Yes | ✅ Yes |
| Access pattern | Read via variable | Read/write via `.current` |
| Use for | Anything shown in UI | DOM refs, timers, previous values, mutable "instance variables" |

---

## 9. Forms & Controlled Inputs

**Controlled component** = React state is the single source of truth for the input's value (you already do this instinctively from vanilla JS event listeners, just inverted).

```jsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    console.log({ email, password });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

**Uncontrolled components** — DOM manages its own state, you read it via `ref` when needed (closer to vanilla JS, useful for simple forms or file inputs which can't be controlled):
```jsx
function UncontrolledForm() {
  const inputRef = useRef();
  function handleSubmit(e) {
    e.preventDefault();
    console.log(inputRef.current.value);
  }
  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="initial" />
    </form>
  );
}
```

**Generic handler for multi-field forms (avoids repetition):**
```jsx
function SignupForm() {
  const [form, setForm] = useState({ name: "", email: "", age: "" });

  function handleChange(e) {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value })); // computed property name
  }

  return (
    <form>
      <input name="name" value={form.name} onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
      <input name="age" value={form.age} onChange={handleChange} />
    </form>
  );
}
```

> 💡 For real production forms with validation, use **React Hook Form** (covered in Part 5) — manually managing validation state for large forms gets messy fast.

---

# PART 3 — INTERMEDIATE

## 10. Component Composition Patterns

**Composition over configuration** — React's philosophy for building flexible, reusable components. Instead of a component taking 15 boolean props to configure every possible variant, you compose components together using `children` and slots.

**Pattern 1 — `children` for layout wrapping (you'll use this constantly):**
```jsx
function Modal({ children, onClose }) {
  return (
    <div className="modal-overlay">
      <div className="modal-content">
        <button onClick={onClose}>×</button>
        {children}
      </div>
    </div>
  );
}

// Usage — Modal doesn't need to know what's inside it
<Modal onClose={closeModal}>
  <h2>Confirm Delete</h2>
  <p>Are you sure?</p>
</Modal>
```

**Pattern 2 — Named "slot" props (multiple children areas):**
```jsx
function PageLayout({ header, sidebar, children }) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<PageLayout header={<Navbar />} sidebar={<Sidebar />}>
  <ArticleContent />
</PageLayout>
```

**Pattern 3 — Compound Components** (used heavily in component libraries like Radix, Headless UI):
Components that share implicit state via Context, letting the consumer compose the structure freely.
```jsx
// Simplified example
const TabsContext = createContext();

function Tabs({ children, defaultTab }) {
  const [active, setActive] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ active, setActive }}>
      {children}
    </TabsContext.Provider>
  );
}
Tabs.List = function TabsList({ children }) {
  return <div className="tabs-list">{children}</div>;
};
Tabs.Tab = function Tab({ id, children }) {
  const { active, setActive } = useContext(TabsContext);
  return (
    <button className={active === id ? "active" : ""} onClick={() => setActive(id)}>
      {children}
    </button>
  );
};

// Usage — reads like HTML, very flexible
<Tabs defaultTab="profile">
  <Tabs.List>
    <Tabs.Tab id="profile">Profile</Tabs.Tab>
    <Tabs.Tab id="settings">Settings</Tabs.Tab>
  </Tabs.List>
</Tabs>
```

**Pattern 4 — Render Props** (older pattern, largely replaced by hooks, but you'll still see it in some libraries):
```jsx
function MouseTracker({ render }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {render(pos)}
    </div>
  );
}
<MouseTracker render={(pos) => <p>{pos.x}, {pos.y}</p>} />
```

**Lifting State Up** — when two sibling components need to share/sync state, move that state to their closest common parent, and pass it down via props:
```jsx
function Parent() {
  const [selectedId, setSelectedId] = useState(null); // lifted here
  return (
    <>
      <List onSelect={setSelectedId} />
      <Details id={selectedId} />
    </>
  );
}
```

---

## 11. Context API

Solves **prop drilling** — passing data through many intermediate components that don't need it, just to reach a deeply nested child.

```jsx
// 1. Create the context
const ThemeContext = createContext(null); // default value (used if no Provider found)

// 2. Provide it at some ancestor level
function App() {
  const [theme, setTheme] = useState("dark");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Dashboard />
    </ThemeContext.Provider>
  );
}

// 3. Consume it anywhere below, no matter how deeply nested
function ThemeToggleButton() {
  const { theme, setTheme } = useContext(ThemeContext);
  return (
    <button onClick={() => setTheme(theme === "dark" ? "light" : "dark")}>
      Current: {theme}
    </button>
  );
}
```

**Common professional pattern — custom hook + provider component wrapping context, for cleaner imports and error safety:**
```jsx
const ThemeContext = createContext(undefined);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("dark");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (context === undefined) {
    throw new Error("useTheme must be used within a ThemeProvider");
  }
  return context;
}

// Usage elsewhere — clean, safe, no need to import ThemeContext directly
const { theme, setTheme } = useTheme();
```

**⚠️ Performance caveat (important, commonly asked in interviews):**
Every component consuming a Context re-renders whenever the Provider's `value` changes — **even if that component only cares about part of the value.** Context is not optimized for high-frequency updates (e.g., mouse position, every keystroke of a big form). For that, use a dedicated state manager (Part 5) or split contexts by concern.

```jsx
// ❌ Creates a NEW object every render, causing all consumers to re-render even if theme didn't change
<ThemeContext.Provider value={{ theme, setTheme, user, cart, notifications }}>

// ✅ Split into separate contexts per concern, and memoize the value
const value = useMemo(() => ({ theme, setTheme }), [theme]);
<ThemeContext.Provider value={value}>
```

**When to use Context vs a state library:**
- Context: theme, auth/current user, locale/language, low-frequency global settings.
- Redux/Zustand: complex, frequently-updating, cross-cutting app state (cart, real-time data, large app-wide state with many actions).

---

## 12. useReducer

An alternative to `useState` for **complex state logic** — especially when the next state depends on multiple sub-values, or updates follow well-defined "actions" (similar to Redux's pattern, and it's the actual inspiration for it).

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "decrement":
      return { count: state.count - 1 };
    case "reset":
      return { count: 0 };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return (
    <>
      <p>{state.count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "decrement" })}>-</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </>
  );
}
```

**When to reach for `useReducer` over `useState`:**
- State is a complex object with many sub-fields that update together.
- The next state depends heavily on the previous state in non-trivial ways.
- Many event handlers modify the same state in different, well-defined ways (easier to read as a list of "actions" than scattered `setX` calls).
- You want to test state transition logic independently of components (reducer is a pure function — trivial to unit test).

Real-world example — form with validation state:
```jsx
function formReducer(state, action) {
  switch (action.type) {
    case "SET_FIELD":
      return { ...state, values: { ...state.values, [action.field]: action.value } };
    case "SET_ERROR":
      return { ...state, errors: { ...state.errors, [action.field]: action.error } };
    case "SUBMIT_START":
      return { ...state, isSubmitting: true };
    case "SUBMIT_SUCCESS":
      return { ...state, isSubmitting: false, isSuccess: true };
    default:
      return state;
  }
}
```

---

## 13. Custom Hooks

A custom hook is just a JS function whose name starts with `use` and that calls other hooks inside it. This is React's mechanism for **extracting and reusing stateful logic** between components (something that was awkward before hooks existed).

```jsx
// Custom hook: reusable fetch logic
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    fetch(url, { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error("Network error");
        return res.json();
      })
      .then(data => { setData(data); setLoading(false); })
      .catch(err => {
        if (err.name !== "AbortError") { setError(err); setLoading(false); }
      });
    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

// Usage — dead simple, logic fully reused across any component
function UserProfile({ id }) {
  const { data: user, loading, error } = useFetch(`/api/users/${id}`);
  if (loading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return <div>{user.name}</div>;
}
```

**Other extremely common custom hooks you'll write or use:**
```jsx
// useLocalStorage — you've literally already built this logic for Just-Play
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// useDebounce — for search inputs (you used this exact pattern in MARQUEE)
function useDebounce(value, delay) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

// useWindowSize — common UI responsiveness hook
function useWindowSize() {
  const [size, setSize] = useState({ width: window.innerWidth, height: window.innerHeight });
  useEffect(() => {
    function handleResize() {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    }
    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);
  return size;
}
```

**Rule:** if you find yourself copy-pasting the same `useState` + `useEffect` combo across 2+ components, extract it into a custom hook.

---

# PART 4 — PERFORMANCE

## 14. Re-renders: How React Actually Decides

**A component re-renders when:**
1. Its own state changes (`useState`/`useReducer` setter called).
2. Its parent re-renders (by default, **all children re-render when a parent re-renders**, regardless of whether their props changed).
3. A Context value it consumes changes.

This "parent re-renders → all children re-render" default is the #1 source of unnecessary re-renders in unoptimized React apps, and the reason `React.memo`, `useMemo`, `useCallback` exist.

**Important nuance:** a re-render does NOT necessarily mean a DOM update. React re-runs your component function (cheap-ish), diffs the resulting Virtual DOM against the previous one, and only touches the real DOM if something actually changed. So "wasted renders" are a performance concern, not a correctness one — but at scale (large lists, complex trees, frequent updates) they add up and cause jank.

---

## 15. useMemo & useCallback

Both exist to **skip expensive recalculation** across re-renders by memoizing (caching) a value/function, as long as its dependencies haven't changed.

**`useMemo`** — memoizes a computed **value**:
```jsx
function ProductList({ products, searchTerm }) {
  // Without useMemo, this expensive filter/sort runs on EVERY render,
  // even if `searchTerm` didn't change but some unrelated state did
  const filtered = useMemo(() => {
    return products
      .filter(p => p.name.includes(searchTerm))
      .sort((a, b) => a.price - b.price);
  }, [products, searchTerm]);

  return <ul>{filtered.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

**`useCallback`** — memoizes a **function reference** (functions are recreated on every render by default, which is a problem when passed as props to memoized children, or as dependencies to other hooks):
```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // Without useCallback, handleClick is a NEW function every render,
  // which breaks React.memo on Child (see below) — Child re-renders anyway
  const handleClick = useCallback(() => {
    console.log("clicked");
  }, []); // no dependencies — same function reference forever

  return <Child onClick={handleClick} />;
}

const Child = React.memo(function Child({ onClick }) {
  console.log("Child rendered");
  return <button onClick={onClick}>Click</button>;
});
```

**⚠️ Don't overuse these — they have a cost too (memory + comparison overhead).** The React team's own guidance: only reach for `useMemo`/`useCallback` when you've measured an actual performance problem (via React DevTools Profiler), OR when:
- Passing a callback/value to a `React.memo`-wrapped child, to preserve the memoization benefit.
- The computation is genuinely expensive (heavy loops, large array operations, complex calculations).
- The value is a dependency of another hook (`useEffect`, another `useMemo`) and referential stability matters to avoid infinite loops or unnecessary effect re-runs.

```jsx
// ❌ Overkill — wrapping trivial computations
const doubled = useMemo(() => count * 2, [count]); // not worth it, addition is nearly free

// ✅ Worth it — genuinely expensive
const sorted = useMemo(() => hugeArray.sort(complexComparator), [hugeArray]);
```

---

## 16. React.memo

Wraps a component so it **skips re-rendering if its props haven't changed** (shallow comparison by default).

```jsx
const ProductCard = React.memo(function ProductCard({ product }) {
  console.log(`Rendering ${product.name}`);
  return <div>{product.name} - ${product.price}</div>;
});
```

- Only helps if the component actually receives the **same prop values** across parent re-renders — which requires the props themselves to be memoized (primitives are compared by value automatically; objects/arrays/functions need `useMemo`/`useCallback` upstream, or they'll be "new" every render and defeat the memo).
- Custom comparison function (rare, use sparingly):
```jsx
const MyComponent = React.memo(Component, (prevProps, nextProps) => {
  return prevProps.id === nextProps.id; // return true to SKIP re-render
});
```

**When it's worth it:** components that render often, are expensive to render (large lists, complex charts/visuals), or are deep in a tree with frequently-updating siblings/parents. Don't wrap everything in `React.memo` by default — it adds a comparison cost on every render too.

---

## 17. Code Splitting & Lazy Loading

Ship less JS upfront — split your bundle so users only download the code for the route/feature they're actually using.

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));
const Settings = lazy(() => import("./Settings"));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```
`lazy()` + dynamic `import()` tells the bundler (Vite/Webpack) to split that component into its own chunk, only fetched when needed. `Suspense` shows a fallback UI while the chunk loads.

**Other performance techniques worth knowing (brief, since they're more "awareness" than deep-dive):**
- **Virtualization** for huge lists (render only visible rows) — libraries: `react-window`, `@tanstack/react-virtual`.
- **Debouncing/throttling** expensive handlers (search inputs, resize/scroll listeners) — you already do this well.
- **Avoid inline object/array/function literals as props** when passing to memoized children (`<Child style={{color: 'red'}} />` creates a new object every render).
- **Key prop resets** — changing a component's `key` forces React to unmount + remount it fresh (useful trick for resetting internal state).

---

# PART 5 — ECOSYSTEM (What's Actually Used in Production Today)

React itself is intentionally minimal — routing, data fetching, and global state are NOT built in. These are the libraries the industry has standardized on.

## 18. React Router (v6/v7)

The standard for client-side routing in React SPAs. (v7 merged with the Remix team's work and now also powers full-stack "framework mode" — but you'll mostly use the same core APIs either way.)

```jsx
import { createBrowserRouter, RouterProvider, Link, useNavigate, useParams } from "react-router-dom";

const router = createBrowserRouter([
  { path: "/", element: <Home /> },
  { path: "/products", element: <Products /> },
  { path: "/products/:id", element: <ProductDetail /> },
  {
    path: "/dashboard",
    element: <DashboardLayout />, // parent layout
    children: [
      { path: "overview", element: <Overview /> },  // renders inside <Outlet />
      { path: "settings", element: <Settings /> },
    ],
  },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

**Core hooks/components you'll use constantly:**
```jsx
// Navigation link (doesn't trigger full page reload, unlike <a>)
<Link to="/products">Products</Link>

// Programmatic navigation
const navigate = useNavigate();
navigate("/dashboard");
navigate(-1); // go back

// Reading URL params (e.g., /products/:id)
const { id } = useParams();

// Reading query strings (?search=shoes)
const [searchParams, setSearchParams] = useSearchParams();
const search = searchParams.get("search");

// Nested layouts — parent renders children via <Outlet />
function DashboardLayout() {
  return (
    <div>
      <Sidebar />
      <Outlet /> {/* matched child route renders here */}
    </div>
  );
}
```

**Data loading (v6.4+ / v7 "loader" pattern)** — fetch data BEFORE the route renders, avoiding loading spinners inside components:
```jsx
{
  path: "/products/:id",
  element: <ProductDetail />,
  loader: async ({ params }) => {
    const res = await fetch(`/api/products/${params.id}`);
    return res.json();
  },
}

function ProductDetail() {
  const product = useLoaderData(); // data already available, no useEffect needed
  return <h1>{product.name}</h1>;
}
```

---

## 19. Data Fetching: TanStack Query (React Query)

The industry-standard library for server-state management — handles caching, background refetching, deduplication, retries, and loading/error states, which `useEffect` + `fetch` does NOT give you for free.

**Why not just `useEffect`?** Manual fetching in `useEffect` re-fetches on every mount even if data hasn't changed, has no caching between components, no automatic retry/refetch-on-reconnect, and requires manually managing loading/error state every single time.

```jsx
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

// Fetching (GET)
function UserProfile({ userId }) {
  const { data, isLoading, isError, error } = useQuery({
    queryKey: ["user", userId],       // cache key — auto refetches if userId changes
    queryFn: () => fetch(`/api/users/${userId}`).then(res => res.json()),
    staleTime: 5 * 60 * 1000,         // data considered "fresh" for 5 min, no refetch
  });

  if (isLoading) return <Spinner />;
  if (isError) return <p>{error.message}</p>;
  return <div>{data.name}</div>;
}

// Mutating (POST/PUT/DELETE)
function AddTodo() {
  const queryClient = useQueryClient();
  const mutation = useMutation({
    mutationFn: (newTodo) =>
      fetch("/api/todos", { method: "POST", body: JSON.stringify(newTodo) }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["todos"] }); // refetch todos list
    },
  });

  return <button onClick={() => mutation.mutate({ text: "New task" })}>Add</button>;
}
```
**What it gives you for free:** automatic caching + deduplication (2 components requesting the same `queryKey` share one request), background refetch on window focus/reconnect, retry on failure, pagination/infinite scroll helpers (`useInfiniteQuery`), and optimistic updates.

---

## 20. State Management: Redux Toolkit vs Zustand vs Context

| | Context API | Zustand | Redux Toolkit |
|---|---|---|---|
| Boilerplate | Low | Very low | Moderate |
| Best for | Low-frequency global state (theme, auth) | Small-to-mid apps, simple global state | Large apps, complex state logic, strict patterns, devtools/time-travel debugging |
| Re-render optimization | Poor (whole subtree re-renders) | Good (selector-based, only re-renders what's used) | Good (selector-based via `useSelector`) |
| Learning curve | Low | Low | Moderate-High |
| DevTools | Limited | Basic | Excellent (Redux DevTools — time-travel debugging) |

**Zustand** (currently the most popular lightweight choice for new projects):
```jsx
import { create } from "zustand";

const useCartStore = create((set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
  removeItem: (id) => set((state) => ({
    items: state.items.filter((i) => i.id !== id)
  })),
  clear: () => set({ items: [] }),
}));

// Usage — no Provider needed, just import the hook anywhere
function Cart() {
  const items = useCartStore((state) => state.items); // selector — only re-renders if `items` changes
  const removeItem = useCartStore((state) => state.removeItem);
  return items.map(item => <div key={item.id}>{item.name}</div>);
}
```

**Redux Toolkit (RTK)** — modern, official way to write Redux (old "classic Redux" with hand-written action types/reducers is considered legacy now):
```jsx
import { createSlice, configureStore } from "@reduxjs/toolkit";

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [] },
  reducers: {
    addItem: (state, action) => {
      state.items.push(action.payload); // RTK uses Immer internally — "mutating" syntax is safe here!
    },
    removeItem: (state, action) => {
      state.items = state.items.filter(i => i.id !== action.payload);
    },
  },
});

export const { addItem, removeItem } = cartSlice.actions;
export const store = configureStore({ reducer: { cart: cartSlice.reducer } });

// Usage
import { useSelector, useDispatch } from "react-redux";
const items = useSelector((state) => state.cart.items);
const dispatch = useDispatch();
dispatch(addItem({ id: 1, name: "Shoes" }));
```

**Practical guidance for you:** for personal/client projects like Just-Play, Context or Zustand is plenty. Reach for Redux Toolkit only when the app is genuinely large, has complex cross-cutting state, or the team/job specifically uses it (still very common in enterprise React jobs — worth knowing for interviews).

---

## 21. TypeScript + React

Virtually all professional React codebases in 2026 use TypeScript. Core patterns:

```tsx
// Typing props
interface CardProps {
  title: string;
  count?: number;              // optional prop
  onDelete: (id: string) => void;  // function prop with typed args
  children: React.ReactNode;   // proper type for children
}

function Card({ title, count = 0, onDelete, children }: CardProps) {
  return <div>{title} ({count}) {children}</div>;
}

// Typing useState
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<Todo[]>([]);

// Typing event handlers
function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  console.log(e.target.value);
}
function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
  e.preventDefault();
}

// Typing useRef
const inputRef = useRef<HTMLInputElement>(null);

// Typing custom hooks
function useFetch<T>(url: string): { data: T | null; loading: boolean } {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  // ...
  return { data, loading };
}
```
Given your JS depth already, TypeScript for React is mostly "add types to what you already know" — the biggest new concepts are generics (`useFetch<User>`) and properly typing event objects.

---

# PART 6 — MODERN REACT (2024–2026 era)

This is the stuff that's genuinely new and actively reshaping how production React is written — good to at least understand conceptually even before you use it daily.

## 22. Server Components (RSC)

**React Server Components** run **only on the server**, never ship their JS to the browser, and can directly access backend resources (databases, filesystem, secrets) without an API layer. This is the architecture behind Next.js's App Router.

```jsx
// Server Component (default in Next.js App Router — no directive needed)
async function ProductList() {
  const products = await db.query("SELECT * FROM products"); // direct DB access!
  return (
    <ul>
      {products.map(p => <li key={p.id}>{p.name}</li>)}
    </ul>
  );
}
```

**Client Components** (interactive, use hooks/state/browser APIs) are explicitly opted into with `"use client"`:
```jsx
"use client";
function LikeButton() {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>{liked ? "❤️" : "🤍"}</button>;
}
```

**Key mental model:** Server Components render to a special format on the server and stream to the client — they reduce bundle size (no JS shipped for them) and let you fetch data without `useEffect`/loading spinners. Client Components are for anything interactive (state, effects, event handlers, browser-only APIs). You compose them together — Server Components can render Client Components (not vice versa, generally).

> This is a Next.js/framework-level feature, not something you get in plain Vite + React SPA — worth knowing conceptually since most new React jobs/projects in 2026 use Next.js.

---

## 23. Suspense & Concurrent Features

`Suspense` lets components "wait" for something (data, code chunk) before rendering, showing a fallback UI meanwhile — a unified mechanism for loading states.

```jsx
<Suspense fallback={<Spinner />}>
  <ProfileData userId={id} /> {/* can "suspend" while fetching */}
</Suspense>
```

Originally just for `lazy()` code-splitting, now extended to data fetching too (paired with libraries like TanStack Query's `useSuspenseQuery`, or frameworks like Next.js):
```jsx
function Profile({ userId }) {
  const { data } = useSuspenseQuery({
    queryKey: ["user", userId],
    queryFn: () => fetchUser(userId),
  }); // no isLoading check needed — Suspense handles it via the fallback above
  return <div>{data.name}</div>;
}
```

**Concurrent rendering (brief conceptual note):** React 18+ can interrupt/pause rendering to keep the UI responsive during large updates. Related hooks:
```jsx
// useTransition — mark an update as "non-urgent" so it doesn't block urgent updates (like typing)
const [isPending, startTransition] = useTransition();
function handleChange(e) {
  setQuery(e.target.value);          // urgent — updates input immediately
  startTransition(() => {
    setResults(filterHugeList(e.target.value)); // non-urgent — can be interrupted
  });
}

// useDeferredValue — defer re-rendering an expensive part of the UI until other updates settle
const deferredQuery = useDeferredValue(query);
```

---

## 24. The `use()` Hook (React 19)

A new primitive that lets you read the value of a **Promise** or **Context** directly during render — and unlike other hooks, it CAN be called conditionally/in loops.

```jsx
import { use } from "react";

function Comments({ commentsPromise }) {
  // Suspends the component until the promise resolves (works with Suspense boundary above it)
  const comments = use(commentsPromise);
  return comments.map(c => <p key={c.id}>{c.text}</p>);
}

// Also works for Context (alternative to useContext, but conditional-safe)
function Component({ condition }) {
  if (condition) {
    const theme = use(ThemeContext); // ✅ allowed — unlike useContext
    // ...
  }
}
```

---

## 25. React 19: Actions, `useActionState`, `useOptimistic`

React 19 introduced first-class support for handling async form submissions/mutations cleanly, reducing boilerplate around pending/error states.

**`useActionState`** — manages state for an async action (typically a form submission), including pending and error states automatically:
```jsx
import { useActionState } from "react";

async function updateName(prevState, formData) {
  const name = formData.get("name");
  if (!name) return { error: "Name required" };
  await saveNameToServer(name);
  return { success: true };
}

function ProfileForm() {
  const [state, formAction, isPending] = useActionState(updateName, { error: null });
  return (
    <form action={formAction}>
      <input name="name" />
      <button disabled={isPending}>{isPending ? "Saving..." : "Save"}</button>
      {state.error && <p>{state.error}</p>}
    </form>
  );
}
```

**`useOptimistic`** — instantly show an expected UI update while an async action is still in flight, then reconcile with the real result:
```jsx
function TodoItem({ todo, onToggle }) {
  const [optimisticDone, setOptimisticDone] = useOptimistic(todo.done);

  async function handleToggle() {
    setOptimisticDone(!optimisticDone); // UI updates INSTANTLY
    await onToggle(todo.id);            // real request happens in background
  }

  return (
    <label>
      <input type="checkbox" checked={optimisticDone} onChange={handleToggle} />
      {todo.text}
    </label>
  );
}
```

**`forwardRef` is no longer needed in React 19** — `ref` can now be passed as a regular prop to function components directly.

---

## 26. Testing Basics (React Testing Library)

The standard testing approach — tests components the way a **user actually interacts with them** (clicking, typing, reading text) rather than testing internal implementation details.

```jsx
import { render, screen, fireEvent } from "@testing-library/react";
import { describe, it, expect } from "vitest"; // or Jest
import Counter from "./Counter";

describe("Counter", () => {
  it("increments count when button is clicked", () => {
    render(<Counter />);

    const button = screen.getByRole("button", { name: /increment/i });
    fireEvent.click(button);

    expect(screen.getByText("Count: 1")).toBeInTheDocument();
  });
});
```
**Core queries:** `getByRole`, `getByText`, `getByLabelText`, `getByPlaceholderText` — prioritized in this order because they mirror how real users/assistive tech find elements (accessibility-first). Avoid `getByTestId` unless nothing else works.

Guiding philosophy (their own tagline): *"The more your tests resemble the way your software is used, the more confidence they can give you."*

---

# 🗺️ Suggested Learning Order (Roadmap)

Given you're already strong in vanilla JS (DOM, closures, `this`, async, Fetch API), here's the realistic path:

1. **Week 1 — Foundations:** Parts 1–2 (JSX, components, props, all hooks in Part 2). Build 3–4 small projects (counter, todo list, a form) using only `useState`/`useEffect`.
2. **Week 2 — Intermediate:** Part 3 (composition, Context, `useReducer`, custom hooks). Refactor an earlier project to extract custom hooks.
3. **Week 3 — Real App:** Part 5 sections 18–19 (React Router + TanStack Query). Build something with multiple pages and real API data — this is where React "clicks" for most people.
4. **Week 4 — Performance + TS:** Part 4 (only after you've built something slow enough to profile) + Part 5 section 21 (TypeScript).
5. **Ongoing — Modern React:** Part 6 concepts, ideally learned through a Next.js project once you're comfortable with core React (Server Components genuinely require solid fundamentals first, or they're confusing).

Given your project style (vanilla, no-build-step tools like Just-Play and the speed test), I'd suggest your first React project be a **rebuild of Just-Play in React** — you already know the exact feature set (queue dedup, localStorage persistence, timers), so you can focus 100% on learning React patterns instead of also designing features from scratch.<br>
Note:
This Markdown file on React is made by<i>Muhammad Saad Abdullah</i>.This files purpose is target to the newly to understand react.
 


