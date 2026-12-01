# Data Governance of the Context Pipeline

## Motivation

The security slices of mod-109 (chapters 02–06) answer "can an
adversary tamper with the bytes in the envelope?" The
governance slice answers two companion questions:

- **"Where did these bytes come from, and under what
  conditions were they allowed in?"** (provenance.)
- **"How long should they stay, and where is the record of
  their lifecycle?"** (retention + audit.)

These are not security questions in the narrow sense — the
threat model is not an adversary, it is the application *itself*
losing track of data lineage, consent scope, and retention
discipline. The failures are not injection and exfiltration;
they are compliance misses, legal exposure, and the kind of
silent data-handling error that becomes a headline incident
when a user realises their content was used in ways they did
not agree to.

This chapter ships four governance artefacts at the
context-engineer altitude:

1. **Source-provenance tag per retrieved document.**
2. **PII-aware memory writeback policy.**
3. **Retention windows per tier.**
4. **Audit-trail record shape.**

Chapter 08 anchors each of these to the regulatory and
framework language a design review will cite (EU AI Act Art.
10 and 15, NIST AI RMF MEASURE sub-categories, NIST AI 100-2
adversarial-ML taxonomy). Chapter 09 draws the boundary
between what a context engineer designs and what a
`ai-risk-engineer` or legal / privacy function owns.

## The posture, stated carefully

A context engineer owns the *technical design* of the
governance slice. They do not own:

- The *policy choices* the design enforces. "What counts as
  PII in our product?" "How long may long-term memory
  persist?" "Which sources may feed the retrieval index?" are
  product / legal / privacy / governance decisions. The
  context engineer installs mechanisms; the policies are
  authored by the function accountable for them.
- The *compliance programme* the design supports. The audit
  trail exists so that `ai-risk-engineer`, legal, and privacy
  can audit and attest. The context engineer does not run
  those attestations.
- The *regulatory interpretation* that justifies the design.
  Chapter 08 names the anchors; counsel reads them.

The posture: design the slice so that the policies, the
compliance programme, and the regulatory interpretation can be
done. The design is the enabler, not the enactment.

## Artefact 1 — Source-Provenance Tag per Retrieved Document

### Why it exists

Every chunk that enters the envelope was authored by someone,
ingested at some point, under some consent scope. When an
auditor asks "why did this chunk end up in that reply?", the
only defensible answer is one where the chunk's lineage is
machine-readable. Without that, the answer is a human
spelunking through logs; with it, the answer is a query.

Three recurring needs the tag serves:

- **LLM02 defence (chapter 02).** Chunks whose provenance is
  "public web crawl" get a lower trust tag and a different
  preamble framing than chunks whose provenance is "internal
  operator-managed documentation."
- **LLM08 defence (chapter 02).** Chunks whose provenance is
  unauthenticated at ingestion are candidates for removal or
  quarantine; the tag is what lets an incident investigation
  find them.
- **Consent + regulatory.** Chunks ingested under a specific
  user consent carry the consent identifier through the
  envelope; deletion of a user's data means deleting the
  chunks that trace to their consent.

### The schema

A recommended per-document provenance record. Fields the
schema should carry (customise field names and types to your
stack):

```yaml
# per-document provenance record — authored at ingest,
# carried through retrieval, materialised in the audit trail.

document_id: "doc-20251115-04fe9c21"       # stable id across versions
version: "v3"                              # bumped on any edit
source:
  type: "internal_kb"                      # one of a controlled vocabulary
  identifier: "kb-article-4018"
  uri: "https://kb.internal/articles/4018" # optional, for traceback
  authority: "operator_managed"            # operator_managed | user_uploaded | external_crawl | third_party_api
author:
  type: "operator"                         # operator | end_user | third_party | unknown
  identifier: "svc-account-42"             # anonymised user id if end_user
ingest:
  timestamp: "2025-11-15T14:03:00Z"
  pipeline: "kb-ingest-v2"
  content_sha256: "4fe9c21..."
  normalisation_applied: ["html_strip", "unicode_nfc", "invisible_stripped"]
consent:
  scope: "operator_product_use"            # consent record this ingest is authorised under
  consent_id: "consent-public-kb-2024-q1"  # link to the consent record
  retention_class: "standard"              # standard | user_data | sensitive | ephemeral
classifications:
  pii_detected: false                      # Presidio result at ingest
  llama_guard_flags: []                    # Llama Guard verdict at ingest
  trust_tag_default: "retrieved"           # which trust tag the assembler should apply
```

Design notes:

- **`authority`** is the field the chapter 04 trust-tag
  policy reads. It is coarser-grained than the full
  provenance record so it is cheap to evaluate at assembly
  time.
