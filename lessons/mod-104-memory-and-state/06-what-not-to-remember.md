# What to *Not* Remember — Retention, Forget, PII, Scoping

## Motivation

Chapters 02–05 teach you to remember *more*. This chapter teaches you to
remember *less, deliberately*. Memory is the most governance-loaded surface
in the envelope. A retrieval source that returns a wrong chunk loses one
turn; a memory layer that writes the wrong "fact" about a user — or the
right fact in the wrong store — compounds across every future call, often
across every user if the scope is wrong.

The engineering decisions that keep memory honest live here: the retention
window, the right-to-be-forgotten path, the PII-aware write gate, the
distinction between user-scoped and tenant-scoped memory. None of them are
the full data-governance story — that is `ai-risk-engineer`'s craft and
mod-109's territory — but a context engineer owns the *policy over the
memory tiers* from chapter 03 and is accountable for the bytes slot 7
emits.

This chapter is the chapter-06 deliverable: a retention and forget policy
your legal / privacy / platform peers can read, and a mapping from that
policy to the chapter-01 interface.

## The regulatory frame, in one page

A context engineer is not legal counsel; the writeup is grounded in whichever
regulatory frame the application operates under. The three worth internalising
as the common denominator across jurisdictions:

- **GDPR (EU) 2016/679.** The data-subject rights under Chapter III —
  particularly **Article 17 (right to erasure / "right to be forgotten")**
  and **Article 25 (data protection by design and by default)** — are the
  directly load-bearing clauses for memory design. Article 5 principles
  (lawful / fair / transparent, purpose limitation, data minimisation,
  accuracy, storage limitation, integrity and confidentiality,
  accountability) set the tone.
  <https://gdpr-info.eu/>
- **NIST AI Risk Management Framework (AI RMF 1.0).** Govern-Map-Measure-
  Manage. "Manage 2.2" covers data used by the system including memory;
  "Map 4" covers risks from third parties. The crosswalk from a context-
  engineering memory policy into AI RMF controls is a mod-109 artefact; the
  memory-side policy this chapter asks for is the input to that crosswalk.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 100-2e2023 (AML taxonomy).** Explicit coverage of membership-
  inference and data-reconstruction attacks against ML systems — memory
  stores are a plump target for both.
  <https://csrc.nist.gov/publications/detail/sp/ai/100-2e2023/final>

Jurisdiction-specific equivalents (CCPA/CPRA, UK GDPR, LGPD, PIPEDA, PIPL,
APPI) have analogous erasure and minimisation requirements with different
details. The *structure* of the policy below is portable; the *numbers*
(retention windows, consent flows) are jurisdiction-specific and negotiated
with privacy counsel. Do not invent numbers in this chapter.

## The five policy pieces

A complete memory-side policy covers five things. The rest of this chapter
is one section per piece, with the chapter-01 interface mapping.

1. **Scoping.** Who does each memory belong to? User, session, tenant, or
   global? The partition key is a policy decision, not an implementation
   detail.
2. **PII-aware write gate.** Which content is allowed to be persisted, at
   which tier, under which consent regime?
3. **Retention windows.** How long does each tier keep a record before
   automatic eviction?
4. **Right-to-be-forgotten.** What does `forget(...)` actually do, and what
   gets left behind?
5. **Audit / replay.** Every write and every forget has to be reproducible
   from logs. Mod-111 picks this up at depth; chapter 06 names the surface.

## 1. Scoping — the partition key

The chapter-01 `MemoryRecord` has `subject_id` as a required field. The
policy decides what *subject* means. Four common choices:

| Scope | `subject_id` is | Example |
|---|---|---|
| **Session** | `session_id` (ephemeral) | Transactional chatbot where no cross-session memory is desired |
| **User** | `user_id` (end user) | Personal assistant, consumer chatbot — memory is *about this user* |
| **Tenant** | `tenant_id` (customer org) | Internal B2B tool — memory is *about this customer's business* |
| **Shared** (narrow) | A named group | Team-shared procedural memory within a workspace |

Two rules that are non-negotiable:

- **Every write and every read takes a `subject_id`.** No "global memory"
  calls exist in the interface. A write with a missing scope is an error,
  not a fallback to "global."
- **Scopes do not mix.** A user's memories do not enter the envelope on a
  different user's turn, even if they share a tenant. If the application
  requires cross-user team memory, it is a *separately scoped* record in a
  team / tenant subject, not a leaky query.

Concretely, in the chapter-01 interface:

```python
# BAD — scope is implicit
store.recall(query="user's preferred language", budget_tokens=500)

# GOOD — scope is explicit, type-enforced
store.recall(subject_id=f"user:{user_id}", query="preferred language", budget_tokens=500)
```

A linter / test that fails when a `recall` or `write` is called without an
explicit `subject_id` is worth building; most memory-incident postmortems
reduce to "we forgot the scope."

### Preview: mod-109

Mod-109 covers the *security* side of scoping — prompt-injection attempts
that try to persuade the agent to read or write memory for a different
subject, and the system-prompt / tool-schema defences against that. The
policy this chapter writes is the ground truth mod-109 defends.

## 2. PII-aware write gate

The chapter-01 `Provenance.pii_class` field has three defaults — `none`,
`contact`, `sensitive`. The policy decides which class is writable to which
tier, and under which consent.

A workable template, which your privacy counsel then fills in:

| PII class | Examples | Short-term | Summary | Episodic | Semantic | Procedural |
|---|---|---|---|---|---|---|
| **none** | Non-identifying content | ✔ | ✔ | ✔ | ✔ | ✔ |
| **contact** | Name, email, phone, address | ✔ | ✔ | ✔ (if logging user requires it) | ✔ *with consent* | ✘ |
| **sensitive** | Health, finance, credentials, biometrics, special categories under GDPR Art. 9 | ✔ for the turn only | ✘ | ✘ | ✘ | ✘ |

Three things the table encodes:

- **Sensitive PII is short-term-only.** It can appear in the current turn's
  message buffer because the user said it, but it does not get promoted
  into any persistent tier. The chapter 04 eviction loop drops it instead
  of archiving it.
