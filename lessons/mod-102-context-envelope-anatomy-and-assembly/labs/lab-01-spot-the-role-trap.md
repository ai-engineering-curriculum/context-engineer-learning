# lab-01: Spot The Role Trap

**Estimated effort:** 45 minutes

## Objective

Learn the message-role invariants from ch. 01 and the slot-to-role
translations from ch. 02 by deliberately *violating* them one at a
time. For each of four small payloads you will construct, the SDK or
the provider rejects the shape (or silently misbehaves), and you will
name the invariant that was broken and the chapter row it comes from.

This lab is pure dissection practice. It does not deliver a module
artefact and it does not duplicate exercise 01: exercise 01 renders
a *correct* side-by-side walkthrough of the same slot inventory on
four provider surfaces; this lab inverts that and makes the learner
trip the invariants that chapter 01's "pitfalls that cost you a day"
list names.

## Prerequisites

- `01-message-role-conventions-across-providers.md` and
  `02-slot-to-role-translation.md` read end-to-end.
- Mod-101 exercise 04 toolchain working: `python -c "import
  anthropic, openai"` succeeds and the `google-genai` SDK is
  installed. Keys exported for each provider you intend to call
  against; if you only have one provider key, do the SDK
  construction step anyway — the client often rejects the shape
  before the HTTP call.
- A scratch directory `labs/mod-102/` in your sandbox repo.

## Checkpoint at the end

For each of the four broken payloads you will be able to point at
the offending line and name:

- which invariant from ch. 01 or ch. 02 it violates,
- which provider error surface (local SDK, HTTP 400, silent
  misbehaviour) catches it, and
- the one-line fix.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-102
touch labs/mod-102/lab-01-role-traps.py
```

### 2. Author the four broken payloads

Type (do not paste) the following into `lab-01-role-traps.py`. Each
`trap_*` function constructs a *deliberately wrong* payload and
attempts the call. Wrap each call in a `try / except Exception as e:
print(f"TRAP N: {type(e).__name__}: {e}")` so you can see which
invariant each provider enforces at which layer.

```python
"""Lab 01 — spot the role trap.

Each trap constructs a payload that violates one specific invariant
from ch. 01 / ch. 02. Running it should produce an error (or, worse,
a silent weird answer). After running, go back and read the comment
above each trap to confirm which invariant tripped.
"""

import os
import anthropic
from openai import OpenAI

# Provider clients. Each only runs if the corresponding key exists.
anthro = anthropic.Anthropic() if os.getenv("ANTHROPIC_API_KEY") else None
openai = OpenAI() if os.getenv("OPENAI_API_KEY") else None

ANTHROPIC_MODEL = "claude-sonnet-4-5"  # swap to one your account has
OPENAI_MODEL = "gpt-4o"                # swap as needed


# -------------------------------------------------------------------
# TRAP 1 — Anthropic: role: "system" inside messages
# Invariant: ch. 01 Anthropic key invariants + ch. 02 slot 1
# ("common misplacements"). Anthropic's system slot is the top-level
# `system` parameter; `role: "system"` inside `messages` is not a
# documented shape.
# -------------------------------------------------------------------
def trap_1_system_in_messages():
    if not anthro:
        print("TRAP 1: skipped (no ANTHROPIC_API_KEY)")
        return
    try:
        anthro.messages.create(
            model=ANTHROPIC_MODEL,
            max_tokens=64,
            messages=[
                {"role": "system", "content": "You are helpful."},  # WRONG
                {"role": "user", "content": "Say hi."},
            ],
        )
    except Exception as e:
        print(f"TRAP 1: {type(e).__name__}: {e}")


# -------------------------------------------------------------------
# TRAP 2 — Anthropic: missing tool_use_id / tool_result pairing
# Invariant: ch. 01 "A tool_use block ... must be immediately
# followed by a matching tool_result ... before the model's next
# turn." Ch. 02 slot 5 "common misplacements" calls out dropping
# the tool_use_id.
# -------------------------------------------------------------------
def trap_2_broken_tool_pairing():
    if not anthro:
        print("TRAP 2: skipped (no ANTHROPIC_API_KEY)")
        return
    try:
        anthro.messages.create(
            model=ANTHROPIC_MODEL,
            max_tokens=64,
            tools=[{
                "name": "echo",
                "description": "Echo back the input.",
                "input_schema": {
                    "type": "object",
                    "properties": {"text": {"type": "string"}},
                    "required": ["text"],
                },
            }],
            messages=[
                {"role": "user", "content": "echo hello"},
                {"role": "assistant", "content": [
                    {"type": "tool_use", "id": "toolu_01",
                     "name": "echo", "input": {"text": "hello"}},
                ]},
                # WRONG: tool_result has no tool_use_id matching toolu_01.
                {"role": "user", "content": [
                    {"type": "tool_result", "content": "hello"},
                ]},
            ],
        )
    except Exception as e:
        print(f"TRAP 2: {type(e).__name__}: {e}")


# -------------------------------------------------------------------
# TRAP 3 — OpenAI Chat Completions: tool message before its
# matching assistant tool_calls
# Invariant: ch. 01 "Every tool message must be preceded (in the
# same messages list) by an assistant message whose tool_calls
# contains the matching id."
# -------------------------------------------------------------------
def trap_3_tool_before_call():
    if not openai:
        print("TRAP 3: skipped (no OPENAI_API_KEY)")
        return
    try:
        openai.chat.completions.create(
            model=OPENAI_MODEL,
            messages=[
                {"role": "developer", "content": "You are helpful."},
                {"role": "user", "content": "echo hello"},
                # WRONG: tool result with no preceding assistant tool_calls.
                {"role": "tool", "tool_call_id": "call_1",
                 "content": "hello"},
            ],
        )
    except Exception as e:
        print(f"TRAP 3: {type(e).__name__}: {e}")


