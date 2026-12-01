# Memory as a Context Slot

## Motivation

Mod-101 named twelve envelope slots. Slot 7 is **memory** — the state that
outlives any single call. Mod-102 shipped a typed assembler with an opening for
that slot, and mod-103 plugged retrieval behind slot 6. This module plugs
memory behind slot 7 and draws the same kind of contract around it that
mod-103 drew around retrieval.

Memory is tempting to treat as "just another retrieval source." It is not.
Retrieved documents are read-only corpus material produced by an upstream
pipeline. Memory is **read-write** state that your own application writes back,
scoped to a user or tenant, that must survive process restarts, that carries
governance obligations (retention windows, right-to-be-forgotten, PII),
and whose content affects every future call for the same subject. The
contract has to be sharper, and the ownership has to be yours.

This chapter sets up the slot-7 contract: what memory is in context terms, who
owns which part, how it differs from retrieval, and the typed interface the
rest of the module builds against.

## The two engineering surfaces

A memory-equipped application spans two surfaces that are easy to conflate:

```
┌──────────────── memory-engineer / data-engineer / platform ─────────────────┐
│  physical store (Postgres / Redis / vector DB) · schema · backups · indexes │
│  retention jobs · access control · audit log plumbing · DSR tooling         │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼   (CRUD + search API)
┌─────────────────── context-engineer (level 30, this track) ─────────────────┐
│  memory-tier taxonomy · promotion / demotion / eviction policy              │
│  what to write (signal vs. noise) · what to recall at request time          │
│  recalled-memory formatting into slot 7 · provenance tags on every write    │
│  retention / forget semantics as *policy over the store*                    │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                       envelope slot 7 bytes · the model · future calls
```

The store underneath memory is somebody else's job — usually a platform /
data-engineer team, or `rag-engineer` for the vector-indexed tier. The
*context-engineering* job is the layer above: deciding what counts as a
memory worth writing, what gets recalled, what tier it lives in, when it gets
summarised or evicted, and how it enters the envelope when it does.

This is the same shape as mod-103's seam against `rag-engineer`. The
question "is this a context-engineer decision or a platform decision" has
the same answer: **if it changes the bytes the model sees on this call, it is
yours.** If it is a serving / storage characteristic that is invisible to the
model, it is somebody else's.

## Memory vs. retrieval — three real differences

Why memory is not just another `Retriever`:

| Axis | Retrieval (slot 6, mod-103) | Memory (slot 7, this module) |
|---|---|---|
| **Direction** | Read-only. The app queries; the retriever returns. | Read-write. The app both *writes* and *recalls*. |
| **Source of truth** | A curated corpus — docs, tickets, code. Ingest is batch. | The application's own prior turns, tool results, and model-written summaries. Ingest is online. |
| **Scope** | Usually global or tenant-wide. | Usually user-scoped (per subject) or session-scoped (per conversation). |
| **Freshness pressure** | Mostly bounded by index refresh. | Every turn updates it; the "right value" changes continuously. |
| **Governance load** | License, source attribution, maybe freshness. | PII, retention, right-to-be-forgotten, user-scoping. Non-negotiable. |
| **Failure cost of a bad write** | Low — the index gets re-chunked next run. | High — a wrong "fact" about a user persists across sessions. |
| **Evaluation surface** | Context precision / recall / faithfulness-to-context (mod-108). | All of those, plus *write-side* evals: write-precision, recall of recent facts, promotion/demotion correctness. |

The last two rows are why chapter 06 exists and why the retention /
forget policy is a separate exercise. A retrieval source that silently returns
a wrong chunk is a bug; a memory layer that silently writes a wrong fact
about a user is a *persistent* bug that compounds across sessions.

## The slot-7 contract

Mod-103 made the retrieval contract concrete with a typed
`RetrievedChunk → RetrievedSlot` interface. Memory gets the symmetric
treatment — read-side *and* write-side:

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import Literal, Protocol