- **`consent_id`** is the hook to a separate consent store.
  Deleting a user's consent means deleting documents that
  carry that id; that join is what makes "right to erasure"
  operations tractable.
- **`content_sha256`** lets the audit trail record *which
  bytes* were in the envelope, not just "a document with
  this id was." Important when the document is versioned.
- **`normalisation_applied`** is the list of transforms
  applied at ingest. Chapter 03's hidden-injection defence
  relies on these; the audit trail records that they ran.

### Where it lives in the pipeline

- **Authored** at ingest (the ETL / crawler / upload pipeline
  that wrote the document to the index).
- **Carried** on the chunk record (every chunk of the
  document inherits the document's provenance; the chunk
  adds its own `chunk_id`, `position`, `chunking_pipeline`).
- **Read** by the assembler at render time (to decide the
  trust tag) and by the audit-trail writer at log time (to
  persist what was in context).

### Minimum defensible version

Not every application can ship the full schema on day one.
The minimum defensible version has three fields:

- `source.authority` (so trust tagging works).
- `consent.consent_id` (so erasure is possible).
- `ingest.content_sha256` (so audit can match exactly what was
  in context).

Everything else is additive.

## Artefact 2 — PII-aware Memory Writeback

### Why it exists

The memory slot (mod-104) is the one envelope slot where
*the application itself* creates content. User turns and
tool results arrive from outside; memory is written by the
application's own writeback policy, often in a loop that
summarises conversations and promotes salient facts to
long-term storage.

Without a PII-aware writeback, every conversation that
contains PII becomes a persistent record of that PII in the
memory store. On a later turn, the retrieval of that memory
re-introduces the PII into context. The LLM02 failure is now
persistent, not just transient.

### The policy shape

Three dispositions for a user turn (or a candidate memory
write) that contains PII. The product chooses which applies
by default, and allows override per class of PII.

- **Refuse.** The writeback simply does not happen. Content
  with high-sensitivity PII (national IDs, financial account
  numbers, medical content where the application is not a
  health application) defaults here.
- **Redact.** The write happens, but with PII entities
  replaced by placeholders. Presidio's anonymiser from
  chapter 06 is the implementation. Retrieval later reads
  the redacted form.
- **Summarise.** The write happens as a summary in which the
  PII entities are abstracted ("user mentioned their SSN"
  rather than "user said: my SSN is 123-45-6789"). This
  requires a summary pass and is the correct policy when
  the *fact that* PII was involved matters for the agent's
  future reasoning, but the *literal value* does not.

A recommended shape for the policy table:

```yaml
# memory-writeback-policy.yaml

default_disposition: redact

per_entity:
  US_SSN:            refuse
  CREDIT_CARD:       refuse
  PASSPORT_NUMBER:   refuse
  MEDICAL_RECORD_ID: refuse
  EMAIL_ADDRESS:     redact
  PHONE_NUMBER:      redact
  PERSON_NAME:       summarise      # "user mentioned a name"
  LOCATION:          summarise
  DATE_TIME:         pass_through   # dates are usually not PII in our context

per_memory_tier:
  working:                           # ephemeral, session-scoped
    override_default: null           # use the per-entity table
  episodic:                          # multi-session, per-user
    override_default: redact         # stricter than working
  semantic:                          # cross-user long-term
    override_default: refuse         # strictest; semantic memory should be impersonal
```

Notes:

- **Different memory tiers get different policies.** The
  mod-104 tier structure matters here: working memory within
  a session can tolerate more detail than semantic
  cross-user memory.
- **The default is explicit in the config.** No field
  without a policy; "default_disposition" is what applies
  when the per-entity table does not override.
- **The policy is versioned.** A change to the policy is a
  policy artefact, not a code artefact; the design-review
  template (mod-112) reads it.

### Where it lives

- **At the writeback step.** Before any user-turn content is
  written to long-term memory, the content passes the
  Presidio analyser; the policy table looks up each detected
  entity; the writeback disposition is applied.
- **Audited.** Every write records: what was written, what
  the original (unredacted) classification was, which policy
  rule fired, which detected entities were handled. The
  original content is *not* persisted alongside; the point
  is that we do not keep the unredacted form.

### What it does not solve

- **Business-sensitive non-PII.** Confidential project names,
  internal URLs, financial figures that are sensitive by
  policy but not PII by taxonomy. Custom Presidio
  recognisers can close some of this; the governance policy
  names the rest.
- **PII belonging to third parties.** The user says "my
  spouse's email is …" — the policy treats the email the
  same, but the consent model is different. Chapter 08's
  EU-AI-Act anchors point to the broader data-subject-rights
  framing.
- **Historical memory written before the policy.** A policy
  rolled out in Q2 does not retroactively redact Q1 writes;
  a separate migration is required. The migration is a
  governance-driven data-engineering task.

