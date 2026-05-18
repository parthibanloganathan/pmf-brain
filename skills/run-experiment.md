---
skill: run-experiment
purpose: Either set up a new experiment record, or record a result against an existing one and update beliefs accordingly.
inputs:
  - product_slug (required)
  - mode: "setup" | "result" (infer from context; ASK if ambiguous)
  - hypothesis_id (for setup) OR experiment_id (for result)
mutates:
  - products/<slug>/experiments/EXP-NNN-<slug>.md     (create or update)
  - products/<slug>/hypotheses.md                      (update status when result lands)
  - products/<slug>/beliefs.md                         (apply belief delta from result)
reads:
  - framework/experiment-method.md
  - framework/templates/experiment.md
  - products/<slug>/{hypotheses,beliefs}.md
---

# run-experiment

Two modes. They share files but have different flows.

## Mode 1: setup — record a new experiment

### When to invoke
User describes an experiment they want to run, OR `propose-experiment` produced a candidate they're committing to.

### Steps
1. Confirm `product_slug` and the `hypothesis_id` being tested. If the hypothesis doesn't exist yet, create it first via the hypothesis template — don't run an experiment without a hypothesis on file.
2. Read `framework/experiment-method.md` for design discipline.
3. Read `framework/templates/experiment.md` for output shape.
4. Assign next `EXP-NNN` (zero-padded, monotonic).
5. Fill the template:
   - Decision criteria **first** — what result confirms, refutes, is inconclusive.
   - Sample size and time window **before** running.
   - Prediction (your prior) explicitly.
6. Write the file with `status: planned`.
7. Add the experiment to the linked hypothesis's "Open test" section.
8. Summarize for the user: experiment ID, the decision criteria, the timeline.

## Mode 2: result — record outcome and apply belief delta

### When to invoke
User reports results from a planned (or unplanned) experiment.

### Steps
1. Find the experiment file. If it doesn't exist (unplanned experiment), create it retroactively but FLAG this — unplanned experiments often lack pre-committed decision criteria, which means the result is weaker evidence.
2. Read the experiment file. Compare actual outcome to decision criteria.
3. Fill the "Result" section:
   - Outcome vs decision criteria (concrete numbers).
   - Surprises (anything not predicted).
   - Belief delta (explicit: which beliefs change, by how much).
4. Update the linked hypothesis's status:
   - Met "confirms" criteria → `status: confirmed` + promote to belief in `beliefs.md` (ASK before promoting).
   - Met "refutes" criteria → `status: refuted` + retire.
   - Inconclusive → `status: inconclusive` + suggest redesign.
5. Apply belief delta to `beliefs.md`:
   - Reinforce existing belief → add to Evidence for, possibly bump confidence.
   - Contradict existing belief → add to Evidence against, possibly demote.
   - Promote hypothesis to new belief → ASK first, then create with appropriate confidence.
6. Mark experiment `status: complete`, set `completed:` date.
7. Summarize for the user: result, belief changes, suggested next experiment.

## Hard rules

- **Never apply a belief promotion without explicit user OK.** Promotions are high-stakes; the user is the final filter.
- **Don't fabricate decision criteria post-hoc.** If the experiment ran without them, say so — the result is weaker evidence.
- **Honor pre-committed sample sizes.** Don't recommend stopping early because numbers look good.
- **Surface follow-ups proactively.** A clean result usually implies a sharper next experiment.

## Failure modes

- Treating a single-arm test as decisive. Single-arm tests measure absolute level, not framing/audience effects.
- Ignoring the guardrail metric (a positive primary metric with broken guardrail is often a false win).
- Stacking too many variables. If the experiment changed multiple things, the result is uninterpretable — say so.
