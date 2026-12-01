# exercise-03: Tool Result Formatting and Error Recovery

**Estimated effort:** 2 hours

## Objective

Ship a `format_result(...)` function for every tool from exercise 01
against the chapter-04 contract: projected field set, length budget,
truncation discipline, structured error shape (class + message +
recovery hint), `retry_safe` for side-effecting tools. Commit a
per-tool test suite exercising the happy path and at least three
error classes per side-effecting tool.

The deliverable is not "a perfect result formatter for every
conceivable error." It is "every tool has one function that owns
its return shape, every error has a class and a recovery hint, and
the test suite proves all of that stays stable."

## Prerequisites

- Exercise 01 and exercise 02 complete.
- Chapter `04-tool-result-formatting-and-error-recovery.md` read.
- Access to the backends behind your tools — or mocks for them. Since
  this exercise is about the formatter, not the backend, a fake that
  returns both success values and raised exceptions is sufficient.

## What to produce

```
tools/
  result_types.py               # ToolResult, ErrorClass (ch. 04)
  formatters/
    __init__.py
    search_support_tickets.py   # one formatter per tool
    get_ticket.py
    send_followup_email.py      # etc.
  turn_renderer.py              # ToolResult -> provider-specific turn dict
tests/
  test_formatters.py            # per-tool unit tests; happy + error paths
notes/mod-105/
  result-contract.md            # one-page spec of the return shape per tool
```

### `tools/result_types.py` — the shared types

Implement the chapter-04 types as a shared module:

- `ErrorClass = Literal["not_found", "permission_denied",
  "rate_limited", "validation_error", "upstream_unavailable",
  "conflict", "unknown"]`.
- `ToolResult(tool_name, tool_call_id, ok, content, error_class,
  retry_safe, truncated, tokens)` — frozen dataclass.
- `format_result_signature = Callable[[str, str, Any, Exception | None],
  ToolResult]`.

### `tools/formatters/<tool_name>.py` — per-tool formatters

One file per tool from exercise 01 (plus any tools added in exercise
02). Each file exposes a single `format_result(tool_name, tool_call_id,
raw, error) -> ToolResult`.

Each formatter must:

- Project to the minimal field set. Do not stringify the full raw
  response.
- Emit a `truncated` flag and, where relevant, a `next_cursor` in
  the body. Lists ≥ 10 items should truncate with a marker.
- On error, map to a specific `ErrorClass`. The mapping is per-tool
  — a `KeyError` from one tool is `not_found`, but from another it
  might be `validation_error`. Document the mapping in the
  per-tool docstring.
- For side-effecting tools (ones that send an email, create a ticket,
  write a row), carry `retry_safe: bool` explicitly on every error.
- Produce prose for narrative tools, JSON for structured tools, XML
  wrappers for tools whose results will be cited (mod-103 preview).

### `tools/turn_renderer.py` — provider-specific turn render

A `render_tool_turn(provider: str, result: ToolResult) -> dict`
function that produces the provider's native tool-result turn shape
(Anthropic `tool_result` content block, OpenAI `tool` role message,
Gemini `function_response` part). Supporting one provider is enough
for the exercise; the structure supports more.

### `tests/test_formatters.py` — the test suite

Per tool, at minimum:

- **Happy path.** One test that calls the formatter with a non-empty
  backend return; asserts `ok=True`, the projected field set is the
  expected shape, token count is non-zero.
- **Three error classes.** Three separate tests, each passing in a
  different `Exception`, asserting the correct `ErrorClass`, a
  non-empty recovery hint in `content`, and `ok=False`.
- **Truncation (for list-returning tools).** A test that passes a
  long backend return; asserts `truncated=True`, the result length
  is ≤ the budget, the marker mentions the remaining count.
- **Side-effect tool retry-safety.** A test for every side-effecting
  tool that checks `retry_safe` is populated on *every* error path.

For side-effecting tools (one of yours must be side-effecting; if
none are, add `send_followup_email` or the equivalent in exercise 01
so the error craft is real), total test count per tool: at least 5.

### `notes/mod-105/result-contract.md` — the per-tool spec

One section per tool. Each section:

1. **Return shape.** What the content looks like on success. The
   projected field set with example values.
2. **Length budget.** Target / soft cap / hard cap in tokens.
3. **Truncation.** How you cut (head, tail, summarise-and-tail) and
   what marker you append.
4. **Error classes.** The mapping from upstream exception / HTTP
   status / backend code to `ErrorClass`. Per-row recovery hint
   wording.
5. **Retry-safety** (side-effecting tools only). The at-most-once vs.
   at-least-once semantics, and which error classes set `retry_safe =
   true` vs. `false` vs. `None`.

## Steps

1. Write the per-tool spec (`result-contract.md`) **before** writing
   the formatter. The spec is the contract with the backend; the
   code just implements it.
2. Implement `ToolResult` and `ErrorClass` in `result_types.py`.
3. Implement one formatter end-to-end — happy path only — and wire
   it through `turn_renderer.py`. Smoke-test that a successful call
   round-trips to a valid tool-result turn.
4. Add the error paths. Walk the error-class list from the spec; one
   `pytest.raises`-style test per class.
5. Add truncation handling for any list-returning tool. Verify the
   marker and the cursor shape.
6. Add the side-effecting-tool retry-safety tests.
7. Iterate on recovery-hint wording by running a short smoke
   conversation: "call the tool with a bad arg; does the model
   respond sensibly to the error?"

## Acceptance criteria

- `tools/result_types.py` implements `ToolResult` and `ErrorClass`.
  Every error path in every formatter maps to a value from the
  `ErrorClass` literal (no stringly-typed classes).
- Every tool from exercise 01 (and any from exercise 02) has a
  formatter in `tools/formatters/`. Each exposes
  `format_result(tool_name, tool_call_id, raw, error) -> ToolResult`.
- `tests/test_formatters.py` has, per tool, ≥ 1 happy-path test and
  ≥ 3 error-class tests. Side-effecting tools additionally have
  ≥ 1 retry-safety test.
- All tests pass on a clean clone. Running them twice produces
  identical output (`format_result(...)` is deterministic in
  `(raw, error)`).
- `notes/mod-105/result-contract.md` has one section per tool with
  all five required subsections.
- Every error path's `content` includes a *recovery hint* (a
  verb-level instruction for what the model should do next). Spot
  check: grep the test file for `"recovery_hint"` and confirm the
  strings are not empty.
- `truncated=True` always comes with a non-empty marker in
  `content` that names the remaining count or a cursor. (Silent
  truncation is a test failure.)

## Stretch goals

- Hook the formatter into a smoke ReAct loop (preview of exercise 05)
  and observe how the model responds to a well-worded recovery hint
  vs. a bad one. Short side-by-side table in the note.
- Add an "error redaction" lint: assert no formatter content contains
  the string `Traceback (most recent call last)` or any email-shaped
  substring. Mod-109 will want this; a small investment now pays
  back.
- Extend the test harness to run the tool via the MCP client from
  exercise 04 (once it exists) and verify the formatter round-trips
  correctly across the protocol.
- Measure the token distribution across happy-path returns. Flag any
  tool whose p95 return exceeds 500 tokens for review in mod-107.
- Experiment with a prose vs. JSON vs. XML variant for one of the
  tools and measure the model's downstream citation / selection
  behaviour. Three rows added to your exercise-01 ablation table.
