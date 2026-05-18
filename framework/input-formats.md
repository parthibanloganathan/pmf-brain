# Input Formats

How to recognize what the user just dropped, set `source` + `fidelity` correctly, and normalize to the internal shape.

## Format detection

| Format | How to recognize | How to read | `source` | `fidelity` |
|---|---|---|---|---|
| **Fathom transcript paste** | Lines like `MM:SS - Speaker (Org)\n  Text`. May contain `ACTION ITEM:`, `SCREEN SHARING:`, `WATCH: https://fathom.video/...` markers. | Read directly from message. Strip action-item annotations into the "Action items" section. | `fathom-paste` | `high` |
| **Fathom share URL** | URL like `https://fathom.video/share/...` or `https://fathom.video/calls/...`. | Use the Fathom MCP tool: `get_recording_by_url` → `get_meeting_transcript` (recording_id). | `fathom-url` | `high` |
| **Fireflies `.docx`** | File extension `.docx`. Inside: `MM:SS\nSpeaker\nText` blocks. Footer "Transcribed by https://fireflies.ai/". | Unzip the docx, extract `word/document.xml`, strip XML tags, keep paragraphs. (See script below.) | `fireflies-docx` | `high` |
| **Fireflies URL or MCP** | URL like `https://app.fireflies.ai/view/...` or user references a Fireflies meeting. | Use the Fireflies MCP tools (`fireflies_get_transcript`, etc.) when available. | `fireflies-mcp` | `high` |
| **Notion paste/export** | Notion-style block IDs, page metadata, callout blocks, or user mentions "from my Notion notes". | Strip Notion metadata. Treat as summary unless it contains verbatim quoted passages. | `notion-export` | `medium` |
| **Loose notes from memory** | User typed bullet points or prose like "Notes from my call with X yesterday: …". No timestamps, no speaker labels. | Accept as-is. Mark fidelity low. Do NOT extract verbatim language. | `loose-notes` | `low` |
| **Raw paste, format unclear** | Couldn't classify with the rules above. | ASK: "Is this a verbatim transcript or your notes?" Set fidelity from the answer. | depends | depends |

## The fidelity contract

- `high` — Verbatim transcript (Fathom/Fireflies/Zoom/manual stenography). Customer language extracts are real quotes.
- `medium` — Edited/cleaned-up record. Speaker attributions are reliable but phrasing may be paraphrased. Extract language sparingly; mark direct quotes only when unambiguously quoted.
- `low` — Your own notes. Paraphrase-grade. **Do not extract verbatim language** — it pollutes the phrase bank.

The phrase bank (`products/<slug>/language.md`) only accepts `fidelity: high` (or `medium` with explicit quote marks in the source). This is enforced by `intake-call`.

## Normalization target

Every input format collapses to this internal shape before extraction:

```yaml
participants:
  - name: Sam Chen
    org: Acme
    role: founder
  - name: Alex Rivera
    org: <prospect company>
    role: champion
segments:
  - t: "00:07"
    speaker: Alex Rivera
    text: "Hey, thanks for jumping on."
  - t: "00:09"
    speaker: Sam Chen
    text: "Of course. Let's get into it."
metadata:
  duration_min: 27
  recording_url: <if known>
  date: 2026-01-15
```

The skill `intake-call` produces this shape internally, then runs extraction on it.

## Helper: extracting text from a Fireflies .docx

```bash
unzip -p path/to/file.docx word/document.xml | python3 -c "
import sys, re
data = sys.stdin.read()
text = re.sub(r'<w:p[^>]*>', '\n', data)
text = re.sub(r'<w:tab[^/]*/>', '\t', text)
text = re.sub(r'<w:br[^/]*/>', '\n', text)
text = re.sub(r'<[^>]+>', '', text)
text = text.replace('&amp;', '&').replace('&lt;', '<').replace('&gt;', '>').replace('&quot;', '\"').replace('&apos;', \"'\")
print(text)
"
```

This works for any Word-format docx (Fireflies, manually exported Zoom transcripts, etc.).
