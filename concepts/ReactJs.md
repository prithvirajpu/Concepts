# ⚛️ React Developer Reference

A comprehensive guide to React concepts, hooks, and patterns for developers.

---

## What is React?

**React** is a declarative, component-based JavaScript library for building user interfaces.

- Applications are built from small, reusable pieces of UI called **components**.
- React uses a **Virtual DOM** to efficiently calculate and apply only the necessary updates to the real browser DOM.

---

## Why use React?

- Component-based architecture makes code reusable and maintainable
- Declarative UI makes state changes predictable and easier to debug
- Fast updates powered by the Virtual DOM reconciliation process
- Massive ecosystem of libraries, tools, and community support
- Unidirectional data flow keeps state changes easy to trace
- Cross-platform capability (React DOM for web, React Native for mobile)
- Strong industry adoption and long-term career demand

---

## Key Features

- JSX (JavaScript XML) for writing HTML-like syntax inside JavaScript
- Hooks for managing state, side effects, and performance inside functional components
- Virtual DOM diffing for fast, targeted UI updates
- Props and Context API for passing data across the component tree
- Client-side routing via libraries like React Router
- Server-side rendering (SSR) and static generation via frameworks like Next.js
- Strict Mode for catching potential bugs and unsafe patterns during development

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Component** | Reusable, self-contained JavaScript function that returns UI (e.g., `Navbar`, `Button`) |
| **JSX** | Syntax extension allowing HTML-like markup inside JavaScript files |
| **Props** | Read-only inputs passed from a parent component to a child component |
| **State** | Internal, mutable data managed by a component that triggers a re-render when updated |
| **Virtual DOM** | Lightweight in-memory copy of the real DOM used to minimize expensive browser updates |
| **Re-render** | Process where React re-executes a component function after state or prop changes |
| **Key Prop** | Unique identifier required on list items so React can track additions, edits, and removals |

---

## React Rendering Lifecycle

1. **Trigger** — Initial app mount or a state/prop update occurs
2. **Render Phase** — React calls your component functions to calculate what the UI should look like
3. **Reconciliation (Diffing)** — React compares the new Virtual DOM tree with the previous one
4. **Commit Phase** — React applies only the exact changes to the real browser DOM

Data flows **downward** (parent to child via props), while events flow **upward** (child to parent via callback functions).

---

## Where is React Used?

- Single Page Applications (SPAs)
- Interactive dashboards and admin panels
- E-commerce storefronts and web apps
- SaaS products and internal business tools
- Social media feeds and real-time collaboration apps
- Mobile apps (via React Native)

---

## Real-World Applications

- Full-stack web apps (React + Node.js/Express + PostgreSQL)
- Admin dashboards with charts, filters, and live data
- E-commerce carts and multi-step checkout flows
- Portfolio websites and interactive blogs
- Real-time task management tools (Trello/Notion clones)

---

## 📋 React Reference

### 🔧 Essential Hooks

| Hook / API | Description |
|------------|-------------|
| `useState(\<initialValue\>)` | Declare and update local component state |
| `useEffect(\<fn\>, [\<deps\>])` | Run side effects (API calls, timers, event listeners) after render |
| `useRef(\<initialValue\>)` | Hold a mutable value across renders without re-rendering, or reference a DOM element |
| `useContext(\<Context\>)` | Read values directly from a React Context without prop drilling |

---

### ⚡ Performance & Memoization Hooks

| Hook / API | Description |
|------------|-------------|
| `useMemo(\<fn\>, [\<deps\>])` | Cache the **result** of an expensive calculation between renders |
| `useCallback(\<fn\>, [\<deps\>])` | Cache a **function reference** between renders so child props stay stable |
| `React.memo(\<Component\>)` | Skip re-rendering a child component if its props have not changed |

---

### 🧭 React Router (v6+) Reference

| Component / Hook | Description |
|------------------|-------------|
| `\<BrowserRouter\>` | Wraps the app to enable client-side URL routing |
| `\<Routes\>` | Container that matches the current URL to the best `\<Route\>` |
| `\<Route path="\<url\>" element={\<Component/\>} /\>` | Maps a URL path to a specific component |
| `\<Route index element={\<Component/\>} /\>` | Default child route rendered at the parent's exact path |
| `\<Outlet /\>` | Placeholder inside a parent layout where nested child routes render |
| `\<Link to="\<path\>"\>` | Navigate between routes without full page reloads |
| `useNavigate()` | Programmatically redirect users in code (e.g., after form submit) |
| `useParams()` | Read dynamic URL parameters (e.g., `/users/:id`) |

---

### 🎨 Common UI & Data Patterns

| Pattern | Description |
|---------|-------------|
| **Conditional Rendering** | Show UI based on state (`isLoggedIn ? <Dashboard/> : <Login/>` or `isOpen && <Modal/>`) |
| **List Rendering** | Transform arrays into elements using `.map()` with a unique `key` prop |
| **Controlled Inputs** | Bind form `<input>` value and `onChange` directly to React state |
| **Functional State Updates** | Update state based on previous state safely (`setCount(prev => prev + 1)`) |
| **Lifting State Up** | Move shared state to the closest common parent component |

---

### 🛠️ State Management & Ecosystem

| Tool / Concept | Description |
|----------------|-------------|
| **Context API** | Built-in solution for sharing global data (themes, auth) without prop drilling |
| **Redux Toolkit** | Predictable global state container for large, complex applications |
| **Zustand** | Lightweight, minimal boilerplate global state management library |
| **TanStack Query** | Server-state library for caching, fetching, and syncing async API data |
| **Custom Hooks** | Reusable functions starting with `use` that encapsulate stateful logic |

---

### ⚛️ React Project CLI Commands

Common commands for your React projects (Vite & npm):

| Command | Description |
|---------|-------------|
| `npm create vite@latest \<app_name\> -- --template react` | Scaffold a new React project with Vite |
| `npm install` | Install all project dependencies from `package.json` |
| `npm run dev` | Start local development server with Hot Module Replacement |
| `npm run build` | Bundle and optimize the app for production into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm install react-router-dom` | Install client-side routing library |
| `npm install @reduxjs/toolkit react-redux` | Install Redux Toolkit for global state |
| `npm install lucide-react` | Install clean icon library for React components |

---

## 🚀 Quick Start for a React App

```bash
# 1. Create a new React project
npm create vite@latest my-react-app -- --template react

# 2. Navigate and install dependencies
cd my-react-app
npm install
npm install react-router-dom

# 3. Start the development server (runs at http://localhost:5173)
npm run dev