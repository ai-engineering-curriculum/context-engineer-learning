# exercise-04: Regression To Eval Fixture — The Back-Feed

**Estimated effort:** 2 hours

## Objective

Produce **deliverable-4** of mod-111: close the loop between the
ch. 05 regression localisation and the mod-108 CI gate (mod-108
ch. 06). You will convert the exercise-03 regression into a
permanent eval-fixture row — in mod-108's `eval_rows.jsonl`
schema — with a mod-111 `metadata` block that carries lineage
back to the originating traces, and prove it works by running
the mod-108 CI gate twice: once on the known-good envelope
(must pass), once on a reintroduction of the bad envelope (must
fail, with the delta localised to the new row).

This is the artefact the next on-call hands to CI in place of
their memory. Mod-111's whole value lives or dies by how boring
and reliable this back-feed is; the exercise is clerical on
purpose.

## Prerequisites

- Chapter `06-regression-to-eval-fixture-pipeline.md` read start
  to finish. The three anti-patterns in that chapter are the
  rubric for this exercise.
- Exercises 01, 02, and 03 complete. You need the trace shape
  from ex. 02 and the pinpointed-field verdict from ex. 03 to
  fill the lineage block. Without a localised regression there
  is nothing to back-feed.
- An `eval_rows.jsonl` dataset in mod-108 shape (from mod-108
  ex. 01) that the mod-108 CI gate (mod-108 ch. 06) reads. If
  your project does not run the mod-108 gate, substitute the
  project's equivalent envelope-regression gate and note the
  substitution.
- Access to the forensic trace store from ex. 02 (both good and
  bad traces resolvable by id) and to the envelope-snapshot URI
  the good trace produced.
- Write access to the repo that houses `eval_rows.jsonl` and
  permission to open a PR against it.
- If the pipeline handles real user data: a mod-109 anonymiser
  entry point or a documented minimum-viable regex scrub. If
  the pipeline is personal or synthetic, declare that in
  `anonymisation-notes.md` and skip the scrub step.

## What to produce

```
notes/mod-111/
  fixture/
    new-row.jsonl              # the one new fixture row, in mod-108 schema + the mod-111 metadata block
    anonymisation-notes.md     # what was scrubbed and why; residual-check protocol
    pr-description.md          # the body of the PR that lands this row in the mod-108 eval suite
    ci-run-logs/
      baseline-passes.txt      # mod-108 CI gate run: known-good envelope passes the new row
      regression-fails.txt     # mod-108 CI gate run: a reintroduction of the bad envelope fails
```

### Fixture row shape

`new-row.jsonl` is **one** JSON object on one line (jsonl). The
fields are mod-108 ex. 01's dataset schema plus a mod-111
`metadata` block.

```json
{
  "question": "<user turn / task, verbatim from the bad trace, post-scrub>",
  "reference": "<the answer the GOOD trace produced, post-scrub>",
  "reference_contexts": [
    "<chunk present in the good trace's envelope, post-scrub>",
    "..."
  ],
  "metadata": {
    "source_trace_id": "<bad-trace-id from ex. 03>",
    "baseline_trace_id": "<good-trace-id from ex. 03>",
    "incident_id": "<optional ticket / PagerDuty / Jira id>",
    "envelope_snapshot_uri": "<storage URI of the good envelope bytes>",
    "pinpointed_field": "context.slot.item_id@version — from ex. 03's diff verdict",
    "capture_date": "YYYY-MM-DD"
  }
}
```

Rules that follow directly from ch. 06:

- `reference` is the **good** trace's output, not the bad
  trace's. Writing the bad output here codifies the regression
  (ch. 06 anti-pattern 2).
- The `metadata` block is mandatory. No `source_trace_id`, no
  mod-111 fixture (ch. 06 lineage section).
- `reference_contexts` is the post-ladder set from the good
  envelope (same constraint mod-108 ex. 01 puts on the baseline
  dataset).

## Steps

1. **Resolve both traces.** From ex. 03 you have a good trace
   id, a bad trace id, and a `pinpointed_field` string. Pull
   both traces from the forensic store. If either does not
   resolve, stop — back-feed has nothing to assert against. Fix
   the trace store before continuing.
2. **Extract `question` and `reference`.** `question` is the
   user turn from the **bad** trace (that is the turn under
   test). `reference` is the output text the **good** trace
   produced. Write down which variable each came from in
   `pr-description.md` — the ch. 06 code-review checklist asks
   exactly this question.
3. **Extract `reference_contexts` from the good envelope.** Use
   the post-ladder retrieval items, not the pre-ladder
   retrieval output. This matches mod-108 ex. 01's instrumented
   pipeline.
