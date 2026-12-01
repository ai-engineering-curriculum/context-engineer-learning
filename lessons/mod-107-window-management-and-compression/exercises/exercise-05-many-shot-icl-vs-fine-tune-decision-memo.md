# exercise-05: Many-Shot ICL vs. Fine-Tune Decision Memo

**Estimated effort:** 2 hours

## Objective

Run the chapter-06 many-shot ICL curve on your workload,
scope the fine-tune option with the `fine-tuning-engineer` peer
(or peer-equivalent in your deployment), and produce a co-signed
decision memo that routes the move to product with the three
measurements chapter 06 requires on the table.

This is a **routing artefact**, not a research project. The
output is a short memo a product owner can read in ten minutes
and sign.

## Prerequisites

- Chapter 06 read.
- Mod-106 chapter 04 read (the cost / latency / quality
  trade-off decision shape this memo inherits).
- A workload with a classification, extraction, or
  structured-output shape — tasks where example-bank size
  genuinely moves the quality dial. Pure open-ended generation
  workloads are the wrong fit; swap in a classification subset
  of your workload if needed.
- At least 200 labelled examples available. 1000+ is better.
- A held-out eval set (≥ 100 items) disjoint from the example
  bank.
- Access to the `fine-tuning-engineer` peer (or
  peer-equivalent — e.g., an ML engineer on the team, or the
  provider's fine-tune endpoint owner). If no fine-tune
  conversation is possible, state it in the memo and treat the
  decision as ICL-default.

## What to produce

```
notes/mod-107/
  many-shot/
    example-bank.jsonl            # the labelled examples (or a reference)
    eval-set.jsonl                # the held-out eval
    icl-curve-run.py              # the sweep
    icl-curve-results.jsonl       # one line per (K, trial)
    icl-curve-plot.png            # quality vs. K
    cost-model.md                 # the per-call cost at scale per K
    decision-memo.md              # the co-signed routing artefact
```

## The ICL curve sweep

For each `K` in `[5, 20, 50, 100, 500]` (and `1000+` if the
window and budget allow):

1. Sample `K` examples from the example bank. Hold the
   sampling seed fixed across `K` so smaller sweeps are a
   strict subset of larger ones.
2. Render the many-shot prompt per chapter-05 layout rules
   (examples above the per-item question, question at the
   end, structured markers between examples).
3. Run the full eval set through the prompt.
4. Record: quality score, input / output tokens,
   time-to-first-token, cache hit-rate.

```python
import json, pathlib, random

K_VALUES = [5, 20, 50, 100, 500]
EVAL = load_eval()
BANK = load_bank()

def render_prompt(examples: list, item) -> str:
    # Chapter 05: structured markers, item at the end
    blocks = []
    for i, ex in enumerate(examples, start=1):
        blocks.append(f"<example index=\"{i}\">\n"
                      f"INPUT: {ex['input']}\nOUTPUT: {ex['output']}\n"
                      f"</example>")
    return "\n".join(blocks) + f"\n\n<question>{item['input']}</question>"

def run():
    rng = random.Random(42)
    out = pathlib.Path("notes/mod-107/many-shot/icl-curve-results.jsonl")
    with out.open("w") as fh:
        for k in K_VALUES:
            # Keep examples a nested subset across K
            examples = BANK[:k]
            for item in EVAL:
                prompt = render_prompt(examples, item)
                resp = call_model(prompt)
                record = {
                    "k": k,
                    "eval_id": item["id"],
                    "quality": grade(resp.text, item["expected"]),
                    "input_tokens": resp.usage.input_tokens,
                    "cache_read_tokens": getattr(resp.usage, "cache_read_input_tokens", 0),
                    "output_tokens": resp.usage.output_tokens,
                    "ttft_ms": resp.ttft_ms,
                }
                fh.write(json.dumps(record) + "\n")
```

Important: the example block is a **stable cached prefix.** On
Anthropic, place `cache_control` at the end of the examples
block. On Gemini, consider `cachedContents`. On OpenAI, pin
`prompt_cache_key`. Without caching, the many-shot cost line
on the memo will be misleading-high.

## The cost model

For the chosen `K*` (the knee of the ICL curve, or the plateau,
or the largest affordable `K`), compute per-call cost at three
assumed call volumes: `M = 100`, `M = 10k`, `M = 1M` calls per
cache TTL window.

The formula (from chapter 06):

```
cost_per_call(K, M) = (
    cache_write_cost(system + K_examples)       # paid once per TTL window
    + cache_read_cost(system + K_examples) * (M - 1)
    + input_cost(query)
    + output_cost(completion)
) / M
```

Three lines in `cost-model.md`:

| Call volume M | ICL cost per call ($) | Fine-tune cost per call ($) | Winner |
|---|---|---|---|
| 100 | | | |
| 10k | | | |
| 1M | | | |

The fine-tune column requires the peer's numbers — either their
quote or a documented estimate. If not available, mark as "N/A,
peer not reachable" and do not fill in silently.

## The fine-tune conversation

Book a 30-minute conversation with the `fine-tuning-engineer`
peer (or peer-equivalent). Produce a short joint note covering:

1. **Example-bank viability as training data.** Count, label
   quality, class balance, splits.
2. **Rough fine-tune cost and calendar time.** Peer's estimate.
3. **Rough fine-tune serving cost delta.** Fine-tuned model
   may serve at a different price point; peer owns the number.
4. **A point estimate of quality.** Either prior experience
   fine-tuning this model family on similar data, or a small
   pilot run if the peer agrees.
5. **The peer's recommendation.** In their own words.

If no peer is reachable, state it. The memo is still routable;
it just notes the fine-tune option as "scoped by: needs peer
engagement".

## The decision memo

`decision-memo.md` contains:

1. **Workload.** One paragraph: task shape, size, growth
   trajectory.
2. **Measurements.** Three:
   - The ICL curve (plot + table), with the knee named.
   - The fine-tune point estimate (quality + cost + calendar)
     from the peer, or "not available" with reason.
   - The cost-at-scale table.
3. **Recommendation.** One of:
   - **Ship many-shot ICL at K*.** With K* named and the
     cache-economics argument.
   - **Scope fine-tune for the next iteration.** With the
     fine-tune peer as owner and a timeline.
   - **Hybrid: fine-tune for schema, ICL for long tail.**
     With both tracks' owners named.
4. **Rollout plan.** Flag, probe, rollback.
5. **Routing.** Who signs off: product, both engineers, ML
   platform if serving cost dominates.
6. **Review date.** Model releases and workload shifts that
   should trigger a re-decision.

## Acceptance criteria

- The ICL curve covers at least 5 values of K with at least
  100 eval items at each K.
- The example block uses chapter-05 layout rules (structured
  markers, examples above the question).
- The example block is a cached prefix on the target provider.
  Cache hit-rate is measured and reported. A warm (second)
  call shows the hit; the memo cites the number.
- The cost model is computed from the mod-106 budget sheet's
  structure, not invented. The three call-volume rows reconcile.
- The fine-tune row is either filled in by the peer or marked
  "N/A, peer not reachable, next step: [action]". Silent
  omission is not acceptable.
- The memo makes a recommendation. "Need more data" is only
  acceptable if the memo names the specific data needed and
  the next-step owner.
- Signatures on the memo: context engineer (you), fine-tuning
  engineer (or peer-equivalent), product. If a signature is
  pending, state it.

## Stretch goals

- **Reinforced ICL variant.** Chapter 06 notes that examples
  with reasoning ("chain of thought") work in many-shot.
  Compare the same-K curve with vanilla vs. reasoning-rich
  examples. Measure whether the gain is worth the per-example
  token cost.
- **Noisy-labels probe.** Replace 10 % of example labels
  with incorrect labels. Measure whether the ICL curve
  degrades gracefully or sharply. Agarwal et al. predict
  graceful; your workload may differ.
- **Multiple fine-tune strategies.** If the peer can run both
  a small LoRA and a full fine-tune, include both as separate
  rows. Measure whether the cheaper strategy suffices.
- **Push on K.** If the window allows, extend the curve to
  K = 1000 or K = 2000 and look for a plateau. The plateau
  argument is the one chapter 06 says fine-tuning competes
  with.
- **Attribution audit.** For five eval items at K=500, inspect
  which examples the model "used" (via self-report or a
  log-prob attribution tool). Chapter 06 notes that ICL
  attribution is easier than fine-tune attribution; this is
  the stretch that demonstrates it.
