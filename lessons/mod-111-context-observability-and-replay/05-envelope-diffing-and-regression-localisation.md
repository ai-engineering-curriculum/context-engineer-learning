# Envelope Diffing and Regression Localisation

## Motivation — from "something changed" to "this field changed"

Chapters 01–04 built the observability posture: span schema (ch. 01),
envelope snapshots (ch. 02), the trace surface (ch. 03), and
replayability (ch. 04). This chapter turns that posture into **a
workflow**: given two replayable traces — one known-good, one bad —
walk from "quality regressed" to "**this specific envelope field is
why**".

The default debug loop ("read the logs, guess, re-prompt") does not
scale past the second regression. Envelopes have dozens of slots,
hundreds of sub-items, and both move together between releases. The
discipline this chapter teaches is to **compare two trace snapshots
at two altitudes**, then **confirm cause with a minimal-pair replay**.
Correlation is cheap; causation requires the swap.

The ethos: **no root-cause claim without a minimal-pair replay.** A
non-empty diff is a *lead*, not a verdict.

## The two-trace setup — what counts as a diffable pair

A diffable pair is two traces that satisfy five conditions.

1. **Both replayable** (ch. 04 checklist). Envelope bytes, tool
   catalogue, model id, sampling params, retrieval frozen or seeded.
   If either trace is not replayable, the diff is noise on top of
   non-determinism.
2. **Both carry the mod-108 ch. 05 slot-tag schema.** Each envelope
   span emits `context.item.<slot>.*` attributes so structural
   comparison is a set operation, not a text scan.
3. **Same input distribution.** Compare like-for-like: same query,
   same user, same session, or the same eval row. Diffing a complex
   multi-turn trace against a cold-start trace produces noise.
4. **Same assembler version or an intentional delta.** The envelope
   assembler is itself a versioned artefact; a diff across two
   assembler versions is a *design* diff, not a *behavioural* one.
   Note the assembler SHA on both sides.
5. **Stored outputs available.** The diff workflow replays both
   traces and compares replay output to the stored output. Without
   the stored output on both sides, step 2 of the workflow cannot
   run.

The canonical sources of the good trace are the last known-good
production run, the pinned baseline from mod-108 ch. 06, or the
last green nightly eval. The bad trace is whatever surfaced the
regression — a user report, a monitoring alert, an eval row that
flipped.

## Structural diff vs content diff

Two altitudes. Run them in order.

| altitude   | question                                        | input                                        | output                                   |
|------------|-------------------------------------------------|----------------------------------------------|------------------------------------------|
| structural | which slots are present / absent / reordered?   | `context.item.*` attribute sets on both spans | slot-level add/remove/reorder report     |
| content    | within a slot that changed, which specific item? | `context.item.<slot>.*.item_id` + `.version` + rendered bytes | item-level diff; unified diff of bytes  |

```
┌─────────────── structural diff ────────────────┐
│                                                │
│  good:  [system, tools, retrieval, memory,     │
│          user]                                 │
│  bad:   [system, tools, retrieval, memory,     │
│          scratchpad, user]           ◀─── NEW  │
│                                                │
│  → 1 slot added: scratchpad                    │
│  → 0 slots removed                             │
│  → 0 slots reordered                           │
└────────────────────────────────────────────────┘

                       │
                       ▼ (for each changed slot)

┌─────────────── content diff ───────────────────┐
│                                                │
│  slot: retrieval                               │
│                                                │
│  good item_ids:  [doc-17, doc-42, doc-99]      │
│  bad  item_ids:  [doc-17, doc-42, doc-108]     │
│                                                │
│  → 1 item swapped: doc-99 → doc-108            │
│                                                │
│  unified diff of rendered bytes for slot:      │
│    - [doc-99] "the authentication flow is …"   │
│    + [doc-108] "auth flows are documented …"   │
└────────────────────────────────────────────────┘
```

The structural diff is cheap and categorical; run it first. If it
is empty, the content diff is the whole investigation. If it is
non-empty, the content diff is scoped to the slots that moved.

### Slot-tag JSON block — the structural input

Both traces emit a shape like this on their envelope span (per
mod-108 ch. 05):

