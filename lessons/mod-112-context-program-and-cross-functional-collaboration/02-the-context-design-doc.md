# The Context Design Doc — Template, Section by Section

## Motivation — why this template exists

Chapter 01 named the design doc as the module's single most
load-bearing artefact. This chapter writes the template.

Three framings that justify the exact section list below:

- **The design doc is the only artefact where every mod-101
  through mod-111 decision has to be *simultaneously
  present*.** Slot map (101), assembler (102), retrieval
  contract (103), memory contract (104), tool catalog (105),
  caching layout (106), eval plan (108), security review
  (109), decomposition (110), replayability (111). The
  sections map one-to-one to the engineering surfaces the
  context engineer already owns; the template is not a new
  craft, it is the roll-up.
- **The design doc is the artefact the peer-review panel
  (ch. 03) reads.** Each reviewer has a slot they care
  about: `prompt-engineer` reads the slot map; `rag-engineer`
  reads the retrieval contract; `ai-eval-engineer` reads the
  eval plan; `ai-risk-engineer` reads the security review;
  `llm-application-developer` reads the problem + the
  decomposition. The template's section order matches the
  review order; every reviewer can jump straight to their
  section.
- **The design doc is the artefact a *future* context
  engineer reads to onboard.** A doc that only makes sense
  with the author in the room is not a design doc. The
  template is set to be readable six months after the author
  has left — every section has an "inputs," "outputs," and
  "open questions" block so a future reader can audit the
  state without context-switching into the live code.

The sections below are the full template. Use them in order,
in every design doc, even when a section is "n/a with
justification" (which is itself a reviewable answer).

## Template at a glance

```
┌─────────────────────────────────────────────────────────┐
│ 0. HEADER                                               │
│    title, author, reviewers, status, version, date      │
├─────────────────────────────────────────────────────────┤
│ 1. PROBLEM                                              │
│    user, task, success criterion, non-goals             │
├─────────────────────────────────────────────────────────┤
│ 2. ENVELOPE SLOT MAP                                    │
│    one row per slot: slot, item, ownership, lifetime,   │
│    source, invariants                                   │
├─────────────────────────────────────────────────────────┤
│ 3. RETRIEVAL CONTRACT                                   │
│    query shape, index + corpus pin, top-k policy,       │
│    rerank, formatting, citation scaffold                │
├─────────────────────────────────────────────────────────┤
│ 4. MEMORY CONTRACT                                      │
│    tiers, promotion / eviction, retention, scoping,     │
│    PII posture, writeback gate                          │
├─────────────────────────────────────────────────────────┤
│ 5. TOOL CATALOG                                         │
│    tool list, selection policy, result formatting,      │
│    error shape, MCP posture                             │
├─────────────────────────────────────────────────────────┤
│ 6. CACHING LAYOUT                                       │
│    cache breakpoints, ordering constraints, write /     │
│    read cost sheet, invalidation events                 │
├─────────────────────────────────────────────────────────┤
│ 7. EVAL PLAN                                            │
│    dataset shape, metric set, CI gate, replay fixtures, │
│    judge-calibration pointer                            │
├─────────────────────────────────────────────────────────┤
│ 8. SECURITY REVIEW                                      │
│    threat model, trust tags, output guards, guardrails, │
│    governance anchors                                   │
├─────────────────────────────────────────────────────────┤
│ 9. DECOMPOSITION                                        │
│    multi-step contract, subagent handoffs, scratchpad,  │
│    inter-call compaction                                │
├─────────────────────────────────────────────────────────┤
│ 10. OPEN QUESTIONS                                      │
│    one line per unresolved decision, with owner + date  │
└─────────────────────────────────────────────────────────┘
```

Rule of thumb: the doc fits on 6–10 printable pages. If it
sprawls past 15, two separate design docs are hiding inside
it. If it fits on 2, half the sections are "trust me." Both
are reviewable states; both get a dissent line on the panel.

## Section 0 — Header

Minimum eight fields; not prose, not optional:

```
title:        <feature or agent name, one short phrase>
author:       <person + team>
reviewers:    <five named reviewers, slots assigned>
status:       draft | in-review | approved | shipped | retired
version:      vN (increment on any slot-map / contract change)
capture_date: YYYY-MM-DD
target_app:   <repo path or product line name>
depends_on:   <upstream docs, specifically mod-108 dataset
               name, mod-111 trace shape pin, mod-109 risk
               register row(s) if applicable>
```

