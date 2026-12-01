# exercise-04: Read Cognition and Manus Essays and Annotate

**Estimated effort:** 2 hours

## Objective

Produce **two annotated essay walks** — Cognition's *Don't Build
Multi-Agents* and Manus's *Context Engineering for AI Agents:
Lessons from Building Manus* — and a short **synthesis** that
names the design posture your workflow (from exercises 01–03)
adopts.

The exercise deliberately produces notes, not an original
argument. The goal is to internalise the two industry essays in
depth, to translate each claim into your workflow's craft, and
to make at least one *explicit departure* — a place where your
workflow does not follow the essay, with a defensible reason.

## Prerequisites

- Chapters `06-cognition-dont-build-multi-agents.md` and
  `07-manus-context-engineering-lessons.md` read.
- Both essays open:
  - Cognition — *Don't Build Multi-Agents* (Walden Yan).
    <https://cognition.ai/blog/dont-build-multi-agents>
  - Manus — *Context Engineering for AI Agents: Lessons from
    Building Manus* (Yichao "Peak" Ji).
    <https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus>
- Exercises 01–03 shipped. The synthesis step reads against
  your specific workflow's artefacts.
- (Optional) A note-taking tool that lets you capture inline
  annotations — PDF annotator, markdown-with-quotes file, or
  commented repo of the essay text.

## What to produce

```
notes/mod-110/
  essays/
    cognition-annotated.md       # Cognition essay with per-claim annotation
    manus-annotated.md           # Manus essay with per-lesson annotation
    synthesis.md                 # 1–2 page posture doc referencing ex. 01–03
```

## Section shape — annotated walk file

Each `*-annotated.md` has the following shape:

```markdown
# <Essay title> — Annotated

**Captured:** <date>  **Source:** <URL>  **Edition / version:** <any revision
note you can find>

For each claim or lesson in the essay, in essay order:

## <claim / lesson number and name>

**What the essay says (one-sentence paraphrase; cite the section
or paragraph).**

**Mod-110 chapter it touches.**

**Mapping to your workflow (ex. 01–03).**
- <concrete reference to one of your artefacts: "ex. 01 phase
  E₂'s slot 3 compaction output honors this by ..." or similar>

**How your workflow follows the claim.**

**How your workflow departs (if it does).**
- If no departure, write "Follows." If there is a departure,
  state it and justify.

**Pitfall this claim names (that mod-110 has also warned about).**
```

## Steps

1. **Capture the Cognition essay.** Save the URL and capture
   date at the top of `cognition-annotated.md`. Read the
   essay once end-to-end *without* annotating — the argument
   structure matters.

2. **Walk Cognition claim by claim.** On a second read, write
   one `## claim` section per distinct claim the essay makes.
   The chapter-06 reading identifies the two central claims
   ("share the full agent trace"; "parallel actions carry
   conflicting decisions") plus the edit-apply case study and
   the narrow exceptions; your annotation should cover all of
   these. For each:
   - Paraphrase the claim.
   - Name the chapter-06 reading that applies.
   - Map it to a specific element of your workflow (exercise
     01 envelope spec, exercise 02 continuity + compaction
     policy, exercise 03 handoff contract).
   - State whether your workflow follows or departs.

3. **Capture the Manus essay.** Same pattern:
   `manus-annotated.md` with URL and capture date. Read
   end-to-end once, then annotate.

4. **Walk Manus lesson by lesson.** One `## lesson` section
   per lesson in the essay. The chapter-07 walk names six
   lessons (design around the KV-cache; mask don't remove;
   use the file system as context; manipulate attention
   through recitation; keep the wrong stuff in; don't get
   few-shotted); your annotation covers each. If the live
   essay has additional lessons beyond those six (the
   chapter-07 "needs-research" note flags the possibility),
   add sections for them in the same shape.

5. **Author `synthesis.md`.** One to two pages, with these
   sections:
   - **Design posture in one paragraph.** State your
     workflow's overall posture as a function of the two
     essays. E.g., "This workflow operates as a single-agent
     trajectory with one controlled subagent handoff for
     privilege transfer to the billing-API scope. Context
     continuity is maintained via the ex. 02 compaction
     policy."
   - **Cognition claims followed.** For each claim, one
     sentence naming how your workflow honours it, with a
     reference to your ex. 01 / 02 / 03 artefact.
   - **Manus lessons followed.** Same shape, one sentence per
     lesson.
   - **Explicit departures (at least one).** A place where
     your workflow does not follow the essay, with a
     *defensible reason*. Examples:
     - "We fan out in parallel for the review step because the
       sub-reviews are provably independent per chapter 06's
       narrow-case 1 (independent search branches)."
     - "We do not use the file system as context because our
       deployment environment forbids file-system write and
       we substitute an append-only KV store at the same
       altitude."
     - "We use few-shot examples in the planner preamble
       because our domain's plan vocabulary is niche; we
       keep them diverse per Manus lesson 6."
   - **One open question** you still have after reading both
     essays. (If none, read the essays again.)

## Acceptance criteria

- `cognition-annotated.md` has at least five `## claim`
  sections covering: claim 1 (share full agent trace), claim
  2 (parallel actions carry conflicting decisions), the
  edit-apply case study, the narrow-exception cases (at
  least one), and the design-review template. Each has all
  five sub-fields of the template.
- `manus-annotated.md` has one `## lesson` section per
  Manus lesson (at least six), each with all five sub-fields
  of the template.
- Every annotation maps to a specific chapter *and* a
  specific exercise artefact — a reviewer can jump from the
  annotation to the exact line in `ex-01/envelopes/*.md` or
  `ex-02/compaction-policy.md` or `ex-03/graph.py` that the
  annotation references.
- `synthesis.md` contains at least one *explicit departure*
  with a specific technical justification (not "we chose not
  to for reasons"). Departures without justification are
  not valid.
- `synthesis.md` names the design posture in one paragraph —
  a reader who has not seen your workflow can read the
  paragraph and understand what shape your agent takes.
- At least one open question is stated. (The question is
  itself an artefact — it anchors the next review cycle.)

## Stretch goals

- **Walk a third essay.** Anthropic's *Effective context
  engineering for AI agents* or *Building effective agents*
  (both linked in `resources.md`) extend the two canonical
  essays with provider-specific framing; a walk of either
  deepens the synthesis.
- **Produce a two-slide "what we learned" artefact.** Suitable
  for sharing with teammates who did not read the essays but
  need the posture summary. Slide 1: the two essays' theses
  in one sentence each. Slide 2: how your workflow
  operationalises them. Use the synthesis document as source.
- **Stress-test the departure.** For your workflow's single
  explicit departure, imagine Cognition / Manus authors
  reviewing it in a design review. What is their strongest
  objection? Write a two-paragraph rebuttal in the
  synthesis.
- **Peer swap.** Exchange annotations with another learner (or
  a peer agentic-ai-engineer) and compare. Different workloads
  will point the same essay claims at different artefacts;
  the comparison is the learning.
- **Capture a quote that changed your thinking.** One verbatim
  quote from either essay, dated and tagged with the mod-110
  chapter it shifted your understanding of.
