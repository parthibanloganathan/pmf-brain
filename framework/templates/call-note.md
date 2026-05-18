# Call Note Template

Use this shape for every file in `products/<slug>/calls/`. Filename: `YYYY-MM-DD-<counterparty-slug>.md`.

Sections marked **conditional** are filled based on `call_type`. See the matrix below.

---

```markdown
---
date: 2026-01-15
counterparty: Jordan Lee
counterparty_org: Stellar Advisors
counterparty_role: founder / advisor
call_type: advisor             # discovery | sales-followup | customer-success | lost-deal-retro | advisor | cold-feedback
source: fathom-paste           # fireflies-docx | fathom-paste | fathom-url | fireflies-mcp | notion-export | loose-notes | memory
fidelity: high                 # high | medium | low
recording: https://fathom.video/share/...
duration_min: 32
participants:
  - Sam Chen (Acme, founder)
  - Jordan Lee (Stellar Advisors, founder)
deal_stage: n/a                # discovery | demo | sizing | pilot-negotiation | closed-won | closed-lost | n/a
related:
  - hypothesis: H-001
  - belief: B-005
  - call: 2026-01-12-alex-rivera
tags: [pmf, icp, positioning, champion-problem]
---

## TL;DR

One paragraph. What was discussed, what was learned, what changed in the brain.

## Context

Why this call happened. What was open going in. (Optional — skip if the title makes it obvious.)

## JTBD signals    <!-- conditional: discovery, customer-success, lost-deal-retro -->

- **Push:** What the buyer wants to escape from. With timestamp link.
- **Pull:** What they're moving toward.
- **Anxiety:** What's blocking them.
- **Habit:** What they'd rather keep doing.

## Pains raised    <!-- conditional: discovery, sales-followup, customer-success, lost-deal-retro -->

- Verbatim or near-verbatim pain statements with a timestamp deep link.

## Objections     <!-- conditional: sales-followup, lost-deal-retro, sometimes discovery -->

- Each stated reason for hesitation, with timestamp link and a short note on which force it represents (anxiety / habit).

## Customer language    <!-- conditional: high-fidelity only; skip on fidelity: low -->

Verbatim quotes that go into the phrase bank.

- > "by the time we hear about it, the contract's already signed" — Alex Rivera, 24:36
  Tags: [positioning, value-prop, deal-exclusion]

## ICP signals    <!-- conditional: discovery, sales-followup, customer-success -->

Concrete evidence about who this is and isn't. Title, segment, market dynamics, what they have in common with other wins/losses.

## Strategic insights    <!-- conditional: advisor, cold-feedback -->

Non-customer-extracted observations: hypotheses, contradictions to existing beliefs, sharp framings. Use this section instead of JTBD/Pains/Language for advisor calls.

## Belief deltas

This is the most important section. Be explicit.

- **Reinforces B-007:** Champions need internal ammunition to mobilize budget — Alex asked verbatim for a signals list "to internally sell."
- **Challenges B-004:** Default champion may be wrong; advisor suggests targeting a different buyer role with higher mobilization authority.
- **New hypothesis proposed (H-009):** Reframing the value prop around loss-aversion converts pilots better than the current acquisition-oriented framing for sales-leader buyers.

## Action items

- [ ] Owner: action. Optional due date.

## Open questions

- Things you don't know yet that this call raised.

## Raw notes (optional)

Any inline scratch you want to keep. Skill output goes above the line; messy thinking goes below.
```

---

## Section matrix by `call_type`

| Section            | discovery | sales-followup | customer-success | lost-deal-retro | advisor | cold-feedback |
|--------------------|:---------:|:--------------:|:----------------:|:---------------:|:-------:|:-------------:|
| TL;DR              | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Context            | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| JTBD signals       | ✓ |   | ✓ | ✓ |   |   |
| Pains raised       | ✓ | ✓ | ✓ | ✓ |   | ✓ |
| Objections         | sometimes | ✓ |   | ✓ |   |   |
| Customer language  | ✓ if `fidelity: high` | ✓ if high | ✓ if high | ✓ if high |   | ✓ if high |
| ICP signals        | ✓ | ✓ | ✓ | ✓ |   |   |
| Strategic insights |   |   |   |   | ✓ | ✓ |
| Belief deltas      | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Action items       | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Open questions     | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Omit sections that don't apply. Don't pad.
