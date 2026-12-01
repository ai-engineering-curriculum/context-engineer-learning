# exercise-05: RMF / EU AI Act Crosswalk for Context Controls

**Estimated effort:** 2 hours

## Objective

Produce **deliverable 5a** of mod-112: one governance
crosswalk in the chapter-07 shape, listing at least five
context-side controls with specific anchors to EU AI Act
articles, NIST AI RMF sub-categories, NIST AI 100-2 attack
classes, enterprise AI risk-register row pointers, and the
design-doc(s) implementing each control. Route at least one
control explicitly to `senior-ai-governance-architect`.

The crosswalk is the artefact an auditor, a counsel, an
`ai-risk-engineer`, or a `senior-ai-governance-architect`
reads to understand your team's context-side control
posture. A design doc tells someone what one feature does;
the crosswalk tells them what the team ships *across all
features*, anchored to the specific obligations their roles
care about.

## Prerequisites

- Chapter [`07-governance-crosswalk-and-routing.md`](../07-governance-crosswalk-and-routing.md)
  read start to finish — the crosswalk table shape, the
  four reading directions, the refresh cadence, the
  anti-patterns, and the not-attestation rule.
- Mod-109 ch. 07 (data governance of the context pipeline)
  and ch. 08 (regulatory and framework anchors) read —
  the specific anchor targets come from mod-109 ch. 08's
  mapping.
- Exercise 01 complete. The design doc's §8 security
  review's governance-anchors block is one of the direct
  inputs to the crosswalk.
- If possible, a second feature's design doc, or at least
  a credible sketch of a second feature's controls. The
  crosswalk's whole premise is that *controls are shared
  across features*; a single-feature crosswalk is a
  disguised design doc section.
- Access (or read access, or a conversation) with
  `ai-risk-engineer` for the risk-register-row pointers.
  If no actual risk register is accessible, synthesise
  (and label).
- Current references to the regulatory texts:
  - EU AI Act (Regulation (EU) 2024/1689) — Official
    Journal, Art. 10 and Art. 15.
  - NIST AI RMF 1.0 + the AI 600-1 Generative-AI Profile.
  - NIST AI 100-2 (2025 revision).
  Resources.md pins URLs; verify at your capture date.

## What to produce

```
notes/mod-112/
  crosswalk/
    crosswalk.md               # the ch. 07 table + header + routing
    citations.md               # the specific article / sub-category
                               # texts and URLs, with capture dates
    routing-tickets.md         # the one or more tickets routed to
                               # senior-ai-governance-architect
                               # and ai-risk-engineer
    writeup.md                 # one page: what the crosswalk covers,
                               # what it defers outward, next review
```

### `crosswalk.md` — the central artefact

Follows the ch. 07 shape exactly. One table, with a header
block above and a routing + refresh block below.

```
# <team or product area> context-engineering governance crosswalk

## Header
- team: <team or product area>
- version: v<N>
- last review: YYYY-MM-DD
- next review: YYYY-MM-DD   (+6 months from last)
- owner: <context engineer>
- co-signers:
    - ai-risk-engineer: <name or simulated>
    - senior-ai-governance-architect: <name or routed-ticket>

## Scope
one paragraph describing which features are in scope
(the feature from ex-01 is always in scope; name others)

## The table
| control | EU AI Act | NIST AI RMF | NIST AI 100-2 | risk register row | design docs implementing |
|---------|-----------|-------------|---------------|-------------------|--------------------------|
| control 1 | ... | ... | ... | RR-... | feat-A v<N>; feat-B v<N> |
| control 2 | ... | ... | ... | RR-... | feat-A v<N> |
| control 3 | ... | ... | ... | RR-... | ... |
| control 4 | ... | ... | ... | RR-... | ... |
| control 5 | ... | ... | ... | RR-... | ... |

(at minimum 5 rows; typical 8–12)

## Routing
### to senior-ai-governance-architect
- control <X>: <why routing> — ticket: <id or TBD>

### to ai-risk-engineer
- risk register row(s) that need creation / update:
  <RR-... or RR-new (description)>

## Refresh cadence
- scheduled: +6 months from last review
- event-driven: NIST RMF revision, EU AI Act implementing
  act publication, AI 100-2 revision, risk register schema
  change, new design doc with new control, post-mortem
  field-3 touching a row
- post-incident: any ch. 06 post-mortem whose field 3 names
  a control change refreshes the affected rows on T+10

## Changelog
- v<N> YYYY-MM-DD: initial version
```

