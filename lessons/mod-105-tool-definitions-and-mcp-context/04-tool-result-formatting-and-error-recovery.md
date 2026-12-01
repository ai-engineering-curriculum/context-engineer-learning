# Tool Result Formatting and Error Recovery

## Motivation

Chapters 02 and 03 covered the input side of slot 5: what the model reads
before deciding to call. This chapter covers the return side: how the
tool's *result* enters the envelope, and how that return shape routes the
model's next step.

Tool results are the most under-engineered surface in the whole tool-use
loop. The usual failure mode is "stringify whatever the backend returns
and hand it back" — 40 KB of JSON for a search that needed its top three
fields, raw stack traces for errors that needed a one-sentence recovery
hint, pagination tokens the model has no instructions to use.

The result is slot-3 (conversation) bytes, on every turn, from every tool
call, that the model will use to decide the next step. Engineering them
is as high-leverage as engineering the definition itself.

## The two engineering surfaces, again

Same seam as chapter 01:

```
┌─── backend (owns the function) ────────────────────────────────────────┐
│  raw return value — DB row, HTTP response body, exception stack trace │
└────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼  (something the app can serialise)
┌─── context-engineer (this track) ──────────────────────────────────────┐
│  the shape, length, and framing of the tool-result turn                │
│  truncation discipline · pagination pattern · error-recovery hints    │
│  the "what to do next" nudge, when needed                              │
└────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
             conversation (slot 3) · the model · the next step
```

The backend shapes the *data*. The context engineer shapes the *bytes
the model reads*. When they disagree — the backend returns 50 fields,
the model needs 5 — the context engineer specifies the shape, and the
backend adds the projection.

## What a tool-result turn looks like, per provider

The envelope wrappers differ; the core payload is a string (or in newer
surfaces, structured content blocks) that the model reads.

**Anthropic** (`tool_result` content block in a user-role message):

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "<the formatted result string here>",
      "is_error": false
    }
  ]
}
```

**OpenAI** (`tool` role message on Chat Completions; `function_call_output`
on the Responses API):

```json
{
  "role": "tool",
  "tool_call_id": "call_abc123",
  "content": "<the formatted result string here>"
}
```

**Gemini** (`function_response` content part):

```json
{
  "role": "user",
  "parts": [{
    "function_response": {
      "name": "get_weather",
      "response": {"content": "<the formatted result string here>"}
    }
  }]
}
```

The `is_error`, OpenAI's absence-of-error-field, and Gemini's
`response.error` are all surfaces the model reads. Chapter 03's `strict`
discussion applies here symmetrically: the error flag is a hint to the
model about what to do, not a guarantee the model will act on it.

## Seven questions to answer for every tool result

These are the design decisions that make or break the return shape.
Answer them once per tool, in the tool's spec.

1. **What is the minimal field set the model needs to decide the next
   step?** Everything else is noise.
2. **Prose, JSON, structured, or XML?** Prose for narrative answers;
   structured for lists and record data; XML when you need the model to
   cite specific fields back by tag.
3. **Length budget.** What is the token cap on a single result? Separate
   soft cap (summarise) from hard cap (truncate).
4. **Truncation discipline.** Where and how to cut? Keep the head, the
   tail, or a summary? Append a `truncated: true` marker?
5. **Pagination.** If the result is a list, is there a `next_cursor`?
   Is the model instructed on how to use it?
6. **Error shape.** What does a failure look like? Includes the error
   class, a human-readable message, and a *recovery hint* for the model.
7. **Idempotency / retry safety.** If the model retries, is the hint
   that retry is safe? That it is not? That it must re-ask the user first?

The rest of this chapter walks each surface.

## Shape by content type

### Prose results

Appropriate when the tool returns a narrative answer — a summary, a
generated explanation, a natural-language weather report.

```
It's 72°F and sunny in San Francisco (zip 94103) as of 2026-12-01
14:00 PST. Humidity 61 %; wind from the west at 8 mph.
```

Craft rules:

- Lead with the most important figure.
- Include units.
- Include a timestamp if the value is time-sensitive.
- Do not include caveats the model does not need (no "data from NOAA via
  openweather.com cached 3 min ago" unless the application actually needs
  to cite it).

### Structured list / record results

Appropriate for search tools, catalogue lookups, and multi-record
returns. JSON is usually the right default; XML is appropriate when the
model is asked to cite fields back.

JSON shape:

```json
{
  "total_matches": 143,
  "returned": 10,
  "truncated": true,
  "next_cursor": "eyJvZmZzZXQiOiAxMH0=",
  "tickets": [
    {"id": "CS-4812", "summary": "Can't log in after password reset",
     "status": "open", "last_updated": "2026-11-29T14:31:00Z"},
    {"id": "CS-4813", "summary": "Charged twice for Plus subscription",
     "status": "in_progress", "last_updated": "2026-11-30T09:12:00Z"}
  ]
}
```

Rules:

- **Projected fields only.** If the user never needs the ticket body,
  don't include it. The `get_ticket(id=...)` tool exists for a reason.
- **Cardinality is explicit.** `total_matches` *and* `returned` *and*
  `truncated` — all three. The model needs to know it is seeing a
  window, not the whole set.
- **Pagination tokens are opaque.** `next_cursor` is a blob the model
  passes back; do not expose offsets.
- **Timestamps are ISO-8601 with timezone.** Models reason about
  relative dates more reliably on ISO-8601 than on free-form strings.

### XML-wrapped results

Appropriate when the model is expected to cite specific fields back —
e.g., mod-103's citation scaffold.

```xml
<ticket id="CS-4812">
  <summary>Can't log in after password reset</summary>
  <status>open</status>
  <last_updated>2026-11-29T14:31:00Z</last_updated>
