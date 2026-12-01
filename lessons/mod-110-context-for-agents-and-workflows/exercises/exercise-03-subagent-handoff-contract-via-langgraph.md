# exercise-03: Subagent Handoff Contract via LangGraph

**Estimated effort:** 3 hours

## Objective

Implement the **chapter-05 subagent handoff contract** for *one*
subagent boundary in your workflow, concretely in LangGraph.

Specifically:

1. A **`ParentToChild`** schema with the fields chapter 05
   requires, specialised to your handoff's content.
2. A **`ChildToParent`** schema with status enum, result shape,
   facts-added list, and cost fields.
3. A **LangGraph state object** with the trust-tag inheritance
   fields and the handoff-id chain.
4. A **sub-graph** (or `Send` / `Command` dispatch) that
   implements the child's envelope and agent loop.
5. **Validation** of the child's `ChildToParent` against the
   delivery's `return_schema`.
6. **Parent absorb** logic that writes the child's return into
   the parent's state, including a failed-step annotation when
   `status != "ok"`.
7. **Two worked runs** — one successful handoff and one
   explicitly failed handoff — with replay data captured.

A reviewer should be able to read the code and the two run
traces and verify: trust tags survived the boundary, the tool
allowlist held, the handoff_id chain is traversable, the return
schema was enforced, and the failed-handoff case produces a
useful parent-side annotation.

## Prerequisites

- Chapter `05-subagent-handoff-via-langgraph-letta-mcp.md` read.
- Exercise 01 and 02 shipped: you have per-phase envelopes and
  a continuity + compaction policy in place.
- A specific subagent boundary in your workflow to implement —
  one of these shapes typically applies:
  - A specialist tool that itself runs an agent (e.g., a
    "search" subagent, a "write code then review it" subagent).
  - A planner-to-actor split where the planner is a distinct
    sub-task.
  - A fan-out over a bounded number of parallel sub-problems
    (be careful — see the chapter-06 "would continuity do?"
    check first).
- LangGraph installed locally (`pip install langgraph`), with
  the LangGraph documentation open to the relevant primitives
  (StateGraph, Send, Command, sub-graphs).
- A model you can call cheaply enough to run both success and
  failure traces end-to-end.

## What to produce

```
notes/mod-110/
  handoff/
    schemas.py                   # ParentToChild + ChildToParent
    state.py                     # LangGraph state TypedDict / dataclass
    graph.py                     # the main StateGraph + sub-graph
    child_agent.py               # the child's own agent loop
    validators.py                # return-schema and trust-tag validators
    runs/
      success.jsonl              # replay log of the happy path
      failure.jsonl              # replay log of the forced-failure path
    writeup.md                   # one-page summary with evidence
```

## Steps

1. **Pick the handoff.** In `writeup.md` describe:
   - Which subagent boundary in your workflow this exercise
     implements.
   - Why it is a handoff (not a continuation of one agent).
     Run the chapter-06 six-question "would continuity do?"
     check *before* implementing. If the answers point to
     continuity, pick a different boundary or justify why
     the handoff is structural (privilege transfer, cross-
     session, etc.).

2. **Define the schemas.** In `schemas.py`, write
   `ParentToChild` and `ChildToParent` as Pydantic models or
   dataclasses. Fill in all chapter-05 fields:
   - `ParentToChild`: handoff_id, child_role, task,
     required_context (list of facts with trust tags),
     tool_allowlist, budget, parent_trajectory_id,
     return_schema, trust_frame.
   - `ChildToParent`: handoff_id, status enum, result,
     summary, facts_added, cost, scratchpad_handle, unresolved.

   Specialise the `result` field's shape for this specific
   handoff — it is the workflow's return schema.

3. **Define the state.** In `state.py`, write the LangGraph
   state TypedDict or dataclass. Include:
   - The parent's scratchpad (your ex. 02 `Scratchpad`
     adapted).
   - The handoff_id chain (list of past handoff ids for
     replay).
   - The trust_frame (trust-tag policy).
   - The budget tracker.

4. **Build the graph.** In `graph.py`, assemble the
   LangGraph:
   - A parent node that produces a `ParentToChild` delivery
     when a handoff is required.
   - A sub-graph (or `Send`-based dispatch) that runs the
     child with its own state.
   - A merge / absorb node that reads the `ChildToParent`
     return and updates the parent state.
   - Edges / conditions for the success and failure paths.

