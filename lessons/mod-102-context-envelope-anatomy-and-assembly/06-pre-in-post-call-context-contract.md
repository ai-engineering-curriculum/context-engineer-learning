# Pre-Call, In-Call, Post-Call Context

## Motivation

The envelope you ship on any one call is three different kinds of content
glued together. Treat them the same way at your peril: they differ in who
writes them, when they are validated, when they cache, and how they feed the
*next* call. A context engineer's assembly contract has three sections, one
for each of these.

This chapter names the three categories, walks what each requires, and shows
how the three fit together across turns in a conversation or an agent loop.
The deliverable from exercise 05 is a one-page diagram of this split for one
real application.

## The three categories

| Category | What it is | Who writes it | When it is built | Lifetime |
|---|---|---|---|---|
| **Pre-call** | Content assembled *before* the model is invoked and intended to be stable across turns — system prompt, policy, tool definitions, retrieved docs, few-shots, memory snapshot. | Application developer / retrieval pipeline / memory layer. | Before the `create(...)` call. | From "once at app boot" to "once per turn," never *during* the model call. |
| **In-call** | Content attributable to the current turn — the user message, this turn's tool-result turn, this turn's retrieval. | End user (via UI) / tool runtime. | At turn boundary. | One call. |
| **Post-call** | Content the model produced that will feed the *next* call — assistant turn, assistant tool_use blocks, assistant structured output. | The model. | After the call completes. | Carries forward until compaction, truncation, or session end. |

Every slot in mod-101's twelve-slot table maps cleanly to one of these
categories:

- **Pre-call:** slots 1 (system), 4 (tool definitions), 6 (retrieved docs,
  on retrieval-at-start apps), 7 (memory snapshot), 8 (few-shots),
  9 (structured-output schema), 10 (metadata), 11 (formatting), 12
  (compression that ran against the prior conversation).
- **In-call:** slot 2 (user message), slot 5 (tool results for *this* turn),
  turn-scoped parts of slot 6.
- **Post-call:** slot 3 as of next turn (the assistant turn you just
  produced is prior-turn on the next call), and whatever the next call's
  memory layer decides to write back.

The useful property: each category has different *testing* and *caching*
semantics. Confusing them is the single most common cause of flaky agents.

## Pre-call context: the stable layer

### Contract

Pre-call content is the layer the application *promises* will be present on
every call that matches a given trigger. The contract is:

- **Completeness.** Every pre-call slot that should be filled is filled.
  Missing slots are either explicitly blank with a reason recorded, or
  they fail validation.
- **Provenance.** Each piece of content carries a source id and a version.
  The slot inventory from mod-101 is the schema for provenance.
- **Budget.** The pre-call tokens fit a declared budget with headroom
  reserved for the in-call user turn and for the model's output tokens.
- **Stability over the cache window.** Content that is meant to cache
  (system blocks, tool definitions, stable retrieval) does not change
  byte-for-byte between consecutive calls that should hit the cache.
- **Versioning.** Any change to a pre-call slot that affects behaviour is
  gated by an eval (mod-108) and tagged with a version.

### Build order

A good rule of thumb for pre-call assembly order:

1. **Resolve the user intent** enough to pick the right system prompt and
   the right toolset (sometimes a cheap classifier, sometimes a direct
   feature flag). This is still pre-call — you have not asked the main
   model yet.
2. **Fetch pre-call retrieval.** Retrieval that is intent-stable can
   happen here; turn-specific retrieval is in-call.
3. **Fetch memory snapshot.** From the memory layer (mod-104).
4. **Render the system slot.** Jinja template over the Pydantic context.
5. **Build the tool-definition list.** Usually fixed per feature; fetch
   dynamic tool metadata here.
6. **Attach cache markers.** On Anthropic, decide where the ephemeral
   markers go; on OpenAI, decide whether to set `prompt_cache_key`; on
   Google, resolve the `cached_content` reference.
7. **Set metadata.** Model id, decoding, end-user attribution.

Each step is a pure function of inputs; each is testable in isolation.

### Example contract document

Shape of a pre-call contract for the running support-ticket app:

