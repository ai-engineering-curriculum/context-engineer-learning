# Slot-to-Role Translation

## Motivation

Chapter 01 walked the provider surfaces role by role. This chapter walks them
**slot by slot** — the twelve envelope slots from mod-101, each one paired
with the exact Anthropic / OpenAI / Google field it rides on. It is the
reference you keep open while writing the assembler in chapter 03.

If chapter 01 was "what each role means on each provider," this one is "given
one row in your context slot inventory, where on the wire does that row
land." A learner who can read this chapter and, without re-reading chapter 01,
produce the correct JSON for a given slot on any provider has the translation
layer. That translation layer is the base skill of this module.

## How to read the per-slot section

For every slot you will see:

- **Slot definition.** One sentence restating what the slot is.
- **Anthropic / OpenAI / Google row.** The *exact field* on each provider,
  with a snippet of its on-the-wire shape.
- **Translation rule.** The invariant you want in your head so you never have
  to look this up again mid-feature.
- **Common misplacements.** The three or four ways teams routinely put this
  slot in the wrong place.

The code snippets are abbreviated — enough to show the shape, not production
code. The full assembler is in chapter 03.

## Slot 1: System prompt

**Definition.** The persistent, non-user instruction that scopes the model's
behaviour — voice, persona, policy, capabilities, refusal rules.

- **Anthropic.** Top-level `system` parameter. String or list of text content
  blocks. Prefer the list form once you want caching granularity.
  ```python
  system=[
      {"type": "text", "text": "You are ..."},
      {"type": "text", "text": "<policy>...</policy>",
       "cache_control": {"type": "ephemeral"}},
  ]
  ```
- **OpenAI Chat Completions.** First message with `role: "developer"` (or
  `role: "system"` on older code).
  ```python
  messages=[{"role": "developer", "content": "You are ..."}, ...]
  ```
- **OpenAI Responses.** Request-level `instructions` field.
  ```python
  instructions="You are ..."
  ```
- **Google Gemini.** `config.system_instruction` (a `Content` with one or
  more `text` parts).
  ```python
  config=types.GenerateContentConfig(
      system_instruction="You are ...",
  )
  ```

**Translation rule.** The system slot is *not* a user message. It is a
top-level field on three of four surfaces, and a specifically-roled first
message on the fourth. If you catch yourself prepending a `"System: ..."`
line to a user message, stop and route it to the right slot.

**Common misplacements.**

- Putting the system slot inside Anthropic `messages` as a `role: "system"`
  entry. That shape is not accepted.
- Routing it to a user turn ("the first user message *is* my system prompt").
  Breaks caching, breaks evals, confuses attribution.
- Splitting it across both system and user turns in a way that isn't planned.
  Pick one home per fact; use multiple system blocks if you need cache
  granularity.

## Slot 2: User message

**Definition.** The content attributed to the end user on this turn.

- **Anthropic.** `messages` entry with `role: "user"`, `content` as string or
  content-block list.
- **OpenAI Chat Completions.** `messages` entry with `role: "user"`.
- **OpenAI Responses.** `input` entry with `role: "user"`, or top-level
  `input` string if there is only one.
- **Google Gemini.** `contents` entry with `role: "user"`.

**Translation rule.** Only content the end user actually produced belongs
here. Application-layer rewrites (sanitisation, template wrapping, retrieval
augmentation) should be documented and belong to the assembler's contract, not
to a vague "the user message is whatever ends up in slot 2."

**Common misplacements.**

- Injecting retrieved documents (slot 6) into the user content with no
  delimiter or provenance tag. You lose the ability to tell in replay what
  the user actually asked.
- Prepending an application instruction ("Remember to cite your sources:") to
  the user message. That instruction belongs in the system slot or in a
  developer-authored preamble; see chapter 06's pre-call contract.

## Slot 3: Prior conversation turns

**Definition.** The history of the conversation up to this call — the
previous user and assistant turns.

- **Anthropic.** Earlier entries in `messages` with alternating
  `user` / `assistant` roles. The most recent user turn is the current one;
  everything before is history.
- **OpenAI Chat Completions.** Earlier entries in `messages`.
- **OpenAI Responses.** Earlier entries in `input`, *or* use the stateful
  `previous_response_id` to let the server keep history.
- **Google Gemini.** Earlier entries in `contents` with `user` / `model`
  alternation.

**Translation rule.** On three of four surfaces, prior turns are *in the
same list* as the current user turn — history and present differ only by
position. On OpenAI Responses you can opt into server-side history by passing
`previous_response_id`.

