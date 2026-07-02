# React.js & Node.js Interview Preparation (2 Years Experience)

A structured guide covering fundamentals to intermediate/advanced topics expected at the 2-year mark. Organized by topic, with concise answers you can expand on in your own words during the interview.

---

## PART 1: REACT.JS

### 1. Core Concepts

**Q1. What is the Virtual DOM and how does it work?**
The Virtual DOM is a lightweight JS representation of the real DOM kept in memory. When state changes, React builds a new Virtual DOM tree, diffs it against the previous one (reconciliation), and applies only the minimal set of changes to the real DOM. This avoids expensive full-page re-renders.

**Q2. What is reconciliation and the diffing algorithm?**
Reconciliation is React's process of comparing the new Virtual DOM tree with the old one. Key rules:
- Elements of different types produce entirely new trees (old unmounted, new mounted).
- Elements of the same type keep the same underlying instance; only changed attributes update.
- Lists use `key` props to identify which items changed, were added, or removed — without keys, React falls back to index-based comparison, which can cause bugs.

**Q3. Why are `key`s important in lists, and why is index as key discouraged?**
Keys help React identify each element uniquely across renders. Using array index as key can cause incorrect DOM reuse when items are reordered, inserted, or removed — leading to state bugs (e.g., wrong input retains wrong value) and unnecessary re-renders.

**Q4. Controlled vs Uncontrolled components**
- **Controlled**: form data is handled by React state (`value` + `onChange`). Single source of truth, easier validation.
- **Uncontrolled**: form data is handled by the DOM itself, accessed via `ref`. Less code, but harder to validate/control.

**Q5. What are Fragments and why use them?**
`<React.Fragment>` (or `<>...</>`) lets you group children without adding an extra DOM node — useful for returning multiple elements from a component without wrapper `div` pollution.

**Q6. Difference between `props` and `state`**
| Props | State |
|---|---|
| Passed from parent | Managed within the component |
| Immutable (read-only) | Mutable via `setState`/hooks |
| Used for configuration/communication | Used for internal data that changes over time |

---

### 2. Hooks (Very important for 2 YOE)

**Q7. Explain `useState` vs `useReducer` — when to use which?**
- `useState`: simple, independent state values.
- `useReducer`: complex state logic, multiple sub-values, or when next state depends on previous state in a structured way (similar to Redux pattern). Preferred when you have many `setState` calls tied together in event handlers.

**Q8. Explain `useEffect` and its dependency array behavior**
```js
useEffect(() => {
  // side effect
  return () => {
    // cleanup
  };
}, [dependencies]);
```
- No dependency array → runs after every render.
- Empty array `[]` → runs once after mount (like `componentDidMount`).
- With dependencies → runs when any listed value changes.
- Cleanup function runs before the next effect execution and on unmount (like `componentWillUnmount`).

**Q9. Common `useEffect` pitfalls**
- Missing dependencies causing stale closures.
- Infinite loops from updating state that's also a dependency without guards.
- Not cleaning up subscriptions/timers/event listeners, causing memory leaks.
- Fetching data without an abort mechanism, causing "setState on unmounted component" warnings.

**Q10. `useMemo` vs `useCallback`**
- `useMemo(fn, deps)` memoizes a **computed value**.
- `useCallback(fn, deps)` memoizes a **function reference** (essentially `useMemo(() => fn, deps)`).
- Both help avoid unnecessary recalculations/re-renders, especially when passing callbacks to memoized child components (`React.memo`).

**Q11. What is `useRef` used for?**
- Accessing DOM nodes directly.
- Storing a mutable value that persists across renders **without** causing re-renders when changed (unlike state).

**Q12. What is `useContext`? How does Context API avoid prop drilling?**
Context provides a way to share values (theme, auth user, locale) across the component tree without manually passing props at every level. `useContext(MyContext)` reads the nearest `Provider`'s value.

**Q13. Rules of Hooks**
- Only call hooks at the top level (not inside loops, conditions, or nested functions).
- Only call hooks from React function components or custom hooks.
- This ensures hooks are called in the same order on every render, which React relies on internally.

**Q14. What is a custom hook? Give an example.**
A custom hook is a JS function starting with `use` that can call other hooks to encapsulate reusable logic.
```js
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let ignore = false;
    setLoading(true);
    fetch(url)
      .then(res => res.json())
      .then(json => { if (!ignore) { setData(json); setLoading(false); } });
    return () => { ignore = true; };
  }, [url]);

  return { data, loading };
}
```

---

