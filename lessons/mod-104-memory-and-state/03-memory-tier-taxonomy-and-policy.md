# Memory Tiers and the Policy That Governs Them

## Motivation

MemGPT (chapter 02) names four tiers and a single eviction event. Production
systems need more. A customer-support agent needs to distinguish "the user
just said their order id" (volatile, high-confidence, session-scoped) from
"the user prefers metric units" (durable, lower-confidence, user-scoped) from
"when a refund question comes in, call `check_refund_eligibility` before
replying" (not a fact — a how-to). Those are three different tiers with
three different write gates, three different TTLs, and three different
recall patterns.

This chapter authors the five-tier taxonomy — short-term, summarisation
buffer, episodic, semantic, procedural — and the promotion / demotion /
eviction policy between them. The taxonomy is the data model behind the
`MemoryStore` protocol from chapter 01; the policy is the *rules* that
decide where a new fact lands, when it moves between tiers, and when it
goes away.

## The five tiers

Each tier has a job. The job defines the shape, the lifetime, and the recall
pattern. Rows after the table dig into each.

| Tier | Also called | Shape | Lifetime | Recall by | Who typically writes |
|---|---|---|---|---|---|
| **Short-term** | Scratchpad, conversation buffer, FIFO (MemGPT) | A list of recent turns, raw | Session — bounded by a token budget or a turn count | Always included; last-N | The runtime (every turn is appended) |
| **Summarisation buffer** | Rolling summary, working context (MemGPT) | A single compressed block, rewritten over time | Session, or bounded by the model's edit rate | Always included; verbatim | The summariser (LLM) when short-term is pressured |
| **Episodic** | Event log, recall storage (MemGPT) | A time-ordered log of events — turns, tool calls, outcomes | Days to months, with TTL | Time range + semantic / lexical search | The runtime (via write-hook) or the agent (explicit `log_event`) |
| **Semantic** | Fact store, archival memory (MemGPT / Letta / Mem0) | A set of discrete, embedding-indexed facts | Persistent (modulo retention policy) | Semantic similarity + metadata filter | The agent (explicitly), or an extraction pass over episodic |
| **Procedural** | How-to memory, skills, instructions-over-time | Named policies / scripts / cached plans | Persistent | Trigger match (context-shaped) | The operator, or the agent after self-reflection |

A quick gloss on each, because the labels are overloaded in the literature:

### Short-term

The raw conversation buffer. Every turn in, every turn out. On a modern
provider this is a `list[Message]` you hand to the API, or a `MessagesState`
in LangGraph. It is bounded — by token count, by message count, by both —
and when the bound is hit, something *else* has to decide what to keep.

This is not memory in the long-term sense. It is working memory for the
current turn. But it is the tier every system has, and every other tier is
defined in relation to it.

### Summarisation buffer

A single text block that accumulates a *compressed* version of the
conversation as it ages out of the short-term buffer. MemGPT names this
"working context" and splits it into named blocks (`persona`, `human`). The
same idea appears in LangChain's `ConversationSummaryBufferMemory` and
LangGraph's `SummarizationNode`.

The buffer is important because it is the *lossy-but-readable* layer. Short-
term is lossless but bounded. Semantic / episodic are indexed but not always
loaded. The summarisation buffer is what you *always* include and what gives
the model continuity across eviction events.

### Episodic

The time-ordered log. "On 2026-11-03T14:22, user asked about order #4812; we
called `get_order_status`; it returned `shipped`; the user confirmed." These
are *events*, not facts. They carry a timestamp as their primary key and
their value comes from "what happened at what time, in what order."

You recall from episodic by (a) a time range — "what did we do yesterday" —
or (b) a semantic hit against the event's text — "find the last time the
user asked about refunds." Many systems keep an episodic log *and* vector-
index it; the two queries compose.

### Semantic

