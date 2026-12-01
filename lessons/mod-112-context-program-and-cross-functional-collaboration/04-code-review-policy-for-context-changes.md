# The Code-Review Policy for Context Changes

## Motivation — the PR altitude

Chapter 03 installed a review ritual at the design-doc
altitude: a panel, a question set, a resolution log. Chapter
04 installs the ritual at the PR altitude: what *gate* every
envelope-touching pull request clears before it lands on
`main`.

A design-doc review happens quarterly. A code review happens
every day. The design doc sets the intent; the code review
asserts the diff respects it. If the design doc has ten
sections, the code review has ten axes. If the code review
treats every context change the same — "LGTM, merging" — the
design doc might as well not exist.

The policy's job is narrow. Three claims the chapter commits
to:

1. **Every envelope-touching PR has a classification.** Not
   a feeling, a classification: safe-to-ship, eval-gate,
   red-team, or product-sign-off. The classification is
   derived from the diff and the design doc, not
   negotiated in the PR thread.
2. **Each classification routes to a specific gate.** The
   gate names what the reviewer has to check and what the CI
   has to run before merge. A PR classified "eval-gate" that
   does not run the eval gate is a process breach.
3. **The classification is defensible.** When product or
   engineering leadership asks why a change shipped, the
   answer is the classification plus the gate output. Not
   "we discussed it in #context-eng." A class-by-class
   paper trail is the control.

The whole chapter is the four classifications, the gates
each one routes to, and the decision tree that converts a
diff into a class.

## The four classifications

```
┌────────────────┬─────────────────────────────────────┬──────────────┐
│ classification │ triggers                            │ merge gate   │
├────────────────┼─────────────────────────────────────┼──────────────┤
│ safe-to-ship   │ cosmetic, log-only, test-only, or   │ one reviewer │
│                │ CE-authored content under an existing│ + unit tests │
│                │ invariant (e.g. preamble typo fix)   │              │
│                │                                      │              │
│ eval-gate      │ any §2–§7 section change: slot map,  │ safe-to-ship │
│                │ retrieval, memory, tools, caching,   │ + mod-108    │
│                │ eval dataset; or any change that is  │ CI gate      │
│                │ behaviourally observable in the      │ passing      │
│                │ output                               │              │
│                │                                      │              │
│ red-team       │ §4 or §8 changes: memory contract,   │ eval-gate    │
│                │ trust tags, guardrails; or anything  │ + mod-109    │
│                │ that widens the attack surface       │ red-team     │
│                │ (new tool, new scope, new data       │ run + risk   │
│                │ source)                              │ engineer     │
│                │                                      │ sign-off     │
│                │                                      │              │
│ product        │ §1 changes to problem / success /    │ red-team     │
│ sign-off       │ non-goals; §6 cost-sheet changes     │ + product    │
│                │ above a named threshold; any user-   │ owner       │
│                │ facing output format change          │ sign-off     │
└────────────────┴─────────────────────────────────────┴──────────────┘
```

Three readings:

- **Classes are nested.** red-team ⊇ eval-gate ⊇
  safe-to-ship. Product sign-off ⊇ red-team. A red-team PR
  passes the eval gate; a product-sign-off PR passes the
  red-team run. You never *skip down* — a red-team-class
  change does not bypass the eval gate.
- **Classification is defined by the *diff*, not the
  author's intent.** "I'm just moving code around" is not
  safe-to-ship if the move changes the cache-breakpoint
  position (§6). The policy's rule is "what does the diff
  change, viewed against the design doc's sections?"
- **The default class is eval-gate.** A PR with no explicit
  class, or a class the policy cannot defend, defaults to
  eval-gate. The failure mode of "I classified it wrong" is
  "we ran more checks than needed," not "we shipped a
  regression."

## The decision tree

The author or first reviewer walks it top-down. First match
wins.

