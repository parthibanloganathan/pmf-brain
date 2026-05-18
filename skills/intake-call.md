---
skill: intake-call
purpose: Turn a raw conversation (transcript, .docx, loose notes) into a structured call note and propose updates to the product's accrued knowledge.
inputs:
  - product_slug (required; ASK if ambiguous)
  - transcript_source (paste, .docx path, URL, or loose notes)
mutates:
  - products/<slug>/calls/<date>-<counterparty>.md   (create)
  - products/<slug>/language.md                       (append phrases, fidelity: high only)
  - products/<slug>/objections.md                     (append)
  - products/<slug>/beliefs.md                        (propose deltas; ask before overwriting confidence: high)
  - products/<slug>/hypotheses.md                     (propose new hypotheses)
reads:
  - framework/input-formats.md
  - framework/templates/call-note.md
  - framework/jtbd.md, framework/icp-canvas.md, framework/pmf-engine.md
  - products/<slug>/{icp,beliefs,hypotheses,objections,language}.md
---

# intake-call

## When to invoke

User dropped any of:

- A transcript with speaker labels + timestamps (Fathom/Fireflies/Zoom).
- A `.docx` or similar file path pointing to a transcript.
- A Fathom/Fireflies URL.
- Loose notes from a conversation ("notes from my call with X").

If you're not sure whether the input is call-related, ASK: "Is this a conversation you want me to ingest?"

## Steps (execute in order)

1. **Identify format** using the table in `framework/input-formats.md`. Set `source` and `fidelity`.
   - If raw paste and format is ambiguous → ASK: "Is this a verbatim transcript or your notes?"
2. **Determine `product_slug`.**
   - Direct mention → use it.
   - One-product repo or strong inferential signal → propose + confirm.
   - Otherwise → ASK.
3. **Read the relevant files.** You need:
   - `framework/templates/call-note.md` (output shape)
   - `framework/glossary.md` (vocabulary)
   - Current state of `products/<slug>/{icp,beliefs,hypotheses,language,objections}.md` (to diff against)
4. **Normalize the transcript** to `{participants, segments: [{t, speaker, text}], metadata}`.
   - For Fireflies docx: use the `unzip + python` recipe in `framework/input-formats.md`.
   - For Fathom URL: use the Fathom MCP tools.
   - For loose notes: skip segments; use the prose directly.
5. **Classify `call_type`** using the rubric in `framework/glossary.md`. If ambiguous, ASK.
6. **Extract per the call-note template's section matrix** for the chosen `call_type`. Specifically:
   - `discovery` / `customer-success` / `lost-deal-retro` → fill JTBD signals using `framework/jtbd.md`.
   - `sales-followup` → focus on objections, pricing reactions, champion mobilization.
   - `advisor` / `cold-feedback` → use Strategic Insights section instead of JTBD/Language.
7. **Customer language extraction** — ONLY if `fidelity: high`. Pull verbatim quotes with timestamps. Tag each phrase with the value-prop axis it touches (`positioning`, `value-prop`, `objection`, `pain`, `outcome`).
8. **Diff against current beliefs**. For each existing belief:
   - Does this call reinforce it? Add to `Evidence for`.
   - Does this call contradict it? Add to `Evidence against`.
   - If a `confidence: high` belief is contradicted: **STOP and ASK** before changing its status.
9. **Propose belief deltas** in the call note's "Belief deltas" section. Be explicit about which beliefs are reinforced, challenged, or newly proposed.
10. **Write the call note** to `products/<slug>/calls/YYYY-MM-DD-<counterparty-slug>.md` (kebab-case the counterparty).
11. **Apply low-stakes deltas automatically:**
    - Appending to `language.md`, `objections.md`.
    - Adding `Evidence for` to existing beliefs.
    - Creating new low-confidence beliefs.
    - Drafting new hypotheses to `hypotheses.md`.
12. **Ask before applying high-stakes deltas:**
    - Demoting or retiring an existing belief.
    - Overwriting a `confidence: high` belief.
    - Promoting a hypothesis to a belief.
13. **Summarize for the user.** One paragraph: what was extracted, what changed, what needs review. Link the new call note path.

## Failure modes to avoid

- Inventing JTBD forces from thin evidence. If the call doesn't actually surface a push/pull/anxiety/habit, leave that bullet blank — don't make up plausible-sounding ones.
- Extracting "verbatim" language from `fidelity: low` notes. Don't.
- Silently overwriting an existing belief.
- Creating a new belief that duplicates an existing one. Search `beliefs.md` for related statements first.
- Forgetting to update `related:` frontmatter on linked artifacts.

## Output contract

A markdown file at the call-note path, populated per the section matrix in `framework/templates/call-note.md`, plus deltas applied to or proposed against the product's state files. Plus a user-facing summary message naming the new file and any open asks.