Discrete, atomic facts. "User prefers metric units." "User's primary address
is in Berlin." "Account is on Pro plan since 2026-08." These are indexed by
embedding so the model can recall by similarity; they also typically carry
structured metadata (subject_id, pii_class, written_at, confidence).

The write gate for semantic memory is where engineering effort concentrates.
A naive "write everything the model emits" semantic store will quickly
contain contradictions, stale values, and low-confidence inferences. Mem0's
default pipeline (chapter 05) is an opinion about that gate; Letta's
archival memory is another.

### Procedural

Named how-to knowledge. "To answer a refund question, always call
`check_refund_eligibility` first, then quote the policy line that applies."
"When the user uploads a CSV, start by inspecting the header row."

Procedural memory is often confused with system-prompt content. The
distinction: system prompt is *static, authored, released with the
application*; procedural memory is *dynamic, grown, specific to a subject or
to observed patterns*. OpenAI Assistants' per-assistant instructions,
Letta's custom tools, and "learned skills" patterns (CodeAct-style)
all live here.

The industry writing you want on this tier:

- Anthropic — *Effective context engineering for AI agents* names
  "just-in-time retrieval" and "sub-agent architectures" as context patterns
  that imply procedural memory.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Cognition — *Don't Build Multi-Agents* (2025) — on why state-sharing
  pressure drives procedural memory into named policies rather than ad-hoc
  prompt text.
  <https://cognition.ai/blog/dont-build-multi-agents>

## Writing to the right tier — the write policy

A new piece of information arrives — from a user turn, a tool result, or a
model inference. Which tier does it land in? The write policy has to decide.
Four gates, applied in order:

1. **Volatility gate.** Is this value expected to change within the session
   (short-term / summarisation buffer) or across sessions (episodic /
   semantic / procedural)? Session-only: short-term. Cross-session: continue.
2. **Event-vs-fact gate.** Is this an *event* ("the user asked X at time T")
   or a *fact* ("the user's address is Y")? Event: episodic. Fact: continue.
3. **Atomic-vs-policy gate.** Is this a discrete fact about the subject
   (semantic) or a rule about *how to do things* (procedural)? Fact:
   semantic. Policy: procedural.
4. **Confidence / PII gate.** For semantic / episodic / procedural writes:
   is the confidence above the threshold and is the PII class allowed to be
   written under current policy (chapter 06)? If not: do not write.

A worked table of what a support-agent's write policy might look like:

| Signal | Tier | Rationale |
|---|---|---|
| User's current question | short-term (automatic) | Every turn goes here. |
| Oldest 6 turns about to be evicted from short-term | summarisation buffer (summary) + episodic (raw) | Summarise forward; archive raw. |
| Tool-call `get_order_status` returning `shipped` at `2026-11-03T14:22` | episodic | Event with timestamp. |
| "User said their preferred language is German" | semantic | Atomic fact about the subject. Confidence 0.9. |
| "User seems frustrated" (model inference) | *do not write* OR episodic with confidence 0.4 | Low confidence; risk of persistent mislabel. |
| "When a user asks about shipping, always include the tracking link if available" | procedural | Named policy; operator-authored or agent-learned. |
| User's full passport number pasted into chat | *do not write* (PII gate) | Chapter 06 — sensitive PII, never stored. |

Two things the policy table does *not* say but has to: **every write carries
a provenance tag** (chapter 01 `Provenance`), and **every write takes the
subject_id as a required argument.** There is no such thing as a "global"
memory write; even operator-authored procedural rules are scoped (per-tenant,
per-feature) somewhere.

## Reading from the right tier — the recall policy

On every call, slot 7 gets filled from a *combination* of tiers. The recall
policy decides the combination.

A reasonable default policy, in order:

1. **Always include the short-term buffer** (it is the conversation).
2. **Always include the current summarisation buffer** (one block, rendered
   verbatim).
3. **Include procedural rules that match the current trigger.** Chapter 05
   discusses how to represent triggers.
4. **Include top-K semantic hits** against the current query, within a
   per-call token budget (chapter 03 of mod-103 is the retrieval analogue;
   the policies transfer).
