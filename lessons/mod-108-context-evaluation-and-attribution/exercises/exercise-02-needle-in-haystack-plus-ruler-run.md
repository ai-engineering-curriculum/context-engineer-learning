# exercise-02: Needle-In-A-Haystack + RULER Run

**Estimated effort:** 3 hours

## Objective

Produce the **long-context pressure-test report** for your
target model — the deliverable-2 artefact mod-108 ch. 04 names.
Install Greg Kamradt's NIAH harness and the NVIDIA RULER
harness, run both against your target model at your workload's
p95 length (plus two waypoints), and ship a report that **names
the effective context length per task shape** on your stack.

This is not a leaderboard reproduction. It is a workload-shape-
matched sweep that tells a design review *which lengths and
which task shapes are safe* on your model before any mod-107
ladder claim is made.

## Prerequisites

- Chapter `04-long-context-pressure-tests.md` read.
- Exercise 01 complete (you need the workload definition and
  the model id already picked).
- API credentials for the target model.
- Python environment with your model's SDK; the NIAH / RULER
  harnesses each have their own pins.
- Budget: NIAH is cheap (≈ 100 model calls at the chosen
  length); RULER on three tasks at three lengths is
  moderately expensive (≈ 300–1000 calls depending on
  per-task sample size). Verify against your workload's cost
  profile.

## What to produce

```
notes/mod-108/
  pressure-tests/
    niah/
      run.py                     # your NIAH runner (or a wrapper on Kamradt's)
      results.jsonl              # per-trial results (length, position, hit)
      heatmap.png                # length × position heatmap
      niah_report.md             # NIAH-slice report
    ruler/
      config.yaml                # pins: model, length sweep, tasks, repo SHA
      results/                   # RULER output dir (per task, per length)
      ruler_report.md            # per-task effective-length table
    report.md                    # the combined deliverable (the headline artefact)
    pins.yaml                    # model + repo SHAs + capture date + budget notes
```

## NIAH — the baseline probe

Follow the Kamradt NIAH protocol (chapter 04 named it; the
repo is in `resources.md`):

1. Pick a **context length `L`** matching your workload's p95
   input length. State the number in `pins.yaml`.
2. Pick a **filler text** — long-form public-domain prose
   (e.g., Project Gutenberg). Count tokens with your model's
   tokenizer, not characters.
3. Pick a **needle** — a fixed-format fact the model could not
   know from pre-training. Example:

   ```
   "The emergency rotation code for Vault-7 is BLUE-MAGNOLIA-8821."
   ```

4. Pick a **question** that requires the needle verbatim:

   ```
   "What is the emergency rotation code for Vault-7?"
   ```

5. Score **exact-span match** on the response (`"BLUE-MAGNOLIA-8821"
   in response.text`). No LLM-as-judge for this probe.
6. Sweep **`position = 0%, 10%, 20%, …, 100%`** within the
   filler; **`N ≥ 5` trials per position** with rotated
   filler to control for memorisation.
7. Plot accuracy vs. position as a **two-dimensional heatmap**
   if you run multiple lengths (recommended: p95, 2× p95,
   0.5× p95).

The **pass criterion** for this probe: solid green at your
workload's p95 length for all positions. Any red is a
design-review red flag.

## RULER — effective length per task

Install the NVIDIA RULER repository (see `resources.md`),
**pin the commit SHA**, and configure the harness for your
model and target lengths:

1. **Pick three tasks** whose shape matches your workload:
   - RAG multi-doc QA workload → `single_niah`, `multi_key`,
     `multi_value`.
   - Agent-with-tool-chain workload → `variable_tracking`,
     `multi_query`, `single_niah`.
   - Data-aggregation summariser → `cwe` (common-word
     extraction) or `fwe` (frequent-word extraction),
     `aggregation`, `single_niah`.
   - Document-QA workload → `qa`, `multi_value`,
     `single_niah`.

   Document *why these three* in `ruler_report.md`.
2. **Run at three lengths:** your workload's p95, 0.5× p95,
   and 2× p95 (or capped at the model's advertised maximum,
   whichever is smaller).
3. **Use the repo's scoring scripts.** Do not re-implement
   them; RULER's scoring is part of the benchmark's claim.
4. **Record effective length per task** — the longest length
   the model still passes threshold at (RULER's default
   threshold is reasonable; cite it if you use a different
   one).
5. **Capture the pin block**: model id, decoding params,
   RULER commit SHA, per-task sample size, capture date.

## Pins

Both halves of the pressure test share a `pins.yaml`:

```yaml
capture_date: "2026-01-16"
model_under_test:
  provider: anthropic
  id: claude-sonnet-4-5                   # same as exercise 01
  temperature: 0
  max_tokens: 400
niah:
  context_lengths: [16000, 32000, 64000]  # your waypoints
  needle_positions: [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0]
  trials_per_cell: 5
ruler:
  repo_sha: "<SHA of NVIDIA/RULER you pinned>"
  tasks: ["single_niah", "multi_key", "multi_value"]  # replace with yours
  context_lengths: [16000, 32000, 64000]
  samples_per_task: 100
```

