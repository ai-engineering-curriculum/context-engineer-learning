# What This Module Ships

## The five deliverables

By the end of the exercises, the IC has produced five
concrete, committed artefacts that compose into the module's
contribution to the full track portfolio. All five are
anonymisable, dateable, and each is a specific artefact an
IC can carry into a hiring conversation or into their next
team.

```
┌──────────────────────────────────────────────────────────┐
│ 1. CONTEXT DESIGN DOC + FIVE-REVIEWER PANEL SIGN-OFF     │
│    (exercise 01)                                         │
│    One real design doc, filled against the ch. 02        │
│    template, run through a (real or simulated) ch. 03    │
│    panel with per-slot question sets answered, and a     │
│    §10 resolution log with at least one dissent or       │
│    open question on record.                              │
│                                                          │
│ 2. CODE-REVIEW POLICY FOR CONTEXT CHANGES                │
│    (exercise 02)                                         │
│    One policy.md in the ch. 04 shape, versioned, with    │
│    the decision tree and the four classification gates;  │
│    a worked example of three recent PRs classified       │
│    under the policy with gate outputs attached.          │
│                                                          │
│ 3. CONTEXT-VS-FINE-TUNE DECISION MEMO                    │
│    (exercise 03)                                         │
│    One memo in the ch. 05 shape, co-signed by a          │
│    (real or simulated) fine-tuning-engineer peer, with   │
│    all eight sections filled and an explicit             │
│    recommendation.                                       │
│                                                          │
│ 4. INCIDENT POST-MORTEM — CONTEXT SLICE                  │
│    (exercise 04)                                         │
│    One post-mortem in the ch. 06 three-field shape over  │
│    a real or synthesised regression, feeding a mod-111   │
│    ex. 04 fixture and at least one control-change PR.    │
│                                                          │
│ 5. GOVERNANCE CROSSWALK + CAREER-PORTFOLIO PLAN          │
│    (exercise 05 + exercise 06)                           │
│    One crosswalk in the ch. 07 shape listing at least    │
│    five controls with anchors and risk-register-row      │
│    pointers; one portfolio plan in the ch. 08 shape      │
│    listing the current artefact set and the gaps.        │
└──────────────────────────────────────────────────────────┘
```

Three readings:

- **The five artefacts compose, they don't substitute.** An
  IC who produces the post-mortem but not the design doc
  has an incomplete picture; the post-mortem is calibrated
  against a design doc that doesn't exist.
- **Each artefact has a chapter and an exercise.** No
  invention: the chapter is the template, the exercise is
  the commit. If an IC produces an artefact that doesn't
  match the chapter, the chapter is the ground truth.
- **The five artefacts are the IC's track-capstone input.**
  Project 103 composes them (and the mod-101..111
  artefacts) into one end-to-end context-engineering
  package. The mod-112 artefacts are the senior-IC-track
  slice of that project.

## The 14-hour pacing split

```
┌─────────────────────────────────────────────────────┐
│ reading all nine chapters (01..09)       ~2h        │
│ ex-01 design doc + panel run             3h         │
│ ex-02 code-review policy + worked ex     2h         │
│ ex-03 context-vs-FT memo                 2h         │
│ ex-04 incident post-mortem slice         2h         │
│ ex-05 governance crosswalk               2h         │
│ ex-06 portfolio plan                     1h         │
│                                          ─────      │
│                                          14h total │
└─────────────────────────────────────────────────────┘
```

Three notes:

- **Exercise 01 is the pacing anchor.** Three hours is
  achievable for a design doc *over an existing feature*
  the IC has shipped or has deep familiarity with. For a
  greenfield feature, three hours is the artefact; the
  product thinking that precedes it is additional time
  that this module does not account for.
- **Exercise 02 depends on an actual repo history.** The
  worked example requires three recent PRs to classify.
  Without a real repo, the IC synthesises; the exercise
  calls out the synthesis explicitly.
- **Exercises 05 and 06 are shorter but calendar-time-
  heavy.** The crosswalk requires routing to
  `ai-risk-engineer` and `senior-ai-governance-architect`,
  which in a real team is a conversation; the exercise
  allows for a simulated version when the team isn't yet
  there.

## Deferrals outward, restated

What this module does *not* ship, enumerated so the IC's
portfolio does not over-claim:

- **Not a product roadmap, sprint cadence, or OKR
  authorship.** The design doc covers one feature; a
  program covering many features at a product-roadmap
  altitude is engineering-manager / product-manager work.
- **Not a compliance attestation.** The crosswalk is a
  mapping; the attestation is counsel's. Mod-109 ch. 08
  and mod-112 ch. 07 posture apply.
