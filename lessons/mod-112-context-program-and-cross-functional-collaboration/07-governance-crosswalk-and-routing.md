# Governance Crosswalk and Routing

## Motivation — the artefact an audit asks for

Mod-109 chapter 08 did the hard work: it named the primary
regulatory and framework texts a context engineer cites (EU
AI Act Articles 10 / 15, NIST AI RMF 1.0 + AI 600-1, NIST
AI 100-2) and installed the posture — "cite accurately, do
not overreach; anchor artefacts to specific articles, let
counsel attest." That posture is the ground truth this
chapter extends.

What mod-109 ch. 08 did *not* do is name the artefact a
mod-112 context engineer ships *at the program altitude*. A
one-line "this slot anchors to Art. 10(3)" per-doc is a
design-doc artefact. The program-level artefact — the one a
compliance function, an auditor, a legal counsel, or a
`senior-ai-governance-architect` reads to understand the
team's context-side control posture across *all* its
features — is the **crosswalk**: a single document that, per
feature, per control, names (a) what the control is, (b)
which article / sub-category it anchors to, (c) which
risk-register row it rolls up into, and (d) which design
doc(s) implement it.

The crosswalk is not a compliance claim. It is a *mapping*
that a reader can use to answer "when the question is X,
which artefact answers it." That mapping is what makes the
mod-109 posture scale from one design doc to a team's
portfolio.

Three framings that justify this chapter's posture:

- **The context engineer authors the crosswalk; counsel
  attests; `ai-risk-engineer` owns the enterprise risk
  register; `senior-ai-governance-architect` owns the
  control-library architecture.** Four roles, four distinct
  deliverables. The chapter clarifies each line.
- **A crosswalk that drifts is worse than no crosswalk.**
  An out-of-date mapping sent into an audit creates
  liability. The chapter installs a refresh cadence and
  version pins so drift is detectable.
- **The crosswalk is the receipt that routes seams.** A
  row in the crosswalk that says "this control is routed
  to `senior-ai-governance-architect` for the control-
  library" is the record of a seam the context engineer
  has acknowledged and handed off, not an unowned risk.

## The crosswalk shape

The core artefact is one table. Each row is a *control*; the
columns are *anchors* and *references*.

```
┌─────────────────────────────────────────────────────────────────────┐
│ CONTEXT-ENGINEERING GOVERNANCE CROSSWALK                            │
│ team:       <team or product area>                                  │
│ version:    v<N>                                                    │
│ last review: YYYY-MM-DD                                             │
│ next review: YYYY-MM-DD   (+6 months default)                       │
│ owner:      <context engineer>                                      │
│ co-signers: <ai-risk-engineer>, <senior-ai-governance-architect>    │
└─────────────────────────────────────────────────────────────────────┘

| control                       | EU AI Act          | NIST AI RMF              | NIST AI 100-2         | risk register row | design docs implementing |
|-------------------------------|--------------------|--------------------------|-----------------------|-------------------|--------------------------|
| source-provenance tag         | Art. 10 (data gov) | MEASURE (info integrity) | —                     | RR-012            | feat-A v1.3; feat-B v0.9 |
| PII-aware memory writeback    | Art. 10(5)         | MEASURE (privacy);       | —                     | RR-017            | feat-A v1.3; feat-C v0.4 |
|                               |                    | AI 600-1 (data privacy)  |                       |                   |                          |
| retention windows per tier    | Art. 10            | GOVERN (policies)        | —                     | RR-019            | feat-A v1.3; feat-B v0.9 |
| audit-trail record            | Art. 15; Art. 10   | MEASURE (deployed perf); | reporting vocab       | RR-004            | feat-A v1.3; feat-B v0.9 |
|                               |                    | MANAGE (feedback)        |                       |                   |                          |
| trust-tagged context          | Art. 15            | MEASURE (security,       | prompt inj (indirect) | RR-021            | feat-A v1.3              |
|                               |                    | resilience)              |                       |                   |                          |
| least-privilege tools         | Art. 15            | MANAGE (risk response)   | —                     | RR-025            | feat-A v1.3; feat-C v0.4 |
| output-guard interception     | Art. 15            | MEASURE (adverse impact) | —                     | RR-025            | feat-A v1.3              |
| ASR measurement (red-team CI) | Art. 15            | MEASURE (suitable        | prompt inj (vocab)    | RR-021            | feat-A v1.3              |
|                               |                    | methods)                 |                       |                   |                          |
```

Three readings:

- **The table is the artefact.** Not a narrative wrapper, not
  an executive summary — the table. Narrative wrappers age;
  the table ages against specific reviews.
- **Column 5 (risk register row) is the roll-up.** The
  enterprise AI risk register is owned by
  `ai-risk-engineer` or the enterprise-risk function; the
  crosswalk's job is to point into it, not reproduce it.
  Each row in the crosswalk points to exactly one row in
  the risk register (or "RR-new" if the row does not yet
  exist and needs to be created).
- **Column 6 (design docs) is the per-feature pointer.** The
  context engineer's design docs implement these controls;
  the crosswalk lists which docs include which control.
  When a new feature ships, the crosswalk adds the design-
  doc id to the implementing column for each control the
  feature inherits.

## Reading the crosswalk from each direction

Four readers, four reading patterns:

### The auditor / counsel reads horizontally

> "Show me what your team does for EU AI Act Art. 10."

Answer: all rows with a non-empty EU AI Act column that
mentions Art. 10. The auditor reads the control, follows
column 6 to the design docs, and reads those sections for
the specific implementation.

### The `ai-risk-engineer` reads via the risk register

> "Which context-side controls roll into RR-021?"

Answer: all rows whose column-5 is RR-021 (in the example
above: trust-tagged context + ASR measurement). The risk
engineer uses this to know what they can assert when the
risk register asks "how is this risk treated."

### The `senior-ai-governance-architect` reads via the
control column

> "Does your team have a control for least-privilege
> tooling across all features?"

Answer: row "least-privilege tools." Column 6 tells the
architect which features have landed the control; a feature
missing from column 6 either does not need it (justify in
the design doc) or has a gap (open question).

### The context engineer reads via column 6

> "Which controls does `feat-A v1.3` implement?"

Answer: all rows with `feat-A v1.3` in column 6. The CE uses
this when they are drafting a new feature's design doc, to
know which controls their new doc needs to carry.

The four reading directions are what makes the single table
survive every audience. A separate artefact per audience
would drift; one table forces consistency.

## The three bodies of text, revisited

The crosswalk anchors into the texts mod-109 ch. 08 named.
Reiterated here only to the depth mod-112 needs.

### EU AI Act (Regulation (EU) 2024/1689)

Two articles the crosswalk anchors to most directly:

- **Article 10 — Data and data governance.** Applicable to
  high-risk AI systems. Topics: data design, collection,
  provenance, preparation, bias assessment, PII
  safeguards. The context-side controls that anchor here:
  source provenance, PII-aware memory writeback, retention
  windows, parts of the audit trail. Mod-109 ch. 08 has
  the full mapping.
- **Article 15 — Accuracy, robustness, cybersecurity.**
  Applicable to high-risk AI systems. Topics: accuracy
  metrics, robustness, resilience, resilience against
  third-party attacks, named attack types (data poisoning,
  adversarial examples, confidentiality attacks). The
  context-side controls that anchor here: trust tags,
  least-privilege tools, output guards, ASR measurement,
  the audit trail's lifecycle slice.

<!-- needs-research: confirm Art. 10 and Art. 15 paragraph
numbering and the specific attack categories enumerated in
the final Official Journal text at your capture date;
mod-109 ch. 08 holds the same note. -->

