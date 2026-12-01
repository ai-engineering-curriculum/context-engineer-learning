# ReAct, Toolformer, CodeAct — Context Patterns for Tool-Calling Loops

## Motivation

Chapters 01–05 built the slot-5 content: authored tool definitions,
pruned them per step, formatted their results, and stood them up behind
MCP. What they *haven't* covered is the **loop** — the specific shape of
the conversation turns the model generates while deciding which tool to
call, what to do with the result, and when to stop.

Three canonical papers define the vocabulary. Every production tool-
calling loop you will meet is a variant of one of these shapes:

- **ReAct** (Yao et al., 2022/2023) — interleaved reasoning and acting
  traces, the dominant pattern in current agent frameworks.
- **Toolformer** (Schick et al., 2023) — self-supervised tool-use
  training, which frames tool calls as *inline API calls* inserted into
  the generation stream.
- **CodeAct** (Wang et al., 2024) — unified action space in which the
  model emits executable code instead of structured tool calls.

This chapter reads each as a *context-pattern vocabulary* — the shape
of bytes in the envelope while the loop runs — and implements a minimal
ReAct scratchpad as the simplest working form.

## Primary reading

Read all three. They are short enough; the vocabulary is important.

- Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao — *ReAct: Synergizing
  Reasoning and Acting in Language Models.* arXiv:2210.03629 (2022,
  revised 2023). ICLR 2023.
  <https://arxiv.org/abs/2210.03629>
- Schick, Dwivedi-Yu, Dessì, Raileanu, Lomeli, Zettlemoyer, Cancedda,
  Scialom — *Toolformer: Language Models Can Teach Themselves to Use
  Tools.* arXiv:2302.04761 (2023). NeurIPS 2023.
  <https://arxiv.org/abs/2302.04761>
- Wang, Xu, Fung, Peng, Han, Ji — *Executable Code Actions Elicit
  Better LLM Agents.* arXiv:2402.01030 (CodeAct, 2024). ICML 2024.
  <https://arxiv.org/abs/2402.01030>

Exercise 05 asks you to summarise each in one paragraph and implement a
minimal ReAct scratchpad. Do the reading before touching the code.

## The three shapes, side by side

The canonical mini-example is a two-tool agent answering "What's the
weather in San Francisco?"

### ReAct

Interleaved `Thought → Action → Observation` steps, each on its own
turn, continuing until a `Final Answer` step.

```
Thought: The user wants current weather for San Francisco. I'll need
to look up the ZIP code or call a weather tool that accepts a city
name. The `get_weather` tool accepts a zip_code; I'll start by looking
up San Francisco's ZIP.
Action: lookup_zip
Action Input: {"city": "San Francisco", "state": "CA"}
Observation: {"zip_code": "94103"}

Thought: Now I have the ZIP. Call get_weather.
Action: get_weather
Action Input: {"zip_code": "94103", "units": "imperial"}
Observation: {"temperature_f": 72, "conditions": "sunny"}

Thought: I have what I need.
Final Answer: It's 72°F and sunny in San Francisco.
```

### Toolformer

Tool calls are inserted as *inline API-call annotations* within the
generation stream; the model is fine-tuned on examples that insert
`[tool_name(args) → result]` into text.

```
It's [get_weather(zip_code="94103") → {"temperature_f": 72,
"conditions": "sunny"}] 72°F and sunny in San Francisco.
```

The call is textually embedded in the final answer. The paper's
training setup is more interesting than the inference pattern for
most production users — Toolformer is a *training recipe* for making
small models fluent in tool use — but the inline-call shape it
produces turns up in modern tool-use demos and in frameworks that
support "mid-stream" tool invocation.

### CodeAct

The action space is *executable code* (usually Python) rather than
structured JSON calls. The model emits code; a sandboxed executor
runs it; the output comes back as the "observation."

```
Thought: Look up the ZIP then call get_weather.
Action:
```python
zip_result = lookup_zip(city="San Francisco", state="CA")
weather = get_weather(zip_code=zip_result["zip_code"], units="imperial")
print(weather)
```
Observation: {"temperature_f": 72, "conditions": "sunny"}

Thought: I have what I need.
Final Answer: It's 72°F and sunny in San Francisco.
```

Two moves in one: (1) the action is a program, so composition (nested
calls, loops, conditionals) comes for free; (2) the observation is
`stdout` plus returned objects. Tools become ordinary functions in a
scripting environment.

## What the three teach the context engineer

Not every lesson is "use this shape." The lessons are mostly about the
*context patterns* each one makes visible.

**From ReAct:**

- **Reasoning belongs in the conversation.** A dedicated `Thought:`
  token before every `Action` routes attention and gives you a
  replay surface (mod-111) for *why* the model chose a tool.
- **The loop is turn-by-turn, not single-shot.** Each
  Thought/Action/Observation triple is a round-trip; the scratchpad
  grows with each round.
