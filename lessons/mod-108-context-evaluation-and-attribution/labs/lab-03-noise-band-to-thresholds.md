# lab-03: Noise Band To Thresholds By Hand

**Estimated effort:** 45 minutes

## Objective

Internalise the chapter-06 "measured thresholds, not guessed
thresholds" rule by taking a canned 10-run no-op baseline CSV
(the same envelope, same dataset, same judge, 10 re-runs),
computing per-metric mean and stdev on paper, deriving the 2×
stdev noise band — then authoring a `thresholds.yaml` and
running a handful of candidate deltas through a gate decision
function. No API keys, no live model. By the end of the lab you
will be able to look at a baseline-variance CSV and produce a
defensible threshold table without re-reading chapter 06, and
you will have a reusable `noise_band.py` + `gate_decision.py`
pair you can lift into exercise 05's `compute_delta.py`.

This lab is deliberately narrower than exercise 05. Exercise 05
wires the whole CI job (workflow YAML + baseline cache + sticky
PR comment + override) against the real repo. This lab skips
the CI plumbing and drills only the two arithmetic steps
exercise 05's threshold table is most likely to get subtly
wrong: computing the 2× stdev band from the raw noise-floor
run, and translating that band into per-metric delta thresholds
with the right small margin (not too tight, not too loose).

## Prerequisites

- `06-eval-gated-context-changes.md` read end-to-end,
  especially the "thresholds — picking them, defending them,
  revising them" section and the four-step method (measure the
  band → set the gate at the edge → revise when the baseline
  moves → power the gate with enough rows).
- `02-ragas-and-the-context-shaped-metric-set.md` skimmed —
  enough to remember the three noise layers (judge /
  decomposition / dataset) and why the single-number mean
  disguises them.
- `07-handoffs-to-eval-and-model-eval-peers.md` skimmed —
  enough to remember that the 2× stdev band is the
  engineering-grade approximation and that bootstrap CIs /
  power analysis are `model-evaluation-engineer`'s territory.
- Python 3.11+ in your sandbox virtualenv. `statistics` from
  the standard library is enough; no third-party packages
  required.
- A scratch directory `labs/mod-108/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the chapter-06 four-step method for threshold setting
  (measure the band → set at the band edge → revise when the
  baseline moves materially → power the gate with enough
  rows);
- compute per-metric mean + stdev + 2× stdev band from a raw
  per-run CSV, in code, without a library beyond stdlib
  `statistics`;
- translate a measured band into a `thresholds.yaml` entry
  with a small safety margin (not negative — not tighter than
  the measured band — on the context-engineering side);
- feed a candidate delta set through the gate decision and
  predict pass / fail per metric without running the CI job;
- recognise two failure shapes — thresholds set tighter than
  the band (blocks on judge noise) and thresholds set looser
  than the band (lets real regressions through) — from the
  numbers alone;
- lift the `noise_band.py` and `gate_decision.py` helpers into
  exercise 05's `compute_delta.py` and `thresholds.yaml`
  authoring step.

## Steps

### 1. Create the lab files

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-108
touch labs/mod-108/lab-03-noise-band.py
touch labs/mod-108/lab-03-baseline-variance.csv
touch labs/mod-108/lab-03-thresholds.yaml
touch labs/mod-108/lab-03-notes.md
```

### 2. Read the canned 10-run baseline-variance CSV

Write the following CSV into
`labs/mod-108/lab-03-baseline-variance.csv`. Ten runs of the
same baseline envelope against the same 50-row dataset with the
same judge — the **noise floor**. The per-run mean of each
metric is one row.

```csv
run,context_precision,context_recall,faithfulness,context_sufficiency,mean_latency_ms,input_tokens_p95
1,0.780,0.714,0.802,0.741,1172,18412
2,0.772,0.721,0.818,0.728,1198,18380
3,0.791,0.705,0.794,0.753,1150,18444
4,0.768,0.728,0.825,0.742,1211,18401
5,0.786,0.701,0.810,0.738,1169,18422
6,0.778,0.735,0.800,0.751,1188,18396
7,0.783,0.712,0.819,0.729,1142,18458
8,0.775,0.726,0.797,0.748,1197,18389
9,0.790,0.708,0.823,0.733,1180,18433
10,0.774,0.720,0.807,0.754,1163,18417
```