### 3. Performance Optimization

**Q15. How do you optimize a React application?**
- `React.memo` to prevent re-renders of pure components when props don't change.
- `useMemo`/`useCallback` to avoid recreating values/functions each render.
- Code-splitting with `React.lazy` + `Suspense`.
- Virtualization for long lists (`react-window`, `react-virtualized`).
- Avoid anonymous functions/objects created inline in JSX props when passed to memoized children.
- Proper `key` usage in lists.
- Debounce/throttle expensive event handlers (search input, scroll).

**Q16. What causes unnecessary re-renders?**
- Parent re-renders causing all children to re-render (unless memoized).
- New object/array/function references created on every render passed as props.
- Context value changes triggering re-render of all consumers, even if they use unrelated parts of the value.

**Q17. What is code-splitting and how do you implement it in React?**
Breaking the bundle into smaller chunks loaded on demand.
```js
const LazyComponent = React.lazy(() => import('./LazyComponent'));

<Suspense fallback={<Spinner />}>
  <LazyComponent />
</Suspense>
```

---

### 4. Component Design & Architecture

**Q18. Class components vs Functional components with Hooks**
Functional components with hooks are now the standard — less boilerplate, easier to reuse logic (via custom hooks vs HOCs/render props), no `this` binding issues.

**Q19. Higher-Order Components (HOC) vs Render Props vs Hooks**
- **HOC**: a function that takes a component and returns an enhanced component (`withAuth(Component)`).
- **Render Props**: a component's child is a function that returns JSX, allowing logic sharing.
- **Hooks**: the modern preferred approach for sharing stateful logic without adding extra component nesting ("wrapper hell").

**Q20. What is prop drilling and how do you avoid it?**
Passing props through multiple intermediate components that don't need them, just to reach a deeply nested child. Solved via Context API, or state management libraries (Redux, Zustand, Recoil).

**Q21. Explain component lifecycle in functional components (via hooks)**
| Class lifecycle | Hook equivalent |
|---|---|
| `componentDidMount` | `useEffect(() => {...}, [])` |
| `componentDidUpdate` | `useEffect(() => {...}, [deps])` |
| `componentWillUnmount` | cleanup function in `useEffect` |

---

### 5. State Management

**Q22. Redux core concepts**
- **Store**: single source of truth.
- **Actions**: plain objects describing what happened (`{ type, payload }`).
- **Reducers**: pure functions `(state, action) => newState`.
- **Dispatch**: sends actions to the store.
- Data flow is unidirectional.

**Q23. Redux Toolkit (RTK) vs plain Redux**
RTK is the recommended modern approach — reduces boilerplate via `createSlice`, `configureStore`, built-in Immer for "mutable-looking" immutable updates, and `createAsyncThunk` for async logic.

**Q24. Redux vs Context API — when to use which?**
- Context API: simple state sharing (theme, auth), infrequent updates.
- Redux (or similar): complex state logic, frequent updates, need for middleware (logging, async), devtools/time-travel debugging, and predictable state across a large app.

**Q25. What is middleware in Redux? (e.g., redux-thunk, redux-saga)**
Middleware intercepts dispatched actions before they reach the reducer — used for logging, async operations (API calls), and side effects. `redux-thunk` allows action creators to return functions instead of plain objects, enabling async dispatch.

---

### 6. Routing

**Q26. How does React Router work?**
`react-router-dom` provides declarative routing:
```jsx
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/user/:id" element={<UserProfile />} />
  </Routes>
</BrowserRouter>
```
Uses the History API for client-side navigation without full page reloads. `useParams`, `useNavigate`, `useLocation` are common hooks.

**Q27. How do you implement protected/private routes?**
Wrap the route element in a component that checks auth state and redirects using `<Navigate to="/login" />` if unauthenticated.

---

### 7. React + API / Async

**Q28. How do you handle API calls in React? (fetch/axios patterns)**
Typically inside `useEffect` for GET-on-mount, or in event handlers for user-triggered calls. Best practice: use libraries like **React Query / TanStack Query** or **SWR** for caching, retries, background refetching, and loading/error states out of the box.

**Q29. How do you handle loading, error, and success states cleanly?**
```js
const [state, setState] = useState({ status: 'idle', data: null, error: null });
```
Or use a data-fetching library that manages this automatically.

---

### 8. JSX & Rendering

**Q30. What is JSX and how does it work under the hood?**
JSX is syntactic sugar compiled (via Babel) into `React.createElement(type, props, children)` calls, which produce plain JS objects describing the UI tree.