> **Trigger:** `/draft-response` invoked on an open support ticket.
>
> **Pre-call envelope:**
> - System slot: `prompts/support_v3.md`, version `v3.2.1` (SHA pinned).
>   - Persona block (persona.md, sha1 `abc…`), non-cached.
>   - Policy block (`policy_<tenant>.md`, sha1 pinned per tenant),
>     cached with `cache_control: ephemeral`.
> - Tool definitions: four tools, pinned in `tools/support.py`; the
>   definition list has a snapshot test.
> - Retrieved docs: top-K runbooks via `search_runbooks(ticket_id)`;
>   K ≤ 5; each chunk carries `chunk_id`, `runbook_id`, `score`,
>   `captured_at`.
> - Few-shots: two examples embedded in system (versioned alongside
>   the system prompt).
> - Structured-output schema: `SupportDraft` v1, enforced via
>   `response_format` (OpenAI) / `return_draft` tool (Anthropic).
> - Metadata: `model=…`, `temperature=0.3`, `max_tokens=1024`,
>   `user=ticket_id`.
> - Budget: pre-call tokens ≤ 60k; in-call ticket body ≤ 20k;
>   expected model output ≤ 1k.
>
> **Validation:** rendered envelope is snapshot-tested; token budget is
> checked at assembly; policy provenance must be non-null (Pydantic
> validator).

That paragraph is a context contract. Mod-112 turns it into a program
artefact; mod-108 turns its budgets and provenance invariants into
automated gates.

## In-call context: the current turn

### Contract

In-call content is what makes *this* call different from every other call.
It is explicitly short-lived.

- **Attribution.** Content attributable to the end user goes on the user
  role; content attributable to a tool goes in a tool-result block. Never
  blend them.
- **Shape stability.** The user message's *shape* is stable across turns
  (always the sanitised ticket body, always the same wrapper) even
  though its *content* varies.
- **Pairing.** On tool-use turns, the current-turn tool_result content
  must pair with the model's prior tool_use. See chapter 01's invariants.
- **Sanitisation.** The user message is the first place untrusted content
  enters the envelope. Decide and record how it is sanitised (and what
  "sanitised" means) — mod-109 picks this up in detail.

### Build order

1. Receive the user action (API request / UI event).
2. Sanitise (strip PII per policy, neutralise prompt-injection patterns
   per mod-109's rules).
3. Wrap in the application's canonical in-call wrapper (`<ticket id=…>`,
   `<user_question>`, whatever your delimiter convention is).
4. If this turn is a tool-result turn, gather all tool outputs for the
   prior assistant's tool-uses and format them in the right provider
   shape (slot 5 translation from chapter 02).
5. Attach a correlation id (request id, trace id, span id) to the call's
   metadata so observability can pair the in-call content to its trace.

### Where in-call content leaks into pre-call

Two patterns deserve a warning:

- **Turn-specific retrieval.** If retrieval is parameterised by the user
  turn ("fetch runbooks that match *this* ticket"), the retrieved docs
  are *in-call*, not pre-call, and they should not be inside a cached
  block. A common bug: the retrieval goes into a system block marked
  `cache_control: ephemeral`, which both breaks caching (different
  content, cache miss) and is attributing user-specific content to the
  stable layer.
- **Memory read.** Reading from the memory layer is pre-call, but the
  *memory keyed by this user* is per-session. Decide whether the memory
  block caches at tenant level, per-session level, or not at all.

## Post-call context: what the model gave you

### Contract

Post-call content is what the model produced. Your assembler's job is to
treat it as *data*, not as truth.

- **Raw capture first.** Save the full raw response — text, tool_use
  blocks, structured output — before any parsing or validation. If
  something goes wrong downstream, replay depends on having the raw bytes.
- **Validation.** Chapter 05's structured-output validation runs here.
- **Decomposition.** The model may have produced multiple content blocks
  (reasoning + tool_use + text, or several tool_uses). Each becomes a
  distinct piece of downstream state.
- **Next-call carry.** What exactly gets carried into the next call's
  pre-call state (memory writes) and prior-turn state (conversation
  history) is a *decision*, not a default. Write it down.

### Build order (for the next call's envelope)

1. **Record the full raw response** to your observability sink.
2. **Validate structured output** (chapter 05). If retry-on-invalid is
   enabled and triggered, the retry has its own post-call treatment.
