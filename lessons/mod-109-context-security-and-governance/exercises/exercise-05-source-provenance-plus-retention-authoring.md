# exercise-05: Source-Provenance + Retention Authoring

**Estimated effort:** 2 hours

## Objective

Author the **governance sheet** for your workload — the
deliverable-5 artefact mod-109 ch. 07 names, anchored to the
chapter-08 regulatory frameworks. Four sub-artefacts:

1. A **source-provenance tag schema** per retrieved document,
   fit for your workload's ingestion pipeline.
2. A **PII-aware memory-writeback policy** table, with
   per-entity and per-tier dispositions.
3. A **retention policy per tier**, including user erasure.
4. An **audit-trail record schema** for production calls.

Plus a **cross-reference table** that anchors each artefact
to the specific EU AI Act article / NIST AI RMF
sub-category / NIST AI 100-2 attack type that justifies its
design.

This exercise is the chapter-09 handoff artefact for the
compliance, privacy, and `ai-risk-engineer` functions. The
posture (chapter 08) is: **anchor, do not attest.** Your job
is to produce artefacts a reviewer can defend; the attestation
itself is counsel's.

## Prerequisites

- Chapters `07-data-governance-of-the-context-pipeline.md` and
  `08-regulatory-and-framework-anchors.md` read.
- Exercise 01 complete — the slot inventory names the
  retrieval sources, memory tiers, and tool surfaces this
  exercise authors policies for.
- Access to the workload's current data flows — enough to
  answer "what sources feed the retrieval index," "what
  memory tiers exist," "what gets logged today."
- Resources tab open on:
  - EU AI Act (Regulation (EU) 2024/1689) — Articles 10 + 15.
  - NIST AI RMF 1.0 + the AI 600-1 Generative-AI Profile.
  - NIST AI 100-2 (current revision; the 2025 edition is
    AI 100-2e2025).

## What to produce

```
notes/mod-109/
  governance-sheet/
    provenance-schema.yaml           # the per-document schema
    memory-writeback-policy.yaml     # the per-entity + per-tier table
    retention-policy.yaml            # the retention + erasure manifest
    audit-trail-schema.yaml          # the per-call record shape
    cross-reference.md               # the chapter-08 anchor table
    talk-back.md                     # the one-page review talk-back
    pins.yaml                        # versions + capture date + reviewer handles
```

## Content shape — each sub-artefact

### 1 — `provenance-schema.yaml`

Based on chapter 07 Section "The schema." Minimum fields
(must include): `source.authority`, `consent.consent_id`,
`ingest.content_sha256`. Full fields recommended: source
type / identifier / URI, author type / identifier, ingest
timestamp + pipeline id + normalisation list, consent
scope + id + retention class, classification results
(PII detected, Llama Guard flags), trust-tag default.

Workload-specific customisations expected: which authority
values apply (what the "operator_managed" vs
"user_uploaded" vs "external_crawl" split looks like for
you), which consent scopes exist (inherit from the product's
consent model), which normalisations are run.

### 2 — `memory-writeback-policy.yaml`

Based on chapter 07 Section "The policy shape." Three
dispositions (refuse / redact / summarise), default
disposition declared, per-entity override table,
per-memory-tier override. Policy is versioned: declare the
current version in the file.

Workload-specific customisations expected: the entity list
should match Presidio's shipped recognisers plus any
custom recognisers from exercise 04 stretch goals; the
tier list should match the workload's actual memory tiers
(not the generic working / episodic / semantic).

### 3 — `retention-policy.yaml`

Based on chapter 07 Section "Retention Windows per Tier."
Per-tier retention window, cleanup mechanism, user-erasure
policy. Audit-trail retention is a *separate* tier with its
own policy (usually longer than the content it audits).

Workload-specific customisations expected: the actual
tiers of your memory / cache / prompt-cache / conversation-
log; the regulation-driven retention cap for any sensitive
tier; the erasure SLA (how quickly after a user request
must deletion complete).

### 4 — `audit-trail-schema.yaml`

Based on chapter 07 Section "The schema" for audit. One
record per LLM call; content hashes not content;
references to versioned preamble / tool-def / provenance /
consent records; per-call guardrail verdicts; per-call tool-
call decisions.

Workload-specific customisations expected: the identifiers
for user / session / tenant that match your auth model;
the storage backend (append-only log, event store, SIEM);
retention aligned with `retention-policy.yaml`.

### 5 — `cross-reference.md`

A table with one row per artefact (and per chapter-04
defence), columns for EU AI Act article / paragraph, NIST
AI RMF sub-category, and NIST AI 100-2 attack type (where
applicable). The chapter 08 "A cross-reference table"
section is the template; fill in with the specific citation
*versions and dates* for your workload's capture window.

### 6 — `talk-back.md`

A one-page document that summarises the artefacts for a
design review. Structure:

- **Scope statement.** What envelope this governance sheet
  covers; what it does not.
- **The four artefacts in one paragraph each.**
- **The chapter-08 cross-reference table** (or a link to
  `cross-reference.md` if too long).
- **Open items routed to peers / counsel.** Specifically:
  the compliance classification of the workload (high-risk
  AI system under EU AI Act? out of EU AI Act scope?) is
  routed to counsel; the bias assessment that Art. 10
  requires is routed to `ai-risk-engineer`; the broader
  data-governance programme is routed.
- **Review-cycle request.** Who should review each
  artefact and by when.

## Steps

