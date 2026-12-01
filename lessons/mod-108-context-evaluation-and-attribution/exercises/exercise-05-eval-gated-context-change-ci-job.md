# exercise-05: Eval-Gated Context-Change CI Job

**Estimated effort:** 3 hours

## Objective

Produce the **eval-gated CI job** — the deliverable-5 artefact
mod-108 ch. 06 names. Wire the ch. 02 metric set + ch. 03
Promptfoo variant sweep into a CI workflow that runs on every
PR touching envelope-relevant paths, computes per-metric
deltas against the main-branch baseline, gates on a measured
noise band, and posts a sticky comparison comment on the PR.
Ship the threshold table + the override mechanism + the
follow-up-issue requirement.

This is the deliverable that turns every subsequent envelope
change into a measured one. Without it, the ch. 02–05 posture
is advisory; with it, the posture is a merge gate.

## Prerequisites

- Chapter `06-eval-gated-context-changes.md` read.
- Exercises 01 and 03 complete — the Ragas sheet and the
  Promptfoo config are what this job wires up.
- A GitHub repository (GitHub Actions is the reference target;
  translate to GitLab CI / Buildkite / CircleCI if that is
  your CI).
- API credentials stored as repo secrets:
  - The provider key for the model-under-test.
  - The provider key for the judge model.
- A **measured noise band** from exercise 01's stretch goal,
  or a fresh noise-band run on the baseline dataset (see
  "Step 2 — measure the noise band" below).
- Budget: per-PR cost is roughly
  `(num_rows × 2 envelopes × (1 model call + N judge calls))`.
  For 50 rows, two Ragas metrics, mini-tier judge, this is
  single-digit dollars per PR. Verify against your repo's PR
  volume.

## What to produce

```
.github/
  workflows/
    eval-gated-context.yml           # the CI workflow
eval/
  promptfooconfig.yaml               # the sweep config (reused from exercise 03)
  thresholds.yaml                    # per-metric threshold table
  noise_band.csv                     # 10-run baseline variance measurement
  compute_delta.py                   # delta-computation + gate decision
  OVERRIDE.md                        # the override policy
notes/mod-108/
  ci-gate/
    design_memo.md                   # one-page memo: why these thresholds, what the gate catches
    sample_pr/
      pr_comment_pass.md             # a sample passing PR comment (screenshot or text)
      pr_comment_fail.md             # a sample failing PR comment
    pins.yaml                        # workflow versions, action SHAs, model + judge ids
```

## The workflow — reference shape

A reference shape for `.github/workflows/eval-gated-context.yml`;
fit to your repo's structure. Pin every action by SHA, not tag;
pin every tool version.

```yaml
name: eval-gated context change

on:
  pull_request:
    paths:
      - 'envelopes/**'
      - 'retrieval/**'
      - 'memory/**'
      - 'tools/**'
      - 'cache_layout/**'
      - 'ladder/**'
      - 'shots/**'
      - 'assertions/**'

concurrency:
  group: eval-gated-${{ github.ref }}
  cancel-in-progress: true

jobs:
  evaluate:
    runs-on: ubuntu-latest
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      OPENAI_API_KEY:    ${{ secrets.OPENAI_API_KEY }}
      MODEL_UNDER_TEST:  "<same as exercise-01 pins>"
      JUDGE_MODEL:       "<same as exercise-01 pins>"
      RAGAS_VERSION:     "0.2.11"
      PROMPTFOO_VERSION: "0.76.0"
      DATASET_TAG:       "v1.0"

    steps:
      - uses: actions/checkout@<sha>
        with:
          fetch-depth: 0

      - name: Install harness
        run: |
          python -m pip install "ragas==${{ env.RAGAS_VERSION }}"
          npm install -g "promptfoo@${{ env.PROMPTFOO_VERSION }}"

      - name: Fetch cached baseline
        id: baseline-cache
        uses: actions/cache@<sha>
        with:
          path: eval/baseline_results.json
          key: baseline-${{ env.DATASET_TAG }}-${{ env.MODEL_UNDER_TEST }}-${{ env.JUDGE_MODEL }}-${{ hashFiles('envelopes/**', 'retrieval/**', 'memory/**', 'tools/**', 'cache_layout/**', 'ladder/**', 'shots/**') }}

      - name: Run baseline eval
        if: steps.baseline-cache.outputs.cache-hit != 'true'
        run: |
          git fetch origin main
          git worktree add ../main-baseline origin/main
          cd ../main-baseline
          promptfoo eval --config eval/promptfooconfig.yaml \
            --output ../pr/eval/baseline_results.json

      - name: Run candidate eval
        run: |
          promptfoo eval --config eval/promptfooconfig.yaml \
            --output eval/candidate_results.json

      - name: Compute delta + decide gate
        id: gate
        run: |
          python eval/compute_delta.py \
            --baseline eval/baseline_results.json \
            --candidate eval/candidate_results.json \
            --thresholds eval/thresholds.yaml \
            --output eval/delta.md

      - name: Post sticky PR comment
        if: always()
        uses: marocchino/sticky-pull-request-comment@<sha>
        with:
          header: eval-gated-context-change
          path: eval/delta.md

      - name: Fail job on regression
        if: steps.gate.outputs.gate == 'fail'
        run: |
          echo "eval-gated gate FAILED — see PR comment."
          exit 1
```

## Steps

1. **Pick the envelope-relevant path filter.** Use chapter 06's
   table as a starting point; adjust to your repo's layout.
   Document the filter in `design_memo.md`.
2. **Measure the noise band.** Re-run the exercise-01 Ragas
   sheet 10× against the same baseline envelope, same dataset,
   same judge. Save as `noise_band.csv`. Compute per-metric
   stdev; 2× stdev becomes the threshold band. This is the
   measurement the gate stands on; shortcut it and the gate
   is guessed.
