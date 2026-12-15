# Python

> [← Foundation & learn languages](Foundation%20%26%20learn%20languages.md) | [↑ FDE Index](README_old.md) | [JavaScript →](JavaScript.md)

Python is a high-level, general-purpose language valued for readability, rapid development, and a rich ecosystem. For an FDE, Python is essential for scripting, automation, APIs, data handling, and AI/ML-adjacent workflows.

## Learning outcomes

- Write idiomatic Python 3 code.
- Use built-in data structures and standard library effectively.
- Structure projects with modules, packages, and virtual environments.
- Handle errors, logging, and testing.
- Build scripts, CLIs, and small services.

## Syllabus

### 1. Setup and tooling

#### 1.1 Environment
- Install Python 3 (latest stable).
- `python` / `py` / `python3` commands.
- REPL and running scripts (`python script.py`).
- VS Code / IDE setup, interpreter selection.

#### 1.2 Package and project tools
- `pip` for installing packages.
- Virtual environments: `venv` (`python -m venv .venv`, activate/deactivate).
- Dependency files: `requirements.txt`, `pyproject.toml` (awareness).
- Formatting/linting: `black`, `ruff` (awareness).
- Type checking: `mypy` / `pyright` (awareness).

#### 1.3 Project structure
- Script vs module vs package.
- `__init__.py` basics.
- `if __name__ == "__main__":` entry point.

### 2. Python basics

#### 2.1 Syntax essentials
- Indentation and code blocks.
- Comments (`#`) and docstrings (`""" ... """`).
- Naming conventions (PEP 8): `snake_case`, `PascalCase`, `UPPER_CASE`.

#### 2.2 Variables and built-in types
- Numbers: `int`, `float`, `complex` (awareness).
- Booleans: `True`, `False`, truthy/falsy values.
- `None`.
- Strings: quotes, multiline strings, raw strings, f-strings.
- Type conversion: `int()`, `float()`, `str()`, `bool()`, `list()`.

#### 2.3 Operators
- Arithmetic: `+ - * / // % **`.
- Comparison: `== != < > <= >=`.
- Logical: `and`, `or`, `not`.
- Membership: `in`, `not in`.
- Identity: `is`, `is not`.
- Walrus operator `:=` (awareness).

### 3. Control flow

#### 3.1 Conditionals
- `if`, `elif`, `else`.
- Conditional expressions (ternary): `x if cond else y`.

#### 3.2 Loops
- `for` loops over iterables.
- `while` loops.
- `break`, `continue`, `pass`.
- `else` on loops (awareness).
- `range()`, `enumerate()`, `zip()`.

#### 3.3 Comprehensions
- List comprehensions.
- Dict comprehensions.
- Set comprehensions.
- Generator expressions.
- When to prefer comprehensions vs loops (readability).

### 4. Core data structures

#### 4.1 Lists
- Creation, indexing, slicing.
- Mutability.
- Methods: `append`, `extend`, `insert`, `remove`, `pop`, `sort`, `reverse`.
- Copying: shallow vs deep (`copy`, `deepcopy`).

#### 4.2 Tuples
- Immutable sequences.
- Packing/unpacking.
- Use cases: fixed records, dict keys.

#### 4.3 Dictionaries
- Key-value mapping.
- Access, insert, update, delete.
- Methods: `get`, `keys`, `values`, `items`, `update`, `setdefault`.
- Iteration patterns.
- Dict merge (`|`) awareness.

#### 4.4 Sets
- Unique unordered collection.
- Operations: union, intersection, difference, symmetric difference.
- Membership testing.

#### 4.5 Strings
- Indexing/slicing.
- Methods: `split`, `join`, `strip`, `replace`, `find`, `startswith`, `endswith`.
- Formatting: f-strings, `format()`.
- Encoding basics: UTF-8.

### 5. Functions

#### 5.1 Function basics
- `def`, parameters, return values.
- Positional and keyword arguments.
- Default arguments (beware mutable defaults).
- `*args` and `**kwargs`.
- Docstrings.

#### 5.2 Scope and closures
- Local, enclosing, global, built-in (LEGB rule).
- `global` and `nonlocal` (use sparingly).
- Closures.

#### 5.3 Functional tools
- First-class functions.
- Lambda functions.
- `map`, `filter`, `sorted(key=...)`.
- `functools.partial`, `functools.lru_cache` (awareness).