**Q31. What is `React.StrictMode`?**
A development-only tool that helps detect potential problems — it intentionally double-invokes certain functions (like component render and some effects) to surface side effects and unsafe lifecycle usage. It has no effect in production builds.

**Q32. Conditional rendering patterns**
```jsx
{isLoggedIn && <Dashboard />}
{isLoggedIn ? <Dashboard /> : <Login />}
```

---

### 9. Testing (often asked at 2 YOE)

**Q33. How do you test React components?**
Using **Jest** + **React Testing Library (RTL)**. RTL encourages testing behavior over implementation — querying by role/text rather than internal state.
```js
render(<Button onClick={handleClick}>Submit</Button>);
fireEvent.click(screen.getByText('Submit'));
expect(handleClick).toHaveBeenCalled();
```

---

## PART 2: NODE.JS

### 1. Core Concepts

**Q34. What is Node.js and why is it single-threaded but non-blocking?**
Node.js runs JavaScript outside the browser using the V8 engine. It has a **single-threaded event loop** for executing JS, but I/O operations (file, network, DB) are delegated to the **libuv** thread pool / OS async APIs, so the main thread isn't blocked while waiting.

**Q35. Explain the Event Loop in detail.**
Phases (simplified):
1. **Timers** – executes `setTimeout`/`setInterval` callbacks.
2. **Pending callbacks** – I/O callbacks deferred from previous cycle.
3. **Poll** – retrieves new I/O events, executes I/O callbacks.
4. **Check** – executes `setImmediate` callbacks.
5. **Close callbacks** – e.g., `socket.on('close')`.

`process.nextTick()` and resolved Promise callbacks (microtasks) run **between** each phase, before moving to the next phase — microtasks always have priority over macrotasks.

**Q36. Difference between `process.nextTick()`, `setImmediate()`, and `setTimeout(fn, 0)`**
- `process.nextTick`: runs immediately after the current operation, before the event loop continues (highest priority microtask).
- Promises `.then()`: microtask, runs after `nextTick` queue, before macrotasks.
- `setImmediate`: runs in the "check" phase, after I/O events.
- `setTimeout(fn, 0)`: runs in the "timers" phase; ordering relative to `setImmediate` can vary depending on context (main module vs I/O cycle).

**Q37. What is libuv?**
A C library that provides the event loop, thread pool, and async I/O abstraction for Node.js — handles file system, DNS, and some crypto operations asynchronously using a thread pool (default size 4).

**Q38. Blocking vs Non-blocking code**
Blocking code halts further JS execution until it completes (e.g., `fs.readFileSync`). Non-blocking code uses callbacks/promises so the event loop can continue processing other work (e.g., `fs.readFile`).

---

### 2. Modules & Architecture

**Q39. CommonJS vs ES Modules**
| CommonJS | ES Modules |
|---|---|
| `require()` / `module.exports` | `import` / `export` |
| Synchronous loading | Can be async/statically analyzed |
| Default in Node.js (`.js`) | Use `.mjs` or `"type": "module"` in package.json |

**Q40. What is `package.json` vs `package-lock.json`?**
`package.json` declares dependencies (often with version ranges like `^1.2.3`). `package-lock.json` locks exact resolved versions of the entire dependency tree to ensure reproducible installs across environments.

**Q41. What are Node.js streams? Types of streams.**
Streams handle reading/writing data piece by piece instead of loading it all into memory — critical for large files or network data.
- **Readable** (e.g., `fs.createReadStream`)
- **Writable** (e.g., `fs.createWriteStream`)
- **Duplex** (both, e.g., TCP sockets)
- **Transform** (duplex that modifies data, e.g., `zlib.createGzip`)

**Q42. What is the purpose of `Buffer` in Node.js?**
`Buffer` handles raw binary data directly in memory (outside the V8 heap), used when dealing with streams, file I/O, or network protocols involving binary data.

---

### 3. Express.js / Web Servers

**Q43. What is middleware in Express? Give the signature.**
Functions with access to `req`, `res`, and `next`, executed in sequence for each request.
```js
app.use((req, res, next) => {
  console.log(req.method, req.url);
  next();
});
```
Used for logging, auth, body parsing, error handling, etc.

**Q44. How do you handle errors in Express?**
Error-handling middleware has 4 params: `(err, req, res, next)`. Placed after all routes. Async route errors should be passed via `next(err)` or caught with a wrapper/try-catch since Express doesn't catch async errors automatically (pre-Express 5).

