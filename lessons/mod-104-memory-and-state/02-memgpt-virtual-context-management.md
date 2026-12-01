# MemGPT: Context as an Operating System

## Motivation

The slot-7 contract in chapter 01 asks for a layer that writes to persistent
memory, recalls selectively, and formats into the envelope. The canonical
paper for how to actually run that loop is Packer et al., *MemGPT: Towards
LLMs as Operating Systems* (arXiv:2310.08560). Letta — the production
project — is its direct descendant, and almost every modern long-term-memory
system (Mem0, LangGraph's `BaseStore`, OpenAI's Assistants memory, the
Model Context Protocol memory servers) reaches for the same metaphor.

The paper's central move is the OS analogy: the model's context window is
*main memory*; a backing store is *disk*; the model *is both the application
and the OS scheduler*, deciding via tool calls when to page content in and
out. Internalise that framing and the rest of the module is downstream.

This chapter extracts the parts a context engineer needs — the two-tier
hierarchy, the function-call memory API, the interrupt mechanism — and
reproduces the loop in minimal form against the chapter-01 interface.

## Primary reading

Do not substitute this chapter for the paper. Read the primary source:

- Packer, Fang, Patil, Lin, Wooders, Gonzalez — *MemGPT: Towards LLMs as
  Operating Systems.* arXiv:2310.08560. (Preprint, 2023 — re-titled to
  "Letta" in later work; the paper's identifiers are what you cite.)
  <https://arxiv.org/abs/2310.08560>
- Letta (the descendant project) — docs, concepts, and memory-tool
  reference.
  <https://docs.letta.com/>
- Letta — repository.
  <https://github.com/letta-ai/letta>

Exercise 01 asks you to extract four specific claims from the paper. Read it
end-to-end before touching the exercise.

## The OS analogy, slot-by-slot

The paper borrows from classical virtual memory. The mapping to context
engineering is almost one-for-one:

| OS concept | MemGPT concept | Context-engineering surface |
|---|---|---|
| Main memory (RAM) | **Main context** — the model's attention window on this call | Slot-6 (retrieved) + slot-7 (recalled memory) + slot-3 (conversation) |
| Disk / secondary storage | **External context** — recall storage, archival storage | The `MemoryStore` behind the slot-7 contract (chapter 01) |
| Virtual-memory manager | **The LLM acting as its own memory manager** via tool calls | The agent loop that invokes memory tools between model turns |
| Page fault | **A memory-pressure event** (context near full, or model requests recall) | A signal that triggers eviction / summarisation / recall |
| System call | **A memory function call** — `core_memory_append`, `core_memory_replace`, `conversation_search`, `archival_memory_insert`, `archival_memory_search` | Tool definitions in slot 5 (mod-105) |
| Interrupt | **A system message injected into the model's next turn** telling it memory just changed | The event that forces the model to re-plan |

A context engineer reads this table as "the MemGPT design is a concrete
blueprint for how to let the model participate in its own memory management,
not a replacement for having a policy." You still author the policy — this
chapter and chapter 03 — but the paper hands you a loop you can wire your
policy behind.

## The two tiers MemGPT ships

Inside *main context* MemGPT distinguishes:

- **System instructions.** The fixed preamble that teaches the model the
  memory API and the paging rules.
- **Working context.** A small, model-editable scratchpad (named `persona` and
  `human` blocks in the paper and in Letta) that holds a current summary of
  who the user is and who the agent is. The model edits these with
  `core_memory_append` and `core_memory_replace` tool calls.
- **FIFO queue.** A bounded conversation buffer. The oldest messages are
  periodically evicted — but before they go, they are summarised into working
  context.

Inside *external context*:

- **Recall storage.** A searchable log of every past message. The model calls
  `conversation_search(...)` to pull relevant history back into the window.
- **Archival storage.** A free-form fact store (now usually vector-indexed).
  The model calls `archival_memory_insert(...)` to write a fact and
  `archival_memory_search(...)` to recall by semantic similarity.

Map this to the chapter 01 taxonomy preview:

| MemGPT bucket | Chapter-01 `MemoryTier` |
|---|---|
| FIFO queue | `short_term` |
| Working context | `summary` |
| Recall storage | `episodic` |
| Archival storage | `semantic` |

Chapter 03 picks up `procedural` separately — MemGPT does not name it
explicitly, but production systems (Letta tools, OpenAI Assistants
instructions-over-time) lean on it.

## The eviction / summarisation loop in one page

The paper describes a specific control loop. In pseudocode:

```
loop:
  render envelope = system_instructions + working_context + fifo_queue
  if tokens(envelope) > WARNING_THRESHOLD:
      inject a system message:
          "Your memory is {X}% full; call core_memory_* to compress
           before the next user turn."
  response = model.call(envelope)
  if response.tool_calls:
      for call in response.tool_calls:
          apply_memory_tool(call)              # mutates working ctx or external
      continue                                 # let the model see its edits
  else:
      yield response.text to user
  append (user_msg, assistant_msg) to fifo_queue
  if tokens(envelope) > HARD_LIMIT:
      summary = model.summarise(oldest_K messages in fifo_queue)
      working_context.append(summary)
      evict those K messages from fifo_queue
      also push them to recall_storage for later search
```

Four details that are easy to miss on a first read:

1. **The model acts under its own agency.** When memory is "warning full,"
   MemGPT does not silently summarise. It injects a system message *telling*
   the model, and lets the model's next tool call decide what to compress. The
   point of this is that the model has strictly more information than the
   loop about which content matters.
2. **Tool calls bounce.** The loop does not return text to the user on a turn
   where the model chose to call a memory tool. Instead it re-invokes the
   model so the model can see its own edit and decide what to say next.
3. **Eviction is write-first.** Before deleting old turns, the oldest-K are
   summarised *into* working context, and the raw originals are copied into
   recall storage so semantic search can still find them. Eviction is never
   pure deletion.
4. **Thresholds are two-stage.** "Warning full" triggers model-driven
   compression; "hard full" triggers unconditional summarisation. You want
   both — relying on only one is how you end up with either too-aggressive
   or too-late compression.

## A minimal reproduction, against the chapter-01 interface

A sketch of the loop built on the `MemoryStore` protocol from chapter 01.
Deliberately pared down — it is the exercise-01 target, not a production
system. This should run on a single process with any one model provider.

```python
# memgpt_min/loop.py
from dataclasses import dataclass, field
from typing import Literal

from retrieval.types import MemoryRecord, MemoryStore, Provenance   # chapter 01 types
from memgpt_min.tokens import count_tokens
from memgpt_min.model import call_model, summarise      # thin wrappers over a provider SDK

WARN_PCT = 0.80
HARD_PCT = 0.95
CONTEXT_LIMIT = 8_000                   # per-model; look it up on your provider

MEMORY_TOOLS = [
    {   # names + descriptions mirror MemGPT / Letta; see mod-105 for tool-def craft
        "name": "core_memory_append",
        "description": "Append text to the working-context block named `block`.",
        "input_schema": {
            "type": "object",
            "properties": {"block": {"type": "string"}, "content": {"type": "string"}},
            "required": ["block", "content"],
        },
    },
    {"name": "core_memory_replace", "description": "Replace text in a working-context block.", "input_schema": {...}},
    {"name": "conversation_search", "description": "Search recall storage by text.", "input_schema": {...}},
    {"name": "archival_memory_insert", "description": "Store a fact in archival memory.", "input_schema": {...}},
    {"name": "archival_memory_search", "description": "Search archival memory by semantic similarity.", "input_schema": {...}},
]

@dataclass
class AgentState:
    subject_id: str
    system_instructions: str
    working_context: dict[str, str] = field(default_factory=lambda: {"persona": "", "human": ""})
    fifo_queue: list[dict] = field(default_factory=list)        # chat messages
    store: MemoryStore = ...

def render_envelope(state: AgentState) -> list[dict]:
    working_block = "\n".join(f"<{k}>{v}</{k}>" for k, v in state.working_context.items())
    system = f"{state.system_instructions}\n\n<working_context>\n{working_block}\n</working_context>"
    return [{"role": "system", "content": system}] + state.fifo_queue

def step(state: AgentState, user_msg: str) -> str:
    state.fifo_queue.append({"role": "user", "content": user_msg})

    while True:
        envelope = render_envelope(state)
        if count_tokens(envelope) >= WARN_PCT * CONTEXT_LIMIT:
            state.fifo_queue.append({
                "role": "system",
                "content": f"MEMORY PRESSURE: {count_tokens(envelope)}/{CONTEXT_LIMIT} tokens used. "
                           "Consider calling core_memory_append / archival_memory_insert to compress.",
            })
        response = call_model(envelope, tools=MEMORY_TOOLS)

        if response.tool_calls:
            for tc in response.tool_calls:
                apply_memory_tool(state, tc)
                # also append the tool-result turn into fifo_queue so the model sees its edit
            continue

        state.fifo_queue.append({"role": "assistant", "content": response.text})
        break

    if count_tokens(render_envelope(state)) >= HARD_PCT * CONTEXT_LIMIT:
        evict_and_summarise(state)

    return response.text


def apply_memory_tool(state: AgentState, tc) -> None:
    if tc.name == "core_memory_append":
        block = tc.args["block"]
        state.working_context[block] = state.working_context.get(block, "") + tc.args["content"]
    elif tc.name == "core_memory_replace":
        state.working_context[tc.args["block"]] = tc.args["content"]
    elif tc.name == "archival_memory_insert":
        rec = MemoryRecord(
            id=new_id(),
            tier="semantic",
            subject_id=state.subject_id,
            text=tc.args["content"],
            provenance=Provenance(
                source_turn_id=state.fifo_queue[-1].get("id", ""),
                written_at=now(),
                written_by="assistant",
                confidence=float(tc.args.get("confidence", 0.6)),
            ),
            tokens=count_tokens(tc.args["content"]),
        )
        state.store.write(rec)
    elif tc.name == "archival_memory_search":
        hits = state.store.recall(state.subject_id, tc.args["query"], budget_tokens=500)
        # append as a tool-result turn the model will see on the next iteration
        state.fifo_queue.append({"role": "tool", "tool_name": tc.name, "content": render_hits(hits)})
    elif tc.name == "conversation_search":
        hits = recall_from_episodic(state.store, state.subject_id, tc.args["query"])
        state.fifo_queue.append({"role": "tool", "tool_name": tc.name, "content": render_hits(hits)})


def evict_and_summarise(state: AgentState) -> None:
    K = 6
    oldest = state.fifo_queue[:K]
    summary = summarise(oldest)
    state.working_context["summary"] = state.working_context.get("summary", "") + "\n" + summary
    # push raw originals to episodic storage before dropping from fifo
    for msg in oldest:
        state.store.write(MemoryRecord(
            id=new_id(), tier="episodic", subject_id=state.subject_id,
            text=msg["content"],
            provenance=Provenance(
                source_turn_id=msg.get("id", ""), written_at=now(),
                written_by=msg["role"], confidence=1.0,
            ),
            tokens=count_tokens(msg["content"]),
        ))
    state.fifo_queue = state.fifo_queue[K:]
```

What this minimal version deliberately skips (and defers to later chapters or
peer systems):

- **Semantic indexing of archival memory.** The `MemoryStore.recall(...)` call
  is doing the work; chapter 05 wires that to a real embedding / vector-index
  backend (Mem0 or Letta's archival store).
- **Procedural tier.** Chapter 03 adds it; the minimal loop above just has
  the four MemGPT-native tiers.
- **Retention and forget.** Chapter 06 adds `forget(...)` and TTL plumbing; the
  minimal loop above does not expire anything.
- **Tool-definition craft.** The `MEMORY_TOOLS` list above is a sketch;
  mod-105 is where the real design of tool descriptions, JSON schemas, and
  argument names lives.
- **Observability.** Every memory tool call should emit a trace span. Mod-111
  is where that goes; stub it to `print(...)` for the exercise.

## What the paper is good at, and what you still have to decide

What MemGPT handed us:

- A clean OS metaphor that makes "page in / page out of context" a shared
  vocabulary.
- A function-call-driven loop where the model participates in its own memory
  management.
- A specific two-tier main-context layout (system + working + FIFO) you can
  copy.
- The eviction-is-write-first discipline — never delete raw turns without
  summarising + archiving first.

What is still yours:

- **Tier taxonomy beyond the four it names.** Procedural tier, confidence
  gating, PII classes. Chapter 03.
- **Promotion / demotion / eviction *between* tiers.** The paper describes
  eviction from FIFO; it does not say when to promote working-context content
  to archival, or when to demote stale archival records.
- **The read-side budget.** MemGPT shows the model *doing* recall via tool
  calls; your policy still decides how many bytes of recall fit into
  slot 7 on a given call.
- **Governance — retention, erasure, scoping.** Chapter 06.
- **Evaluation.** The paper shows some task-level win numbers; your deployment
  needs envelope-side evals (mod-108) plus write-side evals that MemGPT does
  not define.

A good self-check: if a stakeholder asks "why did the agent not remember X
from yesterday," your system should let you *replay* the write that should
have happened. The minimal loop above plus observability from mod-111 gets
you there; MemGPT-the-paper alone does not.

## Pitfalls specific to this loop

- **Letting tool calls run forever.** `while True` without a tool-call budget
  is a classic bug — the model loops `core_memory_append` into itself. Cap
  the number of tool calls per `step(...)` (6–10 is a reasonable default)
  and treat the cap as a `step` failure.
- **Summarising at warning threshold too.** Only *hard* threshold triggers
  the unconditional summariser. At warning threshold you *tell the model*,
  but you do not act yourself; letting both loops fire causes double-
  compression.
- **Not showing the model its own memory edit.** After `core_memory_append`,
  re-invoke the model on the next iteration with the updated envelope. If
  you return text to the user on the same turn as a memory edit, the memory
  edit is invisible to the response.
- **Writing low-confidence inferences straight into archival memory.** Every
  `archival_memory_insert` should carry a `confidence` in its provenance.
  Chapter 03 adds a write-gate; chapter 06 adds PII gating.

## Summary

- MemGPT (Packer et al. 2023) is the canonical context-as-OS framing: the
  model participates in its own memory management via function calls over
  two tiers (main context, external context).
- Main context splits into system instructions, working context, and FIFO
  queue; external context splits into recall storage and archival storage.
- The control loop is: render → check thresholds → model turn → if tool
  calls, apply and re-invoke, else emit text → on hard threshold,
  summarise + evict.
- Eviction is *write-first*: summarise into working context and archive
  originals before deleting raw turns.
- The paper is a blueprint, not a policy. Tier taxonomy beyond the native
  four, promotion / demotion between tiers, retention and forget, write-side
  evals — all still yours. Chapter 03 picks up the taxonomy.

Chapter 03 picks up the five-tier taxonomy — including procedural memory,
which MemGPT does not formalise — and authors the promotion / demotion /
eviction policy between them.
