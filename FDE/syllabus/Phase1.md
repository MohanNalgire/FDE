# Phase 1: Core Software Foundations (Weeks 1–5)

> [← FDE Index](../../README.md) | [↑ FDE Index](../../README.md) | [Phase 2 →](Phase2.md)

## 1.1 Stage 1 · Terminal (Days 1–4)

> **Prerequisite:** None (Start here)
> **Core technologies:** Linux CLI, Bash, Git, GitHub
> **Hands-on deliverable:** Configure a clean dev environment and push a multi-branch repo with a .gitignore and README.

- **1.1.1** Operating systems
	- Linux
	- windows
	- Linux permissions
- **1.1.2** bash scripting
- **1.1.3** SSH
- **1.1.4** env variables
- **1.1.5** Version control
	- Repository, commit, branch, remote, tag concepts
	- Centralized vs. distributed version control
	- History, diffs and blame
- **1.1.6** Git
	- Git fundamentals (init, clone, add, commit, status, log, diff)
	- Branching and merging (branch, switch, merge)
	- Remotes (remote, fetch, pull, push, upstream)
	- Pull requests (PRs) and code review
	- Merge conflicts and resolution
	- Rebasing and squashing commits
	- `.gitignore` and untracked files
	- Tags, releases and semantic versioning
	- Branching strategies (feature branch, trunk-based, GitFlow)
	- Commit hygiene (atomic commits, conventional commits)

## 1.2 Stage 2 · Python Programming (Weeks 1–2)

> **Prerequisite:** Phase 1 · Stage 1
> **Core technologies:** Python 3.12+, pydantic, uv
> **Hands-on deliverable:** Build an asynchronous CLI file-parser that validates messy JSON records using Pydantic models.

- **1.2.1** Core
	- Syntax, variables and built-in types (int, float, str, bool, None)
	- Collections (list, tuple, dict, set) and comprehensions
	- Control flow (if/elif/else, for, while, break/continue)
	- Functions, arguments, return values and scope (LEGB)
	- Modules, imports and packages (`if __name__ == "__main__"`)
	- File I/O with `open`, `with` and `pathlib`
	- Exceptions (try/except/finally, raise, custom errors)
	- Virtual environments and dependencies (venv, pip, uv)
- **1.2.2** Intermediate
	- OOP (classes, inheritance, dunder methods, dataclasses)
	- Iterators and generators (`yield`, lazy evaluation)
	- Decorators and context managers
	- Type hints (`typing`, Protocol, mypy)
	- Standard library essentials (collections, itertools, functools, datetime, json, re)
	- Custom exceptions and error-handling patterns
	- Testing with pytest (fixtures, parametrization, mocking)
	- Packaging (pyproject.toml, versioning, uv)
- **1.2.3** Advanced
	- Async/await and asyncio (event loop, tasks, timeouts)
	- Concurrency (threading, multiprocessing, GIL, locks)
	- Descriptors, metaclasses and `__slots__`
	- Advanced typing (TypeVar, ParamSpec, overload, generics)
	- Pydantic models and validation
	- Performance profiling (cProfile, timeit, memory profiling)
	- Caching (functools.lru_cache, cachetools)
	- Logging, configuration and secrets management
	- Web APIs with FastAPI and dependency injection
	- Database access with SQLAlchemy and migrations
- **1.2.4** Expert
	- CPython internals (GIL, reference counting, garbage collection)
	- Bytecode inspection (`dis`) and import system internals
	- Native extensions (C, Cython, ctypes, PyO3/Rust)
	- Debuggers and tracing (pdb, debugpy, faulthandler)
	- Free-threaded Python and subinterpreters
	- Distributed Python (Celery, Ray) and serialization (pickle safety)
	- Security (eval, pickle, dependency scanning)
	- Wheel building, ABI and distribution
	- Code quality at scale (ruff, strict mypy, pre-commit, CI)
	- Library/API design and benchmarking

## 1.3 Stage 3 · DSA and Live Debugging (Week 3)

> **Prerequisite:** Phase 1 · Stage 2
> **Core technologies:** Python (cProfile, pdb), LeetCode
> **Hands-on deliverable:** Solve 30 core DSA problems and diagnose/patch injected memory leaks and race conditions in a sample repo.

