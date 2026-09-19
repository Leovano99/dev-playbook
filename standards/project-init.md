# Project Initiation Checklist

Run this sequence before writing feature code in any new repository.

## Phase 1: Clarify & Lock Scope

1. **Interrogate requirements**: run `grill-me` to surface edge cases, non-goals, failure modes, and hard constraints.
2. **Write a crisp spec** (for multi-part projects): use `to-spec` to capture scope, acceptance criteria, and out-of-scope boundaries.
3. **Establish domain vocabulary**: create `CONTEXT.md` at the repo root defining core terms, invariants, and external boundaries. Record major structural choices as short ADRs under `docs/adr/`.

## Phase 2: Minimal Stack & Architecture

4. **Run the Ponytail check**: justify every runtime dependency. Prefer stdlib, native platform APIs, and boring, proven tools over trendy wrappers.
5. **Define the composition root and layers**: map where Domain, Application/Ports, Adapters, and Infrastructure live (sized to the project—no empty enterprise folders).
6. **Mount SSOT agent instructions**: add `AGENTS.md` (and symlink `CLAUDE.md -> AGENTS.md` if needed) pointing to project `CONTEXT.md`, commands, and standards without duplicating prose.

## Phase 3: Quality Gates (Day One)

Configure and verify these locally and in CI before building features:

- [ ] **Formatter** (e.g., Prettier, `gofmt`, `ruff format`, `rustfmt`)
- [ ] **Linter & Static Analysis** (strict rules enabled; no silent disables)
- [ ] **Type Checker** (strict mode: TypeScript `strict: true`, `mypy`/`pyright`, etc.)
- [ ] **Test Runner** (fast unit command + isolated integration command)
- [ ] **CI Pipeline** running format check, lint, typecheck, and tests on every push/PR
- [ ] **Pre-commit / local check script** (`check` or `verify` command documented in `package.json` / `Makefile`)

## Phase 4: Hygiene & First Vertical Slice

7. **Secrets & environment validation**:
   - Commit `.env.example` with safe placeholder keys.
   - Ignore `.env*` secret files in `.gitignore`.
   - Validate required env vars at startup with a typed schema so misconfigurations fail fast.
8. **Baseline docs**: add a concise `README.md` covering setup, exact run/test commands, and architecture overview.
9. **Ship one tracer bullet**: build one thin end-to-end vertical slice (input -> boundary validation -> use case -> persistence/output -> test) to prove the toolchain, architecture seams, and CI pipeline work together before scaling out features.
