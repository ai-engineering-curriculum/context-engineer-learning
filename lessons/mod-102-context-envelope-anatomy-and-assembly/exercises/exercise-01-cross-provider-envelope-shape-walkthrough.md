# exercise-01: Cross Provider Envelope Shape Walkthrough

**Estimated effort:** 2 hours

## Objective

Take the mod-101 slot inventory from exercise 05 (or, if you do not have
one, build a minimal inventory for a small example app) and render the
same envelope as a payload on four provider surfaces:

1. Anthropic Messages (`messages.create`).
2. OpenAI Chat Completions (`chat.completions.create`).
3. OpenAI Responses (`responses.create`).
4. Google Gemini (`generate_content`).

Produce a single commented walkthrough — notebook or long-form markdown
— where each slot from the inventory is shown in each provider's native
field. The point is to *feel* where the slots move between providers,
not to ship production code.

## Prerequisites

- Chapters `01-message-role-conventions-across-providers.md` and
  `02-slot-to-role-translation.md` read end-to-end.
- Mod-101 exercise 04 toolchain working (you need all three provider
  SDKs installed and keys configured).
- A mod-101 exercise 05 slot inventory for an app, or a small example
  app you can describe in 10 lines.

## What to produce

A single committed file:
`notes/mod-102/envelope-walkthrough-<app-slug>.md` (or a `.ipynb`
notebook). Structure:

1. **App header (5 lines).** Name, one-sentence description, which
   slots are actively used (of the 12), which model id you're targeting
   per provider, date.
2. **A reference input fixture.** One Pydantic (or plain-dict) object
   with every input the envelope needs — the user message, retrieved
   docs, memory state, tool definitions, etc. This is the *single
   source* every provider block renders from.
3. **Four payload sections** (one per provider surface). Each section:
   - A labelled code block showing the full `create(...)` kwargs
     object.
   - An inline comment on every line that maps back to a slot number
     from the twelve-slot table.
   - A short note on the one or two places this provider's shape is
     *different* from the others (e.g., "tool results ride inside a
     `user` message on Anthropic, but are their own `role: tool`
     message on Chat Completions").
4. **A side-by-side comparison table.** Reuse the slot-to-provider
   table from chapter 02 but fill in the *actual fields and values*
   from your fixture, not the generic shapes.
5. **A short "what surprised me" section (3-5 bullets).** Things you
   did not realise until you tried to render the same slot on all four.

You do not need to *call* the providers — you just need to construct
the kwargs object. The walkthrough is about shape, not responses.

## Starter guidance

- Start with the *simplest* representative turn: a single user message,
  a system prompt, one tool definition, one retrieved chunk. Skip the
  tool-result slot for the first pass; add it as a second-turn example
  after the single-turn shapes are solid.
- For OpenAI Chat Completions, use the `developer` role for the
  system slot (chapter 01's recommendation). Note what changes if you
  pick `system` instead.
- Keep the fixture outside the four payload blocks. The point is to
  render *the same* input four ways.
- Use `json.dumps(..., indent=2, default=str)` to pretty-print the
  Anthropic and OpenAI payloads. For Gemini, `types.Content` objects
  do not JSON-serialise cleanly — render them as repr or use the
  SDK's `to_json()` helper.
- When you add a tool-result turn (either in the main fixture or in
  a stretch), make sure the `tool_use_id` / `tool_call_id` pairings
  are correct — see chapter 01's pairing invariants.

## Acceptance criteria

- File exists at the committed path.
- App header has all five lines including the four model ids.
- A single reference fixture object is defined and is the input to
  every provider block.
- Four payload blocks present, each with inline slot-number comments.
- Comparison table is filled in with concrete values from your
  fixture, not generic placeholders.
- "What surprised me" section is non-empty and specific.
- The walkthrough *runs* locally: every code block executes without
  error (constructing kwargs, not necessarily calling the provider).

## Stretch goals

- Add a second turn to the fixture (the user asked a follow-up after
  the model used a tool). Render both turns for all four providers.
  Note which provider's shape got noticeably more complex and why.
- Pick one slot that your mod-101 inventory marked as "no owner."
  Add it to the fixture, render it correctly across providers, and
  note which provider's native shape makes it easiest to own.
- Repeat the exercise for an audio or image input. Note how each
  provider handles multimodal content blocks and which slot(s) they
  fall under.
- Count tokens on the rendered system slot for each provider (using
  Anthropic `count_tokens`, `tiktoken`, and Google's token counting
  endpoint) and note the divergence. This is a lead-in to mod-106.
