# Promptfoo and Envelope Variant Sweeps

## Motivation

Chapter 02 gave us the metric set for *one* envelope at a time.
A context engineer almost never ships one envelope — they ship
*a variant against a baseline*. "Does the mod-107 ladder beat
the mod-107 sliding window?" "Does `<documents>` wrapping beat
numbered lists for Claude?" "Does the shorter tool description
hurt tool-choice accuracy?" Every one of those questions is an
A/B (or A/B/C/D) sweep across envelope variants, with the
chapter-02 metrics measured at each cell.

Promptfoo is the harness this chapter builds the sweep on. It is
open-source, config-driven, provider-agnostic, and designed
around *prompt / envelope variants × test cases × evaluation
assertions*. A single config describes the full sweep; a single
CLI run produces the comparison artefact.

Why Promptfoo specifically, and not something hand-rolled on top
of Ragas:

1. **Variants and test cases are separate axes.** You can add a
   variant without touching the test cases, add a test case
   without touching the variants, and the harness takes the
   outer product cleanly.
2. **Assertions compose from built-ins and custom checks.** Exact
   match, regex, JSON schema, LLM-rubric, and arbitrary Python
   or JavaScript assertions — including a Ragas bridge — all live
   in one config.
3. **The output is a comparison table, not a single number.**
   This is the altitude a design review wants to read: "variant
   B wins on precision and faithfulness, variant C wins on cost,
   variant A was the baseline."

Chapter 02 produces per-row numbers for *one* envelope.
Chapter 03 wraps that into *comparisons*. Chapter 06 wires the
comparison into CI.

## The three axes of a sweep

Every Promptfoo config is organised around three axes. Internalise
the axes before the YAML syntax.

```
                    ┌────────────── variants ──────────────┐
                    │                                      │
                    │ v0 (baseline)   v1 (change A)        │
                    │ v2 (change B)   v3 (A × B)           │
                    │                                      │
   test-cases ──────┼──────────────────────────────────────┼── assertions ──
                    │                                      │
   t1 "Q about X"   │   score cell    score cell  …        │   latency < 2s
   t2 "Q about Y"   │   score cell    score cell  …        │   output matches regex
   t3 "Q about Z"   │   score cell    score cell  …        │   ragas: context recall > 0.7
   t4 "adversarial" │   score cell    score cell  …        │   llm-rubric: "grounded?"
                    │                                      │
                    └──────────────────────────────────────┘
```

- **Variants (`prompts` + `providers` in Promptfoo lingo).** Each
  variant is a prompt-template / envelope-shape / provider
  combination. A mod-108 sweep almost always varies the
  *envelope shape* (chunk order, summary tier, tool-def
  length), not the *prompt text* in isolation.
- **Test cases (`tests`).** The dataset. For context evaluation
  this is a labelled set of `(question, reference, expected
  behaviour)` rows — the same shape mod-108 ch. 02 used, but
  Promptfoo's YAML/CSV loader instead of Ragas's dataset
  object.
- **Assertions (`assert` on each test).** The quality checks
  Promptfoo runs against each cell of the variants × tests
  grid. Assertions produce a pass/fail or a score; Promptfoo
  aggregates.

Three rules the axes enforce:

1. **One variable per sweep, if you want to attribute.** If you
   change both the ladder AND the chunker in the same sweep,
   the win is unattributable. Ship one variant per axis;
   combine only when the single-axis results are in.
2. **The baseline is always a variant.** `v0` is the current
   production envelope, measured the same way the challengers
   are. A delta without a baseline is a number, not a
   measurement.
3. **Same test set across all variants.** Test case `t5` must
   be the same `(question, reference)` across `v0`, `v1`, `v2`.
   The whole point is the per-cell delta.

## A minimal `promptfooconfig.yaml`

A small sweep: baseline (`v0`) vs. a mod-107 ladder change
(`v1`), evaluated with a Ragas-style recall assertion plus a
latency constraint. The exact field names drift between
Promptfoo versions; the shape does not. Pin the version.