MemoryTier = Literal[
    "short_term",       # scratchpad / conversation buffer (ch. 03)
    "summary",          # rolling summarisation buffer (ch. 03, ch. 04)
    "episodic",         # event log — "on 2026-11-03 user did X" (ch. 03, ch. 05)
    "semantic",         # fact store — "user prefers metric units" (ch. 03, ch. 05)
    "procedural",       # how-to — "to answer refund Qs, call tool X first" (ch. 03)
]

@dataclass(frozen=True)
class Provenance:
    source_turn_id: str          # which conversation turn produced this
    written_at: datetime
    written_by: Literal["user", "assistant", "tool", "summariser", "operator"]
    confidence: float            # 0..1 — writer's self-rated confidence
    pii_class: Literal["none", "contact", "sensitive"] = "none"
    ttl_seconds: int | None = None   # retention clock (ch. 06); None = default tier TTL

@dataclass(frozen=True)
class MemoryRecord:
    id: str                      # stable id, usable as a citation key
    tier: MemoryTier
    subject_id: str              # user / tenant / session — who the record belongs to
    text: str                    # the recorded content
    embedding: list[float] | None = None     # populated for semantic / episodic tiers
    provenance: Provenance = field(default_factory=Provenance)
    tokens: int = 0              # pre-computed cost in the model's tokeniser

@dataclass(frozen=True)
class RecalledMemory:
    record: MemoryRecord
    recall_reason: Literal["recent", "semantic_hit", "pinned", "procedural_match"]
    recall_score: float

@dataclass(frozen=True)
class MemorySlot:
    recalled: list[RecalledMemory]       # what enters the envelope on this call
    rendered: str                        # the exact bytes the model will see
    tokens_used: int
    dropped: list[tuple[str, str]]       # (record_id, reason) — for replay/debug

class MemoryStore(Protocol):
    def write(self, record: MemoryRecord) -> None: ...
    def recall(
        self, subject_id: str, query: str, budget_tokens: int
    ) -> list[RecalledMemory]: ...
    def forget(self, subject_id: str, record_id: str | None = None) -> int: ...
    def promote(self, record_id: str, to_tier: MemoryTier) -> None: ...