Three rules:

- **"reviewers" is explicit, with slot assignments.** The
  design-review panel in chapter 03 is five named roles; the
  header lists which humans are filling each slot for *this
  doc*. If the slot is unfilled, the doc is not in-review.
- **"version" is a slot-map-and-contract version, not a
  prose version.** Typo fixes do not bump it. Any change to
  sections 2–9 bumps it.
- **"depends_on" is non-decorative.** Each entry is a
  specific artefact id (eval dataset name, trace schema
  version, risk register row), not a vague gesture. The
  reviewers will follow these links.

## Section 1 — Problem

Four fields; prose where justified, bullets elsewhere.

- **User.** Who sends the request. "A support agent" is not
  enough; "a tier-2 support agent authenticated through the
  ticket platform, with permission to call the refund tool"
  is enough. The user posture drives the trust tags in
  section 8.
- **Task.** What the model is asked to do, in one sentence
  that a `llm-application-developer` can read without domain
  context. "Summarise the previous five tickets for the same
  customer and recommend the next action" is enough.
- **Success criterion.** A measurable, observable statement.
  Not "the model should do well"; rather, "context-recall
  ≥ 0.85 on the mod-108 `support-triage-v3` dataset,
  faithfulness ≥ 0.90, no PII leaks on the mod-109 red-team
  suite." The eval plan in section 7 implements the
  measurement.
- **Non-goals.** What the model is *not* asked to do, with
  one sentence per item. "The model does not approve
  refunds; it recommends. Refund approval goes through the
  tool-use gate in section 5." Non-goals are the single
  most-audited section when an incident happens six months
  later.

Anti-pattern to flag in review: a "problem" section that is
actually a prompt. If the problem section reads "You are a
helpful support agent, be polite, cite your sources,…," the
author has skipped the problem framing and jumped into
prompt-text authoring. That is a `prompt-engineer`-slot
artefact, not a problem framing.

## Section 2 — Envelope slot map

The table mod-101 taught, lifted into the design doc. One
row per slot; one row per *instance* if a slot has multiple
items (e.g., five tools, three retrieval chunks per call).

```
| slot              | item                   | ownership | lifetime         | source                    | invariants                               |
|-------------------|------------------------|-----------|------------------|---------------------------|------------------------------------------|
| system_preamble   | role + task framing    | CE        | pinned per model | static, in repo           | <=800 tokens; no user data               |
| tool_def          | refund_tool@v2         | CE+APP    | pinned per model | tools/refund/spec.py      | JSON Schema valid; description >=150 chr |
| tool_def          | lookup_order@v1        | CE+APP    | pinned per model | tools/orders/spec.py      | JSON Schema valid                        |
| retrieval         | ticket chunks          | CE+RAG    | per-call         | pgvector idx@2026-11-28   | top-k=5; max_tokens=1200                 |
| memory_episodic   | last 5 ticket summaries| CE        | per-session      | Letta store `cust-{id}`   | PII-redacted per sec. 8                  |
| memory_semantic   | product-tier facts     | CE        | per-tenant       | Letta store `tenant-{id}` | tenant-scoped, no cross-tenant           |
| user_turn         | request text           | APP       | per-call         | HTTP request              | <=4000 tokens; trust tag=user            |
| prior_turns       | session history        | CE        | per-session      | session store             | windowed to 10 turns                     |
```

Ownership legend — **CE** context engineer, **APP** `llm-
application-developer`, **RAG** `rag-engineer`, **PE**
`prompt-engineer`, **FT** `fine-tuning-engineer`. Co-ownership
(`CE+RAG`) names both.

Three rules:

- **Every slot has a lifetime.** "Per-call", "per-session",
  "per-tenant", "pinned per model version". No lifetime is a
  defect; it is how the caching layout in section 6 fails
  silently.
- **Invariants are testable.** "<=800 tokens" is testable;
  "concise" is not. The assembler enforces the testable ones;
  the eval plan in section 7 checks the behavioural ones.
- **Trust tag is named for user-sourced slots.** Mod-109
  anchoring; the security review in section 8 depends on it.

The slot map is what `prompt-engineer` reads first. The two
things they will push back on: (a) a "system_preamble" that
is already longer than the user turn and (b) slots that
duplicate the same information (three places that tell the
model it is a "support agent"). Both are legitimate pushback;
the doc either absorbs them or justifies the exception on
record.

