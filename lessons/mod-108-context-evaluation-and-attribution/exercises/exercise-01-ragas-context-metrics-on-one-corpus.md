# exercise-01: Ragas Context Metrics On One Corpus

**Estimated effort:** 2–3 hours

## Objective

Produce the **context-metric sheet** for *your target workload*
— the deliverable-1 artefact mod-108 ch. 02 names. One run of
Ragas against one eval dataset, on one envelope, with one
pinned judge, producing all four context-shaped metrics
(**context precision, context recall, faithfulness, context
sufficiency**) at both the per-row and aggregate level. The
sheet becomes the baseline every later mod-108 deliverable
reads against.

This is not "a demo of Ragas". It is a committed artefact a
peer can clone and reproduce, pinned at every layer the
numbers depend on.

## Prerequisites

- Chapters `01-why-context-eval-needs-its-own-metric-set.md`
  and `02-ragas-and-the-context-shaped-metric-set.md` read.
- An existing RAG-shaped pipeline carried from mod-103 (or a
  minimal substitute if the prior module's pipeline is not
  available — the exercise supports either).
- API credentials for (a) the model the pipeline runs under
  and (b) a *different-family* judge model for the Ragas
  LLM-judged metrics.
- A Python environment pinned to `ragas>=0.2` (or the latest
  stable Ragas release at your capture date). Note the version
  explicitly; the schemas change across major Ragas releases.
- Enough budget for `(≥ 25 rows) × (one model call per row) +
  (judge call per metric per row)`. Typically a few dollars at
  mini-tier model prices; verify against your workload's
  cost profile.

## What to produce

```
notes/mod-108/
  ragas-context-metrics/
    pipeline.py               # the workload's RAG pipeline (or a minimal substitute)
    eval_rows.jsonl           # the eval dataset (see "Dataset shape" below)
    run.py                    # the Ragas runner
    results.csv               # per-row scores, with pins baked in
    aggregate.md              # the headline table + the per-metric reading
    pins.yaml                 # version pins (see "Reproducibility pins" below)
```

## Dataset shape

The eval dataset is the input the chapter-02 Ragas runner
consumes. One `eval_rows.jsonl` line per question, each row
with:

```json
{
  "question": "What is the on-call escalation delay policy?",
  "reference": "PagerDuty escalation is set at 30 minutes after no acknowledgement.",
  "reference_contexts": [
    "On-call policy §3.2: PagerDuty escalates after 30 minutes with no ack.",
    "Acknowledgement rules: an ack within 5 minutes stops the escalation timer."
  ]
}
```

Rules:

- **≥ 25 rows.** Below 25, the per-row scores are noisier than
  the signal you care about. 50–100 is the practical sweet
  spot for exercise 01; 1000 is the eval-engineer peer's
  altitude.
- **Mix the shapes.** Include at least: direct single-fact
  retrieval (3+), multi-hop over two chunks (3+), questions
  where the corpus *doesn't* contain the answer (2+ — these
  let sufficiency work), and at least one adversarial row
  that your production envelope currently fails on.
- **`reference` is the ground-truth answer**, as short as is
  natural. Recall and faithfulness both decompose this; a
  bloated reference inflates the claim count without helping.
- **`reference_contexts`** is optional — Ragas's
  `LLMContextPrecisionWithReference` uses it when provided,
  falling back to the `reference` otherwise. Populate it for
  rows where you can; leave it out for rows where you
  cannot.

Keep the dataset hand-authored for this exercise. The
synthetic-generation + coverage-sampling techniques are the
`ai-eval-engineer` peer's territory; you can engage them for
project-103.

## Reproducibility pins

`pins.yaml` captures every variable the numbers depend on. A
future reviewer must be able to reconstruct the run from this
file alone.

```yaml
# pins.yaml — part of the deliverable, not an afterthought.
capture_date: "2026-01-15"              # the day you ran it
model_under_test:
  provider: anthropic
  id: claude-sonnet-4-5                 # example
  temperature: 0
  max_tokens: 400
judge_model:
  provider: openai
  id: gpt-4o-mini                       # example; cross-family from model_under_test
  temperature: 0
ragas_version: "0.2.11"                 # pin to what you install
pipeline_sha: "<git sha of this repo at run time>"
dataset_tag: "v1.0"                     # bump on any dataset change
num_rows: 50
```

## Steps

1. **Pick the workload.** Which product feature / agent / RAG
   pipeline are you measuring? Document it in `aggregate.md`
   in one paragraph.
2. **Pick the judge.** Cross-family from the model-under-test;
   pin the id in `pins.yaml`. Note your rationale for the
   choice (cost, family, availability).
3. **Author the eval dataset.** Hand-write ≥ 25 rows with the
   shape above. Mix the shapes; include adversarial cases.
4. **Instrument the pipeline to return post-ladder contexts.**
   If your pipeline retrieves 20 chunks and the ladder cuts to
   5, Ragas's `retrieved_contexts` is 5, not 20. Return
   whatever is actually in the envelope for the call. (The
   mod-107 ladder is the canonical place this bites.)
5. **Run the pipeline over every row.** Capture the response
   and the post-ladder `retrieved_contexts`. Store as a
   `SingleTurnSample` per ch. 02.
