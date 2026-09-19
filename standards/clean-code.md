# Clean Code & DRY Standards

Rules for writing readable, maintainable, and fast code without speculative abstraction.

## 1. DRY Without Wrong Abstractions

- **Single authoritative source**: every business rule, validation schema, constant, and config value has one canonical definition. Other layers import or derive from it.
- **Same rule vs. accidental similarity**:
  - Extract immediately when two places enforce the *same* domain invariant (e.g., tax calculation, permission check, retry policy).
  - Wait for three occurrences (**Rule of Three**) before abstracting purely structural similarity across unrelated features.
- **No flag-driven mega-helpers**: if a shared function accumulates boolean parameters (`isAdmin`, `skipValidation`, `useLegacyFormat`) to satisfy divergent callers, split it back into focused functions or pass a clear strategy/config object.
- **Uniform variant handling**: replace repeated `if/else` or `switch` branches that perform the same shape of work with a lookup map, table, or shared pipeline.

## 2. Functions & Control Flow

- **One clear job per function**: if you need a blank line and a comment to explain "step 2" inside a function, extract a named helper.
- **Shallow nesting & early returns**: validate preconditions and failure states at the top via guard clauses so the main path stays flat.
- **Small parameter lists**: prefer <= 3 positional arguments. Group related inputs into a typed options/command object.
- **Explicit data flow**: avoid hidden global mutable state and unexpected parameter mutation; return new values or clearly document state transitions.

## 3. Naming & Type Discipline

- **Name for domain intent and units**: `sessionTimeoutMs`, `activeUsersById`, `parseInvoiceCsv`. Reject vague nouns (`data`, `info`, `item`, `helper`, `manager`, `utils`).
- **Boolean prefixes**: start predicates with `is`, `has`, `can`, `should` (positive phrasing, avoiding double negatives like `isNotDisabled`).
- **Make invalid states unrepresentable**: model mutually exclusive states with discriminated unions/enums instead of combinations of optional booleans (`isLoading` + `isError` + `data`).
- **Parse, don't validate**: parse untrusted inputs (HTTP payloads, env vars, CLI args, external APIs) at the boundary into narrow domain types once; trust those types internally.

## 4. Error Handling & Side Effects

- **Fail loudly**: surface contextual errors (`what failed` + `relevant IDs/context`) and preserve the original cause. Never catch and ignore errors or return silent `null`/`[]` on unexpected failure.
- **Isolate I/O from logic**: keep calculations, state transitions, and formatting pure. Push network calls, filesystem access, clock reads (`Date.now`), and randomness to explicit boundary dependencies so core logic stays deterministic and trivial to test.

## 5. Performance & Resource Hygiene

Get structural performance right on the first write; defer micro-optimizations until profiling justifies them.

- **Eliminate N+1 queries**: batch lookups or use joins/data-loaders instead of querying inside loops.
- **Bound work and memory**: paginate list queries, stream large files/payloads, set explicit timeouts and retry caps on every external call.
- **Minimize dependencies**: every package adds bundle weight, upgrade churn, and supply-chain surface. Use stdlib and platform features first.
- **Keep hot paths lean**: avoid repeated serialization, redundant deep clones, or blocking synchronous I/O inside request handlers.

## 6. Comments, Formatting & Dead Code

- **Explain *why*, not *what***: write comments for non-obvious invariants, protocol quirks, performance workarounds, and deliberate trade-offs.
- **Delete dead code immediately**: remove unused variables, unreachable branches, commented-out code, and obsolete feature flags. Version control preserves history.
- **Automated formatting**: never debate style manually—let the project formatter and linter enforce it.
