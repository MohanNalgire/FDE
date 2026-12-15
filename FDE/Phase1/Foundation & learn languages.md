# Foundation & learn languages

> [← FDE](../FDE.md) | [↑ FDE Index](../README.md) | [Python →](Python.md)

This page defines the foundational programming knowledge an FDE needs before moving into data structures, system design, and architecture. The goal is not just to "know syntax" but to think clearly, model problems, write reliable code, and learn new languages quickly.

## Learning outcomes

- Understand core programming concepts that transfer across languages.
- Write clean, readable, testable code.
- Debug systematically and reason about program behavior.
- Choose the right language/tool for a problem.
- Build a strong base for [Python](Python.md), [JavaScript](JavaScript.md), and [TypeScript](TypeScript.md).

## Syllabus

### 1. Programming fundamentals

#### 1.1 How programs work
- **What a program is**: instructions + data + execution model.
- **Source code vs machine code**: compilation, interpretation, and hybrid runtimes.
- **Runtime basics**: process, memory, stack, heap, threads, event loop (high-level).
- **Toolchain**: editor/IDE, compiler/interpreter, package manager, debugger, formatter, linter.

#### 1.2 Variables and data types
- **Variables**: naming, binding, scope, lifetime, mutability vs immutability.
- **Primitive types**: integers, floats, booleans, characters/strings, null/undefined-like values.
- **Composite types**: arrays/lists, tuples, records/objects/maps, sets.
- **Type systems**: static vs dynamic, strong vs weak, type inference, type coercion.
- **Notes**:
  - Prefer descriptive names that reveal intent.
  - Understand copy vs reference semantics.

#### 1.3 Operators and expressions
- Arithmetic, comparison, logical, assignment, bitwise (awareness).
- Operator precedence and associativity.
- Short-circuit evaluation.
- Expression vs statement.

#### 1.4 Control flow
- **Conditionals**: `if/else`, `switch`/pattern matching.
- **Loops**: `for`, `while`, `do-while`, iteration over collections.
- **Flow control**: `break`, `continue`, early return, guard clauses.
- **Notes**:
  - Prefer guard clauses for readability.
  - Avoid deep nesting.

#### 1.5 Functions
- Parameters, arguments, return values.
- Pure functions vs side effects.
- Default parameters, variadic arguments.
- Recursion and base cases.
- Higher-order functions (functions as values).
- **Notes**:
  - A function should do one clear job.
  - Document inputs, outputs, and edge cases.

### 2. Problem solving and computational thinking

#### 2.1 Problem decomposition
- Break a problem into inputs, outputs, constraints, and steps.
- Identify edge cases before coding.
- Write pseudocode for complex logic.

#### 2.2 Algorithms and logic
- Step-by-step reasoning.
- Invariants and correctness.
- Brute force first, then optimize.
- Trade-offs: readability, speed, memory, complexity.

#### 2.3 Debugging mindset
- Reproduce the bug.
- Read the error message carefully.
- Isolate the smallest failing case.
- Form a hypothesis, test it, repeat.
- Use debugger, logs, assertions, and tests.

### 3. Data handling fundamentals

#### 3.1 Collections
- Lists/arrays: ordered, indexed.
- Maps/dictionaries: key-value lookup.
- Sets: uniqueness.
- Choosing the right collection for the job.

#### 3.2 Strings and text
- String immutability (language-dependent).
- Parsing, splitting, joining, formatting.
- Unicode basics.
- Regular expressions (basic awareness).

#### 3.3 Input/Output
- Console I/O.
- File reading/writing.
- Serialization formats: JSON, CSV, YAML (awareness).
- Environment variables and configuration.

### 4. Software design basics

#### 4.1 Modularity
- Modules, packages, imports/exports.
- Separation of concerns.
- Public API vs internal implementation.

