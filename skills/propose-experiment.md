---
skill: propose-experiment
purpose: Given the current state of beliefs, hypotheses, and recent calls, propose the next most-valuable experiment(s) to run.
inputs:
  - product_slug (required)
  - constraint (optional: "budget < $500", "must run in 2 weeks", "focus on positioning")
mutates:
  - products/<slug>/hypotheses.md  (may add new hypothesis if a proposed experiment requires one)
  - products/<slug>/experiments/EXP-NNN-<slug>.md  (writes proposal as status: planned only after user confirms)
reads:
  - products/<slug>/{beliefs,hypotheses,icp}.md
  - products/<slug>/calls/  (recent N calls for fresh signal)
  - framework/experiment-method.md
---

# propose-experiment

This skill produces ranked experiment proposals, not commitments. The user picks which to run.

## When to invoke

- User asks "what should we test next?"
- After a cluster of calls reveals a new hypothesis worth testing.
- After a result lands and implies a follow-up experiment.
- During quarterly planning.

## Steps

1. Read current `beliefs.md` and `hypotheses.md` for the product.
2. Scan recent call notes (last 10–20) for hypotheses raised in "Belief deltas" sections that haven't yet been registered.
3. Identify candidate experiments. For each, derive:
   - **The belief it would update** (and current confidence on that belief).
   - **The hypothesis being tested.**
   - **Decision criteria** (what result confirms / refutes).
   - **Cost** (rough $ and time).
   - **Information value** — how much does the answer change behavior?
4. Rank by **information value / cost**. Highest first.
5. Present 2–4 ranked candidates to the user with a one-line case for each.
6. After user picks, hand off to `run-experiment` (setup mode) for the chosen one.

## Information value heuristic

An experiment has high information value when:
- It tests a `confidence: medium-high` belief that's load-bearing — if it flips, a lot changes.
- It's *decisive* — the result actually causes a different action.
- It's *cheap relative to commitment* — testing for $300 beats committing $30k.
- It tests something multiple recent calls have hinted at — converging signal.

Low information value when:
- It tests something already at `confidence: high` with no contradicting evidence.
- The result wouldn't change what we do regardless.
- It restates a previously-run experiment with no design improvement.

## Output

A ranked list, each entry of the form:

> **Proposed EXP — <one-line title>**
> Tests: H-NNN (or new hypothesis: "...")
> Decision criteria: <X confirms; Y refutes>
> Cost: ~$N, ~N days
> Why now: <converging signal / load-bearing belief / etc.>
> Risk if wrong: <what happens if we run it badly>

After user picks: invoke `run-experiment` (setup mode).
