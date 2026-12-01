# Eval-Gated Context Changes — CI Job and Thresholds

## Motivation

Chapters 02–05 built the context eval posture: metrics (ch. 02),
sweeps (ch. 03), pressure tests (ch. 04), attribution (ch. 05).
This chapter turns the posture into **a merge gate**.

Any non-trivial change to the envelope — a new chunker, a
re-ordered tool-definition block, a ladder tier change, a new
few-shot bank, a cache-boundary move — is a change to the bytes
the model reads, and any change to those bytes can move quality.
The default engineering workflow (unit tests on CI, review,
merge) does not catch that: unit tests check the assembler
mechanics, not the model's response quality. The eval-gated CI
job is the pattern that closes the gap.

The job is small and well-scoped:

1. Detect that a candidate PR has changed envelope-relevant
   files.
2. Run the Ragas + Promptfoo eval suite against the candidate
   envelope.
3. Compute the **delta** against the baseline (main-branch
   envelope on the same eval dataset, same judge, same version
   pins).
4. **Gate** on the delta against defensible thresholds — fail
   the merge if a key metric regressed past its noise band.
5. Post the comparison table as a PR comment so the reviewer
   sees the numbers.

The ethos: **merge no envelope change without a measured delta
against the baseline.** The CI job is how that ethos survives
contact with a busy team.

## The job, in one picture

```
   PR touches envelope file?
          │
          ├─ no ─→ skip (nothing to measure)
          │
          └─ yes
              │
              ▼
   ┌──────────────────────────────┐
   │  pin versions:               │
   │    model, judge, ragas,      │
   │    promptfoo, dataset tag    │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │  run eval on BASELINE envelope│  ◀─ cached if main-branch SHA unchanged
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │  run eval on CANDIDATE env    │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │  compute per-metric delta     │
   │  compare to threshold band    │
   └──────────────┬───────────────┘
                  │
                  ├─ within band ───→ pass  → post comment, allow merge
                  │
                  ├─ positive move ─→ pass  → post comment with "ship" flag
                  │
                  └─ negative move ─→ fail  → post comment, block merge
```

Three things the picture makes concrete:

1. **The baseline is re-run, not quoted.** Even with pinned
   versions, judge sampling and decoding drift leak noise. The
   baseline is re-run against the *same* judge and model on
   *this* CI run, so the delta is apples-to-apples. (Where the
   main-branch SHA is unchanged and all pins are the same, the
   baseline can be served from a cache; see "Cost control"
   below.)
2. **The gate is on the delta, not on an absolute.** "Context
   recall ≥ 0.75" is the wrong gate — a regression from 0.80
   to 0.76 is a bad merge that passes it. "Context recall
   delta ≥ −0.02" is the right shape.
3. **The gate is per-metric, not aggregated.** A sweep that
   wins on recall but loses on faithfulness should fail; a
   mean across the two would allow it. Each ch. 02 metric
   gets its own threshold.

## What counts as an "envelope-relevant file"

The CI job triggers on a path filter. A minimal set for a
mod-101–107-shaped repo:

```yaml
paths:
  - 'envelopes/**'           # Jinja / DSPy envelope templates (mod-102)
  - 'retrieval/**'           # retrieval + chunker config (mod-103)
  - 'memory/**'              # memory tiers + ladder config (mod-104)
  - 'tools/**'               # tool definitions and MCP surface (mod-105)
  - 'cache_layout/**'        # ordering config (mod-106)
  - 'ladder/**'              # mod-107 ladder + map-reduce config
  - 'shots/**'               # few-shot banks
  - 'assertions/**'          # Promptfoo assertions, Ragas bridge (mod-108)
  - 'eval/dataset/**'        # the eval dataset itself (see note below)
```

Two rules the path list enforces:

- **Prompt-text changes are routed to `prompt-engineer`**, not
  into this job. The context engineer's gate covers the
  *envelope shape*; the prompt-text author's gate covers the
  *text*. They may share a dataset but live in different CI
  jobs.
- **Dataset changes are special.** An eval-dataset change is a
  methodology change — it changes what "a delta" means. The
  job should either (a) block on dataset changes and require a
  separate approval from the `ai-eval-engineer` peer, or (b)
  rebase the baseline on the new dataset so the first run with
  the new dataset establishes the fresh baseline. Pick one;
  document it.

