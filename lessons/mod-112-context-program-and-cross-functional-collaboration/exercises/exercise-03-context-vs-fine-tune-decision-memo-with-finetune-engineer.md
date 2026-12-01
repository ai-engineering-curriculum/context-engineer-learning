# exercise-03: Context-vs-Fine-Tune Decision Memo

**Estimated effort:** 2 hours

## Objective

Produce **deliverable 3** of mod-112: one context-vs-fine-
tune decision memo in the chapter-05 eight-section shape,
co-signed by a `fine-tuning-engineer` peer (real or
simulated), with all four pieces of the escalation evidence
bar filled from concrete numbers in the ex. 01 feature's
current eval + cost sheet.

The memo is the artefact that keeps the context-vs-fine-
tune collaboration from being a hallway conversation. Even
when the memo recommends "keep context" (which is often the
right answer), the structured artefact is what makes the
decision *reviewable* six months later — when the same gap
either recurs (confirming the memo was right) or widens
(signalling a re-draft).

## Prerequisites

- Chapter [`05-context-vs-fine-tune-collaboration.md`](../05-context-vs-fine-tune-collaboration.md)
  read start to finish.
- Mod-107 ch. 05 (many-shot ICL as budget trade-off)
  familiar — the ch. 05 memo relies on the four-quadrant
  framework mod-107 installs.
- Exercise 01 complete. The memo reads the ex. 01 design
  doc's §1 problem, §6 cost sheet, and §7 eval plan;
  without those the memo has no evidence basis.
- A `fine-tuning-engineer` peer to co-sign. If no real peer
  is available:
  - Option A: ask an actual FT engineer from a different
    team or adjacent org for a one-hour review.
  - Option B: self-simulate by reading the peer track
    [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning)
    at the altitude required and marking the memo as
    simulated.
  <!-- needs-research: verify the current URL of the
  `fine-tuning-engineer-learning` track. -->
- Access to credible fine-tune cost estimates for the
  model(s) the feature runs on. Anthropic, OpenAI, and
  Google each publish fine-tuning / adapter pricing; cite
  the capture date because pricing drifts. Mocked numbers
  are acceptable *labeled as mocked*.

## What to produce

```
notes/mod-112/
  ctx-vs-ft-memo/
    memo.md                        # the eight-section memo, ch. 05 shape
    cost-sheet.md                  # current context-side costs, baseline
    ft-estimate.md                 # fine-tune cost + maintenance estimate,
                                   # with pins and citations
    simulated-cosign.md            # ONLY if the co-sign is simulated
```

### `memo.md` — eight-section shape

Exactly ch. 05's template, filled with real numbers:

```
# <feature> — context-vs-fine-tune decision memo

## §0 Header
- feature: <name>
- author: <context engineer>
- co-signer: <fine-tuning-engineer> (real or simulated)
- capture_date: YYYY-MM-DD
- version: v<N>
- status: in-review | approved | expired
- expires: capture_date + 6 months

## §1 The gap
quadrant: A | B | C | D
one-paragraph description of the gap, with the specific
mod-108 metric(s) that are below target and by how much.

## §2 Context-side baseline
- what currently ships (preamble, retrieval, memory, tools)
  at the abstraction level ex-01's §2–§5 holds
- current cost sheet (reference §6 of the design doc)
- current eval numbers per metric (from §7)
- the specific *ceiling evidence* — the mod-108 attribution
  that shows the context-side interventions you've tried
  have a ceiling at the current level

## §3 Reserve
list the context-side interventions you have NOT tried,
and for each a one-line reason (why not, or why you
expect it to be insufficient)

## §4 Fine-tune hypothesis
- which gap the fine-tune is intended to close
- what the training data would look like (corpus,
  curation, labelling)
- what the evaluation would be (new mod-108 slice?)
- what the production cost looks like (token delta,
  latency delta, $ delta)

## §5 Economic comparison
side-by-side table:

| metric | current context | best-case context | best-case fine-tune |
|--------|-----------------|-------------------|---------------------|
| input tokens / call | ... | ... | ... |
| $ / call | ... | ... | ... |
| p50 latency / call | ... | ... | ... |
| quality metric 1 | ... | ... | ... |
| quality metric 2 | ... | ... | ... |

## §6 Maintenance comparison
- context: who owns, cadence of change, drift monitoring
- fine-tune: who owns, data-curation cadence, retraining
  cadence, model-base-update story, additional eval slices

## §7 Recommendation
one of:
  (a) keep context — with the specific next-step intervention
  (b) escalate to fine-tune — with a named FT-engineer
      owner and start date
  (c) hybrid — with a specific split between context
      (which slot) and fine-tune (which capability)

## §8 Open questions
items the FT engineer needs from the CE, or vice versa,
with owners and dates
```