The crosswalk's rule for citing: **specific article and
paragraph where the Act is specific** ("Art. 10(3) quality
criteria"), **just the article where the paragraph is not
load-bearing** ("Art. 15 robustness"). Never just "EU AI
Act." Never just "the Act."

### NIST AI RMF 1.0 + AI 600-1

Four functions (GOVERN, MAP, MEASURE, MANAGE) and the
generative-AI profile. The crosswalk uses MEASURE and
MANAGE most; GOVERN sometimes (for retention policies and
overall posture); MAP rarely (that work is owned upstream of
the context engineer).

The crosswalk cites at **sub-category granularity when the
sub-category is specifically addressed** ("MEASURE 2.6
deployed-system performance"), and at **function level when
multiple sub-categories apply** ("MEASURE: suitable methods;
deployed performance; privacy").

<!-- needs-research: verify the current AI RMF sub-category
numbering scheme and the AI 600-1 risk categories at your
capture date; mod-109 ch. 08 anchors against the AI RMF 1.0
+ AI 600-1 (July 2024) numbering. -->

### NIST AI 100-2 — Adversarial-ML taxonomy

Used as a *vocabulary* column, not as a requirement column.
The crosswalk aligns red-team categories (ASR per class) with
the taxonomy's attack classes so a report using mod-109 ch. 05
ASR numbers is comparable to the broader security community.

<!-- needs-research: confirm the current NIST SP designation
and date of AI 100-2; mod-109 ch. 08 captures it as
AI 100-2e2025 (second expanded edition) — verify at your
capture date. -->

## The enterprise AI risk register — what it is and what it is not

The risk register is an **enterprise** artefact, not a
per-feature artefact. Each row describes a risk the
organisation accepts the responsibility of treating; each row
has:

- A unique id (RR-NNN).
- A risk statement.
- A severity / likelihood / inherent-risk rating.
- A treatment (which controls bring residual risk down).
- A residual-risk rating.
- An owner.
- A review cadence.

The context engineer does not own the risk register. The
`ai-risk-engineer` (peer, level 25, Governance family) owns
it at the program level; the context engineer *contributes
control evidence* that rolls up into specific rows.

Three rules for the context engineer's interaction with it:

- **Point at an RR row; do not create one unilaterally.**
  If the row exists, the crosswalk points at it. If the
  row does not exist, the context engineer opens a request
  to the `ai-risk-engineer` to create one; the crosswalk
  temporarily marks the cell `RR-new (<description>)` and
  tracks the request.
- **Residual-risk claims are not the context engineer's
  call.** A control reduces risk; by how much is a risk-
  engineer judgment informed by the control and the
  threat. The crosswalk provides evidence, not ratings.
- **Risk register changes do not route through the
  chapter-03 panel.** The risk register is the
  `ai-risk-engineer`'s artefact; changes to it go through
  their process. The crosswalk's RR-column update is a
  routing update, not a review.

## Routing to `senior-ai-governance-architect`

The senior governance architect (level 50, downstream) owns
the **control-library architecture** — the pattern that lets
*many teams* share controls so each team does not reinvent
the crosswalk. Two routing lines the chapter names:

- **Reusable controls route to the control library.** When
  the context engineer finds a control that two or more
  features implement identically, the control is a
  candidate for the shared library. The crosswalk opens a
  ticket to the architect; the architect decides whether
  the control is library-shaped and, if so, authors the
  shared version. The crosswalk then points at the shared
  version (library id) rather than the per-feature
  implementation.
- **Cross-team crosswalks route to the architect.** When
  two context-engineer teams each have crosswalks and the
  rows overlap, the architect is the one who decides
  whether they reconcile (same control, same anchor) or
  diverge intentionally. The context engineer does not
  negotiate cross-team reconciliation bilaterally; the
  routing is the control.

The architect does not read individual design docs; the
architect reads the crosswalk. That is why the crosswalk
exists.

## Routing to `ai-risk-engineer` at program scope

The risk engineer's program-level ownership includes three
things the crosswalk interacts with:

- **Risk-register maintenance.** Adding / updating rows,
  re-rating residual risk after a control change, archiving
  rows whose risk no longer applies. The crosswalk feeds
  this but does not drive it.
- **Red-team programme ownership.** Mod-109 ch. 05 named
  this as a routing; mod-112 restates it. The ASR row in
  the crosswalk is the context engineer's measurement, but
  the broader red-team programme (attack surface
  discovery, novel-attack research, counter-measure
  roadmap) is the risk engineer's.
- **Governance stakeholder communication.** Compliance
  reviews, audit preparation, counsel briefings. The
  crosswalk is the artefact the risk engineer carries into
  these rooms; the context engineer prepares the artefact,
  the risk engineer carries it.

## The refresh cadence

A crosswalk that drifts is worse than no crosswalk. The
chapter commits to a specific refresh ritual:

```
┌─────────────────────────────────────────────────────────┐
│ cadence  │ trigger                                      │
├──────────┼──────────────────────────────────────────────┤
│ T+6 mos  │ scheduled review; owner re-confirms all      │
│          │ anchors cite the current regulation / RMF    │
│          │ version; co-signers re-sign                  │
│          │                                              │
│ event-   │ any of:                                      │
│ driven   │   - NIST AI RMF revision                     │
│          │   - EU AI Act implementing act publication   │
│          │   - NIST AI 100-2 revision                   │
│          │   - risk register schema change              │
│          │   - new design doc shipping a new control    │
│          │   - post-mortem field-3 requiring crosswalk  │
│          │     update                                   │
│          │                                              │
│ post-    │ any post-mortem whose field 3 names a        │
│ incident │ control change that touches the crosswalk    │
│          │ refreshes the affected rows on the            │
│          │ post-mortem's T+10 wall                      │
└──────────┴──────────────────────────────────────────────┘
```

Three rules:

- **Every row has a review date.** Not just the artefact; the
  row. When a row has not been reviewed in 6 months, the
  cell is coloured in the crosswalk's status bar and the
  owner is nudged.
- **Framework-version citations include a date.** "EU AI
  Act (as adopted 2024-06-13)" is a citation that ages well;
  "the EU AI Act" is a citation that ages badly. The
  footnote on each row names the citation date.
- **Deleted controls are not removed; they are
  struck-through with a resolution.** A control that no
  longer applies (because the feature retired, because the
  anchor moved) is struck through with a note: `removed
  YYYY-MM-DD: <reason>, replaced by <row or routed>`.
  Audit trails prefer explicit removal records.

## Three crosswalk anti-patterns

Each is a specific finding a reviewer can name without
re-arguing:

1. **The "comprehensive gesture" crosswalk.** Every row
   anchors to "EU AI Act (general)" and "NIST AI RMF
   (all functions)." The crosswalk is lexically complete
   and semantically empty; an auditor cannot follow a row
   to a specific obligation. Fix: refuse any anchor broader
   than article-or-sub-category.
2. **The "feature-naming" crosswalk.** The controls column
   lists feature names ("support-triage-agent control") and
   the anchors apply to the features. This collapses the
   crosswalk back into a per-feature artefact; the whole
   point of the crosswalk is that the controls are
   *shared* across features. Fix: the controls column lists
   named controls (noun phrases that describe the
   mechanism), and column 6 maps features to controls.
3. **The "no-routing" crosswalk.** Every row terminates at
   the context engineer; nothing routes to
   `ai-risk-engineer` or `senior-ai-governance-architect`.
   Either the team has solved governance (highly unlikely)
   or the context engineer is absorbing unowned risk. Fix:
   expect at minimum the risk-register-row column and at
   least one row routed to the architect; absence is a
   smell.

## The "not-attestation" rule, one more time

The chapter closes with the same posture mod-109 ch. 08
installed, lifted to the program altitude:

> A context engineer anchors artefacts. Counsel attests
> compliance. `ai-risk-engineer` owns the enterprise risk
> register. `senior-ai-governance-architect` owns the
> control-library architecture. The context engineer's
> name goes on the crosswalk as author; the attestation
> signatures are not the context engineer's.

The most common error at this altitude is a crosswalk that
reads "our team complies with Art. 15." The crosswalk
should read "our team's controls X, Y, Z support the Art. 15
requirements for robustness and cybersecurity; counsel and
compliance attest." The posture is scope discipline, and it
is what makes the artefact usable without exposing the
engineer.

## Summary

- The crosswalk is the mod-112 program-level artefact that
  reconciles the mod-109 control shape with EU AI Act
  Articles 10 / 15, NIST AI RMF MEASURE / MANAGE sub-
  categories + AI 600-1, NIST AI 100-2, the enterprise AI
  risk register, and the implementing design docs.
- The core artefact is one table, read horizontally
  (by regulator / counsel), via risk-register column (by
  `ai-risk-engineer`), via control column (by
  `senior-ai-governance-architect`), or via feature column
  (by the context engineer drafting a new doc).
- Anchoring rule: cite at specific-article / specific-sub-
  category granularity; never "EU AI Act" or "NIST AI RMF"
  alone. Date every framework-version citation.
- Routing: context engineer authors; counsel attests;
  `ai-risk-engineer` owns the enterprise risk register and
  the red-team programme; `senior-ai-governance-architect`
  (level 50) owns the control-library architecture and
  cross-team reconciliation.
- Reusable controls across two or more features are the
  signal to route to the control-library architect. The
  crosswalk's RR-column points at the enterprise risk
  register; context engineer does not create rows
  unilaterally.
- Refresh cadence: T+6 month scheduled review; event-
  driven on framework revision, risk-register schema
  change, or new control; post-incident updates on the
  post-mortem T+10 wall.
- Three anti-patterns: comprehensive-gesture anchors,
  feature-naming the control column, no-routing. Each is
  a reviewer-citable finding.
- The not-attestation rule: anchor, do not attest. The
  crosswalk's value is scope discipline.

Chapter 08 picks up the career-and-market positioning: the
title variants, the IC signalling portfolio, and how a
context engineer makes the discipline legible in the 2026
hiring market.