## Thresholds — picking them, defending them, revising them

The hardest part of the CI gate is *where to set the
thresholds*. A threshold too tight blocks on judge noise and
the team learns to disable the gate. A threshold too loose lets
real regressions through. The approach this module teaches is
**measured thresholds, not guessed thresholds.**

### Step 1 — measure the noise band

Before setting any threshold, run the eval suite N times
(10–20) against the *same* baseline envelope. Nothing changes
except the judge's sampling. Record the standard deviation of
each metric across runs.

```
metric                mean   stdev   2× stdev band
--------------------------------------------------
context_precision     0.78   0.014   ±0.028
context_recall        0.72   0.021   ±0.042
faithfulness          0.81   0.018   ±0.036
context_sufficiency   0.74   0.015   ±0.030
```

The **2× stdev band** is the no-op noise envelope. A delta
inside the band is indistinguishable from re-rolling the dice.

### Step 2 — set the gate at the edge of the band

For each metric, set the fail threshold at the band's lower
edge, with a small safety margin:

```yaml
thresholds:
  context_precision:   delta_min: -0.03    # noise is ±0.028; small margin
  context_recall:      delta_min: -0.05    # noise is ±0.042
  faithfulness:        delta_min: -0.04
  context_sufficiency: delta_min: -0.04
  mean_latency_ms:     delta_max: +300     # mod-106 cost regression guard
  input_tokens_p95:    delta_max: +500     # mod-106 token regression guard
```

Three defences a reviewer should be able to run against this
table:

- **"Why these numbers and not stricter?"** The band width is
  the noise floor; a stricter gate blocks on judge noise.
- **"Why these numbers and not looser?"** A looser gate lets
  real regressions through; the band width is already the
  minimum defensible detection size.
- **"Why these metrics?"** The chapter-02 four cover the
  envelope; the latency and token guards cover the mod-106
  budget regression.

### Step 3 — revise when the baseline moves materially

When the baseline envelope changes materially (the ladder was
redesigned, the retrieval was re-tuned), the noise band must be
re-measured. Thresholds that were defensible against one
baseline are not automatically defensible against the next.
Treat the threshold table as a tracked artefact; version it
alongside the eval dataset.

### Step 4 — power the gate with enough rows

The noise band shrinks as `N` (the number of eval rows) grows.
A 25-row eval has ~2× the stdev of a 100-row eval. For CI,
the practical sweet spot is 50–200 rows: large enough that the
band is tight, small enough that the per-PR cost is bearable.
A rigorous statistical defence of "is this delta real" — power
analysis, bootstrap confidence intervals — is
`model-evaluation-engineer`'s territory per chapter 07; the
2× stdev band is the engineering-grade approximation mod-108
teaches.

## A reference GitHub Actions workflow

A minimal, reference-shape GitHub Actions workflow. Pin
everything; comment liberally.

```yaml
# .github/workflows/eval-gated-context.yml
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

jobs:
  evaluate:
    runs-on: ubuntu-latest
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      OPENAI_API_KEY:    ${{ secrets.OPENAI_API_KEY }}
      # Pins — every number here is part of the measurement.
      MODEL_UNDER_TEST:  "claude-sonnet-4-5"           # example
      JUDGE_MODEL:       "gpt-4o-mini"                 # example; cross-family
      RAGAS_VERSION:     "0.2.11"                      # pin
      PROMPTFOO_VERSION: "0.76.0"                      # pin
      DATASET_TAG:       "v3.2"                        # pin

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # need main for the baseline

      - name: Install harness
        run: |
          python -m pip install "ragas==${{ env.RAGAS_VERSION }}"
          npm install -g "promptfoo@${{ env.PROMPTFOO_VERSION }}"

      - name: Fetch cached baseline (if main-branch SHA unchanged)
        id: baseline-cache
        uses: actions/cache@v4
        with:
          path: eval/baseline_results.json
          key: baseline-${{ env.DATASET_TAG }}-${{ env.MODEL_UNDER_TEST }}-${{ env.JUDGE_MODEL }}-${{ hashFiles('envelopes/**', 'retrieval/**', 'memory/**', 'tools/**', 'cache_layout/**', 'ladder/**', 'shots/**') }}

      - name: Run baseline eval (if not cached)
        if: steps.baseline-cache.outputs.cache-hit != 'true'
        run: |
          git fetch origin main
          git worktree add ../main-baseline origin/main
          cd ../main-baseline
          promptfoo eval --config promptfooconfig.yaml --output ../pr/eval/baseline_results.json

      - name: Run candidate eval
        run: |
          promptfoo eval --config promptfooconfig.yaml --output eval/candidate_results.json

      - name: Compute delta and gate
        id: gate
        run: |
          python eval/compute_delta.py \
            --baseline eval/baseline_results.json \
            --candidate eval/candidate_results.json \
            --thresholds eval/thresholds.yaml \
            --output eval/delta.md

      - name: Post comparison comment
        if: always()
        uses: marocchino/sticky-pull-request-comment@v2
        with:
          header: eval-gated-context-change
          path: eval/delta.md

      - name: Fail job on regression
        if: steps.gate.outputs.gate == 'fail'
        run: |
          echo "eval-gated gate FAILED — see PR comment."
          exit 1
```

