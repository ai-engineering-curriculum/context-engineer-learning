# Running the Five-Reviewer Peer-Review Panel

## Motivation — the document is only half the artefact

A context design doc that nobody reads is not an invariant; it
is a journal entry. The artefact that *makes the design doc
load-bearing* is the review ritual that convenes a specific
group of named peers against a specific question set and
produces a dated resolution log.

This chapter installs that ritual. Five named reviewers — one
per cross-functional slot — each with their own question set,
convened on a documented cadence, with a dissent-on-record
posture rather than a silent-approval posture. The ritual is
the artefact; the document is the input.

Two reasons the review is lower-ceremony than it sounds. First,
each reviewer reads *one specific section* of the design doc;
the five-person "meeting" is actually five parallel 15-minute
reads followed by a one-hour convening to resolve disputes.
Second, every finding lands in the design doc's section 10
(open questions) as a line with an owner and a date — so the
convening does not itself have to resolve the finding; it
just has to land it on the record.

## The five reviewers, with named slots

```
┌──────────────────────────┬────────────────────────────────────┐
│ reviewer                 │ reads first (design-doc section)   │
├──────────────────────────┼────────────────────────────────────┤
│ prompt-engineer          │ §2 slot map, §1 problem framing    │
│ rag-engineer             │ §3 retrieval contract              │
│ ai-eval-engineer         │ §7 eval plan                       │
│ ai-risk-engineer         │ §8 security review, §4 memory      │
│ llm-application-developer│ §1 problem, §9 decomposition       │
└──────────────────────────┴────────────────────────────────────┘
```

Rules the chapter takes as premise:

- **Each slot is a role, not a specific person.** On a small
  team the same human may hold two slots (e.g.,
  `prompt-engineer` and `llm-application-developer`). Note
  the double-up in the header; a human holding two slots
  reads both question sets, not one merged set.
- **The context engineer is the chair, not a reviewer.** The
  author chairs the convening but does not review their own
  doc. Self-review is a rubber stamp.
- **Agentic features add `agentic-ai-engineer` as a sixth
  reviewer.** The mod-110 decomposition in section 9 is
  their slot. Non-agentic features skip this reviewer; their
  slot is "n/a" on the header.
- **`senior-ai-governance-architect` is not on this panel.**
  The architect reads the governance *crosswalk* (chapter
  07), not every design doc. Routing a design doc to the
  architect directly is a leveling error; the crosswalk is
  what rolls up to them.
- **`fine-tuning-engineer` is not on this panel.** They are
  not a design-doc reviewer. They are a *context-vs-fine-
  tune* collaborator (chapter 05); their artefact is the
  decision memo, not the design doc.

The five mandatory reviewers above cover: prompt-text quality,
retrieval-pipeline correctness, eval-plan sufficiency,
security and governance, and application-integration
feasibility. Every other seam is a route *out* of this panel,
not a slot *in* it.

## What each reviewer reads for — the question sets

The design-doc template (chapter 02) is structured so each
reviewer can jump to their section and apply a short,
specific question set. The question sets below are the
chapter's load-bearing content: they are what a reviewer prints
onto the margin of the design doc before they open the PR.

### `prompt-engineer` — the slot map and problem framing

Reads §1 problem, §2 slot map, and §5 tool catalog's
description text. Six questions:

1. **Does the preamble do work the slot map does not already
   do?** A preamble that re-describes the agent's role when
   section 2 already pins it with a slot is redundant. Flag
   as slot collision.
2. **Is any slot a disguised prompt?** A memory tier whose
   "writeback policy" is a page of prose-written instruction
   is a prompt pretending to be data. Flag and route to the
   author.
