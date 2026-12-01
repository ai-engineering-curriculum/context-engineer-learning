# From Regression to Eval Fixture — The Back-Feed

## Motivation — closing the loop

Chapter 05 localised a context regression: a bad trace, a good
trace, and a pinpointed field — slot, item, version — that
explains the divergence. That is useful for one incident. It is
not useful for the *next* incident, because nothing in mod-111
so far has written the lesson down anywhere a CI job can read.

This chapter closes the loop. A localised regression is
**back-fed** into mod-108's `eval_rows.jsonl` as a permanent
fixture, with lineage pointers back to the originating trace.
From that moment on, the mod-108 CI gate (mod-108 ch. 06) will
run every future envelope change against this row. The same
regression cannot land twice unless a human overrides the gate
with a reason — and overrides are logged (mod-108 ch. 06).

Said plainly:

- Without back-feed, the mod-108 gate is only as strong as the
  fixture set the eval team seeded it with. Everything production
  taught the team about its own failure modes is lost.
- With back-feed, the fixture set grows monotonically with the
  team's operational experience. Each incident buys a permanent
  guard.
- Mod-111 is the system that keeps the mod-108 gate **honest
  against production**. The two modules are complementary; the
  back-feed is the seam.

The ethos: *once we learn a lesson, we remember it* — and
"remember" means the gate remembers, not the team. Team memory
has a half-life. The fixture catalogue does not.

## The fixture format (JSON + the extended metadata block)

The fixture must slot into mod-108's existing `eval_rows.jsonl`
schema (defined in mod-108 ex. 01) so the existing CI gate picks
it up without modification. Mod-111 adds a `metadata` block
carrying **lineage** back to the trace the fixture came from.

```json
{
  "question": "<user turn / task text, verbatim from the bad trace>",
  "reference": "<the answer that the good trace produced>",
  "reference_contexts": [
    "<chunk present in the good trace's envelope>",
    "<...>"
  ],
  "metadata": {
    "source_trace_id": "<bad-trace-id>",
    "baseline_trace_id": "<good-trace-id>",
    "incident_id": "<optional ticket / PagerDuty / Jira id>",
    "envelope_snapshot_uri": "<storage URI of the good envelope bytes>",
    "pinpointed_field": "context.item.{slot}.{item_id}@{version}",
    "capture_date": "YYYY-MM-DD"
  }
}
```

Three things the schema makes explicit:

- **`question` / `reference` / `reference_contexts` are mod-108
  ex. 01 fields.** The Ragas runner and the Promptfoo asserts
  already know how to read them. No tooling change is required
  to start gating on a new fixture; writing the row is enough.
- **`reference` is what the *good* trace produced, not what the
  bad trace produced.** This is the single most load-bearing
  rule in the chapter. A fixture whose `reference` is the bad
  output codifies the regression as the expected behaviour. The
  anti-pattern section below belabours the point.
- **The `metadata` block is mod-111's extension.** Mod-108's
  runner ignores unknown fields; mod-111 tooling (and human
  reviewers) read the block to trace a failing fixture back to
  its originating incident. The `pinpointed_field` carries the
  ch. 05 diff verdict directly; a future reviewer sees *which
  slot and item the fixture is guarding* without rerunning the
  diff.

<!-- needs-research: confirm that the Ragas 0.2.x and Promptfoo
0.76.x readers ignore extra top-level `metadata` keys rather than
erroring; this has been true across recent minor versions but is
worth a version-pinned check before the pattern is codified in
house style. -->

## The back-feed workflow (numbered)

Pseudocode — the shape is small and should stay that way.

```
# Inputs from chapter 05:
#   good_trace_id   — the trace that produced the right answer
#   bad_trace_id    — the trace that produced the regression
#   pinpointed      — "context.item.{slot}.{item_id}@{version}"
#   incident_id     — optional, from on-call / ticket system

def back_feed(good_trace_id, bad_trace_id, pinpointed, incident_id=None):
    # 1. Rehydrate both traces from the forensic store (ch. 04).
    good = fetch_trace(good_trace_id)
    bad  = fetch_trace(bad_trace_id)

    # 2. Extract the question and the known-good answer.
    #    `question` is the user turn or task — verbatim from the bad trace,
    #    because that is the turn the regression occurred on.
    question  = bad.input.user_turn
    reference = good.output.text

    # 3. Pull the good envelope's retrieval chunks as reference_contexts.
    reference_contexts = [item.text for item in good.envelope.retrieval_items]

    # 4. Anonymise. See "Anonymisation at the fixture boundary" below.
    question           = scrub(question)
    reference          = scrub(reference)
    reference_contexts = [scrub(c) for c in reference_contexts]

    # 5. Build the fixture row.
    row = {
        "question": question,
        "reference": reference,
        "reference_contexts": reference_contexts,
        "metadata": {
            "source_trace_id":        bad_trace_id,
            "baseline_trace_id":      good_trace_id,
            "incident_id":            incident_id,
            "envelope_snapshot_uri":  good.envelope.snapshot_uri,
            "pinpointed_field":       pinpointed,
            "capture_date":           today_iso(),
        },
    }

    # 6. Append to the mod-108 eval dataset.
    append_jsonl("eval/dataset/eval_rows.jsonl", row)

    # 7. Re-run the mod-108 baseline against the expanded dataset.
    #    The known-good envelope MUST still pass on the new row.
    #    If it does not, the fixture is mis-written or anonymisation
    #    has lost signal; investigate before opening the PR.
    assert baseline_envelope_passes(row)

    # 8. Open a PR titled "fixture: regression <incident_id>",
    #    body cites the trace ids and the ch. 05 diff artefact.
    open_pr(branch=f"fixture-{incident_id or bad_trace_id[:8]}")
```

