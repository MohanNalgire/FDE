# TypeScript

> [← JavaScript](JavaScript.md) | [↑ FDE Index](README_old.md) | [Data Structure →](Data%20Structure.md)

TypeScript is a typed superset of JavaScript that compiles to JavaScript. It adds static type checking, better tooling, and safer refactoring. For an FDE, TypeScript is essential for building maintainable applications and understanding modern JS codebases.

## Learning outcomes

- Understand TypeScript's type system and how it relates to JavaScript.
- Annotate variables, functions, objects, and APIs safely.
- Use unions, generics, and narrowing to model real data.
- Configure and run a TypeScript project.
- Apply TypeScript in Node.js and frontend codebases.

## Syllabus

### 1. TypeScript fundamentals

#### 1.1 What TypeScript is
- Superset of JavaScript.
- Static type checking at compile time.
- Type erasure: types do not exist at runtime.
- Benefits: early bug detection, autocomplete, refactoring confidence, documentation.

#### 1.2 Setup
- Install: `npm install -D typescript`.
- Compile: `npx tsc`.
- Run directly in some toolchains (`tsx`, `ts-node`) awareness.
- Project file: `tsconfig.json`.

#### 1.3 `tsconfig.json` essentials
- `target`, `module`, `moduleResolution`.
- `strict` (recommended).
- `outDir`, `rootDir`.
- `esModuleInterop`.
- `skipLibCheck`.
- `include` / `exclude`.

### 2. Basic types

#### 2.1 Primitive types
- `string`, `number`, `boolean`.
- `null`, `undefined`.
- `bigint`, `symbol`.
- `any` (avoid), `unknown` (safer), `never`, `void`.

#### 2.2 Type annotations and inference
- Explicit annotation: `let name: string = "Ada";`
- Inference: let TS infer when obvious.
- When to annotate: function boundaries, public APIs, ambiguous cases.

#### 2.3 Arrays and tuples
- `string[]` or `Array<string>`.
- Tuples: `[string, number]`.
- Readonly arrays/tuples.

### 3. Functions

- Parameter and return type annotations.
- Optional parameters (`?`).
- Default parameters.
- Rest parameters.
- Function type expressions.
- Void vs undefined return.
- Overloads (awareness; prefer unions/generics when possible).

### 4. Object types

#### 4.1 Object typing
- Inline object types: `{ id: number; name: string }`.
- Optional properties.
- Readonly properties.
- Index signatures: `{ [key: string]: number }`.

#### 4.2 Interfaces
- `interface User { ... }`
- Extending interfaces.
- Declaration merging (awareness).
- Interface vs type alias: when to use each.

#### 4.3 Type aliases
- `type User = { ... }`
- Union and intersection aliases.
- Template literal types (awareness).

### 5. Union and intersection types

#### 5.1 Unions
- `string | number`.
- Discriminated unions (tagged unions).
- Literal unions: `"pending" | "done" | "failed"`.

#### 5.2 Intersections
- `A & B` combines types.
- Use cases and pitfalls (conflicting properties).

### 6. Type narrowing

- `typeof` guards.
- Truthiness narrowing.
- Equality narrowing.
- `in` operator narrowing.
- `instanceof` narrowing.
- Custom type guards (`value is Type`).
- Discriminated union narrowing with `switch`.
- Exhaustiveness checking with `never`.

### 7. Generics

#### 7.1 Generic basics
- Why generics: reusable type-safe code.
- Generic functions: `function identity<T>(value: T): T`.
- Generic interfaces/types.
- Generic constraints: `<T extends { id: string }>`.

#### 7.2 Practical generics
- Generic API response types.
- Generic collections/utilities.
- Default type parameters.
- Avoid over-generic code.

### 8. Classes and OOP in TypeScript

- Class fields and constructor.
- Access modifiers: `public`, `private`, `protected`.
- `readonly` fields.
- `implements` for interfaces.
- `abstract` classes.
- Parameter properties (awareness).
- Prefer composition where appropriate.

### 9. Enums and alternatives

- Numeric enums (awareness).
- String enums.
- `const enum` (awareness).
- Prefer union literals in many cases.
- `as const` objects as enum alternatives.

### 10. Utility types

| Utility | Purpose |
|---|---|
| `Partial<T>` | Makes properties optional |
| `Required<T>` | Makes properties required |
| `Readonly<T>` | Makes properties readonly |
| `Pick<T, K>` | Selects properties |
| `Omit<T, K>` | Removes properties |
| `Record<K, V>` | Typed key-value map |
| `ReturnType<T>` | Extracts function return type |
| `Parameters<T>` | Extracts function parameter types |
| `NonNullable<T>` | Removes null/undefined |
| `Awaited<T>` | Unwraps Promise type |

### 11. Modules and declarations

- ES module syntax with types.
- `import type` / `export type`.
- Type-only imports for clarity/performance.
- Declaration files (`.d.ts`) awareness.
- DefinitelyTyped / `@types/*` packages.
- Ambient declarations (awareness).

### 12. Async and promises

- Typing async functions: `Promise<T>`.
- Typing API responses.
- `unknown` for external data, then validate/narrow.
- Runtime validation libraries awareness (Zod, Yup).

### 13. Working with JavaScript code

- Migrating JS to TS incrementally.
- `allowJs` and `checkJs` (awareness).
- Handling untyped third-party libraries.
- `@ts-ignore` / `@ts-expect-error` (use sparingly).

### 14. Advanced topics (awareness)

- Mapped types.
- Conditional types.
- Template literal types.
- `keyof`, `typeof`, indexed access types.
- `satisfies` operator.
- Type inference with `infer` (awareness).

### 15. Best practices

- Enable `strict` mode.
- Avoid `any`; use `unknown` and narrow.
- Model domain with discriminated unions.
- Keep types close to the data they describe.
- Prefer readable types over clever types.
- Validate external data at runtime.
- Use type aliases for unions and complex shapes.
- Export public types for reuse.

## Common pitfalls

- Using `any` to silence errors.
- Assuming types validate runtime data.
- Overusing enums when literal unions are simpler.
- Complex generic types that hurt readability.
- Forgetting `null`/`undefined` cases.
- Type assertions (`as`) hiding real mismatches.

## Practice projects

- Convert a small JavaScript Node project to TypeScript.
- Typed CLI that parses JSON config.
- Typed REST API client with response models.
- Discriminated union for state machine (loading/success/error).
- Generic repository/service interface.

## Checklist

- [ ] Can configure a basic `tsconfig.json`.
- [ ] Can type functions, objects, arrays, and Promises.
- [ ] Can use interfaces and type aliases appropriately.
- [ ] Can narrow `unknown` safely.
- [ ] Can use generics for reusable code.
- [ ] Can model states with discriminated unions.
- [ ] Can use common utility types.
- [ ] Can work with typed npm packages.

---

> [← JavaScript](JavaScript.md) | [↑ FDE Index](README_old.md) | [Data Structure →](Data%20Structure.md)