6. **Run Ragas** with the four metrics (precision, recall,
   faithfulness, sufficiency). Save per-row scores to
   `results.csv`.
7. **Write `aggregate.md`.** Follow the acceptance criteria
   below.

## A reference scaffold

A reference shape (do **not** submit this exact script — fit
it to your pipeline):

```python
# run.py
import json, pathlib, yaml
from ragas import evaluate
from ragas.metrics import (
    LLMContextPrecisionWithReference,
    LLMContextRecall,
    Faithfulness,
    ContextSufficiency,  # pin the exact name against your Ragas version
)
from ragas.dataset_schema import EvaluationDataset, SingleTurnSample
from ragas.llms import LangchainLLMWrapper
from langchain_openai import ChatOpenAI   # use your judge provider
from pipeline import answer_with_rag       # your workload's pipeline

PINS = yaml.safe_load(open("pins.yaml"))
ROWS = [json.loads(l) for l in open("eval_rows.jsonl")]

samples = []
for row in ROWS:
    response, chunks = answer_with_rag(row["question"])
    samples.append(SingleTurnSample(
        user_input=row["question"],
        retrieved_contexts=chunks,
        response=response,
        reference=row["reference"],
    ))

judge = LangchainLLMWrapper(
    ChatOpenAI(model=PINS["judge_model"]["id"], temperature=0)
)

result = evaluate(
    dataset=EvaluationDataset(samples=samples),
    metrics=[
        LLMContextPrecisionWithReference(),
        LLMContextRecall(),
        Faithfulness(),
        ContextSufficiency(),
    ],
    llm=judge,
)

df = result.to_pandas()
# attach pins so the CSV is self-describing
for k, v in PINS.items():
    df[f"pin.{k}"] = json.dumps(v) if not isinstance(v, str) else v
df.to_csv("results.csv", index=False)
print(df.describe())
```

## What to read before touching the editor

- Chapter 02 of this module, start to finish.
- Ragas docs — the Metrics overview and the schema reference
  for your pinned version. Column names drift between
  releases; cite the version.
- Your model-under-test provider's docs on temperature +
  deterministic sampling. Non-zero temperature is a hidden
  source of noise.
- Your judge provider's docs on structured-output / JSON mode
  (Ragas uses it under the hood where available).

## Acceptance criteria

- `eval_rows.jsonl` contains **≥ 25 hand-authored rows**, with
  the row-shape distribution the brief names. Count each shape
  in `aggregate.md`.
- `pins.yaml` captures model id, judge id, Ragas version,
  pipeline SHA, dataset tag, capture date, temperature,
  max_tokens. Nothing is missing.
- `results.csv` contains **one row per eval row** with all
  four metrics (precision, recall, faithfulness, sufficiency)
  and the pin fields echoed into each row.
- `aggregate.md` contains:
  1. **Setup.** The workload described in one paragraph.
     Pins echoed from `pins.yaml`.
  2. **Headline table.** Mean of each metric with its
     stdev across rows. The p10 alongside the mean for each
     metric.
  3. **Per-metric reading.** One paragraph per metric naming
     the surface it points at *for this workload* and whether
     it is strong, weak, or unsurprising.
  4. **Three rows to open in Phoenix.** The three worst rows
     by combined score, named by question, with a one-line
     hypothesis for each about which slot is at fault. This
     is the attribution lead for exercise 04.
  5. **What would improve this envelope by 1 point?** One
     short paragraph naming the slot the context engineer
     would most likely touch next (retrieval? ladder?
     preamble?) and why.
- The pipeline returns the **post-ladder** retrieved contexts,
  not the pre-ladder retrieval output. State this in the
  aggregate's Setup.
- The judge is from a **different family** than the
  model-under-test. State this in the aggregate's Setup and
  justify in one sentence.
- Running `run.py` twice with the same pins and the same
  dataset produces results whose per-row scores differ by **no
  more than** the Ragas judge noise (typically ≤ ±0.1 per row
  for LLM-judged metrics). State the variance you observed
  across a re-run in a footnote.

## Stretch goals

- **Noise-band estimation.** Run the same pipeline against the
  same dataset 10 times without changing anything else;
  compute per-metric stdev. Save as `noise_band.csv`. This is
  the artefact the chapter-06 CI gate thresholds will consume
  in exercise 05 — doing it now saves the re-run later.
- **Second judge comparison.** Swap the judge for a second
  model (same family or different) and re-run. Report the
  per-row score correlation; flag rows where the two judges
  disagree by more than 0.2. This is the manual precursor to
  the `ai-eval-engineer` peer's kappa study.
- **Augment with a classical metric.** For a factual-QA
  workload, add an **exact-match / F1** score against the
  reference as a non-LLM-judged number. Compare against
  faithfulness / recall; where the metrics disagree is a lead.
- **Instrument Phoenix.** Wire the ch. 05 slot-tag schema into
  the pipeline for this run (even if minimal). This pre-loads
  exercise 04 with traces that are already slot-tagged.
- **Dataset refresh seam.** Note in `aggregate.md` one
  assumption you made about the dataset (what's missing, what
  shape of case you could not generate). This note is the
  starting point for the `ai-eval-engineer` handoff
  conversation.