### `citations.md` — specific anchor texts with URLs

A reader of the crosswalk must be able to resolve each
anchor to the specific text. This file is the resolution.

```
# citations for crosswalk v<N>
capture_date: YYYY-MM-DD

## EU AI Act
- Regulation (EU) 2024/1689 — Official Journal reference.
  URL: <OJ URL>, retrieved YYYY-MM-DD.
- Article 10 (Data and data governance). Paragraph references
  cited in the crosswalk:
  - Art. 10(3) quality criteria for training/validation/testing data
  - Art. 10(5) processing of special categories of personal data
  <!-- needs-research: verify paragraph numbering against
  the OJ text at your capture date. -->
- Article 15 (Accuracy, robustness, cybersecurity). Paragraphs
  cited:
  - Art. 15 robustness
  - Art. 15 cybersecurity (named attack types)
  <!-- needs-research: verify paragraph numbering and the
  specific attack types enumerated against OJ text. -->

## NIST AI RMF
- NIST AI Risk Management Framework 1.0, January 2023.
  URL: <NIST URL>, retrieved YYYY-MM-DD.
- Sub-categories cited in the crosswalk:
  - MEASURE (privacy, information integrity, security,
    resilience, suitable methods, adverse impacts)
  - MANAGE (risk response, feedback)
  - GOVERN (policies)
  <!-- needs-research: verify sub-category numbering at
  your capture date. -->
- AI 600-1 Generative-AI Profile, July 2024. URL: <NIST URL>.
  Categories cited: data privacy, confabulation,
  information security, value chain / component integration.

## NIST AI 100-2
- NIST AI 100-2 (2025 revision) — "Adversarial Machine
  Learning: A Taxonomy and Terminology of Attacks and
  Mitigations". URL: <NIST URL>.
  Attack classes cited: prompt injection (direct),
  prompt injection (indirect), data poisoning.
  <!-- needs-research: confirm the current SP designation
  and date of the latest revision. -->
```

### `routing-tickets.md` — the explicit routings

The crosswalk names routings; this file is the ticket log.
Even for simulated routings, the ticket shape is the record.

```
# routings from crosswalk v<N>

## routed to senior-ai-governance-architect (level 50)
### ticket <id or TBD>
- subject: "shared control library for context-side provenance tag"
- origin: crosswalk control <X>
- reason: control is implemented identically across feat-A
  and feat-B; candidate for a shared library version.
- what we are asking the architect to decide: is this
  library-shaped? if yes, who authors the shared version?
- state: TBD-not-filed | filed | in-progress | closed
- if simulated: mark as simulated and describe the stance
  taken.

## routed to ai-risk-engineer (level 25)
### ticket <id or TBD>
- subject: "RR-new: context-side trust-tag enforcement"
- origin: crosswalk control <Y>
- reason: no current risk register row captures the risk
  of trust-tag bypass across context-engineered features;
  request a new row.
- state: ...
```

### `writeup.md` — one page

Three sections:

1. **What the crosswalk covers.** One paragraph summarising
   which features, which anchors, and which routings.
2. **What the crosswalk explicitly defers outward.** A
   list of anchors the crosswalk *does not* cover with a
   one-sentence reason each — e.g., "bias audit: deferred
   to `ai-risk-engineer` + external auditor; mod-112 does
   not scope this". The deferrals are graded; a crosswalk
   claiming to cover everything is an anti-pattern.
3. **Next review.** When is the +6-month review? Are
   there event-driven triggers in flight? Which rows have
   the shortest shelf life (e.g., anchors citing
   as-yet-unpublished implementing acts)?

## Steps

1. **List the candidate controls.** Start from mod-109
   ch. 07's four artefacts (source-provenance, PII-aware
   writeback, retention, audit trail) + mod-109 ch. 04's
   envelope defences (trust tags, output guards,
   least-privilege tools) + mod-109 ch. 06's guardrail
   stack + mod-109 ch. 05's ASR measurement. That is
   typically eight to ten candidate rows; prune to the
   five-plus that *actually ship* in your ex-01 feature
   (and the second feature if in scope).
2. **For each control, name the anchors.** Lean on
   mod-109 ch. 08's mapping (which is the canonical
   source of anchor-to-control pairings) and specialise
   for your implementation. Cite article + paragraph (not
   just "Art. 10"); cite sub-category (not just
   "MEASURE").
