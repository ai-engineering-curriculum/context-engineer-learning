# What This Module Ships

## Motivation

Mod-101 produced the slot inventory. Mod-102 shipped a typed assembler.
Mod-103 plugged retrieval behind slot 6. Mod-104 plugged memory behind
slot 7. Mod-105 does the same for slot 5: a typed tool-definition
contract, a defended field-level authoring practice with a behavioural-
delta harness, a tool-selection policy with a quality / latency / cost
ablation, a result-formatting and error-recovery discipline, an MCP
server + client that satisfies the registry protocol, and a minimal
ReAct scratchpad as the simplest loop over the whole thing.

This chapter names the five artefacts your peer can inspect to tell
whether the module is done.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **Tool-definition authoring note + behavioural-delta harness.** For one feature, author ≥ 3 tool definitions through the chapter-01 `ToolDefinition` protocol. Run the chapter-02 harness on at least one tool: baseline → one field-level change → delta table (selection rate, argument grounding, unsafe emit, loop rate, p95 latency, tokens). Commit a short decision note explaining which change shipped and why. | Exercise 01 | Reference for every later chapter; input to mod-108 (eval posture); baseline for project-102. |
| 2 | **Tool-selection ablation + decision note.** Implement at least two of the chapter-03 policies (A — full catalog; and one of B/C/D) as `ToolRegistry.select(...)` variants. Run the frozen workload across variants; produce the metrics table (selection, over-/under-selection, latency, tokens, cost). Commit the decision note naming the shipped policy and the known failure modes. | Exercise 02 | Baseline for mod-106 (cache layout) and mod-110 (agent loops). |
| 3 | **Tool-result formatter + error-recovery contract.** For each tool in deliverable 1, ship a `format_result(...)` function matching the chapter-04 contract: projected field set, length budget, truncation discipline, structured error shape (class + message + recovery hint), `retry_safe` for side-effecting tools. Commit a per-tool test suite exercising the happy path and at least three error classes per side-effecting tool. | Exercise 03 | Baseline for mod-108 (call-success eval), mod-109 (error redaction), mod-111 (replay). |
| 4 | **MCP server + client, end-to-end.** Stand up one MCP server (any of the three major SDKs — Python, TypeScript, or your choice) exposing ≥ 2 tools and ≥ 1 resource from deliverable 1. Implement a client that completes the init-list-call handshake, and wire the server's tools behind an `MCPToolRegistry` that satisfies the chapter-01 `ToolRegistry` protocol. Run the deliverable-3 formatter against MCP-sourced tool returns. | Exercise 04 | Input to project-102 (MCP-backed stack); baseline for mod-110 (subagent capability sharing). |
| 5 | **ReAct scratchpad reading note + minimal loop.** A short written reading note that summarises ReAct, Toolformer, and CodeAct in one paragraph each plus names which shape your deliverable implements. A runnable minimal ReAct loop against the deliverable-4 registry: on every turn, select, call, format, re-invoke; enforce a step budget. Run a smoke that exercises ≥ 3 loop rounds and at least one error-recovery path. | Exercise 05 | Baseline main-context loop for project-102 and project-103; input to mod-108 (scratchpad attribution) and mod-110 (multi-step agents). |

Each deliverable is scoped so a peer who has read mod-101 through mod-105
can clone the repo, swap in a new feature, and have the pipeline run
end-to-end without asking questions.

## Quality bar

The bar for each artefact is:

- **Readable by a peer.** A reviewer who did not sit next to you can
  read deliverable 1's authoring note and deliverable 2's decision note
  and name the ownership of every decision in the slot-5 layer.
- **Measured, not asserted.** Deliverable 1 includes a baseline-vs-
  variant table from the behavioural-delta harness. Deliverable 2
  includes a policy-vs-policy table across the same frozen workload.
  A claim without a table is a hunch.
- **Typed.** Every tool definition goes through `ToolDefinition`. Every
  tool result goes through `ToolResult`. Every error carries a
  `class` and a `recovery_hint`. A linter or test fails when any of
  these are missing.
- **Runnable.** Deliverables 3, 4, and 5 run end-to-end on a fresh
  clone with the documented setup. A smoke conversation produces
  non-empty tool calls, non-empty formatted results, and at least one
  observable error-recovery event.
- **Provider-portable, at the authoring layer.** Deliverable 1's tool
  definitions do not hard-code provider shape; the chapter-01
  `registry.render(provider=..., slot=...)` function produces the
  Anthropic / OpenAI / Gemini wrapper. The exercise ships one
  provider; the structure supports more.
- **Namespaced and versioned.** Deliverable 4's MCP tool names are
  namespaced by server (`server__tool`), and `ToolDefinition.version`
  is populated. Mod-106 and mod-111 depend on this.
- **Replay-friendly.** Deliverable 3's `format_result(...)` is a pure
  function of `(raw, error)`. Deliverable 5's scratchpad can be
  serialised and replayed. Mod-111 is the eventual consumer; even in
  mod-105 you want this discipline.

