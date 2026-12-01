# mod-105-tool-definitions-and-mcp-context: Tool Definitions and Model Context Protocol (MCP) Context

**Estimated effort:** 14 hours

The fifth module of the Context Engineer track. Picks up slot 5 (tool
definitions) of the mod-101 twelve-slot envelope and plugs a typed,
provider-agnostic tool-definition contract behind the field the mod-102
assembler exposes. Defends tool definitions as first-class context at
the field level (name, description, JSON Schema types, argument names,
docstrings) with a behavioural-delta harness. Engineers tool selection
and pruning — presenting only the tools the current step needs — and
measures the quality / latency / cost delta against the full catalog.
Designs tool-result formatting with structured error shape and recovery
hints so the model routes the next step correctly. Reads the Model
Context Protocol (MCP) specification — November 2024, Anthropic-
originated, now an open standard — and stands up an MCP server + client
behind the same registry protocol. Reads Yao et al. (ReAct), Schick et
al. (Toolformer), and Wang et al. (CodeAct) as the context-pattern
vocabulary for tool-calling loops and implements a minimal ReAct
scratchpad as the context shape the model reasons in.

## Learning objectives

- Author tool definitions (Anthropic tool_use, OpenAI function calling,
  Google Gemini function declarations) as first-class context —
  defending field-level descriptions, JSON Schema types, argument
  names, and docstrings against the behavioural delta they drive.
- Engineer tool selection and pruning — presenting only the tools the
  current step needs rather than the full catalog — and measure the
  quality / latency / cost delta.
- Design tool-result formatting — length, structure, truncation, error
  shape, failure-recovery guidance — so the model routes the next step
  correctly.
- Read the Model Context Protocol (MCP) specification — November 2024,
  Anthropic-originated, now an open standard — and stand up an MCP
  server + client, exposing tools and resources into the envelope
  through MCP rather than hand-wired function calls.
- Read Yao et al. *ReAct*, Schick et al. *Toolformer*, and Wang et al.
  *CodeAct* as the context-pattern vocabulary for tool-calling loops;
  implement a minimal ReAct scratchpad as the context shape the model
  reasons in.

## Chapters

- [`01-tool-definitions-as-a-context-slot.md`](01-tool-definitions-as-a-context-slot.md)
  — the slot-5 contract: the two engineering surfaces, how tool
  definitions differ from retrieval and memory, the typed
  `ToolDefinition` / `ArgumentSpec` / `ToolSlot` / `ToolRegistry`
  interface, the three provider shapes (Anthropic, OpenAI, Gemini),
  and the three ownership questions.
- [`02-field-level-behavioural-delta.md`](02-field-level-behavioural-delta.md)
  — what every field in a tool definition does to the model: `name`,
  `description`, JSON-schema `type` / `enum` / `format`, argument
  names, per-argument description, examples; companion system-slot
  wording; the ablation methodology (freeze workload, label expected
  calls, change one field, measure selection / grounding / unsafe
  emit / loop / latency / tokens).
- [`03-tool-selection-and-pruning.md`](03-tool-selection-and-pruning.md)
  — full catalog vs. rule-based scope filter vs. plan-phase gated vs.
  retrieval-indexed / semantic selection; the `StepContext` input;
  measuring the pruning delta with explicit under-selection
  accounting; mixed policies and the visible-exit guarantee.
- [`04-tool-result-formatting-and-error-recovery.md`](04-tool-result-formatting-and-error-recovery.md)
  — the provider return-turn shapes; the seven questions per tool
  (minimal field set, shape, length, truncation, pagination, error
  shape, idempotency); the chapter-04 `ToolResult` /
  `format_result(...)` contract with error class, recovery hint, and
  `retry_safe`.
