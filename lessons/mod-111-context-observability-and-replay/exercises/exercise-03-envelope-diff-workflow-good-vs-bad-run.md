# exercise-03: Envelope Diff Workflow — Good vs Bad Run

**Estimated effort:** 2–3 hours

## Objective

Produce **deliverable-3** of mod-111: **two replayable traces** —
one known-good, one bad — plus a **written localisation** that
pinpoints *which envelope field* drove the regression. The whole
artefact answers one question: given "quality dropped", which
single `context.slot.item_id@version` is the cause, and which
mod-chapter owns the fix?

This is the applied form of ch. 05. You are not writing a tool.
You are running the six-step workflow (replay-check → structural
diff → content diff → minimal-pair swap → metric confirmation)
end-to-end on a real pair of traces and committing the artefact a
peer can clone and re-run.

## Prerequisites

- Chapter `05-envelope-diffing-and-regression-localisation.md`
  read, including the three worked examples (A: retrieval; B:
  tool-def; C: model-side).
- **Exercise 01 complete** — your app emits the OTel gen-ai spans
  and the mod-108 ch. 05 `context.item.<slot>.*` slot-tag schema.
- **Exercise 02 complete** — the ch. 04 replay bar passes for
  traces captured by this app. You can replay a stored trace and
  recover the stored output.
- A diffable pair in hand (see "Picking the regression" below).
- Access to the mod-108 metric sheet from mod-108 exercise 01 (or
  equivalent). The minimal-pair step reports a metric number from
  this sheet's distribution.

## Picking the regression

The quality of this exercise is set by the regression you pick.
Two acceptable sources, in order of preference:

1. **A real production regression you've investigated.** A user
   report, a monitoring alert, an eval row that flipped between
   two releases. This is the preferred shape — the workflow is
   designed for the real case and the artefact is immediately
   reusable in a postmortem.
2. **A synthetic regression injected into your exercise-01 app.**
   Pick exactly **one** envelope slot and change exactly **one**
   field in it:
   - Shorten a tool description (ch. 05 example B shape).
   - Drop or swap one top-k retrieval chunk (example A shape).
   - Reorder the retrieval block (header vs tail).
   - Drop a memory summary.
   - Change the system preamble by one paragraph.
   Keep everything else — tool catalogue, model id, sampling
   params, retrieval seed, memory state — byte-identical. The
   point of a synthetic regression is that the ground truth is
   known, so the localisation is auditable.

Do **not** change two things at once in the synthetic case. The
whole exercise is the discipline of pinpointing a single field;
injecting two regressions at once defeats the point.

<!-- needs-research: whether teams actually keep a "regression
library" of synthetic envelopes or whether the real-production
pair is universally preferred. The curriculum assumes real-first,
synthetic-fallback. -->

## What to produce

```
notes/mod-111/
  diff/
    good/
      trace-id.txt              # the OTel trace id of the known-good run
      pins.yaml                 # ch. 04 replay pins for this trace
      envelope.txt              # rendered envelope bytes, head-to-tail
      output.txt                # the stored model output
    bad/
      trace-id.txt              # the OTel trace id of the bad run
      pins.yaml                 # ch. 04 replay pins for this trace
      envelope.txt              # rendered envelope bytes, head-to-tail
      output.txt                # the stored model output
    structural-diff.md          # slot-level diff: which slots changed
    content-diff.md             # per-changed-slot item-level diff
    minimal-pair.md             # the minimal-pair replay result
    localisation.md             # one page: pinpointed field + mod-slot + fix hypothesis
```

The two `pins.yaml` files are the ch. 04 replay pins — model id,
resolved snapshot, sampling params, tool-catalogue SHA,
retrieval seed, envelope assembler SHA, capture date. Both files
must be complete; a missing pin is a replay failure.

## Steps

1. **Pick the regression.** Document the choice in
   `localisation.md`'s first paragraph: real or synthetic, which
   query, which user / eval row, which release boundary.