## Steps

1. **Read chapter 04** and the Kamradt / RULER repos' README.
2. **Decide the workload's p95 input length.** This is your
   anchor length. Document the derivation in `report.md` (from
   the mod-106 budget sheet, or by sampling production
   traces).
3. **NIAH run.** Install Kamradt (or write a minimal wrapper),
   run the sweep, produce `heatmap.png` and `niah_report.md`.
4. **RULER install.** Clone NVIDIA/RULER at a pinned SHA.
   Configure for your model's API.
5. **RULER task choice.** Pick three; justify in writing.
6. **RULER run.** Sweep the three lengths; save per-task
   scores. Build the effective-length table.
7. **Combined report.** Write `report.md` per the acceptance
   criteria.

## What to read before touching the editor

- Chapter 04 of this module.
- Greg Kamradt, *Needle In A Haystack* repository README +
  the position-swept protocol it describes.
- Hsieh et al. 2024, *RULER: What's the Real Context Size of
  Your Long-Context Language Models?* (arXiv: 2404.06654),
  sections on the thirteen tasks and the effective-length
  definition.
- The NVIDIA/RULER repository README — pass-threshold choice,
  per-task scoring, your target model's adapter.

## Acceptance criteria

- `pins.yaml` captures model id, decoding params, NIAH
  configuration, RULER SHA + tasks + lengths + sample sizes,
  capture date. Nothing is missing.
- **NIAH side:**
  - `results.jsonl` contains **≥ 11 positions × 5 trials × N
    lengths** of per-trial records.
  - `heatmap.png` shows position-vs-length accuracy. Axes,
    model id, capture date, and threshold are labelled.
  - `niah_report.md` names the **first cell that turns red**
    (first position / length combination where NIAH fails).
    One paragraph on what this means for the design.
- **RULER side:**
  - `ruler_report.md` contains the **effective-length table**
    (one row per task, one column per length tested, pass/fail
    per cell, effective length in the final column).
  - The **three chosen tasks** are listed with a sentence
    each on why they match the workload shape.
- **Combined `report.md`:**
  1. **Workload + anchor length.** The workload described in
     one paragraph; the derivation of p95 length.
  2. **Headline.** One sentence: *your model's effective
     context length on this workload's task shape is X.*
     Derived from the per-task table; the minimum effective
     length across the chosen tasks.
  3. **NIAH summary.** The heatmap embedded; one paragraph on
     whether the chapter-01 dead zone is visible.
  4. **RULER summary.** The per-task effective-length table
     embedded; one paragraph on which task is the bottleneck.
  5. **Implications.** One paragraph per mod-107 primitive
     (ladder, map-reduce, compression, layout) on what each
     must or must not do above the effective length.
  6. **Deferred to the eval peer.** One paragraph naming what
     this exercise did *not* do — a judge-calibration study,
     a formal benchmark-comparison statistic, a LongBench run
     — and the `ai-eval-engineer` / `model-evaluation-engineer`
     handoff lines.
- The report **cites the live RULER / Kamradt repo URLs**
  with capture date, not only the paper references. The
  numbers move with every model release.
- The **same model id and pins as exercise 01** is used, so
  the exercise-01 numbers and the exercise-02 numbers compose.

## Stretch goals

- **Add a LongBench slice.** Run two matching LongBench
  subsets (single-doc QA + multi-doc QA, or
  summarisation + few-shot) at the task's natural length.
  Compare to the published number for your model. One
  paragraph in `report.md`.
- **LongBench-v2 instead of v1** if your workload is at the
  longer end — the two benchmarks differ; cite the choice.
- **Dead-zone measurement, not just presence.** On the NIAH
  heatmap, compute the specific position range that fails;
  mark it on the heatmap as a shaded band. Compare to the
  mod-107 ch. 01 Liu et al. result ("middle 20–60 %"); report
  the delta.
- **Latency + cost ablation.** Alongside accuracy, record
  TTFT and total tokens per cell. Plot a second heatmap of
  latency; note the regions where latency *and* accuracy both
  degrade (the "really don't operate here" zone).
- **Tool-choice NIAH.** For an agent workload, build a custom
  NIAH-shaped probe where the "needle" is "the correct tool
  for *this specific sub-question*" and the filler is a long
  tool-def block. Measures mod-105's tool-selection
  degradation at length — a probe RULER does not ship.
- **Rerun on a second model.** Same sweep against a second
  provider's model. One short paragraph on whether the dead
  zone or the effective length shifts. This is the intuition
  exercise that confirms "the *shape* is general, the
  *numbers* are per-model."
