# exercise-03: LangGraph Short-Term Memory with Summarisation Buffer

**Estimated effort:** 2 hours

## Objective

Implement the chapter-04 short-term + summarisation-buffer pattern against
your feature in LangGraph (or an equivalent stack): `MessagesState` plus a
trimming node, an incremental summariser node, and a persistent
checkpointer. Run a smoke conversation past both soft and hard thresholds
and verify the summary carries forward.

The deliverable is a runnable main-context loop you can drop into
project-102 later. It is not a production agent; focus on the two
patterns from chapter 04 and the typed handoff to the long-term store
(chapter 05) that happens on eviction.

## Prerequisites

- Chapter `04-short-term-memory-with-langchain-and-langgraph.md` read.
- Exercise 02 complete — you have `memory/policy.py` and the typed
  tier policy for your feature.
- LangGraph installed (`pip install langgraph langchain langchain-core`).
  For persistence, either `langgraph-checkpoint-sqlite` for a local
  smoke or `langgraph-checkpoint-postgres` if you have a Postgres handy.
  (Any equivalent stack is acceptable — the Anthropic SDK directly, the
  OpenAI Agents SDK, or hand-rolled. Note the equivalent primitives in
  the writeup if you deviate.)
- A chat-completion model you can call from Python (pin one for the
  exercise).

## What to produce

```
agents/
  main_loop.py                   # the LangGraph graph
  summariser.py                  # the incremental summariser prompt + call
  tokens.py                      # provider-specific token-counting
scripts/
  run_short_term_smoke.py        # the smoke conversation
notes/mod-104/
  short-term-sizing.md           # the token-budget worksheet
```

### `agents/main_loop.py` — the graph

Required nodes:

- **`trim`** — applies `langchain_core.messages.trim_messages(...)` with
  `strategy="last"`, `include_system=True`, `start_on="human"`, and a
  `token_counter` keyed to your model.
- **`summarise`** — reads `state["messages"]` and `state["summary"]`,
  checks the soft threshold, summarises the oldest-K messages into
  `state["summary"]` if pressured, writes the raw evicted messages to the
  episodic tier of a long-term store (stub for now — exercise 04 wires
  the real one), and trims the kept messages down to `SUMMARY_KEEP_N`.
- **`respond`** — assembles the envelope as `system + <summary>…</summary>
  + messages` and calls the model.

Required state fields on your custom `State(MessagesState)`:

- `summary: str` — the rolling summarisation buffer content.
- `subject_id: str` — the chapter-01 `subject_id`, also used as
  `thread_id` in the checkpointer config.

Required thresholds:

- `SOFT_THRESHOLD = 0.75 * MODEL_CTX`
- `HARD_THRESHOLD = 0.90 * MODEL_CTX`
- `SUMMARY_KEEP_N = 8`

The hard threshold must trigger unconditional summarisation even when
`SUMMARY_KEEP_N` is smaller than what fits; the soft threshold triggers a
system message to the model (MemGPT-style) but does not itself act. If a
single turn is so large it still exceeds `HARD_THRESHOLD` after the hard
summarisation, raise a `TurnTooLarge` error — do not silently drop content.

### `agents/summariser.py` — the summariser

An *incremental* summariser: takes `(prior_summary, new_turns)` and
returns a revised summary. Prompt it explicitly to preserve subject
identity, unresolved questions, decisions made, outstanding tasks — and
to drop pleasantries and token-level style. Keep the prompt in code, not
inline in the graph; the prompt is a slot-1 artefact and will be reused
in exercise 04.

### `agents/tokens.py` — the counter

Provider-specific token counting. `tiktoken` for OpenAI, Anthropic's
`count_tokens` endpoint for Claude, Google's `count_tokens` for Gemini.
Expose a single `count_tokens(messages_or_text) -> int` function the
graph nodes call.

### Persistence

Attach a checkpointer at graph-compile time:

```python
app = graph.compile(checkpointer=SqliteSaver.from_conn_string("checkpoints.sqlite"))
config = {"configurable": {"thread_id": f"user:{subject_id}"}}
```