Three choices the workflow makes explicit:

1. **The baseline is run from `origin/main`, not from a pinned
   number.** The baseline is "what main actually does right
   now", not "what the old PR description said main did a
   month ago". Cache the baseline where it is cheap to; still
   re-run when inputs change.
2. **The gate is a dedicated Python script, not a YAML
   expression.** `eval/compute_delta.py` is where the
   per-metric thresholds live; keeping the logic in code (and
   under the eval team's review) is more defensible than a
   sprawling GitHub-expressions config.
3. **The comparison comment is sticky.** Each new push updates
   the same comment, not a new one per run. The reviewer sees
   the current delta without scrolling.

The `compute_delta.py` script itself is just the decision logic
— load both results, compute per-metric means and deltas,
compare against the threshold table, emit a Markdown comparison
table, set a GitHub Actions output. A straightforward
implementation and part of exercise 05.

## Cost control — the sweep is not free

The job runs N × 2 model calls (N rows times two envelopes)
plus judge calls. On a 100-row dataset with a chat-model and an
LLM-judge, the per-PR cost can run from pennies to several
dollars. Three levers:

1. **Cache the baseline.** If `origin/main`'s envelope hash is
   unchanged, the previous baseline result is cached (see the
   `actions/cache` step). Only run the baseline fresh when it
   must change.
2. **Split cheap vs. expensive assertions.** Run the
   `contains` / `regex` / `latency` / `token` assertions on
   every PR (zero-cost). Run the LLM-judged assertions
   (Ragas, `llm-rubric`) only on PRs that actually touch the
   envelope paths. The path filter already does this; the
   split prevents a cheap doc change from triggering the
   sweep.
3. **Sample for huge datasets.** If `N = 1000`, run the full
   sweep nightly on a schedule, and run a 50-row stratified
   sample on PRs. The nightly carries statistical power; the
   PR carries fast feedback. Chapter 07's `ai-eval-engineer`
   handoff is where "is my sample representative" becomes a
   rigorous question.

The right split is per-project; the discipline is to **measure
the cost of the job and defend it against the cost of a bad
merge.** A broken chunker that ships for a day costs more than
the sweep that would have caught it.

## When to override the gate — the emergency exit

The gate must have an escape hatch. A production outage fix
that is strictly defensive (a tool-def change that patches a
security issue; a ladder emergency rollback) should not be
blocked on a +0.05 faithfulness delta. Two patterns:

1. **A PR label override.** A label like
   `eval-gate-override:<reason>` bypasses the fail; the CI job
   still posts the delta comment. The override carries the
   reviewer's name and must cite a reason. Overrides are
   logged and reviewed weekly — a team that overrides
   routinely has a bad gate, not a lucky one.
2. **A follow-up-issue requirement.** When the override is
   applied, the CI job opens an issue on the repo tagged
   `eval-gate-regression`, with the delta table and the
   override reason. The issue stays open until the regression
   is re-measured and either cleared or re-fixed. This is the
   mechanism that keeps overrides from silently normalising
   regressions.

The override is not optional infrastructure; a gate without an
override will be bypassed via less visible means (branch-
protection relaxations, reverting the change post-merge, direct
pushes to main). Build the exit; log it; review it.

## The PR comment — what good looks like

The sticky comment the job posts is the reviewer's primary
artefact. Shape it carefully:

```markdown
### eval-gated context change — results

**Baseline:** `main @ e3f91ab` ·
**Candidate:** `pr-847 @ 4d8c013` ·
**Model:** `claude-sonnet-4-5` ·
**Judge:** `gpt-4o-mini` ·
**Ragas:** `0.2.11` ·
**Dataset:** `v3.2 (100 rows)`

| metric                  | baseline | candidate | delta   | threshold | result |
|-------------------------|----------|-----------|---------|-----------|--------|
| context_precision       | 0.776    | 0.812     | +0.036  | ≥ −0.03   | ✅     |
| context_recall          | 0.714    | 0.761     | +0.047  | ≥ −0.05   | ✅     |
| faithfulness            | 0.804    | 0.792     | −0.012  | ≥ −0.04   | ✅     |
| context_sufficiency     | 0.742    | 0.779     | +0.037  | ≥ −0.04   | ✅     |
| mean_latency_ms         | 1180     | 1250      | +70     | ≤ +300    | ✅     |
| input_tokens_p95        | 18 400   | 18 650    | +250    | ≤ +500    | ✅     |

**Gate: PASS.**

Top five per-row movers (see full artefact):
1. "query about multi-hop: constraints across turns" — recall +0.42
2. "query asking for an acronym from day 3" — recall −0.18
3. "query about the deferred decision on auth" — faithfulness −0.11
4. …

Full artefacts: [promptfoo-report.html](…) · [per-row CSV](…) · [Phoenix trace](…)
```

Three features of the comment that matter:

1. **Versions are the first thing.** Baseline SHA, candidate
   SHA, model id, judge id, library versions, dataset tag. A
   future reviewer who opens this PR in six months must know
   what the numbers meant.
2. **The threshold is cited next to the delta.** The reviewer
   can confirm the gate decision without opening the config.
3. **The row-level movers are called out, not just aggregates.**
   This is where chapter 05's attribution leads begin — the
   "acronym from day 3" row is the lead to open in Phoenix.

## What this chapter is *not* teaching

- **Not a CI platform tutorial.** GitHub Actions, GitLab CI,
  Buildkite, CircleCI — the shape is the same, the syntax is
  not. The reference workflow uses GHA because it is common;
  port the shape where you work.
- **Not online gating.** This chapter gates *merges*; it does
  not gate *traffic*. Online quality guardrails (Llama Guard,
  content moderation, latency SLOs) belong to mod-109
  (security / governance) and mod-111 (observability / replay).
- **Not model-benchmark gating.** "Did GPT-5-mini beat GPT-4o
  on HELM" is `model-evaluation-engineer`'s altitude. The
  mod-108 gate is at the envelope level, not the model level.
- **Not experiment design.** "Is this A/B statistically
  significant" is a `model-evaluation-engineer` deliverable.
  The 2× stdev band is the engineering-grade heuristic; the
  rigorous version — power, p-values, bootstrap CIs — is the
  peer handoff per chapter 07.

## Summary

- The CI job runs the ch. 02–05 posture on every PR that
  touches envelope-relevant paths, gates on per-metric deltas
  against a measured noise band, and posts a comparison table
  as a sticky PR comment.
- The baseline is re-run (or served from a hash-keyed cache),
  not quoted; apples-to-apples against the candidate is what
  makes the delta measurable.
- Thresholds are measured first (2× stdev of a noise-floor
  run) and revised when the baseline moves materially. Each
  metric gets its own threshold; aggregation hides
  regressions.
- The gate has an override with a required reason and a
  follow-up issue. A gate without an escape hatch is a gate
  the team will route around.
- Cost control: path filters, baseline caching, cheap/expensive
  assertion split, nightly for large datasets and sample for
  PRs. The sweep must be cheap enough that it is run, not so
  thorough that it is skipped.
- Rigorous statistical claims (significance, CIs, power) are
  the `model-evaluation-engineer` peer handoff (chapter 07).

Chapter 07 picks up the two seams this chapter has been pointing
at: the `ai-eval-engineer` handoff (judge calibration, online
eval, dataset lifecycle, drift) and the `model-evaluation-
engineer` handoff (statistical methodology). The contract with
each peer is the subject of the next chapter.