#### 4.2 Object-Oriented Programming (OOP)
- **Core ideas**: class, object, state, behavior.
- **Pillars**: encapsulation, abstraction, inheritance, polymorphism.
- **Design notes**:
  - Favor composition over inheritance.
  - Keep objects cohesive.

#### 4.3 Functional Programming (FP) basics
- Immutability.
- Pure functions.
- Map/filter/reduce.
- Avoiding shared mutable state.

#### 4.4 Error handling
- Exceptions/errors vs return values.
- Try/catch/finally patterns.
- Custom errors.
- Fail fast, handle expected failures gracefully.
- Logging useful context.

### 5. Code quality and engineering practices

#### 5.1 Readability
- Consistent naming and formatting.
- Small functions and clear control flow.
- Comments explain "why", not obvious "what".

#### 5.2 Testing
- Unit tests, integration tests (basic understanding).
- Test cases: happy path, edge cases, failure cases.
- Arrange-Act-Assert pattern.
- Regression tests for bugs.

#### 5.3 Version control
- Git basics: clone, add, commit, branch, merge, pull/push.
- Meaningful commit messages.
- Reading diffs and reviewing changes.

#### 5.4 Tooling
- Package managers.
- Linters and formatters.
- Build/run scripts.
- Dependency management and lock files.

### 6. Working with memory and performance (intro)

- Stack vs heap (conceptual).
- Time and space trade-offs.
- Avoid unnecessary work in loops.
- Understand Big-O at a basic level (see [Algorithmic complexity](Algorithmic%20complexity.md)).
- Profiling before optimizing.

### 7. Concurrency and async (intro)

- Synchronous vs asynchronous execution.
- Blocking vs non-blocking I/O.
- Threads/processes vs event loop (language-dependent).
- Race conditions and shared state risks (awareness).

### 8. How to learn a new language fast

#### 8.1 Transferable checklist
When learning a new language, map these concepts:
- Syntax and typing model.
- Data structures and standard library.
- Functions, modules, and packages.
- Error handling model.
- Concurrency model.
- Testing and tooling ecosystem.
- Idioms and style guide.

#### 8.2 Practice plan
- Rebuild small programs you already know.
- Read official docs and style guides.
- Solve small exercises (strings, arrays, maps, files, APIs).
- Build one small project end-to-end.
- Learn to debug in that language's ecosystem.

### 9. Language track (must)

| Language | Role | Why it matters | Page |
|---|---|---|---|
| Python | Must | Automation, scripting, data/AI workflows, backend services | [Python](Python.md) |
| JavaScript | Must | Web runtime, Node.js, async/event-driven programming | [JavaScript](JavaScript.md) |
| TypeScript | Must | Typed JavaScript for safer large-scale applications | [TypeScript](TypeScript.md) |

### 10. Suggested progression

1. Learn programming fundamentals (this page).
2. Complete [Python](Python.md) for scripting and problem solving.
3. Complete [JavaScript](JavaScript.md) for web/runtime fundamentals.
4. Complete [TypeScript](TypeScript.md) for typed application development.
5. Apply skills in [Data Structure](Data%20Structure.md) and [Algorithmic complexity](Algorithmic%20complexity.md).
6. Move to [System Design](../Phase6/System%20Design.md) and [System architecture](../Phase6/System%20architecture.md).

## Practice checklist

- [ ] Can explain variables, types, scope, and control flow.
- [ ] Can write functions with clear inputs/outputs.
- [ ] Can debug a failing program using logs/debugger.
- [ ] Can read/write JSON files.
- [ ] Can write basic unit tests.
- [ ] Can use Git for basic version control.
- [ ] Can implement a small CLI program in Python and JavaScript.

## Resources (suggested)

- Official Python docs: https://docs.python.org/3/
- MDN JavaScript guide: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- TypeScript handbook: https://www.typescriptlang.org/docs/handbook/intro.html
- Git docs: https://git-scm.com/doc

---

> [↑ FDE Index](../README.md) | [↑ FDE Index](../README.md) | [Python →](Python.md)