Six columns of per-run means. The four Ragas metrics share
0–1 range; `mean_latency_ms` is milliseconds (ch-06's mod-106
regression guard); `input_tokens_p95` is the p95 input length
in tokens (ch-06's mod-106 token guard).

Now, *on paper*, compute mean and stdev for each metric and
write the 2× stdev band in `lab-03-notes.md` *before* touching
code. Use the sample stdev (Bessel-corrected, `n-1` in the
denominator) — this is what `statistics.stdev` returns and what
chapter 06 uses. A quick-check target to aim for: `context_recall`
stdev is ≈ 0.010–0.012, so the 2× stdev band is ≈ 0.020–0.024.
(Smaller than the illustrative ±0.042 in chapter 06's reference
table, because the lab's fixture is slightly tighter; your real
noise-floor run on your own workload will produce its own
numbers, and the point is to measure them, not to inherit them.)

### 3. Implement `measure_noise_band()`

Type (do not paste) the helpers below into
`labs/mod-108/lab-03-noise-band.py`. The function is a direct
encoding of chapter 06's step 1 ("measure the noise band").

```python
"""Lab 03 — noise band to thresholds by hand.

Pure arithmetic from chapter 06's four-step threshold method.
No API keys, no live model. Reads a 10-run baseline-variance
CSV, computes per-metric mean + stdev + 2x stdev band, authors
a thresholds.yaml, and evaluates a candidate delta against the
measured band.
"""

import csv
import statistics
from dataclasses import dataclass
from pathlib import Path


@dataclass(frozen=True)
class MetricStats:
    """Per-metric summary of a noise-floor run.

    `band` is 2x stdev — chapter 06: 'A delta inside the band is
    indistinguishable from re-rolling the dice.'
    """
    mean: float
    stdev: float
    band: float


# Metrics that improve going up (gate on delta_min; a drop below the band is a regression).
HIGHER_IS_BETTER = (
    "context_precision", "context_recall", "faithfulness", "context_sufficiency",
)

# Metrics that improve going down (gate on delta_max; a rise above the band is a regression).
LOWER_IS_BETTER = (
    "mean_latency_ms", "input_tokens_p95",
)


def measure_noise_band(csv_path: str | Path) -> dict[str, MetricStats]:
    """Read per-run means from a CSV, return per-metric mean/stdev/band.

    The CSV's first column must be `run` (ignored); each remaining
    column is a metric. Each row is one run of the same baseline
    with the same judge and same dataset.
    """
    with open(csv_path, newline="") as f:
        reader = csv.DictReader(f)
        rows = list(reader)

    columns = [c for c in reader.fieldnames if c != "run"]
    out: dict[str, MetricStats] = {}
    for col in columns:
        samples = [float(r[col]) for r in rows]
        mean = statistics.fmean(samples)
        stdev = statistics.stdev(samples)       # Bessel-corrected, n-1 denominator
        out[col] = MetricStats(mean=mean, stdev=stdev, band=2 * stdev)
    return out


def author_thresholds(
    band: dict[str, MetricStats], margin_fraction: float = 0.25,
) -> dict[str, dict[str, float]]:
    """Translate a measured band into per-metric delta thresholds.

    Chapter 06: fail threshold at the band edge, with a small safety
    margin (default: +25% of the band). Higher-is-better metrics get
    `delta_min`; lower-is-better metrics get `delta_max`.
    """
    out: dict[str, dict[str, float]] = {}
    for metric, stats in band.items():
        safety = stats.band * margin_fraction
        if metric in HIGHER_IS_BETTER:
            out[metric] = {"delta_min": round(-(stats.band + safety), 4)}
        elif metric in LOWER_IS_BETTER:
            out[metric] = {"delta_max": round(stats.band + safety, 4)}
    return out


@dataclass(frozen=True)
class CandidateDelta:
    """Per-metric delta of a candidate run vs. the baseline."""
    context_precision: float
    context_recall: float
    faithfulness: float
    context_sufficiency: float
    mean_latency_ms: float
    input_tokens_p95: float


def gate_decision(
    delta: CandidateDelta, thresholds: dict[str, dict[str, float]],
) -> dict[str, dict]:
    """Per-metric pass/fail against the threshold table.

    Returns a nested dict `metric -> {delta, threshold, result}`
    where `result` is 'pass' or 'fail'.
    """
    delta_fields = {
        "context_precision":    delta.context_precision,
        "context_recall":       delta.context_recall,
        "faithfulness":         delta.faithfulness,
        "context_sufficiency":  delta.context_sufficiency,
        "mean_latency_ms":      delta.mean_latency_ms,
        "input_tokens_p95":     delta.input_tokens_p95,
    }
    out: dict[str, dict] = {}
    for metric, value in delta_fields.items():
        thr = thresholds[metric]
        if "delta_min" in thr:
            result = "pass" if value >= thr["delta_min"] else "fail"
            out[metric] = {"delta": value, "delta_min": thr["delta_min"], "result": result}
        else:
            result = "pass" if value <= thr["delta_max"] else "fail"
            out[metric] = {"delta": value, "delta_max": thr["delta_max"], "result": result}
    return out


if __name__ == "__main__":
    band = measure_noise_band("labs/mod-108/lab-03-baseline-variance.csv")
    print("measured noise band (per metric):\n")
    print(f"  {'metric':<22} {'mean':>10}  {'stdev':>10}  {'2x stdev':>10}")
    print("  " + "-" * 58)
    for metric, stats in band.items():
        print(f"  {metric:<22} {stats.mean:>10.4f}  {stats.stdev:>10.4f}  {stats.band:>10.4f}")

    thresholds = author_thresholds(band)
    print("\nauthored thresholds (band + 25% safety margin):\n")
    for metric, thr in thresholds.items():
        print(f"  {metric:<22} {thr}")

    # Three candidate deltas: a safe PR, a noisy PR (inside band), a regression.
    print("\n=== Candidate A — safe PR (strict wins across the board) ===")
    safe = CandidateDelta(
        context_precision=+0.036, context_recall=+0.047,
        faithfulness=-0.005, context_sufficiency=+0.037,
        mean_latency_ms=+70, input_tokens_p95=+250,
    )
    for m, r in gate_decision(safe, thresholds).items():
        print(f"  {m:<22} {r}")

    print("\n=== Candidate B — noisy (every metric inside noise band) ===")
    noisy = CandidateDelta(
        context_precision=-0.008, context_recall=+0.006,
        faithfulness=+0.009, context_sufficiency=-0.011,
        mean_latency_ms=+20, input_tokens_p95=+90,
    )
    for m, r in gate_decision(noisy, thresholds).items():
        print(f"  {m:<22} {r}")

    print("\n=== Candidate C — real regression on recall ===")
    regression = CandidateDelta(
        context_precision=+0.012, context_recall=-0.058,
        faithfulness=-0.002, context_sufficiency=+0.005,
        mean_latency_ms=+40, input_tokens_p95=+120,
    )
    for m, r in gate_decision(regression, thresholds).items():
        print(f"  {m:<22} {r}")
```

### 4. Run it

```bash
python labs/mod-108/lab-03-noise-band.py
```

Expected output (abridged, rounded):

```
measured noise band (per metric):

  metric                       mean       stdev     2x stdev
  ----------------------------------------------------------
  context_precision         0.7797      0.0078      0.0156
  context_recall            0.7170      0.0111      0.0222
  faithfulness              0.8095      0.0111      0.0222
  context_sufficiency       0.7417      0.0097      0.0194
  mean_latency_ms          1177.0      22.07       44.14
  input_tokens_p95        18415.2      22.44       44.88

authored thresholds (band + 25% safety margin):

  context_precision      {'delta_min': -0.0195}
  context_recall         {'delta_min': -0.0278}
  faithfulness           {'delta_min': -0.0278}
  context_sufficiency    {'delta_min': -0.0243}
  mean_latency_ms        {'delta_max': 55.1773}
  input_tokens_p95       {'delta_max': 56.0989}

=== Candidate A — safe PR (strict wins across the board) ===
  context_precision      {'delta': 0.036,  'delta_min': -0.0195, 'result': 'pass'}
  context_recall         {'delta': 0.047,  'delta_min': -0.0278, 'result': 'pass'}
  ...

=== Candidate B — noisy (every metric inside noise band) ===
  context_precision      {'delta': -0.008, 'delta_min': -0.0195, 'result': 'pass'}
  context_recall         {'delta': 0.006,  'delta_min': -0.0278, 'result': 'pass'}
  ...

=== Candidate C — real regression on recall ===
  context_precision      {'delta': 0.012,  'delta_min': -0.0195, 'result': 'pass'}
  context_recall         {'delta': -0.058, 'delta_min': -0.0278, 'result': 'fail'}
  ...
```

Numbers will drift by a few thousandths depending on floating
point. Compare these against your step-2 prediction. Three
points worth saying out loud:

- **Candidate A passes cleanly.** Deltas on recall / precision /
  sufficiency are well above the band edge; faithfulness moved
  down slightly but inside the band. This is the "win" shape
  chapter 06 wants the gate to let through quickly.
- **Candidate B passes with every metric inside the band.**
  Chapter 06: a delta inside the band is indistinguishable
  from re-rolling the dice. The gate correctly reads this as
  "no measurable change" and does not block. This is the shape
  that *almost* every merge looks like — small deltas, inside
  noise, nothing to attribute.
- **Candidate C fails on recall only.** Recall dropped −0.058;
  the threshold is −0.0278. The gate blocks the merge and the
  PR comment is the reviewer's primary artefact (chapter 06).
  Note that the other metrics still pass — chapter 06 is
  explicit that the gate is *per-metric, not aggregated*. A
  mean across the four would hide this specific regression.

Now author `labs/mod-108/lab-03-thresholds.yaml` by hand (not
auto-generated) matching the printed thresholds:

```yaml
# lab-03-thresholds.yaml — per-metric delta thresholds, measured.
# Produced by lab-03 against a 10-run no-op baseline CSV.
#
# Band = 2 × stdev of the baseline re-run. Margin = +25% of band.
# A delta inside the band is judge noise (chapter 06).

context_precision:
  delta_min: -0.0195       # 2*stdev = 0.0156; +25% = 0.0039 margin
context_recall:
  delta_min: -0.0278
faithfulness:
  delta_min: -0.0278
context_sufficiency:
  delta_min: -0.0243
mean_latency_ms:
  delta_max: 55.18         # ms — mod-106 cost regression guard
input_tokens_p95:
  delta_max: 56.10         # tokens — mod-106 token regression guard
```

### 5. Break it — tighten the thresholds inside the band

Change the `author_thresholds(...)` call to use
`margin_fraction = -0.5` (i.e., set the threshold *tighter*
than the measured band). Re-run.

```
=== Candidate B — noisy (every metric inside noise band) ===
  context_precision      {'delta': -0.008, 'delta_min': -0.0078, 'result': 'fail'}
  ...
```

Candidate B — a no-op PR with every metric inside the band —
now fails on precision. This is chapter 06's named failure
mode: "A threshold too tight blocks on judge noise and the team
learns to disable the gate." The team hits this failure twice
and the next conversation is "can we just skip this check";
the gate then survives in form but not in substance. The band
width is the *minimum defensible* gate; going tighter is a
measurement claim the engineering-grade run cannot defend.
Restore `margin_fraction=0.25` before continuing.

### 6. Break it — loosen the thresholds past the band

Change `author_thresholds(...)` to use
`margin_fraction = 3.0` (i.e., set the threshold 4× the band).
Re-run.

```
=== Candidate C — real regression on recall ===
  context_precision      {'delta': 0.012,  'delta_min': -0.0624, 'result': 'pass'}
  context_recall         {'delta': -0.058, 'delta_min': -0.0888, 'result': 'pass'}
  ...
```

Candidate C — a real −0.058 recall regression — now passes.
This is chapter 06's other failure mode: "A threshold too loose
lets real regressions through." The band width is the *maximum
defensible* gate; going looser admits regressions you spent the
sweep budget to measure. The paired failure modes from steps 5
and 6 are the chapter's point: both bounds are set by the
measurement, not by preference. Restore `margin_fraction=0.25`
before continuing.

### 7. Break it — compute the band without Bessel's correction

Change `statistics.stdev(samples)` to `statistics.pstdev(samples)`
(population stdev, `n` in the denominator instead of `n-1`).
Re-run and compare the band column against step 4's output.
With n = 10 the correction factor is `sqrt(10/9) ≈ 1.054`, so
the `pstdev`-based band is ~5% smaller than the Bessel-corrected
band.

That 5% tightening is enough to flip at least one near-edge
candidate from `pass` to `fail`. Chapter 06 does not say
"Bessel" out loud, but the `stdev` convention is what
`model-evaluation-engineer` consumes when they replace the 2×
stdev heuristic with a bootstrap CI; keeping the n − 1 denominator
makes the two numbers comparable. Revert to `statistics.stdev`
before continuing.

### 8. Prepare the exercise-05 fixture

Copy `MetricStats`, `HIGHER_IS_BETTER`, `LOWER_IS_BETTER`,
`measure_noise_band(...)`, `author_thresholds(...)`,
`CandidateDelta`, and `gate_decision(...)` into two files:

- `labs/mod-108/noise_band.py` — `MetricStats`,
  `HIGHER_IS_BETTER`, `LOWER_IS_BETTER`,
  `measure_noise_band(...)`, `author_thresholds(...)`.
- `labs/mod-108/gate_decision.py` — `CandidateDelta`,
  `gate_decision(...)`.

When you start exercise 05, import these helpers in
`eval/compute_delta.py` — `measure_noise_band(...)` consumes the
exercise-01 stretch-goal `noise_band.csv` (or a fresh 10-run
baseline you measure for CI), `author_thresholds(...)` emits the
starting `thresholds.yaml`, and `gate_decision(...)` is the
per-PR decision function that sets the GHA output
`gate=pass|fail`. Also commit a tiny
`tests/test_noise_band.py` that asserts:

- `measure_noise_band(...)` on the lab fixture returns a stdev
  for `context_recall` within `[0.010, 0.012]` and a band
  within `[0.020, 0.024]` (guard against Bessel vs. population
  stdev drift);
- `author_thresholds(band, margin_fraction=0.25)` returns
  `delta_min` for every higher-is-better metric and `delta_max`
  for every lower-is-better metric, with no missing keys;
- `gate_decision(Candidate B, ...) == all pass` (the all-inside-
  band case);
- `gate_decision(Candidate C, ...) == recall fail` (the real
  regression case);
- `author_thresholds(band, margin_fraction=-0.5)` would flip
  Candidate B to fail on at least one metric (the
  "threshold-too-tight" ch-06 failure mode); keep the test
  explicit so future-you cannot silently set the margin
  negative.

You now have a deterministic, API-free regression test that
protects the chapter-06 threshold arithmetic from silent drift.

### 9. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate running exercise 05 says "we can skip the
   noise-floor run — I'll just pick `delta_min = -0.05` for
   every Ragas metric because that is roughly what mod-107's
   reference table shows." Using step 4's output (your real
   band on this fixture is narrower than 0.042 for every
   metric), name the two specific defensive-review questions
   from chapter 06 this shortcut cannot answer — and the
   concrete artefact the gate must carry alongside
   `thresholds.yaml` to answer them.
