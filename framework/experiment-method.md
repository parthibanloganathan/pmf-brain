# Experiment Method

Every experiment is a one-bit decision: does this belief survive contact with reality, or not?

## The shape of an experiment

```
HYPOTHESIS ──► PREDICTION ──► DESIGN ──► RUN ──► RESULT ──► BELIEF DELTA
```

Each box has rules.

### Hypothesis

A testable, falsifiable statement. Format:

> If [we change X], then [Y will happen], because [Z is true].

Bad: "Switching positioning will help."
Good: "If we lead outbound with 'open-opp protection' instead of 'competitor intercept', then pilot booking rate on sales-leader replies will at least double, because sales leaders are more loss-averse about deals already in their pipeline than acquisitive about deals they don't know exist."

### Prediction

Before running, write your prior. *"~60% chance this works, with a lift between 1.5x and 3x."* Recording predictions is what makes the experiment honest — you can't post-hoc rationalize a "we kind of knew it" result.

### Design

- **Decision criteria first.** What result would cause you to flip the belief? What result would reinforce it? What result is inconclusive?
- **Smallest viable test.** $300 ≪ $3000 ≪ $30000. Whichever cheapest variant produces a clean signal.
- **Single variable.** If you change two things at once, you can't attribute the result.
- **Pre-commit the sample size / time window.** Otherwise you stop when the numbers look good (selection bias).

### Run

Capture what actually happened, including divergence from the plan. Mid-run deviations are themselves data.

### Result

Three sections:

- **Outcome** — raw numbers + how they compare to the decision criteria.
- **Surprises** — anything you didn't predict (often the most valuable output).
- **Belief delta** — explicit: which beliefs/hypotheses change, by how much.

## How experiments live in this repo

- `products/<slug>/experiments/EXP-NNN-<slug>.md` — one file per experiment.
- `products/<slug>/hypotheses.md` — the registry of open hypotheses with links to the experiments that test them.
- `products/<slug>/beliefs.md` — receives the belief delta after a result lands.

Use `framework/templates/experiment.md` as the source of truth for shape.

## When to run an experiment vs. just ask

Ask (run a call) when:
- You don't know what the buyer would say.
- Qualitative texture matters more than measurement.
- The cost of being wrong is reversible.

Experiment when:
- You have a falsifiable belief and a clear decision tied to it.
- Quantitative measurement is the only way to disambiguate.
- The decision is large enough to justify the design cost.

Don't run an experiment to "see what happens." That's a phishing expedition. Form the hypothesis first.

## Anti-patterns

- Running an experiment without writing the decision criteria. ("We'll know it when we see it" → confirmation bias guaranteed.)
- HiPPO veto on disconfirming results. If you flip the belief on bad news but not on good news, you're not learning.
- Stacking unrelated changes ("new copy + new audience + new offer") — the result is uninterpretable.
- Endless "more data" extensions. Pre-commit the window; honor it.

## When to invoke

- A hypothesis emerges from a call → check whether it's experiment-worthy → if yes, `propose-experiment` to draft the design.
- An experiment run is ready to record results → `run-experiment` skill captures the result and the belief delta.
- A belief has been challenged twice with conflicting evidence → run an experiment to break the tie.
