# Tool Definitions as a Context Slot

## Motivation

Mod-101 named twelve envelope slots. Slot 5 is **tool definitions** — the
list of callable functions, with their names, descriptions, and argument
schemas, that the model is allowed to invoke on this call. Mod-102 shipped
a typed assembler with an opening for that slot. Mod-103 plugged retrieval
behind slot 6. Mod-104 plugged memory behind slot 7, and already stood up
five memory tools in the MemGPT minimal loop — but it stopped short of
teaching tool-definition *craft*. That is this module.

It is tempting to treat tool definitions as "obvious plumbing — fill in the
schema, done." Every field in that schema is **context the model reads
before deciding what to call**. Change `description` from "Searches the
database" to "Searches the customer-support ticket database (not product
docs). Use when the user asks about a specific case ID." and the tool
selection rate changes measurably. Rename the argument from `q` to
`natural_language_query` and the model stops passing it a bare SQL
fragment. The schema IS the prompt.

This chapter sets up the slot-5 contract: what a tool definition is in
context terms, who owns which parts, how the three major providers
(Anthropic, OpenAI, Google Gemini) shape it, and the typed interface the
rest of the module builds against.

## The two engineering surfaces

A tool-equipped application spans two surfaces that are easy to conflate:

```
┌─────────── backend / platform / API-owning team ────────────────────────────┐
│  the actual function behind the tool — DB query, HTTP call, side effect    │
│  authN/authZ · rate limits · idempotency · retries · dead-letter queue     │
│  SLO on p95 latency · error taxonomy at the API layer                      │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼   (callable + its result)
┌─────────────────── context-engineer (level 30, this track) ─────────────────┐
│  tool definition — name, description, argument schema, docstring hints     │
│  which tools appear in slot 5 on this call (selection + pruning)           │
│  how the tool RESULT is formatted back into the envelope (length, shape)   │
│  error-shape → model-recovery guidance                                     │
│  companion system-slot wording ("you have access to…")                     │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                       envelope slot 5 bytes · the model · the tool call
```

The function behind the tool is somebody else's job — usually the backend
owner of that capability. The *context-engineering* job is the layer
above: deciding how the function is **described** to the model, which
tools are **presented** on which calls, and how the **result bytes** come
back into the envelope.

Same seam as mod-103 against `rag-engineer` and mod-104 against
platform/memory: **if it changes the bytes the model sees on this call, it
is yours.** If it is a serving / correctness / durability characteristic of
the function itself, it is somebody else's.

## Tool definitions vs. the other slots — four differences

Slot 5 is not a bigger version of slot 6 or slot 7. Four axes make it
distinct:

| Axis | Retrieval (slot 6) | Memory (slot 7) | Tool definitions (slot 5) |
|---|---|---|---|
| **Produced by** | Upstream ingest + online retrieval. | The app's own prior writes. | Authored by hand, with field-level care. |
| **What the model does with it** | Reads it as source material. | Reads it as prior state. | **Decides whether to act, and if so, with what arguments.** |
| **Mutation shape** | Read-only within a call. | Read-write (writeback). | Read-only within a call, but **the choice of what to call is a model action**. |
| **Failure cost of a bad entry** | Model answers from a bad chunk. | Model carries a wrong fact across sessions. | Model calls the wrong tool, calls the right tool with wrong arguments, or loops. |

The third row is the crux: tool definitions are the only slot where the
model's reading of the context produces an **action on the outside world**.
A bad `description` string is not a text-quality problem — it is a wrong
side effect. That is why the craft matters at the field level, and why
tool-use evals (mod-108) need a different shape than context-recall evals.

## The three provider shapes, and what is common

The three major provider surfaces for function calling converged on the
same JSON Schema core with minor wrappers. The *bytes* differ; the
semantics are substantially the same.

**Anthropic `tool_use`** (`tools` parameter on the Messages API):

```json
{
  "name": "get_weather",
  "description": "Get the current weather for a US zip code. Use when the user asks about the weather in a specific location; do not use for historical or forecast weather.",
  "input_schema": {
    "type": "object",
    "properties": {
      "zip_code": {
        "type": "string",
        "description": "The 5-digit US zip code, e.g. '94103'. Do NOT include country or region."
      },
      "units": {
        "type": "string",
        "enum": ["imperial", "metric"],
        "description": "Temperature units. Default to 'imperial' for US zip codes."
      }
    },
    "required": ["zip_code"]
  }
}
```

**OpenAI function calling** (`tools: [{"type": "function", "function": ...}]`
on Chat Completions / Responses API):

```json
{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get the current weather for a US zip code. Use when the user asks about the weather in a specific location; do not use for historical or forecast weather.",
    "parameters": {
      "type": "object",
      "properties": {
        "zip_code": {
          "type": "string",
          "description": "The 5-digit US zip code, e.g. '94103'. Do NOT include country or region."
        },
        "units": {
          "type": "string",
          "enum": ["imperial", "metric"],
          "description": "Temperature units. Default to 'imperial' for US zip codes."
        }
      },
      "required": ["zip_code"],
      "additionalProperties": false
    },
    "strict": true
  }
}
```