3. **Decide memory writes.** The memory layer (mod-104) consumes the
   post-call content and updates the memory store under its own
   policy.
4. **Decide prior-turn carry.** Not every assistant turn needs to be
   carried verbatim. For tool-using agents, you may compact the "model
   called tool, tool returned X, model summarised" sequence into a
   single assistant summary. Mod-107 covers this.
5. **Decide tool execution.** If the assistant produced a `tool_use`
   block, the tool runtime dispatches, produces a `tool_result`, and
   builds the *next* call's in-call content.

### Post-call is where silent regressions hide

Post-call processing is the easiest place to accrue invisible behaviour
drift. Three symptoms to watch for:

- **Summarising prior turns silently.** If your assembler summarises the
  assistant turn into the next call's pre-call context without marking
  it as a summary, replay diverges from production and evals lie.
- **Writing to memory without tags.** A memory write that doesn't record
  which call produced it, under which prompt version, with which
  confidence, becomes a poisoned pill a few sessions later.
- **Dropping tool errors.** If the tool runtime catches an exception and
  returns `null`, the model sees "no result" and improvises. Return an
  explicit structured error — mod-105 is adamant on this.

## The three categories across a conversation

A two-turn conversation on the support-draft app illustrates the flow.

**Turn 1 — user asks a question.**

*Pre-call for turn 1 (assembler runs):*

- System persona + policy (cached).
- Tool definitions.
- Retrieved runbooks (based on the ticket).
- Few-shots.
- Metadata.

*In-call for turn 1:*

- User message containing the sanitised ticket body.

*The call:* `create(...)` returns `assistant_1`.

*Post-call for turn 1:*

- `assistant_1` recorded verbatim.
- Structured output validated (chapter 05).
- Memory: nothing to write yet (optional).
- Prior-turn carry: `assistant_1` added verbatim to the transcript.

**Turn 2 — user follows up.**

*Pre-call for turn 2 (assembler runs again):*

- Same system persona + policy (cache hit).
- Same tool definitions (cache hit).
- Potentially *new* retrieval based on the follow-up — in-call content,
  not cached.
- Memory snapshot refreshed (now including whatever was written after
  turn 1).
- Prior turns prepended: `user_1`, `assistant_1`.

*In-call for turn 2:*

- User message containing the follow-up (sanitised).

*The call:* `create(...)` returns `assistant_2`.

*Post-call for turn 2:*

- `assistant_2` recorded.
- Structured output validated.
- Memory: possibly update "user confirmed solution worked."
- Prior-turn carry: transcript now has `user_1`, `assistant_1`, `user_2`,
  `assistant_2`.

Three invariants fall out of this picture:

1. The **pre-call stable layer** is identical byte-for-byte on turn 1 and
   turn 2 (hence the cache hit). If it isn't, your caching strategy is
   broken.
2. The **in-call user turn** is unique to each turn; nothing from a prior
   turn contaminates it.
3. The **post-call carry** is exactly as rich as the next pre-call needs
   it to be — nothing more, nothing less. Carry too much and you burn
   tokens; carry too little and the model forgets.

## The one-page diagram (exercise 05)

The deliverable for this module is a one-page diagram, for one real
application, that shows:

- The three category columns (pre-call, in-call, post-call).
- Which envelope slot is populated on each turn, under which column.
- The flow arrows: in-call user → provider → post-call → next turn's
  pre-call.
- The cache boundary line (which bytes are expected to repeat).
- Who writes each box (role: context engineer, prompt engineer, product,
  RAG engineer, memory service, tool runtime).

If the diagram fits on a page, your model of the envelope is clear. If it
doesn't, something in the design is blurry and worth clarifying now rather
than in production.

## Summary

- The envelope on one call is three categories: pre-call (stable layer),
  in-call (current turn), post-call (model output + what carries
  forward).
- Each category has a different contract: pre-call owns provenance,
  caching, and budget; in-call owns attribution, sanitisation, and
  pairing; post-call owns raw capture, validation, and memory / history
  policy.
- Confusing them produces specific bug patterns: caching breaks when
  per-turn content sneaks into the stable layer; replay diverges when
  post-call silently summarises; tools misbehave when errors land as
  `null` instead of structured results.
- The exercise 05 one-page diagram is the deliverable this module ships;
  every downstream module reads it.