## Section 3 — Retrieval contract

Six fields, matching mod-103's retrieval last-mile shape.

- **Query shape.** How the retrieval query is derived from
  the user turn and any prior context. "Verbatim user turn"
  is a valid answer; so is "HyDE-expanded, then
  rewritten." Name the specific transform.
- **Index + corpus pin.** Which index, which snapshot
  revision, which chunker version. The pin is the mod-111
  replayability contract — a doc that leaves this blank
  cannot survive the design-review panel.
- **Top-k policy.** Static k? Dynamic by score threshold?
  Token-budget-greedy to a specific ceiling? The mod-103
  policy you chose and why. Name the maximum k you will ever
  ship at (caching layout in section 6 depends on this).
- **Rerank.** On, off, by whom. Cohere Rerank, Voyage
  reranker, cross-encoder, LLM-as-reranker — pin the model.
  If off, state the eval evidence that the rerank cost was
  not warranted.
- **Formatting.** Plain / numbered / titled / XML-wrapped /
  JSON-wrapped. This is the slot that most often drifts in
  code review (ch. 04); the format is behavioural, not
  cosmetic, so every change is an eval-gated change.
- **Citation scaffold.** The output shape the model is asked
  to emit for citations ("[ticket:12345]", `<cite>` tags,
  structured JSON with a `source_id` field). The scaffold is
  the attribution surface mod-108 reads against.

Anti-pattern: a retrieval contract that says "top-k dynamic
based on scores" with no threshold. The retrieval engineer
will flag it; the eval engineer will flag it; the cache
engineer will flag it (because dynamic top-k breaks the cache
layout). Three simultaneous flags on the same line is the
design doc working as intended.

## Section 4 — Memory contract

Six fields, matching mod-104.

- **Tiers in use.** Short-term (window), summarisation buffer,
  episodic, semantic, procedural. Name each tier *you use*
  and leave the rest out. A doc listing all five tiers "for
  completeness" when only episodic is live is a review flag.
- **Promotion / eviction policy.** When does a working-set
  item move into episodic? When does episodic age out? The
  MemGPT-style virtual-context-management loop, stated
  concretely. "Every 10 turns, summarise and demote" is
  concrete; "summarise when the window gets full" is not.
- **Retention windows per tier.** In days or turns, per
  tier. A tier without a retention window is an audit
  finding waiting to happen (chapter 07 governance
  crosswalk).
- **Scoping.** Per-user, per-session, per-tenant, per-org.
  Draw the scope boundary and name the key format. Any
  cross-scope read is a security review item in section 8.
- **PII posture.** What identifiers may enter memory
  writeback, what must be redacted, what must be rejected.
  Point to the mod-109 PII-aware writeback policy and
  specialise it for this feature.
- **Writeback gate.** The decision function that approves
  a write into the memory store. Static? Policy-driven? LLM-
  as-judge? The gate is the single most-forgotten slot in a
  memory contract; chapter 03 names it a mandatory sign-off
  line for `ai-risk-engineer`.

## Section 5 — Tool catalog

Mod-105's deliverable, lifted into the design doc.

- **Tool list.** One row per tool: name, version, JSON
  Schema source path, MCP exposure (yes / no / resource vs.
  tool), ownership (CE / APP / CE+APP).
- **Selection policy.** If there are more than ~5 tools,
  how are they pruned per call? Semantic routing, static
  intents, LLM-as-dispatcher. Name the mod-105 strategy and
  the eval-evidence that supports it.
- **Result formatting.** One row per tool: happy-path
  format (JSON? XML? plain?), truncation policy, error
  shape, "no results" shape. Mod-105 ch. 03 vocabulary.
- **Error shape.** Three error classes mod-105 named:
  transient / authorisation / contract. Each has a message
  shape the model is trained to recover from. If this
  section says "we return the raw stack trace," the review
  panel has a specific finding.
- **MCP posture.** For each MCP-exposed tool: server url,
  capability declaration, auth posture, invalidation on
  server-side version bumps. Mod-105 ch. 05 reference.

## Section 6 — Caching layout

Mod-106's deliverable. Three fields plus a cost sheet.

- **Cache breakpoints.** Where in the envelope the provider
  cache is marked (system end, tool-def end, retrieval end,
  memory end). Named ordinally: "bp1 after system_preamble,
  bp2 after tool_def." Bp positions have an ordering
  contract that the cached-prefix stability depends on.
