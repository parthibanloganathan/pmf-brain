# pmf-brain

A markdown-first reasoning system for unlocking product-market fit, designed to be driven by AI coding agents (Claude Code, Codex, or anything that reads markdown).

You drop in customer call transcripts, experiment results, and loose notes. The system extracts structured signal through a curated set of PMF frameworks — Superhuman engine, Jobs-to-be-Done, ICP/value-prop canvas — and accrues knowledge into per-product files that compound over time.

Everything is plain markdown. There's no database, no UI, no special tooling. The agent reads files, writes files, and asks you when judgement is needed.

## Why

PMF is found by accumulating evidence and reasoning over it. Most teams lose this evidence in scattered Notion docs, Slack threads, and meeting recordings nobody re-watches. This repo gives you and your agents a single shared brain that:

- Turns every customer call into structured signal (JTBD forces, pains, language, objections, ICP signals)
- Tracks beliefs with evidence on both sides, confidence levels, and history
- Treats hypotheses and experiments as first-class artifacts with pre-committed decision criteria
- Surfaces contradictions instead of overwriting them silently
- Works the same way across Claude Code and Codex because the contracts live in plain markdown

## Quick tour

- `framework/` — PMF frameworks + output templates (product-agnostic, shared across all products)
- `skills/` — Workflows that read inputs and write to the brain
- `products/<slug>/` — Per-product accrued knowledge: ICP, beliefs, hypotheses, personas, language, objections, plus that product's calls and experiments
- `products/_template/` — Skeleton copied when scaffolding a new product
- `journal/` — Cross-product strategic thinking that isn't tied to a product yet

## Getting started

```bash
git clone https://github.com/parthibanloganathan/pmf-brain.git
cd pmf-brain

# Spin up your first product
cp -r products/_template products/your-product-slug
# Edit products/your-product-slug/overview.md
```

Then open the repo in Claude Code or Codex. Both will read `AGENTS.md` / `CLAUDE.md` and route inputs to the right skill automatically.

### Examples of what you can throw at it

- "Here's a Fireflies transcript from my call with Acme Co" *(paste or path)* → `intake-call`
- A `.docx` file from Fireflies → `intake-call`
- "We ran the open-opp framing test, got 11 replies / 3 pilots from 50 sends" → `run-experiment` (result mode)
- "What do we believe about <product>'s ICP right now?" → `pmf-status` (read-only)
- "I'm exploring a new market: AI sales coaching" → `new-product` to scaffold

## How extraction stays consistent across agents

Three layers of contract enforce identical output shape regardless of which agent runs the skill:

1. **The dispatch table** in `AGENTS.md` / `CLAUDE.md` routes inputs to skills based on signal patterns.
2. **Skill files** (`skills/*.md`) have strict frontmatter (`inputs:`, `mutates:`, `reads:`) and numbered steps.
3. **Output templates** in `framework/templates/` define the exact shape of every artifact (call notes, beliefs, hypotheses, experiments).

This is the trick that makes the system reliable: agents don't invent shape, they fill in templates.

## The frameworks baked in

| Framework | Purpose | File |
|---|---|---|
| Superhuman PMF engine | The 40%-very-disappointed measurement loop + HXC profiling | `framework/pmf-engine.md` |
| Jobs to be Done | Forces of progress, switch interview structure, job stories | `framework/jtbd.md` |
| ICP / value-prop canvas | Sharpens who and what-they-get over time | `framework/icp-canvas.md` |
| Hypothesis-driven experiments | Pre-committed decision criteria, belief-delta discipline | `framework/experiment-method.md` |

You can edit these. They're just markdown. The system gets sharper as you adapt them to your product.

## Privacy & hygiene

Customer names, deal sizes, and verbatim quotes accrue in `products/<slug>/` files. **Don't push your private fork to a public remote.** A typical setup: this repo is public; your working repo (with real customer data) is a separate private clone.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

Issues and PRs welcome, especially:

- New framework lenses (e.g., Lenny Rachitsky's signal templates, Christensen disruption theory)
- New skills (e.g., a `qbr-prep` skill that synthesizes a quarterly review)
- Sharper extraction prompts in the existing skills
- New input-format adapters (e.g., Gong, Granola, Otter)

Improvements to wording, structure, and template fields are also welcome — the bar is "makes the lens or output sharper without forcing a workflow change."

## Inspiration & credits

- The Superhuman PMF playbook by Rahul Vohra
- *Competing Against Luck* (Christensen / Hall / Dillon / Duncan) on JTBD
- Bob Moesta's switch interview method
- The general Vercel / Anthropic ethos that the right abstraction beats the slick UI