- **Contact PII is writable to persistent tiers *with consent*.** The
  consent record itself is a separate memory with provenance ("user
  accepted memory of their address on 2026-10-11"). Writing contact PII
  without a corresponding consent record is a policy violation.
- **Procedural memory is never personal.** Procedural policies are rules
  about *how the agent behaves*, not facts about a specific person. If a
  rule reads like "for user Hana, do X," it is actually a semantic fact
  about Hana, not a procedure.

The gate lives in the semantic-write pipeline (chapter 05, `consider_semantic_write`).
In code:

```python
POLICY_ALLOWED = {
    "short_term":  {"none", "contact", "sensitive"},     # buffer is transient
    "summary":     {"none", "contact"},
    "episodic":    {"none", "contact"},
    "semantic":    {"none", "contact"},                  # + consent check
    "procedural":  {"none"},
}

def allowed_to_write(record: MemoryRecord, consent: ConsentRecord | None) -> bool:
    if record.provenance.pii_class not in POLICY_ALLOWED[record.tier]:
        return False
    if record.provenance.pii_class == "contact" and record.tier == "semantic":
        return consent is not None and consent.covers(record.text)
    return True
```

### Classifying PII — just enough

PII classification is not a context-engineering specialism. Use a
purpose-built classifier:

- **Presidio** (Microsoft) — open-source PII detection and anonymisation,
  wide language coverage, extensible with custom recognisers.
  <https://microsoft.github.io/presidio/>
- **Provider tooling** — OpenAI Moderation, Anthropic's safety-oriented
  guidance in long-context tips, Google Gemini safety settings.
- **Enterprise DLP** — if your organisation already runs a DLP layer, the
  memory write-gate calls into it. The context-engineering job is to
  *integrate*, not to classify.

The classifier choice is a mod-109 decision in detail; the fact that *a*
classifier sits in front of the write gate is non-negotiable.

## 3. Retention windows

Every persistent record has a TTL. The TTL is the single parameter that
distinguishes "memory" from "permanent archive." A reasonable *template*,
filled in with jurisdiction-specific numbers negotiated with privacy
counsel:

| Tier | Default TTL | Rationale |
|---|---|---|
| **short-term** | End of session | Transient by construction |
| **summary** | End of session, then promoted to episodic | Summary is lossy memory of short-term |
| **episodic** | 90 days (default) | Enough to answer "what happened last month?" without unbounded storage growth |
| **semantic** | Tied to subject lifetime | Memory about a user lives as long as the user exists in the system |
| **procedural** | Tied to policy version lifetime | Procedural rules live until they are deprecated |

The TTL is enforced two ways:

- **Record-level.** The `Provenance.ttl_seconds` field sets a per-record
  override. For example, an episodic event about a financial transaction
  might have a longer TTL for audit reasons.
- **Tier default.** When `ttl_seconds` is `None`, the tier default applies.

Expiration is a *job*, not a trigger: a periodic process scans each store
and calls `forget(...)` for records past their TTL. The job is platform-
owned; the policy and the TTL defaults are context-engineering-owned.

### The exception: legal hold

When a record is under legal hold — litigation, regulatory investigation —
expiration is suspended. The policy writeup names the hold mechanism (a
flag in the record's metadata) and the process for applying / releasing it.
This is a legal / privacy decision; the context-engineering job is to
*support* the hold in the schema and in the expiration job.

## 4. Right-to-be-forgotten

Under GDPR Article 17 and equivalent frameworks, users have the right to
request erasure of their personal data. The memory layer has to support
this, and the `MemoryStore.forget(...)` call from chapter 01 is the
interface for it.

Three questions the policy has to answer:

### What does `forget(user_id=...)` delete?

A complete erasure covers:

- All records in the short-term buffer for this subject (if not already
  evicted).
- All records in the summarisation buffer that were about this subject.
- All episodic records for this subject.
- All semantic records for this subject.
- Procedural records *that refer to this subject by id*. A general rule
  like "always confirm before issuing a refund" is not personal data and is
  not erased; a rule like "for user u-123, use gentle language" is
  personal data and is.

The full list is why `forget(...)` is a *fan-out*, not a single-store call:
short-term lives in the LangGraph checkpointer (chapter 04); summary lives
there too; episodic + semantic + procedural live in the long-term store
(chapter 05). All five have to be deleted.

A reference fan-out:

```python
def forget_subject(subject_id: str) -> ForgetReceipt:
    receipt = ForgetReceipt(subject_id=subject_id, started_at=now(), deletions=[])

    # 1. LangGraph checkpointer (short-term + summary, chapter 04)
    deleted = checkpointer.delete_thread(thread_id=subject_id)
    receipt.deletions.append(("checkpointer", deleted))

    # 2. Long-term store (episodic, semantic, procedural, chapter 05)
    deleted = long_term_store.forget(subject_id=subject_id, record_id=None)
    receipt.deletions.append(("long_term", deleted))

    # 3. Any derived indexes — vector shards, summary caches, learned
    #    classifier state keyed by this subject
    for aux in auxiliary_subject_stores:
        receipt.deletions.append((aux.name, aux.delete(subject_id)))

    receipt.finished_at = now()
    emit_audit_event(receipt)
    return receipt
```

### What does `forget(...)` *leave behind*?

Not everything should be erased on a forget call. Specifically:

- **Logs required for regulatory audit.** The fact *that* a forget event
  happened is retained, with just enough metadata (subject_id → anonymous
  id, timestamp, operator) to prove the erasure. This is required under
  Article 30 record-keeping obligations for many deployments.
- **Aggregated / anonymised statistics.** Non-attributable rollups are
  allowed to persist. But "anonymised" is a strong claim — the policy
  must name the anonymisation technique (k-anonymity, differential privacy,
  tokenisation) and whoever reviews this claim is not a context engineer.
- **Data the user did not create.** Procedural rules shared across a
  tenant are tenant property, not user property. Forgetting a user does
  not delete tenant procedures.

### How long does `forget(...)` take?

Policy decision. Three options, worst-to-best:

- **Eventually consistent** — the forget request is accepted, propagation
  through all stores and backups happens asynchronously, some stores may
  still contain the data for minutes or hours. Operationally cheap; legally
  risky without an explicit SLA.
- **Synchronous foreground erasure** — all primary stores confirm deletion
  before the user-visible receipt. Backup erasure is on a documented
  cadence (next backup cycle, typically 30 days).
- **Full synchronous erasure including backups** — operationally
  expensive; usually not required for GDPR compliance as long as backups
  roll over within a documented window.

The policy writeup names the choice and the SLA. Legal / privacy counsel
has the final word; the context-engineering job is to make the mechanism
*possible* and to write down which option the system actually implements.

## 5. Audit and replay

Every write and every forget emits an audit event. The event carries:

- Timestamp, actor (user / assistant / tool / operator / scheduled job).
- Subject_id (or an anonymised hash after a forget).
- Tier, record id.
- Reason / trigger (model inference, user statement, retention expiry,
  operator request).
- Correlation id back to the conversation turn.

Audit logs are append-only and themselves retained under their own policy
(usually longer than operational data). Mod-111 picks up the trace model
over this surface; this chapter's job is to name that the events must exist
and what minimum fields they carry.

A direct implication: **no memory write happens without an audit event**.
Including test-fixture writes. The uniform path is the defensible one.

## The write-up — exercise 05

The deliverable of exercise 05 is a policy document and a mapping to the
chapter-01 interface. The required sections are:

1. **Scope definition.** What is a "subject" for this feature? User,
   session, tenant, shared group?
2. **PII gate table.** A filled-in version of the table in section 2,
   adapted to this feature's data types.
3. **Retention window table.** A filled-in version of the table in
   section 3, with per-tier TTLs and any per-record overrides.
4. **Forget-path specification.** What `forget(subject_id)` deletes,
   what it leaves behind, the SLA, and the fan-out across stores for
   *this* feature.
5. **Audit-event schema.** The fields emitted on every write and every
   forget.
6. **Open seams and handoffs.** What this policy defers to legal /
   privacy / platform / `ai-risk-engineer`.

The point of the writeup is that it survives the context engineer leaving
the team. A new engineer should be able to read it and understand which
writes are allowed, how long memory lives, and what happens on a DSR.

## Pitfalls specific to this surface

- **Confusing "memory about the user" with "memory for the user."** A
  grocery assistant remembering "the user bought apples last week" is
  *about* the user; a tenant-wide summary "customers in this region
  prefer organic produce" is *for* the tenant. They have different scopes,
  different retention, different forget semantics.
- **Implicit global scope.** Any store accessor that allows a call without
  a `subject_id` will eventually be called that way, and the bug will
  be invisible. Make the argument required and type-checked.
- **Forgetting the LangGraph checkpointer in `forget(...)`.** Short-term
  state is personal data too. If `forget(...)` only hits the long-term
  store, every active session table still has the data.
- **Logging PII in the audit event body.** The audit event contains
  record *ids* and metadata, not record *contents*. Sensitive content in
  audit logs defeats the purpose of the gate.
- **Writing consent as a slot-7 content string.** Consent is a data
  record with a schema (version of the consent, scope, timestamp,
  revocation path), not a sentence in semantic memory. Model it
  separately.
- **"Procedural memory" that encodes personal preferences.** Procedural
  is for policies, not people. A personal preference belongs in semantic
  memory, where the retention policy applies.
- **Soft-delete that leaves the content searchable.** `forget(...)`
  removes the content *and* the embedding *and* the vector index entry.
  A soft-delete that only unlinks from the index while leaving the row
  in the primary store is not erasure.

## What is deferred to mod-109 and `ai-risk-engineer`

The policy in this chapter is the *context-engineering surface* of
governance. Three things are not here, and they are not shortcuts to skip:

- **The full DPIA.** A Data Protection Impact Assessment is required under
  GDPR Article 35 for high-risk processing and under analogous regimes.
  The context-engineering memory policy is one input; the full DPIA is a
  privacy / legal artefact.
- **The threat-model for prompt-injection against memory.** An injected
  instruction that tries to get the agent to write or recall across
  subjects is a security issue. Mod-109 covers the defences; the memory
  policy is what mod-109's controls are implemented *against*.
- **The risk register entry.** `ai-risk-engineer` (peer, level 25) owns
  the risk-register / control-library mapping from this policy to higher-
  level governance objects (RMF, EU AI Act, ISO 42001). The memory policy
  is an input; the register entry is their craft.

Point at these three artefacts explicitly in the exercise 05 writeup.

## Summary

- Memory is the most governance-loaded surface in the envelope. A
  context-engineering memory policy covers scoping, PII-aware write
  gates, retention windows, right-to-be-forgotten, and audit / replay.
- Scope is enforced at the type level — every write and every read
  takes a `subject_id`. No implicit globals. Scopes do not mix.
- PII class gates tier eligibility. Sensitive PII is short-term-only.
  Contact PII to persistent tiers requires consent. Procedural memory
  is not personal data.
- Retention windows are per-tier defaults with per-record overrides.
  Legal hold suspends expiration. Expiration is a job, not a trigger.
- `forget(subject_id)` is a fan-out across short-term, summary,
  episodic, semantic, and subject-specific procedural records.
  Aggregated non-attributable statistics and regulatory audit logs are
  retained.
- Every write and every forget emits an audit event. No write happens
  without one, including tests.
- The full DPIA, prompt-injection threat model, and risk-register
  mapping defer to legal, mod-109, and `ai-risk-engineer`. Point at them
  from the writeup; do not skip them.

Chapter 07 names the five deliverables of the module and the quality bar
they clear.