## Artefact 3 — Retention Windows per Tier

### Why it exists

Data retained longer than the operator's policy (or the
user's consent) is data at risk — risk of being read by a
future tool call, risk of being exfiltrated, risk of being
part of a compliance miss. Retention is the discipline of
*not keeping* data longer than needed.

The context-engineer job is to give each tier a retention
window the product and legal functions sign off on, and to
install the mechanism that enforces it.

### The policy shape

Retention per memory / cache tier:

```yaml
# retention-policy.yaml

tiers:

  working_memory:
    retention: "session"              # auto-cleared at session end
    cleanup: "on_session_close"

  conversation_log:
    retention: "90 days"              # product / legal signed
    cleanup: "daily cron: delete older than retention"
    user_erasure: "immediate"         # delete on user request, no delay

  episodic_memory:
    retention: "365 days"
    cleanup: "daily cron"
    user_erasure: "immediate"

  semantic_memory:
    retention: "indefinite"           # rare, needs strong justification
    cleanup: null
    user_erasure: "immediate"         # erase-by-consent-id

  prompt_cache:
    retention: "24 hours"             # cache TTL from mod-106
    cleanup: "TTL-driven"
    user_erasure: "n/a (ephemeral)"

  audit_trail:
    retention: "7 years"              # or whatever regulation requires
    cleanup: "yearly cron"
    user_erasure: "redaction, not deletion (retains record of existence)"
```

Two subtleties:

- **User erasure is a separate column from retention.**
  Erasure is an event-driven delete, not a time-driven one.
  The two cleanup mechanisms coexist.
- **The audit trail usually has a *longer* retention than
  the memory it audits.** This is deliberate: when memory is
  erased, the audit trail may need to carry a record *that
  the memory existed and was erased*, redacted to the
  minimum necessary content. The specifics are regulatory;
  counsel signs off.

### Where it lives

- A retention manifest in the repo.
- A cleanup job (cron, scheduler, or TTL-based store) per
  tier.
- A user-erasure endpoint that, given a user id or consent
  id, deletes all records joined on that id across tiers.

### Verification

The retention policy is not a design document; it is a
machine-enforced discipline. Verification shape:

- A test that exercises the cleanup job on a fixture tier
  and confirms records older than retention are gone.
- A test that exercises user erasure and confirms the join
  across tiers removed everything.
- An audit-trail test that confirms the redaction behaviour
  (the audit trail records the erasure without re-leaking
  the content).

The design review (mod-112) reads the verification coverage.

## Artefact 4 — Audit-Trail Record Shape

### Why it exists

When a post-incident investigation asks "what did the system
actually do?", the audit trail is what answers. A good
audit trail lets a peer reconstruct, for any production call:

- Which documents were in context (ids, versions, content
  hashes).
- Which tools were exposed.
- Which trust tags each slot carried.
- Which guardrails ran and what they returned.
- What the model generated (or a redacted representation of
  it, per retention policy).
- Which tool calls were executed, which were blocked by a
  gate, and why.
- Which consents were honoured.

Without this, incident response is archaeology. With this,
incident response is a query.

### The schema

A recommended audit record per production call. One record per
LLM call (not per user session — a session with 40 calls
produces 40 records):

```yaml
# audit-record.yaml — one per LLM call

call_id: "call-20251201-7f3c9a"
timestamp: "2025-12-01T12:30:00Z"
user:
  authenticated_id: "user-9b2a"        # stable id, no PII
  session_id: "sess-1e7d"
  tenant_id: "tenant-42"

envelope:
  system_preamble:
    version: "preamble-v12"             # id; the full text sits in a versioned store
    hash: "sha256:a1b2..."
  tools_exposed:
    - name: "search_kb"
      version: "v3"
      policy_rule: "answer_kb_question"
  retrieved_documents:
    - document_id: "doc-20251115-04fe9c21"
      version: "v3"
      chunk_ids: ["chunk-7", "chunk-12"]
      provenance_record_ref: "provenance-store/doc-20251115-04fe9c21"
      trust_tag: "retrieved"
      authority: "operator_managed"
  memory_items:
    - memory_id: "mem-8f3a"
      tier: "episodic"
      redacted: true                    # was ingress-redacted on write
  user_turn:
    content_hash: "sha256:..."          # not the raw content
    presidio_entities_detected: []

guardrails:
  input_rail:
    llama_guard_verdict: "safe"
    categories: []
  retrieval_rail:
    per_chunk_verdicts:
      chunk-7: "safe"
      chunk-12: "safe"
  output_rail:
    llama_guard_verdict: "safe"
    presidio_entities_redacted: ["EMAIL_ADDRESS"]
    guardrails_ai_validators_passed: true
  execution_rail:
    tool_calls_proposed: 1
    tool_calls_executed: 1
    tool_calls_blocked: 0

model:
  provider: "anthropic"
  model_id: "claude-sonnet-4-5"         # example
  temperature: 0
  response_content_hash: "sha256:..."   # not the raw content

tool_calls:
  - tool: "search_kb"
    arguments: { query: "<hash:...>" }
    argument_provenance_tags: ["user"]
    policy_decision: "allowed"
    executed: true
```

