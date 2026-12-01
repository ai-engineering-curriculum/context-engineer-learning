# Career Positioning and the IC Signalling Portfolio

## Motivation — the discipline is young

The chapter's premise is that context engineering is a
discipline whose title did not exist as an industry hiring
category five years ago, is converging across several
near-synonyms in 2026, and is not yet carved into a single
stable job title. For an IC who has spent twelve modules
learning the craft, the practical question is: **how do I
make the work I do legible to a hiring manager who may use a
different word for it?**

Two framings this chapter commits to:

- **The title is a search term, not an identity.** The IC's
  work does not change if the recruiter calls it "LLM
  Context Engineer," "Applied AI Engineer with context
  framing," or "Member of Technical Staff — Context
  Engineering." The chapter lists the variants so the IC
  can map their work onto whichever listing is in front of
  them.
- **The portfolio is a signalling instrument, not a
  resume.** The two to five committed artefacts an IC
  shows — a design doc, a crosswalk, a post-mortem, an
  observability writeup — do more work than the bullet
  list. The chapter names the artefact set an IC should be
  able to produce from the module work in this track.

This chapter is written for the IC, not the hiring manager
(see ch. 01). A hiring manager reading it will find useful
calibration information but is not the intended reader. The
chapter is also not career counselling — it is a market map.

## The title variants, as of 2026

A context engineer at level 30 will encounter these variants
on listings. The list is not exhaustive and the market
continues to churn; verify specific titles against current
listings at your search date.

```
┌───────────────────────────────────┬──────────────────────────┐
│ listing title variant             │ typical scope cue        │
├───────────────────────────────────┼──────────────────────────┤
│ Context Engineer                  │ the most direct match;   │
│                                   │ growing in use, often    │
│                                   │ at frontier-model labs   │
│                                   │                          │
│ LLM Context Engineer              │ an elaborating variant;  │
│                                   │ same scope as above      │
│                                   │                          │
│ Agent Context Engineer            │ context engineering with │
│                                   │ an agent-first emphasis; │
│                                   │ includes mod-110 heavy   │
│                                   │                          │
│ Applied AI Engineer               │ broader scope than CE;   │
│   (context framing)               │ sometimes CE work is one │
│                                   │ slice; read the JD for   │
│                                   │ the context-specific     │
│                                   │ keywords                 │
│                                   │                          │
│ Member of Technical Staff —       │ MTS title at frontier    │
│   Context Engineering             │ model labs; often        │
│                                   │ level-range-ambiguous    │
│                                   │ and senior-leaning       │
│                                   │                          │
│ AI Engineer (prompt / context)    │ broader AI Engineer      │
│                                   │ title with a CE lean;    │
│                                   │ common at product cos    │
│                                   │                          │
│ Prompt Engineer                   │ overlapping but lower    │
│                                   │ scope; a CE applying     │
│                                   │ should ensure the JD     │
│                                   │ includes retrieval /     │
│                                   │ memory / tools / caching │
│                                   │ or they are applying for │
│                                   │ a prompt-only role       │
│                                   │                          │
│ RAG Engineer                      │ overlapping but with     │
│                                   │ different center of      │
│                                   │ gravity; read the JD for │
│                                   │ pipeline-vs-envelope     │
│                                   │ emphasis                 │
└───────────────────────────────────┴──────────────────────────┘
```

<!-- needs-research: the title taxonomy above reflects the
2026 market as observed in the track plan. Verify current
titles against listing boards (LinkedIn, Lever, Greenhouse,
Latent Space job board, Levels.fyi) at your search date; the
titles converge and fragment on ~12-month cycles. -->

Three readings:

- **The work is the same; the keyword is not.** An IC who
  rules out a listing because it says "Applied AI Engineer"
  instead of "Context Engineer" is filtering on the wrong
  signal. Read the JD; search for the envelope-touching
  responsibilities (retrieval contract, memory tier,
  tool-definition authoring, prompt caching, eval
  attribution, red-team on injection).
- **Lowest-scope titles ("Prompt Engineer") are a
  downgrade signal when they do not list envelope-wide
  responsibilities.** The CURRICULUM.md level map puts
  Prompt Engineer in the Workforce family at a lower
  level; taking a prompt-engineer title with context-
  engineer scope and pay is a route; taking a prompt-
  engineer title *without* context-engineer scope is a
  downgrade.
- **Highest-scope titles ("MTS — Context Engineering")
  may be level-ambiguous.** An MTS title is often not
  leveled on a public ladder; the compensation and
  scope need to be read against level 30 (hands-on
  engineering specialist) rather than assumed senior.
  Interview for scope, not for the title.