```json
{
  "context.slots": ["system", "tools", "retrieval", "memory", "user"],
  "context.item.system.0.item_id": "sys-preamble@v4",
  "context.item.tools.0.item_id": "list_files@v3",
  "context.item.tools.1.item_id": "read_file@v2",
  "context.item.retrieval.0.item_id": "doc-17",
  "context.item.retrieval.0.version": "2026-11-20",
  "context.item.retrieval.1.item_id": "doc-42",
  "context.item.retrieval.1.version": "2026-11-20",
  "context.item.retrieval.2.item_id": "doc-99",
  "context.item.retrieval.2.version": "2026-11-20",
  "context.item.memory.0.item_id": "session-sum@turn-12",
  "context.item.user.0.item_id": "turn-13"
}
```

Structural diff is a comparison of the `context.slots` lists plus
the key sets per slot. Content diff drops to `item_id` and
`version` within each changed slot. Full-content diff is a unified
diff of the rendered bytes for that slot (recoverable per ch. 02).

## The localisation workflow

Six steps. Run them in order. Do not skip step 5.

```
   two traces: good + bad
          │
          ▼
   ┌──────────────────────────────┐
   │ 1. confirm both replayable   │  ◀─ ch. 04 checklist
   └──────────────┬───────────────┘
                  │  fail → fix replay before diffing
                  ▼
   ┌──────────────────────────────┐
   │ 2. replay both; confirm      │
   │    output matches stored     │
   └──────────────┬───────────────┘
                  │  mismatch → replay env suspect; stop
                  ▼
   ┌──────────────────────────────┐
   │ 3. structural diff           │  ◀─ slot-tag set compare
   │    count slot-level changes  │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │ 4. content diff per changed  │  ◀─ item_id + version
   │    slot (rendered bytes)     │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │ 5. minimal-pair replay:      │
   │    swap ONE field; replay    │  ◀─ the causal test
   │    both sides                │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │ 6. confirm with mod-108      │
   │    eval metric on the pair   │
   └──────────────────────────────┘
```

**Step 1 — confirm both traces replayable.** Run the ch. 04 pre-
flight on each trace: envelope bytes present, tool catalogue
pinned, model and sampling pinned, seeds recorded, retrieval
frozen. A trace that fails pre-flight cannot be diffed usefully;
fix the replay surface and re-capture.

**Step 2 — replay both; confirm outputs match stored outputs.**
This is the step most teams skip. Replay both the good and the bad
trace against the **current** model surface and compare each
replayed output to the stored output. If either side drifts, the
replay environment is suspect (snapshot alias moved, provider
quietly updated, a tool def shifted). Stop and fix the replay
surface before diffing — any downstream finding is unsafe.

**Step 3 — structural diff.** Compare `context.slots` lists and the
key sets per slot. Count slots added, removed, reordered. If the
count is zero, jump to step 4 with "no structural change" in hand
— the regression is inside a slot or is model-side.

**Step 4 — content diff per changed slot.** For each slot flagged
in step 3 (or every slot if step 3 was empty), compare
`item_id` + `version` lists and produce a unified diff of the
rendered bytes. Expect a handful of candidate fields per
regression; rank by magnitude (byte count) and semantic weight
(system / tool-def changes outrank a single retrieval chunk swap).

**Step 5 — minimal-pair replay.** This is the causal step. For
each candidate field, build a **minimal-pair** envelope: start
from the bad envelope; replace **only** that field with the good
value. Replay. Then start from the good envelope; replace only
that field with the bad value. Replay. If quality tracks the
swap — good→bad flips output to the bad behaviour, bad→good flips
it to the good behaviour — the field is causal. If quality does
not track, the field is correlated but not causal; move to the
next candidate.

**Step 6 — confirm with a mod-108 eval metric.** Run the relevant
chapter-02 metric (recall, faithfulness, sufficiency, precision)
on the minimal-pair outputs. A single-row flip is a lead; a metric
delta on the pair under the eval dataset's row distribution is a
finding. This step is what closes the ticket.

## Three worked examples

### Example A — retrieval content change

Symptom: a user report that the answer for "where does auth live"
now cites the wrong file. Replay both traces (step 2); outputs
match stored. Structural diff (step 3):

```
context.slots   good: [system, tools, retrieval, memory, user]
                bad:  [system, tools, retrieval, memory, user]
→ 0 slots changed
```

Content diff on `retrieval` (step 4):

