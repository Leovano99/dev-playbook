# dev-playbook

Personal Single Source of Truth (SSOT) for project initiation, coding standards, architecture boundaries, and AI agent workflows.

Every file here exists to prevent over-engineering, architectural drift, and generic AI boilerplate across new and existing repositories.

## Repository Layout

```text
.
├── AGENTS.md                        # Always-loaded agent entrypoint and hard invariants
├── README.md                        # Repo overview, adoption guide, and workflow loop
├── skills.md                        # Core and recommended agent skills playbook
└── standards/
    ├── clean-code.md                # Clean Code, DRY, error handling, and performance rules
    ├── clean-architecture.md        # Dependency Rule, layer boundaries, and module seams
    └── project-init.md              # New project initiation checklist and quality gates
```

## Adopting This SSOT in a New Project

Keep one authoritative source instead of letting per-repo copies drift:

1. **Copy or template** this directory into a new repo, or mount it via `git submodule` / shared template repo.
2. **Expose one agent root file**: use [`AGENTS.md`](AGENTS.md) as the canonical entrypoint. If a tool strictly requires `CLAUDE.md`, symlink it rather than duplicating content:
   ```sh
   ln -s AGENTS.md CLAUDE.md
   ```
3. **Add project-specific context separately**: keep domain terminology in `CONTEXT.md` and architecture decisions in `docs/adr/` instead of bloating `AGENTS.md`.
4. **Run the init checklist**: walk through [`standards/project-init.md`](standards/project-init.md) before writing application code.

## Default Engineering Loop

1. **Clarify** — Run `grill-me` (and `to-spec` for non-trivial work) to lock scope and edge cases.
2. **Minimize** — Walk the `ponytail` ladder before adding packages, files, or abstractions.
3. **Architect** — Place business rules in the inner domain/use-case layers; keep frameworks at the edge.
4. **Build** — Implement in tight `tdd` vertical slices following Clean Code and DRY.
5. **Verify & Review** — Pass typecheck, lint, tests, and dual-axis `code-review` (standards + spec).
