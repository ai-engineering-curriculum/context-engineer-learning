# The Program Altitude — What Shifts in Mod-112

## Motivation — the last altitude shift in the track

Mod-101 through mod-110 taught the engineering craft of a
single context envelope: the slot inventory (101), the typed
assembler (102), the retrieval last mile (103), the memory
tiers (104), the tool slice and MCP (105), the caching layout
(106), the window-management and compression (107), the eval
and attribution surface (108), the security and governance
pass (109), the multi-step agent envelope (110). Mod-111 then
raised that stack to the *per-trace* altitude: every call
instrumented, every regression replayable, every bug
back-fed into the eval suite as a permanent fixture.

Mod-112 raises it one last time. The question it answers is
not "is this envelope right?" or "is this trace replayable?".
It is: **"does the team ship envelopes this way next quarter,
even when I am on PTO?"**

That is a program altitude, and it is a different craft.
Technically it is lower-stakes-per-artefact — nobody ships a
model from a design doc — but it is higher-leverage over time
because every artefact becomes a team-level *invariant*: a
review ritual, a code-review gate, a decision framework, a
post-mortem drill, a governance crosswalk. The context
engineer at level 30 is the person who converts the mod-101
through mod-111 craft into those invariants and routes the
seams the discipline cannot close alone.

This chapter names that altitude shift, lists the five
artefacts the module ships, draws the ownership lines against
the five cross-functional peers, and sets the "what this
module is *not* teaching" boundary so the rest of the module
does not drift into product-management or legal-counsel
territory.

## The three altitudes, side by side

```
                 ┌──────────────────────────────────────────────┐
                 │   per-envelope altitude  (mod-101..mod-110)  │
                 │   "is this one call shaped correctly?"       │
                 │   artefact: the assembler, the slot map, the │
                 │             prompt, the tool catalog         │
                 │   cadence: every change ships this           │
                 └───────────────────────┬──────────────────────┘
                                         │
                                         ▼
                 ┌──────────────────────────────────────────────┐
                 │   per-trace altitude     (mod-111)           │
                 │   "can this one production call be replayed  │
                 │    from the trace id alone?"                 │
                 │   artefact: the trace shape, the fixture     │
                 │             back-feed, the replay checklist  │
                 │   cadence: every incident ships this         │
                 └───────────────────────┬──────────────────────┘
                                         │
                                         ▼
                 ┌──────────────────────────────────────────────┐
                 │   program altitude       (mod-112)           │
                 │   "does the team ship envelopes like this    │
                 │    next quarter, with or without me in the   │
                 │    room?"                                    │
                 │   artefact: design doc + review panel +      │
                 │             code-review policy + incident    │
                 │             drill + governance crosswalk +   │
                 │             career positioning               │
                 │   cadence: every product line / quarter      │
                 └──────────────────────────────────────────────┘
```

Three readings of this picture:

1. **Scale is inverted again.** Mod-101 cared about one slot.
   Mod-111 cared about one trace. Mod-112 cares about one
   *team* — three to twenty engineers shipping into the same
   envelope over a quarter or longer. The design decisions
   survive context-engineer turnover; the review rituals
   survive PTO; the governance crosswalks survive the next
   audit.
2. **Shelf life is longer.** A mod-101 slot change is good
   until the next ship. A mod-111 trace is good until the
   model is retired. A mod-112 design doc is the artefact the
   *next* context engineer reads to onboard, the review panel
   is what gets convened for every new agent feature, and the
   RMF crosswalk is what gets handed to the auditor two years
   from now.
3. **The failure mode is inverted.** A bad mod-101 slot ships
   a bad reply. A non-replayable mod-111 trace ships a dark
   corner of the system. A missing mod-112 artefact — no
   design doc, no code-review policy, no post-mortem
   discipline, no governance anchor — ships a *drifting
   team*: everyone invents the review ritual on their own
   call, every PR argues from first principles, every
   incident becomes a one-off scramble. The symptoms are
   diffuse; by the time they are legible, the team has shed
   three good engineers.

The program altitude is where context engineering stops being
a solo craft and becomes a discipline a team practises. This
module teaches the artefacts that make that possible.

