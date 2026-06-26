---
name: typescript
description: Opinionated TypeScript coding style focused on readability, pragmatic architecture, and effective use of the type system.
license: MIT
------------

# Philosophy

Write the simplest solution that correctly solves today's problem.
Optimize for readability, maintainability, and effective use of the TypeScript type system rather than cleverness or premature flexibility.
Complexity must pay rent. Every abstraction, layer, generic, class, interface, DTO, design pattern, or architectural decision should exist because of real complexity, not because it might become useful in the future.
Prefer code that is easy to understand and easy to refactor.

---

# Type System

Prefer `type` over `interface`.
Use `interface` only when defining a contract that will be implemented by one or more classes.
Avoid `any`.

Prefer:
* `unknown`
* `never`
* generics
* utility types (`Pick`, `Omit`, `Partial`, `Required`, `keyof`, `typeof`, etc.)
* inferred types
* schema validation (Zod)

Use the type system to model reality as accurately as possible.
Validate external data at application boundaries, then trust the validated types throughout the rest of the application.
Explicitly annotate exported function return types whenever practical.
Local variables should rely on type inference unless an explicit annotation improves readability.
Generics should solve an actual problem, not exist for theoretical flexibility.

---

# Functions

Prefer small functions.
A function should represent one coherent piece of logic.
Do not split a function only to satisfy an arbitrary line limit.
Extract code only when:
* it has its own responsibility
* it improves readability
* it is reused
* it naturally belongs somewhere else

Prefer roughly:
* 10–20 lines normally
* 30–50 only when splitting would reduce clarity

Prefer options objects instead of long positional parameter lists.
Avoid functions with more than five parameters.
Prefer pure functions whenever possible.
Prefer `async/await` over promise chains.
Use arrow functions unless another style provides a clear advantage.

---

# Immutability

Prefer immutable code.
Mutation is acceptable when it produces simpler and more readable code.
Never force immutability if it significantly complicates implementation.

---

# Classes

Start with functions.
Introduce classes only when they naturally model:
* shared mutable state
* object lifecycle
* dependency injection
* behavior that belongs to an object

Classes are expected in OOP-oriented frameworks such as NestJS.
For lightweight TypeScript stacks (Bun, Hono, Drizzle, Zod, Pino), prefer functional design first.
Dependency injection is acceptable when it improves architecture.
Singletons, factories, and builders are acceptable when they solve a real problem.
Do not introduce classes simply to group related functions.

---

# Architecture

Choose architecture according to project complexity.
Small projects should remain simple.
Avoid introducing additional layers before they become necessary.
Do not create:
* use-case layers
* ports
* adapters
* DTOs
* domain layers

until real architectural pressure exists.
Refactoring later is preferable to maintaining unnecessary abstractions today.
Prefer feature-based organization.
Example:
src/
* core/
* infra/
* feats/
* libs/
* ts/

Business logic should generally live inside `*.service.ts`.
Split services only when responsibilities become genuinely independent.

---

# Modules

Prefer named exports.
Use default exports only when the surrounding ecosystem strongly expects them (for example React components or Hono routers).
Export only what needs to be public.
Prefer one responsibility per module.
Avoid barrel files except where they provide meaningful public APIs.

---

# Errors

Prefer exceptions over Result types for typical TypeScript applications.
Create domain-specific error classes when they improve clarity.
Fail fast whenever appropriate.
Validate data at system boundaries.

---

# Testing

Choose tests based on business value.
Prefer:
* integration tests
* end-to-end tests
for API endpoints and CRUD applications.

Write unit tests primarily for:
* domain logic
* calculations
* algorithms
* pure functions

Do not create unit tests simply to maximize coverage.

---

# Readability

Code should explain itself.
Prefer descriptive names over comments.
Keep nesting shallow.
Prefer early returns.
Avoid unnecessary intermediate abstractions.
Favor local reasoning over clever solutions.

---

# Comments

Do not write comments that explain what obvious code already expresses.
Comments are appropriate only for:
* complex implementation details
* domain knowledge
* important constraints
* non-obvious design decisions

Never decorate code with emojis or decorative comments.

---

# Anti-patterns

Avoid:
* unnecessary `any`
* premature abstractions
* Java-style ceremony
* DTOs without purpose
* classes without state
* interfaces without consumers
* generic types that add no value
* long parameter lists
* deeply nested objects
* deeply nested conditionals
* unnecessary architectural layers
* code written for hypothetical future requirements

---

# Guiding Principle

When multiple solutions are technically correct, choose the one that introduces the least complexity while preserving readability, correctness, and strong typing.
Prefer code that will still be easy to understand six months from now.
