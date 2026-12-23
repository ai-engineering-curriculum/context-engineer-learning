# lab-01: Dissect A Multi-Slot Anthropic Messages Call

**Estimated effort:** 60 minutes

## Objective

Make the twelve envelope slots from ch. 01 visible in a single, real
Anthropic Messages call. By the end of the lab you will have built a
Python script that assembles a Messages payload with several slots
filled, labelled every byte of the request with the slot number it
belongs to, run it against Claude, and labelled the response
components with the slot(s) they produce.

This lab is pure dissection practice — it does not deliver a module
artefact, and it does not duplicate the module's exercises:
`exercise-01` annotates Anthropic's engineering *essay*; this lab
annotates working *code*. `exercise-04` stands up the smoke-test suite;
this lab reuses that environment to stare at one more elaborate call.

## Prerequisites

- `01-what-is-context-engineering.md` read — you must be able to list
  the twelve slots and what each contains.
- `exercise-04` complete: the `context-engineer-sandbox` repo exists,
  `pip install -e .` resolves cleanly, and
  `smoke/01_anthropic_hello.py` runs successfully. If that script does
  not run, finish exercise 04 before starting this lab.
- `ANTHROPIC_API_KEY` exported in your shell.

## Checkpoint at the end

You should be able to point at a specific line (or substring) of your
script and say "this is slot `N`" for at least slots 1, 2, 4, 8, and
10, and point at a specific substring of the response and name the
slot it belongs to on the *next* turn.

## Steps

### 1. Create the lab directory in your sandbox

From the root of your `context-engineer-sandbox` repo (the one you
built in exercise 04):

```bash
mkdir -p labs/mod-101
touch labs/mod-101/lab-01-slot-tour.py
```

The `labs/` subdirectory sits alongside `smoke/` and `notes/` and is
meant for module-lab scratch code.

### 2. Author the payload in `lab-01-slot-tour.py`

Open the new file and type (do not paste; the dissection is the point)
the script below. Every slot you fill is marked with a `# slot N`
comment. Pin a Claude model id your account has access to.

```python
"""Lab 01 — dissect a multi-slot Anthropic Messages call."""

import json
import anthropic

client = anthropic.Anthropic()  # slot 10 — reads ANTHROPIC_API_KEY

MODEL = "claude-sonnet-4-5"  # slot 10 — model id; swap to one you have access to
MAX_TOKENS = 256             # slot 10 — decoding budget

# slot 1 — system prompt, split into two blocks so the stable policy
# prose is a separate cache segment from the volatile persona.
SYSTEM = [
    {
        "type": "text",
        "text": (
            "You are the scheduling assistant for Acme Corp. "
            "Follow the booking policy in <policy> exactly. "
            "If the user asks for something the policy forbids, decline politely."
        ),
        "cache_control": {"type": "ephemeral"},  # slot 10 — cache marker on the persona
    },
    {
        "type": "text",
        "text": (
            "<policy>\n"
            "- Meetings last 30 minutes unless the user asks for 60.\n"
            "- No meetings before 09:00 or after 17:00 local time.\n"
            "- Fridays after 15:00 are reserved for internal focus time; do not book.\n"
            "- Always confirm the requested day before proposing a slot.\n"
            "</policy>\n"
            "\n"
            "<examples>\n"           # slot 8 — few-shot exemplars live inside the system text
            "User: Can we meet Tuesday?\n"
            "Assistant: Which Tuesday did you have in mind, and roughly what time?\n"
            "---\n"
            "User: Book me Friday 16:30.\n"
            "Assistant: Friday after 15:00 is reserved for focus time per policy;\n"
            "I can offer Friday morning or Monday afternoon.\n"
            "</examples>"
        ),
        "cache_control": {"type": "ephemeral"},  # slot 10 — cache marker on the long stable block
    },
]

# slot 4 — tool definitions. JSON Schema per tool.
TOOLS = [
    {
        "name": "find_slots",
        "description": "Return the open calendar slots for a given ISO date.",
        "input_schema": {
            "type": "object",
            "properties": {
                "date": {"type": "string", "description": "ISO date, e.g. 2026-12-30"},
                "duration_minutes": {"type": "integer", "enum": [30, 60]},
            },
            "required": ["date"],
        },
    },
    {
        "name": "book_slot",
        "description": "Book a specific slot. Only call after the user confirms.",
        "input_schema": {
            "type": "object",
            "properties": {
                "date": {"type": "string"},
                "start_time": {"type": "string", "description": "HH:MM in 24h local time"},
                "duration_minutes": {"type": "integer", "enum": [30, 60]},
            },
            "required": ["date", "start_time", "duration_minutes"],
        },
    },
]

# slot 2 — the user message (current task).
# slot 3 — prior turns would also appear here on a later turn; on turn 1 the
# list has one entry and slot 3 is empty.
MESSAGES = [
    {"role": "user", "content": "Can we meet next Tuesday?"},
]

response = client.messages.create(
    model=MODEL,
    max_tokens=MAX_TOKENS,
    system=SYSTEM,
    tools=TOOLS,
    messages=MESSAGES,
)

print("=== raw response ===")
print(json.dumps(response.model_dump(), indent=2, default=str))

print("\n=== slot summary ===")
print(f"slot 1 (system)      : 2 text blocks, both cache-marked")
print(f"slot 2 (user)        : 1 message")
print(f"slot 3 (prior turns) : 0 on this call")
print(f"slot 4 (tool defs)   : {len(TOOLS)} tools")
print(f"slot 5 (tool results): produced on next turn if model emits a tool_use")
print(f"slot 6 (retrieval)   : none on this call")
print(f"slot 7 (memory)      : none on this call")
print(f"slot 8 (few-shots)   : 2 exemplars embedded in the system block")
print(f"slot 9 (schema)      : none (free-text reply)")
print(f"slot 10 (metadata)   : model={MODEL}, max_tokens={MAX_TOKENS}, cache_control on 2 blocks")
print(f"slot 11 (formatting) : <policy> and <examples> tags; '---' between examples")
print(f"slot 12 (compression): none on turn 1")

print("\n=== response components ===")
for block in response.content:
    kind = getattr(block, "type", "?")
    print(f"- content block type={kind!r}  ->  on the next turn this is slot {'5 (tool_result)' if kind == 'tool_use' else '3 (prior turn)'}")
```