3. **Author `thresholds.yaml`.** For each of {context_precision,
   context_recall, faithfulness, context_sufficiency,
   mean_latency_ms, input_tokens_p95}, set the delta threshold
   at the 2× stdev band plus a small margin (chapter 06). State
   margins in the `design_memo.md`.
4. **Write `compute_delta.py`.** Loads baseline + candidate
   result JSON, computes per-metric means + deltas, compares
   against thresholds, emits a Markdown comparison table to
   `delta.md`, sets the GHA output `gate=pass|fail`. Keep it
   simple (≤ 150 lines).
5. **Write the workflow YAML.** Use the reference shape; pin
   action SHAs; pin tool versions; set the path filter.
6. **Write `OVERRIDE.md`.** Document the override mechanism:
   the PR label (e.g., `eval-gate-override:<reason>`), the
   required reason, the follow-up issue the CI opens when the
   override is applied, the weekly review cadence.
7. **Dry-run against a benign PR.** Open a PR that touches
   an envelope path (a no-op comment change) and verify the
   gate passes and the comment is posted.
8. **Dry-run against a known-bad PR.** Open a second PR with
   a deliberate regression (e.g., truncate retrieval top-k to
   1); verify the gate fails and the comment is clear about
   which metric regressed and by how much.
9. **Write `design_memo.md`** per the acceptance criteria.

## What to read before touching the editor

- Chapter 06 of this module.
- GitHub Actions docs — `paths` filter, `concurrency`,
  `actions/cache`, custom-output marshalling.
- The Promptfoo CLI reference for the version you pin —
  `promptfoo eval --output` shape, exit-code contract.
- Chapter 03 — the Promptfoo config and the Ragas bridge your
  job reuses.
- Your repo's existing CI pipeline — the job should compose
  with (not replace) the existing checks.

## Acceptance criteria

- `.github/workflows/eval-gated-context.yml` exists and runs
  on PRs touching envelope-relevant paths.
- **All action and tool versions pinned.** Action SHAs (not
  tag names), tool versions (`ragas==`, `promptfoo@`).
- `eval/noise_band.csv` contains **10 rows of per-metric
  score for the baseline envelope**, with per-metric stdev
  computed. The 2× stdev value is cited in `thresholds.yaml`.
- `eval/thresholds.yaml` sets a delta threshold per metric,
  defensible against the measured noise band. Nothing is
  "looks about right".
- `eval/compute_delta.py`:
  - Loads both result files.
  - Computes per-metric mean + delta.
  - Writes a Markdown table including: baseline, candidate,
    delta, threshold, pass/fail per metric; plus pins
    (model, judge, versions, dataset tag, SHAs).
  - Sets a GHA output `gate=pass|fail`.
- The **baseline is cached** keyed on the hash of all
  envelope-relevant paths and the pin block. A re-run with
  the same baseline SHA skips the baseline re-run.
- The **PR comment is sticky** — it updates in place, not as a
  new comment per push.
- `OVERRIDE.md` documents:
  - The label / mechanism to override.
  - A **required reason** (PR description must cite it).
  - A **follow-up issue** opened automatically by the job on
    override, with the delta embedded.
  - A **weekly review cadence** for overrides (who reads
    them; where that living log lives).
- **The dry-run against a known-bad PR demonstrates a fail.**
  Attach the failing PR comment as `sample_pr/pr_comment_fail.md`.
- `design_memo.md` contains:
  1. **Why these thresholds.** One paragraph per metric;
     noise band + margin + sanity check.
  2. **Why this path filter.** The set of files the job is
     scoped to, and the explicit decisions about files it
     is NOT scoped to (prompt-text, docs, tests).
  3. **Cost sheet.** Per-PR expected cost + nightly expected
     cost. The budget line the job sits inside.
  4. **Escalation seams.** Which deltas the team will
     escalate to `ai-eval-engineer` (judge issue) or to
     `model-evaluation-engineer` (significance question),
     and how.
  5. **What the gate does NOT catch.** One paragraph: the
     failure modes this gate will miss (e.g., very rare row
     shapes not in the dataset; online drift; red-team
     injection — mod-109). Named explicitly so the gate is
     not mistaken for a full safety net.
- The workflow runs cleanly on a fresh clone without manual
  intervention beyond secret injection.

## Stretch goals

- **Bootstrap-CI delta variant.** Replace the 2× stdev
  heuristic with a per-metric bootstrap confidence interval on
  the delta; gate on whether 0 is in the CI. Note in the memo
  the dependency on the `model-evaluation-engineer` peer for
  rigorous threshold choice.
- **Statistical sample-size note.** Compute, for the CI gate's
  current N, the minimum detectable effect size per metric.
  Add a line to the memo: "at N = 50, this gate cannot
  reliably detect deltas smaller than 0.04 on context_recall".
  Sets expectations for reviewers.
- **Promptfoo + Ragas compose with Phoenix.** Export the
  gate run's traces into Phoenix (chapter 05); link from the
  PR comment to the Phoenix run. A reviewer debugging a fail
  clicks straight into attribution.
- **Red-team gate parallel.** Scaffold a sibling CI job for
  mod-109's injection probes using the same infrastructure
  (Promptfoo + the same path filter). Document in the memo
  that mod-109 is the companion; do not implement it here.
- **Multi-environment sweep.** Add a second provider as a
  matrix dimension (e.g., Claude + GPT). The gate checks both;
  divergence between providers is itself a signal. Caveat the
  cost impact in the memo.
- **Override log.** Automate the weekly override review as a
  separate scheduled workflow that posts a digest of the
  week's overrides to a designated channel / issue. Keeps the
  review from drifting.
