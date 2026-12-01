# Short-Term Memory with LangChain and LangGraph

## Motivation

Short-term memory and the summarisation buffer (tiers 1 and 2 from chapter
03) are the tiers you touch *every call*. Even features that never ship a
semantic store still need to decide: how many turns fit, what gets trimmed,
when does it get summarised, who writes the summary, where does the summary
live. This is the tier where the budget bites first — in mod-106 terms, the
cache-affecting layout is almost entirely about these two tiers.

LangChain and LangGraph ship opinionated primitives for all of this. They
are not the only options — the OpenAI Agents SDK, Anthropic's SDK with
your own buffer, Letta's main-context model from chapter 02, or a hand-
rolled `list[Message]` are all fine — but LangGraph in particular has
become the reference for "stateful graph of model + tools with persistent
short-term and long-term memory" in the open-source ecosystem, and its
abstractions (`MessagesState`, `BaseCheckpointSaver`, `BaseStore`,
`SummarizationNode`) are the ones most other systems are now defined
against.

This chapter is at the depth a context engineer needs — enough to pick the
right primitive for the slot-7 short-term layer and to size its token budget
defensibly, not enough to replace the LangChain / LangGraph docs. Treat the
code sketches as pseudocode against the live API; the authoritative version
is at the vendor docs linked in `resources.md`.

## The primitives, at a glance

| Primitive | What it is | Where it lives in slot 7 |
|---|---|---|
| **`ConversationBufferMemory`** (LangChain, legacy) | A simple accumulating buffer of messages, no bound. | The naive "just keep everything" short-term tier. |
| **`ConversationBufferWindowMemory`** | A fixed-size window: the last N messages only. | Short-term tier with a *message-count* bound. |
| **`trim_messages(...)`** (LangChain core) | A pure function that drops messages according to a strategy (token count, message count, strategy "first"/"last"). | Short-term tier with a *token-count* bound; the recommended primitive. |
| **`ConversationSummaryBufferMemory`** (LangChain, legacy) | A buffer that, when it exceeds a token budget, summarises the *oldest* messages via an LLM and keeps the summary + the newer messages. | Summarisation buffer tier *coupled* to short-term; a working implementation of MemGPT's eviction loop. |
| **`MessagesState`** (LangGraph) | The canonical state shape for graphs that hold a conversation — a dict with a `messages` list that composes with LangChain message types. | The short-term tier, as persisted state in a graph node. |
| **`SummarizationNode`** / `langmem.short_term.SummarizationNode` | A LangGraph node that watches the messages list and compresses oldest-first when a token budget is exceeded. | The summarisation-buffer tier, implemented as a graph node. |
| **`BaseCheckpointSaver`** (LangGraph) | Persistence for the entire graph state (messages + custom fields) across turns and processes. | The *persistence* under short-term memory: what makes it survive restart. |
| **`BaseStore`** (LangGraph) | A key-value store (optionally embedding-indexed) for *long-term* memory that threads across sessions. | Not short-term — covered in chapter 05 alongside Letta / Mem0. |

A good mental model: LangChain gives you *functions* (`trim_messages`,
summarisers) and LangGraph gives you *stateful nodes* that compose those
functions into a running graph. For a one-shot chatbot the functions are
enough; for a long-running agent with multiple tools and persistence, the
graph is the natural shape.

## Pattern 1 — fixed-window short-term buffer

The simplest useful shape: keep the last N messages, drop the rest. Fine
for low-stakes chat, low-tool-count agents.

```python
from langchain_core.messages import trim_messages
from langgraph.graph import StateGraph, MessagesState
from langchain_core.messages import SystemMessage

MODEL_CTX = 8_000           # the window of your chosen model
SHORT_TERM_BUDGET = 3_500   # how much of that budget slot 7 gets
SYSTEM_PROMPT = SystemMessage("You are a helpful assistant.")

def trim_node(state: MessagesState) -> MessagesState:
    kept = trim_messages(
        state["messages"],
        max_tokens=SHORT_TERM_BUDGET,
        strategy="last",                 # keep the most recent
        token_counter=count_tokens_for_model,  # provider-specific
        include_system=True,
        start_on="human",                # trim boundaries land on a human turn
    )
    return {"messages": kept}

graph = StateGraph(MessagesState)
graph.add_node("trim", trim_node)
graph.add_node("respond", respond_node)
graph.set_entry_point("trim")
graph.add_edge("trim", "respond")
app = graph.compile()
```

