# lab-01: Effective-Length Budget By Hand

**Estimated effort:** 40 minutes

## Objective

Internalise the chapter-01 "effective length, not advertised
length, is what the pipeline must fit" rule by taking a
pre-recorded RULER-style results table and computing the
per-step token budget for a chapter-03 map-reduce pipeline on
paper — then verifying your prediction against a ~50-line Python
calculator. No API keys, no live model. By the end of the lab
you will be able to answer "given this task-shape-matched RULER
pass curve and this map / reduce overhead, what is the largest
chunk size I may safely feed the map step?" without re-reading
the chapter, and you will have a reusable
`effective_length.py` helper you can lift into exercise 03's
`ChunkerConfig`.

This lab is deliberately narrower than exercise 01. Exercise
01 runs a full lost-in-the-middle sweep against a live model.
This lab skips the live sweep and drills only the two
arithmetic steps exercise 03 is most likely to get subtly
wrong: picking the effective length for the *map* task shape
(not single-NIAH) and subtracting per-step overhead from it
before deciding chunker target size.

## Prerequisites

- `01-lost-in-the-middle-and-long-context-benchmarks.md` read
  end-to-end, especially the RULER section ("effective vs.
  claimed context length") and the "canonical runbook" three
  steps.
- `03-map-reduce-over-long-documents.md` read, especially the
  "Where effective-length (chapter 01) bites each pipeline"
  section and the three-decision chunker checklist.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-107/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- state the chapter-01 definition of effective length — the
  longest `L` at which the model still passes threshold on
  the chosen task family — and name why the same model yields
  different `L` on single-NIAH vs. multi-value vs. VT;
- point at a RULER-style row and say "for this map task shape,
  the effective length is X; for this reduce task shape it is
  Y" (they may differ by 2–3× on the same model);
- subtract instructions / examples / completion-reservation
  overhead from the effective length to produce a `target_tokens`
  for `ChunkerConfig`;
- explain why a chunk at 95 % of effective length "leaves no
  room for instructions or for the model's own reasoning space"
  (chapter 03's chunker-decision 2) — and name the specific
  overhead rows that eat the remaining 5 %; and
- lift the `effective_length_for_task(...)` and
  `chunker_target_tokens(...)` helpers into exercise 03's
  `chunker.py`.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-107
touch labs/mod-107/lab-01-effective-length.py
```

### 2. Read the pre-canned RULER-style results table

Below is a fictional RULER-style results table for a single
model (call it `model-X`) at four context lengths and three
task shapes. **Do not treat these as real benchmark numbers for
any shipped model** — they are a lab fixture only, chosen so
the per-task-shape divergence is clearly visible. (For your
own workload, replace with the numbers your exercise-01 sweep
captures against the live model you ship against.)

<!-- needs-research: real RULER leaderboard numbers for the
specific model your workload targets; cite the HuggingFace
RULER space or the paper's accompanying repo on the capture
date. These fixture values are illustrative only. -->

| Context length `L` | single-NIAH (vanilla needle) | multi-value NIAH | Variable tracking (VT) |
|---:|---:|---:|---:|
| 8k   | 0.98 | 0.96 | 0.94 |
| 32k  | 0.95 | 0.88 | 0.80 |
| 64k  | 0.93 | 0.78 | 0.62 |
| 128k | 0.90 | 0.61 | 0.42 |

Apply chapter-01's pass threshold (≥ 0.85) and read off the
longest `L` at which `model-X` still passes each task shape.
Write the three numbers in a scratch doc *before* touching code:

| Task shape | Longest `L` passing ≥ 0.85 (the effective length) |
|---|---|
| single-NIAH |  |
| multi-value NIAH |  |
| VT |  |

Three things to notice before you reach for the calculator:

- **Single-NIAH stays above threshold through 128k.** Vanilla
  needle-in-a-haystack is the task shape where advertised and
  effective lengths come closest. Chapter 01 is explicit:
  "single-NIAH is almost never the right one on its own — if
  your workload needs the model to *combine* retrieved facts,
  run VT and multi-value too."
- **Multi-value NIAH passes at 32k but fails at 64k.** The
  effective length on this task shape is between 32k and 64k.
  For a design-review budget you round *down* to the last
  passing waypoint (32k), not up to the first failing one.
- **VT fails at 32k already.** The same model has an
  effective length of only 8k on variable tracking. A pipeline
  whose map step is a VT-shaped task (follow assignments
  across a chunk) must cap the chunk at 8k, not at the model's
  advertised length.

### 3. Implement `effective_length_for_task()` and `chunker_target_tokens()`

Type (do not paste) the helpers below into
`labs/mod-107/lab-01-effective-length.py`. The functions are a
direct translation of chapter-01's "canonical runbook" step 3
and chapter-03's chunker-decision 2.

```python
"""Lab 01 — effective-length budget by hand.

Pure arithmetic from chapter 01's RULER runbook and chapter 03's
chunker-decision checklist. No API keys, no live model. Prints
the per-task-shape effective length for a fixture results table,
then subtracts per-step overhead to produce a chunker
target_tokens for each candidate map task shape.
"""

from dataclasses import dataclass


@dataclass(frozen=True)
class RulerRow:
    """One row of a task-shape-matched RULER sweep: a context
    length and the model's pass rate at that length."""
    context_length: int
    pass_rate: float


PASS_THRESHOLD = 0.85   # chapter 01: "typically >= 0.85 score at length L"


def effective_length_for_task(
    rows: list[RulerRow], threshold: float = PASS_THRESHOLD,
) -> int:
    """Longest context length at which the model passes threshold.

    Round *down* to the last passing waypoint (not up to the first
    failing one). Chapter 01: "That is the length above which
    chapter 02 or chapter 04 *must* intervene."
    """
    passing = [r.context_length for r in rows if r.pass_rate >= threshold]
    if not passing:
        # Model does not pass threshold at any measured length — the
        # pipeline cannot run this task shape on this model without
        # editing (chapters 02 / 03) or compression (chapter 04).
        return 0
    return max(passing)


@dataclass(frozen=True)
class StepOverhead:
    """Per-map-call overhead that must be subtracted from the
    effective length *before* deciding chunker target size.

    Chapter 03 chunker-decision 2: "A chunk at 95 % of effective
    length leaves no room for instructions or for the model's
    own reasoning space."
    """
    instruction_tokens: int        # map or reduce instruction block
    example_tokens: int            # any in-context examples in the map prompt
    completion_reservation: int    # tokens reserved for the model's output
    safety_margin: int             # cushion for tokenization variance (~3-5%)


def chunker_target_tokens(
    effective_length: int, overhead: StepOverhead,
) -> int:
    """Bytes the chunker is actually free to pack into one map call."""
    used = (
        overhead.instruction_tokens
        + overhead.example_tokens
        + overhead.completion_reservation
        + overhead.safety_margin
    )
    return max(0, effective_length - used)


# Fixture: the table from step 2. Replace with your exercise-01
# sweep results when wiring this helper into exercise 03.
FIXTURE_ROWS = {
    "single-NIAH": [
        RulerRow(8_000,   0.98), RulerRow(32_000, 0.95),
        RulerRow(64_000,  0.93), RulerRow(128_000, 0.90),
    ],
    "multi-value NIAH": [
        RulerRow(8_000,   0.96), RulerRow(32_000, 0.88),
        RulerRow(64_000,  0.78), RulerRow(128_000, 0.61),
    ],
    "variable tracking": [
        RulerRow(8_000,   0.94), RulerRow(32_000, 0.80),
        RulerRow(64_000,  0.62), RulerRow(128_000, 0.42),
    ],
}

# A reasonable per-map-call overhead for a chapter-03 extract
# pipeline. Match to your workload when wiring into exercise 03.
MAP_OVERHEAD = StepOverhead(
    instruction_tokens=600,
    example_tokens=800,
    completion_reservation=1_500,
    safety_margin=400,
)


if __name__ == "__main__":
    print("effective length, per task shape (chapter 01):\n")
    print(f"  {'task shape':<22}  {'effective_length':>18}")
    print("  " + "-" * 44)
    eff_lengths: dict[str, int] = {}
    for name, rows in FIXTURE_ROWS.items():
        eff = effective_length_for_task(rows)
        eff_lengths[name] = eff
        print(f"  {name:<22}  {eff:>18,}")

    print("\nchunker target_tokens, per candidate map task shape (chapter 03):\n")
    print(f"  {'task shape':<22}  {'effective':>12}  {'overhead':>10}  {'target':>10}")
    print("  " + "-" * 60)
    overhead_sum = (
        MAP_OVERHEAD.instruction_tokens
        + MAP_OVERHEAD.example_tokens
        + MAP_OVERHEAD.completion_reservation
        + MAP_OVERHEAD.safety_margin
    )
    for name, eff in eff_lengths.items():
        target = chunker_target_tokens(eff, MAP_OVERHEAD)
        print(f"  {name:<22}  {eff:>12,}  {overhead_sum:>10,}  {target:>10,}")
```

### 4. Run it

```bash
python labs/mod-107/lab-01-effective-length.py
```

Expected output:

```
effective length, per task shape (chapter 01):

  task shape              effective_length
  --------------------------------------------
  single-NIAH                      128,000
  multi-value NIAH                  32,000
  variable tracking                  8,000

chunker target_tokens, per candidate map task shape (chapter 03):

  task shape                 effective    overhead      target
  ------------------------------------------------------------
  single-NIAH                  128,000       3,300     124,700
  multi-value NIAH              32,000       3,300      28,700
  variable tracking              8,000       3,300       4,700
```

Compare these against your step-2 prediction. Three points
worth saying out loud:

- The **effective lengths** differ by 16× across task shapes on
  the *same model*. If your exercise-03 pipeline's map step is
  a multi-value extraction task, the chunker budget is 32k
  (minus overhead), not the advertised context length.
- The **overhead row** (`3,300` tokens here) eats 40 % of the
  VT budget but less than 3 % of the single-NIAH budget. On
  short-effective-length task shapes the overhead row is
  *decisive*, not a rounding error. Chapter 03's chunker-decision
  2 is worded for exactly this case.
- **Rounding down** from 64k → 32k on multi-value is deliberate.
  The chapter-01 runbook says "record the shortest length at
  which the model falls below threshold. That is the length
  above which chapter 02 or chapter 04 *must* intervene."
  Taking the first *failing* waypoint (64k) silently promotes
  a failing length into the chunker and the pipeline silently
  degrades.

### 5. Break it — use advertised length instead of effective length

Add a second map task shape "variable tracking (advertised)"
whose fixture row is a single `RulerRow(128_000, 1.00)` — the
model's advertised ceiling, with no RULER data to back it up.
Re-run:

```
  variable tracking (advertised)   128,000       3,300     124,700
```

The target balloons from 4,700 to 124,700 — a 26× over-shoot.
A chapter-03 pipeline that chunks at 124k on a VT task against
`model-X` will produce near-random outputs at the long end
(chapter 01's result table shows the model passes VT at only
42 % at 128k). This is the chapter-01 point: "Fits in the
window is not the same as readable at that length." Remove the
advertised row before continuing.

### 6. Break it — drop the overhead subtraction

Change the printed target column to use `eff` directly instead
of calling `chunker_target_tokens(...)`. Re-run.

```
  variable tracking              8,000       3,300       8,000
```

The target now matches the effective length exactly — and for
a workload whose instructions are 600 tokens and whose map call
needs 1,500 tokens of output, the actual prompt will overflow
the 8k budget by 3,300 tokens on every call. Chapter 03's
chunker-decision 2 names this: "A chunk at 95 % of effective
length leaves no room for instructions or for the model's own
reasoning space." The overhead subtraction is not optional.
Restore the `chunker_target_tokens(...)` call before continuing.

### 7. Prepare the exercise-03 fixture

Copy the `RulerRow`, `StepOverhead`, `effective_length_for_task()`,
and `chunker_target_tokens()` helpers into a fresh file
`labs/mod-107/effective_length.py`. When you start exercise 03,
import these helpers in `chunker.py` to compute `target_tokens`
for `ChunkerConfig` off the RULER results your exercise-01
sweep captured. Also commit a tiny
`tests/test_effective_length.py` that asserts:

- `effective_length_for_task(FIXTURE_ROWS["multi-value NIAH"]) == 32_000`;
- `effective_length_for_task(FIXTURE_ROWS["variable tracking"]) == 8_000`;
- `effective_length_for_task([RulerRow(8_000, 0.70)]) == 0`
  (model does not pass threshold at any length);
- `chunker_target_tokens(32_000, MAP_OVERHEAD) == 28_700`;
- for any `overhead` whose sum exceeds `effective_length`,
  `chunker_target_tokens(...)` returns `0` (never negative).

You now have a deterministic, API-free regression test that
protects the chapter-01 / chapter-03 arithmetic from silent
drift.

### 8. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate proposes chunking at the advertised 128k because
   "the RULER sweep passes 0.90 at 128k on single-NIAH."
   Using your effective-length table, name the specific
   workload shape (map-task-shape × chunk-size pair) where
   this chunk size is *strictly* wrong — and name the
   chapter-01 anti-pattern this teammate is about to ship.
2. Your exercise-03 reduce step concatenates mapped outputs
   that themselves have a VT-flavoured structure (the reducer
   must follow the same variable chain across chunks). Which
   of the three effective-length rows is the right budget for
   the *reduce* step's prompt, and what is the chapter-03
   argument for why reduce is "usually a multi-value
   aggregation shape, which has a shorter effective length
   than single-NIAH"?
3. Your platform peer argues "we can cheat the overhead
   subtraction: the model's `max_tokens` is set to 1,500 so
   that reservation already lives in the API's input-budget
   accounting." Answer them in one sentence citing chapter 03's
   chunker-decision 2 and why the reservation still has to be
   subtracted on the context-engineering side, *before* the
   API's own budgeting — not left to the API to enforce.

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-107/lab-01-effective-length.py` exists, runs, and
  prints the per-task-shape effective-length table and the
  chunker target-tokens table. Step-5 and step-6 breakages
  were tried, observed, and reverted.
- `labs/mod-107/effective_length.py` exists (the helpers
  lifted out) and is ready to be imported by exercise 03's
  `chunker.py`.
- Your scratch doc has your step-2 prediction table, your
  actual run observations, and the three-answer checkpoint
  from step 8.