**Common misplacements.**

- Dumping the prior transcript as a single blob into the system prompt. You
  lose role attribution and cache granularity.
- Injecting a summarised history as a `role: "user"` turn without flagging it
  as a summary. See mod-107 on compression.

## Slot 4: Tool definitions

**Definition.** The schema of each tool the model can call — name,
description, input schema.

- **Anthropic.** Top-level `tools` list; each tool has `name`, `description`,
  `input_schema` (JSON Schema).
  ```python
  tools=[{
      "name": "search",
      "description": "...",
      "input_schema": {"type": "object", "properties": {...}, "required": [...]},
  }]
  ```
- **OpenAI Chat Completions / Responses.** Top-level `tools` list; each tool
  has `type: "function"` and a `function` object with `name`, `description`,
  `parameters` (JSON Schema).
  ```python
  tools=[{
      "type": "function",
      "function": {"name": "search", "description": "...", "parameters": {...}},
  }]
  ```
- **Google Gemini.** `config.tools` list; each tool is a `Tool` object with a
  `function_declarations` list, each declaration carrying `name`,
  `description`, `parameters` (JSON Schema).
  ```python
  config=types.GenerateContentConfig(tools=[types.Tool(function_declarations=[
      {"name": "search", "description": "...", "parameters": {...}},
  ])])
  ```

**Translation rule.** All three providers accept JSON-Schema-shaped
parameter definitions, and all three keep tool definitions **separate from
messages**. They are a request-level list, not a message. The descriptions
are read by the model on every call; mod-105 goes deeper on tool-definition
engineering.

**Common misplacements.**

- Rewriting tool descriptions inside the system prompt. The model reads the
  tools list; duplicating descriptions in the system prompt wastes tokens,
  invites drift between the two copies, and breaks tool-use pairing.
- Shipping large tool catalogs without `tool_choice` control. See mod-105.

## Slot 5: Tool results

**Definition.** The output of a tool the model previously requested.

- **Anthropic.** Content block of `type: "tool_result"` inside a
  `role: "user"` message, with a `tool_use_id` matching the assistant's
  earlier `tool_use` block.
  ```python
  {"role": "user", "content": [
      {"type": "tool_result", "tool_use_id": "toolu_01", "content": "..."},
  ]}
  ```
- **OpenAI Chat Completions.** A whole message with `role: "tool"` and
  `tool_call_id`.
  ```python
  {"role": "tool", "tool_call_id": "call_1", "content": "..."}
  ```
- **OpenAI Responses.** `input` item of `type: "function_call_output"` with
  `call_id`.
- **Google Gemini.** `function_response` part inside a `role: "user"`
  content.
  ```python
  types.Content(role="user", parts=[types.Part.from_function_response(
      name="search", response={"result": "..."})])
  ```

**Translation rule.** Tool results are pieces of *evidence the model
requested*, not user content. On Anthropic and Gemini they ride inside user
messages (as typed parts/blocks); on OpenAI they have their own role or item
type. In every case they carry a correlation id back to the request.

**Common misplacements.**

- Dropping the `tool_use_id` / `tool_call_id`. The provider will reject the
  payload, or the model will hallucinate a different tool.
- Interleaving tool results across multiple user messages when they belong in
  one. The convention is: assistant turn with N tool calls → one user turn
  with N matching tool-result blocks.
- Returning tool failures as `null`. The model will silently retry or
  improvise. Return an explicit error shape — see chapter 05.

## Slot 6: Retrieved documents (RAG)

**Definition.** Documents or passages pulled by a retrieval pipeline to
ground the model on this turn.

- **Anthropic.** Text content blocks inside a `role: "user"` message (or
  inside the system list, depending on persistence). Anthropic also has a
  dedicated `document` content block type that cooperates with its citations
  feature:
  <https://docs.anthropic.com/en/docs/build-with-claude/citations>.
- **OpenAI Chat Completions / Responses.** A text message (usually
  `developer` or `user`) that embeds the retrieved content, typically wrapped
  with delimiters you choose.
- **Google Gemini.** Text parts inside `contents`, or — if you are using
  Vertex's retrieval tools — a server-side retrieval tool declared in
  `config.tools`.

