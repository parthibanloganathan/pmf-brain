# The PMF Engine (Superhuman / Rahul Vohra)

## The core diagnostic

Ask actual users: **"How would you feel if you could no longer use [product]?"**

- Very disappointed
- Somewhat disappointed
- Not disappointed
- N/A — I no longer use it

**Threshold: 40%+ "very disappointed" = PMF signal.** Below 40% the engine isn't running; above, you have a real wedge to build into a product.

## The engine

```
   ┌── narrow on HXC ──┐
   │                   ▼
   │             segment users by
   │             "very disappointed"
   │                   │
   │                   ▼
   │           study what they love,
   │             what their use case is,
   │              what their job is
   │                   │
   │                   ▼
   │       double down on what HXCs love
   │       fix what makes "somewhat" not "very"
   │                   │
   ▲                   │
   └───── re-measure ──┘
```

The whole game is identifying the **High Expectation Customer (HXC)** — the most discerning user in the segment that you delight today — and building the product the HXC wants more of.

## How to operate it in this repo

1. **Segment** real users (from calls + product analytics) into the four buckets above.
2. **Profile the "very disappointed"** as concretely as possible — title, company size, market dynamics, what triggered the search, what they used before, why they switched. This profile becomes `products/<slug>/personas/hxc-*.md`.
3. **Extract their JTBD** using the JTBD framework (`framework/jtbd.md`). What progress are they making that your product enables?
4. **Find the "would-be very disappointed"** — somewhat-disappointed users who look like HXCs but lack one specific thing. That thing is your roadmap.
5. **Update `products/<slug>/icp.md`** with the HXC profile. ICP narrows as evidence accrues.

## Anti-patterns

- Measuring PMF on aggregate (mixing HXCs with random trialists). Filter first.
- Building for "somewhat disappointed" users in a segment unlike your HXC — they pull the product in directions that dilute it.
- Treating PMF as a one-time gate. It's an engine that runs continuously and decays.

## When to invoke this framework

- A call surfaces a passionate user → check whether they look like the HXC profile.
- A call surfaces a lukewarm user → diagnose: wrong segment, or somewhat-disappointed within the right segment?
- ICP confusion ("are we for enterprise or for early-stage startups?") → re-run the segmentation and look at what very-disappointed users have in common.

See also: `framework/jtbd.md`, `framework/icp-canvas.md`.
