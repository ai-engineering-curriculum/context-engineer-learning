# The Incident Post-Mortem — Context Slice

## Motivation — post-mortem is where the policy proves itself

Chapters 02–05 install artefacts: a design doc, a review
panel, a code-review policy, a collaboration memo. Each is an
up-front investment on the bet that the team ships fewer
regressions over time. The *post-mortem* is where that bet
pays off or does not.

Two framings for the chapter's posture:

- **A post-mortem is a template, not a story.** Narrative
  post-mortems — "and then the on-call noticed," "and then
  we rolled back" — are useful as reading but they do not
  land in an invariant. The chapter installs a template:
  three fields the context engineer must land in every
  post-mortem touching the envelope. The three fields are
  what *makes the post-mortem a record* rather than a
  retelling.
- **The context engineer does not run the post-mortem.**
  Incident command, timeline reconstruction, user-impact
  assessment, SLA accounting — those are an SRE / on-call /
  product-manager posture. The context engineer owns one
  slice: the envelope. The chapter's job is to pin that
  slice tightly so the context engineer's contribution to a
  post-mortem is *always the same three fields*, not an
  improvised narrative.

The three fields are: (1) which envelope field caused the
regression, (2) what regression fixture is now in the eval
suite, (3) what control change is proposed. The rest of
this chapter walks each one in turn.

## The three-field writeup

```
┌────────────────────────────────────────────────────────────┐
│ INCIDENT POST-MORTEM — CONTEXT SLICE                       │
│                                                            │
│ Incident id:     <linked ticket / PagerDuty / Jira>        │
│ Date:            YYYY-MM-DD (incident start)               │
│ Design doc:      <path>/<feature>/design.md v<N>           │
│ Author:          <context engineer>                        │
│ Co-signers:      <ai-eval-engineer>, <ai-risk-engineer>    │
│                                                            │
│ ───────────────────────────────────────────────────────    │
│                                                            │
│ Field 1. WHICH ENVELOPE FIELD                              │
│   named slot (§2 of design doc), named item id, named      │
│   version. Supporting evidence: mod-111 good-trace id,     │
│   mod-111 bad-trace id, envelope diff pointer.             │
│                                                            │
│ Field 2. WHICH REGRESSION FIXTURE                          │
│   the new row in mod-108's eval_rows.jsonl, with           │
│   mod-111 lineage metadata (ch. 06 of mod-111); CI gate    │
│   output showing the fixture passes on the good envelope   │
│   and fails on the bad envelope.                           │
│                                                            │
│ Field 3. WHICH CONTROL CHANGE                              │
│   the proposed diff to the design doc (§2–§9), the         │
│   code-review policy (if the classification tree needs     │
│   tightening), or the chapter-07 governance crosswalk      │
│   (if a control-level anchor moved). Each is a specific    │
│   PR, not a plan.                                          │
└────────────────────────────────────────────────────────────┘
```

Three rules that follow:

- **All three fields are mandatory.** A missing field is a
  defect in the post-mortem, not a defect in the incident.
  "We don't know which field caused it" is answered by
  running mod-111 ch. 05's envelope-diff workflow before the
  post-mortem is written, not by leaving the field blank.
- **"Which field" names the slot, the item, and the
  version.** Not "the prompt changed." The format is
  `§<N>.<slot>.<item_id>@<version>` — e.g.,
  `§2.retrieval.doc_427@v3` or `§2.tool_def.refund@v2`. If
  the slot naming is ambiguous, the design doc's slot map
  is insufficient and that is the first control change
  (field 3).
- **Field 2's fixture is in the dataset, not in a
  spreadsheet.** The mod-111 ch. 06 pipeline is the
  authoritative path: the regression lands in
  `eval_rows.jsonl` with lineage metadata. A post-mortem
  that leaves the fixture as a line in a spreadsheet is a
  post-mortem whose regression will recur.

## Field 1 — which envelope field

This is where the mod-108 → mod-111 investment pays off. The
diff between a known-good and a known-bad envelope is a
mechanical operation (mod-111 ch. 05); the context engineer
does not reason about it, they run it and read the result.