2. **Capture the two traces end-to-end.** Store `trace-id.txt`,
   `pins.yaml`, `envelope.txt`, and `output.txt` under
   `good/` and `bad/`. Both envelopes must be rendered head-to-
   tail — not just the last turn (see ch. 05 anti-pattern #2).
3. **Confirm replayability on both sides.** Run the ch. 04 pre-
   flight (exercise 02's checklist) on each trace. Replay each and
   confirm the replayed output matches the stored `output.txt`. If
   either side fails, fix the replay surface and re-capture — the
   downstream diff is unsafe otherwise.
4. **Write `structural-diff.md`.** Compare the `context.slots`
   lists and the per-slot key sets. Name every slot that changed
   (added, removed, reordered, item-count changed). If nothing
   changed structurally, say so explicitly — "0 slots changed" is
   a valid structural-diff output.
5. **Write `content-diff.md`.** For each slot flagged in step 4
   (or every slot if step 4 was empty), produce a unified diff of
   the rendered bytes for that slot, keyed by `context.item.<slot>
   .*.item_id` and `.version`. Rank the candidate fields by byte-
   count magnitude and by semantic weight (system / tool-def
   outrank a single retrieval chunk).
6. **Run the minimal-pair replay.** Pick the top candidate from
   step 5. Build two minimal-pair envelopes: (a) start from `bad/
   envelope.txt`, replace **only** the candidate field with the
   good value, replay; (b) start from `good/envelope.txt`, replace
   only the candidate field with the bad value, replay. Capture
   both outputs. Record the two replay trace ids.
7. **Confirm with a mod-108 metric.** Run the relevant mod-108
   ch. 02 metric (context recall for retrieval regressions, tool-
   selection / faithfulness for tool-def regressions, faithfulness
   for model-side, etc.) on the minimal-pair outputs. Report the
   numbers in `minimal-pair.md`. If quality tracks the swap in
   both directions, the field is causal; if it only moves one
   direction, note that and move to the next candidate.
8. **Write `localisation.md`.** One page. Name the pinpointed
   field, the mod-slot it belongs to, the fix hypothesis, and —
   explicitly — at least one ch. 05 anti-pattern you checked for
   and ruled out.
9. **Check for the model-side case.** On both traces, read
   `gen_ai.request.model` and `gen_ai.response.model`. If the
   envelope diff is empty and the response-model snapshot
   differs, the regression is model-side (ch. 05 example C) and
   the "fix" is to pin the dated snapshot. Record this in
   `localisation.md` whether or not it applies.

## A reference scaffold

A reference shape for `structural-diff.md` (do **not** submit this
exact content — fit it to your pair):

```markdown
# structural-diff.md

good trace: 7f3a...  bad trace: 9c21...
assembler SHA good: a1b2c3d   bad: a1b2c3d   (match / mismatch)

## context.slots

good: [system, tools, retrieval, memory, user]
bad:  [system, tools, retrieval, memory, scratchpad, user]

slots added:     [scratchpad]
slots removed:   []
slots reordered: []

## per-slot key sets

| slot       | good item count | bad item count | delta |
|------------|-----------------|----------------|-------|
| system     | 1               | 1              | 0     |
| tools      | 3               | 3              | 0     |
| retrieval  | 5               | 5              | 0     |
| memory     | 1               | 1              | 0     |
| scratchpad | 0               | 1              | +1    |
| user       | 1               | 1              | 0     |

## candidate slots for content diff

1. scratchpad — NEW slot, highest structural signal.
2. retrieval — count unchanged; content-diff to confirm no item
   swap inside the slot.
```

A reference shape for the `content-diff.md` header per slot (one
block per changed slot):

```markdown
## slot: retrieval

good item_ids: [doc-17@2026-11-20, doc-42@2026-11-20, doc-99@2026-11-20]
bad  item_ids: [doc-17@2026-11-20, doc-42@2026-11-20, doc-108@2026-11-22]

byte delta (rendered): good 1,842  bad 1,901  (+59 bytes)

unified diff (truncated here; full diff in content-diff/retrieval.diff):
--- good/retrieval
+++ bad/retrieval
@@
 [doc-17@2026-11-20] "service directory lives in /services/..."
 [doc-42@2026-11-20] "auth config in services/auth/config.yaml"
-[doc-99@2026-11-20]  "the authentication flow is implemented in ..."
+[doc-108@2026-11-22] "auth flows are documented in docs/arch/auth.md"
```

For the minimal-pair replay result, the shape to hit in
`minimal-pair.md`:

```markdown
## minimal-pair replay

candidate field: context.item.retrieval.2.item_id = doc-108@2026-11-22
swap target:     doc-99@2026-11-20

| direction            | replay trace id | metric            | value |
|----------------------|-----------------|-------------------|-------|
| bad → swap in good   | 1a2b...         | context_recall    | 0.81  |
| good → swap in bad   | 3c4d...         | context_recall    | 0.67  |
| baseline good        | 7f3a...         | context_recall    | 0.82  |
| baseline bad         | 9c21...         | context_recall    | 0.68  |

verdict: quality tracks the swap (good → bad flips to 0.67, bad
→ good flips to 0.81). The field is causal.
```

These are shapes, not solutions. The point is the *structure* of
the report; the values are yours to produce.

## What to read before touching the editor

- Chapter 05 of this module, start to finish. Re-read the four
  anti-patterns (section "Four diffing anti-patterns") — the
  acceptance criteria require you to have checked for at least
  one of them.
- Chapter 04 of this module — the replay bar is the pre-flight
  for both traces.
- mod-108 chapter 05 — the slot-tag schema. `context.item.<slot>
  .*.item_id` and `.version` are the structural inputs.
- mod-108 chapter 02 — the metric you will cite in step 7.
- Your backend's trace-compare UI docs (Phoenix / LangSmith /
  Langfuse), if you have one wired up. <!-- needs-research:
  which backend the reader is most likely on; the curriculum does
  not assume one. -->

## Acceptance criteria

- **Both traces satisfy the ch. 04 replay bar** (reuse exercise
  02's checklist). State this in `localisation.md` and link to
  the exercise-02 pre-flight output for each trace.
- **`structural-diff.md` identifies every slot that changed**
  between the two traces — added, removed, reordered, item-count
  shifted. If *no* slot changed, say so explicitly ("0 slots
  changed"); an empty structural diff is a valid finding.
- **`content-diff.md` contains a unified diff for every changed
  slot** (or for every slot, if structural diff was empty). Items
  in each slot are keyed by `context.item.<slot>.*.item_id` and
  `.version`. One diff block per slot.
- **`minimal-pair.md` describes a minimal-pair replay that
  freezes everything except the pinpointed field, swaps, and
  replays in both directions.** Include the two replay trace ids
  and the mod-108 metric numbers for all four cells of the table
  (good baseline, bad baseline, good-with-bad-swap, bad-with-
  good-swap).
- **`localisation.md` names:**
  - (a) the pinpointed field as `context.slot.item_id@version`
    (e.g. `retrieval.doc-108@2026-11-22`);
  - (b) the mod-slot that owns it (mod-103 retrieval, mod-104
    memory, mod-105 tool-def, mod-106 cache-boundary, mod-107
    ladder, etc.);
  - (c) the fix hypothesis in one paragraph — the specific change
    you'd make and in which module's artefact;
  - (d) **if** the envelope diff is empty and `gen_ai.response.
    model` differs between the two traces, state that the
    regression is model-side (ch. 05 example C) and that the
    "fix" is to pin the dated snapshot, *not* edit the envelope.
- **At least one ch. 05 anti-pattern is called out in the
  writeup** (in `localisation.md` or `minimal-pair.md`) as
  something you explicitly checked for and ruled out — e.g.
  "checked that the diff isn't tail-only", "verified both
  traces are replayable before diffing", "confirmed the model
  snapshot did not move between runs".
- The two `pins.yaml` files are complete — model id, resolved
  snapshot alias, sampling params, tool-catalogue SHA, retrieval
  seed, assembler SHA, capture date. A reviewer must be able to
  re-run either trace from the pins alone.

## Stretch goals

- **Two diff tools, compared.** Run the diff through both a
  unified diff on the rendered envelope bytes (`diff -u` /
  `git diff --no-index`) and a slot-grouped JSON diff over the
  `context.item.<slot>.*` attribute set. Report which was more
  informative for this regression shape and why — append the
  comparison to `structural-diff.md`.
- **`diff.sh` one-liner.** Produce a one-line shell command a
  peer can run with the two trace ids as arguments to reproduce
  your structural + content diff. Commit it under `notes/mod-111/
  diff/diff.sh`. Target shape: `./diff.sh <good-trace-id>
  <bad-trace-id>`.
- **Backend trace-compare screenshot.** If your pipeline wires
  traces into a backend with a side-by-side trace-compare UI
  (Phoenix, LangSmith, Langfuse), open the two traces in that UI
  and attach the screenshot alongside the text diff. Note which
  of the two surfaces (text diff vs backend UI) you'd default to
  for the next regression and why. <!-- needs-research: feature
  names and exact UI shapes vary release-to-release across these
  three tools; the curriculum does not commit to a specific
  name. -->
- **Second regression, same workflow.** Stage a second regression
  (different slot, different shape — if the first was retrieval,
  make the second a tool-def or a memory drop) and run the full
  localisation workflow a second time. Keep both passes'
  artefacts side by side. The second pass should take roughly
  **half the time** of the first — that speedup is the workflow
  working, and the two side-by-side passes are the artefact that
  demonstrates it.
- **Call the handoff.** If the regression ends up outside the
  context engineer's remit (model-side per example C; a
  prompt-text change with no slot-structural delta per ch. 05's
  "What this chapter is not teaching"), write one paragraph in
  `localisation.md` naming the peer role to hand to —
  `model-evaluation-engineer`, `prompt-engineer`, `retrieval-
  engineer` — and what the handoff packet contains.
