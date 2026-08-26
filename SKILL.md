---
name: skill-based-architecture
description: >
  This skill should be used when the user asks to "organize the project rules",
  "clean up scattered documentation", "把规则迁移到 skills 目录", "优化 skill 路由",
  "提高 description 命中率", or "减少薄壳重复维护".
  Activate when a SKILL.md is too large, rules are duplicated across agent entry
  files, task routing or trigger_examples miss natural user language, or
  templates / thin shells / validation scripts need drift-resistant maintenance.
---

# Skill-Based Architecture

Restructure oversized single-file Skills or scattered project rules into a well-organized Skill directory. Builds on the official minimal Agent Skill contract (`name` + `description`) and kicks in when a single small `SKILL.md` is no longer enough.

## When to Use

- A single SKILL.md exceeds ~150 lines, mixing rules, workflows, and background material
- Project rules are scattered across `AGENTS.md`, `CLAUDE.md`, `CODEX.md`, `.cursor/rules/`, `.claude/`, etc.
- User explicitly requests Skill-based architecture or rule consolidation

## When NOT to Use

- Temporary repos with no durable instruction or task-routing need
- Teams with a working documentation system that do not want to migrate
- Do not force structured folders onto a small project; an explicit SBA request
  may still materialize a complete direct `SKILL.md` carrier

## Progressive Rigor

Grow only under pressure. The materializer derives **Single-file**,
**Folder-light**, or **Full/broad** internally from target evidence; users do
not select a tier, profile, capability pack, or install mode. `routing.yaml`,
Task Execution, Task Closure, maintenance checks, and each harness surface need
their own routing/loading/ownership pressure. **Split by abstraction (骨架/肉)**
when content tangles invariant design theory with current-code facts: abstract
theory → `architecture/`, code maps → `references/`, house style →
`conventions/`, per-module landmines → `gotchas/` (methodology stays in
`rules/`). Downgrade when content shrinks. Details:
[references/progressive-rigor.md](references/progressive-rigor.md).

## Evidence-Selected Structure

```text
# direct
skills/<name>/SKILL.md

# folder-light or broad: only admitted owners/directories
skills/<name>/{SKILL.md,rules/,workflows/,references/,scripts/}
# routing.yaml appears only when route data has an independent owner
# root/tool entry and registration surfaces appear only for proven readers
```

Existing root entries are preserved. Emitted routed entries use a generated
`routing.yaml` bootstrap; direct entries point to the sole `SKILL.md` procedure.
Cursor registration exists only when Cursor is detected, declared, currently
used, or explicitly requested. See [REFERENCE.md](REFERENCE.md) for sources.

## Core Principles

The 17 design principles — single concise entry, one skill folder, rules ≠ flows, routing.yaml as source, harness surfaces follow readers, progressive rigor, description as coarse activation, gotchas are highest-value, progressive disclosure, task execution + closure, durable-record rule, self-maintenance, activation over storage, token efficiency, rationalizations table, response discipline, proof claims stay separated — live in [references/core-principles.md](references/core-principles.md). Load them when a design decision needs the invariant.

## Common Pitfalls

The 10 recorded failure modes — missing admitted harness surface, wrong routing carrier, vague description, stored-but-inert, lost completion responsibility, project-specific records, no SessionStart hook, route skipping, missing Task Anchor, imagined-pain engineering — live in [references/common-pitfalls.md](references/common-pitfalls.md).

## Content Classification

| Content type — tier by **abstraction**: 骨架 (architecture/workflows/rules = invariant theory) vs 肉 (conventions/gotchas/references = current-code facts) · [split playbook](references/skeleton-flesh-split.md) | Target | Kind |
|---|---|---|
| Abstract design theory — layering/contract/orchestration/transaction **principles**, the "why" (**NOT** the module map) | `architecture/` | 骨架 |
| Code maps + background — module tree, dir layout, source index, build/env notes | `references/` | 肉 |
| House style — naming, paths, commands, formats, must/never conventions | `conventions/` | 肉 |
| Code-coupled landmines (symptom → cause → fix), split only by independently routed module | `gotchas/` (selecting `gotchas/index.md` only after multi-file pressure) | 肉 |
| Step-by-step task procedures (process theory) | `workflows/` | 骨架 |
| Prompts/reports/docs · editor config (thin shells) | `docs/` · `.cursor/` `.claude/` | — |

## Multi-Skill & Composition

**Multi-skill repos** — see [references/multi-skill-routing.md](references/multi-skill-routing.md) (operating + fission + coexistence). For **invoking other skills** from your workflows (embedded / serial / subagent delegation), see [references/skill-composition.md](references/skill-composition.md) + starter [templates/skill/workflows/invoke-skill.md.example](templates/skill/workflows/invoke-skill.md.example).

## Resources

- [WORKFLOW.md](WORKFLOW.md) — Migration procedure (Quick Start + 9 phases + Downstream Upgrade)
- [REFERENCE.md](REFERENCE.md) + [references/](references/) — Templates, decision guides, anti-patterns, troubleshooting, self-hosting routing source
- [TEMPLATES-GUIDE.md](TEMPLATES-GUIDE.md) — Starter templates + meta-workflow templates
- [EXAMPLES.md](EXAMPLES.md) + [examples/](examples/) — behavior failures + before/after scenarios