Four steps the chapter commits to:

1. **Resolve a good trace and a bad trace by id.** The good
   trace is a pinned pre-incident call known to behave; the
   bad trace is a pinned in-incident call that produced the
   regression. If either does not resolve, the trace store
   is not meeting the mod-111 replayability bar; that is
   the first control change (field 3).
2. **Run the envelope-diff workflow.** Mod-111 ch. 05.
   Field-by-field over the slot map. Isolate the smallest
   field-set that changed; name it in
   `§<N>.<slot>.<item_id>@<version>` form.
3. **Minimal-pair replay.** Confirm the named field by
   re-running the model with *only that field* reverted to
   the good version while everything else stays at the bad
   version. If the output recovers, the field is the mover;
   if it does not, the diff was incomplete and the step
   repeats.
4. **Write the one-paragraph narrative.** This is the only
   prose in the post-mortem. One short paragraph: which
   field, when it changed, what in the design doc
   authorised the change (which PR, which design-doc
   version, which chapter-04 classification), what the
   behavioural delta was.

Three anti-patterns the chapter names:

- **The narrative-only post-mortem.** The writeup tells the
  story of the incident but never lands a
  `§<N>.<slot>.<item_id>@<version>`. The next regression in
  the same slot will not be preventable because the record
  does not say which slot moved. The control is: insist on
  the field-identifier form before accepting the writeup.
- **The "it was the model" post-mortem.** The field 1 is
  "the model drifted." Sometimes true; usually a cop-out.
  Mod-111 ch. 05 teaches the diff between a model-side
  change and a context-side change; the post-mortem has to
  distinguish. If genuinely model-side, the control change
  (field 3) is to pin the model version in the design doc
  and to add a model-version-change alert to the CI gate.
- **The multi-field diffuse post-mortem.** Field 1 lists
  four slots that changed; none is confirmed by
  minimal-pair replay. The diffuse writeup cannot drive a
  fixture (field 2 needs a single pinned regression) and
  cannot drive a control change (field 3 needs a target).
  The control: run the minimal-pair replay until the field
  reduces to one; if genuinely multi-field, land one
  post-mortem per field with cross-references.

## Field 2 — the regression fixture

The mod-111 ch. 06 back-feed is the authoritative pipeline
and chapter 06 of this module does not re-explain it; it
*requires* it.

The post-mortem's field 2 is a reference, not a narrative:

```
Fixture:
  - row id:            eval_rows.jsonl:<N>
  - source_trace_id:   <bad-trace-id>
  - baseline_trace_id: <good-trace-id>
  - pinpointed_field:  <matches field 1 of this post-mortem>
  - CI baseline:       ci-runs/<run-id-A>  (new row passes)
  - CI regression:     ci-runs/<run-id-B>  (reintroduction fails)
  - owner:             <ai-eval-engineer>
  - landed in PR:      <PR-url>
```

Three rules:

- **Fixture lands *before* the post-mortem is accepted.**
  Not after. A post-mortem that says "we will land a
  fixture" has not closed the regression; it has filed a
  wish. The sequence is: incident → mod-111 replay
  (field 1) → mod-111 fixture back-feed (field 2) →
  post-mortem writeup.
- **The fixture's `pinpointed_field` must equal field 1.**
  If they disagree, one of them is wrong; investigate
  before accepting either.
- **The fixture is co-signed by `ai-eval-engineer`.** The
  context engineer *produces* the fixture; the eval
  engineer *owns* the eval suite. The co-sign is on the
  mod-111 ex. 04 PR; the post-mortem references the PR.

A post-mortem without field 2 is a post-mortem whose
regression is not permanently caught. That is the single
most-common slip and the single most-important control to
defend. When product or leadership complains about
post-mortem overhead, the sentence to carry is: "we are not
spending post-mortem time on narrative; we are spending it on
the fixture that prevents the same bug twice." The fixture
is the mod-112 control; the narrative is the communication.

## Field 3 — the control change

The post-mortem names *one or more* control changes. "Control"
is used in its security / audit sense: the structural change
that makes the next instance of this incident less likely.
Four control surfaces field 3 lands against; each is a
specific artefact already owned by this module.