3. **Fill the risk-register column.** If a row exists,
   point at it with its id. If no row exists, mark
   `RR-new (<description>)` and add a line to
   `routing-tickets.md` requesting the row.
4. **Fill the implementing design docs column.** At least
   `feat-A v<N>` (your ex-01 feature). If a second feature
   exists or is credibly sketched, add `feat-B v<N>`.
5. **Identify at least one routing to
   `senior-ai-governance-architect`.** The cleanest route
   is a control implemented identically across two
   features (candidate for shared library). If you have
   only one feature, synthesise a credible second feature
   whose control would reasonably share, and label as
   synthesised.
6. **Identify any risk-engineer routings.** Any
   `RR-new (...)` cell is a routing.
7. **Draft `citations.md`.** Every anchor in the crosswalk
   must appear with a specific paragraph or sub-category
   note and a URL + date. Unpinned citations are a hard
   fail.
8. **Write `writeup.md`.** Three sections: covers,
   defers, next review.
9. **Cross-reference.** Update ex-01's design doc §0
   depends_on with `crosswalk v<N>`; update ex-02's policy
   §0 with the same; update ex-04's post-mortem §Header
   if control changes touched crosswalk rows.
10. **Self-review against ch. 07's three anti-patterns.**
    Is any anchor broader than article-or-sub-category?
    Does the controls column name features instead of
    controls? Does every row route to someone, or do they
    all terminate at the context engineer?

## A reference scaffold

Not a solution. Numbers of rows and specific citations
are illustrative.

```markdown
# acme/support crosswalk v1.0

## Header
- team: acme/support
- version: v1.0
- last review: 2026-12-01
- next review: 2027-06-01
- owner: ce-X
- co-signers:
    - ai-risk-engineer: re-Y
    - senior-ai-governance-architect: TBD (routed below)

## Scope
Covers two features: support-triage-agent (feat-A v1.3)
and refund-recommender (feat-B v0.9). Both run on
claude-sonnet-4-5 under the support-triage design doc
pattern.

## The table

| control                        | EU AI Act                    | NIST AI RMF                              | NIST AI 100-2            | RR row  | implementing             |
|--------------------------------|------------------------------|------------------------------------------|--------------------------|---------|--------------------------|
| source-provenance tag          | Art. 10(3) data quality      | MEASURE (info integrity)                 | —                        | RR-012  | feat-A v1.3; feat-B v0.9 |
| PII-aware memory writeback     | Art. 10(5) special categories| MEASURE (privacy); AI 600-1 (data priv)  | —                        | RR-017  | feat-A v1.3              |
| retention windows per tier     | Art. 10 data governance      | GOVERN (policies)                        | —                        | RR-019  | feat-A v1.3; feat-B v0.9 |
| context-side audit trail       | Art. 15 lifecycle robustness | MEASURE (deployed perf); MANAGE (feedback) | reporting vocabulary | RR-004  | feat-A v1.3; feat-B v0.9 |
| trust-tagged context assembler | Art. 15 robustness + cyber   | MEASURE (security, resilience)           | prompt injection (indirect) | RR-new (description) | feat-A v1.3; feat-B v0.9 |
| least-privilege tool catalog   | Art. 15 cybersecurity        | MANAGE (risk response)                   | —                        | RR-025  | feat-A v1.3; feat-B v0.9 |
| output guardrail (Presidio+LG) | Art. 15 robustness           | MEASURE (adverse impacts)                | —                        | RR-025  | feat-A v1.3              |
| red-team ASR CI (mod-109 ch. 05) | Art. 15 accuracy / robustness | MEASURE (suitable methods)             | prompt injection (vocab) | RR-021  | feat-A v1.3              |

## Routing
### to senior-ai-governance-architect (level 50)
- control "trust-tagged context assembler" is implemented
  identically in feat-A v1.3 and feat-B v0.9 (same trust-
  tag enum, same enforcement point). Candidate for a
  shared control-library entry.
  ticket: GOV-2026-114 (filed 2026-11-30)

### to ai-risk-engineer (level 25)
- RR-new (description): "context-side trust-tag bypass
  risk" — requesting a new risk register row with a
  treatment pointer back to the 'trust-tagged context
  assembler' control.
  ticket: RISK-2026-087 (filed 2026-11-30)

## Refresh cadence
- scheduled: 2027-06-01
- event-driven: triggered by NIST AI 100-2 revision,
  EU AI Act implementing-act publication, risk register
  schema change, new design doc in-scope
- post-incident: post-mortem field-3 updates

## Changelog
- v1.0 2026-12-01 initial version
```

