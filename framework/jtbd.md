# Jobs to be Done (JTBD)

People don't buy products. They hire products to make progress on a job. The job is stable; the solutions change.

## The forces of progress

For any switch from incumbent → new product, four forces act on the buyer:

```
      PUSH of the current situation     →    PULL of the new solution
       (what's broken, what hurts)         (what becomes possible)

  ─────────────────────────────────────────────────────────────────
                              SWITCH
  ─────────────────────────────────────────────────────────────────

      HABIT of the current situation    ←    ANXIETY about the new
       (inertia, "it's fine")              (cost, risk, change effort)
```

A switch happens when **(push + pull) > (habit + anxiety)**.

- **Push** is usually the most powerful — discomfort with the current state.
- **Pull** sells the dream — but rarely overcomes habit on its own.
- **Habit** is the silent killer — "we already have something that kind of works."
- **Anxiety** is procurement, integration, "what if it doesn't work."

## Job stories (not user stories)

> When [situation], I want to [motivation], so I can [outcome].

Example (generic illustration):
> When I'm responsible for hitting a quarterly target, I want to know which prospects are already buying signals I can act on, so I can focus my limited team on the highest-probability opportunities rather than guessing.

Job stories have no user persona by design — they isolate the job from who-happens-to-be-doing-it. Personas come later, once the job is clear.

## The switch interview (Clayton Christensen / Bob Moesta)

A 6-question pattern for any discovery call where a customer has already switched (or chosen not to):

1. **The first thought** — When did you first think about looking for a new solution?
2. **The event** — What pushed you over the line to actually start looking?
3. **The shortlist** — What did you evaluate? Why those?
4. **The hesitation** — What almost stopped you?
5. **The hire** — Why did you ultimately pick what you picked?
6. **The progress** — What's different now? What progress are you making that you weren't before?

This is the structure to extract from customer calls when `call_type: discovery` or `call_type: customer-success`.

## How to capture JTBD in this repo

- `products/<slug>/jtbd.md` — Ranked list of jobs the product is hired for, with evidence.
- Each call note's "JTBD signals" section captures forces observed in that conversation.
- Each belief about a job ("Buyers hire us when X happens") lives in `beliefs.md` with citations.

## Anti-patterns

- Conflating the job with the feature. ("They want a connection-tracking tool" — no, they want to intercept deals they wouldn't otherwise see.)
- Asking "what features would you want?" — extracts wishlist, not job. Ask about progress instead.
- Treating personas as primary. Jobs are primary; personas are clusters of people doing the same job in similar contexts.

## When to invoke

- New discovery call → extract all four forces.
- Lost-deal retro → the loss tells you anxiety + habit were too strong, or pull was insufficient.
- ICP confusion → cluster customers by job, not by industry.
