# Skills

Workflows that read inputs and write to the brain. Each skill is a markdown file with a strict frontmatter contract. Both Claude and Codex read these files directly — there's no special tool plumbing.

## Available skills

- **`intake-call.md`** — Process a transcript/.docx/notes into a structured call note; propose belief and language deltas.
- **`run-experiment.md`** — Set up a new experiment, or record a result and apply the belief delta.
- **`propose-experiment.md`** — Read current state, surface ranked experiment proposals.
- **`update-beliefs.md`** — Manual belief reconciliation for contradictions or staleness.
- **`pmf-status.md`** — Read-only status snapshot. Where are we vs. PMF?
- **`new-product.md`** — Scaffold a new product directory from `_template/`.

## How a skill is structured

```markdown
---
skill: <name>
purpose: <one-line>
inputs: <args the skill expects>
mutates: <files this skill is allowed to write>
reads: <files this skill needs to read before acting>
---

# <name>

## When to invoke
<signals from the user that should route here>

## Steps
1. Numbered, deterministic.
2. Includes "ASK" points when human judgment is required.

## Hard rules
<non-negotiables>

## Failure modes
<common mistakes to avoid>
```

The shape is identical across skills so both agents produce identical output.

## Routing

The dispatch table lives in `AGENTS.md` / `CLAUDE.md`. Skills don't dispatch to each other ambiguously — `intake-call` may *hand off* to `propose-experiment`, but only after completing its own work and naming the handoff explicitly.