Four decisions this code encodes, each of which can bite you:

- **`strategy="last"`.** Keep the newest messages. The alternative,
  `strategy="first"`, is useful mostly when the *beginning* of a conversation
  carries the important setup (rare in chat). Chapter 03 selection policies
  transfer: "best in the middle" via *Lost in the Middle* does not usually
  apply to short-term; recency almost always wins here.
- **`include_system=True`.** The system message sits at the start of the
  messages list and must survive every trim. Omitting this flag will quietly
  drop it under budget pressure.
- **`start_on="human"`.** The trimmed window should begin on a human turn so
  the tool-call / tool-result pairing is not fractured mid-exchange. Dropping
  only an assistant turn without the preceding tool results breaks the
  model's reconstruction of what happened.
- **`token_counter=...`.** Use the provider's tokeniser, not a character
  count. `tiktoken` for OpenAI, Anthropic's `count_tokens` endpoint for
  Claude, Google's `count_tokens` for Gemini. Guessing budgets with
  `len(text) // 4` will give you a 15–30% error that compounds across turns.

## Pattern 2 — rolling summarisation buffer

The next shape up. When short-term pressure hits, the oldest messages are
*summarised* into a block that stays in the envelope; the raw messages fall
out. This is the LangChain `ConversationSummaryBufferMemory` idea, now
usually implemented as a LangGraph node (`langmem.short_term.SummarizationNode`
or hand-rolled). It is also the exact shape of MemGPT's eviction loop from
chapter 02.

```python
from langchain_core.messages import SystemMessage, AIMessage
from langgraph.graph import StateGraph, MessagesState

CTX_LIMIT        = 8_000
SOFT_THRESHOLD   = int(CTX_LIMIT * 0.75)
HARD_THRESHOLD   = int(CTX_LIMIT * 0.90)
SUMMARY_KEEP_N   = 8                 # keep this many recent messages after summarising

class State(MessagesState):
    summary: str                     # the rolling summary (tier 2)

def summarise_node(state: State) -> State:
    tokens = count_tokens(state["messages"]) + count_tokens(state.get("summary", ""))
    if tokens < SOFT_THRESHOLD:
        return {}                    # no-op
    # Everything older than the last SUMMARY_KEEP_N messages gets summarised
    older = state["messages"][:-SUMMARY_KEEP_N] if len(state["messages"]) > SUMMARY_KEEP_N else []
    if not older:
        return {}
    prior_summary = state.get("summary", "")
    new_summary = call_summariser(
        prior_summary=prior_summary,
        new_turns=older,
    )
    return {
        "summary": new_summary,
        "messages": state["messages"][-SUMMARY_KEEP_N:],   # drop the older raw turns
    }

def respond_node(state: State) -> State:
    system_with_summary = SystemMessage(
        content=SYSTEM_PROMPT_TEXT
        + "\n\n<prior_conversation_summary>\n"
        + state.get("summary", "(none yet)")
        + "\n</prior_conversation_summary>",
    )
    envelope = [system_with_summary] + state["messages"]
    response = model.invoke(envelope)
    return {"messages": [response]}

graph = StateGraph(State)
graph.add_node("summarise", summarise_node)
graph.add_node("respond", respond_node)
graph.set_entry_point("summarise")
graph.add_edge("summarise", "respond")
```

Decisions this shape encodes:

- **Two thresholds, not one.** `SOFT_THRESHOLD` = summarise forward; keep
  running. `HARD_THRESHOLD` = refuse to call the model without an eviction
  pass (not shown; add an explicit raise or a stricter re-run). This mirrors
  chapter 02's warning / hard distinction.
- **The summary is persisted next to the messages.** It lives in graph state
  (`state["summary"]`), which is itself persisted by whichever
  `BaseCheckpointSaver` is attached. A summary that is recomputed from
  scratch every call is wasteful and non-deterministic.
- **The summariser is incremental.** `call_summariser(prior_summary, new_turns)`
  takes the previous summary as input and emits an updated one. A
  from-scratch summarisation on every eviction event erodes earlier content.