```
┌──────────────────────────────────────────────────────────────┐
│ Q1. Does the PR change §1 problem / success / non-goals,     │
│     or §6 cost sheet by >X% (X defaults to 20%), or any      │
│     user-visible output format?                              │
│   yes → PRODUCT SIGN-OFF                                     │
│   no  → Q2                                                   │
└────────────────────────────┬─────────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────────┐
│ Q2. Does the PR change §4 memory contract (promotion,        │
│     eviction, retention, scoping, PII, writeback), §5 tool   │
│     catalog's tool list (adding/removing a tool), §8         │
│     security review (trust tags, guardrails, threat model),  │
│     or add a new external data source anywhere?              │
│   yes → RED-TEAM                                             │
│   no  → Q3                                                   │
└────────────────────────────┬─────────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────────┐
│ Q3. Does the PR change §2 slot map (rows, cells, ownership), │
│     §3 retrieval contract, §4 memory prose, §5 tool          │
│     description / result formatting, §6 cache breakpoints,   │
│     §7 eval dataset or metric targets, §9 decomposition, or  │
│     any assembler / renderer / retriever / memory-write code │
│     observable in the model's output?                        │
│   yes → EVAL-GATE                                            │
│   no  → Q4                                                   │
└────────────────────────────┬─────────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────────┐
│ Q4. Is the change (a) a typo / log line / comment / test     │
│     fixture / dev-tool only, or (b) an invariant-preserving  │
│     rewrite under an already-approved slot?                  │
│   yes → SAFE-TO-SHIP                                         │
│   no  → EVAL-GATE (default)                                  │
└──────────────────────────────────────────────────────────────┘
```

Three notes on the questions:

- **Q1's "cost-sheet threshold" is the product-signoff
  surface mod-106 named.** The default 20 % is the mod-106
  ch. 04 vocabulary; a team may pin a different threshold
  in their own policy file, but the threshold must be
  *named* in a single location, not re-argued per PR.
- **Q2's "new external data source" is load-bearing.** A PR
  that adds a new retrieval corpus, a new tool-backing API,
  a new memory store, or a new user-content stream is
  red-team class even if the slot map "doesn't change" —
  because the attack surface changes. Mod-109 ch. 03's
  indirect-prompt-injection threat model is the reasoning.
- **Q3 names "any assembler / renderer / retriever code
  observable in the model's output."** The bright-line test:
  if you took the before-and-after bytes of the rendered
  envelope on the same fixture and they differed, the
  change is behavioural, which is eval-gate. If the bytes
  are identical, the change is safe-to-ship.

## What each gate checks

The four gates, in nesting order.

### Safe-to-ship

- One context-engineer reviewer approves.
- Unit tests pass (assembler shape, schema validation).
- No invariant in §2 is violated.
- The reviewer confirms Q4 was answered correctly.

That is the full gate. No eval run, no red-team, no product
sign-off.

Two anti-patterns the gate catches:

- **A "typo fix" that changes behaviour.** "I removed a
  comma from the preamble" can be a behaviour change
  (tokenisation boundary, sentence parse). If the reviewer
  cannot assert the fixture-rendered bytes are stable,
  bump to eval-gate.
- **"Invariant-preserving" rewrites that aren't.** A
  refactor claims to preserve the slot map but actually
  reorders two slots, which bumps the cache breakpoint,
  which changes the cost sheet. If in doubt, bump.

### Eval-gate

- The safe-to-ship gate, plus:
- The mod-108 CI gate runs against the dataset named in
  §7 and passes against the per-metric targets.
- If the change is retrieval-side, context-precision /
  recall deltas are specifically called out in the PR body;
  the eval engineer (or their delegate) comments on the
  delta.
- If the mod-108 gate is non-blocking per §7, a human
  context engineer reviews the delta explicitly; "the gate
  ran" is not sufficient when the gate cannot block.
- Any new regression fixture from mod-111 that fires on
  this PR is a block until resolved. The fixture is the
  record of a prior regression; re-opening it is a direct
  signal.

The gate's defensibility: when a reviewer asks "why did this
ship?," the answer is "it cleared the mod-108 gate; here is
the gate run id and the per-metric delta." Not "it felt
fine."

### Red-team

- The eval-gate, plus:
- The mod-109 ch. 05 red-team run (AgentDojo / InjecAgent
  as applicable) runs against the diff and the ASR per
  category does not exceed the pinned threshold.
- The `ai-risk-engineer` (or delegated peer on the panel)
  signs off on the memory / security section change.
- If the change adds a new external data source, the
  provenance tag format is committed (mod-109 ch. 07) and
  the retention window is named.
- If the change widens the tool catalog, the new tool's
  least-privilege posture (mod-109 ch. 04) is explicit in
  the PR body.