A good self-check: give deliverables 3 + 4 + 5 to a peer. Have them (a)
start the MCP server, (b) run the ReAct smoke, (c) observe a successful
tool call, an error-recovery event, and the step-budget guard, (d) read
the final scratchpad end-to-end. If that round-trip works in 30 minutes
on a fresh clone, the module is shippable.

## Not shipped by this module (and why)

- **Full tool-use evaluation.** Deliverables 1 and 2 include ablation
  tables. The *statistical* eval — confidence intervals,
  stratification across subpopulations, drift detection — is mod-108.
- **Prompt-injection defences over MCP.** Chapter 05 names the attack
  surface. Mod-109 covers the defences — tool-description
  classification, resource-content sanitisation, sampling gates — at
  depth.
- **Multi-step agents.** Deliverable 5 ships a single-agent, single-
  loop ReAct scratchpad. Planning, reflection, subagent handoffs,
  Reflexion, Plan-and-Execute, and multi-agent orchestration all live
  in mod-110.
- **Cache-coherent tool-block layout.** Chapter 02 counts tokens on
  every tool; chapter 03 names tool-block stability as a design
  concern. Mod-106 covers the actual cache-boundary math.
- **Long-loop compression.** When the scratchpad exceeds the window,
  mod-107 handles summarisation ladders over prior Thought /
  Observation turns. This module stops at the step-budget guard.
- **Replayable observability.** Deliverable 5's scratchpad has the
  *shape* mod-111 needs, but mod-111 ships the actual tracing surface,
  the UI, and the replay semantics.
- **CodeAct-style executable action spaces at production depth.**
  Chapter 06 names CodeAct. A safe code-execution sandbox is a real
  engineering commitment. Stretch in exercise 05 is where it lands;
  production CodeAct is a `agentic-ai-engineer` peer concern.

The point of the "not shipped" list: mod-105 is deliberately narrow.
Resist the urge to build the complete agent framework here.

## How to pace the fourteen hours

A workable split:

- **Hours 1–3.** Read chapter 01 and chapter 02. Do exercise 01 —
  author ≥ 3 tool definitions for your feature; run the behavioural-
  delta harness on at least one field change; commit the delta table
  and the decision note.
- **Hours 4–5.** Read chapter 03. Do exercise 02 — implement at least
  two selection policies behind `ToolRegistry.select(...)`; run the
  ablation on the same frozen workload; commit the metrics table and
  the decision note.
- **Hours 6–8.** Read chapter 04. Do exercise 03 — ship
  `format_result(...)` for every tool from exercise 01, including the
  error-class taxonomy and the retry-safety flag; write the per-tool
  tests.
- **Hours 9–11.** Read chapter 05. Do exercise 04 — stand up the MCP
  server and client; wire them behind `MCPToolRegistry`; run
  deliverable 3's formatter against MCP-sourced returns.
- **Hours 12–14.** Read chapter 06. Do exercise 05 — read the three
  papers, write the one-paragraph-each reading note, implement the
  minimal ReAct scratchpad, and run the smoke that exercises ≥ 3 loop
  rounds plus one error-recovery path.

## Reading forward

By the end of mod-105 you have:

- a typed tool-definition contract and authoring note,
- a behavioural-delta harness with a table,
- a selection-policy ablation with a decision note,
- a per-tool result formatter and error-recovery contract,
- an MCP server + client wired behind the chapter-01 protocol,
- and a minimal ReAct scratchpad over the whole thing.

The next module (`mod-106-prompt-caching-and-context-economics`) picks
up cache layout around slot 5 — the tool-block prefix is one of the
highest-value cache targets — and reads the token numbers from
deliverables 1, 2, and 3 directly. The tool contract you ship here is
referenced by every subsequent module that touches slot 5: mod-106 (cache
layout around the tool block), mod-107 (compression over long
scratchpads), mod-108 (tool-use evaluation at depth), mod-109
(injection surface over MCP; error-redaction policy), mod-110 (multi-
step agents and subagent handoffs), mod-111 (replay over the
scratchpad), mod-112 (tool-governance at program scope), and all three
projects.

The quality bar you hold the tool contract to decides how smoothly those
modules build on top of it.

## Summary

- Mod-105 ships five concrete artefacts: a tool-definition authoring
  note + behavioural-delta harness, a tool-selection ablation + decision
  note, a per-tool result formatter + error-recovery contract, an MCP
  server + client wired behind the chapter-01 `ToolRegistry`, and a
  ReAct scratchpad reading note + minimal loop.
- The quality bar is "a peer can clone the repo, start the MCP server,
  run the ReAct smoke, observe a happy call plus an error-recovery
  event plus the step-budget guard, and read the final scratchpad
  end-to-end — inside 30 minutes."
- The module is deliberately scoped: full eval, injection defences,
  multi-step orchestration, cache math, long-loop compression,
  observability at depth, and production CodeAct are all downstream.
- The contract shipped here — the chapter-01 interface, the chapter-04
  result contract, the chapter-05 MCP registry — is the baseline every
  subsequent module that touches slot 5 reads against.
