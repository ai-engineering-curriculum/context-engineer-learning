# exercise-05: Context Slot Inventory For One App

**Estimated effort:** 2 hours

## Objective

Author the **one-page context slot inventory** for a specific application
you can read code for. Inventory every slot in the envelope; name the
owner of each slot today; name the gap this role fills. This is the
capstone artefact for mod-101 and it feeds directly into mod-102, mod-104,
mod-106, mod-108, mod-112, and project-101.

Chapter `06-context-slot-inventory-method.md` is the reference. Read it
end-to-end before starting.

## Prerequisites

- Chapters `01` (envelope slots) and `06` (method) read.
- Access to an application whose code you can actually read. If you do
  not have one, pick a small, public LLM example (an OpenAI cookbook
  example, a LangGraph starter app, a Claude Agent SDK example) and
  inventory that. Do not invent a hypothetical for this exercise — real
  code is the point.
- Exercise 04 toolchain working (you may need it to capture a payload).

## What to produce

A one-page markdown document, `notes/mod-101/slot-inventory-<app-slug>.md`,
containing exactly the three sections below. The page limit is real:
if it spans more than one printed page, you are writing a design doc,
not an inventory. Compress.

### 1. App header (5 lines)

- App name.
- One-sentence description of what it does for a user.
- LLM provider(s) + model id(s) in use on a representative call.
- How you captured the payload you inventoried (e.g., "`print(json.dumps(payload))`
  before the SDK call", "LangSmith trace dump", "Phoenix span export").
- Date of capture.

### 2. The slot table (12 rows)

| Slot | Content on one typical call | Source of truth | Owner today | Gap |
|------|-----------------------------|-----------------|-------------|-----|
| 1. System prompt | | | | |
| 2. User message | | | | |
| 3. Prior conversation turns | | | | |
| 4. Tool definitions | | | | |
| 5. Tool results | | | | |
| 6. Retrieved documents | | | | |
| 7. Memory state | | | | |
| 8. Few-shot exemplars | | | | |
| 9. Structured output schema | | | | |
| 10. Metadata (model, decoding, cache markers) | | | | |
| 11. Formatting (delimiters, order, section headers) | | | | |
| 12. Compression (summaries, pruning, truncation) | | | | |

Every row must be filled. If a slot is empty on this app, that is itself
a finding — write "none; no owner" in **Content** and **Owner**, and
describe the gap in the **Gap** column.

### 3. Gap paragraph (5 sentences)

A paragraph of at most five sentences that names:

- which slots have the biggest gap today,
- what this role would own on this app if hired for it tomorrow,
- which downstream modules (`mod-102`, `mod-104`, `mod-106`, `mod-108`,
  `mod-109`, `mod-110`, `mod-112`) address those gaps, and
- what the plausible first-order impact is (categorical, not numeric —
  "refusal-rate stability", "cache-hit cost reduction", "fewer silent
  misroutes"; do not invent metrics).

## Steps

1. **Pick the app.** One-line justification at the top of your scratch
   notes: why this app, and why you can read its code.
2. **Capture one payload.** Add a `print(json.dumps(request_body, default=str))`
   or equivalent trace dump before one LLM call. Save it. You cannot
   inventory what you have not seen on the wire.
3. **Walk the twelve slots in order against the payload.** For each slot
   answer the four columns. Resist the urge to redesign as you go —
   diagnosis first, treatment later.
4. **Identify the owners.** For each slot name the individual, team, or
   role that would review a change to this content today. If the answer
   is "nobody; it was written once and never touched," write that.
5. **Write the gap paragraph last.** Keep it to five sentences.
6. **Share for peer review.** A second pair of eyes will find a slot you
   missed. Ten-minute review, then revise.

## Acceptance criteria

- The markdown file exists at the committed path.
- Fits on one printed page.
- App header has all five fields including the payload-capture method.
- All twelve slot rows are present and all four columns are filled.
- Every slot whose **Owner** is "nobody" or "by default" is matched by a
  concrete gap description.
- The gap paragraph is ≤ 5 sentences and references at least two
  downstream modules by number and title.
- The artefact names a real application (first-party, past-employer
  anonymised, or open-source) — not a hypothetical.

## Stretch goals

- Repeat the inventory for a *second* application. Compare the two side
  by side and identify the slots whose gap is systemic (recurs across
  apps) vs. incidental (specific to one). Systemic gaps are evidence
  for the role existing; incidental gaps are feature work.
- Score each gap on severity × confidence (1–3 scale each; 1 = low,
  3 = high) and rank the top three gaps. This ranking is what you
  would bring to project-101 to pick the slot to engineer first.
- Compare your inventory against the Manus and Cognition essays from
  ch. 04: which rules from those essays would your app violate today?
  List them as a bullet under the gap paragraph.
- If the app you chose is a tool-calling agent, map the inventory to
  mod-110's per-step envelope model: inventory one step vs. the
  cross-step continuity surface. This is the input to project-102.