**Google Gemini `function_declarations`** (`tools: [{"function_declarations":
[...]}]` on `generateContent`):

```json
{
  "name": "get_weather",
  "description": "Get the current weather for a US zip code. Use when the user asks about the weather in a specific location; do not use for historical or forecast weather.",
  "parameters": {
    "type": "object",
    "properties": {
      "zip_code": {"type": "string", "description": "..."},
      "units": {"type": "string", "enum": ["imperial", "metric"], "description": "..."}
    },
    "required": ["zip_code"]
  }
}
```

Three things to internalise from the diff:

1. **The `description` and `parameters.properties.*.description` fields are
   free-text prose that each provider feeds into the model's context.** The
   model literally reads these. This is where chapter 02's behavioural
   delta lives.
2. **The JSON Schema subset each provider supports is not identical.**
   OpenAI "strict" mode and Anthropic tool-use both support a constrained
   subset of JSON Schema; Gemini uses its own OpenAPI-derived variant.
   Verify your schema against the provider's current docs before shipping.
3. **Enforcement modes vary.** OpenAI `strict: true` and Gemini
   `response_schema` guarantee structural conformance via constrained
   decoding; Anthropic `tool_use` constrains to the set but validates
   arguments after generation. This affects how much you lean on
   validation in your application code — see chapter 03.

## The slot-5 contract

Mod-103 made the retrieval contract concrete with a typed
`RetrievedChunk → RetrievedSlot` interface. Mod-104 did the same for
memory. Slot 5 gets the symmetric treatment:

```python
from dataclasses import dataclass, field
from typing import Any, Callable, Literal, Protocol

ToolCategory = Literal[
    "retrieval",     # calls back into slot-6 pipeline (web_search, db_search)
    "memory",        # calls back into slot-7 pipeline (archival_memory_insert, ...)
    "action",        # side-effect in the outside world (send_email, refund_order)
    "compute",       # pure function (calculator, code_interpreter)
    "handoff",       # subagent / workflow transfer (mod-110)
]

@dataclass(frozen=True)
class ArgumentSpec:
    name: str
    json_schema: dict           # the per-argument subschema (type, enum, description, ...)
    required: bool = True

@dataclass(frozen=True)
class ToolDefinition:
    name: str                   # kebab/snake name; see ch. 02 on naming
    description: str            # the free-text prose the model reads
    arguments: list[ArgumentSpec]
    category: ToolCategory
    callable: Callable[..., Any]        # the actual implementation
    version: str                        # for cache / telemetry keying (mod-106, mod-111)
    tokens: int = 0                     # pre-computed render cost
    cost_class: Literal["cheap", "medium", "expensive"] = "cheap"

@dataclass(frozen=True)
class ToolSlot:
    presented: list[ToolDefinition]     # what enters the envelope on this call
    rendered: dict                      # the provider-specific JSON actually sent
    tokens_used: int
    pruned: list[tuple[str, str]]       # (tool_name, reason) — for replay/debug

class ToolRegistry(Protocol):
    def register(self, defn: ToolDefinition) -> None: ...
    def get(self, name: str) -> ToolDefinition: ...
    def select(self, step_context: dict) -> ToolSlot: ...   # ch. 03
    def render(self, provider: Literal["anthropic", "openai", "gemini"],
               slot: ToolSlot) -> list[dict]: ...
```

Three things to notice about this interface, because the rest of the module
hangs off them:

1. **`ToolDefinition` is provider-agnostic.** The `render(...)` step
   produces the Anthropic / OpenAI / Gemini wrapper. Authoring happens once;
   provider surfaces are an output format. This matters when exercise 01's
   behavioural-delta results need to be comparable across providers.
2. **`select(...)` returns a `ToolSlot`, not a raw list.** The pruned list
   is first-class, because replay (mod-111) and selection ablation
   (chapter 03, exercise 02) both need to know which tools *could have*
   been presented but were not.
3. **`version` and `tokens` are on the record.** Cache coherence (mod-106)
   keys on the rendered-tool-block bytes; telemetry (mod-111) needs a
   stable version per tool. Any change to a tool's `description` is a
   version bump.

`ToolRegistry` is deliberately small. Chapter 05 adds an MCP-backed
registry that satisfies the same protocol; the rest of the system talks
to the protocol.

## The three ownership questions, for tool definitions

Same template as mod-103 and mod-104:

1. **Does it change the bytes the model reads before deciding what to
   call?** Name, description, argument names, argument descriptions,
   JSON-schema types, enums, required set, defaults, examples. If yes,
   this is slot-5 context. Context engineer owns it. Chapter 02.
2. **Does it change *which* tools are presented on this call?** Selection
   policy, pruning heuristics, step-state routing, scope filters. Context
   engineer owns it. Chapter 03.