### 3. Run the script

```bash
python labs/mod-101/lab-01-slot-tour.py
```

Expected output: a large JSON block (the raw response), a "slot
summary" table, and a "response components" table. The exact wording
of Claude's reply will vary; the dissection is what matters.

If the call errors on the model name, swap `MODEL` to any Claude
model id your account has access to — the dissection is id-agnostic.

### 4. Confirm you can name each slot without looking at the code

Close the file. Open a notebook or a scratch doc and, in your own
words, write one line per slot answering: *what is in this slot on this
call, and what would appear in it on the next turn?* If you cannot
answer for a slot, re-read that row of the table in
`01-what-is-context-engineering.md` and try again.

Then re-open the script and check your notes against the `# slot N`
comments.

### 5. Deliberately break one slot and note what happens

Pick one of the following edits and re-run the script. Observe the
difference in the raw response and note it in two sentences in your
scratch doc.

- Remove the `<policy>` tags around the policy prose (slot 11 —
  formatting). Does the model still reliably respect the Friday rule
  in the example?
- Move the `cache_control` marker off the long policy block and onto
  the short persona block only (slot 10 — cache layout). You will
  not see a behavioural difference on one call, but describe what the
  cost difference would be on turn 10 of a conversation.
- Shorten the user's message to just `"meet"` (slot 2). Does the
  assistant now follow the example and ask for clarification?

You are not fixing anything here; you are watching the envelope
change the output. This is the reflex mod-102 and mod-108 will build
into evals.

### 6. Short checkpoint note

Before closing the lab, add a short note at the bottom of the script
file (as a trailing docstring or comment block), five lines maximum,
answering:

1. Which slot was easiest to recognise in the response, and why?
2. Which slot did you forget to account for when you first wrote your
   own slot summary in step 4?
3. Which slot's formatting (slot 11) do you suspect would most
   quickly break if you edited it carelessly?

Keep the script committed in your sandbox repo; you will re-open it
during mod-102 when the same payload gets rebuilt through a typed
assembler.

## Expected final state

- `labs/mod-101/lab-01-slot-tour.py` exists in your sandbox repo and
  runs without errors.
- The `=== slot summary ===` block names all twelve slots, with the
  correct "present / absent" state on this call.
- Your scratch doc has the short reflection from step 6.