1. **Inventory the data flows.** For your workload:
   - List the retrieval sources with their authority
     classes.
   - List the memory tiers with their actual content
     policies.
   - List the tool results that may contain sensitive
     payloads.
2. **Author `provenance-schema.yaml`.** Start from the
   chapter-07 example; customise the authority values, the
   consent scopes, and the normalisation list.
3. **Author `memory-writeback-policy.yaml`.** Match the
   entity list to your Presidio deployment; set
   per-memory-tier overrides.
4. **Author `retention-policy.yaml`.** Walk every tier
   (memory, caches, logs, audit trail) and declare the
   retention window + cleanup + erasure policy.
5. **Author `audit-trail-schema.yaml`.** Declare the
   per-call record shape. Match the user / session /
   tenant identifier schema to your auth model.
6. **Author `cross-reference.md`.** Fill in the chapter-08
   table. For every citation, include the version /
   paragraph / sub-category + the capture date of the
   source page or publication.
7. **Author `talk-back.md`.** Keep it to one page.
8. **Author `pins.yaml`.**
9. **Review-cycle request.** Identify who should review
   each artefact and request the review.

## Reference shape — `pins.yaml`

```yaml
# pins.yaml

workload:
  name: "<workload>"
  repo_sha: "<sha>"
  capture_date: "2026-12-01"

regulatory:
  eu_ai_act:
    version: "Regulation (EU) 2024/1689"
    accessed_from: "EUR-Lex OJ L series"
    captured_at: "2026-12-01"
  nist_ai_rmf:
    version: "AI RMF 1.0 (NIST AI 100-1, January 2023)"
    generative_profile: "NIST AI 600-1 (July 2024)"
    captured_at: "2026-12-01"
  nist_ai_100_2:
    version: "AI 100-2e2025"              # verify at capture date
    captured_at: "2026-12-01"

reviewers:
  - role: "legal"
    identifier: "<handle>"
    scope: ["cross-reference.md", "talk-back.md"]
  - role: "privacy-engineering"
    identifier: "<handle>"
    scope: ["memory-writeback-policy.yaml", "retention-policy.yaml"]
  - role: "ai-risk-engineer"
    identifier: "<handle>"
    scope: ["all"]
  - role: "ai-infra-security"
    identifier: "<handle>"
    scope: ["provenance-schema.yaml", "audit-trail-schema.yaml"]

tool_versions:
  presidio_analyzer: "<ver>"
  presidio_anonymizer: "<ver>"
```

## Acceptance criteria

- All four YAML artefacts exist and are valid YAML. A
  reviewer can read each one top to bottom and name every
  field's purpose.
- `provenance-schema.yaml` includes, at minimum,
  `source.authority`, `consent.consent_id`, and
  `ingest.content_sha256`. Workload-specific authority
  values are enumerated (not just "operator_managed" —
  what does that mean for *you*?).
- `memory-writeback-policy.yaml` declares a default
  disposition, a per-entity override table with at least
  the standard Presidio entities, and per-memory-tier
  overrides for the tiers your workload actually uses.
- `retention-policy.yaml` names every tier of memory /
  cache / log that appears in the workload, with a window
  + cleanup mechanism + erasure policy for each. The
  audit-trail retention is a separate row.
- `audit-trail-schema.yaml` records content hashes, not
  content; versioned references to preamble and tools;
  guardrail per-call verdicts; tool-call per-call
  decisions.
- `cross-reference.md` cites specific paragraphs /
  sub-categories / attack types, not frameworks at the top
  level. Every citation has a version and a capture date.
- `talk-back.md` is **one page** (as rendered; ~500–700
  words). It names the scope, the four artefacts, the
  cross-reference, the routed-to-peers open items, and
  the review-cycle request.
- The talk-back does **not** claim compliance. "This design
  supports the requirements in Art. 10(3)" is the
  permitted claim shape; "This complies with Art. 10" is
  not.
- `pins.yaml` captures regulatory versions + capture
  dates, workload SHA, reviewer handles with scope, and
  tool versions.
- At least three artefacts cite the `ai-risk-engineer`
  peer, counsel, or `ai-infra-security` for an open item
  that is routed out of mod-109 scope. The routed items
  are specific (not "legal review" alone).

## Stretch goals

- **Right-to-erasure drill.** Execute a mock user-erasure
  request against your dev replica: given a user id, delete
  across memory tiers + caches + conversation log; verify
  the audit trail records the erasure (redaction, not
  content leak); measure the SLA. Add the drill script and
  its result to the sheet as `erasure-drill.md`.
- **Provenance coverage audit.** Run a query over your
  current retrieval index: what fraction of documents
  carries the full provenance schema? Where are the gaps?
  Produce a backfill plan. (Low coverage is expected on day
  one; a credible backfill plan is the deliverable.)
- **Audit-trail completeness audit.** For the last 100
  production-like calls in your dev environment, verify
  the audit trail is complete per the new schema. Note
  gaps where existing logs do not carry the required
  fields; produce a migration plan.
- **Second regulatory anchor.** Add one more framework
  anchor the workload's deployment context implicates
  (HIPAA for a US healthcare application; SOC 2 CC6 for
  B2B SaaS; ISO/IEC 42001 for an AI management system).
  Keep the anchor-not-attest discipline.
- **Design-review dry-run.** Walk the talk-back to a peer
  (ideally a privacy-engineer or `ai-risk-engineer`) in
  20 minutes. Note their first three questions. Those
  questions are the next round of refinement.
