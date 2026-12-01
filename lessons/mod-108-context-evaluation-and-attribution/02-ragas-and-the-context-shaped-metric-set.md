# Ragas and the Context-Shaped Metric Set

## Motivation

Chapter 01 named the four questions: *is the slice mostly
signal, did the needed facts make it in, did the model stick to
what it was given, was the context enough.* This chapter cashes
those four questions into numbers with Ragas, the reference
open-source harness the Ragas team publishes for context-shaped
evaluation of RAG-and-agent systems.

Why Ragas, concretely:

1. It ships a reference implementation of each of the four
   metrics the chapter-01 table named, built against the same
   RAG shape mod-103 produces.
2. Its metrics are **per-call** (not corpus-level averages
   surfacing only at a dashboard), which matches the per-call
   altitude the context engineer needs for attribution
   (chapter 05) and CI gating (chapter 06).
3. It is one of the harnesses the OpenTelemetry GenAI semantic
   conventions already map cleanly to (mod-111 picks that up),
   so a Ragas run plugged into a trace can land in Phoenix /
   Langfuse without re-instrumentation.

Chapter 03 picks up Promptfoo for *variant sweeps*; the two
harnesses compose — Ragas gives you the metrics, Promptfoo gives
you the A/B machinery. This chapter stays on the metric
definitions and on running them cleanly on *one* envelope
version over *one* corpus.

## The dataset shape Ragas expects

Ragas's metrics are defined against a four-column row. Internalise
the row shape before writing code — everything else in the
chapter cashes it out:

| Column | What it holds | Where it comes from |
|---|---|---|
| **`question`** (or `user_input`) | The user's question for this call. | The eval dataset you author. |
| **`retrieved_contexts`** | The ordered list of chunks that made it into the envelope *for this call*. | Your retrieval + ladder output (mod-103 + mod-107). |
| **`response`** (or `answer`) | The model's response to the call. | The call you are measuring. |
| **`reference`** (or `ground_truth`) | The correct / expected answer, when authored. | The eval dataset you author. |

Several metrics also want a **`reference_contexts`** column — the
chunks a labeller (or an LLM-judge) identified as the ones that
*ought* to have supported the answer. If that column is
unavailable, Ragas's "LLM-based" metric variants substitute an
LLM-judge; see "Judge choice" below.

<!-- needs-research: confirm current Ragas column names against
the live docs on capture date. The Ragas project renamed some
schemas between v0.1 and v0.2; cite the version used. -->

The row shape is the API contract between the context pipeline
and the eval harness. Fixing it precisely is the point of
exercise 01.

## The four metrics, one at a time

Each subsection names the metric, the question it answers, the
score range, the input columns it needs, and the surface a bad
score points at. Keep the chapter-01 picture open.

### Context Precision — "is the retrieved slice mostly signal?"

**Question:** Of the chunks in `retrieved_contexts`, how many
were actually relevant to answering the question?

**Score range:** 0 to 1. Higher is better.

**Needs:** `question`, `retrieved_contexts`, and either
`reference` or `reference_contexts` (so Ragas can decide which
chunks were relevant).

**Mechanism:** Ragas computes, for each chunk in
`retrieved_contexts`, whether it is relevant to the question
(either by LLM-judge against the reference, or by comparison to
the `reference_contexts` list). It then takes the
*precision@k* over the ranking — roughly, a weighted mean that
rewards relevant chunks appearing *earlier* in the list more
than ones appearing later.

**Bad score points at:**

- Retrieval top-k too generous → noise chunks are in.
- Re-rank missing or miscalibrated → relevant chunks buried.
- Chunker boundaries wrong → chunks carry irrelevant neighbours.
- Ladder keep-policy (mod-107 ch. 02) keeps too much.

### Context Recall — "did the needed facts make it in?"

**Question:** Of the facts in the ground-truth answer, how many
were *supported* by something in `retrieved_contexts`?

