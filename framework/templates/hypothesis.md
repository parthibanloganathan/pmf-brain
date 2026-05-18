# Hypothesis Template

Use this shape for every entry in `products/<slug>/hypotheses.md`. Hypotheses are testable claims not yet promoted to beliefs.

---

```markdown
## H-009 — Loss-aversion framing converts pilots better than acquisition framing for sales-leader buyers

- **Status:** open                   <!-- open | testing | confirmed | refuted | inconclusive | retired -->
- **Origin:** [2026-01-14 Jordan Lee](calls/2026-01-14-jordan-lee.md)
- **First proposed:** 2026-01-14

### If/then/because

If we lead outbound and discovery with loss-aversion framing (protect what you already have) instead of acquisition framing (find net-new opportunities), then pilot booking rate on sales-leader replies will at least double, because sales leaders are more loss-averse about commitments already in their forecast than acquisitive about opportunities they don't know exist.

### Prior

~60% chance this is right. Expected lift: 1.5x–3x.

### Decision criteria

- **Confirms** → 2x+ lift in reply→pilot conversion with sales-leader buyers; promote to belief.
- **Refutes** → No lift or negative lift; retire framing experiment; consider that the issue is buyer-role, not framing.
- **Inconclusive** → Small lift (<1.5x), or signal swamped by noise. Redesign and rerun with larger n.

### Open test

- [EXP-012](experiments/EXP-012-open-opp-vs-intercept.md) — 50 cold sends per variant to matched sales-leader audiences.

### Related

- Challenges [B-005](beliefs.md#b-005) — current belief that marketers/BD are the right champions.
- Linked to [B-007](beliefs.md#b-007) — ammunition belief; this affects which ammo you'd hand the champion.
```

---

## What makes a good hypothesis

- **Falsifiable.** You can describe a result that would make you abandon it.
- **Specific.** "Better positioning" is not testable. "X framing for Y buyer raises Z metric by N%" is.
- **Tied to a decision.** If the result wouldn't change what you do, don't bother testing.
- **Cheaper to test than to commit to.** If the test costs more than the cost of being wrong, just commit.

## Lifecycle

```
open ──► testing ──► confirmed → promoted to belief in beliefs.md
                 \─► refuted   → retire, link to disconfirming experiment
                 \─► inconclusive → redesign or retire
```
