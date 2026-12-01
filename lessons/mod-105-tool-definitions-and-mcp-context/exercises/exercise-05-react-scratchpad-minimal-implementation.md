# exercise-05: ReAct Scratchpad Minimal Implementation

**Estimated effort:** 2 hours

## Objective

Read ReAct (Yao et al.), Toolformer (Schick et al.), and CodeAct
(Wang et al.). Produce a short reading note that summarises each in a
paragraph and names which shape your implementation adopts. Then
implement a minimal ReAct-shaped scratchpad loop against your
exercise-04 `MCPToolRegistry` (or the in-process registry from
exercise 02 if MCP isn't viable in your environment). Run a smoke that
exercises at least three loop rounds and at least one error-recovery
path.

The deliverable is not "a production agent." It is "I read the three
canonical papers, I can explain what each shape teaches, and I have
a running single-agent loop that correctly handles the happy path,
one error path, and the step-budget guard."

## Prerequisites

- Exercises 01 through 04 complete. You have a `ToolRegistry`
  implementation, selection policy, per-tool formatters, and either
  a working MCP server + client or an in-process catalogue.
- Chapter `06-react-toolformer-codeact.md` read.
- All three papers downloaded for reading.

## What to read

End-to-end for each — they're short:

- Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao — *ReAct: Synergizing
  Reasoning and Acting in Language Models.* arXiv:2210.03629.
  <https://arxiv.org/abs/2210.03629>
- Schick, Dwivedi-Yu, Dessì, Raileanu, Lomeli, Zettlemoyer, Cancedda,
  Scialom — *Toolformer: Language Models Can Teach Themselves to Use
  Tools.* arXiv:2302.04761.
  <https://arxiv.org/abs/2302.04761>
- Wang, Xu, Fung, Peng, Han, Ji — *Executable Code Actions Elicit
  Better LLM Agents.* arXiv:2402.01030.
  <https://arxiv.org/abs/2402.01030>

## What to produce

```
notes/mod-105/
  tool-calling-loop-reading-note.md
react_min/
  __init__.py
  loop.py                       # the minimal ReAct scratchpad loop
  state.py                      # ReActState + RunResult
  budget.py                     # step-budget guard
scripts/
  run_react_smoke.py            # end-to-end smoke: ≥ 3 rounds, ≥ 1 error path
```

### `notes/mod-105/tool-calling-loop-reading-note.md`

Required sections:

1. **One paragraph per paper.** For ReAct, Toolformer, CodeAct, in
   that order. ≤ 150 words each. Say what the paper proposes, what
   the central experimental result is (one number or finding), and
   what it teaches a context engineer about scratchpad shape.
2. **What you implemented.** Name the shape (should be ReAct for
   this exercise) and the modern-API adaptation — "pre-tool-call
   assistant text as Thought, provider-native `tool_use` /
   `function_call` as Action, `tool_result` / `function_response`
   as Observation."
3. **What you did NOT implement.** Two or three bullets on skipped
   functionality (plan-and-execute, reflection, subagent handoffs,
   CodeAct sandbox, Toolformer-style training). Point each at the
   downstream module that owns it (mod-110 mostly).

### `react_min/loop.py` — the control loop

Implement the chapter-06 pseudocode against the exercise-04 (or
exercise-02) registry:

- A `react_run(state, user_question, registry, model_call, provider)`
  entrypoint.
- On every turn:
  1. Call `registry.select(step_context)` with a step context that
     includes the user question, conversation so far, and (if
     exercise-02 policy B/C uses them) scopes or plan phase.
  2. Render the `ToolSlot` for your provider.
  3. Invoke the model.
  4. If the response has tool calls: for each, look up the
     `ToolDefinition`, call it, format the result with
     `format_result(...)` (exercise 03), append the tool-result turn
     to the scratchpad, and loop.
  5. If the response has no tool call: the assistant message is the
     final answer. Return.
- Enforce a step budget (default 8; expose as parameter). Overflow
  returns `RunResult(stopped_because="budget_exhausted")`.
- Detect repeat calls: if the model calls the same tool with the
  same arguments as the previous round, inject a system message
  prompting it to reconsider (chapter 06 "pitfalls").

### `react_min/state.py` — the state types

- `ReActState` with `messages`, `steps`, `tool_slot`.
- `RunResult` with `answer`, `steps`, `stopped_because` ∈
  `{"final_answer", "budget_exhausted", "error", "repeat_loop"}`.

### `react_min/budget.py` — the budget guard

Any function or small class that enforces the step budget. Keep it
replaceable — mod-110 will swap it for something richer.

### `scripts/run_react_smoke.py` — the smoke run

A deterministic script that:

1. Instantiates the registry (your exercise-04 `MCPToolRegistry` or
   exercise-02 in-process registry).
2. Runs at least two user questions:
   - **A successful multi-step question.** Should produce at least
     three loop rounds (e.g., "Search for tickets about login
     issues, then get the full body of the most recent one, then
     summarise it").
   - **An error-recovery question.** The user asks for something
     that triggers an error path from exercise 03 (e.g., looking up
     a non-existent id). The model should receive the error with
     the recovery hint and either ask the user or recover
     gracefully — do not expect it to succeed; expect it to
     respond *coherently*.
3. Prints the full scratchpad (every turn) after each run.
4. Prints the `RunResult` — specifically `steps` and
   `stopped_because`.

## Steps

1. Read the three papers. Draft the one-paragraph summaries in the
   reading note *as you go* — do not try to recompose at the end.
2. Sketch the loop in pseudocode in the note's "what I implemented"
   section before writing code.
3. Implement `state.py` and `budget.py` — both are small and fully
   testable.
4. Implement `loop.py`. Run against the first smoke question. Start
   with the step budget set to 3 to verify it fires; raise to 8
   for the real smoke.
5. Add the error-path smoke question. Iterate on the recovery-hint
   wording (exercise 03) if the model doesn't respond well.
6. Add repeat-call detection. Test by setting the step budget high
   and watching whether the model loops.
7. Write up the "what I did NOT implement" section. Be honest about
   skipped functionality; naming it for mod-110 is useful.

## Acceptance criteria

- `notes/mod-105/tool-calling-loop-reading-note.md` contains all
  three required sections with substantive content. Each paper
  summary names the paper's central result and what it teaches
  about scratchpad shape.
- `react_min/loop.py` runs end-to-end via `scripts/run_react_smoke.py`
  against both the happy-path and error-path smoke questions.
- The step budget is enforced: setting it to 1 produces
  `RunResult.stopped_because == "budget_exhausted"` on any
  non-trivial question.
- Every tool call in the scratchpad passes through
  `format_result(...)` from exercise 03. Error paths carry a
  populated `ErrorClass` and a recovery hint, and the model's
  subsequent assistant turn visibly responds to the hint.
- Repeat-call detection fires on a contrived test (same tool, same
  args, two rounds in a row) and injects the reconsider system
  message.
- `scripts/run_react_smoke.py` running twice produces structurally
  identical scratchpads (modulo IDs / timestamps; the sequence of
  tool names and arg keys matches).
- Full scratchpad is printed at the end of each run, enough for a
  reviewer to replay the reasoning by eye.

## Stretch goals

- Add a serialisation layer: dump the scratchpad as JSONL after each
  run. Mod-111 will consume this directly.
- Add one extra loop-shape variant — a *reflection* step: after the
  model emits `Final Answer`, run a second model call with a
  critique prompt. If the critique finds a problem, re-run the
  loop. Compare quality on the smoke runs.
- Implement a minimal **CodeAct** variant: replace tool calls with
  a `run_python(code: str)` tool that executes in a sandbox (E2B,
  Pyodide, or a local subprocess with resource limits). Note the
  trade-off vs. structured tool calls on your feature.
- Measure the scratchpad token growth across rounds. Plot (or
  tabulate) tokens vs. step. Mod-106 and mod-107 will want this.
- Add a repeat-call *counter* instead of just a detector, with a
  threshold (e.g. 3 consecutive repeats → fail the run). Tune
  against your smoke.
- Run the smoke on two models (small + large). Observe whether the
  smaller model is more prone to looping and whether the
  recovery-hint wording moves it.