</ticket>
```

Anthropic docs recommend XML for exactly this case because the model is
trained to respect XML-tag boundaries when answering with citations.
Mod-103 chapter 05 goes into detail.

### Multi-content-block results (Anthropic, Gemini)

Both Anthropic and Gemini accept a tool result that is a list of
content blocks rather than a single string. Mix text and images (OCR
output, chart rendering, screenshot analysis):

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_123",
  "content": [
    {"type": "text", "text": "Found 3 matching rows (truncated):"},
    {"type": "text", "text": "<row>...</row>"},
    {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": "..."}}
  ]
}
```

Use this when the tool genuinely produces multi-modal output. Do not
use it as a formatting hack for ordinary text results.

## Length budget and truncation

Three sizes you have to pick, per tool:

- **Target length.** The typical, happy-path size. ≤ 500 tokens is a
  sane default; search / listing tools may need 1–3 K.
- **Soft cap.** The size at which you start summarising. Usually 2–4 ×
  the target.
- **Hard cap.** The size at which you truncate unconditionally.

Three truncation patterns:

1. **Head-truncate.** Keep the first N tokens, append `… [truncated: K
   more results not shown; call with next_cursor=... to continue]`.
   Appropriate for ordered / ranked results.
2. **Tail-truncate.** Keep the last N tokens. Appropriate for logs where
   recency matters.
3. **Summarise-and-tail.** Compress the middle, keep the head and tail.
   Appropriate for long text documents (chapter 05 of mod-107 goes into
   this at depth as "context compression ladders").

Always mark truncation explicitly. The marker is context the model
reads: `… [truncated: 47 of 143 results shown]` is actionable; silent
truncation is a bug the model cannot see.

A sketch:

```python
def format_search_result(hits: list[Ticket], total: int) -> str:
    MAX = 10
    shown, remaining = hits[:MAX], max(0, total - MAX)
    body = {
        "total_matches": total,
        "returned": len(shown),
        "truncated": remaining > 0,
        "next_cursor": make_cursor(MAX) if remaining > 0 else None,
        "tickets": [project(h) for h in shown],
    }
    return json.dumps(body, indent=2)
```

## Error shape and recovery guidance

The single highest-leverage return surface — more than content shape,
more than truncation — is the error shape. Errors are where loops,
hangs, and hallucinated retries originate.

An engineered error has three parts:

1. **An error class.** Categorical, from a closed set: `not_found`,
   `permission_denied`, `rate_limited`, `validation_error`,
   `upstream_unavailable`, `conflict`, `unknown`.
