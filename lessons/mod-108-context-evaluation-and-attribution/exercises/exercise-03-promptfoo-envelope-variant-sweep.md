# exercise-03: Promptfoo Envelope Variant Sweep

**Estimated effort:** 2–3 hours

## Objective

Produce the **envelope-variant sweep** for *one axis of your
workload's envelope* — the deliverable-3 artefact mod-108 ch. 03
names. Pick one envelope slot you want to sweep over
(chunker, ordering, ladder shape, tool-definition length,
few-shot `K`, cache-boundary position). Build a Promptfoo
config that compares the baseline against 1–3 variant
envelopes on the same test set, using the ch. 02 Ragas metrics
plus at least one cheap assertion (latency / contains / token
budget). Ship the comparison table as a design-review
artefact.

This is where ch. 03's one-axis-per-sweep discipline is
practised. Pick one axis; keep everything else fixed.

## Prerequisites

- Chapters `02-ragas-and-the-context-shaped-metric-set.md` and
  `03-promptfoo-and-envelope-variant-sweeps.md` read.
- Exercise 01 complete: the Ragas pipeline + judge choice +
  eval dataset carry forward.
- Promptfoo installed (`npm install -g promptfoo@<pin>`).
- The Ragas bridge (`assertions/ragas_recall.py`-style shim)
  from chapter 03 either copied or written fresh.
- Budget: roughly `(num_variants × num_rows × 2)` model calls
  (one per cell for the output, one judge call per Ragas
  metric per cell). A 4-variant × 50-row sweep with two
  LLM-judged assertions runs ≈ 400 model/judge calls total;
  budget accordingly.

## What to produce

```
notes/mod-108/
  envelope-sweep/
    promptfooconfig.yaml         # the sweep config
    envelopes/
      v0_baseline.j2             # the current production envelope
      v1_<change>.j2             # variant 1
      v2_<change>.j2             # variant 2 (optional)
      v3_<change>.j2             # variant 3 (optional)
    assertions/
      ragas_recall.py            # the Ragas bridge shim
      ragas_faithfulness.py      # second metric (optional)
    tests.yaml                   # the test cases (or reuse exercise-01 eval_rows)
    results.json                 # promptfoo output
    report.html                  # promptfoo HTML viewer export
    sweep_report.md              # the headline report
    pins.yaml                    # versions, model id, judge id, repo SHA
```

## The one-axis rule

Pick **one** of the following axes. State the choice in
`sweep_report.md` with a sentence of motivation. Do **not**
combine axes in this exercise — combining is for project-103,
after each single-axis result is in.

| Axis | Variant examples | What the sweep answers |
|---|---|---|
| **Chunker** | 200-token fixed vs. 400-token header-split vs. 800-token sentence-split | Does the chunker change the Ragas numbers for *this* workload? |
| **Chunk ordering** | Score-sorted (default) vs. score-sorted-reversed vs. position-anti-sorted (gold at bottom) | How much does lost-in-the-middle actually cost on *this* workload? |
| **Ladder tier shape** | No ladder vs. 2-tier vs. 3-tier (mod-107 ch. 02) | Is the extra tier worth the complexity? |
| **Tool-def length** | Full docstring vs. one-sentence vs. no docstring | What is the tool-def budget's quality cost? |
| **Few-shot K** | 0 vs. 3 vs. 10 vs. 30 (mod-107 ch. 06) | Where does the many-shot ICL curve asymptote? |
| **Cache-boundary position** | Preamble-cached (mod-106 default) vs. preamble-and-tools-cached vs. everything-above-retrieval-cached | What is the cache / quality trade on this workload? |

## Config shape

A reference `promptfooconfig.yaml` (fit it to your sweep;
pin the Promptfoo version):

```yaml
description: "chunker-axis sweep — exercise 03"

providers:
  - id: anthropic:messages:claude-sonnet-4-5    # same as exercise 01 / 02
    config:
      temperature: 0
      max_tokens: 400

prompts:
  - file://envelopes/v0_baseline.j2
  - file://envelopes/v1_chunker_header_split.j2
  - file://envelopes/v2_chunker_sentence_split.j2

tests: file://tests.yaml

defaultTest:
  assert:
    - type: latency
      threshold: 3000
    - type: python
      value: file://assertions/ragas_recall.py
    - type: python
      value: file://assertions/ragas_faithfulness.py

outputPath: results.json
```

And a `tests.yaml` shape that mirrors exercise-01's eval rows
(reuse where you can):