4. **Anonymise with shape preservation.** Run the mod-109
   anonymiser if one exists; otherwise apply the
   minimum-viable regex scrub over known PII fields in the
   request schema (emails, phone numbers, internal ids). The
   rule from ch. 06 is **scrub identity, keep shape**: replace
   `alice@example.com` with `user@example.test`, not with `""`
   or `[REDACTED]`. Record every category scrubbed in
   `anonymisation-notes.md` with the regex or policy used.
5. **Residual check.** After the scrub, pass the row through a
   second scrubber (different regex library, or human review,
   or both) and record a positive statement in
   `anonymisation-notes.md`: either "residual check found none"
   or "residual check found X; re-scrubbed." A bare "no PII
   found" without a method name is not enough.
6. **Build `new-row.jsonl`.** One JSON object on one line.
   Validate it against mod-108's dataset schema (the fields
   mod-108 ex. 01 names) and against the mod-111 metadata
   schema above. Both must pass.
7. **Baseline CI run (must pass).** Point the mod-108 CI gate
   at the dataset containing the new row, under the current
   known-good envelope. Capture the full gate output to
   `ci-run-logs/baseline-passes.txt`. The new row must pass; if
   it does not, either the `reference` is from the wrong trace,
   the scrub was too aggressive (ch. 06 anti-pattern 3), or the
   ex. 03 pinpointing was wrong. Investigate before continuing.
8. **Regression CI run (must fail).** Reintroduce the bad
   envelope change — the change the ex. 03 diff localised — in
   a scratch branch. Run the mod-108 CI gate again. Capture
   the full output to `ci-run-logs/regression-fails.txt`. The
   gate must fail, and the failing delta must be localised to
   the new fixture row (not a diffuse failure across unrelated
   rows). If the gate fails elsewhere too, the bad envelope is
   doing more than one thing; narrow the reintroduction.
9. **Write `pr-description.md`.** Treat it as a real PR body
   that a reviewer would merge from. Cover: the originating
   incident in one paragraph, the pinpointed field, the good
   and bad trace ids, a one-line statement calling out one of
   the ch. 06 anti-patterns you deliberately avoided (e.g.,
   "`reference` is from the good trace, not the bad trace"),
   and links to both CI-run logs.
10. **Self-review against ch. 06.** Before you consider the
    exercise done, read the "Three back-feed anti-patterns"
    section again and confirm your artefact does not instantiate
    any of them. Write the confirmation into
    `pr-description.md`.

## A reference scaffold

A **shape** for `new-row.jsonl`, not a completed row. Fit it to
your pipeline; do not submit this verbatim.

```json
{
  "question": "<bad.input.user_turn, post-scrub>",
  "reference": "<good.output.text, post-scrub>",
  "reference_contexts": [
    "<good.envelope.retrieval_items[0].text, post-scrub>",
    "<good.envelope.retrieval_items[1].text, post-scrub>"
  ],
  "metadata": {
    "source_trace_id": "0197bf…bad",
    "baseline_trace_id": "0197bf…good",
    "incident_id": null,
    "envelope_snapshot_uri": "s3://traces-forensic/env/0197bf…good.json",
    "pinpointed_field": "context.retrieval.doc_427@v3",
    "capture_date": "2026-12-01"
  }
}
```

A shape for `pr-description.md`:

```
## fixture: regression <incident id or short bad-trace id>

One paragraph: what happened in production, what the user saw,
what the symptom was. Name the pinpointed field (ch. 05 /
ex. 03 verdict).

**Lineage.**
- good trace: <id>
- bad trace:  <id>
- pinpointed: context.<slot>.<item_id>@<version>
- envelope:   <snapshot URI>
- incident:   <ticket link or "n/a">

**CI evidence.**
- baseline pass: ci-run-logs/baseline-passes.txt
- regression fail: ci-run-logs/regression-fails.txt (delta
  localised to this fixture row)

**Anti-pattern self-check (ch. 06).**
I confirmed `reference` is from the good trace, not the bad
trace. The scrub preserved the regressing surface (the known-bad
envelope still fails under this row).
```

Do not treat the scaffold as a template to fill in blanks. The
surrounding prose in `pr-description.md` is the part a reviewer
actually reads.

## What to read before touching the editor

- Chapter 06 of this module, **especially** the "Three back-feed
  anti-patterns" section and the "Lineage is non-negotiable"
  section.
- Chapter 05 — the diff verdict format you depend on for
  `pinpointed_field`.
- Mod-108 ex. 01's dataset shape — the exact field names and the
  "`reference_contexts` is post-ladder" rule.
