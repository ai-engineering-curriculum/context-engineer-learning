# exercise-05: Pre Call In Call Post Call Contract Diagram

**Estimated effort:** 2 hours

## Objective

Produce a **one-page diagram** that captures the three-category
contract (pre-call, in-call, post-call) for one real feature across at
least two turns. The diagram is the module's capstone artefact — it
feeds mod-104, mod-106, mod-107, mod-110, and mod-112. It must be
readable by a peer who has not seen your assembler.

## Prerequisites

- Chapter `06-pre-in-post-call-context-contract.md` read.
- Exercises 02 and 04 complete (you need an assembler and a
  validation story to describe the flows concretely).
- A diagramming tool you are comfortable in (Excalidraw, Mermaid,
  tldraw, draw.io, pen-and-paper, ASCII in the markdown file — any
  of these is fine).

## What to produce

A single committed deliverable: **one page**, no more. If it does not
fit on one printed page, you are writing a design doc; compress.

Two acceptable forms:

- **A markdown file** at `notes/mod-102/contract-<feature>.md` that
  contains either an embedded image (PNG/SVG) or a Mermaid diagram
  block, plus the legend and 5-sentence summary.
- **A design-review-style one-pager PDF** committed to the same path
  as a binary, with the markdown file linking to it.

The diagram must contain the following elements. The arrangement is
up to you; the content is not.

### Required elements

1. **Three columns or regions** labelled *Pre-call*, *In-call*,
   *Post-call*. Every piece of content in the diagram belongs to
   exactly one.
2. **At least two turns of the feature.** Turn 1 (initial call) and
   turn 2 (follow-up or tool-result turn). More is fine; two is the
   minimum.
3. **Each envelope slot that your feature uses**, drawn as a labelled
   box in the right column. Slots your feature does not use can be
   omitted or greyed out.
4. **Arrows** showing:
   - which pre-call slots feed into the `create(...)` call,
   - which in-call content feeds into the call on that turn,
   - which post-call outputs become the next turn's prior-turn
     content or next turn's memory snapshot.
5. **A cache-boundary line** indicating which pre-call bytes are
   expected to hit the provider's cache from turn 1 to turn 2.
6. **Slot ownership tags** on each box: who writes this content
   (context engineer, prompt engineer, RAG engineer, memory
   service, product, tool runtime, user).
7. **One failure annotation.** Pick one slot and annotate what
   happens on validation failure (chapter 05's retry policy, or a
   budget overrun, or a schema-violation).

### Required text accompanying the diagram

A **5-sentence summary** at the top or bottom of the page naming:

1. The feature.
2. The two turns depicted.
3. Which slots cache (the cache-boundary story in one sentence).
4. Which slots have the most drift risk across turns.
5. Which downstream module (mod-104, mod-106, mod-107, mod-110,
   mod-112) each major slot feeds next.

A **legend** sized so a reader can distinguish your box types,
arrow types, and column boundaries at a glance.

## Starter guidance

- Walk the two turns on paper first, before you touch a diagramming
  tool. Which slots do you fill? Which carry forward? Which cache?
- The shape most readers find clearest is three vertical columns
  (pre / in / post) with turn 1 on top and turn 2 below, arrows
  flowing right and down. But any arrangement that keeps the three
  categories visually separate works.
- Keep box text short. "System: policy_v3.2.1 (cached)" is better
  than "System prompt containing the persona and the tenant
  policy, version 3.2.1, cache-marked." Use the legend for
  conventions; the boxes for state.
- The cache-boundary line is a single line (or outline) that groups
  everything you expect to cache. One line, not twelve.
- Annotate *invariants* on boxes where they matter (e.g., "max
  5 chunks", "schema v1"). The diagram is a contract; invariants
  belong on it.
- Do the failure-annotation last. Once the happy path is clear,
  pick the most likely failure and draw where it surfaces.

## Acceptance criteria

- Deliverable at the committed path; fits on one page.
- Three columns / regions clearly labelled (pre-call, in-call,
  post-call).
- Two or more turns depicted.
- Every slot used by the feature appears and is in the correct
  category.
- Arrows show the flow across turns, including the post-call →
  next-pre-call carry.
- Cache boundary is explicit.
- Each box has an ownership tag.
- At least one failure annotation is present.
- The 5-sentence summary names the feature, the two turns, the
  cache story, the drift risk, and the downstream modules.

## Stretch goals

- Add a third turn where the model issued a tool call on turn 2
  and the result comes back as the in-call content of turn 3. Show
  how the pairing invariant (chapter 01) is preserved.
- Overlay the *budget* on the diagram: pre-call tokens, in-call
  tokens, output tokens, and where the model's output budget cuts
  off. This is a direct lead-in to mod-106 and mod-107.
- Produce the same diagram for a *bad* version of the feature
  (per-turn retrieval inside the cached block, memory read on the
  user turn, tool results returned as `null`). Note which specific
  arrows or boxes cause each failure mode.
- Produce a *production-shaped* version of the diagram for a
  design review: convert your Mermaid or Excalidraw into a polished
  one-pager you would hand to a staff engineer. This becomes an
  artefact you can carry to a hiring portfolio.
- If your feature is a multi-agent system, produce a second diagram
  for the *between-agents* envelope — what one agent carries over
  when handing off to another. This is the lead-in to mod-110 and
  project-103.