The steps in prose, for completeness:

1. **Start from ch. 05's three outputs.** Good trace id, bad
   trace id, pinpointed field. If any one of the three is
   missing, stop — back-feed has nothing to assert against.
2. **Extract `question` and `reference`.** `question` is the
   user turn from the *bad* trace (that is the turn under test);
   `reference` is the output the *good* trace produced on an
   equivalent envelope. If the bad trace's output *is* the
   regression — hallucination, wrong tool call, silent empty —
   then `reference` deliberately diverges from it. That
   divergence is the new assertion.
3. **Anonymise.** Mod-109's PII seam handles this if the pipeline
   has one; otherwise do the minimum-viable scrub (regex over
   known PII fields in the request schema, flag residuals for
   human review). The anonymisation contract is in its own
   section below.
4. **Append to `eval_rows.jsonl`.** One JSON object per line, in
   the mod-108 dataset directory, with the lineage block.
5. **Re-run the mod-108 baseline.** Confirm the known-good
   envelope still passes on the expanded dataset. If it does
   not, either the fixture is mis-written (the `reference` is
   wrong), the anonymisation has destroyed signal (see
   anti-pattern 3 below), or the pinpointed field was
   mis-localised in ch. 05.
6. **Open a PR.** The mod-108 CI gate (mod-108 ch. 06) runs on
   envelope-relevant paths; once merged, every subsequent
   envelope change is gated on the new row. The gate does the
   remembering from here on.

The workflow is deliberately boring. The novelty was in ch. 05
(localising the regression); back-feed is clerical, and clerical
is what makes it reliable.

## Lineage is non-negotiable (why `source_trace_id` matters)

Six months from now, a fixture named `row_247` fails on an
otherwise-innocuous ladder-tuning PR. A reviewer opens the diff,
sees a context-recall regression of −0.07 on that row, and asks:
*what is this row actually testing?*

Without lineage, the answer is in whichever engineer's head
remembers that quarter's incident. That memory is not reliable.

With lineage, the answer is in the row:

- `metadata.source_trace_id` points to the original bad trace;
  the reviewer pulls it from the forensic store (ch. 04) and
  reads what was going wrong in production.
- `metadata.baseline_trace_id` points to the good trace; the
  reviewer sees what the right behaviour looks like side-by-side.
