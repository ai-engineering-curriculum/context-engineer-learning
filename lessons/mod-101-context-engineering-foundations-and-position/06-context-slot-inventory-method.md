# The Context Slot Inventory

## Motivation

The deliverable for this module is a **one-page context slot inventory** for
one real application you know. It is small on purpose — fit it on a single
page — and it does two jobs:

1. It forces you to look at an application you *already* know and name every
   byte that ends up in the model's context window on one call. If you cannot
   produce the inventory, you do not yet understand the context surface of
   that application.
2. It names the **gap** this role fills — the slots nobody currently owns, the
   slots owned implicitly by code that was not written for it, the slots that
   change behaviour but are never evaluated. That gap is the business case for
   the role.

The inventory is also the artefact every downstream module reads: mod-102
turns it into an assembly contract, mod-103 and mod-104 fill in the retrieval
and memory slots, mod-108 writes the evals that gate each slot, mod-112 turns
the gap column into a staffing plan.

## The twelve slots, as a worksheet

Start from the twelve slots in ch. 01. For each slot, fill in four columns:

| Column | Question |
|---|---|
| **Content** | What goes in this slot *on one typical call* for this app? Be specific — "a 3-shot example block titled `## Examples`" is useful; "some few-shots" is not. |
| **Source of truth** | Where does this content come from today? (file in repo? config service? retrieval pipeline? a hard-coded string in a Python handler?) |
| **Owner today** | Which human or team currently writes and reviews changes to this content? If the answer is "the LLM application developer by default because nobody else looked," that *is* the answer and the inventory should say so. |
| **Gap** | What is wrong with the status quo for this slot? ("No eval gates changes," "duplicated across three services," "shipped last quarter with no versioning," "we have never measured the delta.") |

The final inventory is a one-page table with 12 rows and 4 (+1 for the slot
name) columns. That is it.

## A worked, redacted example

Here is what the inventory can look like for a real but anonymised app — a
customer-support-ticket drafting assistant inside a mid-size SaaS.

| Slot | Content | Source of truth | Owner today | Gap |
|---|---|---|---|---|
| 1. System prompt | 320-word persona + 180-word policy | `prompts/support_v3.md` in repo | PM edits; eng reviews | No eval gates edits; last change caused a 6% refusal-rate regression caught in week-two |
| 2. User message | User ticket body, verbatim | HTTP request field | Product (API contract) | Not sanitised for prompt-injection payloads inside ticket text |
| 3. Prior turns | Last 6 turns of the current chat, unmodified | In-memory session store | App developer | No compaction; long chats hit 180k before the summariser runs |
| 4. Tool definitions | `lookup_entitlement`, `search_runbooks`, `create_task`, `escalate` | Hard-coded in handler | App developer | Field descriptions never evaluated against behavioural delta |
| 5. Tool results | Raw JSON, truncated to 8k chars | Tool implementations | App developer | No per-tool failure shape; errors appear as `null` and model silently retries |
| 6. Retrieved docs | Top-5 runbook chunks, concatenated with `---` separator | RAG service `search_runbooks` | RAG team | Chunk-format change broke citation extraction last sprint |
| 7. Memory | None explicit; prior turns are the only persistence | — | — | **No owner for cross-session memory** — major gap |
| 8. Few-shot exemplars | Two examples inside the system prompt | `prompts/support_v3.md` | PM | Never A/B'd against zero-shot; cost of keeping them is not known |
| 9. Structured output | None; free text; PM extracts fields via regex downstream | — | Downstream consumer | Should be JSON Schema; regex fragility causes ~1% silent misroutes |
| 10. Metadata | `model=claude-sonnet-4-5`, `temperature=0.3`, no cache marker | Hard-coded | App developer | No prompt-cache markers; system block is re-processed every call |
| 11. Formatting | Policy and examples delimited with `===` lines | `prompts/support_v3.md` | PM | Inconsistent with runbook `---` separator; model confuses the two |
| 12. Compression | Window-overflow handler truncates oldest turns | Code in `session.py` | App developer | Truncates mid-tool-call sometimes; no summary written |

**Gap summary (bottom of the page):**

> The app has no owner for memory (slot 7), no owner for structured output
> (slot 9), no eval gate on system-prompt changes (slot 1), no cache-aware
> layout (slot 10), and inconsistent formatting between retrieval and policy
> text (slot 11). The context engineer closes four of the five directly; the
> fifth (structured output) is a shared slot with the downstream consumer.
> Estimated impact: refusal-rate stability, token-cost drop from cache hits,
> fewer silent misroutes, safer long-chat behaviour. Modules 102, 104, 106,
> 108, and 112 cover the work.

Notice what the inventory is *not*: it is not a design doc, not a project
plan, and not an incident report. It is a scoped one-page x-ray of where
the context surface sits today.

## How to produce yours in two hours

Exercise 05 is this. A workable approach:

1. **Pick an app you can actually read code for.** An LLM-powered feature
   you shipped, a side project, an internal copilot. Not a hypothetical. Not
   someone else's SaaS you cannot see inside. If you have no such app, pick
   a small open-source LLM example (e.g., one of the LangGraph or OpenAI
   cookbook examples) and inventory *that*.
2. **Capture one real call payload.** Add a `print` or an observability trace
   and log the entire outgoing payload for one representative call. You
   cannot inventory what you have not seen on the wire.
3. **Walk the twelve slots in order.** For each slot, answer the four
   columns. Resist the urge to fix things as you go; the inventory is
   diagnosis, not treatment.
4. **Write the gap summary last.** It is the only paragraph. Keep it to
   five sentences. Name the slots with the biggest gap and the modules of
   this track that address them.
5. **Share it with a peer.** The inventory is small enough that a
   10-minute review will surface the slots you missed. Peer review is
   part of the exercise, not an afterthought.

## When to refresh the inventory

- Any major feature change — new tool, new retrieval source, new memory tier.
- Any provider change — new model id, new SDK version, caching surface
  change.
- Any incident where the context was the cause. Update the affected rows
  and re-sign the gap paragraph.

Mod-111 (observability and replay) will make the inventory a live artefact
pulled from traces rather than a snapshot. In mod-101 you are drafting it by
hand; that is the point, because doing it by hand is how you *learn to see*
the context surface.

## Summary

- The one-page inventory is this module's capstone deliverable.
- Format: 12 rows (the envelope slots) × 4 columns (content, source, owner,
  gap) + a 5-sentence gap paragraph.
- Pick a real app, capture a real payload, walk the slots in order.
- The inventory becomes the input to mod-102 (assembly), mod-104 (memory),
  mod-106 (caching), mod-108 (evals), and mod-112 (program).