## What hiring managers actually read for

A hiring manager loading a stack of CE applications looks for
three signals, in roughly this order:

1. **Evidence the applicant has shipped a context
   envelope end-to-end.** Not "I know about prompt
   caching;" rather, "I designed and shipped the context
   envelope for <feature> including retrieval, memory,
   tool catalog, caching layout, and an eval gate; here is
   the design doc / commit range / anonymised writeup."
2. **Evidence the applicant has shipped the *invariants*
   at team scope.** A design-doc template they authored,
   a code-review policy they maintain, a post-mortem
   they ran, a crosswalk they wrote. These are mod-112
   artefacts and they distinguish a senior-IC-track
   candidate from a solo-craft candidate.
3. **Evidence the applicant has routed seams cleanly.**
   Context-vs-fine-tune collaboration, eval-engineer
   handoff, risk-engineer handoff. The ability to name
   what you own *and what you don't* is a leveling
   signal.

An applicant who can produce three artefacts, one per
signal, is legible without a resume. An applicant whose
resume lists 15 bullets but who cannot produce one
committed artefact is at a disadvantage against a
candidate who can produce one.

The portfolio exists to generate those artefacts.

## The IC signalling portfolio — the artefact set

The module's claim: completing this curriculum produces a
portfolio of **six to eight anonymisable artefacts** that
map one-to-one onto the signals above. The artefacts are:

```
┌──────────────────────────────────────────────────────────┐
│ ARTEFACT 1 — a slot inventory for one application        │
│   mod-101 ex. 01 shape; 1 page; the "I understand what   │
│   context is" baseline                                   │
├──────────────────────────────────────────────────────────┤
│ ARTEFACT 2 — a typed assembler for one application       │
│   mod-102 ex. 02 shape; code + 1-page writeup; the "I    │
│   understand assembly" baseline                          │
├──────────────────────────────────────────────────────────┤
│ ARTEFACT 3 — a retrieval contract + caching layout memo  │
│   mod-103 + mod-106 output; the "I understand the        │
│   last-mile and the economics" baseline                  │
├──────────────────────────────────────────────────────────┤
│ ARTEFACT 4 — an eval-gated CI pipeline writeup           │
│   mod-108 output; shows a dataset, metrics, a CI run,    │
│   a gate decision; the "I measure what I ship" baseline  │
├──────────────────────────────────────────────────────────┤
│ ARTEFACT 5 — a mod-111 replay-ready trace + fixture      │
│   back-feed; the "I can forensically reproduce           │
│   production" baseline                                   │
├──────────────────────────────────────────────────────────┤
│ ARTEFACT 6 — a full context design doc                   │
│   ch. 02 template; 6–10 pages; the senior-IC-track       │
│   artefact                                               │
├──────────────────────────────────────────────────────────┤
│ ARTEFACT 7 — a code-review policy for context changes    │
│   ch. 04 template; 1 page; the "I install invariants"    │
│   signal                                                 │
├──────────────────────────────────────────────────────────┤
│ ARTEFACT 8 — a governance crosswalk                      │
│   ch. 07 table; the "I can talk to risk and governance"  │
│   signal                                                 │
└──────────────────────────────────────────────────────────┘
```

Artefacts 1–5 are produced by mod-101 through mod-111
exercises and projects. Artefacts 6–8 are produced by this
module. An IC completing the full track has all eight.

Three rules for the portfolio:

- **Anonymisable is non-negotiable.** Every artefact must
  be scrubbed to the point an employer's lawyer is
  comfortable reading it. Mod-109's anonymisation posture
  applies (scrub identity, keep shape). A portfolio
  artefact that cites a specific customer's data, a
  specific internal tool name, or a specific unreleased
  product is a liability.
- **Per artefact, one page of accompanying writeup.** The
  writeup names (a) the problem the artefact addresses,
  (b) the one decision the artefact made that another
  engineer might not have, (c) the one thing the artefact
  taught you. Three short paragraphs. The writeup is what
  makes the artefact legible without live walkthrough.
- **Keep the portfolio current.** Each artefact has a
  capture date. Artefacts older than 18 months without a
  re-review are stale; either refresh or retire. The
  portfolio is a signal of current practice, not a museum.

## What each artefact signals, specifically

Named so the IC does not misread their own portfolio:

- **Artefact 1 (slot inventory)** signals vocabulary
  fluency. It is the lowest-ceiling artefact; without it,
  the applicant is not credible at level 30, but with only
  it they are at level 20.
- **Artefact 2 (assembler)** signals assembly craft.
  Shipping an actual Jinja / Pydantic / DSPy signature
  that other engineers can read is the difference between
  "I understand context engineering" and "I write context
  engineering." Target: code + a short trace output.
- **Artefact 3 (retrieval + caching)** signals integration
  across two sub-crafts. The common weakness among
  near-level-30 candidates is depth on retrieval *or*
  caching but not both; the composed artefact is the
  signal that the IC can hold both in their head at once.
- **Artefact 4 (eval gate)** signals metric literacy. The
  specific signal is "my change is measured against a
  dataset before it ships." Hiring managers at eval-mature
  orgs read this first.
- **Artefact 5 (replay + fixture)** signals observability
  craft. The specific signal is "I can turn a production
  bug into a permanent CI test." Hiring managers at
  larger orgs read this first.
- **Artefact 6 (design doc)** signals program altitude.
  This is the single artefact that separates "IC who ships
  features" from "senior IC who shapes the team's
  shipping." Several frontier labs and large-org teams
  consider it the must-have.
- **Artefact 7 (code-review policy)** signals the
  invariant-installer posture. Reads differently at small
  orgs (overkill) and large orgs (table stakes); calibrate
  which parts of the portfolio you lead with to the
  target.
- **Artefact 8 (crosswalk)** signals governance fluency.
  Reads differently at consumer product companies (nice-
  to-have) and regulated-sector / EU-market / government
  work (must-have). Again, calibrate.

Three more rules:

- **Lead with artefact 6 at frontier labs and large
  teams.** The design doc shows the altitude; the lower
  artefacts show the craft the design doc is informed by.
- **Lead with artefacts 4 and 5 at eval-mature orgs.**
  Measurement is the common language; a candidate who
  arrives with a CI pipeline and a fixture back-feed is
  pre-aligned with the team's priorities.
- **Lead with artefact 8 at regulated or
  governance-forward orgs.** The crosswalk is the single
  artefact that shows the candidate can speak to risk,
  counsel, and audit.

## Signalling the specialist altitude, not the generalist

A level-30 specialist is not an Applied AI generalist. The
chapter commits to a scope-discipline that the IC's
portfolio should reflect:

- **Not model training.** If the portfolio includes a
  model-training writeup, flag it as *collaboration*
  (ch. 05 memo) or *consumption* (used a fine-tuned model
  in an envelope), not as ownership. Claiming model-
  training ownership at a context-engineer altitude is a
  leveling error against `fine-tuning-engineer`.
- **Not the full retrieval pipeline.** If the portfolio
  includes an ingest + chunker + embedder + index +
  retriever + reranker writeup, flag it as *collaboration*
  (joint PR with `rag-engineer`) rather than ownership.
  The retrieval pipeline is `rag-engineer`'s craft; the
  last-mile (chunk formatting, top-k policy, citation
  scaffold) is the context engineer's.
- **Not the full eval harness.** If the portfolio includes
  judge-model calibration methodology or online-eval
  dashboards, flag as *collaboration* with
  `ai-eval-engineer`. The context engineer owns the
  context-shaped eval slice (precision, recall,
  faithfulness, sufficiency) and the fixture back-feed;
  the broader eval craft routes.
- **Not the agent framework.** If the portfolio includes
  agent-architecture design (planner / actor / reflection
  / replanning), flag as *collaboration* with
  `agentic-ai-engineer`. The context engineer owns the
  per-step envelope and the subagent-handoff context
  slice; the agent architecture routes.

The portfolio is stronger when it is *disciplined*. A
portfolio that claims everything shows no altitude. A
portfolio that owns the envelope and routes the rest shows a
level-30 specialist.

## Interview signals to listen for

An IC interviewing for a CE-shaped role should listen for
the following, which indicate the team is at the altitude
the role claims:

- **"We have a design-review ritual" + an actual example.**
  The team runs the chapter-03 ritual in some form, and
  can produce a (redacted) resolution log. If "we review
  informally in Slack" is the answer, the team is at
  chapter-03-not-yet-installed; the IC can offer that as
  their contribution.
- **"We have a mod-108-shape eval gate" + an actual CI
  example.** The team ships behind an eval gate rather
  than by vibe. If "we eval occasionally in a notebook" is
  the answer, the team is at chapter-04-not-yet-installed.
