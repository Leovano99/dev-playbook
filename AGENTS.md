# Agent Engineering Standards (SSOT)

Follow these invariants on every task. Keep solutions minimal, modular, and verifiable.

## Core Invariants

### 1. Minimalism First (Ponytail Ladder)
Before writing new code or adding a dependency, check in order:
1. Does this feature need to exist?
2. Does a helper or pattern already exist in this codebase?
3. Does the language standard library or native platform handle it?
4. Does an already-installed dependency cover it?
5. Can it be solved cleanly in a few direct lines without a new abstraction?

Only build custom code or install a package when earlier steps fail.

### 2. Clean Architecture
- **Dependency Rule**: dependencies point strictly inward (`Frameworks & Drivers -> Interface Adapters -> Application -> Domain`).
- Keep business rules independent of HTTP frameworks, ORMs, databases, and UI libraries.
- Define ports (interfaces) in inner layers; implement adapters and DTO mapping at the outer boundary.
- Prefer **deep modules** (simple interface hiding real work) over shallow pass-through wrappers.

### 3. Clean Code & DRY
- Maintain a single authoritative owner for every domain rule, config, and invariant.
- Extract shared logic when callers share the same domain rule, or after three genuine repetitions (Rule of Three). Avoid premature abstractions held together by boolean flags.
- Write short, single-purpose functions with guard clauses and early returns.
- Validate untrusted data at system boundaries once; rely on strong internal types inside.
- Fail loudly with contextual errors; separate pure logic from I/O side effects.
- Comment *why* (trade-offs, invariants, constraints), never *what* the code already states.

### 4. Verification
- Run the project's typechecker, linter, formatter, and relevant tests after edits.
- Fix all reported failures before finishing; never skip or relax assertions to make checks pass.

## Reference Docs (Load on Demand)

- Writing or refactoring application code -> [`standards/clean-code.md`](standards/clean-code.md)
- Structuring modules, boundaries, or dependencies -> [`standards/clean-architecture.md`](standards/clean-architecture.md)
- Initializing a new repository or baseline setup -> [`standards/project-init.md`](standards/project-init.md)
- Selecting workflow skills for planning, UI, or review -> [`skills.md`](skills.md)