```
retrieval item_ids
  good: [doc-17, doc-42, doc-99]
  bad:  [doc-17, doc-42, doc-108]

unified diff (rendered bytes of retrieval slot):
--- good/retrieval
+++ bad/retrieval
@@
 [doc-17]  "service directory lives in /services/..."
 [doc-42]  "auth config in services/auth/config.yaml"
-[doc-99]  "the authentication flow is implemented in services/auth/..."
+[doc-108] "auth flows are documented in docs/arch/auth.md"
```

Minimal pair (step 5): replace `doc-108` in the bad envelope with
`doc-99`; replay. Output flips to the good behaviour. Reverse swap
in the good envelope flips to the bad behaviour. Causal.

Step 6 confirms with a mod-108 `context_recall` delta on the
pair: −0.14 on the auth-related eval slice.

Conclusion: retrieval regression. The fix lives in mod-103 —
either the ranker (why did `doc-108` out-rank `doc-99`) or the
corpus (did `doc-99` get re-chunked and lose the keywords).

### Example B — tool-def version change

Symptom: tool-choice metric dropped on nightly eval. Both traces
replayable; outputs match stored. Structural diff (step 3):

```
context.slots   good: [system, tools, retrieval, memory, user]
                bad:  [system, tools, retrieval, memory, user]
→ 0 slots changed
```

Content diff on `tools` (step 4):

```
tools item_ids
  good: [list_files@v3, read_file@v2, grep@v1]
  bad:  [list_files@v4, read_file@v2, grep@v1]

unified diff (rendered bytes of tools slot):
--- good/tools
+++ bad/tools
@@
 name: list_files
-description: "List files under a given directory. Returns up to
-              200 entries with type, size, mtime. Use this before
-              read_file when the exact path is unknown."
+description: "List files in a directory."
 parameters: { path: string, recursive?: boolean }
```

Minimal pair (step 5): swap `list_files@v4` for `list_files@v3`
in the bad envelope; replay. Tool-choice recovers. Reverse swap
in the good envelope degrades it. Causal.

Step 6: mod-108 tool-selection metric on the pair confirms a
measurable drop on the sliced rows.

Conclusion: the tool-def shortening in v4 removed signal the model
was using for selection. The fix lives in mod-105 — restore the
disambiguating sentences, version as `list_files@v5`, re-run the
mod-108 ch. 06 gate.

### Example C — same envelope, different output

Symptom: faithfulness regressed on the nightly eval. Both traces
replayable. Structural diff empty. Content diff empty. Full
rendered envelope diff empty — byte-for-byte identical.

The lead is in the span attributes themselves:

```
gen_ai.request.model
  good: "claude-sonnet-4-5"           # alias
  bad:  "claude-sonnet-4-5"           # alias

gen_ai.response.model
  good: "claude-sonnet-4-5-20251015"  # resolved snapshot
  bad:  "claude-sonnet-4-5-20261120"  # resolved snapshot ◀── moved
```

The provider resolved the alias to a newer snapshot between the
two runs. The envelope did not change; the model did. (Anthropic
documents `claude-sonnet-4-5` as an alias that points to the
most recent dated snapshot of that minor version; the dated id,
e.g. `claude-sonnet-4-5-20250929`, is the pin.
`gen_ai.response.model` is defined in the OTel GenAI semconv as
the name of the model that generated the response; whether a
given SDK or instrumentor emits it is instrumentation-specific —
capture it explicitly if the chosen instrumentor does not.)

Minimal pair (step 5) in this case means pinning the dated
snapshot on both sides: replay the bad trace against
`claude-sonnet-4-5-20251015`; output returns to the good
behaviour. Replay the good trace against
`claude-sonnet-4-5-20261120`; output moves to the bad.

Conclusion: regression is model-side, not envelope-side. The fix
is to pin the dated snapshot in production and in the ch. 04
replay surface, not to edit the envelope. This example is the
reason step 5 is not optional — without the minimal-pair swap, a
team can spend days editing prompts to compensate for a model move.

## Tooling

Three layers. Use what is available; the baseline is always
available.

- **Unified-diff tool over the rendered envelope.** `diff -u`,
  `git diff --no-index`, any editor's diff view. The envelope is
  reconstructable from ch. 02 snapshots as plain text; `diff -u`
  works on any machine with no setup. This is the always-available
  floor.