2. Your exercise-05 CI job fires on a PR whose candidate
   delta on faithfulness is +0.028 and whose
   stdev-at-this-N-rows is 0.015 (so the band is 0.030).
   Using chapter 06's "treat deltas, not absolutes" rule and
   chapter 07's handoff cadences, name (a) the gate decision
   this delta produces, (b) whether this delta is a claim you
   can take to leadership without the
   `model-evaluation-engineer` peer, and (c) if leadership
   asks "is the move real", what specifically the handoff
   returns that the 2× stdev heuristic cannot.
3. Your platform peer argues "we should average the four
   Ragas metrics into one composite so the gate has one
   number to defend." Answer them in one sentence citing
   chapter 06's "per-metric, not aggregated" rule and the
   worked candidate-C example from this lab (recall −0.058
   is the only failing metric; the other three pass) —
   specifically, why averaging would have hidden the
   regression the gate was built to catch.

Commit the script, the CSV, the thresholds file, and the
scratch doc.

## Expected final state

- `labs/mod-108/lab-03-noise-band.py` exists, runs, and prints
  the per-metric band + the three candidate decisions. Step-5,
  step-6, and step-7 breakages were tried, observed, and
  reverted.
- `labs/mod-108/lab-03-baseline-variance.csv` holds the 10-run
  fixture; `labs/mod-108/lab-03-thresholds.yaml` holds the
  authored threshold table matching the printed output.
- `labs/mod-108/noise_band.py` and
  `labs/mod-108/gate_decision.py` exist (the helpers lifted
  out) and are ready to be imported by exercise 05's
  `eval/compute_delta.py`.
- `labs/mod-108/lab-03-notes.md` has your step-2 paper
  computation, your actual run observations (including the
  step 5 / 6 / 7 breakages), and the three-answer checkpoint
  from step 9.