- Mod-108 ch. 06 (CI gate) — know what the gate is actually
  asserting on and how it surfaces per-row deltas. The ch. 06
  reference gate output includes per-row movers and a per-row
  CSV alongside the aggregate delta table, so a reviewer can
  trace a failure back to the fixture row that caused it; if
  your local gate only emits an aggregate pass/fail, this
  exercise needs the per-row artefact (`--verbose` flag, CSV
  export, or equivalent).
- Your project's PII / anonymisation policy. If mod-109 is not
  yet live in the pipeline, note that explicitly in
  `anonymisation-notes.md`.

## Acceptance criteria

- `new-row.jsonl` is one JSON object on one line that validates
  against (a) mod-108's dataset schema (fields from mod-108
  ex. 01) and (b) the mod-111 metadata-block schema above. No
  field is missing or empty; `incident_id` may be `null` but the
  key must be present.
- `reference` is derived from the **good** trace's output.
  State this explicitly in `pr-description.md`. (Ch. 06
  anti-pattern 2.)
- `anonymisation-notes.md` names every category of sensitive
  data present in the originating trace, the regex or policy
  used to scrub each category, and a positive confirmation of
  the residual-check pass (method named, result stated). If the
  pipeline is personal or synthetic, say so explicitly and name
  what you did instead.
- `pr-description.md` reads as a real PR body: one-paragraph
  incident narrative, the pinpointed field, both trace ids, the
  snapshot URI, links to both CI-run logs, and an explicit
  callout of at least one ch. 06 anti-pattern you avoided.
- `ci-run-logs/baseline-passes.txt` is the mod-108 CI gate (or
  your project's equivalent) running the current known-good
  envelope against the dataset containing the new row. It must
  show the new row passing. Full gate output, not a redacted
  summary.
- `ci-run-logs/regression-fails.txt` is the same gate running
  against a reintroduction of the bad envelope change. It must
  fail, and the failing delta must be localised to the new
  fixture row. If other rows fail too, the reintroduction is
  too broad; narrow it.
- The `pinpointed_field` in `new-row.jsonl` matches the ex. 03
  diff verdict verbatim. Rewriting it to a different slot
  silently breaks the lineage.
- The exercise does not instantiate any of ch. 06's three
  anti-patterns. The self-check line in `pr-description.md` is
  how you signal this.

## Stretch goals

- **Catalogue, not a single row.** Backfill with a second
  historical regression you have seen in production (or
  carefully synthesised). Mod-111's value is proportional to
  catalogue size; two rows is already a catalogue. Record both
  rows in `new-row.jsonl` (one per line) and extend the CI logs
  to cover both.
- **Tagged sub-dataset.** Write the new row(s) into a mod-111-
  specific slice of `eval_rows.jsonl` — e.g., add
  `"tags": ["mod-111-backfill"]` to the metadata block so the
  eval engineer can report "how many regressions mod-111 has
  caught in CI" as a program metric (ch. 07 preview). Extend
  the gate query to filter by the tag.
- **Dataset-refresh proposal.** Write a one-paragraph proposal
  for the ch. 07 dataset-refresh seam: how often should the
  fixture catalogue be reviewed, what the retirement criterion
  is for a fixture (the regressing surface is gone? product no
  longer uses the slot? dominated by a newer fixture?), and
  who owns the cadence. Drop it into `pr-description.md` under
  a "Follow-up" heading so the `ai-eval-engineer` peer has
  something to react to.
- **Known-bad envelope stronger check.** Beyond
  `ci-run-logs/regression-fails.txt`, record the gate failing on
  the known-bad envelope *before* anonymisation and *after*
  anonymisation. If the scrubbed row fails the known-bad
  envelope with roughly the same delta magnitude as the
  unscrubbed row, you have evidence the scrub preserved the
  regressing surface (ch. 06 anti-pattern 3).
- **Phoenix / LangSmith dataset wiring.** If your pipeline
  supports it, push the fixture row into a Phoenix or LangSmith
  dataset and re-run the mod-108 attribution query (mod-108
  ch. 05) on it to verify the pinpointed field is still
  identifiable from the eval surface. Record the
  Phoenix / LangSmith dataset id in the metadata block (as an
  extra key — the mod-108 runner ignores unknown fields per
  ch. 06). The mod-108 ch. 05 attribution query is written
  against the Phoenix / LangSmith schemas live at that
  module's capture date; if your backend has moved to a newer
  major version, re-pin the query against the current schema
  before trusting the output.
- **PR template.** Extract your `pr-description.md` structure
  into a PR template the team can reuse. This is the
  "incident-review drill" ch. 06 names as a ritual; a template
  makes the ritual repeatable.