- **Slot-grouped JSON diff over the slot-tag schema.** A small
  script (or `jq` + `diff`) that groups `context.item.<slot>.*`
  attributes by slot and emits the structural report. Keep it in
  the repo; it is the structural-diff half of step 3. A typical
  invocation emits the shape used in the examples above.
- **Backend trace-comparison views.** Phoenix, LangSmith, and
  Langfuse all ship some flavour of side-by-side trace or
  experiment comparison that renders two runs with aligned spans
  and highlighted attribute differences; exact feature names and
  UI shape drift release-to-release, so verify against the
  backend you have deployed. Use them for interactive
  investigation; use the unified-diff floor for CI, for small
  teams, and when the backend is down.

A reasonable default stack: unified-diff as the always-available
baseline, a slot-grouped JSON diff script in the repo, and
whichever backend the team already uses for traces (ch. 03) for
interactive sessions.

## Four diffing anti-patterns

- **Diffing before confirming replayability.** Two non-replayable
  traces produce a diff of noise plus signal, with no way to tell
  them apart. Always run the ch. 04 pre-flight first.
- **Diffing only the tail of the envelope.** The temptation is to
  jump to the last user turn and read backwards. Cache-boundary
  moves (mod-106) and system-preamble edits live at the *head* of
  the envelope; tail-only diffing misses them systematically. Diff
  the full rendered bytes, head to tail.
- **Treating a non-empty diff as cause without minimal-pair
  replay.** Two unrelated fields often change in the same deploy.
  The one with the biggest byte-count diff is not always the
  causal one. Step 5 is what separates correlation from cause; do
  not skip it.
- **Not noticing the model version changed.** The envelope-bias —
  "it must be the envelope, that's what I own" — is strong. Always
  check `gen_ai.request.model`, `gen_ai.response.model`, and the
  provider snapshot alias on both sides *before* accepting an
  envelope-side finding. Example C above is the common shape.

## What this chapter is *not* teaching

- **Not the full regression eval.** The full regression sweep —
  per-metric deltas against the baseline across the eval dataset —
  is the mod-108 ch. 06 CI gate. This chapter is what you run
  *after* that gate has fired (or a user has fired it for you) to
  localise which envelope field caused the delta.
- **Not multi-step agent trajectory diffing.** When the bad trace
  is a multi-step agent run that diverged from the good trace at
  step 7 of 20, the question "which step's envelope diverged
  first" needs the trajectory-diff tooling from mod-110. This
  chapter's diff workflow applies per step; mod-110 teaches how to
  align the two trajectories first.
- **Not root-cause of the model-side move.** When example C's
  finding is "the provider snapshot changed", this chapter stops
  there. "Why did the provider's new snapshot regress on our
  faithfulness slice" is a `model-evaluation-engineer` deliverable
  per mod-108 ch. 07.
- **Not prompt-text diffing in isolation.** A diff that only
  touches the prompt template text, with no slot-structural
  change, is a `prompt-engineer` artefact. The context engineer
  owns the envelope shape and the slot content; the prompt-text
  author owns the words inside the system slot.

## Summary

- A diffable pair is two replayable traces with the same input
  distribution, both carrying the mod-108 slot-tag schema, both
  with stored outputs on hand. Confirm replayability first
  (step 1); confirm replay-matches-stored next (step 2).
- Diff at two altitudes: **structural** (which slots moved) then
  **content** (which item inside a changed slot). The slot-tag
  schema makes structural diff a set-and-list operation; content
  diff drops to `item_id` + `version` and a unified diff of
  rendered bytes.
- The causal step is the **minimal-pair replay**: swap one field
  between the good and bad envelopes, replay both directions, and
  accept the field as causal only if quality tracks the swap.
  Confirm the finding with the relevant mod-108 metric.
- Always check `gen_ai.request.model` and the resolved snapshot
  alias on both sides — a byte-identical envelope with a
  regressed output is the model-side pattern (example C), and the
  envelope-bias ("it must be the envelope") hides it.
- Baseline tooling is a unified diff plus a slot-grouped JSON
  diff script; backend trace-comparison views in Phoenix /
  LangSmith / Langfuse are the interactive layer on top.
- Chapter 06 picks up the next observability seam — turning this
  workflow's findings into **long-running production dashboards
  and alerts** so the next regression is caught by the monitoring
  surface, not by a user report.
