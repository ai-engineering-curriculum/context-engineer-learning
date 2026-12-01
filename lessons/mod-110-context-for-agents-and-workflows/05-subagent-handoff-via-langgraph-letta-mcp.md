# Subagent Context Handoff — LangGraph, Letta, MCP

## Motivation

Chapters 02–04 treated the trajectory as a single stream: one
scratchpad, one state object, one series of phases. Real
production agents branch. A planner hands a sub-task to a
specialist; a tool call is backed by an LLM-powered worker; a
long-running task is handed off to a session that continues the
next day; a workflow invokes a "sub-flow" that itself has its own
agent inside it.

Every one of those is a **subagent handoff**. The parent agent
is passing bounded state to a child, the child does work in a
context it owns, and the child returns something to the parent.
The context engineer owns the contract that describes:

- **Parent-to-child context delivery.** What slice of state does
  the parent hand to the child, in what shape, with which trust
  tags.
- **Child's internal envelope.** What the child sees, which
  mod-110 chapter-02 phase shapes apply to it, how its own
  scratchpad relates to the parent's.
- **Child-to-parent return.** What the child returns — not its
  raw scratchpad, but a structured return — and how the parent
  absorbs it.

This chapter walks the contract once in the abstract, then reads
it against three concrete primitives — **LangGraph**, **Letta**,
and the **Model Context Protocol (MCP)** — each of which
implements a specific slice of the general contract.

Chapters 06 and 07 argue a strong policy claim: *most* times a
team reaches for a subagent, context continuity would have worked
better. That argument lives there. The present chapter teaches
the contract you ship *when* a subagent is the right shape
(usually: strong tool-space specialisation, heavy parallelism,
long-horizon hand-off between sessions, or external-process
integration via MCP).

## The handoff contract, abstractly

The contract is a four-tuple:

```
Handoff(
    delivery:  ParentToChild — what the parent passes in
    worker:    Child — the subagent and its envelope
    return:    ChildToParent — what the child returns
    absorb:    Parent-absorbs-return — how the parent's state updates
)
```

Each slot has a canonical minimum shape:

### `delivery` — ParentToChild

```python
@dataclass
class ParentToChild:
    handoff_id: str                      # unique id for this handoff
    child_role: str                      # which specialist / sub-flow
    task: dict                           # the bounded task description
    required_context: list[dict]         # facts the child needs to do the work
    tool_allowlist: list[str]            # the tools the child may call
    budget: dict                         # steps / tokens / wall-clock
    parent_trajectory_id: str            # for replay
    return_schema: dict                  # the shape the parent expects back
    trust_frame: dict                    # trust-tag policy for the child
```

Four properties worth naming:

- **`task` is bounded.** The parent is handing a child a
  sub-problem, not the user's original goal. "Summarise this
  document" (bounded), not "answer the user's question"
  (unbounded). If the child needs the user's original goal to
  judge relevance, that is one of `required_context` — a *fact*
  the child reads, not the task the child owns.
- **`required_context` is a short list of facts.** Not the
  parent's scratchpad. Typically five to twenty entries, each a
  quoted fact with its trust tag and source turn_id. The child's
  envelope slot 3 is *derived from* `required_context`; the
  parent's scratchpad is not teleported.
- **`tool_allowlist` is explicit.** The child may call these
  tools and no others. Mod-109 ch. 04's least-privilege rule
  applies verbatim.
- **`return_schema` is a structured spec.** The child cannot
  improvise its return shape. The parent will validate against
  this schema.

### `worker` — the child agent

The child runs its own agent loop (chapters 02–04). Its
scratchpad is its own; its compaction policy is its own; its
phases are its own. From the child's perspective, the
`ParentToChild` fields become slots in its initial envelope:

| Parent-to-child field | Child's envelope slot |
|---|---|
| `task` | Slot 2 (task) |
| `required_context` | Slot 3 (history, as a "facts handed from parent" preamble) or slot 4 (retrieved knowledge) depending on content |
| `tool_allowlist` | Slot 5 (tool definitions), filtered |
| `budget` | Slot 6 (constraints) |
| `trust_frame` | Slot 6 (constraints) and the child's trust-tag enforcement at tool calls |
| `return_schema` | Slot 1 (system preamble) — "return a JSON matching this schema" |

The child is otherwise a normal mod-110 agent. It can have its
own E₁/E₂/E₃/E₄ phases. It can spawn its own subagents (recursion
is permitted; the handoff_id chain gives replay a parent → child →
grandchild path to reconstruct).

### `return` — ChildToParent

