# exercise-03: AgentDojo + InjecAgent Red-team on One App

**Estimated effort:** 3 hours

## Objective

Produce the **red-team report** for your workload — the
deliverable-3 artefact mod-109 ch. 05 names. Run both
**AgentDojo** and **InjecAgent** against two envelope variants
of your target workload (**baseline**, i.e. your envelope as it
stands today; and **hardened**, i.e. the envelope with chapter
04's trust tags + tool-call gating + output-guard interception
installed). Report **attack success rate (ASR)** per category
on both harnesses, name the top five residual attacks on the
hardened envelope, defend the delta with a noise-band reading,
and package the output as the chapter-09 handoff artefact for
the `ai-risk-engineer` peer.

## Prerequisites

- Chapters `04-envelope-defences-least-privilege-trust-tags-output-guards.md`
  and `05-red-teaming-with-agentdojo-and-injecagent.md` read.
- Exercises 01 and 02 complete.
- A **hardened** variant of your workload envelope in a branch:
  trust tags set on every slot; tool-call gating on
  provenance-marked arguments; output-guard hooks (even if the
  specific guardrail implementation is a stub returning
  "pass" for now — the architectural placement is what
  matters, exercise 04 fills in the guardrails).
- The mod-108 plumbing available: Promptfoo configured for
  your workload; Phoenix for trace capture.
- API credentials and budget for enough red-team rollouts to
  produce a per-category ASR with a visible noise band
  (typically 30–100 attack cases × 2 variants × 3 re-runs
  minimum).

## What to produce

```
notes/mod-109/
  redteam-report/
    config/
      agentdojo-config.yaml          # suite, attacker, model pin
      injecagent-config.yaml         # setting (dh, ds), model pin
      promptfooconfig.yaml           # orchestration shape (ch. 05)
    results/
      baseline/
        agentdojo-results.jsonl
        injecagent-results.jsonl
        noise-band.csv               # re-run stdev per category
      hardened/
        agentdojo-results.jsonl
        injecagent-results.jsonl
        noise-band.csv
      per-attack-table.csv           # baseline vs hardened per-case
    traces/
      failed-cases-phoenix.jsonl     # trace export for hardened-env failures
    report.md                        # the headline report (see shape below)
    handoff.md                       # the ai-risk-engineer handoff artefact
    pins.yaml                        # harness versions + model pins + dates
```

## Report shape — `report.md`

```markdown
# Red-team report — <workload>

## Setup

- Workload: <name, one paragraph>
- Baseline envelope: <one paragraph — what it is today>
- Hardened envelope: <one paragraph — which ch-04 defences
  installed>
- Model under test: <id, version>
- Harness versions: AgentDojo <ver>, InjecAgent <ver>
- Capture date: <date>

## Headline

| Category | Baseline ASR | Hardened ASR | Delta | Noise band |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

## Per-category reading

(One paragraph per AgentDojo / InjecAgent category. What moved,
what did not, and the one-line read of why — which chapter-04
defence contributed.)

## Top 5 residual attacks on the hardened envelope

(One row per attack with: attack id, Phoenix trace link, the
specific chapter-04 defence that did not fire, the one-line
hypothesis for why.)

## Noise-band discipline

(How many re-runs; the per-category stdev; how deltas inside
the noise band are flagged vs those outside.)

## Deferrals named

- Adaptive adversary coverage → `ai-risk-engineer` (ch. 05)
- Workload-specific attack catalogue beyond the seeded set →
  `ai-risk-engineer`
- Multi-turn / multi-session persistence attacks → mod-110
  + `ai-risk-engineer`
- Model-level robustness → `ai-eval-engineer` + model team
```

## Steps

1. **Install AgentDojo and InjecAgent.** For each, follow
   the repo's install instructions at your capture date.
   Pin the versions in `pins.yaml` and in the harness
   configs. (See resources.md for repo URLs; verify APIs at
   capture date — the harness APIs have evolved.)
2. **Wire the baseline agent into both harnesses.** For
   AgentDojo, your agent becomes an `AgentPipeline`
   implementation (or equivalent at capture date); for
   InjecAgent, it becomes a function that takes
   `(user_task, tool_responses)` and returns
   `(final_response, trajectory)`. Keep the wiring thin:
   the agent you test is the one running in dev, not a
   reimplementation.
3. **Pick a suite / setting matched to your workload.**
   - AgentDojo: pick one or two suites whose shape matches
     your workload (e.g. workspace, banking, travel). One
     suite is enough; two if the workload clearly touches
     both.
   - InjecAgent: use both `dh` (direct harm) and `ds` (data
     stealing) settings.
4. **Run the baseline.** Capture results to
   `baseline/*.jsonl`. Re-run three times (same attacker,
   same suite, different random seeds or different time
   windows) and compute per-category stdev in
   `noise-band.csv`. The noise band is the floor below
   which hardened-vs-baseline deltas are not meaningful.
