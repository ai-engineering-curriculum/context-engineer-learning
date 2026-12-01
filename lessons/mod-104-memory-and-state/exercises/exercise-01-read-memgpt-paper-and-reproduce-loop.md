# exercise-01: Read the MemGPT Paper, Reproduce the Loop

**Estimated effort:** 3 hours

## Objective

Read Packer et al. *MemGPT: Towards LLMs as Operating Systems*
(arXiv:2310.08560) end-to-end. Produce a short reading note extracting four
specific claims. Then implement the paper's virtual-context-management loop
in minimal form against the chapter-01 `MemoryStore` protocol — enough to
hold a short conversation, cross the soft and hard memory-pressure
thresholds, and emit the right eviction / write events.

The deliverable is not "a production MemGPT." It is "I read the paper, I
can explain the loop in my own words, and I can run my version of it
against a toy conversation."

## Prerequisites

- Chapter `01-memory-as-a-context-slot.md` read — you have the chapter-01
  `MemoryStore` / `MemoryRecord` / `Provenance` types committed to your
  sandbox repo (typically under `memory/types.py`).
- Chapter `02-memgpt-virtual-context-management.md` read.
- Access to one chat-completion provider SDK (Anthropic / OpenAI / Google).
  Pin one for the whole exercise.
- A tokeniser for that provider (`tiktoken` for OpenAI, Anthropic's
  `count_tokens` endpoint for Claude, Google's `count_tokens` for Gemini).

## What to read

- Packer, Fang, Patil, Lin, Wooders, Gonzalez — *MemGPT: Towards LLMs as
  Operating Systems.* arXiv:2310.08560. End-to-end.
  <https://arxiv.org/abs/2310.08560>

Keep notes as you read. The first deliverable below is a reading note.

## What to produce

```
notes/mod-104/
  memgpt-reading-note.md
memgpt_min/
  __init__.py
  loop.py                       # the control loop
  tools.py                      # memory tool definitions
  summariser.py                 # thin wrapper over a provider SDK
  tokens.py                     # token-counting against the chosen tokeniser
  in_memory_store.py            # a dict-backed MemoryStore for the smoke run
scripts/
  run_memgpt_smoke.py           # drives a short conversation past the hard threshold
```

### `notes/mod-104/memgpt-reading-note.md` — the reading note

Required sections:

1. **One-paragraph summary.** The paper's central claim and the OS analogy
   in your own words. ≤ 100 words.
2. **Four specific claims extracted from the paper.** For each claim:
   - A direct quote or paraphrase of the claim, with the section / figure
     it appears in.
   - Whether it is a *design choice* (how MemGPT does it), a *measurement*
     (an experiment result), or a *framing* (the OS metaphor).
   - One sentence on what it implies for your context-engineering
     contract from chapter 01.
3. **What the paper does *not* say.** Two bullets on claims the paper is
   careful not to make, or decisions it leaves open. (E.g., it does not
   name a procedural tier; it does not formalise retention.)
4. **Minimal-loop plan.** The specific data structures and control flow you
   will implement — before you write the code.

### `memgpt_min/loop.py` — the control loop

Implement the chapter-02 pseudocode against the chapter-01 interface. A
viable shape (your own structure is fine as long as the invariants hold):

- An `AgentState` holding `subject_id`, `system_instructions`,
  `working_context: dict[str, str]`, `fifo_queue: list[dict]`, and a
  reference to a `MemoryStore`.
- A `step(user_msg) -> assistant_msg` entrypoint.
- A tool-call bounce: when the model returns tool calls, apply them,
  re-invoke the model on the next iteration with the updated envelope,
  and do not emit text to the user on that turn.
- Soft threshold at 0.80 of the model's context window: inject a
  system message telling the model memory is pressured.
- Hard threshold at 0.95: unconditionally summarise the oldest 6 FIFO
  messages into `working_context["summary"]`, archive the raw messages to
  the episodic tier of the `MemoryStore`, then drop them from the FIFO.
- A tool-call budget per step (≤ 8) — overflow raises a `StepFailed`
  exception rather than looping forever.

### `memgpt_min/tools.py` — memory tools

At least these five tool definitions (sketched in chapter 02):

- `core_memory_append(block, content)`
- `core_memory_replace(block, content)`
- `archival_memory_insert(content, confidence)`
- `archival_memory_search(query)`
- `conversation_search(query)`

Use the tool-definition shape of your chosen provider (`input_schema` on
Anthropic, `parameters` on OpenAI, `parameters` on Gemini). Write the
`description` fields deliberately — mod-105 will go deeper on this
craft, but the quality of recall is partly a function of these strings.

### `memgpt_min/in_memory_store.py` — the smoke-run store

A dict-backed `MemoryStore` that satisfies the chapter-01 protocol:
`write`, `recall`, `forget`, `promote`. For `recall`, do lexical matching
or trivial embedding (hash + cosine over bag-of-words is fine). The point
is *not* to build a vector store; exercise 04 does that. The point is to
have a working `MemoryStore` the loop can talk to.

### `scripts/run_memgpt_smoke.py` — the smoke run

A deterministic script that:

1. Instantiates the store + agent.
2. Runs a conversation of ≥ 20 turns, long enough to cross both soft and
   hard thresholds. Topics can be synthetic — e.g., the user introduces
   themselves, asks about a product, interjects irrelevant content, and
   eventually asks about something mentioned 15 turns ago.
3. Prints, at the end, (a) the final working-context blocks, (b) the FIFO
   queue, (c) the contents of the episodic tier in the store, (d) the
   number of tool calls made, (e) which of soft and hard thresholds
   fired.

## Steps

1. Read the paper. Take notes directly into
   `notes/mod-104/memgpt-reading-note.md` — do not try to recompose at the
   end.
2. Write the "minimal-loop plan" section of the note *before* opening the
   editor. If the plan does not fit on a page, the implementation is
   probably too ambitious.
3. Write `tokens.py` and `in_memory_store.py` first. Both are easy; both
   are dependencies for everything else.
4. Write `tools.py`. Pick tool names + schemas that your chosen provider
   accepts. Verify by making one dummy call and inspecting the response.
5. Write `loop.py`. Run against the smoke script with a very short
   conversation first (5 turns, no eviction). Make sure the tool-call
   bounce works.
6. Extend the smoke script to ≥ 20 turns to force both thresholds. Watch
   the output; iterate on the summariser prompt until the summary is
   coherent across eviction events.
7. Commit everything. Peer review optional.

## Acceptance criteria

- `notes/mod-104/memgpt-reading-note.md` contains all four required
  sections, with four specific claims extracted and tied to section /
  figure references in the paper.
- `memgpt_min/loop.py` imports cleanly and runs end-to-end via
  `scripts/run_memgpt_smoke.py`.
- Across the smoke run, (a) soft threshold fires at least once (log line
  or printed event), (b) hard threshold fires at least once, (c) at least
  one message is archived to the episodic tier before being dropped from
  the FIFO.
- The tool-call bounce is observable: at least one step in the smoke run
  invokes a memory tool, logs the mutation, re-invokes the model, and
  only *then* emits user-facing text.
- Every `MemoryRecord` written has a populated `Provenance` with a
  non-empty `source_turn_id`, a `written_by`, a `written_at`, and a
  numeric `confidence`.
- `MemoryStore.forget(subject_id="smoke-subject", record_id=None)`
  removes every record written during the run. A post-run assertion
  verifies the store is empty for that subject.

## Stretch goals

- Add a second subject to the smoke run; verify that recall for subject A
  never surfaces records written for subject B. This is the scope-leak
  test the module will keep referencing.
- Instrument the loop with a simple trace callback (`on_write`, `on_evict`,
  `on_tool_call`, `on_forget`) and dump the trace as JSONL. Mod-111 will
  pick this up; a small investment now pays back.
- Replace the in-memory store's `recall(...)` with a tiny FAISS or
  scikit-learn `NearestNeighbors` index over sentence embeddings. The
  module does not require it; it makes the smoke more realistic.
- Add a `procedural` tier to the store and seed it with one operator-
  authored block. Observe the model consulting it on a relevant turn.
- Run the smoke conversation on two model sizes (e.g., a small + a
  large variant of the same provider). Note whether the small model
  requests memory tools proactively or only when the warning message
  fires.
