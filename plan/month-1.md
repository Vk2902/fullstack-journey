# Month 1 — Frontend Depth + Node Basics

**Goal:** Harden JS/React fundamentals (no-AI capable) AND learn what a backend actually is.

**Why this order:** Your gap is depth, not breadth. If we rush into Node before fixing the JS gap, the same shallow-understanding problem will repeat. Two weeks of fundamentals first, then Node.

---

## Week 1 — JavaScript fundamentals (no AI)

Resource: [javascript.info](https://javascript.info) — sections 1–4. Free, the best on the internet.

| Day | Task | Deliverable |
|---|---|---|
| 1 | Read javascript.info "Variables", "Data types", "Type Conversions". Do every exercise BY HAND in a `.js` file. | `drills/js/day-01-variables/` with all exercises |
| 2 | Read "Operators", "Comparisons", "Conditional branching". Solve all exercises. Then: write a function `gradeStudent(score)` that returns A/B/C/D/F based on score, no AI. | `drills/js/day-02-conditionals/` |
| 3 | Read "Loops", "Functions", "Function expressions", "Arrow functions". Build: a function that prints all primes up to N, by hand. | `drills/js/day-03-loops-functions/` |
| 4 | Write notes in `notes/javascript/01-fundamentals.md` — explain in YOUR words: var vs let vs const, hoisting, scope, function vs arrow function, what `===` actually does. | `notes/javascript/01-fundamentals.md` |
| 5 | **No-AI quiz day.** Instructor will give 10 questions. You answer in chat without Google or AI. We find your real gaps. | Quiz session in chat |
| 6 | Read "Objects" full chapter. Build: an `Inventory` object with methods to add/remove/list items, no AI. | `drills/js/day-06-objects/` |
| 7 | **Review day.** Re-read your notes. Re-do any drill that felt shaky. PROGRESS.md weekly recap. | Updated `PROGRESS.md` |

**Week 1 success criteria:**
- Can explain hoisting, scope, closures (basic) in own words
- Can write a `for` loop and a `forEach` without lookup
- Can define and use an object with methods, no AI

---

## Week 2 — Arrays, async, and DOM (no AI)

| Day | Topic | Deliverable |
|---|---|---|
| 8 | Array methods deep: `map`, `filter`, `reduce`, `find`, `some`, `every`. Solve 10 array problems by hand. | `drills/js/day-08-arrays/` |
| 9 | Destructuring, spread/rest, optional chaining. Refactor Day 8 solutions to use them. | Updated drills |
| 10 | Promises from scratch — no async/await yet. Build a fake API call with `setTimeout` + Promise. | `drills/js/day-10-promises/` |
| 11 | async/await, try/catch with async. Convert Day 10 to async/await. | `drills/js/day-11-async/` |
| 12 | DOM + events. Build a vanilla JS counter app. No React. No AI. | `projects/01-vanilla-counter/` |
| 13 | Build a vanilla JS todo app from scratch. No tutorial, no AI. UGLY IS FINE. | `projects/02-vanilla-todo/` |
| 14 | Notes day: `notes/javascript/02-async.md` + `notes/javascript/03-arrays.md`. Weekly recap. | Notes + PROGRESS |

**Week 2 success criteria:**
- Can use `map`/`filter`/`reduce` cold
- Can write a `fetch` + `.then` AND a `fetch` + `await` version of the same thing
- Built two real things from scratch with no help

---

## Week 3 — React internals (no AI for drills)

| Day | Topic | Deliverable |
|---|---|---|
| 15 | Why React re-renders. Read the official React docs "Describing the UI" and "Adding Interactivity". | `notes/react/01-rendering.md` |
| 16 | `useState` deeply — batching, stale closures, functional updates. Drill: counter with 3 buttons (+1, +5, async +1). | `drills/react/day-16-usestate/` |
| 17 | `useEffect` deeply — dependency array, cleanup, common bugs. Drill: window resize listener with cleanup. | `drills/react/day-17-useeffect/` |
| 18 | Custom hooks. Build `useFetch`, `useLocalStorage`, `useDebounce` — by hand. | `drills/react/day-18-custom-hooks/` |
| 19 | Forms — controlled inputs, validation. Drill: signup form with validation, no library. | `drills/react/day-19-forms/` |
| 20 | Rebuild your vanilla todo (Day 13) in React. No AI. Compare and feel the difference. | `projects/03-react-todo/` |
| 21 | Notes + recap. `notes/react/02-hooks.md`. | Notes + PROGRESS |

---

## Week 4 — First taste of Node (light AI for explanations)

| Day | Topic | Deliverable |
|---|---|---|
| 22 | Install Node.js + nvm. What is Node? What is npm? Run your first script. Write `notes/node/01-what-is-node.md`. | Node working + notes |
| 23 | Build an HTTP server using ONLY Node's `http` module — no Express. Returns "Hello World" on `/` and JSON on `/api/users`. Painful, eye-opening. | `projects/04-raw-node-server/` |
| 24 | Install Express. Same server, but with Express. Compare. Write `notes/node/02-why-express.md`. | `projects/05-express-hello/` |
| 25 | REST routes — GET, POST, PUT, DELETE. Build an in-memory notes API (no DB yet). | `projects/06-notes-api-memory/` |
| 26 | Connect your React todo (Day 20) to your notes API. CORS, fetch, loading states. | Updated `projects/03-react-todo/` |
| 27 | Notes + recap. What clicked? What's still fuzzy? | Notes + PROGRESS |
| 28 | **End of Month 1 review with instructor.** No-AI quiz across JS + React + Node basics. | Quiz session |

**Month 1 success criteria:**
- Can explain what a server is, in your own words, to a non-dev
- Can build a React component that fetches from your own Node API
- Can write `useEffect` cleanup correctly without lookup
- 4 weeks of daily commits on GitHub

---

Month 2 plan will be written at the end of Week 4 based on how Month 1 actually goes.