Two notes on scope:

- **The red-team run is not run by the context engineer.**
  It is run by the `ai-risk-engineer` or by a CI job the
  risk engineer maintains. The context engineer cannot
  self-certify the red-team gate; the policy exists to
  enforce that separation.
- **A new-tool PR that passes eval-gate but has no
  red-team sign-off is a block, even if the eval-gate
  CI is green.** A tool that does not change observable
  output under the current eval dataset may still change
  the attack surface. The classification is driven by the
  attack surface, not by the observed eval delta.

### Product sign-off

- The red-team gate, plus:
- The product owner (or delegated PM / engineering
  manager) signs off on the user-visible change.
- The cost-sheet delta is named explicitly in the PR body
  with before / after per-call rows (mod-106 ch. 04 shape).
- If the change updates §1 success criterion, the
  mod-108 dataset target is updated *in the same PR* so
  the eval gate's targets match the shipped intent.
- If the change updates §1 non-goals, the removed
  non-goal is logged in the design doc's §10 as
  resolved-explicitly-by-product.

The scope of product sign-off is narrow: user-visible
behaviour, user-perceived quality, user-perceived cost or
latency, user-expected non-capabilities. The context
engineer does not route every change here; most behavioural
changes clear at eval-gate. Product sign-off is for the
changes a user would notice if asked "did the system change
yesterday?"

## Defending the policy in practice

Five pushbacks the policy will receive and the rebuttal each
deserves.

### "This is bureaucratic, we ship fast"

Reframe: the policy is the *minimum* that keeps a team of
three or more context engineers from stepping on each other.
At one engineer the policy is overkill (and the module says
so — chapter 01, lone-IC note). Past three, the policy is
the thing that lets anyone ship *without* a 30-minute
hallway conversation per PR. The classification is a
written contract on what can land fast.

Evidence line to carry: a PR that cleared safe-to-ship
merges in <1 day; a PR that cleared eval-gate merges in
<2 days once the gate runs; a PR that cleared red-team
takes as long as the red-team run (hours, not weeks). The
policy routes velocity; it does not throttle it.

### "Red-team is overkill for this new tool"

Reframe: the attack surface of a tool is not visible from
the tool's happy-path tests. A new tool is a new source of
tool-result content that lands in the envelope on later
calls; mod-109 ch. 03's indirect-injection threat model
covers it. If the risk engineer concurs that the tool is
low-attack-surface, they can delegate the red-team gate to a
lighter run (a specific category subset); that delegation is
in writing in the design doc's §8.

### "The eval gate is noisy, it blocks real work"

Reframe: a noisy eval gate is a mod-108 ch. 02 problem (too
few rows, judge uncalibrated, metrics mis-targeted). The
answer is to fix the gate, not to bypass it. If the gate is
noisy enough that ignoring it is the sensible response, it
is not providing signal and should be demoted to non-blocking
(§7) with a plan to re-calibrate. The policy does not
accept "I ignored the gate" as a merge path.

### "Product owner is unavailable"

Reframe: product-sign-off-class changes are rare (user-
visible, cost-sheet-moving, success-criterion-changing).
If a product owner is unavailable for the three or four of
these a quarter, the delegation chain is in the design doc's
§0 header. "Unavailable" is not a merge path; delegation is.

### "The classification tree is wrong for this PR"

Reframe: the policy is versioned. If a diff is a legitimate
new class the tree does not cover, update the tree in a
separate PR that goes through the design-review panel
(ch. 03). The policy is itself a design-doc-shaped artefact.
What the policy does not accept is one-off reclassification
per PR; one-offs destroy defensibility.

## The policy file — where it lives

The policy is a single markdown file, versioned in the repo
alongside the design doc(s) it governs. Suggested path:

```
docs/
  context-engineering/
    policy.md                   # this policy, pinned to a version
    design-docs/
      <feature-A>/
        design.md               # the §0..§10 doc from ch. 02
        reviews/                # the resolution log, ch. 03
      <feature-B>/
        design.md
        reviews/
```

Three rules:

- **The policy lives in the product repo, not in a team
  wiki.** A policy in a wiki is reviewed by nobody; a
  policy in the repo is grep-able, PR-reviewable, and
  diff-able.