## The five artefacts this module ships

```
┌────────────────────────────────────────────────────────────┐
│ 1. CONTEXT DESIGN DOC                              (ch. 02)│
│    Template: problem, envelope slot map, retrieval         │
│    contract, memory contract, tool catalog, caching        │
│    layout, eval plan, security review, decomposition.      │
│    One per product-feature or per agent.                   │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│ 2. FIVE-REVIEWER PEER-REVIEW PANEL                 (ch. 03)│
│    Prompt-engineer, rag-engineer, ai-eval-engineer,        │
│    ai-risk-engineer, llm-application-developer each read   │
│    the design doc against a named question set and sign    │
│    off, dissent-on-record, or block.                       │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│ 3. CODE-REVIEW POLICY FOR CONTEXT CHANGES          (ch. 04)│
│    A decision tree over every envelope-touching PR:        │
│    safe-to-ship, eval-gate, red-team, or product sign-off. │
│    The policy is a single page, versioned in the repo.     │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│ 4. INCIDENT POST-MORTEM — CONTEXT SLICE            (ch. 06)│
│    When a context-side regression lands in prod, the       │
│    context engineer owns a three-field writeup: which      │
│    envelope field caused it, which regression fixture is   │
│    now in the eval suite, which control changed.           │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│ 5. GOVERNANCE CROSSWALK + CAREER POSITIONING   (ch. 07–08) │
│    The crosswalk reconciles the mod-109 control shape with │
│    NIST AI RMF MEASURE / MANAGE sub-categories, EU AI Act  │
│    Articles 10 / 15, and the enterprise AI risk register,  │
│    and routes what the context engineer does not own. The  │
│    positioning section names the title variants and the    │
│    IC signalling portfolio for the 2026 hiring market.     │
└────────────────────────────────────────────────────────────┘
```

Each artefact has a template, a worked example, an anti-pattern
list, and an acceptance bar. The exercises convert each one
from a reading to a committed artefact.

## The design-doc-first discipline

The single load-bearing claim of this module is that *the
design doc comes before the assembler*. Not because
documentation is intrinsically virtuous — it is not — but
because the design doc is the single artefact where every
mod-101 through mod-111 decision has to be *simultaneously
present* on the same page. Slot map, retrieval contract,
memory contract, tool catalog, caching layout, eval plan,
security review, decomposition — if any of these is deferred
to "we'll figure it out in the code", the team will discover
at the fourth PR that two of them are incompatible, and the
team will eat the refactor.

Three failure modes a prose design doc catches that code
review does not:

- **Hidden slot collisions.** Preamble tells the model it is
  a "support agent." Retrieval reranks against "support tier
  1 tickets." Memory tier promotes "support-shift notes."
  Three slots all encode the same role, two of them stale.
  In code, each is a separate module; in the design doc, they
  are three rows next to each other and the collision is
  obvious.
- **Retrieval-cache mismatch.** The retrieval contract says
  top-k changes per query. The caching layout says the
  retrieved chunks sit above the user turn in the cached
  prefix. These cannot both be true; one of them will win in
  code and the other will silently degrade. The design doc
  surfaces the conflict before either lands.
- **Memory-governance mismatch.** The memory contract says
  "store the user's name for personalisation." The security
  review says "no PII in memory writeback." Both ship; the
  incident is the day a legal review asks what identifiers
  are in the memory store.

The design doc is where these mismatches are cheap. Chapter
02 lays out the template; chapter 03 names the review panel
that reads it.

## Ownership at program scope — the three questions

Same template as prior modules, lifted to the team-level:

1. **Does it determine whether a specific context change
   can ship safely?** Design doc, slot map, retrieval
   contract, memory contract, tool catalog, caching layout,
   eval plan, security review, decomposition, code-review
   policy, post-mortem context slice, regression fixture.
   **Context engineer owns it.** Chapters 02–06.
