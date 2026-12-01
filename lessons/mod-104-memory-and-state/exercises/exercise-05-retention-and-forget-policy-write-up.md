# exercise-05: Retention and Forget Policy

**Estimated effort:** 2 hours

## Objective

Author the chapter-06 memory policy for your feature — scope, PII-aware
write gate, retention windows, right-to-be-forgotten fan-out, audit-event
schema — and implement a working `forget_subject(subject_id)` that spans
every store the feature uses. Prove the fan-out with an end-to-end test
that asserts no trace of the subject survives in any store except the
audit log.

The deliverable is a policy document your legal / privacy / platform
peers can read, plus an implementation of that policy against the stores
you built in exercises 03 and 04.

## Prerequisites

- Chapter `06-what-not-to-remember.md` read.
- Exercise 02 complete — the typed tier policy from `memory/policy.py`.
- Exercise 03 complete — the LangGraph short-term + summarisation buffer
  with a persistent checkpointer.
- Exercise 04 complete — the long-term adapter (Letta or Mem0) wired
  into the graph.
- Access to the stores the graph uses — the checkpointer DB, the
  long-term store, and any auxiliary indexes (vector index, extracted
  consent table, etc.).

## What to produce

```
notes/mod-104/
  retention-and-forget-policy.md
memory/
  forget.py                       # the fan-out implementation
  audit.py                        # the audit-event shape and sink
tests/
  test_forget_fanout.py           # the end-to-end forget test
```

### `notes/mod-104/retention-and-forget-policy.md` — the policy document

Required sections, in this order:

1. **Scope.** What is a subject for this feature (user / session /
   tenant / shared group)? How is the subject_id formed? What *does
   not* share a subject_id?
2. **PII-aware write-gate table.** The chapter-06 table, filled in for
   this feature. One row per PII class (`none`, `contact`, `sensitive`,
   plus any feature-specific classes); one column per tier.
3. **Consent model.** How is consent recorded for contact-PII writes to
   persistent tiers? Where does the consent record live? Who can
   revoke it and what happens when they do?
4. **Retention-window table.** The chapter-06 table, filled in for this
   feature. One row per tier; the default TTL; the reason for that TTL
   or the pending-privacy-review flag.
5. **Legal-hold mechanism.** How is a hold applied to a record or a
   subject? Who can apply or release it? How does the expiration job
   respect it?
6. **Right-to-be-forgotten.**
   - The SLA class the system implements (eventually-consistent /
     synchronous-foreground / full-synchronous-including-backups).
   - The fan-out list: every store the feature touches that contains
     subject-keyed data.
   - What is intentionally *not* erased (regulatory audit log,
     anonymised rollups, tenant-owned procedural rules) and why.
   - The user-facing receipt format.
7. **Audit-event schema.** The exact fields emitted on every write and
   every forget. Include a worked example for each event type.
8. **Open seams and handoffs.** What the policy defers to legal /
   privacy / platform / `ai-risk-engineer` / mod-109 / mod-111.

Retention numbers (TTL values, SLA numbers) can be placeholders marked
`<!-- needs-research: pending privacy counsel review -->`. The
*structure* is what you own; the exact numbers are negotiated.

### `memory/audit.py` — the audit event

A typed audit event:

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import Literal, Protocol

EventKind = Literal["write", "forget", "promote", "demote", "evict", "deny"]

@dataclass(frozen=True)
class AuditEvent:
    event_id: str
    kind: EventKind
    timestamp: datetime
    actor: Literal["user", "assistant", "tool", "summariser", "operator", "retention_job"]
    subject_id_hash: str              # hash, not raw — RTBF-safe
    tier: str
    record_id: str | None
    correlation_id: str | None        # conversation turn id
    reason: str                       # policy reason, free text; no PII content

class AuditSink(Protocol):
    def emit(self, event: AuditEvent) -> None: ...