### `cost-sheet.md` — one-page current baseline

Pulled from ex-01 §6, plus any uncaptured operational cost:

```
# current cost sheet — <feature>
capture_date: YYYY-MM-DD
sample volume: <N calls over <period>>

| row                     | value              | source     |
|-------------------------|--------------------|------------|
| input tokens / call p50 | <N>                | ex-01 §6   |
| cache-write / session   | <N>                | ex-01 §6   |
| cache-read / call       | <N>                | ex-01 §6   |
| completion / call p50   | <N>                | ex-01 §6   |
| $ / call warm           | $<N>               | ex-01 §6   |
| $ / call cold           | $<N>               | ex-01 §6   |
| p50 latency             | <N> ms             | ex-01 §6   |
| p95 latency             | <N> ms             | prod mon   |
| calls / day             | <N>                | prod mon   |
| $ / day (approx)        | $<N>               | derived    |
```

### `ft-estimate.md` — fine-tune cost estimate

One page. The one artefact in this exercise that the
`fine-tuning-engineer` either writes directly or reviews
closely.

```
# fine-tune estimate — <feature>
capture_date: YYYY-MM-DD
provider + offering pin:
  provider: <anthropic | openai | google | self-host>
  offering: <specific product name>
  pricing-doc pin: <URL + capture date>

## scope
- base model: <id with dated suffix>
- tuning type: <LoRA | full fine-tune | instruction-tune>
- training data size: <N rows>
- training data source: <where it comes from, how it's
  curated>

## one-time costs
- data curation: <N engineer-hours>
- training run: $<N> (based on <provider pricing>, <date>)
- eval slice construction: <N engineer-hours>

## recurring costs
- inference pricing delta: $<X> vs base per 1k input
  tokens (if any); $<Y> vs base per 1k output tokens
- retraining cadence: <quarterly | yearly | on-base-bump>
- retraining cost per cycle: $<N>
- additional eval cadence: <per PR | per release>

## projected per-call economics
- input tokens / call projection: <N> (vs. current <M>)
- $ / call projection: $<N>
- p50 latency projection: <N> ms

## assumptions, labeled
<any assumption whose value we don't actually know —
labeled as "mocked" or "estimated" with the basis>
```

<!-- needs-research: verify the fine-tune offerings and
pricing structure for each major provider (Anthropic
fine-tuning / custom models, OpenAI fine-tuning, Google
Vertex tuning) at your capture date — the offerings drift
quarter to quarter. -->

### `simulated-cosign.md` — honesty when co-sign is simulated

Only if the co-signer is simulated. Three paragraphs:

1. **How the co-signer role was simulated.** Which sources
   were used (`fine-tuning-engineer-learning` modules,
   provider docs, personal experience, generative-AI
   assistance). What the simulation's altitude maps onto
   (a specific module, a specific chapter).
2. **What the simulation might get wrong.** One honest
   paragraph on the blind spots — fine-tune cost
   estimation is an area where the FT engineer has more
   current information than a context-engineer
   simulation.
3. **The real co-sign the memo needs before being
   actioned.** If this memo were to be acted on (not just
   written as an exercise), the real FT engineer sign-off
   is a prerequisite; name who that would be in the real
   setting.

## Steps

