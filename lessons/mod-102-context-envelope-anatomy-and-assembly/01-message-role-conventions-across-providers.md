# Message-Role Conventions Across Providers

## Motivation

Mod-101 defined the context envelope as twelve slots. In this chapter we look at
the other side of the wire: how each provider — Anthropic, OpenAI, Google —
actually accepts those slots when you call its API. The same conceptual slot
("system instruction") shows up as a top-level field on one SDK, as a message
with a special role on another, and as part of a nested configuration object
on a third. If the only thing you internalise from mod-102 it should be that
**slots are provider-agnostic; roles and fields are not.** Everything downstream
in the track — caching layout (mod-106), tool calls (mod-105), window
management (mod-107), observability (mod-111) — depends on knowing which
provider surface carries which slot.

This chapter is a cross-provider reference. Each role is defined once, then
compared across Anthropic Messages, OpenAI Chat Completions, OpenAI Responses,
and Google Gemini. Chapter 02 does the inverse: it walks each slot from the
twelve-slot table and names the role or field that carries it on every provider.

## The roles, defined

Across modern LLM provider APIs you will meet six distinct roles. They are
*conceptual* roles — what piece of the context does this content represent —
and each provider maps them onto its own on-the-wire shape.

| Role | Semantics | Comes from |
|---|---|---|
| **system** | Persistent, non-user-sourced instruction that scopes the model's behaviour across the call (voice, policy, constraints, capabilities). | Application developer. |
| **developer** | A role some providers expose *in addition to* `system`, intended for instructions the application layer (not the end user, not the model) authored. On OpenAI it carries the semantics `system` used to carry. | Application developer. |
| **user** | Content attributed to the end user on this turn. The current task, the current question, the current input. | End user (usually reshaped by the app). |
| **assistant** | Content the model produced on a prior turn, replayed back to it to continue a conversation or a tool loop. | The model, on a previous call. |
| **tool** / **tool_result** | The output of a tool the model previously asked to call. On the wire it is a message type separate from `user`; semantically it is "evidence the model requested." | The tool runtime. |
| **(no role; request-level config)** | Decoding parameters, caching markers, safety settings, metadata — knobs on the request object itself, not messages. | Application developer. |

The ground truth for each of these on each provider is their official API
reference. Read, at least once each:

- Anthropic *Messages API* reference:
  <https://docs.anthropic.com/en/api/messages>
- OpenAI *Chat Completions* reference:
  <https://platform.openai.com/docs/api-reference/chat>
- OpenAI *Responses* reference:
  <https://platform.openai.com/docs/api-reference/responses>
- Google *Gemini API* reference (`generateContent` request shape):
  <https://ai.google.dev/api/generate-content>

Everything below is a map; the territory is those docs.

## Anthropic Messages

The Anthropic Messages API splits the payload into a **top-level `system`**
parameter and a **`messages` array** of alternating `user` and `assistant`
turns. There is no `developer` role; there is no `system` role inside
`messages`.

- `system` (top-level): a string **or** a list of content blocks (each block a
  dict with `type: "text"`, a `text` field, and an optional `cache_control`
  marker). Use the list form whenever you want to place a cache boundary or
  when distinct sub-sections of the system (persona vs. long static policy)
  should cache independently.
- `messages` (list): every entry has `role` ∈ `{"user", "assistant"}` and a
  `content` that is either a string or a list of typed content blocks (`text`,
  `image`, `tool_use`, `tool_result`, `document`, …).
- **Tool results** are *not* a new role. They appear as `content` blocks of
  `type: "tool_result"` *inside a `user` message*, each one tagged with a
  `tool_use_id` referring to the assistant's earlier `tool_use` block. An
  assistant-side `tool_use` block pairs with a user-side `tool_result` block.
- `cache_control: {"type": "ephemeral"}` is the per-block cache marker used
  across the system list, tool definitions, and user content. Place it on the
  *last* block of each span you want cached; see mod-106 for the layout rules.