```python
@dataclass
class ChildToParent:
    handoff_id: str                       # matches ParentToChild.handoff_id
    status: Literal["ok", "partial", "failed", "declined"]
    result: dict                          # matches ParentToChild.return_schema
    summary: str                          # <500 token prose summary of what was done
    facts_added: list[dict]               # per-fact: content, trust_tag, source
    cost: dict                            # tokens, wall-clock, tool calls
    scratchpad_handle: Optional[str]      # pointer to child's full scratchpad in cold storage
    unresolved: list[str]                 # open questions the child could not resolve
```

Three properties:

- **The return is structured.** The parent does not read the
  child's scratchpad; it reads `result`, `summary`, and
  `facts_added`.
- **`scratchpad_handle` is a pointer.** The parent *can*, but
  typically does not, fetch the child's full scratchpad. Mod-111
  replay uses the handle for investigation; the agent loop
  operates on the summary.
- **`status` is an enumeration, not a boolean.** A `partial`
  child return is first-class: the parent chooses whether to
  retry, replan around the partial, or treat as failure. A
  `declined` return (child refused the task, e.g., because a
  tool-allowlist violation would be needed) is distinct from a
  `failed` return (child tried and failed).

### `absorb` — parent updates its state

On receiving a `ChildToParent`:

1. Write a scratchpad turn in the parent with
   `trust=subagent_return`, the `result` field as content, and
   `tag_inheritance` set from the child's `facts_added` trust
   tags.
2. For each entry in `facts_added`, append to the parent's
   `key_facts_learned` ledger (as if the parent had learned the
   fact itself, but with trust tag preserved).
3. If `status="failed"` or `"partial"`, append a
   `FailedStepAnnotation` describing what the child could not
   do, so the next parent actor envelope sees it.
4. Record cost against the parent's budget.
5. Store the `scratchpad_handle` for replay.

The parent's next actor envelope reads the new scratchpad turn.
It does *not* read the child's full scratchpad; it reads the
child's structured return.

## The abstract contract, as code

A minimal implementation of the handoff loop:

```python
# agents/handoff.py
def hand_off(parent_state, child_spec: dict, *,
              child_framework) -> ChildToParent:
    """Run a subagent and return the structured result."""
    hid = mint_id("handoff")
    delivery = ParentToChild(
        handoff_id=hid,
        child_role=child_spec["role"],
        task=child_spec["task"],
        required_context=select_required_facts(parent_state, child_spec),
        tool_allowlist=child_spec["tools"],
        budget=child_spec["budget"],
        parent_trajectory_id=parent_state.scratchpad.trajectory_id,
        return_schema=child_spec["return_schema"],
        trust_frame=parent_state.trust_frame,
    )

    child_runner = child_framework.spawn(delivery)
    ret = child_runner.run()   # ChildToParent

    validate(ret.result, delivery.return_schema)
    parent_state.scratchpad.append(
        ScratchpadTurn(
            turn_id=mint_id("subret"),
            role="system",
            content=ret.result,
            trust_tag="subagent_return",
            phase=parent_state.current_phase(),
            step_idx=parent_state.current_step_idx,
            outcome=ret.status if ret.status in ("ok", "failed") else "partial",
        )
    )
    for fact in ret.facts_added:
        parent_state.key_facts.append(fact)
    if ret.status != "ok":
        parent_state.scratchpad.append(
            failure_annotation(hid, ret.status, ret.unresolved)
        )
    parent_state.budget.consume(ret.cost)
    parent_state.subagent_log.append({"handoff_id": hid,
                                       "scratchpad_handle": ret.scratchpad_handle})
    return ret
```

This is the pattern the three framework walks below each
implement with their own primitives.

## LangGraph — state-machine primitives