- **1.3.1** Data structures & algorithms (DSA)
	- Complexity analysis (Big-O, space, amortized)
	- Arrays, strings, hash maps and sets
	- Stacks, queues, deques and heaps
	- Linked lists (single, doubly, cycle detection)
	- Trees (BST, traversals, tries) and recursion
	- Graphs (BFS/DFS, topological sort, union-find)
	- Sorting and searching (binary search, merge/quick sort)
	- Two pointers, sliding window and intervals
	- Backtracking and greedy algorithms
	- Dynamic programming (memoization, tabulation)
	- Practice: 30 core problems (LeetCode / NeetCode)
- **1.3.2** Debugging
	- Reading tracebacks and error messages correctly
	- Minimal reproduction (isolate the failing input)
	- Print and logging-based debugging
	- Breakpoint debugging with pdb/ipdb (`breakpoint()`, step, next, continue, inspect)
	- IDE debugging (VS Code + debugpy, watch variables)
	- Log-file forensics
	- Profiling (cProfile, timeit, memory profiling)
	- Diagnosing memory leaks and race conditions (concurrency locks)
	- Debugging unfamiliar repos (git bisect, blame, history)
	- Static analysis as a debugging aid (ruff, mypy)
	- Root-cause analysis and postmortems

## 1.4 Stage 4 · Coding Principles (Week 4)

> **Prerequisite:** Phase 1 · Stage 2
> **Core technologies:** Python (abc, Protocol, typing)
> **Hands-on deliverable:** Refactor your Stage 2 parser into clean, single-responsibility classes using Python Protocol interfaces.

- **1.4.1** SOLID
	- Single Responsibility Principle (SRP)
	- Open/Closed Principle (OCP)
	- Liskov Substitution Principle (LSP)
	- Interface Segregation Principle (ISP)
	- Dependency Inversion Principle (DIP)
- **1.4.2** Core principles
	- DRY (Don't Repeat Yourself)
	- KISS (Keep It Simple, Stupid)
	- YAGNI (You Aren't Gonna Need It)
	- Separation of Concerns
	- Composition over Inheritance
	- Law of Demeter (don't talk to strangers)
	- Single source of truth
- **1.4.3** Coupling and cohesion
	- Loose coupling, high cohesion
	- Program to an interface, not an implementation
	- Dependency injection and inversion of control
	- Encapsulation and information hiding
	- Hollywood principle (don't call us, we'll call you)
	- Stable dependencies (depend in the direction of stability)
- **1.4.4** Design heuristics
	- Principle of least astonishment
	- Fail fast
	- Defensive programming and Postel's law (robustness principle)
	- Convention over configuration
	- Rule of least power
	- Boy Scout rule (leave it cleaner than you found it)
	- Avoid premature optimization
	- Separation of interface and implementation
- **1.4.5** Code quality practices
	- Meaningful naming and small functions
	- Avoid magic numbers and strings
	- Self-documenting code vs. comments
	- Immutability and pure functions (side-effect isolation)
	- Consistent style and formatting (ruff, formatter)
	- Error-handling principles (explicit, typed exceptions)
	- Refactoring (extract method/class, rename, move)
	- Code review checklist
- **1.4.6** FDE application
	- Stable API contracts and backward compatibility
	- Interface-first design for customer integrations
	- Anti-corruption layers and adapters around legacy systems

## 1.5 Stage 5 · Coding Design Patterns (Week 5)

> **Prerequisite:** Phase 1 · Stage 4
> **Core technologies:** Python (abc, dependency-injector)
> **Hands-on deliverable:** Implement a pluggable storage and parser layer using Factory and Strategy patterns to switch formats.

- **1.5.1** Pattern foundations
	- What design patterns are (shared vocabulary, trade-offs)
	- When a pattern helps vs. over-engineering
	- How patterns map to SOLID principles
	- Pattern categories (creational, structural, behavioral)
- **1.5.2** Creational patterns
	- Factory Method and Abstract Factory
	- Builder
	- Singleton (and its pitfalls)
	- Prototype
	- Dependency Injection as object creation
- **1.5.3** Structural patterns
	- Adapter
	- Decorator
	- Facade
	- Proxy
	- Composite
	- Bridge
- **1.5.4** Behavioral patterns
	- Strategy
	- Observer
	- State
	- Command
	- Iterator
	- Template Method
	- Chain of Responsibility
	- Mediator
- **1.5.5** Architecture and application patterns
	- Repository
	- Unit of Work
	- Service Layer
	- DTO and Mapper
	- Dependency Injection container
	- Anti-Corruption Layer (ACL)
- **1.5.6** FDE application
	- Pluggable adapters for customer systems
	- Strategy for multi-provider routing
	- Repository boundaries around data access
	- Decorator for caching, retries and logging
