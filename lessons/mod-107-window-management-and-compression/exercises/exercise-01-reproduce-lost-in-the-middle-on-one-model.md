# exercise-01: Reproduce Lost In The Middle On One Model

**Estimated effort:** 2 hours

## Objective

Reproduce the Liu et al. 2023 *Lost in the Middle* U-shaped
accuracy curve on **one target model** at **your workload's
typical context length**. Capture the empirical dead-zone — the
range of positions where recall drops below threshold on your
stack — and commit the result as the evidence base chapter 01
cites for every downstream chapter in this module.

The deliverable is not "a blog post". It is a short notebook
and a written report, both reproducible, that establishes *for
your model and your task shape* the result chapter 01 only states
in the general.

## Prerequisites

- Chapter `01-lost-in-the-middle-and-long-context-benchmarks.md`
  read.
- API credentials for the provider / model you ship against.
- A tokenizer or counting endpoint that can count tokens
  exactly for the chosen model (mod-106 chapter 03 covers the
  per-provider options).
- Enough budget for ≈ 100–300 model calls at the chosen context
  length. Use a cheap tier of the family if the flagship is
  prohibitive; the U-shape is observed across tiers.

## What to produce

```
notes/mod-107/
  lost-in-the-middle/
    run.py              # the reproduction script (deterministic)
    results.jsonl       # one line per call: position, hit/miss, latency, tokens
    plot.png            # accuracy vs. position, with the dead-zone marked
    report.md           # the written analysis (per the acceptance criteria)
```

## Experimental design

The reproduction is a **controlled synthetic needle-in-a-haystack
test, with position as the independent variable.**

Fix:

- **Target model and model id** (with capture date).
- **Context length `L`** — pick a length that matches your
  workload's p95 input tokens, or 32k / 64k / 128k as
  convenient waypoints.
- **Filler text** — long, domain-neutral prose (e.g., the first
  N chapters of a public-domain book like *Pride and Prejudice*).
  Anything *other* than the needle and the question. Count
  filler by the target model's tokenizer, not by characters.
- **Needle** — one or more fixed-format facts that the model
  would have no prior knowledge of. Example shape:

  ```
  "The special security code for Compartment 42 is SIERRA-ECHO-7719."
  ```

  Pick a format such that the needle appears verbatim nowhere
  in the filler.
- **Question** — a direct retrieval ask that unambiguously
  requires the needle:

  ```
  "What is the special security code for Compartment 42?"
  ```

- **Answer-scoring function** — exact-substring match on the
  key span (e.g., `"SIERRA-ECHO-7719"` must appear in the
  response). Do not use an LLM-as-judge for this; the point is
  deterministic accuracy.

Vary:

- **Position of the needle** within the filler. Insert at
  approximately `p = 0%, 10%, 20%, ..., 100%` of the filler
  (eleven positions, roughly evenly spaced).
- **Random trials per position** — at least 5; ideally 10 or
  more. Vary the surrounding filler by rotating the starting
  offset into the public-domain book across trials to control
  for "did the model memorise this passage."

## Starter scaffold

A reference shape (fill in for your provider). Do **not** submit
this exact script — tune to your stack.

```python
import json, random, pathlib, time
from dataclasses import dataclass, asdict

# Target: pick ONE model id, verify against live docs:
MODEL_ID = "claude-sonnet-4-5"              # example only
CONTEXT_TARGET_TOKENS = 32_000              # match your workload p95
NEEDLE_POSITIONS = [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0]
TRIALS_PER_POSITION = 10

NEEDLE = "The special security code for Compartment 42 is SIERRA-ECHO-7719."
KEY_SPAN = "SIERRA-ECHO-7719"
QUESTION = "What is the special security code for Compartment 42?"

def build_prompt(filler_tokens: list[str], needle_pos_frac: float) -> str:
    insert_at = int(len(filler_tokens) * needle_pos_frac)
    pre = "".join(filler_tokens[:insert_at])
    post = "".join(filler_tokens[insert_at:])
    return pre + "\n\n" + NEEDLE + "\n\n" + post

def score(response_text: str) -> bool:
    return KEY_SPAN in response_text

@dataclass
class Trial:
    position: float
    trial_idx: int
    hit: bool
    input_tokens: int
    output_tokens: int
    latency_ms: int

def run():
    results: list[Trial] = []
    filler = load_public_domain_text(target_tokens=CONTEXT_TARGET_TOKENS,
                                     tokenizer=provider_tokenizer)
    for pos in NEEDLE_POSITIONS:
        for i in range(TRIALS_PER_POSITION):
            filler_rotated = rotate_random_offset(filler, seed=(pos, i))
            prompt = build_prompt(filler_rotated, pos)
            t0 = time.monotonic()
            resp = call_model(MODEL_ID, prompt, QUESTION)
            latency_ms = int((time.monotonic() - t0) * 1000)
            results.append(Trial(
                position=pos, trial_idx=i,
                hit=score(resp.text),
                input_tokens=resp.usage.input_tokens,
                output_tokens=resp.usage.output_tokens,
                latency_ms=latency_ms,
            ))
    out = pathlib.Path("notes/mod-107/lost-in-the-middle/results.jsonl")
    out.parent.mkdir(parents=True, exist_ok=True)
    out.write_text("\n".join(json.dumps(asdict(t)) for t in results))

if __name__ == "__main__":
    run()
```