- **`SUMMARY_KEEP_N` is small.** Keep enough raw turns for the model to see
  current conversational context (6–10 is typical). Keep fewer and the model
  loses local coherence; keep more and the summariser never gets room.
- **The summary enters the envelope *inside the system message*, wrapped in
  a tag.** Chapter 04 of mod-103 (chunk formatting) argues this at length —
  explicit wrappers measurably help the model read structured content.

An important subtlety: the summariser prompt is itself a context-
engineering artifact. Underspecified ("Summarise the above conversation")
produces lossy-and-wandering summaries. The prompt should name what to
*preserve* — subject identity, unresolved questions, decisions made,
outstanding tasks — and what to *drop* — pleasantries, token-level style.
Treat the summariser prompt as part of the slot-1 corpus.

## Pattern 3 — persistence across processes

Everything above lives in a graph. To make short-term memory *outlive the
process* (survive restarts, run across workers), LangGraph needs a
`BaseCheckpointSaver`. The in-memory default is for dev only; production
uses `PostgresSaver` or `SqliteSaver`.

```python
from langgraph.checkpoint.postgres import PostgresSaver

checkpointer = PostgresSaver.from_conn_string(DB_URL)
checkpointer.setup()                    # creates the tables on first run

app = graph.compile(checkpointer=checkpointer)

config = {"configurable": {"thread_id": f"user:{user_id}"}}
app.invoke({"messages": [HumanMessage(user_msg)]}, config=config)
```

Three things to notice:

- **`thread_id` is the session key.** A missing or reused `thread_id` is how
  conversations cross-contaminate. In the chapter-01 vocabulary this is the
  short-term tier's `subject_id`.
- **The saver persists the *whole state*** — `messages`, `summary`, any
  custom fields. Promotion of content to the summary (pattern 2) is durable
  for free once the saver is attached.
- **Checkpoints are the replay surface.** Mod-111 picks up replay; the saver
  is what makes it possible. Choose Postgres over SQLite for anything you
  will need to query later (per-thread history, incident replay).