**Score range:** 0 to 1. Higher is better.

**Needs:** `question`, `retrieved_contexts`, and `reference`.

**Mechanism:** Ragas decomposes the `reference` into atomic
claims (via LLM), then checks for each claim whether at least
one chunk in `retrieved_contexts` supports it. Recall is the
fraction of supported claims.

**Bad score points at:**

- Retrieval candidate pool too narrow or embedder miscalibrated
  for the domain.
- Top-k too small → the right chunk was retrieved but cut.
- Chunker shattered the claim across two chunks, neither of
  which supports it alone.
- The ladder's cold-tier rewrite (mod-107) collapsed the
  supporting detail.
- Rare but real: the ground truth itself is wrong.

### Faithfulness — "did the model stick to what it was given?"

**Question:** Of the claims in the `response`, how many are
supported by something in `retrieved_contexts`?

**Score range:** 0 to 1. Higher is better.

**Needs:** `question`, `retrieved_contexts`, and `response`
(note: does NOT need `reference`).

**Mechanism:** Ragas decomposes the response into atomic claims,
then checks each against the retrieved contexts. Faithfulness
is the fraction of response-claims that are grounded. Claims
not grounded are the ones to investigate — the response went
beyond what the context licensed.

**Bad score points at:**

- Preamble / grounding instructions in the system prompt are
  weak or missing (mod-102).
- Model is reaching into its parametric memory (common when the
  context *looks* adequate but the real answer requires a fact
  the corpus happens to share with pre-training).
- Ordering problem: the supporting chunk is in the window but in
  the dead zone (mod-107 ch. 01).
- Few-shot examples teaching a style that includes unsourced
  claims.

### Context Sufficiency — "was the context *enough*?"

**Question:** Can the question even be answered from
`retrieved_contexts`, or is the supporting evidence missing
entirely?

**Score range:** 0 to 1. Higher is better.

**Needs:** `question`, `retrieved_contexts`, and `reference`.

**Mechanism:** Ragas asks (via LLM-judge) whether the retrieved
contexts contain enough information to answer the question.
This is coarser than recall — recall asks "is each claim
supported"; sufficiency asks "is there enough signal in
aggregate". A context can have high recall (every ground-truth
claim is at least partly supported) and still be insufficient
(no single chunk can be strung together into the answer).

<!-- needs-research: Ragas has multiple sufficiency-adjacent
metrics across versions (answer relevancy, context sufficiency,
noise sensitivity). Confirm the exact metric name and definition
against the Ragas version pinned in the exercise harness. -->

**Bad score points at:**

- Corpus itself does not contain the answer (ingest / coverage
  is the fix, not retrieval tuning).
- Retrieval top-k too small to connect multi-hop reasoning.
- Memory layer missing a persistent fact the user is relying on
  (mod-104).

### A one-line mapping back to chapter 01

| Metric | Answers | Bad score points at |
|---|---|---|
| Context Precision | "is the slice mostly signal?" | retrieval + rerank + chunker |
| Context Recall | "did the needed facts make it in?" | retrieval + chunker + ladder prune |
| Faithfulness | "did the model stick to what it was given?" | prompt grounding + ordering |
| Context Sufficiency | "was the context enough?" | corpus coverage + top-k + memory |

If a design review is only allowed to carry four numbers for the
envelope, these are the four.

## Running Ragas on one corpus — the shape of the code

A minimal, provider-neutral shape. The exact imports drift with
Ragas versions; the shape does not.