2. **A human-readable message.** One sentence, specific. "No ticket
   found with id CS-99999" not "Lookup failed."
3. **A recovery hint for the model.** The verb-level action to take
   next. "Ask the user to confirm the ticket id, then retry." / "Do not
   retry; this tool is unavailable for this customer." / "Retry once
   after 5 seconds; the upstream is rate-limited."

A worked shape (strict JSON for OpenAI strict / Anthropic schema):

```json
{
  "ok": false,
  "error": {
    "class": "not_found",
    "message": "No ticket found with id 'CS-99999'. Valid ids are 5–7 alphanumeric characters.",
    "recovery_hint": "Ask the user to confirm the ticket id. Do not call this tool again until the id is confirmed."
  }
}
```

Anti-patterns:

- **Raw stack traces.** The model does not benefit from a Python
  traceback. Strip it, map to a class, and keep the useful line (file +
  line + exception message) only if an engineer will see the trace.
- **Variable error shapes.** `{"error": "..."}` on one failure and
  `{"message": "...", "code": 404}` on another forces the model to
  guess. Fix the shape.
- **Error strings that look like data.** `"No results"` as a prose
  return is read by the model as "the tool succeeded and returned the
  text 'No results'." Use the `ok: false` flag (or `is_error: true` on
  Anthropic) plus a class.
- **No recovery hint.** The hint is the difference between the model
  looping (retry on `not_found`) and the model asking the user.

## Idempotency and retry-safety hints

Side-effecting tools need an extra field: whether a retry is safe.

```json
{
  "ok": false,
  "error": {
    "class": "upstream_unavailable",
    "message": "Email provider returned 503. The message was not sent.",
    "recovery_hint": "Safe to retry once after ~10 seconds. If this fails again, inform the user the email could not be sent and ask whether to try a different method.",
    "retry_safe": true
  }
}
```

Include `retry_safe: true/false` on every side-effecting tool's error
shape. The recovery hint can be prose; the flag is the hard contract
your application code uses to decide whether to even show the retry
hint to the model.

A common mistake: making `send_email` return `ok: true` when the
message *might* have been sent (network error after the provider
accepted the request). This is the classical at-least-once / at-most-
once problem. Pick a semantic and tell the model which one you picked:
`"sent_status": "confirmed" | "likely_sent" | "failed"`. Context
engineering does not fix idempotency bugs in the backend; it exposes
them honestly.

## Follow-up guidance in the result

Three kinds of follow-up hints the result can carry:

1. **"Call this next" pointer.** "To read the full body of a ticket,
   call `get_ticket(id=...)`." Keeps the next step grounded in the
   catalogue.
2. **"Ask the user" prompt.** "Multiple tickets match. Ask the user
   which ticket id they mean."
3. **"Stop and return" cue.** For terminal tools: "The refund has been
   processed. Confirm to the user that the refund of $29.99 has been
   issued."

These are prose — they live in the result content, not in the schema.
Keep them under ~2 sentences and factual; do not editorialise.

## The result-formatter contract

Tie the chapter together with the typed contract. Each tool has a
`format_result(...)` function that implements its slot-5 return shape:

```python
from dataclasses import dataclass
from typing import Any, Literal

ErrorClass = Literal[
    "not_found", "permission_denied", "rate_limited",
    "validation_error", "upstream_unavailable", "conflict", "unknown",
]

@dataclass(frozen=True)
class ToolResult:
    tool_name: str
    tool_call_id: str
    ok: bool
    content: str | list[dict]              # prose | JSON | XML | multi-block
    error_class: ErrorClass | None = None
    retry_safe: bool | None = None
    truncated: bool = False
    tokens: int = 0

def format_result(
    tool_name: str,
    tool_call_id: str,
    raw: Any,
    error: Exception | None,
) -> ToolResult: ...
```

Each tool's `format_result(...)` function is where chapter 04's rules
land. The function is:

- unit-testable in isolation (no network),
- replay-friendly (deterministic from `(raw, error)`),
- and versionable (bump version when the shape changes; mod-106 cares).

Keep the mapping between `raw` and `ToolResult` in one function per
tool. Resist the urge to format in the agent loop — the agent loop then
has no single owner, and every bug affects every tool.

## The full round-trip, on one page

