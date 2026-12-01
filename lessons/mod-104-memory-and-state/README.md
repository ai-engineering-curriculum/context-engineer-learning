# mod-104-memory-and-state: Memory and State — Context That Outlives the Call

**Estimated effort:** 14 hours

The fourth module of the Context Engineer track. Picks up slot 7 (memory) of
the mod-101 twelve-slot envelope and authors a typed, read-write memory
contract behind the field the mod-102 assembler exposes. Grounds the
design in Packer et al. *MemGPT* as the context-as-OS framing and
reproduces the virtual-context-management loop in minimal form. Names a
five-tier taxonomy (short-term, summarisation buffer, episodic, semantic,
procedural) and authors the promotion / demotion / eviction policy between
them. Engineers short-term memory with LangChain / LangGraph primitives and
long-term memory with Letta and Mem0. Decides what to *not* remember —
retention windows, right-to-be-forgotten erasure, PII-aware writeback,
user- vs. tenant-scoped memory — in a policy that hands off cleanly to
mod-109 and `ai-risk-engineer`.

## Learning objectives

- Read Packer et al. *MemGPT: Towards LLMs as Operating Systems* as the
  context-as-OS framing; implement the MemGPT-style virtual-context-
  management loop in a minimal form.
- Distinguish the memory tiers — short-term (scratchpad / conversation
  buffer), summarisation buffer, episodic (event log), semantic (fact
  store), procedural (how-to-do-X) — and author the promotion / demotion
  / eviction policy between them.
- Engineer short-term memory with LangChain / LangGraph primitives —
  `ConversationBufferWindowMemory`, `trim_messages` by token count,
  summarisation buffer, `MessagesState` + `BaseCheckpointSaver`.
- Engineer long-term memory with Letta (née MemGPT) and Mem0 — fact
  store, embedding-indexed recall, memory-write API with provenance
  tag.
- Decide what to *not* remember — retention windows, right-to-be-
  forgotten erasure, PII-aware memory write-back, user-scoped vs.
  tenant-scoped memory — grounded in data-governance obligations
  (previewed from mod-109).

## Chapters

- [`01-memory-as-a-context-slot.md`](01-memory-as-a-context-slot.md) —
  the slot-7 contract: the two engineering surfaces, how memory differs
  from retrieval, the typed `MemoryRecord` / `RecalledMemory` /
  `MemorySlot` / `MemoryStore` interface, and the three ownership
  questions.
- [`02-memgpt-virtual-context-management.md`](02-memgpt-virtual-context-management.md)
  — Packer et al. 2023 as context-as-OS; the two-tier main / external
  context hierarchy; the function-call memory API; the eviction-with-
  summary loop; a minimal reproduction against the chapter-01
  interface.
- [`03-memory-tier-taxonomy-and-policy.md`](03-memory-tier-taxonomy-and-policy.md)
  — the five tiers (short-term, summary, episodic, semantic,
  procedural); the write-gate ordering (volatility → event-vs-fact →
  atomic-vs-policy → confidence / PII); the recall policy; promotion,
  demotion, and eviction between tiers.
- [`04-short-term-memory-with-langchain-and-langgraph.md`](04-short-term-memory-with-langchain-and-langgraph.md)
  — the LangChain / LangGraph primitives; the fixed-window and
  rolling-summarisation patterns; persistence across processes with
  `BaseCheckpointSaver`; the handoff into long-term tiers on eviction;
  sizing the short-term budget against the rest of the envelope.
- [`05-long-term-memory-with-letta-and-mem0.md`](05-long-term-memory-with-letta-and-mem0.md)
  — Letta and Mem0 behind the chapter-01 protocol; the semantic-write
  pipeline (PII gate → confidence gate → decision-over-related →
  supersede-by-demotion); the slot-7 rendering shape with one wrapper
  per tier and visible provenance.
- [`06-what-not-to-remember.md`](06-what-not-to-remember.md) — scoping
  as the partition key; the PII-aware write gate; retention windows as
  a per-tier policy; right-to-be-forgotten as a fan-out across stores;
  audit and replay; the handoff to legal, mod-109, and
  `ai-risk-engineer`.
- [`07-what-this-module-ships.md`](07-what-this-module-ships.md) — the
  five concrete deliverables and the quality bar they must clear.

## Exercises

- [`exercise-01`](exercises/exercise-01-read-memgpt-paper-and-reproduce-loop.md)
  — read the MemGPT paper end-to-end, extract four specific claims, and
  reproduce the virtual-context-management loop in minimal form against
  the chapter-01 interface.
- [`exercise-02`](exercises/exercise-02-memory-tier-taxonomy-and-promotion-policy.md)
  — fill in the chapter-03 memory-tier worksheet for one feature and
  commit a typed policy plus a test suite over the write-gate decisions.
- [`exercise-03`](exercises/exercise-03-langgraph-short-term-memory-with-summarisation-buffer.md)
  — implement the chapter-04 short-term + summarisation-buffer pattern
  in LangGraph with a persistent checkpointer; run a smoke conversation
  past both soft and hard thresholds.
- [`exercise-04`](exercises/exercise-04-letta-plus-mem0-long-term-memory-smoke.md)
  — wire a long-term `MemoryStore` adapter behind Letta and/or Mem0;
  implement the chapter-05 semantic-write pipeline; verify with a
  scope-leak test.
- [`exercise-05`](exercises/exercise-05-retention-and-forget-policy-write-up.md)
  — author the chapter-06 retention and forget policy; implement a
  `forget_subject(subject_id)` fan-out across every store the feature
  touches; verify with an end-to-end forget test.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent content
  cycles.
- `quizzes/` — knowledge checks land here on subsequent content cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — the MemGPT
paper, Letta and Mem0 docs, LangChain / LangGraph memory primitives,
GDPR / NIST AI RMF / OWASP LLM Top 10, PII tooling (Presidio), and the
peer-track links for `rag-engineer`, `agentic-ai-engineer`, and
`ai-risk-engineer`.

## Next

Mod-105 ([`../mod-105-tool-definitions-and-mcp-context`](../mod-105-tool-definitions-and-mcp-context))
picks up slot 5 (tool definitions) — including the memory tools this
module introduced in chapter 02 — at proper tool-definition depth, and
covers the Model Context Protocol (MCP) memory servers. Mod-106 picks up
the cache layout around slot 7. Mod-108 picks up write precision,
recall-of-recent-facts, and promotion correctness as proper evals.
Mod-109 picks up the prompt-injection surface on memory and the
risk-register mapping of the chapter-06 policy. Mod-110 picks up memory
across multi-step agent runs and subagent handoffs. Mod-111 picks up
replay over the chapter-06 audit log. Mod-112 picks up procedural-memory
governance at program scope.

The memory contract shipped here — the chapter-01 interface, the
chapter-03 taxonomy, the chapter-06 retention policy — is the baseline
every subsequent module that touches slot 7 reads against.