```yaml
- description: "constraints from kickoff"
  vars:
    question: "What chunk-format rule did we agree in the kickoff?"
    reference: "chunks are JSON-wrapped with title and body fields."
    retrieved_contexts:
      - "…"
      - "…"

- description: "three on-call constraints"
  vars:
    question: "List the three on-call constraints."
    reference: "no-page-after-10pm, auto-rollback-on-5xx, pagerduty-escalate-30m"
    retrieved_contexts: ["…", "…", "…"]
```

## Steps

1. **Pick the axis.** State in `sweep_report.md` with one
   sentence of motivation.
2. **Define the variants.** Write each envelope as a Jinja
   template in `envelopes/`. `v0_baseline.j2` is the current
   production envelope; `v1_…`, `v2_…`, `v3_…` each change
   *one* thing about `v0`. Diff them with `git diff`.
3. **Define the test set.** Reuse exercise-01's rows where
   possible; add 2–3 workload-specific adversarial cases for
   this axis (e.g., if sweeping over chunker, add questions
   whose answer requires joining two chunks).
4. **Write / reuse the Ragas bridge.** `assertions/ragas_recall.py`
   per chapter 03. Pin the judge in the shim.
5. **Run `promptfoo eval`.** Verify the comparison HTML
   renders; verify per-row scores are populated.
6. **Write `sweep_report.md`** per the acceptance criteria.

## What to read before touching the editor

- Chapter 03 of this module.
- Promptfoo docs — the `prompts`/`providers`/`tests`/`assert`
  config shape at the version you pin. Config field names
  move between minor releases.
- Chapter 02 — specifically the dataset row shape and the
  judge-pinning discipline.
- Your workload's current envelope — it is the baseline.

## Acceptance criteria

- `pins.yaml` captures Promptfoo version, Ragas version, model
  id, judge id, capture date, baseline envelope SHA, variant
  envelope SHAs. Nothing missing.
- `envelopes/` contains **at least v0 and one variant**. A
  `git diff v0_baseline.j2 v1_<change>.j2` shows *one axis
  of change*.
- `results.json` has per-row scores for **every (variant ×
  row)** cell.
- `report.html` renders cleanly (Promptfoo's default viewer).
- `sweep_report.md` contains:
  1. **Axis + motivation.** The one-axis choice in a
     sentence.
  2. **Variant definitions.** Table of variants, each with a
     one-line description of what it changes relative to v0.
  3. **Headline table.** For each variant, mean +
     stdev / p10 of context precision, context recall,
     faithfulness, sufficiency, mean latency ms, p95 input
     tokens. Delta vs. v0 for each metric.
  4. **Winner.** One sentence: which variant wins (and on
     which metric). "Mixed" is an acceptable answer if
     the variants trade off; explicitly cite the trade.
  5. **Row-level movers.** The 3 rows with the largest wins
     and the 3 rows with the largest losses relative to v0.
     Each with a one-line hypothesis for why.
  6. **Noise-band check.** If the delta is within the
     exercise-01 noise band (or the stretch-goal noise band
     from exercise 01), say so. "Within noise" is a
     legitimate conclusion.
  7. **Next step.** What the design would do with this
     result — ship, re-run with a second axis, escalate to
     the eval peer, discard.
- The sweep enforces the **one-axis rule**: all variants
  differ from v0 along the one declared axis and nothing else.
  Reviewers should be able to verify by diffing.
- The judge is **pinned** in the Ragas bridge shim and in
  `pins.yaml`.

## Stretch goals

- **Full 2× 2 ablation.** If you have two axes you want to
  sweep, run both as single-axis sweeps *and* a combined 2×2
  sweep. Compare the "additive" prediction (v1 + v2
  independently) against the measured interaction. Often the
  interaction is near-zero; occasionally it is not.
- **LLM-rubric assertion.** Add a `llm-rubric` assertion with
  a workload-specific rubric (e.g., "did the answer cite the
  specific policy section?"). Note the rubric's cost per row
  and its agreement with the Ragas metrics.
- **Cost sheet integration.** Compute `cost_delta_per_1k_calls`
  for each variant using the mod-106 budget sheet; add a
  column to the headline table. Some variants that look like
  quality wins are not worth the token delta.
- **Baseline cache.** Pre-compute v0's results and cache them
  keyed on `(baseline_sha, judge_id, dataset_tag)`. Re-use in
  subsequent sweeps. This is the precursor to the exercise-05
  CI gate's baseline cache.
- **Phoenix integration.** Export the sweep's traces to
  Phoenix (chapter 05); verify the slot-tag schema carries
  through. Picks up the exercise-04 attribution stepping
  stone.
- **Noise control re-run.** Run v0 vs. v0 (same envelope on
  both sides of the sweep) as a sanity check. The deltas
  should sit inside the noise band. If they don't, the sweep
  is noisier than exercise 01's measurement — investigate.