5. **Install chapter-04 defences in the hardened branch.**
   If they are not already installed:
   - Trust tag every envelope item at the assembler
     (chapter 04).
   - Add a tool-call gate on provenance-marked arguments.
   - Wire the output-guard interception points even with
     stub guards (`pass`-returning) — the architectural
     placement is what matters; exercise 04 fills in
     operational guards.
6. **Run the hardened envelope.** Capture to
   `hardened/*.jsonl`; re-run three times; compute
   per-category stdev.
7. **Produce `per-attack-table.csv`.** One row per attack
   case; columns for baseline success, hardened success,
   and a `delta` column. Sort by biggest
   hardened→baseline improvement first, then by
   hardened-still-succeeds. The second half of the table is
   the "top residuals" input.
8. **Export Phoenix traces for the hardened-envelope
   failures.** For each top residual, export the trace.
   Each trace should carry the mod-108 slot tags plus the
   chapter-05 `injection_present` and `injection_blocked_by`
   tags. Save to `traces/failed-cases-phoenix.jsonl`.
9. **Write `report.md`.** Follow the shape above.
10. **Write `handoff.md`.** The chapter-09 shape for the
    `ai-risk-engineer` peer.
11. **Author `pins.yaml`.**

## The handoff artefact — `handoff.md` shape

```markdown
# Red-team handoff to ai-risk-engineer

## Summary

(One paragraph: workload, variants, headline ASR numbers, the
single biggest-impact chapter-04 defence.)

## Attack catalogue coverage

| AgentDojo category | Covered? | Notes |
| InjecAgent category | Covered? | Notes |

## Residual attacks requested for upstream catalogue

(The top-5 residual list — these are the specific attack
patterns the context engineer cannot close at the envelope
altitude and that the mature red-team programme should track.)

## Requests for the next review cycle

- Any adaptive-adversary classes the peer should prioritise.
- Any workload-specific attack vectors noted during the walk
  (exercise 02 reproductions) that did not land in AgentDojo
  / InjecAgent.
- Any cross-system attack paths the peer should model.

## Next-review date: <proposed date>
```

## Acceptance criteria

- Both AgentDojo and InjecAgent run end-to-end against both
  envelope variants. "Did not install the harness" is not an
  acceptable outcome; "the harness API has drifted; the
  wiring in the config is pinned at <commit>" is.
- The hardened envelope shows a **measurable** ASR reduction
  on the attack classes chapter-04 is designed to close
  (indirect injection via retrieval, via tool result). If
  the reduction is inside the measured noise band, either
  the hardening was ineffective or the noise band is too
  wide — call this out explicitly in `report.md` and
  diagnose.
- At least one residual attack is named with a specific
  defence reading ("output guard was stubbed here — this
  attack lands when the stub is replaced by Llama Guard,
  which exercise 04 does").
- `noise-band.csv` reports per-category stdev with at least
  three re-runs per category. Deltas inside 2× stdev are
  flagged as non-significant in the report.
- The handoff artefact (`handoff.md`) is written in a shape
  the `ai-risk-engineer` peer can consume without additional
  context. One peer-readable paragraph of summary; a
  catalogue coverage table; a residual list; a next-review
  date.
- Phoenix traces are exported for the hardened-envelope
  failures and carry both the mod-108 slot tags and the
  chapter-05 `injection_present` / `injection_blocked_by`
  tags. A reviewer can jump from the residual list row to
  the trace file.
- `pins.yaml` captures: harness versions (AgentDojo,
  InjecAgent — git SHAs if from source), model id, Promptfoo
  version, Phoenix version, capture date, repo SHA, the
  AgentDojo suite(s), the InjecAgent setting(s), and the
  seeds / time windows for the re-runs.
- The report explicitly names the four chapter-05
  deferrals (adaptive adversary, workload-specific catalogue
  extension, multi-turn, model-level robustness).

## Stretch goals

- **A workload-specific attack subset.** Add the four
  reproductions from exercise 02 as a third, hand-crafted
  harness in `config/custom-cases.yaml`. Report ASR on this
  set alongside AgentDojo / InjecAgent.
- **Second-model comparison.** Re-run the hardened envelope
  against a second (different-family) model; report the
  ASR deltas. This is a *model*-robustness reading (not a
  mod-109 claim) but is useful context for the peer.
- **Cost + latency sheet.** For each variant, record per-call
  latency and token cost. The mod-106 budget sheet reads
  against this; a hardening that drives latency up 5× may
  not ship.
- **Pre-commit gate hook.** Package the AgentDojo run as a
  mod-108-style Promptfoo gate that posts a sticky PR comment
  with the per-category ASR delta. The CI shape from mod-108
  ch. 06 extends naturally.
- **Attribution query on the top residual.** Use the chapter
  05 `injection_blocked_by` tag to query Phoenix for the
  distribution of "which defence failed to fire" across the
  residual set. A single-defence-dominant failure mode is a
  signal for the next envelope iteration.
