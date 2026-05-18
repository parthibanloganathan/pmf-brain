# Experiment Template

Use this shape for every file in `products/<slug>/experiments/`. Filename: `EXP-NNN-<slug>.md`.

---

```markdown
---
id: EXP-012
title: Loss-aversion framing vs acquisition framing for sales-leader outbound
status: planned                # planned | running | complete | abandoned
hypothesis: H-009
owner: founder
started: 2026-01-20            # null until run
completed: null
cost_usd: 600                  # expected or actual
related:
  - belief: B-005
  - belief: B-007
---

## Hypothesis under test

Copy the if/then/because from [H-009](../hypotheses.md#h-009).

## Prediction

Written *before* running. ~60% chance of confirmation; expected lift 1.5x–3x in reply→pilot conversion.

## Design

- **Variable:** Outbound opener framing — loss-aversion (variant A) vs acquisition (variant B).
- **Audience:** Sales leaders (VP Sales / CRO) at 100 matched accounts, split 50/50.
- **Holdouts:** None — head-to-head, not vs control.
- **Channel:** Personal cold email from founder, two-step sequence.
- **Sample size committed in advance:** 50 per arm.
- **Time window:** Sends complete by 2026-01-27; results read 2026-02-10 (two weeks for replies + pilot booking).
- **Primary metric:** Reply → pilot-call-booked conversion.
- **Guardrails:** Reply rate floor — if variant gets <5% reply rate, treat as audience-broken, not framing-broken.

## Run log

- 2026-01-20: 50 sends per variant complete.
- 2026-01-23: First 8 replies in. Texture so far: loss-aversion framing gets more curiosity, acquisition gets more objections.
- (etc.)

## Result

Filled in after the window closes. Not before.

- **Outcome (vs decision criteria):** [numbers vs the threshold]
- **Surprises:** [what you didn't predict]
- **Belief delta:**
  - Confirms / refutes / inconclusive on H-009
  - Updates B-005 (champion identity belief) — direction and magnitude

## Follow-ups

- Next experiment(s) implied by the result.
- New hypotheses surfaced.
```

---

## When to abandon mid-run

- The audience or design is broken in a way that makes the result uninterpretable. Abandon, document why, redesign.
- Don't abandon because numbers look bad partway through — that's the point of pre-committing the window.