5. **Include recent episodic events for the same subject**, bounded by a
   recency window (e.g., last 24 hours or last 20 events).
6. **Dedup across tiers** — a semantic fact and an episodic event covering
   the same thing both arriving is wasteful; keep the semantic version.

The policy has to budget. Memory can easily consume the slot-6 budget if you
let it; the exercise from chapter 03 on selection policies transfers almost
unchanged. Recall is *selection* over the same kind of ranked list.

A pseudocode sketch, against the chapter-01 interface:

```python
def recall_for_slot_7(
    store: MemoryStore,
    subject_id: str,
    query: str,
    short_term: list[Message],
    summary: str,
    budget_tokens: int,
) -> MemorySlot:
    recalled: list[RecalledMemory] = []
    dropped: list[tuple[str, str]] = []

    # 1-2. buffer + summary are included verbatim, not via `recall(...)`
    #      (they live in main context, not in the store)
    budget = budget_tokens

    # 3. procedural matches
    for proc in store.recall(subject_id, query, budget_tokens=budget):
        if proc.record.tier == "procedural" and _matches_trigger(proc, query):
            if proc.record.tokens <= budget:
                recalled.append(proc); budget -= proc.record.tokens
            else:
                dropped.append((proc.record.id, "budget"))

    # 4. top-K semantic
    for sem in store.recall(subject_id, query, budget_tokens=budget):
        if sem.record.tier == "semantic" and sem.recall_score > 0.4:
            if sem.record.tokens <= budget:
                recalled.append(sem); budget -= sem.record.tokens
            else:
                dropped.append((sem.record.id, "budget"))

    # 5. recent episodic
    for ep in store.recall(subject_id, query, budget_tokens=budget):
        if ep.record.tier == "episodic" and _within_recency(ep, hours=24):
            if ep.record.tokens <= budget:
                recalled.append(ep); budget -= ep.record.tokens
            else:
                dropped.append((ep.record.id, "budget"))

    # 6. dedup — e.g., drop episodic whose text is subsumed by a kept semantic
    recalled, deduped = _dedup_across_tiers(recalled)
    dropped.extend(deduped)

    return MemorySlot(
        recalled=recalled,
        rendered=_render(recalled, summary, short_term),
        tokens_used=budget_tokens - budget,
        dropped=dropped,
    )
```

## Promotion, demotion, eviction

Memory is not static. Content moves between tiers over time.

### Promotion — "this should be remembered more durably"

Triggers:

- **Short-term → summarisation buffer.** On eviction pressure (hard
  threshold, MemGPT chapter 02). The summariser produces a compressed block
  that appends into the buffer.
- **Short-term → episodic.** On eviction, raw turns are archived into the
  episodic log so later semantic / lexical search can retrieve them.
- **Episodic → semantic.** When the same fact has been observed N times, or
  a periodic extraction pass identifies a durable attribute. Mem0's default
  pipeline does a version of this; so does Letta's archival-insertion flow
  when prompted.
- **Episodic → procedural.** When the agent has executed the same recovery
  pattern N times, and the operator approves formalising it. Rare in
  practice; procedural memory is mostly operator-authored.

### Demotion — "this is less important than I thought"

Triggers:

- **Semantic → episodic.** When a semantic fact is contradicted by a
  newer, higher-confidence write, the older fact is demoted to episodic
  (preserving history without actively recalling) rather than deleted. This
  is the memory equivalent of versioning.
- **Procedural → semantic.** When a procedural policy is marked deprecated
  but still occasionally referenced.

### Eviction — "this goes away"

Three kinds:

1. **Capacity eviction.** Short-term and the summarisation buffer have hard
   capacity bounds. Content falls off the end (raw), or gets summarised
   forward (compressed).
2. **TTL eviction.** Every episodic / semantic / procedural record has a
   `ttl_seconds` in its provenance (chapter 01). When the TTL fires, the
   record is removed. Chapter 06 is where the TTL *policy* lives.