```yaml
# promptfooconfig.yaml  (promptfoo v0.x; pin the version)
description: envelope-ladder-vs-baseline sweep

providers:
  - id: anthropic:messages:claude-sonnet-4-5  # example only
    config:
      temperature: 0
      max_tokens: 400

prompts:
  - file://envelopes/v0_baseline.j2
  - file://envelopes/v1_ladder.j2

tests:
  - vars:
      question: "What chunk-format rule did we agree in the kickoff?"
      reference: "chunks are JSON-wrapped with a `title` and `body` field."
      retrieved_contexts:
        - "In the kickoff we agreed that chunks should be JSON-wrapped with …"
        - "Later we discussed re-ranking, which is a separate concern."
    assert:
      - type: contains
        value: "JSON-wrapped"
      - type: latency
        threshold: 3000           # ms
      - type: python
        value: file://assertions/ragas_recall.py   # bridge to Ragas
        threshold: 0.75

  - vars:
      question: "List the three on-call constraints."
      reference: "no-page-after-10pm, auto-rollback-on-5xx, pagerduty-escalate-30m"
      retrieved_contexts:
        - "On-call policy: no paging after 22:00, …"
        - "Rollback is automatic on any 5xx spike over 1%, …"
        - "PagerDuty escalation is set at 30 minutes."
    assert:
      - type: llm-rubric
        value: "The response lists all three constraints verbatim or paraphrased."
      - type: python
        value: file://assertions/ragas_recall.py
        threshold: 0.75

outputPath: results.json
```

Three things the shape makes concrete:

1. **Envelopes are files.** `envelopes/v0_baseline.j2` and
   `envelopes/v1_ladder.j2` are Jinja templates (mod-102's
   assembler is a natural fit). Promptfoo renders them with the
   `vars:` block from each test. The envelope diff is a `git
   diff` of those two files.
2. **Ragas is a bridge, not the primary assertion engine.** The
   `python` assertion with `file://assertions/ragas_recall.py`
   is where you plug Ragas's scoring into a Promptfoo cell.
   Write a tiny shim that takes Promptfoo's row and returns a
   score Promptfoo gates on. The ch. 02 metrics are reused
   verbatim.
3. **The outer product is `providers × prompts × tests`.** Two
   providers × two prompts × ten tests = forty cells. Plan the
   cost accordingly.

## Assertion types you will actually use

Promptfoo ships many assertion types; a context engineer leans on
a short list. Sorted by cost:

| Assertion | What it checks | Cost | When to use |
|---|---|---|---|
| **`equals` / `contains` / `regex`** | Exact-match / substring / regex on the response | Zero (local) | Identity-shaped outputs: JSON keys present, specific span cited verbatim. |
| **`is-json` / `is-valid-json-schema`** | Output parses / matches a schema | Zero (local) | Structured-output envelopes (mod-102). |
| **`latency` / `cost`** | Response latency / token cost under a threshold | Zero | Regression guards on the mod-106 budget sheet. |
| **`javascript` / `python`** | Arbitrary user code on `(output, vars, context)` | Zero (local) | Ragas bridge, custom scoring, format checks that are hard to regex. |
| **`llm-rubric`** | LLM-judge against a natural-language rubric | High (model call) | Qualitative checks: "did the answer cite the source", "is the tone professional". |
| **`factuality` / `similar` / `moderation`** | Built-in LLM-judged assertions for common shapes | High (model call) | When the built-in rubric already matches the check. |

Two rules the cost column forces:

- **Gate on the cheap assertions in CI; sample the expensive
  ones.** A full `llm-rubric` sweep on every PR is expensive;
  `contains` + `latency` + a sampled `llm-rubric` on 10 % of
  rows is the usual practical split.
- **Pin the judge of any LLM-based assertion**, the same way
  chapter 02 pinned the Ragas judge. The judge model id lives
  in the config.