- **The policy version is on every PR.** The PR template
  asks "policy version this PR was classified against";
  the answer links to the policy's commit sha. Future
  auditing reads the policy at the state it was at ship
  time, not the state it is at today.
- **Policy changes require the design-review panel.**
  Chapter 03's ritual applies to the policy itself; a PR
  that reclassifies "any slot change" from eval-gate to
  safe-to-ship is a policy change that needs the five
  reviewers' sign-off.

## Three code-review anti-patterns the policy names

Each one is a specific finding the policy enables a reviewer
to cite without re-arguing:

1. **"Opportunistic refactor rides along."** A PR
   classified safe-to-ship (log cleanup) also quietly
   reorders the slot map. The log cleanup is safe-to-ship;
   the slot reorder is eval-gate. Split the PR; re-classify
   each half. The policy's one-class-per-PR rule exists so
   the gate output matches the diff.
2. **"Eval gate skipped because 'tests passed'."** Unit
   tests assert the assembler's shape; they do not assert
   the model's output. An eval-gate-class PR with no mod-108
   gate run is a process breach regardless of the unit-test
   outcome. Record the breach in the next incident
   post-mortem if it causes a regression (ch. 06).
3. **"Config change does not count."** A YAML change that
   updates top-k, swaps the retrieval index pin, or bumps a
   model version is a §3 or §6 or §0-depends_on change.
   Config changes are classified by effect, not by file
   extension.

## When the policy fails gracefully (and when it doesn't)

Named explicitly so the chapter 06 post-mortem has
vocabulary:

- **Graceful failure: a PR cleared the policy at class X,
  shipped, and caused a regression in a class-X-expected
  surface (e.g. an eval-gate-class PR regressed context
  recall).** The gate's threshold was wrong, or the dataset
  was insufficient. The fix lands in §7 (dataset / target)
  and the mod-111 back-feed converts the regression into a
  fixture. The policy was not the failure; the fixture is
  the policy learning.
- **Ungraceful failure: a PR was mis-classified (claimed
  safe-to-ship, should have been eval-gate), shipped
  without the gate, and caused a regression.** The policy
  was the failure. The post-mortem points at (a) the
  classification call, (b) the reviewer who approved it,
  (c) the decision-tree branch that did not catch it. The
  fix is to the policy, not to a specific PR.

The distinction is the one chapter 06 extends. For mod-112,
the useful note is: the policy's value is not that it never
fails; it is that failures are *diagnosable* — the class is
on record, the gate output is on record, the design doc is
on record, so the post-mortem has something to point at.

## Summary

- Every envelope-touching PR has one of four classifications:
  safe-to-ship, eval-gate, red-team, or product sign-off.
  Classes are nested; red-team ⊇ eval-gate ⊇ safe-to-ship,
  product ⊇ red-team. Default is eval-gate.
- The decision tree converts diff + design-doc section into
  a class in four questions: user-visible / cost-shifting
  → product; memory / security / new-source → red-team;
  §2–§7 behavioural → eval-gate; typo-or-invariant-
  preserving → safe-to-ship.
- Each gate specifies what CI runs and who signs off.
  Safe-to-ship: one CE + unit tests. Eval-gate: the
  mod-108 CI gate + per-metric review. Red-team: AgentDojo /
  InjecAgent + `ai-risk-engineer` sign-off. Product sign-
  off: cost-sheet delta + product owner sign-off.
- The policy lives in the product repo, versioned, PR-
  reviewable; the policy version is cited on every PR; the
  policy is itself subject to the chapter-03 panel.
- Five pushback patterns the policy survives with explicit
  rebuttals: "bureaucratic," "overkill for new tool,"
  "eval gate is noisy," "product owner unavailable,"
  "tree is wrong." Each has an in-policy fix.
- Three anti-patterns the policy catches: opportunistic
  refactor riding along, eval gate skipped because unit
  tests passed, config change "not counting." Each is a
  reviewer-citable finding.
- The policy fails gracefully (threshold was wrong → fixture
  back-feed) or ungracefully (mis-classified → policy fix).
  Either way, failures are diagnosable because the
  classification, gate output, and design doc are on
  record.

Chapter 05 picks up the context-vs-fine-tune decision — the
one PR-shape the code-review policy routes *out* of context
engineering entirely, into the `fine-tuning-engineer` peer.