**Q45. How do you structure a scalable Node/Express application?**
Typical layered structure: `routes/` → `controllers/` → `services/` (business logic) → `models/` (DB schema) → `middlewares/` → `utils/`. Separation of concerns keeps testing and maintenance manageable.

**Q46. What is CORS and how do you handle it in Node?**
Cross-Origin Resource Sharing — browser security restricting requests to a different origin. Handled via the `cors` npm package or manually setting headers (`Access-Control-Allow-Origin`, etc.) on the server.

---

### 4. Async Patterns

**Q47. Callbacks vs Promises vs async/await**
- **Callbacks**: can lead to "callback hell" with deep nesting.
- **Promises**: chainable `.then()/.catch()`, better error handling.
- **async/await**: syntactic sugar over Promises, reads like synchronous code, uses `try/catch` for errors.

**Q48. How do you handle multiple async operations in parallel?**
```js
const [users, posts] = await Promise.all([getUsers(), getPosts()]);
```
Use `Promise.allSettled` if you need results even when some promises reject.

**Q49. What happens if you don't handle a rejected Promise?**
Node emits an `unhandledRejection` warning/event; in newer Node versions, unhandled rejections can crash the process.

---

### 5. Database & Data Layer

**Q50. SQL vs NoSQL — how do you decide?**
- SQL (PostgreSQL/MySQL): structured relational data, ACID transactions, complex joins/relationships.
- NoSQL (MongoDB): flexible schema, horizontal scaling, document-based, good for rapidly evolving data models.

**Q51. How do you prevent SQL Injection / NoSQL Injection?**
- Use parameterized queries / prepared statements (never string-concatenate user input into queries).
- Use ORMs/ODMs (Sequelize, Mongoose, Prisma) that handle escaping.
- Validate and sanitize all user input.

**Q52. What is an ORM/ODM? Name examples.**
Object-Relational/Document Mapping tools that let you interact with the DB using JS objects instead of raw queries. Examples: **Sequelize**, **Prisma** (SQL); **Mongoose** (MongoDB).

**Q53. What are database indexes and why do they matter?**
Indexes speed up read queries by creating a data structure (typically B-tree) for fast lookups on specific fields, at the cost of slightly slower writes and extra storage.

---

### 6. Authentication & Security

**Q54. How does JWT-based authentication work?**
1. User logs in with credentials.
2. Server verifies and issues a signed JWT (header.payload.signature) containing user claims.
3. Client stores the token (localStorage/cookie) and sends it in `Authorization: Bearer <token>` header on subsequent requests.
4. Server verifies the token's signature/expiry on each protected request — no server-side session storage needed (stateless).

**Q55. JWT vs Session-based authentication**
| JWT | Session |
|---|---|
| Stateless, token holds data | Stateful, server stores session |
| Scales easily across servers | Needs shared session store (Redis) for scaling |
| Harder to revoke before expiry | Easy to invalidate (delete session) |

**Q56. Common Node/Express security best practices**
- Use `helmet` to set secure HTTP headers.
- Validate/sanitize inputs (`express-validator`, `joi`).
- Rate limiting (`express-rate-limit`) to prevent brute force/DDoS.
- Store secrets in environment variables, never in code.
- Hash passwords with **bcrypt** (never store plaintext).
- Use HTTPS, secure cookies (`httpOnly`, `secure`, `sameSite`).
- Keep dependencies updated (`npm audit`).

**Q57. How does `bcrypt` work for password hashing?**
It applies a one-way hash with a built-in salt and configurable "cost factor" (rounds), making brute-force attacks computationally expensive. Comparison is done via `bcrypt.compare(plainPassword, hash)`.

---

### 7. Performance & Scaling

**Q58. How do you scale a Node.js application?**
- **Cluster module** / **PM2**: spawn multiple worker processes to utilize multi-core CPUs (Node itself is single-threaded per process).
- **Load balancing** across multiple instances/servers.
- **Caching** (Redis) for frequently accessed data.
- **Horizontal scaling** with containers (Docker/Kubernetes).
- Optimize DB queries, add indexes, use connection pooling.

**Q59. What is the Cluster module?**
Allows a Node.js app to spawn child processes (workers) that share the same server port, each running on a separate CPU core, with the master process load-balancing incoming connections.

**Q60. What are Worker Threads and how do they differ from Cluster?**
`worker_threads` module allows running actual multi-threaded JS for CPU-intensive tasks within a single process (shares memory via `SharedArrayBuffer`), unlike Cluster which spawns separate processes for handling more concurrent I/O-bound requests.