## The Ragas bridge — one tiny shim

The Promptfoo ↔ Ragas bridge is the one piece of glue code every
mod-108 deliverable needs. Keep it in the repo, pin it, and
reuse it across sweeps. A reference shape:

```python
# assertions/ragas_recall.py
# Promptfoo python-assertion contract: receive (output, {context}) via
# the stdlib function `get_assert(output, context)` and return
# {"pass": bool, "score": float, "reason": str}.
#
# Pin ragas>=0.2 and the judge model id alongside this file.

from ragas import evaluate
from ragas.metrics import LLMContextRecall
from ragas.dataset_schema import EvaluationDataset, SingleTurnSample
from ragas.llms import LangchainLLMWrapper
from langchain_openai import ChatOpenAI  # example judge; pin yours

JUDGE = LangchainLLMWrapper(ChatOpenAI(model="gpt-4o-mini", temperature=0))

def get_assert(output: str, context) -> dict:
    vars_ = context["vars"]
    sample = SingleTurnSample(
        user_input=vars_["question"],
        retrieved_contexts=vars_["retrieved_contexts"],
        response=output,
        reference=vars_["reference"],
    )
    result = evaluate(
        dataset=EvaluationDataset(samples=[sample]),
        metrics=[LLMContextRecall()],
        llm=JUDGE,
    )
    score = float(result.scores[0]["context_recall"])  # per the Ragas version you pin
    return {
        "pass": score >= 0.75,
        "score": score,
        "reason": f"context_recall={score:.2f}",
    }
```

Three things this shim makes concrete:

1. **`vars_["retrieved_contexts"]` is already the post-ladder
   slice.** Promptfoo passes whatever is in the test's
   `retrieved_contexts:` key. If you want to sweep over
   different *retrievers*, you build the retrieval step into
   the template that generates the test file, not into the
   assertion.
2. **The judge is pinned here.** A sweep's reproducibility
   depends on this file being locked.
3. **The `pass` vs. `score` distinction matters.** Promptfoo
   gates on `pass` but reports `score` in the comparison table.
   Chapter 06 uses the score for delta-gated CI.

## Reading the Promptfoo output — the comparison table

Promptfoo's default output is a `results.json` + an HTML viewer.
The headline artefact is the table:

```
test                              v0_baseline        v1_ladder        delta
--------------------------------------------------------------------------
"kickoff chunk format"            pass  recall=0.71  pass recall=0.88  +0.17
"three on-call constraints"       pass  recall=0.64  pass recall=0.82  +0.18
"what did we defer to ops"        fail  recall=0.42  pass recall=0.78  +0.36
"acronym from day 3"              pass  recall=0.90  fail recall=0.55  -0.35
"deferred decision on auth"       pass  recall=0.81  pass recall=0.79  -0.02
--------------------------------------------------------------------------
pass rate                         4/5 (80%)          4/5 (80%)
mean recall                       0.70               0.76              +0.06
```

Three readings a reviewer should get from this table:

1. **The row-level deltas are where the story is.** Mean recall
   moved +0.06, which is weakly informative. The per-row
   deltas — a big win on multi-chunk questions, a big *loss* on
   a specific acronym question — is the story. The `v1_ladder`
   is a net win overall but a regression on at least one
   row-shape.
