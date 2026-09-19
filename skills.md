# Curated Agent Skills Playbook

Skills enforce repeatable engineering habits. Use the **Core Stack** on every applicable task, and pull in **Complementary Skills** by SDLC stage.

## 1. Core Stack (Mandatory Baseline)

| Skill | Source | What It Enforces | When to Invoke |
| :--- | :--- | :--- | :--- |
| **`grill-me`** (`grilling`) | Matt Pocock | Relentless pre-code interview that resolves ambiguous requirements, edge cases, and non-goals before a single line is written. | Project initiation, new features, architectural changes. |
| **`ponytail`** | Dietrich Gebert (`DietrichGebert/ponytail`) | "Laziest senior developer" 7-step ladder: kill unnecessary features, reuse existing code, prefer stdlib/native features, avoid new deps. | Before adding any dependency, helper, abstraction, or UI widget. |
| **`design-taste-frontend`** | Tasteskill (v2.5) | Anti-slop UI engineering: restrained layout systems, real visual hierarchy, purposeful motion, and browser-verified polish. | Any landing page, web app, dashboard, or frontend component. |

## 2. Recommended Complementary Skills

### Discovery, Specs & Docs
- **`domain-modeling`** *(Matt Pocock)* — Defines core terminology in `CONTEXT.md` and records structural decisions in `docs/adr/` so domain language stays consistent across sessions.
- **`to-spec`** *(Matt Pocock)* — Converts clarified requirements into verifiable specifications with explicit scope and acceptance criteria.
- **`to-tickets`** *(Matt Pocock)* — Breaks specs into small, vertical, testable work items instead of horizontal layer tasks.
- **`grill-with-docs`** *(Matt Pocock)* — Interrogates a proposed plan directly against existing repo docs and `CONTEXT.md` to catch contradictions early.
- **`writing-for-agents`** *(Matt Pocock)* — Keeps `AGENTS.md`, `CLAUDE.md`, and custom `SKILL.md` files lean, high-signal, and free of context bloat or duplicated rules.

### Architecture, Build & Debugging
- **`improve-codebase-architecture`** / **`codebase-design`** *(Matt Pocock)* — Audits module seams and refactors shallow wrappers into deep modules with clean boundaries.
- **`tdd`** *(Matt Pocock)* — Enforces red-green-refactor vertical slices so behavior is verified first and public interfaces stay ergonomic.
- **`diagnosing-bugs`** *(Matt Pocock)* — Hypothesis-driven root-cause investigation loop; prevents blind trial-and-error edits.
- **`prototype`** *(Matt Pocock)* — Builds fast, isolated throwaway spikes to validate risky state models or library behavior before committing to production code.

### Review, Delivery & UI Upgrades
- **`code-review`** *(Matt Pocock)* — Dual-axis review checking changes against both coding **Standards** and the originating **Spec**.
- **`split-to-prs`** — Slices oversized diffs or feature branches into small, atomic, reviewable PRs.
- **`babysit`** — Iterates on PR feedback, merge conflicts, and failing CI checks until green.
- **`handoff`** *(Matt Pocock)* — Produces crisp session state summaries when pausing work or handing off to another agent/human.
- **`redesign-existing-projects`** — Audits existing UIs for generic AI patterns and upgrades typography, spacing, and hierarchy without breaking behavior.

## 3. Recommended Workflow Sequence

```text
Idea / Prompt
  │
  ├─► grill-me (+ grill-with-docs if repo exists)
  ├─► domain-modeling + to-spec (+ to-tickets)
  ├─► ponytail (strip bloat, check stdlib/codebase reuse)
  ├─► design-taste-frontend (if building UI)
  ├─► tdd + improve-codebase-architecture (build & refine seams)
  └─► code-review -> split-to-prs -> babysit (ship clean)
```

## 4. Setup Reference

- **Matt Pocock skills**: run `setup-matt-pocock-skills` once per repository to configure `docs/agents/` (issue tracker, domain doc layout, and triage vocabulary).
- **Ponytail**: install globally or per project via the skills CLI:
  ```sh
  npx skills add DietrichGebert/ponytail --skill ponytail
  ```
- **Rule of thumb**: never load every skill into always-on context. Keep `AGENTS.md` lean and trigger each skill only at the stage where it earns its tokens.