Confirm by (a) running a conversation, (b) stopping the process, (c)
starting it again, and (d) continuing the conversation with the same
`subject_id`. The summary and the trimmed messages must survive.

### `scripts/run_short_term_smoke.py` — the smoke run

A deterministic conversation of ≥ 20 turns that forces both thresholds.
The script should print, at each step:

- Tokens used by `(system + summary + messages)` after the trim node.
- Which of soft / hard thresholds (if any) fired on this step.
- Current `len(state["summary"])` after the summarise node.
- Whether any messages were written to the (stub) episodic store this
  step.

At the end: print the final summary and the number of episodic writes.
Rerun the script twice in sequence (same subject_id); confirm the
conversation continues from the preserved state.

### `notes/mod-104/short-term-sizing.md` — the budget worksheet

A short (≤ 1 page) worksheet with:

- `C` — the model's context window (name the model id and verify the
  number against the live docs).
- `O` — the output reserve you leave (name it; typical 1–2k tokens).
- `S` — current slot-1 (system) + slot-5 (tools) size for your feature.
- `R` — slot-6 (retrieved documents) budget if your feature uses
  retrieval (reference mod-103 if so; otherwise 0).
- `remaining_for_memory = C - O - S - R`.
- `short_term_budget = α * remaining_for_memory` — pick α and defend it
  in two sentences.
- The three threshold values that fall out: soft, hard, keep-N.

## Steps

1. Write `tokens.py` and verify it against your provider's canonical
   example.
2. Write `summariser.py`. Test the incremental summariser on a toy input
   (two sets of 6 messages) and confirm the second summary extends rather
   than replaces the first.
3. Write `agents/main_loop.py`. Start with a 5-turn smoke to prove the
   graph compiles and the checkpointer round-trips.
4. Extend the smoke to ≥ 20 turns to cross both thresholds. Iterate on
   the summariser prompt until summaries do not forget the subject's name
   or the first substantive question from turn 1.
5. Write the sizing worksheet. The α value is a judgment call; defend it.
6. Stop the process mid-conversation; restart; verify the continuation
   reads the right prior state.
7. Commit everything.

## Acceptance criteria

- `python scripts/run_short_term_smoke.py` runs end-to-end, prints the
  per-step diagnostics named above, and finishes without exceptions.
- At least one step during the smoke fires the soft threshold; at least
  one fires the hard threshold (observable in the printed diagnostics).
- After the hard threshold fires, the number of raw messages in state is
  ≤ `SUMMARY_KEEP_N`, and `state["summary"]` is non-empty and distinct
  from its prior value.
- Running the script twice with the same `subject_id` picks up the
  conversation from the persisted checkpoint (the second run's first
  rendered envelope contains the summary from the first run).
- `notes/mod-104/short-term-sizing.md` names `C`, `O`, `S`, `R`,
  `remaining_for_memory`, `α`, and the three threshold values with
  concrete numbers.
- A linter / pyright check passes on `agents/main_loop.py` — in
  particular, every state mutation has a declared type.

## Stretch goals

- Swap the SQLite checkpointer for the Postgres one. Note in the
  worksheet what *platform peer* input you needed to wire it up (DB
  provisioning, migrations, backup policy).
- Add a `respond` node that *also* reads from a long-term `MemoryStore`
  stub via `memory_store.recall(subject_id, user_msg, budget_tokens)`.
  Render the recalled memories into the system message with the chapter-05
  tagged shape. Exercise 04 will replace the stub.
- Instrument the graph with LangSmith tracing (or Langfuse / Phoenix).
  Mod-111 goes deep on this; a hello-world now makes mod-111 cheaper
  later.
- Run the smoke on two models (small + large of the same provider) and
  compare how often each requested compression at the soft threshold.
- Vary `α` across `{0.3, 0.5, 0.7, 0.9}` and run a frozen-turn-set
  comparison of final summary quality (eyeball or LLM-as-judge). Note
  which α wins and why.