- `metadata.envelope_snapshot_uri` points to the envelope bytes
  that produced the right behaviour; the reviewer can replay
  the good call exactly (ch. 04's replayability bar).
- `metadata.pinpointed_field` names the slot and item that was
  the ch. 05 verdict; the reviewer knows which part of the
  envelope the fixture is guarding.
- `metadata.incident_id` (optional) links to the ticket; the
  reviewer reads the on-call narrative.

Three uses of lineage that only work if the fields are present:

1. **Audit** — "which fixtures came from production incidents vs.
   synthetic seeding?" is a one-line query over the lineage
   block. Without it, the fixture catalogue is a flat pile.
2. **Dedup** — two incidents on the same slot-item are not two
   fixtures; they are one fixture with an updated reference.
   The `pinpointed_field` is the dedup key.
3. **Decay review** — when the fixture catalogue is reviewed for
   staleness (ai-eval-engineer's territory, ch. 07), the
   `capture_date` and `incident_id` are how the eval engineer
   decides which rows to retire.

The practical rule: **a fixture without `source_trace_id` is not
a mod-111 fixture.** Reject the PR; ask for the lineage block to
be filled in. The PR template should enforce it.

## Anonymisation at the fixture boundary

Production traces carry user identity, free-text input, tool
arguments, retrieval chunks from internal corpora — many of
which are PII-bearing or confidential. The fixture file ships
into source control; anonymisation at the fixture boundary is
therefore a hard requirement, not a nice-to-have.

The mod-111 position is deliberately narrow. Fixture
anonymisation is a **last-mile scrub**, not a replacement for
the mod-109 anonymisation surface:

- **If the pipeline already has a mod-109 anonymiser**, call it
  from the back-feed workflow. One source of truth for what
  counts as PII in this system; the back-feed inherits it.
- **If the pipeline does not**, the back-feed does the
  minimum-viable scrub: a regex pass over known PII fields in
  the request schema (emails, phone numbers, internal ids
  matching a known pattern), with a human review step before
  the PR opens. The residuals — free-text that may contain PII
  the regex missed — get flagged for the reviewer, not
  silently landed.

<!-- needs-research: the house-style list of PII regexes for
free-text scrubbing has been framework-specific in every shop
I've seen; treat the list above as illustrative and defer to the
mod-109 anonymisation surface where one exists. -->

The **shape-preservation constraint** is what makes
fixture-anonymisation different from logging anonymisation. The
fixture must still exercise the regressing surface after the
scrub. If the bad trace regressed because the retrieval returned
a chunk containing an email, and the scrub strips the email
until the chunk is empty, the fixture no longer tests anything.
See anti-pattern 3 below. The rule: **scrub identity, keep
shape.** Replace `"alice@example.com"` with `"user@example.test"`,
not with `""`. Replace `"555-0100"` with `"555-0100"` (a
pre-cleared placeholder), not with `[REDACTED]`.

Operationally: the back-feed script emits a *scrub diff* alongside
the fixture row — original vs scrubbed, side by side, in the PR
description. The reviewer confirms the scrub is tight enough to
ship and loose enough to still exercise the regression. The scrub
diff is reviewed; it is not committed.

## The incident-review drill (make it a checklist item)

Mod-111 is a ritual as much as a tooling stack. The ritual is:

> **At the end of every context-regression incident, before the
> ticket closes, open the fixture PR.**

Make it a line item in the on-call runbook, next to "post-mortem
scheduled" and "customer comms sent". A ticket does not close
while the fixture PR is open or missing.

The reason for making it a *pre-close* step and not a *follow-up*
step is unsentimental: follow-ups accumulate. The regression is
fresh in the on-call's head *now*. Three weeks from now, when
the follow-up ticket surfaces during a backlog groom, it is a
chore. The fixture gets skipped, the lesson is not written down,
and the same incident re-lands on a different quarter's on-call.

Checklist shape:

```
[ ] Incident rooted (ch. 05 diff artefact attached)
[ ] Good trace id  : ___________________
[ ] Bad trace id   : ___________________
[ ] Pinpointed field: ___________________
[ ] Fixture PR opened: ___________________  (link)
[ ] Fixture PR merged: ___________________  (link)
[ ] Mod-108 CI gate green on main after merge
[ ] Incident closed
```

The last three bullets are the gate between "we think we fixed
it" and "the gate will catch it next time". Close the ticket
when the gate catches it, not before.

## Three back-feed anti-patterns

### 1. Shipping a fixture without the lineage block

**Symptom:** `eval_rows.jsonl` has a new row; `metadata` is
missing or stripped to `{}`.

**Failure mode:** six months later, the row fails in CI and
nobody knows what it was for. The reviewer either (a) overrides
the gate because "it's just a flaky row" — reintroducing the
regression — or (b) stalls the PR while they archaeologise.
Both outcomes defeat the back-feed.

**Fix:** enforce the lineage block in the fixture PR template;
reject PRs that omit `source_trace_id`. A linter over
`eval_rows.jsonl` that checks `metadata.source_trace_id` is
present and resolves against the trace store is one evening's
work; add it to the mod-108 CI job.

### 2. Writing `reference` against the bad trace's output

**Symptom:** the fixture `reference` field contains the output
the production regression produced, not the output the
known-good envelope produced.

**Failure mode:** the mod-108 gate now **enforces the
regression**. Future envelope changes that would correct the
regression fail the gate. The team learns to override the gate.
The fixture catalogue silently codifies bad behaviour.

**Fix:** the back-feed workflow pulls `reference` from the *good*
trace's output, not the bad one. The source variable names in
step 2 above are deliberately `good.output.text`, not
`bad.output.text`. A code review checklist: *"which trace did
`reference` come from?"* is one question that catches the
mistake every time.

### 3. Anonymising the regressing surface out of the fixture

**Symptom:** the scrub was aggressive. The retrieval chunk that
was the ch. 05 pinpointed item is now empty, or the question
text no longer contains the token that triggered the regression.

**Failure mode:** the fixture passes under *any* envelope,
because there is nothing left to regress against. The gate
thinks it is guarding the incident; it is guarding a tautology.

**Fix:** the back-feed workflow re-runs the mod-108 baseline
against the new row before opening the PR (step 7 of the
pseudocode) and, as a stronger check, re-runs the **known-bad
envelope** too. If the scrubbed fixture doesn't fail under the
known-bad envelope, the anonymisation has lost the regressing
signal. Re-scrub with shape preservation; rerun both checks.

<!-- needs-research: the known-bad envelope re-run is cheap
when the bad envelope is still reachable in git history; if the
regression was fixed by overwriting a config file with no
history, the bad envelope may need to be reconstructed from the
bad trace's envelope-snapshot URI. Mod-111 ch. 04's
replayability bar makes this possible in principle; worth a
pointer when ch. 04's final wording is settled. -->

## The ai-eval-engineer seam — fixture-set lifecycle hand-off (preview of ch. 07)

The back-feed is mod-111's contribution to the fixture
catalogue. Once the catalogue exists, its **lifecycle** —
growth rate, decay, refresh cadence, representativeness, drift
against production — is the `ai-eval-engineer` peer's
territory, not the context engineer's. Ch. 07 picks up this
seam in detail; the contract in one line:

> *Mod-111 writes fixtures from incidents; `ai-eval-engineer`
> owns what the fixture set looks like at a dataset level.*

Concretely, ch. 07 will cover:

- When to retire a fixture (the regressing surface is gone; the
  product no longer uses the slot; the fixture is now
  dominated by newer, better-targeted rows for the same shape).
- How to stratify the catalogue (incident-sourced vs. seeded vs.
  synthetic; by slot, by regression class, by capture date).
- The dataset-refresh cadence against production distribution
  drift — the eval dataset must track what real users are doing,
  not what they were doing a year ago.
- Statistical representativeness checks — is this fixture set
  actually a sample of the production workload, or has it
  drifted into a corpus of pathologies?

Mod-111's job stops at *producing* the row. Ch. 07 is where the
hand-off to eval ownership is spelled out.

## What this chapter is *not* teaching

- **Not the full dataset-refresh cadence.** Monthly? Quarterly?
  Rolling 90-day window? That is `ai-eval-engineer`'s altitude
  and depends on workload volatility. Ch. 07 names the seam;
  the cadence is defined by the peer.
- **Not adversarial fixture generation.** Red-team fixtures,
  jailbreak attempts, synthetic adversarial rows — those come
  from `model-evaluation-engineer` and `ai-risk-engineer`.
  Mod-111's fixtures are *reactive* (a regression happened, we
  guard against it), not *proactive* (a team imagined a failure
  mode and wrote a row to test for it). Both are legitimate;
  they are different sources.
- **Not sufficient-coverage claims.** A catalogue of back-fed
  fixtures covers the regressions that have happened. It does
  not cover regressions that have not happened yet. The gate
  this chapter feeds is a floor on regression detection, not a
  ceiling on quality. Coverage arguments are
  `ai-eval-engineer`'s territory per ch. 07.
- **Not production A/B gating.** The mod-108 CI gate blocks
  *merges*. It does not gate *traffic*. Online quality
  guardrails and canary gates belong to mod-109 and the broader
  mod-111 observability posture (chs. 02–03), not to the fixture
  catalogue.

## Summary

- A localised regression (ch. 05) becomes a permanent eval
  fixture by appending one row to mod-108's `eval_rows.jsonl`
  with a `metadata` block carrying lineage back to the trace.
  From that moment, the mod-108 CI gate (mod-108 ch. 06) guards
  against recurrence automatically.
- The fixture `reference` is the output the **good** trace
  produced; writing it against the bad trace's output codifies
  the regression. This is the load-bearing invariant of the
  whole pattern.
- Lineage — `source_trace_id`, `baseline_trace_id`,
  `envelope_snapshot_uri`, `pinpointed_field`, `incident_id`,
  `capture_date` — is non-negotiable. Reject fixture PRs that
  omit it; add a linter that enforces it.
- Anonymise at the fixture boundary with shape preservation:
  scrub identity, keep the regressing surface. The back-feed
  workflow re-runs the baseline against the scrubbed row (and,
  where possible, the known-bad envelope too) to confirm the
  fixture still exercises the regression.
- Make the fixture PR a pre-close checklist item in the on-call
  runbook. Follow-ups accumulate; pre-close steps do not.
- Chapter 07 picks up the `ai-eval-engineer` seam: once the
  catalogue exists, its lifecycle — refresh cadence,
  stratification, representativeness, retirement — is the peer's
  territory. Mod-111 produces the row; eval owns the dataset.
