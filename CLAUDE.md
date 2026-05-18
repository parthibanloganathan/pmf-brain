# Agent Operating Guide

This repo is a PMF reasoning system. You'll be invoked to ingest new information about a product, update accrued knowledge, and reason about PMF state.

**Identical content lives in `CLAUDE.md`.** Whichever file your runtime loads, the instructions are the same.

---

## Step 1 — Classify the input before doing anything

| Signal in the user's message / dropped file                                  | Skill to invoke                       |
|------------------------------------------------------------------------------|---------------------------------------|
| Dialogue with speaker labels + timestamps (Fathom/Fireflies/Zoom paste)      | `skills/intake-call.md`               |
| A `.docx`/`.txt`/`.md` file path that looks like a transcript                 | `skills/intake-call.md`               |
| "Notes from my call with X" or a paraphrased summary of a customer convo     | `skills/intake-call.md` (fidelity: low) |
| Experiment result, A/B numbers, "we ran X and got Y"                          | `skills/run-experiment.md`            |
| New experiment idea, "we should test X"                                       | `skills/propose-experiment.md`        |
| "Where are we on PMF?" / "What do we know about X?" / status questions        | `skills/pmf-status.md` (read-only)    |
| Loose strategic thinking not tied to a product yet                            | append to `journal/YYYY-MM-DD-<topic>.md` |
| Manual reconciliation of conflicting beliefs                                  | `skills/update-beliefs.md`            |
| "Spin up a new product exploration: <name>"                                   | `skills/new-product.md`               |

If multiple rows match, ASK which. If product slug is ambiguous, ASK.

## Step 2 — Read the relevant skill file before acting

Every skill has a strict frontmatter contract (`inputs:`, `mutates:`) and a numbered step list. Follow it exactly. Skills exist precisely so that Claude and Codex produce identical output shapes.

## Step 3 — Read the relevant template before writing

Output shapes live in `framework/templates/`:

- `call-note.md` — used by `intake-call`
- `belief.md` — used when adding/updating entries in `products/<slug>/beliefs.md`
- `hypothesis.md` — used in `products/<slug>/hypotheses.md`
- `experiment.md` — used in `products/<slug>/experiments/EXP-NNN-*.md`

Never invent fields. If a field doesn't apply (e.g., no JTBD for an advisor call), omit it or mark `n/a`.

---

## Hard rules

1. **Never write to `products/*/beliefs.md` or `*/hypotheses.md` by hand.** Go through a skill that proposes the diff, surfaces contradictions, and asks before overwriting `confidence: high` entries.
2. **Never extract verbatim customer language from `fidelity: low` inputs.** Loose notes are paraphrase-grade; treating them as quotes pollutes the phrase bank.
3. **Always set `source` and `fidelity` on every call note.** See `framework/input-formats.md` for the rubric.
4. **If product slug is ambiguous, ASK.** Don't guess. You may *propose* a slug for an unknown product, but wait for confirmation.
5. **If a new piece of evidence contradicts a `confidence: high` belief, ASK before flipping it.** Update "Evidence against" first; promote/demote only with user OK.
6. **Convert relative dates** ("yesterday", "two days ago") to absolute dates using today's date from the context. Use the repo's current-date context, not your training data.
7. **IDs are monotonically increasing**, zero-padded to 3 digits: `B-001`, `H-001`, `EXP-001`. Don't reuse retired IDs.
8. **Always link related artifacts** via the `related:` frontmatter array — call notes ↔ beliefs ↔ hypotheses ↔ experiments. The graph is how reasoning compounds.

---

## Product slug resolution

- Direct mention in user message ("for acme", "in dinner-ai") → use that slug.
- Strong inferential signal (product name appears repeatedly in transcript, only one product exists in repo) → propose + confirm.
- Multi-product repo with no signal → ASK.
- Slug is missing entirely → offer to run `new-product`.

## When information conflicts

1. Surface the contradiction explicitly in your summary to the user.
2. Note which piece of evidence is newer + higher fidelity.
3. **Propose** the update; do not silently apply it to high-confidence beliefs.
4. Demoted beliefs go to the "Evidence against" section of the relevant belief, not the trash. History matters.

## Repo map (one-liners)

- `framework/pmf-engine.md` — Rahul Vohra's 40% engine + high-expectation customer methodology
- `framework/jtbd.md` — JTBD forces (push/pull/anxiety/habit) + switch interview structure
- `framework/icp-canvas.md` — ICP / value-prop canvas template + how to fill it
- `framework/experiment-method.md` — Hypothesis-driven experiment doctrine
- `framework/input-formats.md` — How to recognize Fireflies/Fathom/Notion/loose-notes inputs
- `framework/glossary.md` — Shared terms (HXC, JTBD force, belief, ICP, wedge)
- `framework/templates/` — Output shapes for every artifact type
- `skills/*.md` — Workflow contracts
- `products/<slug>/` — Per-product accrued state
- `products/_template/` — Skeleton for new product explorations
- `journal/` — Cross-product loose thinking

When in doubt, read the framework files first. They define the lens.