```

Three things to notice about this interface, because the rest of the module
hangs off them:

1. **Every record has a provenance tag.** Who wrote it, when, with what
   confidence, with what PII class, with what TTL. Chapter 06 is largely about
   *using* those fields; writing them is non-negotiable on every tier.
2. **`subject_id` is separate from everything else.** User-scoped vs.
   tenant-scoped vs. session-scoped memory is not an afterthought — it is the
   partition key. Mix tenants in one subject and you have a data-leak incident.
3. **`forget(...)` is in the contract.** The store has to support erasure as a
   first-class operation, not a batch job. Right-to-be-forgotten and the GDPR
   data-subject-request flow require this (chapter 06).

`MemoryStore` is deliberately small. Concrete tier-specific stores (short-term
buffer, Mem0, Letta) implement this protocol with different internals; the
rest of the system talks to the protocol.

## The three ownership questions, for memory

Mod-103 chapter 01 offered three ownership questions. Memory takes the same
template:

1. **Does it change the bytes written to the store?** If yes, that is a
   write-policy decision — tier assignment, provenance tag, dedup, confidence
   gating. Context engineer owns it, with product input on "what is worth
   remembering." Chapter 03 formalises this.
2. **Does it change which records are recalled into the envelope on this
   call?** If yes, that is a read-policy decision — recency window, semantic
   search, pinned records, procedural match. Context engineer owns it.
   Chapters 04 and 05 are both aspects of this.
3. **Does it change the physical storage / schema / index / backup
   semantics?** If yes, that is a platform decision. Context engineer *writes
   the spec*, platform owns the implementation.

When a decision answers "yes" to both (1) and (3) — e.g., "we need a vector
index to support recall-by-semantic-hit for the semantic tier" — it is a
co-authored decision. The context engineer writes the contract (chapter 05
shape) and the platform (or `rag-engineer`) implements the index.

## Where slot 7 lives in the envelope

Slot 7 is *one* slot in mod-101's inventory, but it is not an isolated one.
The decisions in this module touch several neighbours:

- **Slot 1 (system prompt).** The system block contains the *instructions
  about memory* — "You have access to the following memories about the user."
  Chapter 04 and chapter 05 produce the companion system-slot wording.
- **Slot 5 (tool definitions).** When memory is exposed to the model as a
  tool (the MemGPT pattern, chapter 02; also Letta), those tools live in
  slot 5. Mod-105 picks up tool-definition craft at depth.
- **Slot 6 (retrieved documents).** Shares the "ranked list of text into the
  envelope" shape. Context precision / recall evals (mod-108) treat slot 6
  and slot 7 as sibling surfaces.
- **Slot 10 (metadata) and slot 12 (compression).** The provenance tag on
  every record is metadata; the summarisation buffer (chapter 04) is literally
  compression over slot 7.

A finished mod-104 deliverable can point at each of these neighbours and name
which chapter decides what.

## What the module is *not* teaching

Spelled out so you don't over-build:

- **Not a vector database.** The semantic tier uses one (chapter 05) but the
  DB is `rag-engineer`'s / platform's surface. We talk to it through
  `MemoryStore`.
- **Not production MLOps around the store.** Backups, replication, disaster
  recovery, blue/green index swaps — all platform.
- **Not a full GDPR / DPIA.** Chapter 06 writes the *policy* that a context
  engineer owns — retention windows, forget semantics, PII writeback gates,
  scoping — and marks the handoff to legal / privacy / `ai-risk-engineer` for
  the formal risk assessment. Mod-109 picks up governance at depth.
- **Not `agentic-ai-engineer`'s territory.** Agent-run state (plan, scratchpad
  across tool calls) is memory, but orchestrating multi-step runs is mod-110
  and the `agentic-ai-engineer` peer at depth.

Everything else — the taxonomy, the tier policy, the LangGraph short-term
layer, the Letta + Mem0 long-term layer, and the governance policy over the
whole lot — is on this module.

## The hand-off paragraph

The design-review one-liner, in the same shape as mod-103 chapter 01:

> "I will own the memory layer at the context slice: tier taxonomy (short-term,
> summary, episodic, semantic, procedural), write policy (what gets written,
> with what provenance tag, into which tier), read policy (what gets recalled
> into slot 7 and in what shape), promotion / demotion / eviction between
> tiers, retention and forget semantics as policy, and PII-aware writeback.
> Your side owns the physical store, schema, indexes, backups, and the audit
> log plumbing. Where the semantic tier needs a vector index, we co-own the
> spec and you own the index. Memory evaluation on the envelope side — write
> precision, recall-of-recent-facts, promotion correctness — is mine; store
> SLOs are yours."

If your platform peer cannot repeat that back, exercise 02 is not done.

## Summary

- Memory is slot 7 in the mod-101 envelope — read-write state that outlives
  the call, with a sharper contract than retrieval because of PII, scoping,
  and retention.
- The context engineer owns the *layer* — tier taxonomy, write/read policy,
  promotion/demotion/eviction, retention/forget semantics, formatting into
  the envelope. The platform owns the *store* — schema, indexes, backups.
- The typed interface is `MemoryRecord` + `RecalledMemory` + `MemorySlot` +
  `MemoryStore`. Every record carries a provenance tag, is scoped to a
  `subject_id`, and participates in `forget(...)` as a first-class operation.
- The three ownership questions are: does it change bytes written, does it
  change which records are recalled, does it change physical storage.
- The module is deliberately narrow — vector-DB internals, store MLOps, and
  full GDPR / DPIA defer out.

Chapter 02 picks up MemGPT (Packer et al. 2023) as the context-as-OS framing
and reproduces its virtual-context-management loop in minimal form against
this interface.