1. **Identify the gap.** Read ex-01 §7's eval numbers
   against §1's success criterion. Where is the current
   feature below target? That is the gap. If the feature
   is at-or-above target on every metric, the exercise
   asks you to *forecast* a gap (e.g., "our brand-voice
   metric is at 0.80; the product team wants 0.92 by Q2").
2. **Classify the quadrant.** A (knowledge), B (style /
   format), C (reasoning), D (safety). Record the
   classification in §1 with one sentence of reasoning.
3. **Catalogue the reserve.** What context-side
   interventions have you NOT tried? Longer preamble,
   more few-shots, better retrieval, tighter schema,
   chain-of-thought scaffold, structured output, LLM-
   as-reranker, multi-step decomposition. For each, a
   one-line reason it's either untried or expected to
   be insufficient.
4. **Pull the current cost sheet.** Copy ex-01 §6 into
   `cost-sheet.md`; add production monitor data if
   available.
5. **Draft the fine-tune hypothesis.** This is the half
   of the memo the FT engineer owns. If working alone,
   draft a credible hypothesis using the provider's
   current offering docs (pinned by URL + date) and mark
   assumptions clearly.
6. **Fill the economic comparison table.** Current
   context, best-case context (after exercising the §3
   reserve), best-case fine-tune. Numbers, not adjectives.
7. **Fill the maintenance comparison.** Both columns.
   Maintenance is where the recommendation often lives;
   a cheaper fine-tune with an unowned retraining cadence
   is more expensive than a slightly-more-expensive
   context solution with a named CE owner.
8. **Write the recommendation.** One of three; name the
   next step and owner.
9. **Populate §8 open questions.** At least two: one
   thing the FT engineer needs from the CE, one thing the
   CE needs from the FT engineer.
10. **Co-sign.** Real peer: send the memo, ask for a
    one-hour review, record their signature and comments.
    Simulated: fill `simulated-cosign.md` honestly.
11. **Update the ex-01 design doc.** Add an entry in §10:
    "ctx-vs-FT memo v1.0 landed, recommendation:
    <X>. Owner for follow-up: <name>, next action due:
    <date>."

## A reference scaffold

Not a solution; a shape reminder. The specific numbers,
quadrant, and recommendation are illustrative only.

```markdown
# support-triage-agent — context-vs-fine-tune memo v1.0

## §0 Header
- feature: support-triage-agent
- author: ce-X
- co-signer: ft-Y (simulated — see simulated-cosign.md)
- capture_date: 2026-12-01
- version: v1.0
- status: in-review
- expires: 2027-06-01

## §1 Gap
Quadrant B — style / format gap. The model closes 86% of
sessions with a concrete next-step action (mod-108
"next-step-presence" judge), target is 95%. The gap
affects product-team's "resolution clarity" metric and is
visible to users. Context-side faithfulness, recall, and
precision are at target; the gap is specifically one
sub-rubric of faithfulness.

## §2 Context-side baseline
Current envelope: 420-token preamble, 6 few-shots (~180
tokens each), structured output schema with a required
`next_step` field. Attribution analysis (mod-108 ch. 05)
shows the few-shots pin the schema shape reliably
(99.4% of responses have the field) but the field is
sometimes a vague recommendation ("look into the
billing issue") rather than a concrete next step ("open
refund case REF-####, offer $10 credit, log callback for
business day T+2").

Cost sheet (from ex-01 §6):
- $ / call warm: $0.008
- p50 latency: 720 ms
- 1500 tokens cached + 1080 few-shot = 2580 input tokens

Ceiling evidence: added 4 more few-shots (10 total,
+720 tokens), next-step-concreteness metric moved from
0.83 to 0.86. Diminishing returns.

## §3 Reserve
- Longer preamble: tried, added 180 tokens of voice
  guidance, no delta.
- LLM-as-judge in-loop self-check: tried as a reflection
  step (mod-110 ch. 03), lifted metric to 0.89 but added
  ~400 ms p50 and doubled $/call. Rejected on cost.
- More few-shots at 20: marginal improvement, projected
  ceiling ~0.91. Still below target.
- Tighter schema: tried an enum-per-next-step field; 
  broke recall because the enum doesn't cover edge cases.

## §4 Fine-tune hypothesis
A supervised fine-tune (LoRA adapter, if the base
provider supports it on this model) on ~2000 before/after
pairs where "after" is a concretised next-step sentence
constructed from the actual resolution action taken in
historical tickets. Hypothesis: the adapter bakes the
"concretise the next step" behaviour into weights,
removing the need for most of the few-shots.
<!-- needs-research: confirm LoRA availability on the
base model we use at capture date. -->

## §5 Economic comparison
| metric | current context | best context | fine-tune |
|--------|-----------------|--------------|-----------|
| input tokens / call | 2580 | ~3300 (20 shots) | ~1340 |
| $ / call warm | $0.008 | $0.011 | $0.005 (est.) |
| p50 latency | 720 ms | ~760 ms | ~740 ms (est.) |
| next-step-concreteness | 0.86 | ~0.91 | 0.95 (target) |
| context_recall (non-regression) | 0.87 | 0.87 | risk: unknown |

## §6 Maintenance comparison
- Context: owned by ce-X. Preamble/few-shots change via
  ch. 03 panel; cost of change ~1 day per revision.
- Fine-tune: owned by ft-Y. Data curation cost ~5 days
  up front, re-train quarterly (~1 day + $150/run);
  model-base-bump requires re-training (~3 days). An
  additional mod-108 slice — "on-target next-step without
  off-target brand-voice regression" — maintained by
  ee-A (ai-eval-engineer).

## §7 Recommendation
Hybrid. Context retains the brand-voice floor (preamble
tightened to 220 tokens, 2 few-shots pinned for format
only). Fine-tune (LoRA adapter) carries the next-step-
concreteness behaviour. Owner: ft-Y, start: 2026-12-15
(pending base-model confirmation). CE owns the preamble
shrink + the eval slice extension.

## §8 Open questions
- [ ] confirm LoRA availability on current base model at
      production; owner: ft-Y, due: 2026-12-08
- [ ] new mod-108 slice "voice-floor-check" dataset —
      300 adversarial rows; owner: ee-A + ce-X,
      due: 2026-12-20
```

Do not submit this verbatim. The numbers are illustrative.

## What to read before touching the editor

- Chapter 05 of this module.
- Mod-107 ch. 05 (many-shot ICL as budget trade-off) — the
  quadrant framework lives here.
- Mod-108 ch. 05 attribution — the ceiling-evidence posture
  in §2 depends on attribution being readable.
- Ex-01's §6 cost sheet and §7 eval plan — your memo reads
  against them.
- Current provider fine-tuning offering docs — for the
  fine-tune cost estimate:
  - Anthropic — fine-tuning / custom models
    documentation (if available for your model tier).
  - OpenAI — fine-tuning API docs.
  - Google — Vertex AI model tuning docs.
  <!-- needs-research: the offerings change; verify at
  capture date. Resources.md pins specific URLs. -->
- `fine-tuning-engineer-learning` track if simulating.

## Acceptance criteria

- **All eight sections of the ch. 05 template are
  present** in `memo.md`. "n/a" is acceptable only for
  the specific case called out in ch. 05 (e.g.,
  "recommendation is 'keep context'; §4 fine-tune
  hypothesis exists but is kept minimal").
- **§1 names a quadrant and cites a mod-108 metric.**
  "The model is bad at X" without a quadrant classification
  and a mod-108 metric reference is a hard fail.
- **§2 has specific ceiling evidence**, not a gesture.
  "We tried few-shots" is a gesture; "we extended from 6
  to 10 few-shots and the metric moved from 0.83 to 0.86"
  is evidence.
- **§5 economic comparison table has three columns with
  numbers**, not adjectives. Any cell whose value you
  don't know is labeled "estimated" or "unknown" — not
  left blank.
- **§6 maintenance comparison names owners for each
  artefact.** "TBD" is not a valid owner; a named person
  (or role at minimum, labeled as such) is.
- **§7 recommendation is one of three specific
  outcomes** (keep / escalate / hybrid), with a named
  owner and date for the next step. "Let's discuss
  further" is not a recommendation.
- **§8 open questions has at least two items**, one in
  each direction (CE → FT, FT → CE). Both have owners and
  dates.
- **A co-signer is named.** Real peer: their name +
  date. Simulated: `simulated-cosign.md` is present,
  honest, and names the specific simulated stance.
- **The memo's version and status appear in ex-01's §10.**
  Cross-reference the two artefacts.
- **Provider pricing and offering pins have capture
  dates** in `ft-estimate.md`. Unpinned pricing is a hard
  fail — the memo expires too quickly without them.

## Stretch goals

- **Second memo on a different quadrant.** The first memo
  classifies the gap (say) in quadrant B. Pick a different
  feature or hypothetical gap in quadrant A or C and
  draft a second memo. The practice is in recognising
  different quadrants' evidence demands.
- **Real FT-engineer review.** Even if the exercise's
  co-sign was simulated, reach out to an actual FT
  engineer (your org, your network, an adjacent
  curriculum track) for a 30-minute review. Record the
  delta between what the simulation got right and what
  the real engineer caught.
- **Longitudinal revisit.** Six months after the memo's
  capture_date, revisit the recommendation. Did it age
  well? Update `status: expired` and draft a v1.1 note
  on what changed. This is the module's "the memo ages"
  rule in practice.
- **Post-mortem chain.** If an incident on the same gap
  lands (ex-04), update §8 with an incident-id pointer.
  If three incidents on the same gap land, ex-04's
  chapter-05-re-open rule kicks in; capture it here.
- **Sensitivity analysis.** In §5, add a sensitivity row:
  "if provider pricing shifts by ±30%, which column wins?"
  The answer sometimes flips the recommendation, which
  is diagnostic for whether the memo is robust.