- **Not a control-library architecture.** The crosswalk
  feeds into `senior-ai-governance-architect`'s control-
  library work; the shared library itself is owned
  one level above the IC.
- **Not a fine-tune.** The chapter-05 memo recommends;
  `fine-tuning-engineer` owns the fine-tune if it is
  warranted.
- **Not a red-team programme.** Mod-109 ch. 05 red-team
  CI is the context engineer's measurement; the broader
  programme is `ai-risk-engineer`'s (ch. 07).
- **Not a dashboard or alerting program.** Mod-111 ch. 07
  routes this to `ai-eval-engineer`.
- **Not a hiring loop or compensation benchmark.** Chapter
  08 is a market map for the IC, not a hiring playbook or
  a salary negotiation guide.

## Composing into project 103 (the capstone)

Project 103 (End-to-End Context Engineering Package for One
Production-Shape Agent) is the integration project for the
whole track. It takes the five mod-112 artefacts and
combines them with the mod-101..111 outputs into one
`/context-engineering-package/` deliverable. A brief preview
of how the mod-112 artefacts compose:

- The **design doc** (artefact 1) is the central document
  the whole package reads against.
- The **code-review policy** (artefact 2) is cited in the
  package's engineering-handoff section.
- The **context-vs-FT memo** (artefact 3) is the appendix
  documenting the weights-vs-envelope boundary decision.
- The **incident post-mortem** (artefact 4) is the
  simulated-incident-and-recovery section that the project
  101/102 scaffolding does not require but 103 expects.
- The **governance crosswalk** (artefact 5a) is the
  executive-summary two-page appendix that routes to
  `senior-ai-governance-architect` and anchors to RMF / EU
  AI Act.
- The **portfolio plan** (artefact 5b) is personal to the
  IC and not part of the project deliverable, but the
  project exercise leaves a trail that updates the plan.

The capstone is where the discipline composes. Mod-112's
job is to ensure the compositional artefacts exist at the
right altitude before the capstone starts.

## A short reading map for coming back to this module

The module's chapters are ordered for a linear first read.
On return visits, the IC may want to re-read a specific
chapter against a specific need:

- **About to write a new design doc?** Re-read ch. 02
  (template) and ch. 03 (panel).
- **About to argue a code-review classification?** Re-read
  ch. 04.
- **About to draft a context-vs-FT memo?** Re-read ch. 05.
- **An incident just happened?** Re-read ch. 06, then run
  mod-111 ch. 05 (envelope diff) and mod-111 ex. 04
  (fixture back-feed).
- **An audit or risk review is coming?** Re-read ch. 07
  and refresh the crosswalk.
- **A search is active?** Re-read ch. 08 and refresh the
  portfolio.
- **Onboarding a new context engineer onto the team?** Hand
  them this module's `README.md` and the five artefacts
  from exercises 01, 02, 04, and 05. They should be able to
  read all five and pick up the discipline without a
  walkthrough.

## Closing — what shipping this module means

The claim the whole track makes is that context engineering
is a craft worth a 260-hour curriculum because it is a
discipline that *scales*: the mod-101 slot inventory is
useful, the mod-111 replay-ready trace is useful, but the
mod-112 artefacts are what make the discipline *survive the
engineer*. A team that practises the ch. 03 panel, ships
under the ch. 04 policy, runs the ch. 06 post-mortem, and
maintains the ch. 07 crosswalk is a team whose context work
can be audited, inherited, grown, and defended. That is the
contribution of the program altitude.

The IC finishing this module is not a program manager.
They are an IC who can install the invariants a program
manager would otherwise have to improvise. That is the
level-30 specialist altitude, named explicitly.

## Summary

- Five concrete deliverables: context design doc + panel
  sign-off, code-review policy, context-vs-FT memo,
  incident post-mortem slice, governance crosswalk +
  portfolio plan.
- 14-hour pacing: ~2h reading, 3h exercise 01, 2h each
  for exercises 02–05, 1h exercise 06. Calendar time may
  exceed the hour count when real-peer sign-off is
  involved.
- Seven explicit deferrals: no product roadmap, no
  compliance attestation, no control-library architecture,
  no fine-tune, no red-team programme, no dashboard, no
  hiring playbook. Each routes to a named peer.
- The five artefacts compose into project 103, the
  track-capstone, as the senior-IC-slice of the full
  end-to-end package.
- A short reading map names which chapter to re-read for
  each recurring work-situation.
- The discipline's level-30 claim: an IC who finishes this
  module can install the invariants a program manager
  would otherwise improvise. The program altitude is the
  craft, not an admin layer.