Your platform peer (chapter 01's second surface) owns the Postgres
instance, the backup policy, the migrations. You own which fields go into
state and what their meaning is.

## Pattern 4 — handing short-term content off to long-term tiers

Short-term is not where facts live permanently. When pattern 2 evicts
content, the raw evicted messages should land in the episodic tier (chapter
03 promotion rule). In LangGraph, that is a second node that runs alongside
summarisation and writes to a `BaseStore` or to your `MemoryStore` from
chapter 01. Chapter 05 wires this up with Letta / Mem0 as the long-term
backend.

Here the shape, so pattern 2 above does not pretend to be complete:

```python
def summarise_node(state: State) -> State:
    tokens = count_tokens(state["messages"]) + count_tokens(state.get("summary", ""))
    if tokens < SOFT_THRESHOLD:
        return {}
    older = state["messages"][:-SUMMARY_KEEP_N] if len(state["messages"]) > SUMMARY_KEEP_N else []
    if not older:
        return {}

    new_summary = call_summariser(prior_summary=state.get("summary", ""), new_turns=older)

    # Promotion: raw evicted turns → episodic tier of the long-term store
    for m in older:
        memory_store.write(MemoryRecord(
            id=new_id(),
            tier="episodic",
            subject_id=state["subject_id"],
            text=serialise(m),
            provenance=Provenance(
                source_turn_id=getattr(m, "id", ""),
                written_at=now(),
                written_by=m.type,            # "human" | "ai" | "tool"
                confidence=1.0,               # raw turns; no inference
            ),
            tokens=count_tokens(m),
        ))

    return {
        "summary": new_summary,
        "messages": state["messages"][-SUMMARY_KEEP_N:],
    }
```

This is what MemGPT's "eviction is write-first" discipline looks like in
LangGraph.

## Sizing the short-term budget

A short-term budget is not just "what fits in the window." Slot 7 competes
with the rest of the envelope — system prompt, tool definitions, retrieved
documents, metadata. A reasonable framework:

```
model_context_window  = C
output_reserve         = O        # expected max response size
system + tools         = S        # mod-102 + mod-105 content
retrieved_slot_budget  = R        # mod-103
remaining_for_memory   = C - O - S - R
short_term_budget      = α · remaining_for_memory      # α ≈ 0.5-0.7
long_term_recall_budget = (1-α) · remaining_for_memory # chapter 05
```

Pick α on the shape of the application: chatty, few tools → α closer to
0.7. Tool-heavy, high retrieval → α closer to 0.5 so there is room for
recalled semantic facts. The chapter 06 retention policy will also compress
you from the other side.

Mod-106 formalises this as the "per-call token-budget sheet." The
*structure* of the sheet lives there; the *memory-side numbers* are what
you decide here.

## A comparison to alternative stacks

LangChain / LangGraph is one choice. Named alternatives, with the
one-sentence context-engineer gloss:

- **OpenAI Agents SDK.** Short-term state is held in `Session` objects
  (`SQLiteSession`, Redis-backed sessions, SQLAlchemy). The short-term model
  is roughly equivalent to LangGraph `MessagesState` + `BaseCheckpointSaver`;
  the long-term story is thinner and often paired with an external store.
  <https://openai.github.io/openai-agents-python/sessions/>
- **Letta.** Main-context lives in the Letta agent; the FIFO queue + working
  context is MemGPT-native. Short-term and summarisation buffer are *not
  configurable in the same way* — they are shaped by the MemGPT loop from
  chapter 02. If you have adopted Letta, chapter 05 is more central to you
  than this chapter.
- **Anthropic SDK or OpenAI SDK directly.** You keep your own `list[Message]`
  and implement `trim_messages` plus a summariser yourself. Reasonable for
  small features; the LangChain `trim_messages` function is importable
  without the rest of LangChain if you want just the primitive.
- **DSPy.** Does not offer first-class memory primitives; you compose signatures
  over whatever store you choose. Treat it as orthogonal.

The right choice is "whatever your team already uses." The point of this
chapter is that whichever stack you pick, you can name the four primitives
(trim function, summariser, checkpoint saver, long-term store) and defend
their budget.

## Pitfalls specific to this tier

- **Trimming inside a tool-call exchange.** Dropping an assistant turn that
  contained tool calls without dropping its tool results (or vice versa)
  leaves the model with an inconsistent history. `trim_messages(start_on="human")`
  avoids this; hand-rolled trimming must check pairing.
- **Re-summarising from scratch every turn.** Non-incremental summarisation
  (1) wastes tokens on the summariser call and (2) is non-deterministic;
  the summary drifts across turns. Make it incremental.
- **Summary leakage across subjects.** The summary is per-`thread_id` /
  per-`subject_id`. One global summary leaks context across users
  immediately.
- **Infinite checkpointer growth.** `PostgresSaver` is append-only by
  default. A retention policy on the saver table is a platform decision
  (chapter 06 for the *rule*, platform for the *job*).
- **Letting the model edit the summary.** The MemGPT working-context pattern
  lets the model rewrite the summary via tool calls (`core_memory_replace`).
  That is more powerful *and* more dangerous — model-authored edits can
  erase important content. If you adopt it, pair with a versioned backup of
  previous summaries and an eval that watches for information loss.

## Summary

- Short-term memory + the summarisation buffer are the tiers you touch every
  call. LangChain's `trim_messages` and LangGraph's `MessagesState` +
  `SummarizationNode` + `BaseCheckpointSaver` are the reference primitives.
- The fixed-window pattern (pattern 1) is a reasonable baseline. The
  rolling-summarisation pattern (pattern 2) is the MemGPT loop made concrete
  and should be your default once conversations run beyond one window.
- Two thresholds (soft / hard) match chapter 02's warning / hard eviction.
  The summary is persisted next to the messages in graph state; the
  summariser is incremental; `SUMMARY_KEEP_N` is small; the summary enters
  the envelope inside a tagged system block.
- Short-term memory outlives the process only when a `BaseCheckpointSaver`
  is attached. `thread_id` (= `subject_id`) is the partition key; mix it up
  and conversations cross-contaminate.
- Evicted short-term turns promote into the episodic long-term tier
  *before* deletion; that handoff is the bridge to chapter 05.

Chapter 05 picks up the long-term tiers — semantic, episodic as a backing
store, and procedural — with Letta and Mem0 behind the chapter-01
interface.
