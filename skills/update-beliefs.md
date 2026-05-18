---
skill: update-beliefs
purpose: Manual reconciliation of conflicting or stale beliefs. Use when intake-call has flagged contradictions that need user judgment, or during quarterly review.
inputs:
  - product_slug (required)
  - scope (optional: "all", "high-confidence only", specific belief IDs)
mutates:
  - products/<slug>/beliefs.md  (after user confirmation)
reads:
  - products/<slug>/beliefs.md
  - products/<slug>/{hypotheses,icp,jtbd}.md
  - products/<slug>/calls/  (for citations)
  - products/<slug>/experiments/  (for results that should have applied)
---

# update-beliefs

`intake-call` and `run-experiment` propose belief deltas in their natural flow. This skill exists for **explicit user-driven reconciliation** — when contradictions have accumulated, when a belief feels stale, or during a structured review.

## When to invoke

- User explicitly asks: "review our beliefs", "what's out of date?", "I think B-005 is wrong now."
- A call note's "Belief deltas" section flagged a high-confidence contradiction that needs human judgment.
- Quarterly cadence — every 8–12 weeks, review the whole list.
- After a major event (lost a flagship deal, new product launch, ICP pivot) that likely invalidates several beliefs.

## Steps

1. Read full `beliefs.md` for the product.
2. For each belief in scope:
   - Count Evidence for / Evidence against entries.
   - Find the freshest evidence (which call or experiment).
   - Check whether the belief has been reviewed in the last 90 days (look at `Last reviewed:` field).
3. Bucket each belief into one of:
   - **Hold** — confidence is appropriate, evidence is fresh, no action.
   - **Reinforce** — confidence should go up given accumulated for-evidence.
   - **Weaken** — disconfirming evidence exists; demote confidence.
   - **Retire** — no longer applies; mark `status: retired` with the reason.
   - **Supersede** — replaced by a sharper belief; mark `superseded-by: B-NNN`.
4. Present the bucketed list to the user. For non-trivial changes, ASK confirmation per belief.
5. Apply approved changes. Update `Last reviewed:` to today on every reviewed belief, regardless of whether it changed.
6. If beliefs were retired, propose new hypotheses to test in their place (hand off to `propose-experiment`).

## Hard rules

- **Never delete a belief.** Retire instead. History matters for understanding why we changed course.
- **Don't auto-promote.** Confidence promotion requires explicit user OK.
- **Cite evidence for every change.** Every confidence shift links to specific call notes or experiments.
- **Update `Last reviewed:`** on every belief touched, even if status didn't change.

## Output

A summary of the review:

- N beliefs reviewed
- N held, N reinforced, N weakened, N retired, N superseded
- Specific changes applied (with citations)
- Implied next steps: new hypotheses to test, beliefs needing fresh evidence