- `tools`, `tool_choice`, `temperature`, `top_p`, `max_tokens`, `stop_sequences`,
  `metadata` — all request-level fields on `messages.create(...)`.

Shape sketch:

```python
client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,                                     # request-level
    system=[                                             # slot: system
        {"type": "text", "text": "You are ..."},
        {"type": "text", "text": "<policy>...</policy>",
         "cache_control": {"type": "ephemeral"}},
    ],
    tools=[...],                                          # slot: tool defs
    messages=[
        {"role": "user", "content": "..."},
        {"role": "assistant", "content": [
            {"type": "tool_use", "id": "toolu_01",
             "name": "search", "input": {"q": "..."}},
        ]},
        {"role": "user", "content": [
            {"type": "tool_result", "tool_use_id": "toolu_01",
             "content": "..."},
        ]},
    ],
)
```

Key invariants:

- The `messages` list must *start* with a `user` message.
- A `tool_use` block in one assistant turn must be immediately followed by a
  matching `tool_result` content block in the next user turn (same
  `tool_use_id`) before the model's next turn.
- The `system` parameter is *not* inside `messages`. A string with the content
  `"system"` as a message `role` is a client-side mistake, not a documented
  shape.

## OpenAI Chat Completions

The classic OpenAI shape. Everything lives inside a flat `messages` array where
each message has a `role` and a `content`.

- Historically: `role` ∈ `{"system", "user", "assistant", "tool"}`.
- Current guidance: OpenAI's own guides have moved toward the `developer` role
  (rather than `system`) for application-layer instructions. Both are
  accepted; the `developer` role is preferred in newer documentation. See the
  model spec and migration notes referenced in `resources.md`.
- `tool` messages carry tool call *results*; they reference an earlier
  `assistant` message whose `tool_calls` field asked for them. A `tool`
  message has a `tool_call_id` to pair with that request.
- `assistant` messages may include a `tool_calls` field (a list of calls the
  model requested in that turn), in addition to or instead of `content`.
- Request-level fields: `model`, `temperature`, `top_p`, `max_tokens` (or
  `max_completion_tokens` on newer models), `response_format`, `tools`,
  `tool_choice`, `stop`, `seed`, `user` (an opaque end-user identifier).

Shape sketch:

```python
client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "developer", "content": "You are ..."},   # or "system"
        {"role": "user", "content": "..."},
        {"role": "assistant", "content": None, "tool_calls": [
            {"id": "call_1", "type": "function",
             "function": {"name": "search",
                          "arguments": '{"q": "..."}'}},
        ]},
        {"role": "tool", "tool_call_id": "call_1",
         "content": "..."},
    ],
    tools=[...],
    response_format={"type": "json_schema", "json_schema": {...}},
)
```

Key invariants:

- The developer/system message, if present, must come first in `messages`.
- Every `tool` message must be preceded (in the same `messages` list) by an
  `assistant` message whose `tool_calls` contains the matching `id`.
- Only one `system`/`developer` message per request is the common convention;
  the API does not reject multiple on all models, but treating the slot as
  singleton is the safe default.

## OpenAI Responses

OpenAI's newer, higher-level surface. Responses is designed around the idea
that a *response* is the primary object — an ordered list of `input`/`output`
items that can be stateful across turns.

- `input` can be a single string, a list of message-like items, or a list of
  typed items that include `input_text`, `input_image`, `function_call`,
  `function_call_output`, etc.
- Instructions live on the request-level `instructions` field (plain string).
  You can still pass messages via `input`; `instructions` is the Responses
  equivalent of what you would put in a `developer`/`system` message.
- `tools`, `tool_choice`, `temperature`, `top_p`, `max_output_tokens`,
  `response_format` / `text.format`, and the stateful `previous_response_id`
  live at request level.
- Tool outputs feed back in as `function_call_output` items inside `input`,
  referencing the model's earlier `function_call` item by `call_id`.

Shape sketch:

```python
client.responses.create(
    model="gpt-5",
    instructions="You are ...",                           # slot: system
    input=[
        {"role": "user", "content": "..."},              # slot: user
        {"type": "function_call_output",
         "call_id": "fc_1",
         "output": "..."},                               # slot: tool result
    ],
    tools=[...],
    max_output_tokens=512,
)
```

Responses is converging with Chat Completions on *semantics* but ships new
shapes (typed items, stateful chaining) first. For a context engineer the
practical rule is: **`instructions` is the system slot on Responses**, and
`input` is where everything else lives.

## Google Gemini

Google's Gemini API has its own vocabulary. Message history is `contents`,
each content has a `role` and a `parts` list.

- `role` ∈ `{"user", "model"}`. Note: `"model"` is the equivalent of
  `assistant`, not `assistant` itself. There is no `assistant` role.
- `parts` is a list of typed parts: `text`, `inline_data` (bytes), `file_data`
  (uploaded file ref), `function_call`, `function_response`, `thought`.
- There is no `system` role inside `contents`. The system slot lives on a
  separate top-level field called **`system_instruction`** (a `Content`
  object, usually one `text` part).
- **Tool outputs** are `function_response` parts inside a `user`-role content.
  The model's function-call requests are `function_call` parts inside a
  `model`-role content. Same pairing idea as Anthropic, different names.
- `tools`, `tool_config`, `safety_settings`, `response_mime_type`,
  `response_schema`, and `generation_config` (temperature, top_p,
  max_output_tokens, stop_sequences, etc.) live inside a `config` object on
  `models.generate_content`.

Shape sketch:

```python
from google import genai
from google.genai import types

client.models.generate_content(
    model="gemini-2.5-pro",
    contents=[
        types.Content(role="user", parts=[types.Part.from_text("...")]),
        types.Content(role="model", parts=[
            types.Part.from_function_call(
                name="search", args={"q": "..."})]),
        types.Content(role="user", parts=[
            types.Part.from_function_response(
                name="search", response={"result": "..."})]),
    ],
    config=types.GenerateContentConfig(
        system_instruction="You are ...",                 # slot: system
        tools=[...],
        response_mime_type="application/json",
        response_schema={...},                            # slot: schema
        temperature=0.3,
    ),
)
```

Key invariants:

- `system_instruction` is a top-level `config` field, not a message.
- The role for the *model's* turn is `"model"`, not `"assistant"`.
- A `function_response` part must pair with a prior `function_call` part by
  tool name (and, when the SDK supports it, by a call id on multi-call turns).

## Caching markers

Prompt caching is a first-class concern of this track (mod-106 is dedicated to
it). Each provider exposes it as a marker on the envelope, but the shape
differs:

- **Anthropic.** `cache_control: {"type": "ephemeral"}` on any content block
  in `system`, `tools`, `messages[].content`. Up to a small number of cache
  "breakpoints" per request.
- **OpenAI.** Automatic prefix caching on prompts over a minimum token
  threshold; `prompt_cache_key` on the request to group cache lookups. See
  OpenAI's prompt caching docs for the current thresholds.
- **Google.** Explicit `CachedContent` resource managed via `caches.create`,
  referenced from the request as `cached_content`. Much more "resource"
  oriented than the other two.

Mod-106 covers caching in depth; here, the point is that caching sits on the
request (as an explicit resource, as a per-block marker, or as an implicit
prefix match) and is part of the envelope the context engineer owns.

## Metadata, request IDs, safety settings

Each provider offers a different request-level grab-bag:

- **Anthropic.** `metadata.user_id` (opaque per-end-user identifier used by
  abuse systems); `stop_sequences`; `service_tier`; streaming knobs.
- **OpenAI.** `user` (opaque identifier); `metadata` (arbitrary key-value
  map, documented at up to 16 pairs with 64-character keys and 512-character
  values); `store` (whether to retain the response server-side).