1. **Design-doc change.** A §2–§9 edit to the design doc the
   feature runs against. The edit is a diff against a
   specific version; the chapter-03 micro-review re-signs
   only the affected section.
2. **Code-review policy change.** The chapter-04
   classification tree needs a branch tightened. Example: a
   PR was mis-classified safe-to-ship when it should have
   been eval-gate; the tree gets a new case; the policy's
   version bumps.
3. **Governance crosswalk change.** The chapter-07
   crosswalk has an anchor that was misaligned or missing;
   the control-library entry adjusts. This is the
   `ai-risk-engineer` / `senior-ai-governance-architect`
   routing; the post-mortem opens the ticket but does not
   write the architect's response.
4. **Routing change.** The incident revealed that a seam
   was unowned or mis-owned. Example: a retrieval-pipeline
   regression was investigated by the context engineer when
   it should have been routed to `rag-engineer`. The
   routing fix lands in the design doc's §0 (depends_on)
   and the chapter-03 panel composition.

Three rules for field 3:

- **A control change is a specific PR, not a plan.** "We
  will tighten the policy" is not acceptable; "PR #4217
  updates the chapter-04 tree's Q3 case to catch
  configuration changes" is acceptable.
- **Control changes may be blocked on consent.** A design-
  doc change that re-signs a reviewer who dissented
  *before* the incident is a credit line, not a punitive
  one. The chapter-03 dissent log is the receipt. The
  post-mortem names the dissent and routes it to the
  resolution log explicitly.
- **Some incidents have no control change.** True
  emergencies (upstream API outage, provider deprecation)
  may be on a surface the context engineer cannot fortify.
  In that case field 3 is "no control change at the
  context-engineering altitude; routed to <peer>
  (owner)." Routing is a control change; silence is not.

## The timing contract

The chapter commits to a specific timing contract so the
post-mortem does not drift:

```
incident resolution        → T+0
mod-111 envelope diff      → T+1 business day
fixture lands (mod-111 ex. 04)  → T+2 business days
post-mortem draft          → T+3 business days
post-mortem co-sign        → T+5 business days
control-change PRs merged  → T+10 business days
```

Rules:

- **T+2 is the hard wall for the fixture.** Not T+5, not
  T+10. The fixture is the module's load-bearing claim; if
  it lands late, every regression after it that touches
  the same slot runs without the fixture's protection.
- **T+5 is the hard wall for the post-mortem.** A
  post-mortem that lands later than a week after the
  incident is one whose findings do not land; the context
  engineer has already paged in the next thing.
- **T+10 for control-change PRs is a stretch.** Some
  control changes are design-doc version bumps (fast);
  some are governance-crosswalk updates (slow). The
  post-mortem can commit to T+10 for the simple cases and
  name a specific later date for the slower ones; the
  named date goes into the design doc's §10.

A team that misses these walls more than once per quarter
is a team whose next post-mortem should include a
"post-mortem discipline" control change (field 3, routing
category). The meta-post-mortem is a standing option the
module endorses.

## The post-mortem's relationship to chapter 03 and chapter 04

A diagram of how the artefacts stack:

```
┌────────────────────────────────┐
│ incident (prod regression)     │
└──────────────┬─────────────────┘
               │
               ▼
┌────────────────────────────────┐
│ mod-111 envelope diff          │
│   → pinpointed field           │
└──────────────┬─────────────────┘
               │
               ▼
┌────────────────────────────────┐
│ mod-111 ex. 04 fixture         │
│   → eval_rows.jsonl row        │
└──────────────┬─────────────────┘
               │
               ▼
┌────────────────────────────────┐
│ ch. 06 post-mortem writeup     │
│   → three fields on record     │
└───────┬─────────────┬──────────┘
        │             │
        ▼             ▼
┌───────────────┐  ┌───────────────────────┐
│ design doc    │  │ policy / crosswalk /  │
│ §10 updated   │  │ routing updated       │
│ ch. 03 micro- │  │ (ch. 04 / ch. 07)     │
│ review runs   │  │                       │
└───────────────┘  └───────────────────────┘
```