```

Provide a concrete `JsonlAuditSink` that writes to a file. Mod-111 will
pick up the production sink (OpenTelemetry, Langfuse, Phoenix, LangSmith).

### `memory/forget.py` — the fan-out

Implement `forget_subject(subject_id, *, dry_run: bool = False) ->
ForgetReceipt` that:

1. Deletes short-term + summary state from the LangGraph checkpointer
   (`checkpointer.delete_thread(thread_id=subject_id)` or equivalent).
2. Calls `long_term_store.forget(subject_id, record_id=None)`.
3. Deletes any auxiliary subject-keyed data — consent records, vector
   shards, learned classifier state, caches.
4. Emits an audit event per store with the deletion count.
5. Does *not* erase: audit log, anonymised rollups, tenant-owned
   procedural rules.
6. Returns a `ForgetReceipt` containing the subject hash, started_at,
   finished_at, per-store deletion counts, and the overall SLA
   classification (from the policy document).

In `dry_run=True` mode, enumerate what would be deleted without
mutating state. Tests use this to verify completeness without
destructive side effects.

### `tests/test_forget_fanout.py` — the end-to-end test

Required scenarios:

1. **Full forget, happy path.**
   - Set up a subject with: ≥ 3 turns of short-term + summary via the
     checkpointer, ≥ 2 semantic records, ≥ 1 procedural record, ≥ 5
     episodic records, 1 consent record.
   - Call `forget_subject(subject_id)`.
   - Assert every store returns empty for the subject on subsequent
     reads.
   - Assert `len(audit_log) >= 1` entries referencing the subject hash
     with `kind="forget"`.

2. **Partial store outage.** Simulate the long-term store raising on
   `forget`. Assert the fan-out captures the failure in the receipt and
   does not claim success. The checkpointer deletion still proceeds.
   (Policy decision: document whether this is partial-rollback or
   partial-forward in the writeup.)

3. **Dry run.** With `dry_run=True`, the enumeration is non-empty and
   the state after is unchanged.

4. **Scope boundary.** A second subject's state is untouched by a
   forget on the first subject (same kind of test as the
   `test_scope_leak.py` from exercise 04, mirrored for forget).

## Steps

1. Read chapter 06 end-to-end. Note which sections are feature-specific
   and which are lifted verbatim.
2. Open the policy writeup. Fill section 1 (scope) first — if it is
   not sharp, everything downstream drifts.
3. Fill the PII table (section 2) and the retention table (section 4)
   from your feature's data types. Where a value depends on legal
   counsel, flag with the HTML comment pattern above; do not invent
   numbers.
4. Author section 6 (RTBF) and section 7 (audit events). These are the
   inputs to the implementation.
5. Write `memory/audit.py` and `memory/forget.py` against the policy
   you just wrote.
6. Write and run `tests/test_forget_fanout.py`. Iterate on the fan-out
   until every scenario passes.
7. Review section 8 (open seams). File at least one handoff ticket to
   legal / privacy / `ai-risk-engineer` / mod-109.
8. Commit everything.

## Acceptance criteria

- `notes/mod-104/retention-and-forget-policy.md` contains all eight
  required sections, with no blank cells in the PII and retention
  tables.
- Numbers requiring privacy-counsel review are flagged with the
  `<!-- needs-research: ... -->` pattern rather than guessed.
- `memory/forget.py` implements `forget_subject(subject_id,
  dry_run=False) -> ForgetReceipt`, with the fan-out spanning (at
  minimum) the LangGraph checkpointer, the long-term store, and any
  auxiliary subject-keyed data the feature holds.
- `tests/test_forget_fanout.py` runs green on all four scenarios
  (happy path, partial outage, dry run, scope boundary).
- Every mutation in `forget.py` emits an `AuditEvent` through the
  `AuditSink`. A test reads the audit log and reconstructs the
  deletion sequence.
- At least one handoff open seam is named with a specific peer or
  module and a specific question.

## Stretch goals

- Instrument the retention job (not just forget): a scheduled task
  that scans each tier for records past their TTL and calls
  `forget(subject_id, record_id=...)`. Run it against seeded data in a
  test; verify it respects legal hold.
- Add a "consent revoked" event path: on revocation, every record that
  depended on the consent is demoted to episodic (per chapter 03's
  supersede-by-demotion pattern) and the consent record is marked
  revoked. Mod-109 will pick up revocation at depth; a minimal
  implementation now is cheap.
- Build a small CLI (`python -m memory.cli forget --subject-id=...`)
  that wraps `forget_subject` with dry-run by default and requires
  `--confirm` to mutate. Operator muscle.
- Compute the audit-event budget: at expected request volume, how much
  storage does the audit log consume per month? Name the retention
  policy for the audit log itself (meta-policy).
- Draft the equivalent policy for a tenant-scoped feature (as opposed
  to user-scoped) and compare the diffs. The structure should be
  portable; the specific gates and TTLs will differ.
- Author a one-page handoff note to `ai-risk-engineer` naming the
  specific RMF / EU AI Act / ISO 42001 controls this policy is the
  input for. Confirm with your `ai-risk-engineer` peer that the
  mapping is useful. (If no such peer exists, write the note anyway —
  it will matter the moment one arrives.)