Pulling chapters 01–04 together:

```python
def run_tool_turn(
    agent_state: AgentState,
    model_response_with_tool_call: ModelResponse,
) -> list[dict]:
    """One turn: model called a tool; apply it; return the result turn(s)."""
    turns: list[dict] = []
    for call in model_response_with_tool_call.tool_calls:
        defn = registry.get(call.name)                           # ch. 01
        try:
            raw = defn.callable(**call.args)                     # the backend function
            result = format_result(call.name, call.id, raw, error=None)   # ch. 04
        except Exception as e:
            result = format_result(call.name, call.id, raw=None, error=e)   # ch. 04
        turns.append(render_tool_turn(provider="anthropic", result=result))
    return turns
```

Four things to notice:

- **`format_result(...)` is the only place result shape lives.** Not in
  the agent loop. Not in the backend. One function per tool.
- **Errors go through the same path.** Exception → `error_class` +
  `recovery_hint`. No ad-hoc `except: return "something went wrong"`.
- **The provider-specific render is at the edge.**
  `render_tool_turn(provider=..., result=...)` is how the three provider
  shapes get produced; the rest of the code is provider-agnostic.
- **Replay-friendly.** Given the same `raw` and `error`, the same turn
  bytes come out. Mod-111 depends on this.

## Pitfalls specific to result formatting

- **Returning the full backend response.** Default to the smallest
  projection that answers the next step. Explicit field projection beats
  trusting the model to ignore noise.
- **Silent truncation.** If the result is cut, say so — `truncated: true`
  plus a cursor. The model cannot compensate for information it does not
  know is missing.
- **Inconsistent error shapes across tools.** `{"error": "..."}` on one
  tool and `{"ok": false, "error": {...}}` on another destabilises the
  model's recovery behaviour. Lock the error shape in a shared type
  (above) and conform.
- **No recovery hint on errors.** Hints are where you prevent loops and
  hallucinated retries. Every error carries one.
- **Formatting in the agent loop.** One tool's formatting becomes
  every tool's formatting; bugs spread. One `format_result(...)` per
  tool.
- **Not stamping tokens.** `ToolResult.tokens` feeds mod-106 cost
  accounting and mod-107 compression decisions. Count once.
- **Letting prose errors look like data.** Use the flag
  (`is_error` / `ok: false`) *in addition to* prose. The flag is
  what the model's post-training leans on.

## Where this hands off

- **Mod-106.** The result turn is slot-3 content; mod-106 covers cache
  layout and whether reused result bytes can be cached across turns.
- **Mod-107.** When result bytes exceed the soft cap, mod-107 picks up
  the summarisation ladder. Chapter 04 marks `truncated: true`; mod-107
  decides what to replace the truncated tail with.
- **Mod-108.** "Call-success given tool returned X" is an eval metric.
  Mod-108 instruments the full tool-call-success surface; chapter 04
  gives it the labels (error class, retry-safe flag).
- **Mod-109.** Error shapes that leak PII (user emails in traceback
  messages, auth tokens in `unknown` errors) are a governance surface.
  Mod-109 covers the redaction policy.
- **Mod-111.** Replay over the tool-result turn depends on
  `format_result(...)` being deterministic. The `ToolResult.version` and
  `tokens` fields are mod-111's input.

## Summary

- Tool results are slot-3 bytes the model reads to route the next step.
  Engineering them is as high-leverage as engineering the definition.
- Seven questions: minimal field set, shape (prose / JSON / XML /
  structured), length budget, truncation pattern, pagination, error
  shape, idempotency / retry-safety.
- Errors have three parts: class, message, recovery hint. Side-effecting
  tools add `retry_safe`. Every error carries a hint.
- `format_result(...)` is the only place result shape lives — one
  function per tool, unit-tested, replay-friendly, versioned.
- Pitfalls: unprojected responses, silent truncation, inconsistent
  error shapes, missing recovery hints, formatting in the agent loop,
  missing token counts.

Chapter 05 picks up the Model Context Protocol — the open standard for
exposing tools, resources, and prompts across process boundaries — and
stands up a minimal MCP server + client that satisfies the chapter-01
`ToolRegistry` protocol.
