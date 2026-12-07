---
name: clean-code
description: Writes and refactors code for flat control flow, precise domain naming, minimal abstractions, and behavioral test coverage without altering project architecture. Use when implementing features, untangling nested logic, removing speculative boilerplate, or writing maintainable tests that serve as executable specs.
---

# Clean Code

## Scope

Preserve existing directory layouts, frameworks, and architectural boundaries. Exclude macro-architectural migrations and throwaway scripts.

## Workflow

1. Inspect context and conventions: read surrounding modules and existing tests to match naming patterns, error conventions, and abstraction depth before editing.
2. Flatten control flow: invert conditional checks into top-level guard clauses, cap indentation at 2 levels, and split boolean mode flags into dedicated functions or explicit option objects.
3. Simplify abstractions and semantics: inline single-implementation interfaces, pass-through wrappers, and premature helpers; rename vague identifiers to domain-specific nouns and verb-noun actions; extract complex predicates into named booleans.
4. Separate pure logic from I/O: isolate deterministic data transformations from network, database, or filesystem side effects locally without introducing cross-layer boilerplate.
5. Add executable behavioral tests: pair non-trivial behavioral changes with automated tests asserting observable outcomes across happy paths, edge cases, and invalid boundaries rather than mocking private internals.
6. Verify parity: confirm original behavior and edge cases remain intact, remove dead code or placeholder comments, and run available typechecks, linters, and tests.

## Rules

- Abstraction threshold: keep implementations concrete until 3 distinct call sites share identical business semantics; never wrap single implementations in interfaces or factories.
- Naming precision: ban generic identifiers (`data`, `info`, `item`, `temp`, `handle`, `manager`, `utils`, `helper`) and comments that restate code mechanics.
- Error handling: fail fast with explicit errors or typed states at invalid boundaries; avoid silent fallbacks, swallowed exceptions, or ambiguous `null` returns.
- Completeness: deliver runnable code without `TODO`, `FIXME`, or stubbed blocks.

## Examples

- Control flow: Bad: `if (user) { if (user.active) { charge(user); } }` -> Good: `if (!user?.active) return; charge(user);`
- Boolean flag: Bad: `saveUser(user, true)` -> Good: `createUser(user)` and `updateUser(user)`
- Premature abstraction: Bad: defining `IPriceCalculator` for 1 local formula -> Good: calling `calculateTotalPrice(items)` directly