2. **The failing row is the attribution lead.** "`acronym from
   day 3`" is the row where the ladder compressed the acronym
   out. Chapter 05 is what turns that observation into an
   attribution ("the cold-tier rewrite dropped the acronym at
   turn 14"); chapter 06's gate is what blocks the merge until
   the regression is explained.
3. **Pass rate alone is a trap.** Both variants pass 4/5; the
   recall delta shows one strictly dominates on three rows and
   loses badly on one. A gate on pass-rate alone would miss
   that trade.

## Two patterns the sweep architecture supports cleanly

### Pattern 1 — ordering sweeps (mod-107 ch. 01 dead-zone)

A sweep over chunk ordering (scored, position-anti-sorted,
position-sorted) with the same retrieval + model + test set.
Each variant is a Jinja template that inserts the retrieved
chunks in a different order. The Ragas recall / precision
numbers barely move; the faithfulness and end-task accuracy
numbers move a lot. This is the lost-in-the-middle U-shape
materialised as an envelope sweep.

### Pattern 2 — tool-definition length sweeps (mod-105)

A sweep over tool-definition verbosity (long docstring,
one-sentence docstring, no docstring) with the same tool-set and
the same adversarial tool-choice test cases. A Python assertion
checks that the right tool was called. This is the eval shape
for exercise 03's tool-description change story from chapter 01.

Both patterns share the shape: *the envelope slot changes
across variants, the metrics stay the same, the per-row deltas
expose the slot's contribution.*

## Variant hygiene — what counts as "the same variant" twice

A Promptfoo run is deterministic *to the extent its inputs are
deterministic*. Three hygiene rules:

1. **Pin provider, model id, decoding config.** Temperature 0,
   `max_tokens` fixed, provider version captured. A non-pinned
   provider model is a silent variant.
2. **Pin all LLM-based assertion judges.** Same model id, same
   decoding config, same version of the Ragas / Promptfoo
   libraries.
3. **Pin the test set version.** The dataset is an artefact; a
   row renamed or an assertion threshold changed invalidates
   the historical comparison. Chapter 06 pins via a
   `dataset-version` tag in the result.

Breaking any of the three means a downstream delta cannot be
attributed to the envelope change; it could be a judge update,
a model release, or a dataset tweak. The worst mod-108 bug is a
reported win that is actually a judge-silently-upgraded hit.

## What this chapter is *not* teaching

- **Not prompt text engineering.** Authoring the prompt itself
  — the wording, the few-shot shape, the tone — is
  `prompt-engineer` (workforce, lower level) territory and is
  not what this sweep measures. Mod-108 sweeps the *envelope*
  (which slots, which order, which format), leaving the prompt
  text itself to the prompt-engineer peer.
- **Not product-A/B infrastructure.** Promptfoo is an
  *offline* sweep harness. Online A/B tests on real users
  belong to the product-team's experimentation platform and to
  `applied-ai-engineer` / `ai-eval-engineer` (online eval seam
  — chapter 07).
- **Not model-benchmark sweeps.** Running HELM / MMLU across
  three providers is `model-evaluation-engineer`'s altitude.
  Promptfoo *can* do that, but it is not the mod-108
  deliverable.
- **Not a Promptfoo DSL deep dive.** The config shape covered
  here is the slice a context engineer needs. Named-provider
  configs, red-team scenarios, dataset generation — see the
  Promptfoo docs; cite the version.

## Summary

- A sweep is organised around three axes: **variants** (envelope
  shapes), **tests** (dataset rows), **assertions** (the
  quality checks). One axis per PR if you want to attribute.
- Promptfoo takes the outer product of the three and emits a
  per-cell comparison table. The row-level deltas are the
  story; the aggregate pass rate is a trap.
- The Ragas bridge is a small Python assertion that forwards
  Promptfoo's row into Ragas's metric runner. Pin it, keep it
  in-repo, reuse it across sweeps.
- Pin everything that is not the variable under test — provider,
  model id, judge model id, decoding config, library versions,
  dataset version. A reported win from an unpinned run is a
  guess.
- Gate on cheap assertions in CI; sample expensive assertions
  (LLM-rubric, full Ragas) on a subset or on PRs that touch the
  envelope.

Chapter 04 steps away from the metric set for a chapter and
picks up the *pressure tests* — NIAH, RULER, LongBench — that
answer a different question than the metric set does: "can the
model read this context at all, at this length, on this task
shape?" Chapter 05 then returns to the metric set and attributes
wins and losses to specific envelope items using Phoenix traces.
