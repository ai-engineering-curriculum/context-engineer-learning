# What Is Context Engineering?

## Motivation

Every LLM-powered feature in production is, at inference time, a function from one
thing — the bytes the model sees inside its context window — to one thing — the
bytes it generates next. Everything upstream (your Python code, your framework,
your retrieval pipeline, your memory store, your tool router, your product UI) only
matters to the model to the extent that it changes what sits in that window.

Prompt engineering, as a popular craft, focused on the *wording* of the system and
user messages. Context engineering is the broader discipline: it owns the
**entire envelope** that is handed to the model on every call — not just the
prompt text, but every other byte alongside it.

Anthropic's 2025 engineering post *Effective context engineering for AI agents*
frames it this way: the useful unit of work is not "writing a good prompt" but
"curating everything inside the context window on each turn," because the window
is finite, attention over it is not uniform, and every token competes for the
model's limited attention budget. OpenAI's prompt-engineering guide reaches the
same practical conclusion from a different direction — the structure, order, and
formatting of the content around the user's question are first-class variables.

This chapter defines that envelope precisely, so that every downstream module in
this track can refer back to a shared vocabulary.

## The context envelope

Call one LLM request. The payload the provider sends to the model contains at
least the following *slots*:

| # | Slot | Who usually writes it | Typical shape |
|---|---|---|---|
| 1 | **System prompt / developer instruction** | application developer, prompt engineer | Single string or role=`system`/`developer` message. Persistent voice, policy, constraints. |
| 2 | **User message** | end user (often reshaped by the app) | role=`user` message. The current task. |
| 3 | **Prior conversation turns** | the app, carried across calls | A list of `user` / `assistant` messages, optionally truncated or summarised. |
| 4 | **Tool definitions** | application developer | JSON Schema per tool — `name`, `description`, `parameters`. Available on every call. |
| 5 | **Tool results** | the tools, after the model called them | role=`tool` / `tool_result` messages, interleaved with `assistant` turns. |
| 6 | **Retrieved documents (RAG)** | retrieval pipeline | Text blocks, often wrapped (XML tags, numbered list, source cards). |
| 7 | **Memory state** | memory store (Letta, Mem0, custom) | Facts about the user / session / world, injected into system or user content. |
| 8 | **Few-shot exemplars** | application developer, eval engineer | Example input/output pairs embedded in the system or user content. |
| 9 | **Structured output schema** | application developer | JSON Schema or provider "structured outputs" declaration constraining the response. |
| 10 | **Metadata** | application developer | Request-side knobs that shape decoding and caching — model id, temperature, top-p, stop sequences, cache markers, safety settings. |
| 11 | **Formatting** | assembler | Delimiters, whitespace, ordering, section headers — invisible to humans, highly visible to the model. |
| 12 | **Compression** | assembler | Summaries, pruning, LLMLingua-style token compression, map-reduce composition — what the model *does not* see because the budget did not allow it. |

The envelope is the union of all twelve. If you only edit slot 1 (system prompt)
and slot 2 (user message), you are working at prompt-engineer altitude. If you
own all twelve — their content, their order, their invariants, their caching
layout, their failure modes, and how each is tested — you are working at context
engineer altitude.

## A small concrete example

Here is a minimally realistic Anthropic Messages call. Every numbered comment
maps back to a slot in the table above.

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-5",                                   # slot 10 (metadata)
    max_tokens=1024,                                             # slot 10 (metadata)
    system=[                                                     # slot 1 (system)
        {
            "type": "text",
            "text": (
                "You are a scheduling assistant for Acme Corp. "
                "Follow the booking policy in <policy> exactly."
            ),
            "cache_control": {"type": "ephemeral"},              # slot 10 (cache marker)
        },
        {
            "type": "text",
            "text": "<policy>\n...booking policy prose...\n</policy>",
            "cache_control": {"type": "ephemeral"},
        },
    ],
    tools=[                                                      # slot 4 (tool defs)
        {
            "name": "find_slots",
            "description": "Return open calendar slots for a given day.",
            "input_schema": {
                "type": "object",
                "properties": {"date": {"type": "string"}},
                "required": ["date"],
            },
        }
    ],
    messages=[
        {"role": "user", "content": "Can we meet next Tuesday?"},  # slot 2 (user)
        # slots 3, 5, 6, 7 would appear here on later turns:
        #   prior user/assistant turns, tool_result messages,
        #   retrieved documents, memory snippets.
    ],
)
```

A prompt engineer owns the words inside the two system blocks. A context engineer
owns:

- The **choice to split** the system into two text blocks so the second (the long,
  stable policy prose) is a separate cache segment from the first.
- The **decision** to place the policy in the system slot rather than injecting it
  as a retrieved document on each turn.
- The **shape** of the `tools` list — one tool now, but as a program grows, the
  selection and ordering of tools becomes its own engineering problem (see
  mod-105).
- The **invariant** that `max_tokens` leaves enough headroom for the policy and
  three tool results to still fit, and the **budget sheet** that proves it.
- The **evaluation** that proves wrapping the policy in `<policy>` tags vs. a
  numbered list vs. plain prose actually changes behaviour measurably.

Prompt engineering is a *sub-surface* of context engineering. It is a necessary
craft and this track assumes you have it (see `PREREQUISITES.md`); it is not the
unit of work here.

## Why the envelope is now first-class

Three shifts between 2023 and 2026 pushed context from a prompt-engineer concern
to its own engineering surface:

1. **Context windows grew by two orders of magnitude.** When windows were 4–8k
   tokens, the question was mostly "which 2,000 characters fit." At 200k–2M
   tokens, the question is "which 50,000 tokens *should* be there, in what order,
   against what budget, and cached how." The budget problem became an
   engineering problem.
2. **Tool use and agents arrived.** A single turn now routinely contains tool
   definitions, tool results, intermediate reasoning, and retrieved documents.
   The prompt is a small fraction of the payload. The rest is the envelope — and
   nobody owned it.
3. **Prompt caching changed the cost model.** Provider prompt caches (Anthropic
   `cache_control`, OpenAI prompt caching, Google context caching) mean the
   *order* and *mutability* of envelope slots have a direct cost impact. Getting
   the layout right is worth real money and real latency; getting it wrong
   silently costs both.

The *Effective context engineering for AI agents* post names the resulting role
directly: someone has to decide, per call, what goes in the window, in what
order, with what formatting, and what gets dropped when the budget tightens.
That someone is a context engineer.

## Four properties a context engineer cares about

For every slot in the envelope, and for the envelope as a whole, four questions
drive the work:

1. **Content** — what is in this slot, and why that and not something else?
2. **Order** — where does it sit in the payload, and why there?
3. **Lifetime** — does it live for one call, one turn, one conversation, one
   session, or forever? This governs caching, memory, and eviction.
4. **Invariants** — what must always be true about this slot (e.g., "citations
   list is non-empty when any retrieved document was used"), and how is that
   checked?

Mod-102 turns these four questions into an assembly contract. Mod-103 through
mod-110 work through each slot in detail. Mod-111 instruments the whole
envelope for replay. Mod-112 runs it as a program.

## Summary

- The **context envelope** is the full payload the model sees on a single call:
  system prompt, user message, prior turns, tool definitions, tool results,
  retrieved documents, memory, few-shots, structured-output schema, metadata,
  formatting, and compression.
- **Context engineering** is the discipline that owns all twelve slots end to
  end — content, order, lifetime, invariants — not just the prompt text.
- Prompt engineering is a necessary sub-surface, assumed as prerequisite.
- The rest of this track teaches, slot by slot, how to engineer the envelope so
  that application behaviour is explained by the context — and not by luck.