```python
# Pin the Ragas version: metric names and schemas have moved between releases.
# ragas>=0.2 at author time.

from ragas import evaluate
from ragas.metrics import (
    LLMContextPrecisionWithReference,
    LLMContextRecall,
    Faithfulness,
    ContextSufficiency,  # name per the version you pin; see note above
)
from ragas.dataset_schema import EvaluationDataset, SingleTurnSample
from ragas.llms import LangchainLLMWrapper  # or your provider wrapper
from langchain_openai import ChatOpenAI   # example only; use your provider

# 1. Your pipeline, instrumented to return retrieved_contexts.
def answer_with_rag(question: str) -> tuple[str, list[str]]:
    chunks = retrieve(question)          # mod-103 output
    chunks = apply_ladder(chunks)        # mod-107 output (if applicable)
    envelope = assemble(question, chunks)
    response = call_model(envelope)
    return response.text, chunks

# 2. The eval dataset: a labelled set of (question, reference) rows.
EVAL_ROWS = load_eval_rows("eval/rag_golden.jsonl")  # yours to author

# 3. Run the pipeline over each row, capturing retrieved contexts.
samples = []
for row in EVAL_ROWS:
    response, chunks = answer_with_rag(row["question"])
    samples.append(SingleTurnSample(
        user_input=row["question"],
        retrieved_contexts=chunks,
        response=response,
        reference=row["reference"],
    ))

dataset = EvaluationDataset(samples=samples)

# 4. Pick your judge model (see "Judge choice" below).
judge = LangchainLLMWrapper(ChatOpenAI(model="gpt-4o-mini"))  # example

# 5. Compute the four metrics.
result = evaluate(
    dataset=dataset,
    metrics=[
        LLMContextPrecisionWithReference(),
        LLMContextRecall(),
        Faithfulness(),
        ContextSufficiency(),
    ],
    llm=judge,
)

print(result)                     # corpus-level means + distribution
result.to_pandas().to_csv("ragas_results.csv", index=False)  # per-row
```

Three things the shape makes concrete that beginners miss:

1. **`retrieved_contexts` is what the *envelope* contained, not
   what the retriever *returned*.** If your pipeline retrieves
   twenty chunks and the ladder cuts to five, Ragas's input is
   five, not twenty. Pass the post-ladder, pre-model slice.
2. **The per-row dataframe is the artefact that matters.**
   Corpus means are the headline; per-row scores are what
   chapter 05 reads against. Save both.
3. **The judge model is itself a dependency.** Pin its model id
   and the Ragas version alongside the result. Changing the
   judge between runs invalidates the comparison — this is the
   first place a sloppy harness drifts.

## Judge choice — what to pick and when

Ragas's LLM-based metrics are implemented as LLM-as-judge: a
model other than the one you are evaluating scores the rows.
This introduces choices a context engineer needs to defend.

**Pick a judge different from the system-under-test.** Judging
your own model's output with the same model risks a bias where
the judge rewards its own style. The common choices:

- A strong but cheap model from a *different* family than the
  system-under-test. GPT-4o-class judging a Claude-based system,
  or vice versa, is a defensible default.
- An ensemble of two judges; disagreement surfaces as a row to
  review.

**Pin the judge.** The judge model id, version, and sampling
params go in the result metadata. A metric number without a
pinned judge is unreproducible.

**Judge-vs-human calibration is a peer handoff.** The question
"does this judge agree with a human rater at the kappa we need"
is `ai-eval-engineer`'s deliverable, not mod-108's. Chapter 07
documents the handoff; exercise 01 names the judge and defers
the calibration study.

## Where the metrics are noisy — and how to read them

Ragas numbers are useful but noisy. Three categories of noise
that a context engineer must plan around:

1. **Judge noise.** Any LLM-judged metric has variance across
   judge re-runs. Chapter 06 handles this with seeded judging
   where possible and with median-over-N aggregation. Variance
   is per-metric: faithfulness tends to be noisier than
   precision in practice.
2. **Decomposition noise.** Recall and faithfulness both run
   through "decompose the answer into atomic claims" — a step
   that is itself LLM-powered. Two decompositions of the same
   answer can produce different claim lists. The numbers are
   thus not metric-pure; they are
   decomposition-plus-judgement.