Three readings:

- **The post-mortem feeds both design-doc and policy
  artefacts.** A single incident may update the design doc
  (slot-level change) *and* the code-review policy (missed
  classification) *and* the governance crosswalk (missed
  anchor). Field 3 is a list, not a scalar.
- **Chapter 03's resolution log is the index.** Design-doc
  §10 lines point to the incident id and the fixture row;
  future readers of the design doc see the resolution trail
  without needing the incident ticket to be alive.
- **The artefacts compound.** After four quarters of this
  ritual, the design doc §10 is the team's institutional
  memory of what has broken in the envelope, in a form the
  next context engineer can read and *act on*.

## Chapter 05 can re-open under an incident

A specific case worth naming: some incidents are the
evidence that the chapter-05 context-vs-fine-tune memo was
decided wrong. If a regression keeps recurring on the same
slot, with the same control change landed each time, and
each control change being insufficient, the post-mortem's
field 3 should route to re-opening the chapter-05 memo. The
pattern:

> A quadrant-B style regression recurs on the brand-voice
> slot for the third time. Each incident lands a design-doc
> §10 fix (new few-shot, tighter preamble) and each fix
> slows the regression but does not close it. The fourth
> post-mortem's field 3 is "re-open the chapter-05 memo on
> brand-voice; the escalation criterion is now visibly met."

This is how the collaboration between context and fine-tune
teams becomes *driven by evidence*. The post-mortem is the
forcing function; the chapter-05 memo is the destination.

## The post-mortem is public to the design-doc panel

A procedural note: the post-mortem is shared with the
five-reviewer design-doc panel, not kept inside the context-
engineering team. Two reasons:

- **The five reviewers have slot-level context the
  post-mortem benefits from.** A retrieval-contract
  regression is better understood with `rag-engineer` in
  the thread. A security regression is better understood
  with `ai-risk-engineer` in the thread.
- **The design-review ritual survives if the panel is
  calibrated to the real regressions.** A panel that only
  sees greenfield design docs does not learn from the ones
  that failed in production; sharing the post-mortem keeps
  the panel calibrated.

Sharing is not the same as co-ownership. The context
engineer authors the post-mortem; the panel reads and may
comment; the three fields are the context engineer's work.

## Summary

- The context slice of a post-mortem is a fixed three-field
  writeup: which envelope field caused the regression,
  which regression fixture is now in the eval suite, which
  control change is proposed.
- Field 1 names the slot, item id, and version in
  `§<N>.<slot>.<item_id>@<version>` form, confirmed by
  mod-111 envelope diff + minimal-pair replay. Three
  anti-patterns to catch: narrative-only, "it was the
  model," and the diffuse multi-field writeup.
- Field 2 is a reference to a mod-111 ex. 04 fixture that
  lands in `eval_rows.jsonl` with lineage metadata. The
  fixture lands *before* the post-mortem is accepted;
  `ai-eval-engineer` co-signs.
- Field 3 is one or more specific control-change PRs:
  design-doc edit (ch. 03 micro-review), policy change
  (ch. 04 tree tightening), governance crosswalk update
  (ch. 07), or routing change. "We will tighten" is not
  acceptable; "PR #X tightens case Y" is.
- Timing contract: diff T+1, fixture T+2, writeup T+3,
  co-sign T+5, control-change PRs T+10. T+2 and T+5 are
  hard walls; T+10 is a stretch for complex cases, named
  later dates are acceptable.
- The post-mortem feeds both design-doc §10 and the
  policy / crosswalk / routing artefacts. One incident can
  update all three; field 3 is a list.
- Incidents that keep recurring on the same slot are
  evidence the chapter-05 memo was decided wrong; field 3
  can route to re-opening the memo. The post-mortem is the
  forcing function for context-vs-fine-tune collaboration.
- The post-mortem is shared with the chapter-03 panel so
  the panel stays calibrated on real-world regressions.

Chapter 07 picks up the governance crosswalk — the artefact
that converts the control changes above into a form the
enterprise AI risk register and the regulatory audit can
read.