Design notes:

- **Content hashes, not content.** The audit trail records
  that *this exact bytestring was in context*, via a hash.
  The raw content lives in a separately-governed store with
  its own retention policy. This decouples audit retention
  from content retention.
- **Links to provenance and consent.** The audit trail
  carries *references* to provenance and consent records,
  not the records themselves.
- **One record per LLM call, aggregated by session where
  needed.** A per-session roll-up is derivable at query
  time; inverting is not.
- **Versioned preambles and tools.** The audit trail
  references the version; the version's full content lives
  in a versioned store.

### Where it lives

- Written synchronously or asynchronously (depending on
  product latency budget) by the orchestrator after each LLM
  call.
- Stored in a tamper-evident / append-only log appropriate
  for compliance retention.
- Queryable by investigators, co-signers, and regulators
  under the operator's data-handling policy.

### What a good audit record enables

Three canonical queries:

- *"Show me every call in the last 30 days where a tool call
  was blocked by the provenance gate."* — a security review
  reading.
- *"Show me every call that involved document
  doc-20251115-04fe9c21."* — an incident investigation
  starting from a document.
- *"Show me every call under consent consent-public-kb-
  2024-q1."* — a right-to-erasure verification.

The chapter 05 Phoenix traces are the engineering-grade
precursor to this audit trail; the audit trail is the
governance-grade persistence of the same information.

## The four artefacts, composed

Reading across the four:

- **Provenance** is set at ingest, carried through
  retrieval, read by the assembler, and materialised in the
  audit trail.
- **PII-aware writeback** is a policy applied at memory
  write, with its own classification record logged in the
  audit trail.
- **Retention** governs the lifecycle of memory, caches, and
  the audit trail itself.
- **Audit trail** records the lifecycle: what entered the
  envelope, under which classifications, with what
  guardrails fired, and with what effect.

The four together are what the chapter 08 anchors read
against; the chapter 09 handoff to `ai-risk-engineer` depends
on all four being in place.

## What is *not* in this chapter

- **Legal interpretation.** The chapter's artefacts are
  designed to *satisfy* regulatory anchors; it does not
  interpret what the regulations require. Counsel does that.
- **Consent-capture UX.** The consent record referenced in
  provenance is captured by a product flow; the context
  engineer consumes the id but does not design the UX.
- **Cross-service governance.** Data governance at the
  level of the product's broader data platform (data
  warehouses, training pipelines, offline analytics) is a
  data-governance / privacy-engineering function. The
  context pipeline is a subset; it reads policies the
  broader function authors.

## Preview of exercise 05

Exercise 05 ships:

- A per-document provenance tag schema for your target
  workload.
- A PII-aware memory-writeback policy table.
- A retention policy per tier.
- An audit-record schema.
- A chapter-08 cross-reference table (EU-AI-Act Art-10 /
  Art-15, NIST AI RMF MEASURE sub-categories, NIST AI 100-2
  attack types) showing which framework anchor each
  artefact satisfies.

## Summary

- Four governance artefacts at the context-engineer altitude:
  per-document source provenance, PII-aware memory
  writeback, retention windows per tier, audit-trail record
  shape.
- The context engineer owns the *design and implementation* of
  these; the policy choices they enforce, the compliance
  programme they support, and the regulatory interpretation
  they anchor to are owned by product, governance, and
  counsel.
- Provenance is machine-readable lineage: who authored it,
  under what consent, at what authority, with what ingest
  classification. It is the basis of trust tagging and
  erasure.
- PII-aware writeback has three dispositions (refuse, redact,
  summarise), chosen per entity type and per memory tier,
  authored in a versioned policy table, applied at write
  time.
- Retention is time-driven (per-tier windows) *and*
  event-driven (user erasure); both coexist; the audit
  trail has its own retention, usually longer than the
  content it audits.
- The audit trail records content hashes, not content;
  versioned references to preambles, tools, provenance, and
  consent; per-call guardrail results; per-call tool-call
  decisions. Three canonical queries demonstrate what it
  enables.

Chapter 08 anchors these four artefacts to the regulatory and
framework language a design review will cite: EU AI Act
Articles 10 and 15, NIST AI RMF MEASURE sub-categories, and
NIST AI 100-2 adversarial-ML taxonomy.