#### 5.4 Generators and iterators
- Iterator protocol (`__iter__`, `__next__`).
- `yield` and generator functions.
- Lazy evaluation and memory efficiency.

### 6. Modules and packages

- `import`, `from ... import ...`, aliases.
- Standard library overview.
- Creating modules and packages.
- Relative vs absolute imports.
- `__all__` (awareness).

### 7. Object-Oriented Programming

#### 7.1 Classes and objects
- `class`, `__init__`, instance attributes.
- Methods and `self`.
- Class attributes vs instance attributes.
- `__repr__` and `__str__`.

#### 7.2 OOP principles in Python
- Encapsulation (conventions: `_protected`, `__name_mangling`).
- Inheritance and `super()`.
- Polymorphism / duck typing.
- Composition.

#### 7.3 Advanced class features
- `@property`, getters/setters.
- `@classmethod`, `@staticmethod`.
- Dataclasses (`@dataclass`).
- `__slots__` (awareness).
- Abstract base classes (`abc`) awareness.

### 8. Error handling and debugging

#### 8.1 Exceptions
- Common exceptions: `ValueError`, `TypeError`, `KeyError`, `IndexError`, `FileNotFoundError`.
- `try`, `except`, `else`, `finally`.
- Catching specific exceptions.
- Raising exceptions: `raise`.
- Custom exception classes.

#### 8.2 Debugging
- Tracebacks: how to read them.
- `print` debugging vs `logging`.
- `pdb` / debugger basics.
- Assertions.

### 9. File I/O and data formats

- Open files with `open()` and context managers (`with`).
- Text vs binary modes.
- Reading/writing text files.
- Paths with `pathlib.Path`.
- JSON: `json.load`, `json.dump`, `json.loads`, `json.dumps`.
- CSV: `csv` module.
- YAML/TOML awareness.

### 10. Standard library essentials

| Module | Use |
|---|---|
| `os`, `pathlib` | Filesystem and paths |
| `sys` | CLI args, interpreter info |
| `json` | JSON serialization |
| `datetime` | Dates and times |
| `collections` | `Counter`, `defaultdict`, `deque`, `namedtuple` |
| `itertools` | Iteration utilities |
| `functools` | Function utilities |
| `re` | Regular expressions |
| `logging` | Logging |
| `subprocess` | Run external commands |
| `argparse` | CLI arguments |
| `unittest` / `pytest` | Testing |

### 11. Type hints

- Basic annotations: `def f(x: int) -> str:`
- `list[str]`, `dict[str, int]`, `tuple[int, ...]`.
- `Optional`, `Union`, `Any` (from `typing` / modern syntax).
- Why type hints help: readability, tooling, refactoring.
- Runtime vs static checking.

### 12. Testing

- `pytest` basics: test functions, assertions.
- Fixtures (basic).
- Parametrized tests (awareness).
- Mocking basics (awareness).
- Test structure: Arrange-Act-Assert.

### 13. Concurrency and async (Python)

- CPU-bound vs I/O-bound.
- Threading basics (`threading`) awareness.
- Multiprocessing basics (`multiprocessing`) awareness.
- `asyncio` basics: `async`/`await`, coroutines, event loop.
- When to use threads, processes, or async.

### 14. Working with APIs and data

- HTTP requests with `requests` / `httpx` (awareness).
- Consuming JSON APIs.
- Basic FastAPI/Flask awareness for building APIs.
- Virtual environment + dependency management for projects.

### 15. Python best practices

- Follow PEP 8 style.
- Write docstrings for public functions/classes.
- Prefer explicit over implicit.
- Handle resources with context managers.
- Avoid mutable default arguments.
- Use virtual environments per project.
- Pin dependencies for reproducibility.
- Log instead of printing in applications.

## Practice projects

- CLI todo/file organizer.
- CSV/JSON data cleaner.
- REST API client script.
- Simple FastAPI CRUD service.
- Log parser with tests.

## Checklist

- [ ] Can use lists, dicts, sets, tuples appropriately.
- [ ] Can write functions and modules.
- [ ] Can create classes and dataclasses.
- [ ] Can handle exceptions safely.
- [ ] Can read/write JSON and CSV files.
- [ ] Can create a virtual environment and install packages.
- [ ] Can write pytest tests.
- [ ] Can use async/await for basic I/O tasks.

---

> [← Foundation & learn languages](Foundation%20%26%20learn%20languages.md) | [↑ FDE Index](README_old.md) | [JavaScript →](JavaScript.md)
