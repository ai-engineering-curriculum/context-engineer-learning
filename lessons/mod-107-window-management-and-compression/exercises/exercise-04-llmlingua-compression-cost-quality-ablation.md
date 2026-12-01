# exercise-04: LLMLingua Compression Cost-Quality Ablation

**Estimated effort:** 2 hours

## Objective

Install LLMLingua (or LLMLingua-2) on **one block** of your
carried workload's envelope, run a cost/quality ablation across
a grid of compression ratios, and make a ship / no-ship
decision with numbers. The block is almost certainly either the
retrieved corpus (mod-103) or a long user-provided document.

The output is not "we tried compression". It is a decision memo:
*at compression ratio X, we ship (or we do not), because of
these four measurements.*

## Prerequisites

- Chapter 04 read.
- Mod-106 chapter 02's cache boundary understood — compression
  below the boundary is safe; above the boundary is a cache
  killer.
- Mod-106 deliverable 3 (per-call token-budget sheet) in place
  — the compression delta reads directly into that sheet.
- A quality probe for the workload. Exercise 02 or 03 set up
  one; reuse it or author a short one for this exercise.

## What to produce

```
src/mod107/compression/
  __init__.py
  compressor.py     # thin wrapper around PromptCompressor
  pipeline.py       # the envelope-with-compression renderer

notes/mod-107/
  compression/
    ablation-config.yaml       # which block, which ratios, which probe
    ablation-runs.jsonl        # one record per (ratio, trial)
    cost-quality-grid.md       # the decision table
    decision-memo.md           # ship / no-ship + reasoning
```

## Design decisions to make explicit

Written in `decision-memo.md` § Design before coding:

1. **Target block.** Which envelope slot is compressed. Must
   be the retrieved corpus, a long user-provided document, or
   similar volatile high-volume content. **Must not** be the
   system block, tool definitions, question, output schema, or
   previously compressed artefacts (chapter 04's don't-list).
2. **Cache boundary.** Confirm the target block sits below the
   mod-106 cache boundary. If it sits above, document why and
   accept the hit-rate hit.
3. **Compressor variant.** LLMLingua (LLM-based scorer) or
   LLMLingua-2 (distilled task-agnostic scorer). Document the
   choice; LLMLingua-2 is usually right for production.
4. **Compressor model.** The small LM used for scoring (or the
   XLM-RoBERTa classifier for LLMLingua-2). Record the
   model id and installation specifics (CPU / GPU).
5. **Question-aware vs. agnostic.** If the workload has a
   known question at compression time (RAG, docQA),
   question-aware compression (LongLLMLingua) is almost
   always better. Document the choice.
6. **Ratio grid.** At least four ratios: no compression (rate=1.0),
   rate=0.75, rate=0.5, rate=0.25. Add rate=0.1 if the task
   survives severe compression.
7. **Trials per ratio.** At least 30 per ratio for the quality
   probe to have statistical weight.

## Starter scaffold

```python
from llmlingua import PromptCompressor

compressor = PromptCompressor(
    model_name="microsoft/llmlingua-2-xlm-roberta-large-meetingbank",
    use_llmlingua2=True,
    device_map="cpu",  # swap to "cuda" for prod
)

def compress_block(block_text: str, question: str, rate: float) -> dict:
    return compressor.compress_prompt(
        context=[block_text],
        instruction="",            # we concatenate instructions above the compressed block
        question=question,
        rate=rate,
        condition_compare=True,
        condition_in_question="after",
        reorder_context="sort",
    )

def render_envelope(stable_prefix: str, compressed_block: str,
                    question: str) -> str:
    # The compressed block sits BELOW the stable cacheable prefix.
    return f"{stable_prefix}\n\n{compressed_block}\n\n{question}"
```

The ablation driver:

```python
import json, pathlib

RATES = [1.0, 0.75, 0.5, 0.25]   # 1.0 = no compression (baseline)
TRIALS = 30

def run_ablation(probes: list[dict], out_path: str):
    out = pathlib.Path(out_path)
    with out.open("w") as fh:
        for rate in RATES:
            for i, probe in enumerate(probes):
                if rate == 1.0:
                    comp = {"compressed_prompt": probe["block"],
                            "origin_tokens": count_tokens(probe["block"]),
                            "compressed_tokens": count_tokens(probe["block"])}
                else:
                    comp = compress_block(probe["block"], probe["question"], rate)
                envelope = render_envelope(probe["prefix"],
                                           comp["compressed_prompt"],
                                           probe["question"])
                resp = call_target_model(envelope)
                record = {
                    "rate": rate,
                    "trial": i,
                    "origin_tokens": comp["origin_tokens"],
                    "compressed_tokens": comp["compressed_tokens"],
                    "achieved_ratio": comp["origin_tokens"] / max(1, comp["compressed_tokens"]),
                    "target_input_tokens": resp.usage.input_tokens,
                    "target_output_tokens": resp.usage.output_tokens,
                    "target_latency_ms": resp.latency_ms,
                    "quality_pass": grade(resp.text, probe["expected"]),
                }
                fh.write(json.dumps(record) + "\n")
```

## The cost-quality grid

Produce `cost-quality-grid.md` with a table keyed on rate:

| Rate | Achieved ratio (mean) | Achieved ratio (p95) | Target input tokens (mean) | Target cost per call ($) | p95 TTFT delta (ms) | Quality pass-rate | Compressor latency (ms) |
|---|---|---|---|---|---|---|---|
| 1.0 (no comp) | 1.00 | 1.00 | | | — | | 0 |
| 0.75 | | | | | | | |
| 0.5 | | | | | | | |
| 0.25 | | | | | | | |

Two side plots:

- **Pareto plot: cost (x) vs. quality pass-rate (y).** One
  point per rate. The compression "pays back" if a point has
  lower cost and higher-or-equal quality than the baseline.
- **Latency plot: compressor latency + target latency (x) vs.
  rate (y).** Compression is a latency *win* only when its own
  cost is less than the target-model latency saved. On short-
  input, long-output workloads the saving can be near zero.

## The decision memo

`decision-memo.md` contains:

1. **Target block.** Named. Cache-boundary position stated.
2. **Grid.** Reproduced from `cost-quality-grid.md`.
3. **Decision.** One of:
   - **Ship at rate = X.** With the specific rate, the cost
     delta, and the quality signal.
   - **Do not ship.** With the reason: quality falls off a
     cliff at the ratios that save meaningful cost; or
     compressor latency eats the gain; or the block is
     already tight (compression ratio < 1.2× achievable).
4. **Rollout.** Behind a flag, with a quality-probe gate in
   CI, and a kill-switch tied to pass-rate.
5. **Rollback trigger.** The specific pass-rate threshold or
   cost signal that reverts the flag.
6. **Review date.** When the ablation is re-run (model
   releases, workload shifts).

## Acceptance criteria

- Compression is applied to **one named block** of the
  envelope, not the whole prompt. The target block is
  documented and matches chapter 04's acceptable-targets list.
- Compression sits below the mod-106 cache boundary, or an
  explicit justified exception is documented.
- Instructions, tool definitions, output schemas, and the
  user question are preserved verbatim. A spot-check of three
  compressed prompts confirms this.
- The grid covers at least four rates including rate=1.0
  (baseline). Each rate has ≥ 30 trials.
- Achieved compression ratio is measured, not quoted from the
  paper or the README.
- Target-model cost and latency are measured from real
  provider `usage` objects and real wall-clock time, not
  estimated.
- Quality probe is task-shape-matched and the same across all
  rates.
- The decision memo makes a decision. "Needs more data" is
  only acceptable if the memo also names the specific
  additional data needed and the follow-up owner.

## Stretch goals

- **Compare LLMLingua vs. LLMLingua-2.** Two runs on the
  same grid with the two compressors. Pick the winner on
  the cost-quality-latency Pareto for your workload.
- **Question-aware vs. agnostic.** Rerun the grid with
  `condition_compare=False`. Measure whether question-aware
  pays back on your workload shape.
- **Multi-block compression.** If the envelope has two
  compressible blocks (long document AND retrieval corpus),
  compress them independently with different rates. Measure
  whether compounding compression preserves quality.
- **CI-wire the probe.** Install the quality probe as a CI
  check that fails the build if a code change pushes
  pass-rate below the ship threshold.
- **Cost-at-scale sensitivity.** Vary assumed traffic rate
  10×. Show which decision regime (ship / no-ship) flips at
  which traffic level. Feeds mod-112's governance.
