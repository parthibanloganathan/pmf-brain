# Belief Template

Use this shape for every entry in `products/<slug>/beliefs.md`. Append new beliefs at the bottom. Update existing ones in place.

---

```markdown
## B-007 — Champions need internal ammunition to mobilize budget

- **Status:** active                  <!-- active | retired | superseded-by:B-NNN -->
- **Confidence:** medium-high         <!-- low | medium | medium-high | high -->
- **First proposed:** 2026-01-12
- **Last reviewed:** 2026-01-15

### Statement

Single-paragraph claim. Be precise. A belief is something you'd argue for in a meeting.

In this product, even when the champion is conceptually bought in, the pilot stalls unless we hand them a forwardable artifact (signal list, business case slide, ROI math) they can use to internally sell to the economic buyer.

### Evidence for

- [2026-01-12 Alex Rivera call](calls/2026-01-12-alex-rivera.md) — Alex literally asked for the full signals list to "internally sell" the purchase, worrying that without it the conversation would sound like "for $18k, they'll just tell us who connected."
- [2026-01-14 Jordan Lee call](calls/2026-01-14-jordan-lee.md) — Jordan's framing: "you're not finding somebody who has enough pain and enough of a vested interest in the end result that they will push it through."

### Evidence against

(None yet. Add disconfirming evidence here as it arrives. Don't delete it.)

### Implications

- Discovery deck needs a champion-facing one-pager.
- Pricing page or proposal needs an internal-business-case section with ROI math.
- Pilot conversion plays should include "what do you need from us to internally sell this?"

### Open tests

- [EXP-NNN](experiments/EXP-NNN-champion-toolkit.md) — measuring whether providing a champion toolkit at the end of stage-2 raises pilot conversion.
```

---

## Confidence ladder

- **low** — One data point, or contradicted by other evidence. Treat as a hypothesis you're choosing to act on.
- **medium** — Multiple data points, no strong disconfirmation. Stable enough to plan against.
- **medium-high** — Many data points, pattern is robust across call types. Will act on this even when stakes are high.
- **high** — This is load-bearing. Disconfirming a `high` belief should trigger a re-plan. Promote with explicit user OK only.

## When to promote / demote

- Promote on **3+ independent confirmations** with no disconfirming evidence, OR a successful experiment with pre-committed criteria.
- Demote on **1 strong disconfirming experiment**, or **3+ pieces of disconfirming evidence** from different sources.
- Retire when the belief no longer applies (e.g., product changed). Don't delete — mark `status: retired` with the reason.
