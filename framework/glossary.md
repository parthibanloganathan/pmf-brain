# Glossary

Shared vocabulary. When a skill mentions "HXC" or "belief delta," the meaning here is canonical.

## Frameworks

- **HXC (High Expectation Customer)** — The most discerning user inside the segment you delight today. The whole product is built for them. (Source: Rahul Vohra / Superhuman.)
- **JTBD (Jobs to be Done)** — The progress a buyer is trying to make. Stable over time; product solutions change. The "job" is what you're hired for.
- **Forces of progress** — The four vectors acting on every switch decision: push, pull, anxiety, habit. See `framework/jtbd.md`.
- **Switch interview** — A 6-question discovery pattern for buyers who already chose (or didn't). See `framework/jtbd.md`.
- **PMF engine** — The continuous loop of: measure "very disappointed" %, narrow on HXC, build what HXCs love, re-measure. See `framework/pmf-engine.md`.
- **ICP (Ideal Customer Profile)** — The shape of the company that should buy. Narrows with evidence.
- **Wedge** — The specific use case that gets you in the door. Not the full product, just the entry point that proves value.
- **Value prop** — Job + pain removed + gain created + the unfair reason it's *you*.

## Repo concepts

- **Belief** — A claim about the world we currently hold, with confidence and evidence on both sides. Lives in `products/<slug>/beliefs.md`. ID format: `B-001`.
- **Hypothesis** — A testable, not-yet-believed claim that we plan to investigate. Lives in `products/<slug>/hypotheses.md`. ID format: `H-001`. Becomes a belief once tested.
- **Experiment** — A bounded test of a hypothesis with pre-committed decision criteria. Lives in `products/<slug>/experiments/EXP-001-*.md`.
- **Call note** — Structured extraction from a single conversation. Lives in `products/<slug>/calls/YYYY-MM-DD-<counterparty>.md`.
- **Belief delta** — The explicit change to one or more beliefs that a new piece of evidence implies. Recorded in the source artifact (call note or experiment) and applied to `beliefs.md` via a skill.
- **Phrase bank** — `products/<slug>/language.md`. Verbatim customer quotes with attribution and tags. Used to ground positioning and copy in real language. Only accepts `fidelity: high` material.
- **Source** / **fidelity** — Metadata on every call note marking how the input was captured. See `framework/input-formats.md`.

## Roles in B2B sales (distinguish carefully)

- **Economic buyer** — Has budget authority. Often a VP, CRO, or CEO.
- **Champion** — The person inside the account selling on your behalf. Has skin in the game.
- **User** — Will actually use the product day-to-day.
- **Blocker** — Procurement, security, or a peer who can stop the deal without owning it.
- **Mobilizer** (CEB / Challenger sale term) — The champion-equivalent who can actually drive change inside the org. A champion who's not a mobilizer is decorative.

Track these as separate personas in `products/<slug>/personas/`.

## Call types

- `discovery` — First substantive conversation with a prospect. Use switch-interview structure if they've already evaluated alternatives.
- `sales-followup` — Mid-funnel call (sizing, pricing, demo follow-up). Focus on objections, pricing reactions, champion mobilization signals.
- `customer-success` — Existing customer call. Focus on value realized, expansion signal, churn risk.
- `lost-deal-retro` — Post-loss conversation. The loss tells you anxiety + habit were too strong or pull insufficient.
- `advisor` — Peer or advisor giving strategic feedback. Focus on belief deltas + hypotheses, not customer language.
- `cold-feedback` — Random user input you didn't solicit. Treat as one signal, not a pattern.

Each call type triggers a different extraction lens in `intake-call`.

## States

- **Open** (hypothesis) — Not yet tested or decided.
- **Confirmed** / **Refuted** — Hypothesis became a belief (either direction).
- **Inconclusive** — Experiment ran, signal was ambiguous. Often calls for a better-designed retest.
- **Retired** — Belief was once held, no longer applies. Kept for history, marked retired.