3. **Dataset noise.** The eval set itself ages. Questions that
   were adversarial at authoring time become memorised by model
   releases. Mod-108 treats the eval set as a tracked artefact,
   not a constant; `ai-eval-engineer` owns the refresh cadence.

The practical reading: **a single run is a sample, not a
measurement.** Three rules:

- **Run N ≥ 25** per envelope version, and keep per-row scores.
- **Report distributions, not just means.** A p50 + p10 pair
  catches regressions a mean hides.
- **Treat deltas, not absolutes.** "Context precision is 0.82"
  is weakly informative. "Context precision went from 0.78 to
  0.82 with envelope v3; the delta is above the control-run
  noise band" is a measurement.

Chapter 06 builds the CI gate on exactly this discipline:
measure the noise band first, then gate on deltas that exceed
it.

## A short worked-example reading

A design review asks: *we want to swap the chunker from
200-token fixed-size chunks to 400-token boundary-aware chunks
(Markdown-header-split). Will context quality improve?*

Run Ragas twice — once with each chunker, same corpus, same
judge, same eval set:

| Metric | Chunker A (200-token fixed) | Chunker B (400-token header-split) | Delta | Reading |
|---|---|---|---|---|
| Context Precision | 0.71 | 0.68 | −0.03 | Slightly noisier — the larger chunks drag in more irrelevant neighbours. |
| Context Recall | 0.64 | 0.81 | +0.17 | Big win — multi-hop claims that used to be shattered across chunks are now intact. |
| Faithfulness | 0.78 | 0.80 | +0.02 | Marginal; probably noise. |
| Context Sufficiency | 0.70 | 0.84 | +0.14 | The larger chunks carry more of the surrounding context. |

Reading: *chunker B is a clear win on recall and sufficiency, at
a small precision cost. The precision cost can be bought back
with re-rank. Ship B, add re-rank as a follow-up.*

This is the shape of the design-review artefact exercise 01 is
scoped to produce.

## What this chapter is *not* teaching

- **Not the ingest pipeline.** Chunker tuning, embedder choice,
  index design — `rag-engineer` (peer, level 30) owns these.
  Mod-108 measures the result; it does not own the pipeline.
- **Not benchmark construction methodology.** Authoring a golden
  eval set, synthetic generation of adversarial questions,
  sampling strategy for coverage — `ai-eval-engineer` owns the
  methodology depth; mod-108 ships *one* workable eval set per
  deliverable.
- **Not the whole of Ragas.** Ragas ships more metrics
  (noise-sensitivity, answer-similarity, answer-correctness,
  multi-turn metrics). The four above are the core context-
  shaped set; the others are task-specific additions a design
  can carry when the task shape warrants.
- **Not agent-trajectory evaluation.** Multi-step trace scoring
  belongs in mod-110 (agent context) and mod-111 (observability
  / replay). Ragas has a multi-turn mode; mod-108 cites it;
  mod-110 is where the multi-turn posture gets built.

## Summary

- Ragas's four context-shaped metrics — **context precision,
  context recall, faithfulness, context sufficiency** — map
  one-to-one to the four chapter-01 questions.
- The dataset row shape (`question`, `retrieved_contexts`,
  `response`, `reference`, optional `reference_contexts`) is
  the contract between the context pipeline and the eval
  harness. Pass the *post-ladder* contexts, not the pre-ladder
  retrieval output.
- Metrics are LLM-judged. Pin the judge model id and the Ragas
  version alongside every result; the pair is part of the
  measurement, not infrastructure.
- Numbers are noisy at three layers (judge, decomposition,
  dataset). Treat deltas against a measured noise band, not
  absolute values; run N ≥ 25 rows and keep per-row scores.
- Deeper eval methodology (judge-vs-human calibration, dataset
  refresh cadence, online eval) routes to `ai-eval-engineer`
  per chapter 07.

Chapter 03 picks up Promptfoo — the harness that takes this
chapter's metric set and runs it across multiple envelope
variants at once, producing the A/B artefact a design review
actually cites.