3. **Does it change what the function itself does when called?**
   Implementation, authN/authZ, rate limits, retries, durability. Backend
   / API owner owns it. Context engineer *writes the spec* — "when the
   tool returns, I need this error shape" — but does not own the code.

When a decision answers "yes" to both (1) and (3) — e.g., "the backend
returns 800 KB of JSON but the model only needs the top 5 fields" — that
is a co-authored decision. The backend supports a shape selector; the
context engineer specifies which shape goes into the envelope. Chapter 04
is that negotiation.

## Where slot 5 lives in the envelope

Slot 5 is one slot in mod-101's inventory, but its neighbours matter:

- **Slot 1 (system prompt).** The system block contains the *instructions
  about tools* — "You have access to the following tools. Prefer `search`
  over `web_fetch` when the user asks about internal docs." Chapter 02
  authors the companion system wording.
- **Slot 3 (conversation).** Tool calls and tool results flow through the
  conversation turns. Chapter 04 formats the result side.
- **Slot 6 and slot 7.** Retrieval tools and memory tools sit in slot 5,
  but their *results* become slot 6 and slot 7 bytes. The tool definition
  is the handle; the slot pipelines in mod-103 and mod-104 produce the
  payloads.
- **Slot 12 (compression / cache boundary).** Tool definitions are a
  high-value cache target — they rarely change within a conversation and
  are often large. Mod-106 picks up cache layout; this module names the
  tokens on every `ToolDefinition` so mod-106 has what it needs.

A finished mod-105 deliverable can point at each of these neighbours and
name which chapter decides what.

## What this module is *not* teaching

Spelled out so you don't over-build:

- **Not how to write a web service.** The callable behind the tool is
  somebody else's deliverable.
- **Not agent orchestration.** Multi-step tool loops, subagent handoffs,
  plan/reflect/act control — mod-110 and the `agentic-ai-engineer` peer at
  depth. This module stops at the *single-step* context shape; chapter 06
  implements the minimal ReAct scratchpad as the simplest loop.
- **Not tool-use evaluation at depth.** Chapter 02 and chapter 03 both
  demand *ablation* — measure the delta — but the full tool-call-success
  / argument-grounding eval suite lives in mod-108.
- **Not the full MCP specification.** Chapter 05 reads the spec and stands
  up a minimal server + client. Transport hardening, sampling-request
  flows, multi-root negotiation, and provider-specific MCP host
  idiosyncrasies are at depth in `agentic-ai-engineer` and in the MCP
  reference docs (linked in `resources.md`).
- **Not a full-catalog agent framework.** We use LangChain / LangGraph /
  the Anthropic + OpenAI SDKs where convenient, but we do not teach any
  framework beyond the minimum to show the slot-5 pattern.

## The hand-off paragraph

The design-review one-liner, in the same shape as mod-103 and mod-104:

> "I will own the tool-definition layer at the context slice: the slot-5
> contract (`ToolDefinition`, `ToolSlot`, `ToolRegistry`), the field-level
> craft (name, description, argument schemas, docstrings) and its
> behavioural-delta eval, the tool-selection / pruning policy with its
> quality / latency / cost measurement, the tool-result formatting back
> into the envelope with error-shape and recovery guidance, and the MCP
> server + client that exposes this registry cross-tool. Your side owns
> the function behind the tool — correctness, authN/authZ, rate limits,
> retries, SLO. Where the return shape of the function needs to change for
> the envelope to work, we co-author the spec and you own the
> implementation. Tool-use evaluation on the envelope side — selection
> rate, argument-grounding, call-success — is mine; API SLOs are yours."

If your backend peer cannot repeat that back, exercise 01 is not done.

## Summary

- Tool definitions are slot 5 in the mod-101 envelope — the list of
  callables the model can invoke, with names, descriptions, and argument
  schemas that the model literally reads before deciding what to call.
- The context engineer owns the *layer* — field-level description craft,
  selection and pruning, result formatting, companion system wording. The
  backend owner owns the *function* behind the tool — implementation,
  authZ, SLOs.
- Anthropic `tool_use`, OpenAI function calling, and Google Gemini
  `function_declarations` differ at the wrapper but share a JSON Schema
  core. Author provider-agnostic; render per-provider.
- The typed interface is `ToolDefinition` + `ArgumentSpec` + `ToolSlot` +
  `ToolRegistry`. Every tool has a category, a version, and a token count
  so downstream modules (mod-106 cache, mod-111 replay) have what they
  need.
- The three ownership questions are: does it change what the model reads
  before calling, does it change which tools are presented, does it change
  what the function does.
- The module is deliberately narrow — agent orchestration, deep tool-use
  evaluation, full MCP compliance, and framework-specific orchestrators
  all defer out.

Chapter 02 picks up the field-level behavioural delta: what every field in
a tool definition does to the model, and how to measure it.