- **Ordering constraints.** Long-lived before short-lived:
  system before tools before retrieval before memory before
  user turn. Any violation is a mod-106 ch. 02 finding and a
  review flag.
- **Invalidation events.** What invalidates each cache
  prefix. Model-version bump, tool-def change, corpus
  rebuild, preamble edit. Every item in section 2 that is
  above a cache breakpoint has an invalidation event listed
  here; if it does not, the breakpoint is in the wrong
  place.
- **Cost sheet.** Per-call expected: input tokens, cache-
  write tokens (first call of a session), cache-read tokens
  (subsequent calls), completion tokens, estimated $ /
  latency per row. The sheet mod-106 named; this is the
  product-signoff surface in chapter 04.

A doc without a cost sheet does not clear chapter 04's
product-sign-off gate.

## Section 7 — Eval plan

Mod-108's deliverable. Six fields.

- **Dataset name and shape.** The mod-108 dataset id this
  feature is graded against. Point to the `eval_rows.jsonl`
  the mod-108 CI gate reads.
- **Dataset size and growth plan.** Starting N, target N,
  growth cadence. "We start with 25 rows and target 100 by
  month-end, adding 10 per week from mod-111 regression
  back-feeds" is a plan. "We will add rows as needed" is not.
- **Metric set.** Context precision, context recall,
  faithfulness, sufficiency, task-level correctness. Each
  with a target. "Faithfulness ≥ 0.90" is a target; "high
  faithfulness" is not.
- **CI gate.** What the CI gate asserts on, per-PR. The
  mod-108 ch. 06 gate reference; whether the gate is
  blocking or non-blocking; the escalation when it fails.
- **Replay fixtures.** The mod-111 back-feed cadence: how
  often are production regressions converted into fixtures,
  who owns the cadence, what the retirement criterion for a
  fixture is. The mod-111 ch. 06 pipeline.
- **Judge-calibration pointer.** If any metric uses LLM-as-
  judge, which judge, with what calibration record, owned by
  whom. Mod-108's deferral to `ai-eval-engineer` applies
  here; the design doc records the current state and names
  the owner.

## Section 8 — Security review

Mod-109's deliverable. Five fields.

- **Threat model.** Which OWASP LLM Top 10 categories apply
  to this feature, with one sentence each. "LLM01 Prompt
  Injection: user turn is attacker-controlled, retrieved
  documents are partially attacker-controlled (customer-
  authored tickets)." Not every category applies to every
  feature; name the ones that do and justify the ones that
  do not.
- **Trust tags.** Mod-109 ch. 04 vocabulary. Each slot in
  section 2 has a trust tag (trusted / user / retrieved /
  tool-output); the assembler enforces the tag; downstream
  slots inherit guards from the lowest tag they consumed.
- **Output guards.** What output schema the model is held to
  and what the guard does on violation. Mod-109 ch. 04 and
  ch. 06.
- **Guardrails.** Llama Guard, NeMo Guardrails, Presidio,
  Guardrails AI — which are on, for what classes, with what
  false-positive budget. Mod-109 ch. 06.
- **Governance anchors.** One row per sensitive artefact:
  the artefact, the article / sub-category it anchors to
  (EU AI Act Art. 10 / 15, NIST AI RMF MEASURE / MANAGE,
  NIST AI 100-2), and the chapter-07 crosswalk entry it
  rolls up into. The context engineer *authors the anchor*;
  the attestation belongs to counsel + `ai-risk-engineer`
  (see ch. 01).

## Section 9 — Decomposition

Mod-110's deliverable. Three fields.

- **Multi-step contract.** Is this feature a single call, a
  planner-actor split, a multi-turn agent, a subagent-
  delegated run? Name the mod-110 pattern you used. One-call
  features say "single call, no decomposition" and move on;
  agentic features expand into the full contract below.
- **Subagent handoffs.** For each subagent: name, task,
  context slice handed over (which of section 2's slots
  propagate, which are stripped), tool-catalog subset,
  memory scope. Mod-110 ch. 04.
- **Scratchpad and compaction.** Where the scratchpad lives
  (envelope slot? tool-return? memory tier?), how it is
  compacted between calls, retention. Mod-110 ch. 05.

Features that are one-call features skip this section with "n/a,
single call." That is a valid answer; `agentic-ai-engineer`
does not join the review for a non-agentic feature.

## Section 10 — Open questions

A single-line-per-item bulleted list. Each line has:

```
- [ ] <one-sentence question> — owner: <name>, due: YYYY-MM-DD
```

Three rules:

- **Every open question has an owner and a date.** Both are
  mandatory. A question without them is a reader bookmark,
  not a decision.
- **The question is answerable.** "Will this scale?" is not
  answerable at this altitude; "Does the retrieval contract
  still hold if the corpus grows to 10M chunks?" is
  answerable by the retrieval engineer with a specific
  experiment.
- **Open questions close in writing.** When a question is
  resolved, the line is updated: `[x] <question> — resolved
  YYYY-MM-DD: <answer>, decided by <name>`. The resolution
  log is the design-doc version history.

The open-questions block is the single most-reviewed section
in chapter 03's panel review. It is where every dissent, every
"we'll come back to this," and every "needs-research" line
lives.

## Three anti-patterns the template catches

Named explicitly so the review panel in chapter 03 can point
at them without re-explaining:

1. **The "we'll figure it out in the assembler" design doc.**
   Sections 2 and 3 are in prose or TBD. The doc clears
   review because every reviewer can project their own
   intent into the prose; six weeks later the team discovers
   three incompatible mental models shipped. Review the slot
   map's cells, not its header.
2. **The "prompt-text-as-design-doc" design doc.** Section 1
   is a well-crafted prompt paragraph, section 2 is a
   bullet list of "the model needs to know X, Y, Z." This
   is a `prompt-engineer`-slot artefact masquerading. The
   fix: push the prompt text into the assembler template
   file, make section 1 the problem framing it was supposed
   to be.
3. **The "retroactive design doc".** The doc is written
   after the code shipped. It captures what exists, not what
   was decided. The failure mode is that every "invariant"
   is written to match the code's actual behaviour, so no
   finding is possible. Mark these explicitly in the header
   (`status: shipped — retrofit`); they are useful as
   onboarding docs but they are not the artefact chapter 03
   convenes on.

## What a well-shaped design doc enables

Three downstream artefacts in this module depend on the
design doc being well-shaped:

- **The chapter 03 review panel.** Each reviewer can jump to
  their section. A reviewer who has to read the whole doc to
  find their slot will not sign off on a reasonable cadence;
  the review ritual dies.
- **The chapter 04 code-review policy.** The decision tree
  ("safe-to-ship vs. eval-gate vs. red-team vs. product-
  sign-off") reads the design doc's cost sheet (section 6),
  eval plan (section 7), and security review (section 8).
  If any of those is TBD, the policy's default rule is
  "block" — because there is no reference to measure the PR
  against.
- **The chapter 06 incident post-mortem context slice.** The
  post-mortem writeup names "which envelope field caused
  the regression"; the slot map (section 2) is the
  vocabulary. The regression fixture lives in the dataset
  named in section 7. The control change lands as a diff
  against sections 2–9.

A design doc without these downstream users is still useful
as a thinking artefact, but the module's claim is that it
*becomes an invariant* the team practises; the invariant
requires the downstream users, which requires the template.

## Summary

- The context design doc has ten sections: header, problem,
  envelope slot map, retrieval contract, memory contract,
  tool catalog, caching layout, eval plan, security review,
  decomposition, open questions.
- The section list is not arbitrary. It maps one-to-one onto
  mod-101..110 engineering surfaces; each reviewer in the
  chapter-03 panel has a named slot; a future reviewer can
  audit without the author's context.
- The header pins reviewers, version, capture date, and
  upstream dependencies. The problem section names user /
  task / success / non-goals — not a prompt. The slot map
  lists ownership, lifetime, source, and invariants per
  slot. The retrieval, memory, tool, and caching contracts
  cover the mod-103..106 fields. The eval and security
  sections wire into mod-108 and mod-109 artefacts.
  Decomposition applies when the feature is agentic; it is
  "n/a" otherwise.
- Three anti-patterns the template catches: TBD slot maps
  masquerading as design docs, prompt-text pretending to be
  a design doc, retrofitted docs that invariant-match the
  code. Each is flagged by the chapter-03 panel without
  re-explaining.
- The template exists to serve three downstream artefacts:
  the review panel (ch. 03), the code-review policy
  (ch. 04), and the incident post-mortem slice (ch. 06). All
  three depend on the design doc being *readable section-
  by-section*; the template enforces that.

Chapter 03 picks up the review ritual: five named reviewers,
the question set each reads against, the convening cadence,
and the resolution log.