# -------------------------------------------------------------------
# TRAP 4 — OpenAI Chat Completions: tools redeclared inside the
# system prompt as prose
# Invariant: ch. 02 slot 4 "common misplacements" — "Rewriting tool
# descriptions inside the system prompt. The model reads the tools
# list; duplicating descriptions in the system prompt wastes tokens,
# invites drift between the two copies, and breaks tool-use pairing."
# This one will NOT 400. It will accept the payload and silently
# behave worse. That is the point.
# -------------------------------------------------------------------
def trap_4_tools_in_system():
    if not openai:
        print("TRAP 4: skipped (no OPENAI_API_KEY)")
        return
    resp = openai.chat.completions.create(
        model=OPENAI_MODEL,
        messages=[
            {"role": "developer", "content": (
                "You are helpful. You have one tool:\n"
                "echo(text: string) — echoes the input text back.\n"
                "Call it by writing echo(\"...\") on a line by itself."
            )},
            {"role": "user", "content": "echo hello"},
        ],
        # No tools=[] passed — the tool only exists as prose above.
    )
    print("TRAP 4: HTTP 200, assistant said:",
          repr(resp.choices[0].message.content))
    print("  ^ note the model likely wrote `echo(\"hello\")` as text, "
          "not a tool_call. The tools=[] path is where tool definitions "
          "belong (ch. 02 slot 4).")


if __name__ == "__main__":
    trap_1_system_in_messages()
    trap_2_broken_tool_pairing()
    trap_3_tool_before_call()
    trap_4_tools_in_system()
```

### 3. Run it

```bash
python labs/mod-102/lab-01-role-traps.py
```

### 4. Expected output

You will see output along these lines (the exact error messages
depend on SDK versions):

```
TRAP 1: BadRequestError: ... messages.0.role: Input should be 'user' or 'assistant' ...
TRAP 2: BadRequestError: ... tool_use_id ... missing ...
TRAP 3: BadRequestError: ... tool_call_id 'call_1' was not found in any preceding assistant message ...
TRAP 4: HTTP 200, assistant said: 'echo("hello")'
```

The exact wording is not what matters. What matters:

- **Traps 1, 2, 3 are rejected** — the provider enforces the
  invariant and gives you an actionable error. These are the
  "cheap" invariants: you cannot ship the wrong payload.
- **Trap 4 is accepted** — OpenAI will not 400 on a payload that
  "describes" tools in prose. The model may still produce
  something that *looks* like a call, but the response has no
  `tool_calls` field, so your downstream parser will never
  dispatch it. This is the "silent misbehaviour" bucket of
  pitfall, and the reason ch. 02 slot 4 is explicit about tools
  living in the `tools=[]` list.

If any trap behaves differently in your run, note it against the
invariant it was meant to test; SDK versions evolve.

### 5. Name the invariant for each trap

In a scratch doc (or a trailing comment block in the file), write
four lines — one per trap — of the form:

> TRAP N: violated `<invariant>` from ch. `<nn>` (`<slot or
> section>`); surfaced as `<SDK / HTTP / silent>`.

Example for TRAP 1:

> TRAP 1: violated "the Anthropic system slot is the top-level
> `system` parameter, not a `messages` entry" from ch. 01 (Anthropic
> Messages, key invariants); surfaced as HTTP 400.

Do all four before moving on.

### 6. Write the fix

For each trap, replace the `# WRONG` block with the correct
payload and re-run. Expected outcomes after fixing:

- Trap 1: move the system text to `system=...` at the top level.
  Call succeeds.
- Trap 2: make the `tool_result` block carry `tool_use_id:
  "toolu_01"`. Call succeeds.
- Trap 3: either remove the stray `tool` message, or precede it
  with an `assistant` message whose `tool_calls[0].id == "call_1"`.
  Call succeeds.
- Trap 4: declare `tools=[{"type": "function", "function": ...}]`
  and drop the prose. Model now returns a proper `tool_calls` list
  in the assistant message, which your downstream code can
  dispatch.

You do not need to commit the fixed version; the broken version is
the teaching artefact. Record "fix applied" in your scratch doc.

### 7. Checkpoint

Before closing the lab, answer these three questions (two sentences
each) in your scratch doc:

1. Which of the four traps was caught *earliest* in your stack —
   the SDK client, the HTTP provider, or not caught at all? Which
   trap surprised you most?
2. Of the three slot-4 misplacements in ch. 02 ("rewriting tool
   descriptions in the system prompt", "shipping large tool
   catalogs without `tool_choice`", etc.), which most closely
   matches TRAP 4?
3. If you were reviewing a teammate's PR that reintroduced one of
   the four traps, which one would you find hardest to catch in
   code review, and what's the signal you would look for?

Keep the broken script committed in `labs/mod-102/`; the DSPy
variant and structured-output work in later exercises reference the
same invariants.

## Expected final state

- `labs/mod-102/lab-01-role-traps.py` exists in your sandbox repo
  and runs: three traps raise, one trap returns HTTP 200 with
  silent misbehaviour.
- Your scratch doc has one line per trap naming the violated
  invariant and the chapter row it comes from.
- Your scratch doc has the three-answer checkpoint from step 7.