2. **Does it anchor a context-side artefact to a regulatory
   or framework-level control?** NIST AI RMF MEASURE / MANAGE
   sub-categories, EU AI Act Articles 10 / 15 obligations,
   the enterprise AI risk register. **The context engineer
   *authors the mapping*; `ai-risk-engineer` (peer, level 25)
   owns program-level AI risk ownership; `senior-ai-
   governance-architect` (level 50) owns the control-library
   architecture.** Chapter 07.
3. **Does it make a weights-side change?** Fine-tuning, LoRA
   adapters, continued-pretraining, RLHF, DPO, constitutional
   AI, synthetic-data generation for post-training.
   **`fine-tuning-engineer` (peer, level 30) owns it.** The
   context engineer is the usual *first* alternative
   considered — bigger, smarter, more-structured context
   before new weights — and when a fine-tune is warranted,
   the context engineer hands off an evidence packet, not a
   vibe. Chapter 05.

The design-doc, review-panel, code-review, post-mortem, and
career-portfolio artefacts are the context engineer's.
Everything else is a routed seam, named explicitly in chapter
07.

## What this module is *not* teaching

Spelled out at the altitude boundary so the rest of the module
does not drift:

- **Not program management.** Sprint cadence, roadmap
  authorship, OKR drafting, headcount planning, feature
  prioritisation across product lines — these are engineering-
  manager and product-manager work. The context engineer
  *authors their slice of the program artefacts* (design doc,
  review policy, post-mortem template) but does not run the
  program. The IC altitude cap is deliberate.
- **Not legal counsel.** The governance crosswalk in chapter
  07 anchors context-side artefacts to specific articles and
  sub-categories. It does not make a compliance claim. Legal
  counsel and `ai-risk-engineer` make the claim; the context
  engineer provides the input. The phrasing matters and is
  pinned explicitly in chapter 07.
- **Not control-library architecture.** When the governance
  crosswalk gets reused across many products — a shared
  control library, versioned, with a test suite, an
  attestation pipeline, a regulator-facing report —
  `senior-ai-governance-architect` (level 50) owns the
  architecture. The context engineer ships the per-product
  crosswalk that *becomes input* to that library. Chapter 07
  routes the handoff.
- **Not hiring-committee calibration.** Chapter 08 teaches an
  IC how to be legible to hiring managers in 2026. It does
  not teach a hiring manager how to calibrate a loop against
  `senior-engineering-manager-learning` altitude or how to
  level a candidate. The target reader is the IC.
- **Not career counselling.** Chapter 08 lists title
  variants, signalling patterns, and portfolio composition.
  It is a *market map*, not a life-plan. An IC uses it to
  pick the three or four signals that match their actual
  work; it is not a template to execute wholesale.

## The seams this module routes

Mod-112 has more cross-functional seams than any prior module.
Named here so chapters 03–07 do not surprise the reader:

- **`prompt-engineer`** (lower, Workforce family) — reads the
  design doc for prompt-text quality (ch. 03); reads
  context-vs-fine-tune evidence packets for "can we solve
  this with a better prompt?" (ch. 05). The context engineer
  does not author the prompt text; the prompt engineer does.
- **`rag-engineer`** (peer, level 30) — reads the retrieval
  contract slot of the design doc (ch. 03); owns the
  retrieval pipeline whose last-mile the context engineer
  contracts against. Any pipeline-side change the design doc
  depends on is a joint PR.
- **`ai-eval-engineer`** (peer, level 30) — reads the eval
  plan slot (ch. 03); owns the eval harness mod-111 traces
  feed; co-signs the post-mortem regression fixture (ch. 06).
  The design-review signature from the eval engineer is
  non-negotiable.
- **`ai-risk-engineer`** (peer, level 25, Governance family)
  — reads the security review and decomposition slots
  (ch. 03); owns the enterprise risk register the governance
  crosswalk rolls up into (ch. 07); owns the red-team
  programme that the code-review policy's "red-team" gate
  routes into (ch. 04).
- **`llm-application-developer`** (lower, level 20) — reads
  the entire design doc as the consumer; the design doc's
  decomposition slot is written *for* them. If the design doc
  is not readable by an llm-application-developer at their
  altitude, it is not a design doc; it is a mod-102 appendix.
