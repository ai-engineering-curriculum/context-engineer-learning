# Long-Term Memory with Letta and Mem0

## Motivation

Short-term and the summarisation buffer (chapter 04) keep the current
conversation coherent. They do not survive a tier change on their own and
they do not cross sessions. The long-term tiers — episodic, semantic, and
procedural (chapter 03) — are where cross-session continuity lives: "the
user's name is Hana," "we tried refund path A yesterday and it failed,"
"when a user asks about shipping, quote the tracking link first."

Two open-source systems lead on this surface right now:

- **Letta** (née MemGPT). The direct descendant of the chapter-02 paper. It
  bundles the virtual-context-management loop, the four tiers it names
  (FIFO / working / recall / archival), the memory tools exposed to the
  model, and a server + Python client + REST API.
- **Mem0.** An opinionated fact-extraction and recall pipeline, framework-
  agnostic. Its central move is a *fact-extraction pipeline* that takes a
  conversation turn, uses an LLM to decide whether a fact should be
  remembered, searches for existing related memories, and emits an
  ADD / UPDATE / DELETE / NOOP decision.

They solve overlapping but distinct problems. Letta is "give me a full
stateful agent with MemGPT-shaped memory and tools" — a whole runtime.
Mem0 is "give me a pipeline that decides *what to remember* from a stream
of turns, over any store I choose" — a layer you drop in. A production
system often uses both: Letta for the main loop, Mem0 for the fact-extraction
pipeline, or vice versa.

This chapter is at the depth a context engineer needs — enough to wire
either behind the `MemoryStore` protocol from chapter 01 and to defend the
choice. The authoritative specs live on each project's docs; `resources.md`
has the links.

## Letta

### The one-page shape

- **Server + client model.** Letta runs as a server (self-hosted or managed
  at app.letta.com). Agents live in the server with persistent state; a
  Python / REST client manipulates them.
- **Agent state is first-class.** An agent has an id; its full state —
  main-context blocks, message history, archival memory — is stored in the
  server's database and survives restart. You do not pass conversation
  history on every call; you call `agent.messages.create(...)` on an
  existing agent.
- **MemGPT loop.** The chapter-02 control loop is built in. Working-context
  `persona` and `human` blocks are editable by the model via
  `core_memory_append` / `core_memory_replace`. Archival memory is written
  via `archival_memory_insert`; recalled via `archival_memory_search`.
  Conversation history is searchable via `conversation_search`.
- **Tools and blocks are editable from the outside too.** An operator can
  pre-populate working-context blocks (procedural memory!), install custom
  tools, change the system prompt, or edit archival memory directly through
  the client. The model sees the change on its next turn.

### The handoff to the chapter-01 interface

Letta's tiers map to the chapter-01 `MemoryTier`:

| Letta surface | Chapter-01 tier |
|---|---|
| FIFO queue (main context) | `short_term` |
| Working-context blocks (`persona`, `human`, custom) | `summary` *and* `procedural` (depends on the block's role) |
| Recall storage (conversation history, auto-indexed) | `episodic` |
| Archival memory | `semantic` |

A thin adapter — the pattern exercise 04 asks you to write — looks like:

```python
# memory/letta_store.py
from letta_client import Letta
from datetime import datetime, UTC

from retrieval.types import MemoryStore, MemoryRecord, RecalledMemory, Provenance

class LettaMemoryStore(MemoryStore):
    def __init__(self, client: Letta, agent_id_by_subject: dict[str, str]):
        self.client = client
        self.agent_id_by_subject = agent_id_by_subject   # subject_id → Letta agent_id

    def write(self, record: MemoryRecord) -> None:
        agent_id = self.agent_id_by_subject[record.subject_id]
        if record.tier == "semantic":
            self.client.agents.archival_memory.create(
                agent_id=agent_id,
                text=self._with_provenance(record),
            )
        elif record.tier == "procedural":
            # Procedural memory → a named working-context block
            self.client.agents.core_memory.blocks.create(
                agent_id=agent_id,
                label=f"procedure:{record.id}",
                value=record.text,
            )
        elif record.tier == "episodic":
            # Letta auto-populates recall storage from conversation history;
            # explicit episodic writes go through archival_memory with a tier tag.
            self.client.agents.archival_memory.create(
                agent_id=agent_id,
                text="[episodic] " + self._with_provenance(record),
            )
        else:
            raise ValueError(f"Letta store does not accept writes for tier={record.tier}")

    def recall(self, subject_id: str, query: str, budget_tokens: int) -> list[RecalledMemory]:
        agent_id = self.agent_id_by_subject[subject_id]
        hits = self.client.agents.archival_memory.search(agent_id=agent_id, query=query, limit=20)
        return [self._to_recalled(h) for h in hits]      # trimmed to budget by caller

    def forget(self, subject_id: str, record_id: str | None = None) -> int:
        agent_id = self.agent_id_by_subject[subject_id]
        if record_id is None:
            # Full RTBF (chapter 06) — delete the whole agent.
            self.client.agents.delete(agent_id=agent_id)
            return 1
        return self.client.agents.archival_memory.delete(agent_id=agent_id, memory_id=record_id)

    def _with_provenance(self, r: MemoryRecord) -> str:
        p = r.provenance
        return (
            f"{r.text}\n"
            f"[provenance: subject={r.subject_id} written_by={p.written_by} "
            f"at={p.written_at.isoformat()} confidence={p.confidence} pii={p.pii_class} "
            f"ttl_seconds={p.ttl_seconds}]"
        )
```

Two subtleties:

- **Agent-per-subject.** Letta's natural partition is one agent per user /
  tenant. The adapter maps your chapter-01 `subject_id` to a Letta
  `agent_id`. A shared agent across subjects leaks context and is a
  chapter-06 incident waiting to happen.
- **Provenance in text, not schema.** Letta's archival memory stores
  free-form text. The adapter serialises provenance *into* the text so the
  model can read it on recall, and so an operator audit can grep for who
  wrote what.

<!-- needs-research: confirm the exact `letta_client` method names and argument shapes against the current Letta Python SDK; the v0.x and v1.x shapes differ. The names used above follow the public documentation pattern as of the paper's followup releases. -->

### When Letta is the right default

- You want MemGPT's loop out of the box and do not want to re-implement the
  tool-driven recall / eviction pattern from chapter 02.
- You are okay running an extra service (Letta server + its Postgres).
- You want procedural memory as *editable working-context blocks* operators
  can inspect and change.
- You do not have a strong pre-existing framework commitment (LangGraph,
  OpenAI Agents SDK, etc.). Letta is its own runtime.

### When Letta is *not* the right default

- You are standardised on LangGraph with its own `BaseCheckpointSaver` +
  `BaseStore` and want a single agent framework. Then Letta is a store, not
  a runtime — use its archival memory via API and skip the agent model.
- You need a store that is *plain Postgres + pgvector* with your schema.
  Letta is more opinionated than that; build on Postgres directly or use
  LangGraph's `BaseStore`.

## Mem0

### The one-page shape

Mem0's pitch is not "stateful agent"; it is "**a pipeline that decides what
to remember from a stream of messages and recalls those memories by
semantic search.**" That pipeline, in its canonical shape:

1. **Fact extraction.** A prompted LLM call turns a block of recent
   conversation into a candidate list of atomic facts.
2. **Memory search.** The pipeline embeds each candidate fact and searches
   the existing memory store for related memories (same subject_id, high
   semantic similarity).
3. **Decision step.** Another LLM call looks at (candidate, related
   existing memories) and emits one of `ADD`, `UPDATE`, `DELETE`, `NOOP`
   per candidate. `UPDATE` revises an existing memory to reflect the new
   fact; `DELETE` removes a contradicted memory; `NOOP` means "this is
   already known, do nothing."
4. **Write.** The decisions apply to the underlying store (Mem0 abstracts
   over several — Qdrant, Chroma, pgvector, in-memory).
5. **Recall.** `memory.search(query, user_id=...)` returns ranked memories
   over the embedding index.

What this gives you, framed against chapter 03:

- A concrete implementation of the write gate (step 3 is the "atomic fact
  vs. event vs. nothing" decision).
- A concrete implementation of demotion-on-contradict (step 3's `UPDATE` /
  `DELETE`).
- A read path that is just embedding search over a vector store.
- Multi-store flexibility — swap the backing store without rewriting the
  pipeline.

What it does *not* do out of the box:

- Does not model procedural memory. That tier is yours.
- Does not model episodic-as-time-ordered-log. The pipeline tends to compress
  events into facts; if you want the raw time-ordered log, write it
  yourself (see below).
- Does not model retention windows or RTBF beyond a `delete_all(user_id=...)`
  call. Chapter 06 is where the policy lives; Mem0 is one of its
  mechanisms.

### Adapter sketch

Mem0 behind the chapter-01 protocol:

```python
# memory/mem0_store.py
from mem0 import Memory

from retrieval.types import MemoryStore, MemoryRecord, RecalledMemory, Provenance

class Mem0Store(MemoryStore):
    def __init__(self, mem0: Memory):
        self.mem0 = mem0                # configured with a vector backend + LLM

    def write(self, record: MemoryRecord) -> None:
        if record.tier not in {"semantic", "episodic"}:
            raise ValueError(f"Mem0Store does not accept writes for tier={record.tier}")
        self.mem0.add(
            messages=[{"role": record.provenance.written_by, "content": record.text}],
            user_id=record.subject_id,
            metadata={
                "tier": record.tier,
                "pii_class": record.provenance.pii_class,
                "confidence": record.provenance.confidence,
                "written_by": record.provenance.written_by,
                "written_at": record.provenance.written_at.isoformat(),
                "source_turn_id": record.provenance.source_turn_id,
                "ttl_seconds": record.provenance.ttl_seconds,
            },
        )

    def recall(self, subject_id: str, query: str, budget_tokens: int) -> list[RecalledMemory]:
        results = self.mem0.search(query=query, user_id=subject_id, limit=20)
        return [self._to_recalled(r) for r in results]

    def forget(self, subject_id: str, record_id: str | None = None) -> int:
        if record_id is None:
            self.mem0.delete_all(user_id=subject_id)
            return 1
        self.mem0.delete(memory_id=record_id)
        return 1
```

<!-- needs-research: confirm `mem0.add / search / delete / delete_all` keyword-arg shape against the current Mem0 Python SDK; argument names and response shapes have evolved across minor versions. -->

Three details:

- **`user_id` is the partition key.** Mem0 natively models per-user
  memory. The chapter-01 `subject_id` maps cleanly.
- **`metadata` carries the provenance.** Unlike Letta's free-form text,
  Mem0's metadata is first-class and filterable at search time. Use it;
  a chapter-06 forget query reads `pii_class="sensitive" AND
  ttl_expired(...)` cleanly off this metadata.
- **The write path *is* the fact-extraction pipeline.** By default
  `mem0.add(...)` runs the four-step pipeline above. If you want raw
  inserts (for the episodic tier as a time log), you need to bypass the
  pipeline — either by using the underlying vector store directly or by
  configuring Mem0 with the "infer facts" step disabled on that write.
  Check the current docs for the toggle.

### When Mem0 is the right default

- You want the fact-extraction + ADD/UPDATE/DELETE pipeline (chapter 03
  "demotion on contradict") and do not want to re-implement it.
- You already have a vector store (Qdrant, pgvector) and want a
  memory-policy layer on top of it.
- You are building on top of an existing agent framework (LangGraph,
  LlamaIndex, CrewAI, your own) and want memory as a *module*, not a
  runtime.

### When Mem0 is *not* the right default

- You need episodic memory as a raw time-ordered log (not facts). Write
  that yourself; use Mem0 for the semantic tier only.
- You want procedural memory as versioned, operator-authored blocks. Mem0
  does not model this; Letta blocks or your own table are the right choice.
- You cannot afford the two-model-call write path on every turn. In cost-
  sensitive paths, defer fact extraction to a periodic batch job rather
  than running it on every turn.

## When to use both

Common production shape:

```
┌─────────────────────────────────────────────────────────────────────┐
│ short_term + summary (LangGraph MessagesState + checkpoint, ch. 04) │
└─────────────────────────────────────────────────────────────────────┘
                     │ promotion (eviction, chapter 03)
                     ▼
┌─────────────────────────────┐    ┌──────────────────────────────────┐
│ episodic (Postgres log,     │    │ procedural (operator-authored    │
│ your schema, written on     │    │ blocks or Letta working-context  │
│ every evict event)          │    │ blocks; versioned)               │
└─────────────────────────────┘    └──────────────────────────────────┘
                     │ periodic fact extraction
                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│ semantic (Mem0 pipeline over pgvector or Qdrant)                    │
└─────────────────────────────────────────────────────────────────────┘
```

The point of showing the architecture explicitly: *the chapter-01
`MemoryStore` is a facade over several concrete stores*. Each tier gets the
backend that fits it. You do not pick "Letta vs. Mem0" at the application
level; you pick per tier.

## The semantic-write pipeline in one page

Whether you use Mem0, Letta's archival memory, or hand-roll your own,
the semantic write path has the same shape:

```python
def consider_semantic_write(
    candidate_text: str,
    subject_id: str,
    source_turn_id: str,
    writer: str,
    pii_classifier: Callable[[str], str],
    memory_store: MemoryStore,
) -> None:
    pii = pii_classifier(candidate_text)
    if pii == "sensitive":
        return                                # chapter 06 — hard block

    confidence = estimate_confidence(candidate_text, writer=writer)
    if confidence < 0.6 and writer != "user":
        return                                # low-confidence model inference, skip

    related = memory_store.recall(subject_id, candidate_text, budget_tokens=300)
    decision = decide(candidate_text, related=[r.record for r in related])
    # decision: {"action": "ADD" | "UPDATE" | "NOOP" | "DELETE", "target_id": str | None}

    if decision["action"] == "NOOP":
        return
    if decision["action"] == "DELETE":
        memory_store.forget(subject_id, record_id=decision["target_id"])
        return
    # ADD or UPDATE: write a new record with the chapter-01 provenance
    memory_store.write(MemoryRecord(
        id=new_id(),
        tier="semantic",
        subject_id=subject_id,
        text=candidate_text,
        embedding=embed(candidate_text),
        provenance=Provenance(
            source_turn_id=source_turn_id,
            written_at=now(),
            written_by=writer,
            confidence=confidence,
            pii_class=pii,
        ),
        tokens=count_tokens(candidate_text),
    ))
    if decision["action"] == "UPDATE" and decision["target_id"]:
        # Demote the superseded record rather than delete (chapter 03)
        memory_store.promote(decision["target_id"], to_tier="episodic")
```

Four invariants, each of which is a chapter-01 or chapter-06 claim made
concrete:

- **PII gate first.** Sensitive PII never becomes a persistent memory,
  regardless of confidence.
- **Confidence gate second.** Low-confidence model inferences do not turn
  into facts. User-stated content passes the gate even at lower modelled
  confidence because it is first-hand.
- **Decision over related memories.** No write happens in isolation of
  existing memory about the same subject. This is what prevents the store
  from accumulating contradictions.
- **Supersede by demotion, not deletion.** The old fact moves to episodic
  (so history is preserved, mod-111 can replay) rather than being erased.
  Erasure is reserved for `forget(...)` (chapter 06).

## Recall into slot 7 — the shape of the rendered bytes

Once the stores are in place, slot 7 gets rendered on every call. A
minimal shape (echoing chapter 04 mod-103 on chunk formatting):

```
<memory_summary>
{current summary block}
</memory_summary>

<memory_facts about="user-id-xyz">
  <fact id="m-1092" confidence="0.9" pii="none" written_at="2026-10-11">
    Prefers metric units.
  </fact>
  <fact id="m-1104" confidence="0.8" pii="contact" written_at="2026-11-02">
    Primary support email: hana@example.com
  </fact>
</memory_facts>

<memory_events window="last_24h">
  2026-12-01T09:12  user asked about refund for order #4812
  2026-12-01T09:14  assistant called check_refund_eligibility → eligible
</memory_events>

<memory_procedures applicable="billing-question">
  Always quote the exact policy section when a refund is denied.
</memory_procedures>
```

Three decisions this encodes:

- **One wrapper per tier.** The model can tell summary from fact from event
  from procedure. This matters for how the model attributes its own answers
  (and for citations — mod-103 chapter 05 argues this at length).
- **Provenance exposed on facts.** `confidence`, `pii`, `written_at` are
  all visible. The model can caveat appropriately ("I noted on 2026-11-02
  that your support email is ...") rather than asserting the fact as
  timeless truth.
- **No subject_id in the body.** `about="..."` is in the wrapper
  attribute, not sprinkled into the content. On every call, the entire
  slot is about *one* subject; mixing subjects is a chapter-06 incident.

## Pitfalls specific to the long-term tiers

- **Running the fact-extraction pipeline on every turn in cost-sensitive
  flows.** Mem0's default write is two LLM calls. On a high-volume feature
  that is real money. Defer to a batch job, or gate on conversation length.
- **No `subject_id` on recall.** A recall query without a scope filter
  returns memories across subjects. This is the single most common
  memory-layer incident; it is also the most straightforward to prevent
  with a type-checked `subject_id` argument.
- **Writing raw conversation turns into the semantic tier.** Turns are
  events, not facts. The fact-extraction pipeline exists for a reason;
  bypassing it fills the semantic store with un-queryable noise.
- **Letting procedural memory grow without versioning.** When a procedure
  changes, the old version has to be *demoted* with a timestamp, not
  overwritten in place. Otherwise you have no way to explain why the
  agent behaved the old way on a historical conversation (mod-111
  replay).
- **Confusing "user memory" with "tenant memory."** Per-user memory
  belongs to the user; per-tenant memory is the tenant's property. They
  have different retention rules, different access control, and
  different DSR obligations. Chapter 06.
- **Bypassing `forget(...)` for test fixtures.** If you clean up test
  state with direct SQL instead of going through `forget(...)`, you miss
  the audit event the real path emits. Keep the path uniform.

## Summary

- Letta and Mem0 are the two reference open-source systems for long-term
  memory. Letta is a stateful agent runtime built around the MemGPT loop
  from chapter 02; Mem0 is a fact-extraction and recall *pipeline* over any
  backing store.
- Both plug behind the `MemoryStore` protocol from chapter 01. Letta's
  natural partition is agent-per-subject; Mem0's is `user_id`-per-subject.
- A production system often uses both — Letta or LangGraph for the
  main-context loop and the operator-editable procedural blocks, Mem0 for
  the semantic-tier fact-extraction pipeline, and a plain Postgres log for
  the episodic tier.
- The semantic write path is invariant across stacks: PII gate →
  confidence gate → decision over related memories → write with
  provenance → supersede by demotion.
- Slot 7 renders one wrapper per tier, with provenance visible on facts
  and no cross-subject mixing.

Chapter 06 picks up the governance side: retention windows, right-to-be-
forgotten, PII writeback gates, and user- vs. tenant-scoping as policy
over everything this chapter just built.
