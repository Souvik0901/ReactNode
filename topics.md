# React JS / JavaScript / TypeScript / Node.js — Interview Prep (2 Years Experience)
### Target: Infosys Technical Round

This is organized topic-wise. For each topic, focus on **concept + code example + "why/when"** — Infosys interviewers at this level often ask you to explain trade-offs, not just definitions.

---

## 1. JavaScript Core

**Fundamentals**
- `var` vs `let` vs `const` — scoping, hoisting, TDZ (temporal dead zone)
- Hoisting — how function declarations vs function expressions behave
- Closures — explain with an example (counter function); why are they useful?
- `this` keyword — behavior in regular functions, arrow functions, object methods, event handlers
- Event loop, call stack, microtask queue vs macrotask queue — order of `setTimeout`, `Promise.then`, `process.nextTick`
- Difference between `==` and `===`, type coercion rules
- Primitive vs reference types — how objects/arrays are passed (by reference) vs primitives (by value)

**Functions & OOP**
- Arrow functions vs regular functions — differences beyond syntax (`this`, `arguments`, can't be constructors)
- `call`, `apply`, `bind` — differences and use cases
- Prototypal inheritance — `prototype`, `__proto__`, `Object.create`
- ES6 classes — `class`, `extends`, `super`, static methods
- Higher-order functions — `map`, `filter`, `reduce` (be ready to write these from scratch)
- Currying and function composition — simple example
- IIFE (Immediately Invoked Function Expression) — why used

**Async JavaScript**
- Callbacks vs Promises vs async/await — evolution and why async/await is preferred
- Promise methods: `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any` — differences
- Error handling in async/await (`try/catch`) vs `.catch()`
- Debouncing vs throttling — implement both, real use cases (search box, scroll listener)

**ES6+ Features**
- Destructuring (array/object), spread vs rest operator
- Template literals
- Default parameters
- Optional chaining (`?.`) and nullish coalescing (`??`)
- `Map`/`Set` vs plain objects/arrays
- Generators and iterators (basic understanding)
- Modules — `import`/`export`, named vs default exports

**Memory & Performance**
- Memory leaks in JS — common causes (detached DOM nodes, unremoved event listeners, closures holding references)
- Garbage collection — basic idea (mark-and-sweep)

---

## 2. TypeScript

- Why TypeScript over JavaScript — benefits in large codebases
- Basic types: `string`, `number`, `boolean`, `any`, `unknown`, `never`, `void`
- `interface` vs `type` — when to use which, key differences
- Union types (`|`) and intersection types (`&`)
- Generics — write a generic function (e.g., generic `identity<T>` or a generic API response type)
- Enums — numeric vs string enums
- Type assertion (`as`) vs type casting
- Optional properties (`?`) and readonly properties
- Utility types: `Partial`, `Pick`, `Omit`, `Required`, `Record` — know what each does
- `strict` mode in `tsconfig.json` — what it enables
- Type narrowing — `typeof`, `instanceof`, custom type guards
- Difference between `interface extends` and `type` with intersection
- How TypeScript integrates with React (typing props, state, event handlers, `useRef`)

---

## 3. React JS

**Core Concepts**
- Virtual DOM — how it works, reconciliation algorithm, diffing
- JSX — what it compiles to (`React.createElement`)
- Functional components vs class components — why functional + hooks is now standard
- Props vs State — key differences
- Controlled vs uncontrolled components (forms)
- Keys in lists — why needed, what happens if you use `index` as key (pitfalls)
- Conditional rendering patterns

**Hooks (very important for 2 YOE)**
- `useState` — functional updates (`setState(prev => ...)`) and why they matter
- `useEffect` — dependency array behavior, cleanup function, common mistakes (missing deps, infinite loops)
- `useEffect` vs `useLayoutEffect`
- `useContext` — avoiding prop drilling, when Context causes re-render issues
- `useMemo` vs `useCallback` — differences and when each is actually needed (avoid over-using)
- `useRef` — for DOM access vs storing mutable values without re-render
- `useReducer` — when to prefer over `useState` (complex state logic)
- Custom hooks — write one (e.g., `useFetch`, `useDebounce`, `useLocalStorage`)
- Rules of Hooks — why hooks can't be called conditionally/in loops

**Component Design & Performance**
- `React.memo` — how it prevents re-renders, shallow comparison
- Lifting state up
- Component composition vs inheritance
- Lazy loading — `React.lazy` + `Suspense`
- Error boundaries — how to implement (`componentDidCatch`, `getDerivedStateFromError`)
- Re-render triggers — what causes a component to re-render
- Reconciliation and `key` prop deep dive
- Portals — `ReactDOM.createPortal`, use case (modals)

**State Management**
- Context API — pros/cons vs Redux
- Redux — actions, reducers, store, `dispatch` (if used, be ready to explain flow)
- Redux Toolkit — `createSlice`, `createAsyncThunk` (commonly asked now)
- When to use local state vs global state

**Routing & Forms**
- React Router — `Route`, `useNavigate`, `useParams`, nested routes, protected routes
- Form handling — controlled inputs, form libraries (Formik/React Hook Form) if used
- Basic validation approaches

**Lifecycle (if class components come up)**
- `componentDidMount`, `componentDidUpdate`, `componentWillUnmount` — mapping to hooks equivalents

---

## 4. Node.js

**Core Concepts**
- Node.js architecture — single-threaded event loop, libuv, non-blocking I/O
- Event loop phases — timers, pending callbacks, poll, check, close callbacks
- `process.nextTick` vs `setImmediate` vs `setTimeout`
- CommonJS (`require`/`module.exports`) vs ES Modules (`import`/`export`) in Node
- Synchronous vs asynchronous file operations (`fs.readFileSync` vs `fs.readFile`)
- Streams — readable, writable, duplex, transform; why streams are memory-efficient (e.g., reading large files)
- Buffers — what they are and why needed
- Child processes / clustering — basic idea of scaling Node (multi-core usage)
- Event Emitter — how it works, write a simple example

**Express.js (commonly used with Node)**
- Middleware — what it is, `next()`, order of execution
- Error-handling middleware
- Routing basics, route parameters vs query parameters
- REST API design — proper use of GET/POST/PUT/PATCH/DELETE, status codes
- Request/response lifecycle
- CORS — what it is and how to handle it
- Authentication basics — JWT flow (token generation, verification, refresh tokens), sessions vs tokens

**Database Integration (if used)**
- Basic CRUD with MongoDB (Mongoose) or SQL (Sequelize/pg) — whichever you've used
- Connection pooling — why it matters
- Async DB calls — handling errors properly

**APIs & Architecture**
- REST vs GraphQL (high-level understanding)
- API versioning strategies
- Environment variables — `.env`, why not to hardcode secrets
- Basic security practices — input validation, avoiding SQL/NoSQL injection, helmet.js, rate limiting

---

## 5. General Full-Stack / System-Level Questions

- How does data flow from a React frontend to a Node.js backend to a database? (Explain the full request lifecycle)
- How do you handle API errors on the frontend gracefully?
- How do you optimize a React app that's rendering slowly?
- How do you secure a REST API?
- CORS issue — how did you solve it in a real project?
- Explain a bug you fixed that was tricky — expect a real project story
- Git — branching strategy, resolving merge conflicts, `rebase` vs `merge`
- Difference between unit testing and integration testing — tools used (Jest, React Testing Library, Mocha)
- Basic testing question: how would you test a React component or an Express route with Jest?

---

## 6. Coding/Practical Round (Likely Asked Live)

Be ready to **write code on the spot** for:
1. Debounce/throttle function from scratch
2. Custom `useFetch` hook
3. Flatten a nested array (recursion)
4. Deep clone an object
5. Implement `Array.prototype.map` / `reduce` manually
6. Simple counter or to-do app using hooks
7. Promise-based delay function (`sleep(ms)`)
8. Reverse a string / check palindrome / find duplicates in array (basic DSA — Infosys sometimes mixes in simple DSA)
9. A small Express route with middleware for validation

---

## 7. Behavioral / Project-Based (Infosys often asks these alongside technical)

- Walk me through a project you built end-to-end
- What was the most challenging technical problem you solved?
- How do you handle code reviews / disagreements with teammates?
- Tell me about a time you had to learn a new technology quickly

---

## Suggested Prep Order (if short on time)
1. JavaScript closures, event loop, async/await, hoisting, `this`
2. React hooks (`useState`, `useEffect`, `useMemo`, `useCallback`, custom hooks)
3. TypeScript basics: interfaces, generics, utility types
4. Node.js event loop + Express middleware + REST basics
5. Practice writing 5–6 small code snippets by hand (no IDE autocomplete)
6. Prepare 2 project stories in STAR format (Situation, Task, Action, Result)

Good luck with your Infosys interview!