5. **Implement the child.** In `child_agent.py`, write the
   child's agent loop. For this exercise it can be a
   minimal ReAct loop (mod-105 ch. 06) or a single-shot LLM
   call — the point is that the child reads its envelope
   (assembled from the `ParentToChild` fields) and returns a
   `ChildToParent`. Enforce:
   - The tool allowlist is honoured (the child cannot invoke
     a tool outside the list — fail closed).
   - The return schema is validated before the child returns.
   - The trust_frame is enforced on tool calls (if a tool
     would act on a `trust=retrieved` fact without
     confirmation, refuse or escalate per chapter 04 of
     mod-109).

6. **Implement the validators.** In `validators.py`,
   implement:
   - `validate_return_against_schema(ret, delivery)` — the
     parent-side check that the child's return matches the
     declared schema.
   - `validate_trust_propagation(delivery, child_state_log)` —
     every tag in `required_context` is visible in the child's
     envelope rendering, and every tag in `facts_added` is
     either the same or justified by the child's own
     retrieval.
   - `validate_handoff_id_chain(state)` — the handoff_id in
     the return matches the delivery; the chain is unbroken.

7. **Run the happy path.** Execute the graph with a realistic
   input that triggers the handoff. Capture:
   - The `ParentToChild` delivery.
   - The child's envelope at each of its steps.
   - The `ChildToParent` return.
   - The parent's absorb step (scratchpad diff).
   - Validator results.

   Save to `runs/success.jsonl`.

8. **Force a failure.** Construct an input that makes the
   child return `status="failed"` (e.g., a task that would
   require a tool outside the allowlist; a task the child
   cannot resolve within budget; a return that fails
   schema validation). Run and capture to `runs/failure.jsonl`.

   Confirm:
   - The parent writes a `FailedStepAnnotation` to its
     scratchpad.
   - The parent does *not* crash or silently succeed.
   - The `handoff_id` is logged so replay can reconstruct the
     failure.

9. **Author `writeup.md`.** One page with:
   - The handoff identified in step 1.
   - The chapter-06 six-question check with its answers.
   - Links to the schemas, graph, and runs.
   - A summary of what the validators found in each run.
   - One sentence on what you would implement differently if
     you had to redo it (the chapter-05 pitfalls list is a
     good reflection prompt).

## Acceptance criteria

- `schemas.py` compiles; both schemas round-trip through JSON.
- `graph.py` runs end-to-end on both the success input and the
  forced-failure input.
- The tool allowlist is enforced in `child_agent.py` by
  construction (not by prompting alone); the child cannot
  invoke a tool outside the list even if its model output
  tries to.
- `validators.py` implements the three validators; all three
  run and report per-run results.
- `runs/success.jsonl` contains at least the `ParentToChild`
  delivery, the child envelope at each step, the
  `ChildToParent` return, and the absorb step diff. The
  `handoff_id` is the same across all records.
- `runs/failure.jsonl` contains the same records plus the
  `FailedStepAnnotation` the parent wrote.
- Trust tags are preserved end to end: every fact in the
  child's `facts_added` has a tag; every tag in
  `required_context` is visible in the child's envelope
  rendering; the parent's absorb step writes the tags into
  its own scratchpad.
- `writeup.md` is one page, includes the chapter-06 six-
  question check, and names at least one pitfall from
  chapter 05 the implementation guards against.

## Stretch goals

- **Replay the handoff from the log.** Write a small script
  that reads `runs/success.jsonl` and reconstructs the
  parent's and child's states at each step. This is the
  mod-111 replay surface at exercise altitude.
- **Add a second handoff shape.** Pick a different one of
  chapter 05's three LangGraph shapes (sub-graph, Send,
  Command) and implement the same handoff that way. Compare
  the resulting trust-tag handling and failure modes.
- **Letta variant.** If your workflow has a long-horizon
  handoff shape (across sessions), implement the same
  contract via a Letta shared memory block. The chapter-05
  table shows where the mappings land.
- **MCP variant.** If any of your handoffs crosses a
  process / vendor boundary, implement the child as an MCP
  server. The delivery becomes an MCP tool call; the return
  is the tool result. Note what the MCP boundary loses from
  the native LangGraph contract (chapter 05's "doesn't give
  you" list is the baseline).
- **Cost budget enforcement.** Instrument the child to track
  token spend per step and refuse to continue past its budget;
  confirm the parent's absorb step reads the cost and
  deducts from its own budget.
- **Belief-divergence stress test.** Spawn two parallel
  children on a task that *should* produce the same answer;
  diff their results. If they diverge, chapter 06's claim 2
  is operational for your workload; document the
  reconciliation strategy or re-serialise.