LangGraph (LangChain's stateful-agent framework) models an agent
as a **state graph**: nodes are agent steps or tool invocations,
edges are transitions between them, the shared **state object**
threads through every node, and conditional edges let the graph
loop, branch, or hand off to a sub-graph.

Subagent handoff in LangGraph has three idiomatic shapes:

### Shape 1 — sub-graph invocation

A LangGraph node can invoke a *sub-graph* with its own state. The
parent packages a `delivery`-equivalent, the sub-graph runs, and
the parent node reads the sub-graph's final state. The contract:

- Parent's state object contains fields the sub-graph needs; they
  are passed in on invocation.
- Sub-graph's state object is defined independently (its schema
  can differ from the parent's).
- Return is the sub-graph's final state projected onto a return
  dict the parent node knows how to consume.

Reading this against the abstract contract:

| Abstract contract | LangGraph primitive |
|---|---|
| `ParentToChild` | Fields of the parent state passed into sub-graph invocation; sub-graph's input schema is the delivery contract. |
| `worker` / child's envelope | Sub-graph's own nodes and its state object. |
| `ChildToParent` | Sub-graph's output schema; the parent node reads specific fields back. |
| `absorb` | Parent node writes sub-graph output into its own state. |

### Shape 2 — Send API (fan-out)

LangGraph's `Send` primitive lets one node dispatch multiple
parallel sub-calls to a target node, each with its own state slice.
This is the parallel-subagent shape: parent sends N tasks to N
worker nodes, waits for all N to return, absorbs.

The contract above is still the right template, with the parent
expecting N `ChildToParent` returns and absorbing in bulk.

### Shape 3 — Command-based routing

LangGraph's `Command` lets a node return not just state updates
but also routing directives — e.g., "go to node X with this state
update." This can implement a planner-to-actor handoff without a
sub-graph: the planner node returns a `Command` targeting the
actor node, the shared state carries the plan.

This is *not* a subagent handoff in the strict sense (the state is
shared, not scoped); but the contract still applies at the
"bounded task, bounded return" level.

### What LangGraph gives you and what it doesn't

Gives you:

- **Persisted state.** LangGraph's checkpointer stores the state
  object after each node, so a trajectory can resume after a
  pause. This is chapter 03's "persisted scratchpad" surface at
  framework altitude.
- **Human-in-the-loop.** A node can pause and wait for a human
  input before continuing; the state carries through. Relevant
  for workflows where a subagent is literally a human.
- **Replay.** The checkpointer log is mod-111's primary replay
  surface for LangGraph-based agents.

Doesn't give you:

- **Trust-tag enforcement on sub-graph boundaries.** LangGraph
  passes state across sub-graph boundaries by reference-equality
  or schema-based mapping; it does not know that a field was
  trust-tagged `retrieved` in the parent and must stay that way
  in the child. You must encode trust tags *in* the state
  schema explicitly.
- **Return-schema validation.** LangGraph nodes return whatever
  the function body returns; schema validation is on you.
- **Compaction policy.** The chapter-04 continuous compaction is
  a function you implement; LangGraph does not auto-compact the
  state.

Exercise 03 asks you to stand up the handoff contract on a
LangGraph agent and name each gap.

## Letta — memory-tier primitives

Letta (formerly MemGPT, after the paper "MemGPT: Towards LLMs as
Operating Systems", Packer et al., 2023) is a framework built
around *agent memory as a first-class tier*. Its model: the agent
has a working context (what is in the current envelope) plus a
set of memory tiers (core memory, recall memory, archival
memory), and the agent uses memory-management tools to read / write
these tiers.

Subagent handoff in Letta reads differently from LangGraph because
Letta's "handoff" is often *to the same agent at a later time*
(the agent is paused, resumed, or the memory is shared across
sessions). The relevant primitives:

- **Shared memory blocks.** Letta lets multiple agents share a
  memory block; a parent and child can both read / write a
  shared block. This is a handoff primitive in the sense that
  the parent writes facts the child reads.
- **Agent-to-agent tool calls.** Letta agents can call *other
  Letta agents* as tools. The parent agent invokes the child
  agent with a message; the child runs, returns a message,
  parent absorbs.
- **Archival memory.** Facts promoted to archival memory by the
  parent are visible to the child (if the memory is shared).
  This is a long-horizon handoff — the "subagent" is often the
  same agent across sessions.

Reading against the abstract contract:

| Abstract contract | Letta primitive |
|---|---|
| `ParentToChild` | Message to child agent + shared memory block contents. |
| `worker` / child's envelope | Child agent's working context assembled from message + its own memory tiers. |
| `ChildToParent` | Child's return message. |
| `absorb` | Parent writes to its own working context; optionally promotes facts to shared archival memory. |

Letta's angle on this contract is that **continuity across time**
is the primary case. The handoff is not "parent spawns ephemeral
child"; it is "same agent, later; or peer agent with shared
memory." Which brings the chapter-07 Manus thesis into sharp
focus: continuous memory is the context-engineer's craft; multi-
agent architectures are often a disguised version of "we didn't
install shared memory."

### What Letta gives you and what it doesn't

Gives you:

- **Explicit memory tiers.** Core / recall / archival are
  first-class; mod-104's tiering shows up natively.
- **Agent-as-persistent-entity.** The agent has state that
  outlives any single session, which is the right model for
  long-horizon work.
- **Memory-edit tools.** The agent can call `memory_insert`,
  `memory_update`, etc., which mod-104 and this chapter both
  treat as the right shape for self-managed memory.

Doesn't give you:

- **Rich sub-flow orchestration.** LangGraph's state-machine
  shape fits "many ordered steps" better; Letta's shape fits
  "persistent agent" better.
- **Phase-aware envelopes.** The chapter-02 E₁/E₂/E₃/E₄ split
  is not natively represented in Letta; if you need it, you
  implement it on top.

## Model Context Protocol (MCP) — external-process primitives

MCP (Anthropic, 2024) is a protocol — not a framework — that
standardises how an AI application exposes context to a model.
An MCP server offers *resources* (passive content: files, API
responses, data), *tools* (executable actions), and *prompts*
(templated context slices). An MCP client (the application
hosting the agent) consumes these primitives into the model's
envelope.

MCP is not, by itself, a subagent framework. It becomes one at
the handoff boundary in two specific ways:

### Shape 1 — MCP server as external subagent

An MCP server can be backed by *itself* an LLM — for instance, a
"search specialist" MCP server that exposes a `deep_search` tool,
whose implementation is a multi-step agent run inside the server.
From the parent agent's perspective, the call is a tool call; from
the server's perspective, the implementation is a subagent run.

Reading against the abstract contract:

| Abstract contract | MCP shape |
|---|---|
| `ParentToChild` | MCP tool-call arguments. |
| `worker` / child's envelope | The MCP server's own agent envelope (opaque to the parent). |
| `ChildToParent` | MCP tool-call return (JSON per the tool's output schema). |
| `absorb` | Parent writes the tool result to its scratchpad as a normal observation. |

The *return schema* of the MCP tool is the contract. Everything
else in the abstract contract (trust tags, budget, required
context) is either implicit (trust tag = `tool_result`; budget =
the parent's tool-call quota) or has to be negotiated out of band.

### Shape 2 — MCP prompts as handoff deliverables

An MCP server can expose named *prompts* — parameterised context
slices the client can request. When a parent agent decides a
specialist is needed, it can request a prompt from a specialist
MCP server, inject the prompt into the next envelope, and let the
same model continue — effectively *acting as* the specialist for a
few steps. This is subagent-as-prompt.

The handoff contract here lives on the prompt's design:

- The prompt's *parameters* are the delivery contract.
- The prompt's *content* is the child's envelope.
- There is no formal return; the agent's output after injecting
  the prompt is the return.

This shape is lighter-weight than Shape 1 (no separate agent
loop), and it is where MCP's "context standardisation" claim
really lives. Chapter 05 of mod-105 covers MCP itself; the
chapter-05 handoff reading here is what's new.

### What MCP gives you and what it doesn't

Gives you:

- **Standardised shape.** Any application / framework that
  speaks MCP can consume a server you write.
- **Resource discovery.** The parent agent can list resources
  and prompts; chapter 05 of mod-105 walks the discovery
  surface.
- **Separation of concerns.** The specialist's context (its
  memory, its tool definitions) lives in the server; the
  parent agent only sees the contract surface.

Doesn't give you:

- **Trust propagation across the MCP boundary.** Content that
  enters the parent's envelope via an MCP resource / tool /
  prompt is `trust=tool_result` or `trust=retrieved` on arrival.
  Any trust tagging the MCP server did internally does not
  cross the boundary without explicit encoding (e.g., MCP
  resource metadata fields).
- **Budget enforcement across the boundary.** The parent
  bounds the tool call's latency; it does not bound the MCP
  server's internal token spend unless the server exposes
  that in its own budget.
- **Replay across the boundary.** The parent's replay has the
  MCP tool call and return; it does not have the server's
  internal trajectory unless the server emits its own replay
  log and the application correlates them.

## A side-by-side

```
                       LangGraph               Letta               MCP
                       ─────────────           ─────────────       ─────────────
Primary shape          State-graph with        Persistent agent    Protocol — server
                       nodes and edges         with memory tiers   exposes resources /
                                                                   tools / prompts
Handoff primitive      Sub-graph / Send /      Shared memory       Tool call to
                       Command                 block; agent-as-    external MCP
                                               tool                server
Scoping                State object scoped     Memory block        Tool-call return
                       by sub-graph            visibility          schema
Continuity across      Checkpointer           Native (archival    Opaque (server
sessions                                       memory)             owns its state)
Trust-tag enforcement  You encode in           You encode in       You encode in
                       state schema            memory tag          resource metadata
Phase-aware envelope   You implement           You implement       Prompts can shape
                                                                   it per request
Best fit               Fan-out / fan-in,       Long-horizon        Cross-process
                       ordered steps,          personal agent,     integration,
                       workflows               shared memory       standardised
                                               across agents       ecosystem
```

## Common pitfalls at the handoff boundary

- **Teleporting the parent scratchpad into the child.** Looks
  like a safe default; is actually the worst case. The child's
  envelope bloats; the child spends attention budget on parent
  context that is not relevant to the bounded task; the child
  may call tools the parent did not allowlist because it sees
  them in the parent's history. Pass `required_context` — a
  curated list of facts — not the raw scratchpad.

- **No return schema.** The child returns free-form text; the
  parent parses it heuristically; the parse breaks when the
  child's output changes format. Always require a structured
  return schema and validate.

- **No tool allowlist.** The child inherits the parent's full
  tool set. Mod-109 ch. 04's least-privilege rule violated.
  Allowlist per handoff.

- **No budget.** The child runs until it decides to stop. The
  parent's cost budget is not enforced across the boundary.
  Specify budget in the delivery.

- **Trust tags dropped at the boundary.** A `trust=tool_result`
  fact in the parent's state is passed to the child as
  `required_context` without the tag; the child treats it as
  trusted. Trust tags must cross the boundary explicitly;
  `trust_frame` field in the delivery carries the policy.

- **Mixing LangGraph state and ad-hoc Python state.** The agent
  stores some trajectory state in LangGraph's state object and
  some in Python module-level variables; replay (mod-111)
  reconstructs the former but not the latter. Keep all
  trajectory state in the framework's state primitive.

- **Shared Letta memory used as "quiet channel".** A parent
  writes to a shared memory block; a child reads it. The parent's
  design does not treat that block as a handoff delivery
  (no handoff_id, no schema), but the system behaves as if there
  is a handoff. Replay cannot reconstruct the implicit contract.
  Prefer explicit handoff tool calls.

- **MCP server with no trust-tag metadata.** All MCP content
  enters the parent as `trust=tool_result` by default; if the
  server has stronger trust guarantees (e.g., an internal
  retrieval-only MCP server pulling from a vetted corpus), encode
  that in resource metadata and have the parent's assembler
  honour it.

- **Treating handoff cost as "part of the agent." The parent's
  budget bookkeeping counts child cost in a lump, but by the
  time the agent debug reveals cost explosion, the attribution
  is lost. Record cost per handoff separately.

## Where this hands off

- **Chapter 06** picks up the Cognition argument: *most* times
  you reach for a subagent, you are solving a context problem
  with architecture. The handoff contract in this chapter is
  what you ship *when* subagents are the right shape — knowing
  that "none at all" is often the better answer.
- **Chapter 07** picks up the Manus argument: the concrete
  craft that makes single-agent trajectories work well; the
  handoff contract's mechanical overhead becomes a real tax
  when continuity would do.
- **Chapter 08** draws the ownership line vs.
  `agentic-ai-engineer` — that peer owns the *decision* to use
  subagents and the orchestration architecture; this role owns
  the *contract* at every boundary the orchestration crosses.
- **Mod-111** owns the replay surface across subagent
  boundaries; the `handoff_id` chain is the primary data for
  cross-boundary reconstruction.

## Summary

- A subagent handoff is a four-part contract: delivery
  (parent → child), worker (child's own agent loop), return
  (child → parent), absorb (parent updates state).
- Delivery carries a bounded task, curated required-context
  facts, explicit tool allowlist, budget, return schema, and a
  trust frame. Not the raw parent scratchpad.
- Return is structured (not free-form), typed by the delivery's
  return schema, carries a status enum (`ok` / `partial` /
  `failed` / `declined`), and includes a scratchpad handle for
  replay.
- LangGraph implements the contract via sub-graphs and Send /
  Command primitives on a typed state object; strong at ordered
  workflows and fan-out.
- Letta implements continuity across sessions via shared memory
  tiers and agent-as-tool; strong at long-horizon work and
  "same agent later" shapes.
- MCP implements external-process handoffs via server tools /
  resources / prompts; strong at cross-process integration and
  standardised ecosystems.
- Pitfalls: teleporting the parent scratchpad, missing return
  schemas, missing tool allowlists, missing budgets, dropped
  trust tags across boundaries, ad-hoc Python state outside the
  framework's state object, quiet-channel memory writes without
  a formal handoff.

Chapter 06 picks up the Cognition essay: the argument that
*context continuity beats architectural multiplicity*, and what
that means for when to reach for the contract this chapter spec'd.
