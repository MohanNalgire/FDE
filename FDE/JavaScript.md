# JavaScript

> [← Python](Python.md) | [↑ FDE Index](README_old.md) | [TypeScript →](TypeScript.md)

JavaScript is the core language of the web and a major server-side language through Node.js. For an FDE, JavaScript is essential for building integrations, web UIs, APIs, and event-driven systems.

## Learning outcomes

- Understand JavaScript's execution model (single-threaded, event loop).
- Write modern ES6+ JavaScript.
- Work confidently with async code (Promises, async/await).
- Use Node.js for scripts and backend services.
- Understand modules, tooling, and testing.

## Syllabus

### 1. Setup and runtime

#### 1.1 Where JavaScript runs
- Browser (DOM, Web APIs).
- Node.js (filesystem, network, process).
- Differences between browser and Node environments.

#### 1.2 Tooling
- Node.js and npm.
- `node`, `npm`, `npx`.
- `package.json`, scripts, dependencies, devDependencies.
- Lock files (`package-lock.json`).
- ESLint and Prettier (awareness).

### 2. Language basics

#### 2.1 Variables and declarations
- `let`, `const`, `var` (and why to avoid `var`).
- Block scope vs function scope.
- Hoisting (conceptual).
- Temporal dead zone (awareness).

#### 2.2 Types
- Primitives: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`.
- Objects: objects, arrays, functions, dates, maps, sets.
- `typeof` and type quirks.
- Truthy/falsy values.

#### 2.3 Operators
- Arithmetic, comparison, logical.
- Strict equality `===` vs loose `==` (prefer `===`).
- Nullish coalescing `??`.
- Optional chaining `?.`.
- Ternary operator.
- Destructuring assignment.

### 3. Control flow

- `if/else`, `switch`.
- `for`, `while`, `do...while`.
- `for...of` (iterables), `for...in` (object keys, use carefully).
- `break`, `continue`, `return`.
- Error-driven flow with `try/catch`.

### 4. Functions

#### 4.1 Function forms
- Function declarations.
- Function expressions.
- Arrow functions.
- Parameters, default values, rest parameters.
- Return values.

#### 4.2 Scope and closures
- Lexical scope.
- Closure: function retaining access to outer variables.
- Practical uses: encapsulation, factories, callbacks.

#### 4.3 `this` keyword
- `this` in methods, functions, arrow functions.
- `call`, `apply`, `bind`.
- Common pitfalls.

#### 4.4 Higher-order functions
- Functions as arguments/return values.
- Callbacks.
- `map`, `filter`, `reduce`, `find`, `some`, `every`.

### 5. Objects and prototypes

#### 5.1 Objects
- Object literals, properties, methods.
- Access: dot vs bracket notation.
- Add/update/delete properties.
- Computed property names.
- Shorthand properties/methods.
- Spread and `Object.assign`.

#### 5.2 Prototypes and classes
- Prototype chain (conceptual).
- `class`, constructor, methods.
- Inheritance with `extends` and `super`.
- Static methods.
- Getters/setters.
- When to use classes vs plain objects/functions.

### 6. Arrays and collections

#### 6.1 Arrays
- Creation, indexing, length.
- Mutating methods: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`.
- Non-mutating methods: `map`, `filter`, `slice`, `concat`, `flat`.
- Iteration: `forEach`, `for...of`.
- Spread operator.

#### 6.2 Map and Set
- `Map`: key-value with any key type.
- `Set`: unique values.
- WeakMap/WeakSet awareness.

#### 6.3 JSON
- `JSON.stringify`, `JSON.parse`.
- Deep clone caveat (structured clone awareness).

### 7. Modern ES6+ features

- Template literals.
- Destructuring (objects/arrays).
- Spread/rest.
- Default parameters.
- Modules (`import`/`export`).
- Optional chaining and nullish coalescing.
- Promises and async/await.
- `let`/`const`.

### 8. Asynchronous JavaScript

#### 8.1 Event loop
- Call stack, task queue, microtask queue.
- Why JS is non-blocking.
- `setTimeout`, `setInterval` (basic).

#### 8.2 Promises
- Promise states: pending, fulfilled, rejected.
- `.then()`, `.catch()`, `.finally()`.
- Chaining.
- `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`.
- Error propagation.

#### 8.3 Async/await
- `async` functions return Promises.
- `await` for sequential async logic.
- `try/catch` for async errors.
- Parallelism with `Promise.all`.
- Common pitfalls: accidental sequential awaits.

### 9. Error handling

- `Error` object.
- `try/catch/finally`.
- Throwing custom errors.
- Async error handling.
- Defensive coding and input validation.

### 10. Modules and packaging

#### 10.1 Modules
- ES Modules (ESM): `import` / `export`.
- CommonJS: `require` / `module.exports` (Node legacy awareness).
- Default vs named exports.
- Module scope.

#### 10.2 npm ecosystem
- Installing packages.
- Semantic versioning basics (`^`, `~`).
- Scripts in `package.json`.
- `npx` for one-off tools.

### 11. Node.js fundamentals

- Node runtime model.
- File system (`fs`, `fs/promises`).
- Path (`path`).
- Environment variables (`process.env`).
- CLI args (`process.argv`).
- HTTP basics (`http`/`fetch` in Node).
- Building simple scripts and services.

### 12. Web/browser basics (for FDE context)

- DOM selection and manipulation (basic).
- Events and event listeners.
- Fetch API for HTTP requests.
- Browser storage awareness: localStorage, sessionStorage.
- CORS awareness.

### 13. Testing

- Test runners: Jest/Vitest (awareness).
- Unit tests and assertions.
- Mocking functions/modules (basic).
- Testing async code.

### 14. Code quality and conventions

- Consistent style (Prettier).
- Linting (ESLint).
- Naming conventions: `camelCase`, `PascalCase` for classes/components.
- Avoid global mutable state.
- Prefer pure functions where practical.
- Handle null/undefined explicitly.

## Common pitfalls

- Confusing `==` and `===`.
- Mutating shared objects/arrays unexpectedly.
- Forgetting `await`.
- Misunderstanding `this`.
- Closure-in-loop issues (historical; less with `let`).
- Floating point precision (`0.1 + 0.2`).

## Practice projects

- CLI tool with Node.js (file rename/log parser).
- Fetch and transform data from a public API.
- Small REST API with Express/Fastify (awareness).
- DOM todo app (browser).
- Async script that processes multiple API calls with `Promise.all`.

## Checklist

- [ ] Can explain `let`/`const`, scope, and closures.
- [ ] Can use arrays/objects/maps effectively.
- [ ] Can write async code with Promises and async/await.
- [ ] Can use ES modules.
- [ ] Can build a small Node.js script.
- [ ] Can handle errors in sync and async code.
- [ ] Can use npm to manage dependencies.

---

> [← Python](Python.md) | [↑ FDE Index](README_old.md) | [TypeScript →](TypeScript.md)
