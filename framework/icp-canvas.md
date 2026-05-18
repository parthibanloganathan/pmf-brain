# ICP / Value-Prop Canvas

The ICP is who. The value prop is what they get. Both narrow as evidence accrues — they should be tighter at month 6 than at month 1.

## The canvas

```
                  ┌─────────────────────────────────────────────┐
                  │                  ICP                        │
                  │  ┌──────────────────────────────────────┐   │
   FIRMOGRAPHIC ─►│  │ Company shape (size, segment, ARR,   │   │
                  │  │  growth stage, market intensity)     │   │
                  │  └──────────────────────────────────────┘   │
                  │  ┌──────────────────────────────────────┐   │
    TECHNOGRAPHIC ►│  │ Stack signals (tools they use,       │   │
                  │  │  data they have, integrations)       │   │
                  │  └──────────────────────────────────────┘   │
                  │  ┌──────────────────────────────────────┐   │
   TRIGGER ──────►│  │ What just changed that opened the    │   │
                  │  │  buying window (new hire, miss,      │   │
                  │  │  funding, competitive loss)          │   │
                  │  └──────────────────────────────────────┘   │
                  └─────────────────────────────────────────────┘
                                      ▲
                                      │ fit
                                      ▼
                  ┌─────────────────────────────────────────────┐
                  │                VALUE PROP                   │
                  │  ┌──────────────────────────────────────┐   │
   JOB ──────────►│  │ The job they hire you for             │   │
                  │  └──────────────────────────────────────┘   │
                  │  ┌──────────────────────────────────────┐   │
   PAIN ─────────►│  │ Pain you remove (their words)         │   │
                  │  └──────────────────────────────────────┘   │
                  │  ┌──────────────────────────────────────┐   │
   GAIN ─────────►│  │ Outcome you create (their words)      │   │
                  │  └──────────────────────────────────────┘   │
                  │  ┌──────────────────────────────────────┐   │
   UNFAIR ───────►│  │ Why you specifically (the wedge)      │   │
                  │  └──────────────────────────────────────┘   │
                  └─────────────────────────────────────────────┘
```

## How to fill it

For each section, the bar is **citable**. A claim in the ICP is grounded in a call note or experiment. Don't free-write — link.

- `products/<slug>/icp.md` holds the canvas in markdown form (one section per box).
- Every claim has a footnote citation: `[^c-2026-05-12-vinh]` pointing to a call note or `[^exp-007]` to an experiment.
- The file tracks history at the bottom — when the ICP narrowed, what evidence caused it.

## The ICP-buyer split

In B2B, the ICP (the company that should buy) and the buyer (the human inside it) are different objects. Track both:

- `products/<slug>/icp.md` — the company profile
- `products/<slug>/personas/<role>.md` — one file per buyer/user/champion persona

Common roles to track separately: economic buyer, champion, user, blocker. They have different jobs and different objections.

## When the ICP is wrong

Signals you're targeting the wrong ICP:

- Pilots stall in procurement repeatedly (anxiety force is structural, not solvable per-deal).
- Conceptual buy-in is universal but conversion is low (you're matching the job but not the buying window).
- Existing customers love it, but you can't repeat the win (the ICP is too narrow, or the trigger is hard to detect).

When you see these signals, the call note's "Belief deltas" section should flag an ICP review.

## Anti-patterns

- "Mid-market SaaS" is not an ICP. Add specificity: stage, market dynamics, what they're missing.
- ICP defined by who you wish would buy, not who actually does. Look at wins, not pipeline.
- One ICP for an entire roadmap. Different products inside the same company can have different ICPs.

## When to invoke

- A pattern of wins or losses suggests the ICP needs to narrow → re-fill the canvas.
- A new persona shows up in calls who looks nothing like your stated ICP → either expand it, or note that it's outside scope.
- Quarterly review of `products/<slug>/icp.md` against the last quarter's calls.