- **Google.** `safety_settings` (per-harm-category block thresholds);
  `candidate_count`; `response_logprobs`; `labels` (stringly key-value for
  billing/attribution on Vertex; documented at up to 64 labels per request
  for Google models and up to 32 for partner models, with keys and values
  each capped at 63 characters).

None of these change behaviour by themselves the way a system prompt does, but
every one is part of the on-the-wire envelope and every one has downstream
consequences — abuse scoring, billing attribution, trace correlation. Treat
metadata as a slot (slot 10 in the twelve-slot table), not as plumbing.

## A side-by-side comparison

| Role / slot | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses | Google Gemini |
|---|---|---|---|---|
| System instruction | top-level `system` (string or content-block list) | message with `role: "developer"` (or `"system"`) | request-level `instructions` | `config.system_instruction` |
| User turn | `messages` entry, `role: "user"` | `messages` entry, `role: "user"` | `input` entry, `role: "user"` | `contents` entry, `role: "user"` |
| Model turn (assistant / model) | `role: "assistant"` | `role: "assistant"` | output item with `role: "assistant"` | `role: "model"` |
| Tool definition | top-level `tools` list | top-level `tools` list | top-level `tools` list | `config.tools` list |
| Tool call (request) | assistant content block, `type: "tool_use"` | assistant message, `tool_calls` list | `function_call` output item | model-role `parts` with `function_call` |
| Tool call (result) | user content block, `type: "tool_result"` | `role: "tool"` message | `function_call_output` input item | user-role `parts` with `function_response` |
| Structured output schema | `tools` input_schema (via tool-use pattern) or `output_config.format` with JSON schema | `response_format: {"type": "json_schema", ...}` | `text.format` with JSON schema | `config.response_schema` + `response_mime_type` |
| Cache marker | per-block `cache_control` | `prompt_cache_key` + automatic prefix cache | automatic prefix cache (Responses) | `cached_content` ref |
| Decoding params | request-level `temperature`, `top_p`, `max_tokens` | request-level same | request-level (`max_output_tokens`) | `config.temperature`, `config.top_p`, `config.max_output_tokens` |
| End-user attribution | `metadata.user_id` | `user` | `user` | Vertex `labels` / request-level |

See the OpenAI Responses migration reference, which documents `text.format`
as the Responses-API equivalent of Chat Completions' `response_format`:
<https://developers.openai.com/api/docs/guides/migrate-to-responses>.

## Pitfalls that cost you a day

- Putting a `role: "system"` message inside Anthropic `messages`. It is not a
  documented shape; the system slot is a top-level parameter.
- Expecting `role: "assistant"` to work on Gemini. The model role is
  `"model"`.
- Interleaving a `tool_result` block as its own message on Anthropic. Tool
  results go in a `user`-role content block list.
- Forgetting the `tool_call_id` / `tool_use_id` correspondence. The wire shape
  pairs calls and results by id; drop the id and the provider will reject the
  payload.
- Conflating OpenAI `tools` (the modern general tool mechanism) with legacy
  `functions`. `functions` is deprecated; use `tools`.
- Passing structured-output schemas via the system prompt instead of the
  dedicated `response_format` / `response_schema` field. See chapter 05.

## Summary

- Every provider accepts the same conceptual roles — system, user, assistant,
  tool result — but puts them in different places on the wire.
- Anthropic has no `developer` role and splits the system slot into a
  top-level parameter; tool results go *inside* user messages.
- OpenAI Chat Completions keeps everything in a flat `messages` list; the
  modern `developer` role is preferred over `system`.
- OpenAI Responses promotes instructions to a request-level `instructions`
  field and uses typed items for input/output.
- Google Gemini renames `assistant` to `model`, puts the system slot in
  `config.system_instruction`, and uses `function_response` parts for tool
  output.
- Caching, metadata, decoding knobs, and safety settings live at *request*
  level on every provider — different names, same engineering surface.

Chapter 02 flips this and goes slot by slot, so you can translate any slot in
your mod-101 inventory to its correct provider field.