- **`fine-tuning-engineer`** (peer, level 30) — receives the
  context-vs-fine-tune evidence packet (ch. 05); the
  bidirectional seam is where the two roles cooperate on the
  weights-vs-envelope boundary.
- **`senior-ai-governance-architect`** (downstream, level
  50) — receives the governance crosswalk (ch. 07); owns the
  control-library architecture across products.
- **`agentic-ai-engineer`** (peer, level 30) — the design doc
  for an agentic product has an additional "trajectory
  contract" surface this module does not expand on (it is a
  mod-110 topic); the review panel includes the agentic
  engineer when the system is an agent, which the chapter 03
  convening rule names.

Chapter 03 pins the five mandatory reviewers; chapter 07 pins
the two governance routes; chapter 05 pins the fine-tune seam;
chapter 06 pins the eval-engineer seam under an incident.

## The reader this module writes for

Two readers; the module writes for both:

1. **The context engineer who has shipped two or three
   product features and is about to be the senior IC on a
   team of three to six.** They need the template vocabulary
   to make the review ritual exist in a legible form,
   not as tribal knowledge.
2. **The context engineer who joined a team that already
   ships context-engineered features without rituals.**
   They need the artefacts to install *into an existing
   team* without boiling the ocean — which is why the
   module separates "design doc for a new feature" (greenfield)
   from "code-review policy retrofitted onto a shipping
   repo" (brownfield) and names the posture difference.

The module is not written for a lone context engineer on a
one-person team; the review rituals do not compose at that
scale. A lone IC reads the design-doc template for their own
clarity and skips the convening chapters; the module says so
explicitly.

## What ships from this chapter

- The altitude shift from mod-111 to mod-112, pinned as a
  three-altitudes picture (per-envelope, per-trace, per-
  program) so the chapter-02 template does not read as
  "another assembler module".
- The five artefacts the module produces, named once, so the
  reader has the deliverable list before they read any
  individual chapter.
- The three-question ownership template, extended to program
  scope (ship-safely, control-anchor, weights-change).
- The explicit "not teaching" boundaries so the module does
  not drift into program management, legal counsel, control-
  library architecture, hiring calibration, or career
  counselling.
- The seam map against the five cross-functional peers plus
  the two downstream routes, so later chapters can name a
  handoff without re-explaining it.

Chapter 02 picks up the design-doc template — the single most
load-bearing artefact in the module.

## Summary

- Mod-112 is the program altitude: per-team-per-quarter, not
  per-call or per-trace. The craft is turning mod-101..111
  engineering decisions into team-level invariants (review
  rituals, code-review gates, post-mortem drills, governance
  crosswalks) that survive context-engineer turnover.
- Five artefacts ship: the context design doc (ch. 02), the
  five-reviewer peer-review panel (ch. 03), the code-review
  policy for context changes (ch. 04), the context slice of
  the incident post-mortem (ch. 06), and the governance
  crosswalk + career positioning (ch. 07–08). Chapter 05
  threads the context-vs-fine-tune seam between them.
- The design doc comes before the assembler. The three
  mismatches a prose design doc catches that code review
  does not — slot collisions, retrieval-cache mismatches,
  memory-governance mismatches — are the module's standing
  justification.
- Ownership at program scope follows the same three-question
  template: ship-safely (context engineer owns), control-
  anchor (context engineer authors; `ai-risk-engineer` and
  `senior-ai-governance-architect` route), weights-change
  (`fine-tuning-engineer` owns, context engineer evidences).
- The module does not teach program management, legal
  counsel, control-library architecture, hiring calibration,
  or career counselling. The IC altitude cap is deliberate.
- Cross-functional seams: `prompt-engineer`, `rag-engineer`,
  `ai-eval-engineer`, `ai-risk-engineer`,
  `llm-application-developer` are the mandatory design-
  review panel; `fine-tuning-engineer` is the context-vs-
  weights seam; `senior-ai-governance-architect` is the
  control-library seam; `agentic-ai-engineer` joins when the
  product is agentic.
- The module writes for the IC becoming a senior IC on a
  small team, and for the IC retrofitting rituals into an
  already-shipping team. It is not written for a lone IC on
  a one-person team; the convening chapters say so.