**Q61. How do you handle a memory leak in Node.js?**
Common causes: uncleared timers/intervals, global variable accumulation, unclosed event listeners, caching without eviction. Diagnose using `--inspect` with Chrome DevTools, heap snapshots, or tools like `clinic.js`.

---

### 8. Testing

**Q62. How do you test a Node.js/Express API?**
Using **Jest/Mocha** + **Supertest** for HTTP assertions:
```js
const request = require('supertest');
const app = require('../app');

test('GET /users returns 200', async () => {
  const res = await request(app).get('/users');
  expect(res.statusCode).toBe(200);
});
```
Mock external dependencies (DB, third-party APIs) using `jest.mock()` or libraries like `nock`.

---

### 9. REST API Design

**Q63. REST API best practices**
- Use nouns for resources (`/users`, not `/getUsers`).
- Proper HTTP verbs: GET (read), POST (create), PUT/PATCH (update), DELETE (remove).
- Correct status codes: 200, 201, 204, 400, 401, 403, 404, 500.
- Versioning (`/api/v1/...`).
- Pagination, filtering, sorting via query params.
- Consistent, predictable error response shape.

**Q64. Idempotency — which HTTP methods are idempotent?**
GET, PUT, DELETE are idempotent (same result no matter how many times repeated). POST is generally not idempotent (creates a new resource each time).

---

## PART 3: FULL-STACK / SYSTEM DESIGN (Common at 2 YOE)

**Q65. How does data flow in a typical MERN app request?**
Client (React) → API call (axios/fetch) → Express route → Middleware (auth, validation) → Controller → Service/business logic → Model/DB query (Mongoose) → Response back up the chain → React updates state/UI.

**Q66. How would you design a scalable file upload feature?**
Client uploads via multipart form → Express with `multer` (or direct-to-cloud presigned URLs to S3 to avoid loading files through your server) → validate file type/size → store metadata in DB, file in object storage (S3/Cloud Storage) → serve via CDN.

**Q67. How do you handle environment-specific configuration (dev/staging/prod)?**
`.env` files with `dotenv`, separate config per environment, never commit secrets — use a secrets manager in production (AWS Secrets Manager, Vault, etc.).

**Q68. How do you implement pagination efficiently for large datasets?**
- **Offset-based**: `LIMIT`/`OFFSET` — simple but slow on large offsets.
- **Cursor-based**: use a unique sortable field (e.g., `_id`, timestamp) as a cursor — more performant and stable when data changes between requests.

---

## PART 4: CODING / PRACTICAL EXERCISES TO PRACTICE

- Build a debounce/throttle function from scratch.
- Implement a custom `useDebounce` hook.
- Build a simple `EventEmitter` class in Node.js (mirroring Node's built-in).
- Write a rate limiter middleware for Express.
- Implement a basic pub/sub pattern.
- Deep clone an object without `JSON.parse(JSON.stringify())` (handling nested objects/arrays).
- Flatten a nested array.
- Implement `Promise.all` / `Promise.race` from scratch.
- Build a paginated, searchable table in React (controlled inputs + debounced API calls).
- Implement infinite scroll using `IntersectionObserver`.

---

## PART 5: BEHAVIORAL / PROJECT-BASED QUESTIONS

Be ready to discuss, using the **STAR method** (Situation, Task, Action, Result):
- A performance issue you diagnosed and fixed.
- A bug that was hard to trace and how you found the root cause.
- A time you had to refactor legacy code.
- How you handled a disagreement about technical approach with a teammate.
- A trade-off you made between speed of delivery and code quality.
- How you approach code reviews (giving and receiving feedback).

---

## Quick Revision Checklist Before the Interview

- [ ] Explain Virtual DOM & reconciliation confidently
- [ ] All hooks — purpose, pitfalls, and a live-coded example
- [ ] Redux/RTK data flow diagram in your head
- [ ] Event loop phases + microtask vs macrotask ordering
- [ ] Express middleware chain and error handling
- [ ] JWT auth flow end-to-end
- [ ] One real example of performance optimization you did in React
- [ ] One real example of scaling/debugging you did in Node
- [ ] Be ready to whiteboard a simple system (e.g., "design a URL shortener" or "design a notification system")
- [ ] Practice explaining a project from your resume in 2 minutes, focusing on your specific contributions

---

*Good luck! Focus especially on Hooks, Event Loop, Redux/RTK flow, JWT auth, and being able to explain any project on your resume in depth — these are the most commonly probed areas at the 2-year experience level.*