- **Termination has to be explicit.** The `Final Answer:` token (or,
  in modern tool-use APIs, the absence of a tool call) is how the
  loop ends. The loop must have a budget — see the pitfalls below.

**From Toolformer:**

- **Tool-use fluency is trainable.** Modern provider models are
  already fine-tuned on tool-use data; much of what Toolformer
  demonstrates — the model deciding *when* a call improves a
  completion — is now the default behaviour behind
  `tool_choice="auto"`.
- **The inline-call shape has one virtue: compactness.** For "insert
  one fact mid-sentence" tasks, inline calls are shorter than a full
  Thought/Action/Observation triple. This is a context-economy
  consideration (mod-106).

**From CodeAct:**

- **Action spaces larger than "call one tool" are worth considering.**
  When tools naturally compose (loops, conditionals), structured JSON
  calls force the model into N round-trips where one script would do.
- **The sandbox matters.** CodeAct requires a safe code-execution
  environment; the implementation cost is real. See E2B, Pyodide,
  Jupyter-based sandboxes in `resources.md`.
- **Error shape becomes `stderr`.** Chapter 04's error-shape craft
  applies: `stderr` is the recovery surface; keep it short and
  actionable.

## The scratchpad as context shape

All three papers make the same underlying move: **the model's prior
reasoning is kept in the conversation, so each new turn can read it.**
The *scratchpad* is the slot-3 bytes accumulated across the loop's
rounds.

The scratchpad has a shape. In the ReAct dialect:

```
<system prompt + tool definitions>              ← slots 1 + 5

<user: original question>                        ← slot 3, turn 1

<assistant: Thought: ... Action: ... Action Input: {...}>   ← slot 3, turn 2
<user/tool: Observation: {...}>                             ← slot 3, turn 3

<assistant: Thought: ... Action: ... Action Input: {...}>   ← slot 3, turn 4
<user/tool: Observation: {...}>                             ← slot 3, turn 5

... (loop continues)

<assistant: Thought: ... Final Answer: ...>     ← slot 3, final turn
```

Three properties of this shape worth making explicit:

1. **It grows linearly with loop depth.** Each round adds two turns.
   Mod-107 will come back to this: when the scratchpad blows the
   context window, you need to compress or summarise.
2. **Every prior Thought is visible on every subsequent turn.** The
   model re-reads its own reasoning; this is *why* reasoning
   improves tool use. It is also why a bad early Thought can bias
   later ones — mod-108 looks at attribution in the scratchpad.
3. **Observations are formatted bytes.** Chapter 04's tool-result
   formatting is *literally* what goes in the Observation slot.
   The craft chains end-to-end.

## A minimal ReAct scratchpad, in code

Modern provider APIs do much of this for you — Anthropic's
`tool_use` + `tool_result` content blocks, OpenAI's tool-call /
tool-message pattern, and Gemini's `function_response` all implement
the Thought/Action/Observation loop natively, and the model's chain
of reasoning is often captured as regular assistant text preceding
the tool call. A minimal ReAct implementation that works with modern
APIs:

```python
# react_min/loop.py
from dataclasses import dataclass, field
from typing import Any, Callable

from tools.types import ToolDefinition, ToolSlot, ToolRegistry   # ch. 01
from tools.formatter import format_result, render_tool_turn       # ch. 04

MAX_STEPS = 8        # hard loop budget; see "pitfalls" below

@dataclass
class ReActState:
    messages: list[dict]                   # slot 3 — grows with each step
    steps: int = 0
    tool_slot: ToolSlot = field(default=None)   # slot 5 for this call

@dataclass(frozen=True)
class RunResult:
    answer: str | None
    steps: int
    stopped_because: str                   # "final_answer" | "budget_exhausted" | "error"

def react_run(
    state: ReActState,
    user_question: str,
    registry: ToolRegistry,
    model_call: Callable[[list[dict], list[dict]], Any],
    provider: str,
) -> RunResult:
    state.messages.append({"role": "user", "content": user_question})

    while state.steps < MAX_STEPS:
        state.steps += 1
        state.tool_slot = registry.select({"user_query": user_question,
                                            "conversation_so_far": state.messages})
        rendered_tools = registry.render(provider, state.tool_slot)

        response = model_call(state.messages, rendered_tools)
        state.messages.append({"role": "assistant",
                                "content": response.content_blocks})

        if not response.tool_calls:
            # No tool call ⇒ the assistant turn IS the final answer.
            return RunResult(answer=response.text,
                              steps=state.steps,
                              stopped_because="final_answer")

        for call in response.tool_calls:
            defn = registry.get(call.name)
            try:
                raw = defn.callable(**call.args)
                result = format_result(call.name, call.id, raw, error=None)
            except Exception as e:
                result = format_result(call.name, call.id, raw=None, error=e)
            state.messages.append(render_tool_turn(provider, result))

    return RunResult(answer=None, steps=state.steps,
                      stopped_because="budget_exhausted")
```

What this minimal loop deliberately keeps, and what it skips:

- **Keeps the Thought/Action/Observation discipline.** The model's
  pre-tool-call assistant text IS the Thought; the tool call IS the
  Action; the tool-result turn IS the Observation. Modern providers
  bake this in; you do not need to parse `Thought:` prefixes out of
  free-text.
- **Keeps the loop budget.** Eight steps is a reasonable default;
  more on the pitfalls below.
- **Keeps the selection hook.** Chapter 03's `select(...)` runs on
  every turn. In the simplest case this returns the full catalogue;
  in a real agent it prunes.
- **Keeps the formatter hook.** Chapter 04's `format_result(...)` is
  the only path from a raw backend return to the envelope.
- **Skips:** reflection / plan-revision steps (mod-110), subagent
  handoffs (mod-110), persistent memory across runs (mod-104),
  evaluation (mod-108), sandboxed code execution (CodeAct; see
  stretch in exercise 05), inline-call generation (Toolformer; needs
  training).

Exercise 05 ships this against your feature.

## Variants that are worth knowing about

Beyond the three canonical patterns, two variants come up constantly
and are worth naming so you don't confuse them with the base shapes:

- **Reflexion / self-reflect loops.** After the model's final answer,
  a second pass evaluates it and decides whether to try again. A
  variant of ReAct with an explicit judge step. (Shinn et al., 2023 —
  see `resources.md`.)
- **Plan-and-Execute.** The model produces a plan (multi-step) and
  then executes each step in a ReAct loop. Decouples strategy from
  tactics. (Wang et al., 2023 — "Plan-and-Solve"; LangChain's
  `plan_and_execute`.)

These are mod-110's territory. Chapter 06 names them so you can
situate the minimal scratchpad within the family.

## Pitfalls specific to the loop

- **No step budget.** `while True:` without a step cap is how your
  dev environment fills with runaway agent runs. Pick a number
  (6–12 depending on task complexity) and treat the cap as a
  failure, not a success ceiling.
- **Unbounded scratchpad.** The conversation slot grows linearly in
  loop depth. Mod-107 covers compression; for the minimal loop,
  measure tokens per step and know when you'll blow the window.
- **Same arguments, twice in a row.** A model that calls the same
  tool with the same arguments two rounds in a row is looping. Detect
  this and inject a system-message prompt — "You just called X with
  args Y and got the same result. Consider a different action or
  returning Final Answer."
- **Thought as throwaway text.** If your framework parses only the
  `Action` and discards the `Thought`, you have thrown away both
  attribution (mod-108) and replay (mod-111). Keep the full assistant
  message in the scratchpad.
- **Formatting observations differently per tool.** Chapter 04 is the
  rule: one `format_result(...)` per tool. Do not let the agent loop
  reformat observations; that makes every bug an agent-loop bug.
- **Confusing ReAct with "reasoning models."** Modern reasoning models
  (Anthropic's extended thinking, OpenAI's reasoning tokens, Gemini's
  thinking budget) do *internal* reasoning before producing a visible
  response. ReAct's `Thought:` is visible to the model on subsequent
  turns; internal reasoning is not. They are complementary, not
  interchangeable. Where both are available, you get hidden
  reasoning *within* a visible-scratchpad loop.

## Where this hands off

- **Mod-106.** Scratchpad growth has a cache-coherence shape — the
  prefix (system + tools + prior turns) is stable across loop steps,
  so cache hit rates can be high. Mod-106 covers the layout.
- **Mod-107.** When the scratchpad exceeds the window, compression /
  summarisation of prior Thought / Observation turns is mod-107's
  territory.
- **Mod-108.** Attribution over the scratchpad — "which Thought /
  Observation led to the Final Answer" — is a mod-108 eval surface.
- **Mod-110.** Multi-step agents, planning, subagent handoffs,
  Reflexion, Plan-and-Execute — all live here. This chapter is the
  single-agent, single-loop baseline mod-110 reads against.
- **Mod-111.** The scratchpad IS the replay artifact. Mod-111
  structures it for tracing.

## Summary

- Three canonical patterns: **ReAct** (interleaved Thought / Action /
  Observation), **Toolformer** (inline `[tool(args) → result]`
  calls, trained via self-supervision), **CodeAct** (executable code
  as the action space).
- Each is a context-pattern vocabulary. The scratchpad — the slot-3
  bytes accumulated across the loop's rounds — is the shape the
  model reasons in.
- A minimal ReAct loop with a modern provider: on every turn,
  `select(...)` the tools, call the model, if tool calls come back
  run them and format the results into the envelope, loop; otherwise
  the assistant turn is the final answer. Enforce a step budget.
- Reflexion and Plan-and-Execute are variants worth knowing — mod-110
  covers them at depth.
- Pitfalls: no step budget, unbounded scratchpad growth, repeat-call
  loops, discarding the Thought, per-tool reformatting in the agent
  loop, conflating ReAct with "reasoning model" internal reasoning.

Chapter 07 names the five concrete artefacts this module ships.