- [`05-model-context-protocol.md`](05-model-context-protocol.md)
  — the MCP spec at reading depth: hosts, clients, servers; JSON-RPC
  lifecycle; stdio and Streamable HTTP + SSE transports; the three
  primitives (tools, resources, prompts); roots and sampling; a
  minimal server + client; an `MCPToolRegistry` satisfying the
  chapter-01 protocol; the security surfaces (untrusted descriptions,
  resource injection, sampling gates, namespace collisions).
- [`06-react-toolformer-codeact.md`](06-react-toolformer-codeact.md)
  — Yao et al. *ReAct*, Schick et al. *Toolformer*, Wang et al.
  *CodeAct* as context-pattern vocabulary; the scratchpad as
  slot-3 context shape; a minimal ReAct loop against the chapter-01
  registry with a step budget and repeat-call detection; Reflexion
  and Plan-and-Execute as pointers to mod-110.
- [`07-what-this-module-ships.md`](07-what-this-module-ships.md)
  — the five concrete deliverables and the quality bar they must
  clear.

## Exercises

- [`exercise-01`](exercises/exercise-01-tool-definition-authoring-with-behavioural-delta.md)
  — author ≥ 3 tool definitions behind the chapter-01
  `ToolDefinition` interface; run the chapter-02 behavioural-delta
  harness on a field-level change; commit the delta table and the
  decision note.
- [`exercise-02`](exercises/exercise-02-tool-selection-and-pruning-ablation.md)
  — implement at least two of the chapter-03 selection policies
  behind `ToolRegistry.select(...)`; run the ablation across the same
  frozen workload; commit the metrics table and the decision note.
- [`exercise-03`](exercises/exercise-03-tool-result-formatting-and-error-recovery.md)
  — ship `format_result(...)` for every tool with the chapter-04
  contract (projection, truncation, error class + recovery hint,
  `retry_safe`); test per-tool across happy path and ≥ 3 error
  classes.
- [`exercise-04`](exercises/exercise-04-mcp-server-plus-client-stand-up.md)
  — read the MCP spec; stand up a server exposing ≥ 2 tools and ≥ 1
  resource; implement a client and an `MCPToolRegistry`; run a smoke
  that exercises both a successful call and an error round-trip.
- [`exercise-05`](exercises/exercise-05-react-scratchpad-minimal-implementation.md)
  — read ReAct, Toolformer, and CodeAct; implement a minimal
  ReAct-shaped scratchpad loop over the MCP registry with a step
  budget and repeat-call detection; run a smoke that exercises ≥ 3
  loop rounds and ≥ 1 error-recovery path.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent content
  cycles.
- `quizzes/` — knowledge checks land here on subsequent content
  cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — Anthropic
tool-use, OpenAI function calling, Gemini function declarations, the
MCP specification and SDKs, ReAct / Toolformer / CodeAct papers,
Reflexion and Plan-and-Execute, Berkeley Function-Calling Leaderboard
and related evals, code-execution sandboxes, and the peer-track links
for `agentic-ai-engineer`, `rag-engineer`, and `ai-risk-engineer`.

## Next

Mod-106 ([`../mod-106-prompt-caching-and-context-economics`](../mod-106-prompt-caching-and-context-economics))
picks up cache layout around the slot-5 tool-block prefix — one of the
highest-value cache targets in a tool-calling stack — and reads the
tokens / call numbers from exercises 01, 02, and 03 directly. Mod-107
picks up scratchpad compression when the loop depth exceeds the window.
Mod-108 picks up selection rate, argument grounding, call success, and
scratchpad attribution as proper evals. Mod-109 picks up the
prompt-injection surface on MCP tool descriptions and resources, plus
the error-redaction policy. Mod-110 picks up multi-step agents,
planning, reflection, subagent handoffs, and CodeAct at depth. Mod-111
picks up replay over the scratchpad and the `ToolSlot.pruned` trace
surface. Mod-112 picks up tool-governance at program scope.

The tool-definition contract shipped here — the chapter-01 interface,
the chapter-04 result contract, the chapter-05 MCP registry — is the
baseline every subsequent module that touches slot 5 reads against.
