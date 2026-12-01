# exercise-02: Code-Review Policy for Context Changes

**Estimated effort:** 2 hours

## Objective

Produce **deliverable 2** of mod-112: a one-page,
versioned code-review policy in the chapter-04 shape, plus a
worked example showing three real PRs classified under it
with the associated gate output attached.

The policy is the invariant that keeps the ex. 01 design
doc from drifting between quarterly reviews. Without it, a
good design doc becomes a good archaeological artefact —
true at authoring, less and less true as PRs land. The
policy is what makes the design doc *load-bearing* at PR
cadence.

## Prerequisites

- Chapter [`04-code-review-policy-for-context-changes.md`](../04-code-review-policy-for-context-changes.md)
  read start to finish; the decision tree and four gates
  are the rubric.
- Exercise 01 complete. The design doc is what the policy's
  classifications read against — "what does the diff change
  against design doc §<N>?" is the first-order question.
- Access to a repo with at least three recent PRs that
  touch an envelope-engineered feature. The PRs can be
  from the ex. 01 feature's repo, from another real
  project, or from a historical log. Synthetic PRs are a
  last resort; call out the synthesis explicitly if used.
- Access (or read-only access) to the mod-108 CI gate (or
  the project's equivalent eval-gate CI). If the gate is
  not yet in place, synthesise a gate output but call out
  that the gate is not yet running.
- `ai-risk-engineer` contact (or your own red-team CI
  pipeline from mod-109) for the red-team-class example.
  If neither is available, synthesise and call it out.

## What to produce

```
notes/mod-112/
  policy/
    policy.md                       # the one-page policy, ch. 04 shape
    classified-prs/
      pr-A.md                       # PR 1: classification + gate output
      pr-B.md                       # PR 2: classification + gate output
      pr-C.md                       # PR 3: classification + gate output
    writeup.md                      # one page: what the policy caught,
                                    # where it would miss, update plan
```

### `policy.md` — the one-page policy

Fixed shape, ch. 04 verbatim. Keep it to one page; if it
spills past two, aggressive compression is warranted.

```
# <team or product-area> context-change code-review policy
version: v<N>
last reviewed: YYYY-MM-DD
owner: <context engineer>
reviewers: <the ch. 03 panel's five slots>

## Scope
Every pull request in <repo-paths> that touches the
context envelope: assemblers, renderers, retrievers, memory
writers, tool definitions, prompt templates, eval datasets,
caching configuration, trust-tag enforcement, guardrail
configuration, or any other file enumerated in <paths-file>.

## Classifications
Four classes, nested: safe-to-ship ⊆ eval-gate ⊆ red-team ⊆
product sign-off.

## Decision tree
<the ch. 04 four-question tree, verbatim, with the team's
chosen cost-sheet threshold filled in for Q1>

## Gates — what each class requires before merge
<safe-to-ship, eval-gate, red-team, product-signoff — ch. 04
list, with team-specific reviewer names>

## Emergency hotfix path
<ch. 03 emergency clause lifted; T+5 follow-up panel re-sign>

## Policy versioning
Bumped on any decision-tree or gate change; changes go
through the ch. 03 design-doc panel.
```

### `classified-prs/pr-X.md` — one per PR

Three PRs, three files. Each file:

```
# PR: <short title / link>
## diff summary
<2–3 sentences: what the PR changes, in which files>

## classification
class: <safe-to-ship | eval-gate | red-team | product sign-off>
tree walk:
  Q1: <answer, with reasoning>
  Q2: <answer, with reasoning>
  Q3: <answer, with reasoning>
  Q4: <answer, with reasoning if reached>
first match: <which Q resolved the classification>

## gate output
<paste or link the CI gate output; what passed, what failed,
numbers>

## reviewer decision
<approve | block | approve-with-finding>
<one-paragraph reasoning, citing policy version>

## findings landed in design-doc §10
<one-line per finding, with owner / date>
```

Rules:

- **One PR must be classified safe-to-ship.** Something
  cosmetic, log-only, or invariant-preserving. If none of
  the three real PRs fit, synthesise one and label as
  synthesised. The point is to show the policy *admits*
  safe-to-ship, not just blocks.
- **One PR must be classified eval-gate.** A behavioural
  change at §2–§7 level. If this is all three of your PRs,
  that is also acceptable (it is the default), but then
  one PR should additionally stretch to red-team or
  product-signoff.
- **One PR must be classified red-team or product-
  signoff.** The policy only earns its keep when it
  distinguishes the high-stakes PRs. If no real PR
  qualifies, synthesise the smallest plausible red-team
  or product-signoff example (e.g., "hypothetical PR
  adding a new refund tool") and mark as synthesised.

### `writeup.md` — one page

Three sections:

1. **What the policy caught.** One paragraph per classified
   PR summarising the classification outcome and what it
   caught that an informal review would have missed.
2. **Where the policy would miss.** One paragraph on the
   gaps the walk-through exposed. "The decision tree
   doesn't have a clean branch for config-only changes"
   or "the cost-sheet threshold is still arbitrary — we
   picked 20% but don't have evidence." Honesty on gaps is
   graded.
3. **Update plan.** One paragraph on specific next-version
   edits: which policy-section changes you would propose,
   who signs off (the ch. 03 panel), by when.

## Steps

1. **Pick the three PRs.** Look at the last ~30 days of the
   repo. Prefer PRs with observable diffs in the
   assembler / retriever / memory / tool / caching files;
   avoid PRs that are 100% refactor.
2. **Pin the cost-sheet threshold.** Default is 20% from
   mod-106 ch. 04. Different number? Justify in `policy.md`.
3. **Draft `policy.md`.** One page. Resist the urge to
   expand the "Gates" section with examples; examples
   belong in `writeup.md`, not the policy.
4. **Classify PR A.** Walk the decision tree top-down.
   Record the walk explicitly in the PR file. The first
   match wins.
5. **Run the gate for PR A.** Safe-to-ship: unit tests +
   one-reviewer sign-off. Eval-gate: mod-108 CI gate output.
   Red-team: mod-109 ch. 05 ASR output + risk-engineer
   note. Product sign-off: cost-sheet delta + product-
   owner note. If the gate cannot be run (no CI, no
   dataset, no red-team runner), synthesise and label.
6. **Repeat for PR B and PR C.**
7. **Write `writeup.md`.** Three paragraphs; the format
   above.
8. **Bump the policy version in the design-doc §0
   header.** If this is the policy's first version, the
   design-doc's depends_on field adds `policy.md v1.0`.
9. **Self-review against ch. 04's anti-patterns.** Did
   any PR classify as safe-to-ship when it should have
   been eval-gate? Did any config-only PR get skipped
   because it was "just YAML"? Did any PR silently
   combine two classes? If yes, record in `writeup.md`
   § "Where the policy would miss."

## A reference scaffold

Not a solution. Shape only.

### Example `policy.md` (abbreviated)

```markdown
# acme/support-agent context-change policy
version: v1.0
last reviewed: 2026-12-01
owner: ce-X@acme
reviewers:
  - prompt-engineer: pe-Y
  - rag-engineer: re-Z
  - ai-eval-engineer: ee-A
  - ai-risk-engineer: re-B
  - llm-app-dev: app-C

## Scope
Every PR touching:
  - assembler/* (context assembly)
  - prompts/*.jinja
  - retrievers/*
  - memory/*
  - tools/*/spec.py
  - eval/*
  - config/caching.yaml

## Decision tree
Q1. Changes §1 problem / success / non-goals, or §6
    cost sheet by >20% of a baseline, or user-visible
    output format?  → PRODUCT SIGN-OFF
Q2. Changes §4 memory (promotion/eviction/retention/
    scoping/PII/writeback), §5 tool list (add/remove),
    §8 security review, or add new external data
    source?  → RED-TEAM
Q3. Changes §2 slot map, §3 retrieval contract, §4
    memory prose, §5 tool description / result
    formatting, §6 cache breakpoints, §7 eval dataset /
    targets, §9 decomposition, or any code observable
    in model output?  → EVAL-GATE
Q4. Typo / log / comment / test-only / invariant-
    preserving rewrite?  → SAFE-TO-SHIP
Default: EVAL-GATE.

## Gates
### safe-to-ship
- one CE reviewer approves
- unit tests pass
- no §2 invariant violated
- reviewer confirms Q4

### eval-gate
- safe-to-ship +
- mod-108 CI gate passing against eval/eval_rows.jsonl
- retrieval-side? per-metric delta commented in PR
- any mod-111 fixture firing? blocking until resolved

### red-team
- eval-gate +
- mod-109 ch. 05 AgentDojo+InjecAgent run, ASR per
  category <= pinned threshold
- ai-risk-engineer co-signs
- new data source? provenance tag + retention declared
- new tool? least-privilege posture explicit

### product sign-off
- red-team +
- product-owner approval
- cost-sheet delta in PR body
- §1 or §7 target updated in same PR if changed

## Emergency hotfix
Ship without panel iff:
  - incident ticket logged
  - design-doc §0 bumps to `status: hotfix`
  - T+5 business days: panel re-sign-off

## Versioning
Policy changes go through the ch. 03 panel (all 5 reviewers).
Classification tree changes require risk-engineer concurrence.
```

### Example `pr-A.md` (abbreviated)

```markdown
# PR: feat: numbered retrieval chunks with inline source tags
link: <repo>/pull/4217

## diff summary
Updates retrievers/format.py to emit numbered chunks
(`[1] ...`, `[2] ...`) instead of plain-paragraph, with
inline `[ticket:{id}]` tags at the end of each chunk. No
change to chunk selection; formatting only.

## classification
class: eval-gate
tree walk:
  Q1: no (no problem/success/non-goals/cost-sheet/user-
      visible format at the model-output altitude)
  Q2: no (no memory/tool-list/§8/new source)
  Q3: yes — §3 retrieval contract's "formatting" field
      changes, and the before/after rendered envelope
      bytes on the same fixture differ
  Q4: not reached
first match: Q3 → EVAL-GATE

## gate output
mod-108 CI run #8142:
  context_recall: 0.87 → 0.89 (+0.02, ✓ target 0.85)
  context_precision: 0.82 → 0.83 (+0.01, ✓ target 0.80)
  faithfulness: 0.91 → 0.93 (+0.02, ✓ target 0.90)
  sufficiency: 0.86 → 0.87 (+0.01, ✓ target 0.85)
  no mod-111 fixtures firing
PASS

## reviewer decision
approve
Policy v1.0, class eval-gate; all per-metric deltas
positive, no fixture regression. Note in §10: "numbered
chunks are a one-way change — if we ever revert, we need
a fresh eval run."

## findings landed in design-doc §10
- [x] retrieval format now numbered; §3 updated;
      ci-run #8142 archived — resolved 2026-11-30 by ce-X
```

Shape only. Use your actual PR diff and gate output.

## What to read before touching the editor

- Chapter 04 of this module, start to finish. The decision
  tree is the rubric; the gates are the contract.
- Chapter 03 of this module — specifically the "policy
  changes go through the panel" rule.
- Mod-108 ch. 06 — the CI gate's interface. You need to
  know how to read a gate run output per-metric.
- Mod-109 ch. 05 — the red-team CI's interface. Even if
  you synthesise, you need to know what the output looks
  like.
- Your repo's recent PR history. You cannot classify
  without reading diffs; reading diffs is half the
  exercise.

## Acceptance criteria

- **`policy.md` is one page.** If it is two or more, 
  pass aggressively. The one-page constraint is
  deliberate; longer policies get ignored.
- **The four gates are listed verbatim** against the ch. 04
  template, with your team's reviewer names filled in.
- **The decision tree has a specific cost-sheet
  threshold** (not "a threshold"). The default 20% is
  acceptable with justification; any other number has a
  one-sentence rationale.
- **Three PR classifications are submitted**, each with
  a tree walk, a gate output, a reviewer decision, and at
  least one line landed in design-doc §10 (if the PR had
  findings).
- **At least one classification is safe-to-ship, one is
  eval-gate, and one is red-team-or-product-signoff.** If
  the real PRs don't give you this spread, the exercise
  calls for one synthesised PR to cover the gap, explicitly
  labeled.
- **Each gate output is attached**, either as embedded
  text or a link. "The gate passed" without the output is
  insufficient.
- **`writeup.md` has three sections**: what caught, where
  it would miss, update plan. The "where it would miss"
  section is graded for honesty.
- **The policy version is captured in the design-doc §0
  depends_on**, so the two artefacts cross-reference.
- **Synthesised PRs are explicitly labeled.** Lying about
  provenance is a bigger defect than synthesising; be
  explicit.

## Stretch goals

- **Version 1.1.** After the first pass, write the first
  update to the policy based on findings from `writeup.md`.
  Record what changed and why. This is the "policy is a
  living artefact" rhythm.
- **PR template for context changes.** Extract your PR
  file shape into a repo-level PR template
  (`.github/PULL_REQUEST_TEMPLATE/context-change.md`)
  that asks the author to pre-classify their own PR. The
  pre-classification is not binding (the reviewer may
  disagree) but it anchors the conversation.
- **Automated classification bot.** Sketch a CI job that
  inspects the files touched by a PR and auto-labels the
  PR with a candidate classification (via GitHub labels),
  routing to the right reviewer group. This is a
  speculative stretch — the implementation is out of scope,
  but the design is in the exercise.
- **Historical-PR calibration.** Pull 10 merged PRs from
  the last quarter and classify each under the policy.
  How many would have been blocked by the policy but
  weren't? How many that *were* blocked correspond to
  eval-gate failures? The ratio is diagnostic. One
  paragraph in `writeup.md`.
- **Cross-team policy comparison.** If you can access a
  peer team's code-review-for-LLM policy (your own org,
  a public write-up, another curriculum track), compare
  structure. Where does yours diverge? Is the divergence
  justified? Short note.