3. **Are the tool descriptions prompt-shaped?** Mod-105
   argues that tool-definition text is prompt text. If the
   tool descriptions are terse ("get user info") when they
   should be instructional ("call this before any refund
   decision; returns the user's tier and refund history"),
   flag as under-prompted.
4. **Is the few-shot slot in use, and is it doing work the
   preamble could do?** Few-shots that teach the role are
   wasting budget; few-shots that teach format are
   appropriate. Flag mis-use.
5. **Is the slot map under-pruned?** Redundant slots cost
   tokens and cache fragility. Flag the top-two candidates
   for removal.
6. **Is the slot-order principled?** Not "cache-optimal" —
   that is the caching-layout reviewer's slot — but
   "pedagogical": does the model see the task framing before
   the task data? Flag inverted orders.

The prompt engineer's sign-off is "the slot map is coherent
and the prose quality in each slot is up to standard."

### `rag-engineer` — the retrieval contract

Reads §3 retrieval contract and §2 slot map's retrieval
rows. Six questions:

1. **Is the index pinned?** Corpus revision id, chunker
   version, embedding model id. A doc without these is not
   replayable (mod-111 ch. 04); block until they land.
2. **Does top-k have a hard ceiling?** Dynamic top-k with
   no ceiling breaks the caching layout (section 6) and the
   cost sheet. Push back.
3. **Is the query transform specified?** "Verbatim user
   turn" is valid. "HyDE-expanded" is valid with a pin. A
   TBD query transform is a block.
4. **Does the rerank-off decision have evidence?** Mod-103
   taught rerank-on as the default. If the doc disables
   rerank, the eval evidence that justifies the cost saving
   must be in section 7. Otherwise flag.
5. **Is the format-choice intentional?** Numbered chunks,
   XML-wrapped, plain. Each is a mod-103 decision with a
   behavioural delta. Flag undefended format choices.
6. **Is the citation scaffold compatible with the
   retrieval ids?** If the model is asked to cite
   `[ticket:12345]` but retrieval emits chunks as
   `chunk_27f3…`, the scaffold cannot land. Flag the
   mismatch.

The RAG engineer's sign-off is "the retrieval last mile is
pinned, replayable, and compatible with the rest of the
envelope." If the retrieval *pipeline* needs a change, the
RAG engineer opens their own PR; the design doc records the
dependency as an open question with their name.

### `ai-eval-engineer` — the eval plan

Reads §7 eval plan, §1 success criterion, and §8's
"governance anchors" row for Art. 15 accuracy metrics. Seven
questions:

1. **Does the dataset exist?** Not "will exist" — exists, with
   an id, in a known location. No dataset, no CI gate, no
   design-doc approval. Mod-108 ex. 01 shape.
2. **Does the dataset have at least 25 rows with
   `reference_contexts` populated?** Below 25 the metrics
   are too noisy to gate on (mod-108 ch. 02). Flag if below.
3. **Is each metric target defensible against the problem
   section?** "Faithfulness ≥ 0.90" is defensible if the
   success criterion is "cites sources"; it is not if the
   feature is pure summarisation with no ground-truth. Flag
   metric-target mismatches.
4. **Is the CI gate blocking or non-blocking, and is the
   choice justified?** Mod-108 ch. 06 — a non-blocking gate
   on a user-visible metric is a design flaw unless there
   is a specific reason (early-stage feature, judge not yet
   calibrated).
5. **Is the mod-111 fixture back-feed cadence named?** "We
   will back-feed regressions" is not a cadence. "Every
   P0 / P1 incident lands a fixture within 2 business days;
   owner: on-call context engineer" is a cadence.
6. **Is any LLM-as-judge metric calibrated?** Mod-108
   ch. 04. If not, who owns the calibration and by when?
7. **Are the eval dataset and the training/few-shot data
   disjoint?** Leakage is the single most-common eval
   failure mode. Flag any overlap or admit the overlap on
   the record.

The eval engineer's sign-off is "the eval plan is
sufficient to catch the class of regressions this feature
will see in the first six months of production." A sign-off
that reads "eval plan is comprehensive" without that specific
anchor is a rubber stamp.

### `ai-risk-engineer` — the security review and memory contract

Reads §4 memory contract, §8 security review, §2 slot
map's trust-tag column. Seven questions:

1. **Is the OWASP LLM Top 10 threat model complete for this
   feature?** Every category either applies with a mitigation
   or is marked n/a with a one-sentence reason. "LLM07
   System Prompt Leakage: the preamble contains no secret
   instructions; n/a." A blank threat model blocks review.
2. **Are user-sourced slots trust-tagged?** Any slot whose
   source is `user_turn`, `retrieval` (over partially
   attacker-controlled content), or `tool_output` (over
   external APIs) must carry a trust tag. Untagged
   attacker-controlled slots are a mod-109 ch. 04 defect.
3. **Does the memory contract have a PII posture?** Section
   4's PII row must be non-empty and must cite the mod-109
   PII policy. Missing → block.
4. **Are retention windows on every memory tier?** Section
   4's retention row. A tier without a retention window
   is an EU AI Act Art. 10 finding (ch. 07); flag.
5. **Does any slot cross a tenant / scope boundary?** Memory
   or retrieval that reads across tenants or users needs a
   specific sign-off line; silent cross-reads are blocks.
6. **Is the red-team posture declared?** Will this feature
   be put through AgentDojo / InjecAgent? If so, by whom and
   by when? If not, why not? Mod-109 ch. 05.
7. **Are the governance anchors cited specifically?** "EU
   AI Act Art. 10" is not specific; "EU AI Act Art. 10(3)
   quality criteria" is specific (ch. 07 posture). Flag
   under-citation.

The risk engineer's sign-off is "the context slice of this
feature can be defended in a security review and anchored to
the current RMF / EU AI Act posture." If the feature triggers
a risk-register update (enterprise-level ownership), the risk
engineer owns that update, not the context engineer.

### `llm-application-developer` — the problem framing and decomposition

Reads §1 problem, §9 decomposition, §0 header. Five
questions:

1. **Is the problem statement readable at my altitude?**
   The llm-application-developer is level 20. If the
   problem section is unintelligible without mod-108
   fluency, the design doc has over-indexed on the context-
   engineer altitude. Flag for a rewrite.
2. **Are the non-goals explicit?** The application developer
   is the person who integrates this feature into a larger
   product; non-goals are what prevents that integration
   from drifting. Flag missing non-goals.
3. **Is the decomposition section consumable?** If the
   feature is agentic, is the multi-step contract one the
   application developer can call into? If section 9 says
   "scratchpad in envelope slot" without a surface the app
   can observe, flag it.
4. **Is the depends-on list complete?** The application
   developer is the one who will pin versions and bump them;
   unnamed dependencies become production outages.
5. **Does the feature have a backpressure story?** When the
   model is slow / the tool errors / the retrieval returns
   nothing, what does the application return to the user?
   The context engineer owns the context-side answer
   (empty-retrieval formatting, tool-error shape); the
   application developer owns the user-visible answer.

The application developer's sign-off is "this feature is
integrable without surprise at my altitude." They are the
reviewer most likely to catch leveling errors (a design doc
that expects fluency they do not have) and underspecified
backpressure.

## The convening cadence

Three cadences the chapter names, with worked examples.

### Greenfield design review

A new feature, no prior design doc, no prior envelope. The
convening is a one-hour meeting after a 48-hour async read.

```
day 0   author circulates design-doc v1 draft
day 0..2 five reviewers read async, add line-level comments
day 2   one-hour convening:
        - author walks §1 and §2 (10 min)
        - round-robin: each reviewer surfaces top-3
          comments (5 min each = 25 min)
        - open questions are added to §10 with owners
          and dates (15 min)
        - author confirms status transition (10 min)
day 3   author edits v1 → v1.1, closes resolved questions
        in §10, re-circulates
day 3..5 async sign-off: each reviewer either
        (a) approves, (b) dissents on record in §10,
        or (c) blocks on a specific open question
day 5   author lands v1.1 as `status: approved` iff
        no (c) is outstanding
```

The 48-hour async window and the one-hour convening are the
two numbers the chapter commits to. Both are negotiable per
team, but shortening either *below* those numbers is a tell
that the ritual is drifting into rubber-stamp territory.

### Brownfield design review (retrofit)

An already-shipping feature, no prior design doc. The author
is writing the doc *against the existing code*. The
convening is split in two:

```
phase 1  author writes design-doc v1 describing current state,
         header marked `status: shipped — retrofit`
         convening proceeds as greenfield
         output: §10 is the backlog of things current code
         does that shouldn't, and things design wants
         that code doesn't

phase 2  the backlog in §10 becomes the next quarter's work;
         each item gets an owner, a date, and a PR id
         when PRs land that close an item, §10 is updated
         when the backlog is empty, version bumps to v2
         and header moves to `status: approved`
```

Brownfield reviews find more defects than greenfield; that is
their job. A brownfield review with no §10 items is a review
that did not happen.

### Per-change micro-review

Every PR that touches §2–§9 does *not* re-convene the full
panel. It routes against the chapter-04 code-review policy. A
PR that invalidates a design-doc section triggers a doc-level
version bump, which triggers re-sign-off from only the
reviewer whose section changed.

```
PR changes §3 retrieval formatting
  → doc version bumps v1.4 → v1.5
  → rag-engineer re-signs §3
  → eval-engineer re-signs §7 iff retrieval-shaped metrics
    are affected
  → others are not re-convened
```

The micro-review is the ritual that *keeps the design doc
current*; without it, the doc becomes a snapshot and the team
drifts.

## The resolution log — where every finding lands

Every finding across every reviewer lands in section 10 of
the design doc as a bulleted line. Three fields per line:

```
- [ ] <one-sentence finding> — owner: <name>, due: YYYY-MM-DD
```

When the finding is closed:

```
- [x] <finding> — resolved YYYY-MM-DD: <answer>, decided by <name>
```

The closed lines are *not deleted*. They are the version
history, the onboarding trail, and the audit record. A
design doc whose §10 is "all empty" six months after approval
is either (a) a feature that has not changed (rare) or (b) a
doc that is no longer current (common). Flag either state.

Three rules:

- **Dissent lands as a `dissent:` line.** When a reviewer
  signs off *with dissent*, the dissent is recorded under
  their name with the same date-and-owner shape. Dissent is
  not a block; it is a position-on-record that the author
  decided to ship against. Six months later, when the
  dissent proves correct, it is credit to the reviewer and
  evidence the author owes the team.
- **Blocks are not dissent.** A block says "I cannot sign
  off until <specific finding> is closed." It is a specific
  thing. "The retrieval is not pinned" is a block; "I'm
  uncomfortable with this approach" is a dissent.
- **Closure requires evidence.** A finding closes when the
  design-doc section it points at changes, or when a linked
  PR lands, or when an eval run disproves the concern. Not
  when the author replies "fixed" in Slack.

## Three anti-patterns the ritual catches

Named so the chapter 04 code-review policy can point back at
them:

1. **The LGTM panel.** Reviewers sign off in under 10
   minutes with no §10 entries. The ritual exists but
   produces no artefact. The chair (= author) has
   mis-chaired by not asking for findings. Fix: the chair
   calls each reviewer by name and asks for their top-3,
   out loud; silence on the record is itself a finding.
2. **The author-as-reviewer anti-pattern.** The author
   signs off their own §2 or §7. The template says the
   author is the chair, not a reviewer; the design doc goes
   back for a re-slot of ownership.
3. **The "panel in parallel with code" anti-pattern.** The
   design doc is circulated after the code has been
   written. The review happens. No finding in §10 is ever
   acted on because the code has already shipped. Fix:
   greenfield convenings happen *before* the first PR; the
   chapter-04 code-review policy enforces this by gating
   "any §2–§9-touching PR" on `status: approved` in the
   header.

## When the panel is not the right ritual

Two cases the chapter names explicitly:

- **One-person teams.** A context engineer who is the only
  person on the team does not convene a five-reviewer
  panel; there are no five reviewers. They still write the
  design doc for their own clarity and future-reader
  onboarding, and they still install the code-review
  policy, but the "review" slot is marked `solo IC — no
  panel available` and the governance crosswalk in
  chapter 07 routes the missing-sign-off risk explicitly.
  Do not fake a panel.
- **Emergency hotfixes.** A P0 incident does not wait for a
  48-hour async window. The chapter-04 policy names the
  "emergency hotfix" path: the context engineer may ship a
  §2–§9-touching PR without a panel iff (a) the incident is
  logged and (b) the design-doc version bump and panel
  re-sign-off happen within 5 business days of ship.
  Shipping without the follow-up is a process breach that
  the next post-mortem (ch. 06) is expected to call out.

## Summary

- The design doc is half the artefact; the review ritual is
  the other half. Five reviewers, named slots, specific
  question sets, documented cadence, resolution log.
- Mandatory reviewers: `prompt-engineer` (slot map + prose),
  `rag-engineer` (retrieval contract), `ai-eval-engineer`
  (eval plan), `ai-risk-engineer` (security + memory),
  `llm-application-developer` (problem framing +
  decomposition). Agentic features add `agentic-ai-engineer`
  on §9. The context engineer is the chair, not a reviewer.
- Each reviewer has a short, specific question set, read
  against one or two sections of the doc. Five parallel
  15-minute reads followed by a one-hour convening is the
  ritual shape; shorter is a tell.
- Three cadences: greenfield (48-hour async + one-hour
  convening + 48-hour sign-off), brownfield (same shape,
  retrofit-flagged, §10-as-backlog), per-change micro-review
  (only the affected reviewer re-signs). The micro-review
  is what keeps the doc current.
- Every finding lands in §10 as owner + date. Dissent lands
  as a dissent line; dissent is not a block. Blocks are
  specific-and-closable. Closure requires evidence.
- Three anti-patterns the ritual catches: the LGTM panel,
  the author-as-reviewer, the panel-in-parallel-with-code.
- Two exceptions: one-person teams do not fake a panel;
  emergency hotfixes may skip the panel iff a 5-business-day
  follow-up is logged.

Chapter 04 picks up the code-review policy that enforces
these rituals at the PR level.