3. **Operator / user-driven eviction.** `forget(subject_id, record_id=None)`
   from the chapter-01 interface. Right-to-be-forgotten (chapter 06) runs
   through this path.

Eviction is the single most dangerous operation in the memory layer. It is
also the most audited. Chapter 06 and mod-111 cover the log trail every
eviction leaves.

## A design worksheet for a feature

The deliverable of exercise 02 is a one-page policy for one feature. The
shape to fill in:

```
Feature: <name>
Subject scope:        [ ] user  [ ] session  [ ] tenant  [ ] other: ___

Tier table:
┌─────────────┬────────────────────┬─────────────┬──────────┬─────────────────┐
│ Tier        │ What it holds here │ Lifetime    │ Written  │ Recalled by     │
├─────────────┼────────────────────┼─────────────┼──────────┼─────────────────┤
│ short_term  │                    │             │          │                 │
│ summary     │                    │             │          │                 │
│ episodic    │                    │             │          │                 │
│ semantic    │                    │             │          │                 │
│ procedural  │                    │             │          │                 │
└─────────────┴────────────────────┴─────────────┴──────────┴─────────────────┘

Write gates (in order):
  1. volatility   → ...
  2. event-vs-fact → ...
  3. atomic-vs-policy → ...
  4. confidence / PII → ...  (preview chapter 06)

Promotion events:
  short_term → summary:     trigger = ...
  short_term → episodic:    trigger = ...
  episodic → semantic:      trigger = ...
  episodic → procedural:    trigger = ...   (or "N/A — operator-authored")

Demotion events:
  semantic → episodic (on contradict): ...
  procedural → semantic (on deprecate): ...

Eviction:
  capacity: ...
  TTL defaults by tier: ...  (preview chapter 06)
  operator-driven: ...
```

The worksheet is the artifact exercise 02 asks for. The subsequent
exercises wire concrete implementations behind the columns.

## Common failure modes

- **"Everything the model says is a fact."** Writing every model
  inference into semantic memory produces a store full of confabulations.
  Gate on confidence; prefer `episodic` with provenance over `semantic`
  when confidence < 0.6.
- **No promotion pathway.** Episodic-only systems grow linearly forever and
  recall slows down. Periodic extraction (episodic → semantic) is what keeps
  recall precision.
- **Promotion without demotion.** Semantic contradictions pile up because
  nothing moves the older fact out of recall. Demote-on-contradict is a
  required counterpart.
- **Shared summarisation buffer across subjects.** The summary is *per
  subject*. One shared buffer leaks context across users immediately.
- **Procedural policies as bare prompt strings.** Procedural memory needs
  triggers, versions, and ownership. A `.md` file in a repo is fine; an
  unversioned string appended into slot 1 is not.
- **"Memory" as a bag of strings.** Every write in every tier takes a
  `MemoryRecord` from chapter 01, with its provenance tag populated.
  Shortcut the schema and chapter 06 has nothing to grip on.

## Summary

- Five tiers: short-term, summarisation buffer, episodic, semantic,
  procedural. Each has a distinct shape, lifetime, and recall pattern.
- The write policy is four gates in order: volatility → event-vs-fact →
  atomic-vs-policy → confidence / PII. Each write carries a provenance tag
  and a `subject_id`.
- The read policy composes tiers under a token budget — buffer + summary +
  procedural-match + semantic-top-K + recent-episodic — with dedup across
  tiers.
- Promotion, demotion, and eviction are first-class operations. Eviction in
  particular is write-first (summarise + archive before deleting) and
  audited.
- Procedural memory is distinct from system-prompt content: dynamic, grown,
  subject-scoped. Treat it as a tier, not a prompt string.

Chapter 04 picks up the short-term tier and the summarisation buffer with
LangChain / LangGraph primitives. Chapter 05 picks up the long-term tiers
with Letta and Mem0.