Illustrative. Your team's rows, anchors, and routings are
not these; verify every citation.

## What to read before touching the editor

- Chapter 07 of this module, start to finish.
- Mod-109 chapters 07 (data governance) and 08 (regulatory
  anchors). The specific anchors come from there.
- The current EU AI Act OJ text for Articles 10 and 15. The
  resources.md pin is a start; verify at capture date.
- NIST AI RMF 1.0 + AI 600-1 PDFs. The sub-categories you
  cite must be in the current framework version.
- NIST AI 100-2's current revision. The attack-class
  taxonomy you cite must match.
- Your ex-01 design doc's §8 governance-anchors block.
  This is where the mapping first lands; the crosswalk
  rolls it up across features.
- If you have access: the enterprise AI risk register.
  You need to know the real RR-row ids or to document the
  simulation faithfully.

## Acceptance criteria

- **At least five rows in the table**, each with a
  concrete control (not a feature name), at least one
  non-empty anchor column (EU AI Act / NIST AI RMF / AI
  100-2), a risk-register-row pointer (real id or
  `RR-new`), and at least one implementing design-doc id.
  Fewer rows is a hard fail.
- **Every anchor is specific**. EU AI Act anchors cite
  article + paragraph where the paragraph is load-bearing;
  "Art. 10 (data gov)" is acceptable, "the EU AI Act" is
  not. RMF anchors cite sub-category or function level,
  not just "NIST RMF". AI 100-2 anchors cite a specific
  attack class, not "AI 100-2".
- **Citations in `citations.md` resolve.** Every anchor in
  the crosswalk is cross-referenceable to a specific
  paragraph / sub-category text in `citations.md`, with
  URL + capture date.
- **At least one routing to `senior-ai-governance-
  architect`** is present, with a reason (typically
  shared-across-features, candidate for control library).
  Routing may be `TBD-not-filed` for the exercise but
  must name what it is for.
- **At least one risk-register routing** to
  `ai-risk-engineer` — either an existing row referenced
  or a new-row request filed. If the real risk register
  is unavailable, synthesise and label.
- **`writeup.md` covers / defers / next review** in three
  sections. The "defers" section is graded for honesty;
  silence on deferrals is the ch. 07 "no-routing"
  anti-pattern.
- **Three anti-patterns are not present.** Specifically:
  no anchor broader than article-or-sub-category; the
  controls column names controls (not features); every
  row routes to someone (RR, FT engineer, architect, or
  context engineer's own ownership).
- **Cross-references land** in ex-01's §0 depends_on and
  ex-02's policy header. The three artefacts cite each
  other.
- **The not-attestation posture is maintained.** The
  crosswalk anchors artefacts to obligations; nowhere
  does it claim "the team is compliant with Art. X".

## Stretch goals

- **Second feature's crosswalk integration.** If ex-01
  was for feat-A and a second feature exists, draft a
  mini-design-doc §8 for feat-B and integrate its
  governance anchors into the crosswalk. The shared-
  control-library routing becomes evidence-backed.
- **Risk-register row draft.** For the `RR-new` row(s),
  draft the actual row text (risk statement, inherent
  severity, treatment, residual). You are not the
  risk-register owner, but a well-drafted request is
  more likely to be accepted. File in `routing-tickets.md`.
- **Historical-anchor verification.** For one control
  (choose the most ambiguous), spend 20 minutes verifying
  the anchor against the live OJ text / NIST PDF. Record
  the verification in `citations.md` with the specific
  paragraph quoted (short, per fair-use norms). This is
  the audit-prep rehearsal.
- **Control-retirement dry run.** Pick a hypothetical
  retired feature (e.g., feat-C v0.5 never shipped).
  Strike through its row in the crosswalk with a
  resolution line (`removed 2026-11-30: feature not
  shipped, replaced by feat-A`). This is the ch. 07
  "deleted controls are struck, not removed" ritual.
- **Cross-track comparison.** Read
  `ai-risk-engineer-learning` or
  `senior-ai-governance-architect-learning` (if accessible)
  for their crosswalk / control-library expectations.
  Note the altitude gap between your artefact and theirs.
  Where is your routing to them most legible? Where is it
  most likely to be returned for re-work? Short paragraph.