**Translation rule.** Retrieval is not a role; it is content that *rides on*
the system or user slot. Pick one home per application (usually: ground-truth
style policies in system, per-turn retrieved passages in user) and make the
boundary a documented invariant in your assembler. Always carry a provenance
tag — document id, URI, retrieval timestamp — through to the envelope so
later evaluation (mod-108) and observability (mod-111) can attribute model
output back to the chunk that supported it.

**Common misplacements.**

- Concatenating documents without delimiters or source tags. The model will
  conflate them and you will not be able to debug.
- Packing retrieved docs into the system slot on every turn when they are
  turn-specific. Breaks caching and inflates persistent context.

## Slot 7: Memory state

**Definition.** Facts carried across turns or sessions — user preferences,
long-term facts, running summaries.

None of the three providers has a native `role: "memory"`. Memory is written
by your memory layer into one of the existing slots:

- **System slot** for durable facts about the user and the app (voice-level
  memory).
- **User slot** or a preamble inside it, for turn-scoped context ("you are
  mid-ticket #482").
- **Prior turns** for short-term working memory.
- **Retrieval into user slot** for long-tail episodic memory.

**Translation rule.** Memory is a *producer* slot, not a *role*. The memory
layer writes into the envelope; the envelope has no first-class memory role.
Mod-104 is dedicated to this surface — placement, eviction, write-back, PII
constraints.

**Common misplacements.**

- Appending memory to the end of the user message where cache can't reach
  it. Prefer the system slot for stable memory with a dedicated cache
  breakpoint.
- Writing both "profile memory" and "episodic memory" to the same slot with
  the same delimiter. You lose the ability to evict independently.

## Slot 8: Few-shot exemplars

**Definition.** Example input/output pairs placed in the envelope to show the
model what you want.

Few-shots have no dedicated role on any provider. They ride on:

- The **system slot**, embedded as an `## Examples` or `<examples>` section
  — the common choice for stable demonstrations.
- A **series of `user` / `assistant` turns** at the start of `messages` —
  the "replayed conversation" pattern. The model treats them as prior turns.
- **Retrieved exemplars** from a vector store — see mod-103.

**Translation rule.** Pick one home for few-shots per application and make it
explicit. The "replayed turns" pattern is powerful on tool-using agents (it
teaches the model the tool-call shape by example) but is costly in tokens.
The "embedded block" pattern caches better.

**Common misplacements.**

- Shipping few-shots that drift from the current prompt as the system prompt
  evolves. Few-shots are versioned with the system prompt, not separately.
- Using few-shots as de-facto evals. The eval set is a separate artefact; see
  mod-108.

## Slot 9: Structured output schema

**Definition.** A machine-readable description of the response shape the
caller will parse.

- **Anthropic.** Three patterns. Pattern A: a tool whose `input_schema` is
  the desired output shape, and `tool_choice` set to force that tool; the
  model's response is a `tool_use` content block with structured `input`.
  Pattern B: free-text output constrained by instructions in the system
  slot, validated after decode. Pattern C (now documented as stable):
  request-level `output_config.format` with `type: "json_schema"`, which
  constrains decoding against the schema. See
  <https://platform.claude.com/docs/en/build-with-claude/structured-outputs/format-api-responses>.
  The tool-as-schema pattern remains an idiomatic alternative and is still
  the only path in codebases that pre-date the dedicated surface.
- **OpenAI Chat Completions.** `response_format` with
  `{"type": "json_schema", "json_schema": {"name": "...", "schema": {...},
  "strict": true}}`. Strict mode constrains decoding to match the schema.
- **OpenAI Responses.** Equivalent schema surface on the request
  (`text.format` / `response_format`, depending on SDK version). See
  <https://platform.openai.com/docs/guides/structured-outputs>.
- **Google Gemini.** `config.response_schema` (an OpenAPI-subset schema) plus
  `config.response_mime_type = "application/json"`. Constrained decoding.

**Translation rule.** Structured output has three decidable options, chosen
per provider: *schema-constrained decoding* (OpenAI structured outputs,
Gemini response schema), *tool-as-schema* (Anthropic's idiom), or *post-hoc
validation on free-text output* (any provider, retry-on-invalid). Chapter 05
walks the decision; this row is the "where does the schema go" table.

**Common misplacements.**

- Shoving the schema into the system prompt as prose when the provider has a
  dedicated schema field. You lose the provider-side guarantee and still pay
  the prompt tokens.
- Setting both `response_format` and asking for Markdown in the system
  prompt. Pick one output modality per call.

## Slot 10: Metadata (model, decoding, cache markers)

**Definition.** Request-level knobs that shape decoding, caching, routing,
and attribution.

- **Anthropic.** `model`, `max_tokens`, `temperature`, `top_p`, `top_k`,
  `stop_sequences`, `service_tier`, `metadata.user_id`, per-block
  `cache_control`.
- **OpenAI.** `model`, `temperature`, `top_p`, `max_tokens` /
  `max_completion_tokens`, `stop`, `seed`, `user`, `metadata` (free-form
  key-value map on supported endpoints), `prompt_cache_key`, `store`.
- **Google Gemini.** `model`, `config.temperature`, `config.top_p`,
  `config.top_k`, `config.max_output_tokens`, `config.stop_sequences`,
  `config.safety_settings`, `config.cached_content`, Vertex `labels`.

**Translation rule.** These are *envelope*, not plumbing. A silent change to
`temperature`, `top_p`, or a cache marker changes behaviour and cost.
Record every metadata choice in the slot inventory and gate it the same way
you gate system-prompt changes.

**Common misplacements.**

- Treating decoding parameters as "framework defaults" and never checking
  them. Pin them.
- Turning on `store` or server-side logging without a privacy review.
- Leaving `metadata.user_id` / `user` blank. End-user attribution is the
  only way abuse systems can distinguish one tenant from another.

## Slot 11: Formatting

**Definition.** Delimiters, section headers, whitespace, ordering — the
invisible structure around your content.

There is no "formatting" field on any provider. Formatting is what your
assembler puts into text content before it hits the wire. Still, it is a
slot because:

- The *order* in which slots appear inside the envelope affects behaviour.
- The *delimiters* (`<policy>...</policy>` vs. `=== POLICY ===` vs. numbered
  list) affect how the model parses your content.
- The *whitespace* around cache breakpoints affects whether the cache hits
  (a change to a single space before a `cache_control` block breaks the
  cache).

**Translation rule.** Formatting is state owned by the assembler. Codify it:
a single Jinja layout, a Pydantic model that records which delimiter style
is in use, a snapshot test that catches "someone added a space." Chapter 03
makes this concrete.

**Common misplacements.**

- Different delimiters for different slots ("retrieved docs separated by
  `---`, policy separated by `===`, examples separated by `***`"). The
  model benefits from consistency; one convention per app.
- Letting formatting live in f-strings scattered across the codebase.
  Formatting is centralised in the assembler or it is not managed.

## Slot 12: Compression

**Definition.** The summarising, pruning, truncation, and reordering the
assembler does when the raw envelope exceeds budget.

Compression is not a wire-level slot. Like formatting, it is a producer step
inside your assembler. But like formatting, it *has* wire-level consequences:
a summarised history is a different `messages` list than the raw one.

**Translation rule.** Every compression decision must leave a trace: what
was removed, by what rule, with what summary standing in. Mod-107 covers
the algorithms; your envelope assembly contract (chapter 06) records *that*
compression ran.

**Common misplacements.**

- Truncating mid-tool-call. See chapter 01's pairing invariants — if you
  drop the `tool_use` but keep the `tool_result`, the payload is malformed.
- Summarising silently with no trace, so replay diverges from production.

## Translation checklist

Before you call `create(...)` on any provider, confirm:

1. The system slot is in the top-level field (Anthropic, Responses, Gemini)
   or the first developer/system message (Chat Completions).
2. Tools live in the top-level `tools` list (or Gemini `config.tools`), not
   in the system prompt.
3. Every tool-use block has a paired tool-result block with matching id.
4. Retrieved docs carry a provenance tag.
5. Memory is routed to the planned slot (usually system for stable, user for
   turn-scoped).
6. Few-shots live in exactly one place.
7. Structured output goes through the dedicated schema field or via the
   tool-as-schema idiom — not as free prose.
8. Metadata (model, decoding, cache markers, user id) is set explicitly, not
   defaulted silently.
9. Delimiters are consistent across slots.
10. Compression (if any) has left a trace in the assembler's output.

## Summary

- The twelve envelope slots from mod-101 map to *specific* fields on each
  provider — never to the same field across all three.
- System, tool definitions, metadata, and structured-output schema are
  request-level fields on at least two of three providers.
- Tool results and memory are not standalone roles; they ride inside user
  messages (Anthropic / Gemini) or a dedicated tool role (OpenAI).
- Formatting and compression do not have wire fields but have wire
  consequences. Centralise them in the assembler.
- The remaining chapters assume you have this translation table internalised.
  Chapter 03 turns it into code.