- **"We run post-mortems with a three-field context slice"
  + an actual example.** The team treats envelope
  regressions with a structured post-mortem. If "we write
  a Slack thread after an incident" is the answer, the
  team is at chapter-06-not-yet-installed.
- **"We have a crosswalk" or "we route governance to X"**
  + a named role. The team has a governance posture. If
  "we'll get to it later" is the answer, the IC should
  know whether their market is regulated (red flag) or
  not (yellow flag).
- **"We route to `ai-eval-engineer` / `rag-engineer` /
  `ai-risk-engineer`"** with named humans. The team has
  cross-functional discipline. If the CE role is expected
  to own all of retrieval, eval, and risk alone, the role
  is mis-scoped.

The interview is a two-way calibration. A candidate asking
these questions is signalling the altitude they can operate
at; the answers calibrate whether the team can support that
altitude.

## When to down-level (or up-level) during a search

Three cases the chapter names:

- **Down-level to Applied AI / Prompt Engineer for a
  deliberate reason.** A candidate may take a lower-level
  title to work on a product they want, at a team they
  want, with the plan to earn the context-engineer scope.
  Not unusual; name it to yourself explicitly so you do
  not end up locked into prompt-only work.
- **Up-level to MTS or senior CE when the work genuinely
  demands it.** If the role description includes
  cross-team ownership, the control-library architect
  routing, or the enterprise risk-register ownership,
  the work is at or above level 30 — check the
  compensation band and the actual scope in interviews.
- **Side-step to peer titles (`rag-engineer`,
  `ai-eval-engineer`, `agentic-ai-engineer`) when your
  portfolio tilts that way.** A context engineer whose
  portfolio is 60 % retrieval craft can and should apply
  to RAG-engineer roles; the ownership rule works both
  ways. The portfolio is the compass, not the title.

## What this chapter does not do

Spelled out at the altitude boundary:

- **Not compensation benchmarking.** Compensation bands
  for CE-adjacent roles vary by company, geography, and
  year. The chapter does not publish numbers; the IC uses
  Levels.fyi or equivalent current references, read
  against the role scope the chapter helps identify.
- **Not interview-question lists.** Interview question
  banks age in weeks. The chapter names signals to listen
  for and portfolio artefacts to lead with; question
  banks are the IC's responsibility to find at search
  time.
- **Not resume-writing coaching.** Resume shape is a
  generic career artefact; the chapter writes for an IC
  who already has a resume, and for whom the portfolio is
  the force multiplier.
- **Not networking advice.** Networking is a career skill;
  the chapter does not teach it. The portfolio is useful
  to networked introductions (a mutual sends an artefact,
  not a resume) but the networking itself is outside
  scope.

## Summary

- Context engineering is a 2026-era discipline whose title
  is converging across several near-synonyms; the IC's
  work does not change with the recruiter's keyword. Named
  variants: Context Engineer, LLM Context Engineer, Agent
  Context Engineer, Applied AI Engineer (context framing),
  MTS — Context Engineering, AI Engineer (prompt /
  context), Prompt Engineer (overlapping, lower scope),
  RAG Engineer (overlapping, different gravity).
- Hiring managers read for three signals: evidence of
  shipping a context envelope end-to-end, evidence of
  installing invariants at team scope, evidence of routing
  seams cleanly. One committed artefact per signal beats
  a long resume.
- The IC signalling portfolio is six to eight anonymisable
  artefacts drawn from the module exercises: slot
  inventory, assembler, retrieval + caching memo, eval-
  gated CI writeup, replay + fixture, design doc, code-
  review policy, governance crosswalk. Each has a
  one-page writeup naming the problem, decision, and
  learning.
- Lead with design doc at frontier labs and large teams;
  with eval gate + fixture at eval-mature orgs; with
  crosswalk at regulated / governance-forward orgs. The
  portfolio is compass; the title is a keyword.
- Signal the specialist altitude by routing — not owning —
  model training, full retrieval pipeline, full eval
  harness, agent architecture. A disciplined portfolio
  shows level-30 specialist; an everything-portfolio shows
  no altitude.
- Interview signals to listen for: design-review ritual,
  eval gate, post-mortem discipline, crosswalk or
  governance routing, named cross-functional peers. A
  mis-scoped role is one that expects the CE to own
  retrieval + eval + risk alone.
- Down-level, up-level, or side-step a search when the
  portfolio tilts that way or when the role scope
  genuinely demands it. Compensation / interview questions
  / resume / networking are out of scope.

Chapter 09 names what this module ships as deliverables and
closes the track.