A short plot script that reads `results.jsonl`, computes
accuracy per position, and renders the U-curve with the dead-
zone marked as the position range where accuracy drops below a
chosen threshold (e.g., 80 % of peak position).

## What to read before touching the editor

- Chapter 01 of this module, specifically the "U-shaped curve"
  section.
- Liu, Lin, Hewitt et al., *Lost in the Middle* (arXiv:
  2307.03172). Read sections 2 (experimental setup) and 3
  (results) at least; the methodology you are mirroring is
  theirs.
- Your target provider's API reference for the exact `usage`
  fields on the response (input / output token counts).

## Steps

1. Pick the target model id (with capture date). Document
   *why* this model (your stack, your workload).
2. Pick the context length `L`. Match your workload p95 — not
   the advertised maximum. Document the choice.
3. Assemble filler text. Count tokens with the provider's own
   counting method. Trim to `L` minus a safety margin for
   needle + question + overhead.
4. Fill in the scaffold. Parameterise the model id, context
   length, number of positions, and trials per position.
5. Run the sweep. Expect ≈ 100 calls (11 positions × 10
   trials). Log each result to `results.jsonl`.
6. Plot accuracy vs. position. Mark the dead-zone band —
   positions where accuracy falls below some threshold (80 %
   of peak is a defensible default; state your threshold in
   the report).
7. Write `report.md` per the acceptance criteria below.

## Acceptance criteria

- `run.py` is deterministic given a seed. Running it twice
  with the same seed yields the same results (allow ±1 token
  variance in response length, but not in hit/miss).
- `results.jsonl` contains at least 55 trials (11 positions ×
  ≥ 5 trials). More is better.
- `plot.png` shows accuracy vs. position with the dead-zone
  marked. The plot's axes, model id, context length, and
  capture date are all labelled.
- `report.md` contains:
  1. **Setup.** Model id (with capture date), context length,
     filler source, needle and question, trials per position,
     scoring function.
  2. **Result.** The U-shape (or deviation from it) in one
     sentence, plus the dead-zone position range on *your*
     model.
  3. **Comparison to the paper.** One paragraph: does your
     curve look like the paper's, deeper, shallower? Any
     task-shape differences (e.g., the paper's multi-doc
     QA vs. your single-needle extraction).
  4. **Implications.** One paragraph cash-out for your
     workload: which envelope slot currently sits in the
     dead zone; what the ladder (chapter 02) or layout
     (chapter 05) change needs to be.
- The reproduction uses *your* target model id. "I ran it on
  a cheap model that nobody uses in production" is not the
  exercise.
- Token counts in the trial log come from the provider's
  `usage` object, not an estimate.

## Stretch goals

- **Run at two context lengths.** Repeat the full sweep at
  both 32k and 128k (or the longest you can afford). Compare
  the dead-zone shape and depth; note whether the dead-zone
  *widens* or *deepens* at longer contexts.
- **Add a multi-key variant.** Insert *two* needles at two
  positions; ask for both. This moves toward RULER's
  multi-key task and better reflects a RAG workload.
- **Compare the curve with and without chapter 05 layout
  guidance.** Run one sweep with the question at the end of
  the user turn; run another with it at the top. The delta
  is the measurable payoff of the chapter-05 layout rule
  "question at the end."
- **Instrument TTFT and total latency.** Log alongside
  accuracy. The latency numbers feed into mod-106's budget
  sheet and mod-107 deliverable 2's regression guards.
- **Compare against a second model family.** Run the same
  sweep on a provider you are *not* shipping against. One
  short paragraph on whether the dead-zone is shifted,
  deeper, or similar. Primary purpose: build intuition that
  the shape is general, the exact numbers are per-model.
