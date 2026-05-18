---
skill: pmf-status
purpose: Read-only snapshot of where a product stands relative to PMF. Synthesizes ICP, beliefs, hypotheses, experiments, and recent calls into a single status read.
inputs:
  - product_slug (required)
  - depth (optional: "summary" | "detailed" — default summary)
mutates: nothing
reads:
  - everything under products/<slug>/
  - framework/pmf-engine.md
---

# pmf-status

Read-only. Produces a structured snapshot. Useful for orienting at the start of a session, for sharing context with a new agent or human, or for forcing yourself to articulate the current bet.

## When to invoke

- User asks "where are we on PMF?" / "what do we know?" / "what's the state of <product>?"
- Beginning of a strategic planning session.
- Before making a roadmap or pricing decision.
- Onboarding a new advisor / agent / collaborator.

## Steps

1. Read the product's full state directory.
2. Compute:
   - **HXC clarity** — how well-defined is the HXC? Look at `icp.md` + `personas/`. Score: clear / fuzzy / unknown.
   - **Wedge clarity** — what's the entry-point use case? Score: validated / hypothesized / unclear.
   - **Belief distribution** — count beliefs by confidence: how many high, medium, low?
   - **Hypothesis pipeline** — count open / testing / confirmed / refuted.
   - **Recent activity** — N calls in last 30 days, N experiments running.
   - **Top blockers** — beliefs flagged with implications + "open tests" that haven't been resolved.
3. Produce a status report (see output shape below).

## Output shape

```markdown
# <Product> PMF Status — <date>

## Headline
One paragraph. Where are we vs. PMF, in plain English. Cite the strongest evidence and the biggest unknown.

## HXC clarity: <clear | fuzzy | unknown>
- Who they are (firmographic + role)
- What job they hire us for
- Why they pick us specifically (the unfair advantage)
- Confidence in this profile and what would sharpen it

## Wedge clarity: <validated | hypothesized | unclear>
- The wedge use case
- Conversion evidence (or lack of it)
- Pricing model for the wedge

## Beliefs (N total)
- High confidence: N
- Medium-high: N
- Medium: N
- Low: N
- The 3–5 most load-bearing beliefs, listed by ID + headline

## Open hypotheses (N total)
- The top 3 unresolved hypotheses by information value
- Linked experiments and status

## Recent signal (last 30 days)
- N calls; trend in JTBD/ICP signals
- N experiments; results that moved beliefs

## Biggest unknowns
- 2–4 things we don't know that would most change behavior

## Recommended next moves
- Drawn from "Implications" fields in load-bearing beliefs + propose-experiment heuristics
```

## Hard rules

- **Never mutate.** This skill only reads. If the user asks to change something, hand off to the right write-skill.
- **Cite everything.** Every claim links to a belief, hypothesis, call, or experiment.
- **Surface gaps honestly.** If the HXC is fuzzy, say so. The point isn't to make the status look good.
