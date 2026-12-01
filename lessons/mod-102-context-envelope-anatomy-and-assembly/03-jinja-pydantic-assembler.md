# The Jinja + Pydantic Assembler

## Motivation

By the end of chapter 02 you can translate any slot to the right provider
field. This chapter gives you the **first production assembler** that writes
those fields consistently, under type-checking, with per-slot invariants
enforced before the envelope leaves your process.

The pattern — Jinja for text layout, Pydantic for typed context variables
and validation — is deliberately boring. It is the pattern most production
Anthropic and OpenAI stacks ship with when they are not using a higher-level
framework, and it is the baseline the rest of the track reads against. When
chapter 04 introduces DSPy, you will compare against this.

## The problem Jinja alone doesn't solve

A naive assembler looks like this:

```python
# DON'T.
prompt = f"""
You are a support assistant for Acme.
Policy: {policy_text}
User's ticket: {ticket_text}
Known runbooks:
{runbook_blob}
"""
```

That works for the first week. Then:

- `runbook_blob` is `None` on 0.1% of calls and the model sees the string
  `"None"`.
- `policy_text` is 190k tokens on one new tenant because the policy is
  10× larger for enterprise plans.
- A teammate adds `{customer_notes}` to the template but forgets to pass it
  to this call-site, so the prompt now contains the literal text
  `{customer_notes}`.
- Nobody knows which `policy_text` version is in flight; there is no version
  tag.

Jinja plus Pydantic solves each of those. Jinja gives you a *declared*
template surface: variables are explicit and missing variables become errors.
Pydantic gives you a *typed* context object: every slot has a declared type,
a declared size bound, a declared provenance tag.

## The pattern

Three layers:

1. **A Pydantic model per slot** (or a single `Envelope` model with typed
   fields per slot). The model carries the content *and* the invariants —
   max tokens, required fields, source provenance, version tag.
2. **A Jinja template per text slot** that consumes a typed context object
   and renders the final string. The template is pure layout; it never
   reaches outside the context object.
3. **A single assembler function** that takes a request (the application's
   input) and returns the provider-specific payload. It is the *only* place
   that knows how slot content becomes provider fields.

The rest of the chapter writes one end-to-end example of this across all
three providers.

## A worked example: support-ticket drafting assistant

The app (continuing the running example from mod-101's chapter 06) drafts
responses to customer-support tickets. On one call:

- Slot 1 (system): a stable persona + a long tenant-specific policy.
- Slot 2 (user): a sanitised version of the customer's ticket.
- Slot 6 (retrieved docs): top-K runbook chunks.
- Slot 8 (few-shots): two canned examples.
- Slot 9 (schema): structured output with `draft`, `confidence`, `citations`.
- Slot 10 (metadata): model id, decoding params, cache markers.

### Step 1 — define typed slot models

```python
# envelope/models.py
from datetime import datetime
from typing import Annotated, Literal
from pydantic import BaseModel, Field, StringConstraints


class Provenance(BaseModel):
    source: str                      # "crm", "runbooks", "memory", "user"
    source_id: str                   # stable id for the doc / ticket / user
    captured_at: datetime
    version: str | None = None       # content hash / prompt version


class SystemPersona(BaseModel):
    """Slot 1 — the stable persona + policy."""
    persona: Annotated[str, StringConstraints(max_length=4_000)]
    policy: Annotated[str, StringConstraints(max_length=40_000)]
    policy_provenance: Provenance    # mandatory


class UserTicket(BaseModel):
    """Slot 2 — the user's current ticket, sanitised."""
    ticket_id: str
    body: Annotated[str, StringConstraints(max_length=20_000)]
    language: Literal["en", "es", "fr", "de", "ja"] = "en"
    sanitiser_version: str           # provenance for the sanitisation step


class RunbookChunk(BaseModel):
    """One retrieved chunk for slot 6."""
    chunk_id: str
    runbook_id: str
    text: Annotated[str, StringConstraints(max_length=2_000)]
    score: float
    provenance: Provenance


class FewShot(BaseModel):
    """One example for slot 8."""
    user: str
    assistant: str
    version: str


class EnvelopeContext(BaseModel):
    """Everything the assembler needs for one call."""
    system: SystemPersona
    user: UserTicket
    retrieved: list[RunbookChunk] = Field(max_length=5)   # per-slot invariant
    examples: list[FewShot]
    model_id: str
    decoding: dict                                        # locked at the assembler
```

What the types buy you:

- **A missing provenance tag on `policy` is a validation error at build
  time**, not a silently missing audit trail at run time.
- **`max_length=40_000` on `policy`** is a per-slot invariant. If a new
  tenant's policy exceeds it, the error is loud and local, not a cryptic
  context-window overflow 400 from the provider.
- **`max_length=5` on `retrieved`** says this app expects at most 5 runbook
  chunks per call. If the retriever regresses and returns 50, validation
  fails here.
- **Every field on every slot is named**. Jinja can no longer silently
  interpolate `None` into a prompt — if `body` is absent from the
  `UserTicket`, Pydantic rejects it.

### Step 2 — define Jinja templates

```jinja
{# envelope/templates/system_persona.md.j2 #}
{{ persona }}

<policy source="{{ policy_provenance.source }}" id="{{ policy_provenance.source_id }}" version="{{ policy_provenance.version }}">
{{ policy }}
</policy>
```

```jinja
{# envelope/templates/user_turn.md.j2 #}
<ticket id="{{ user.ticket_id }}" lang="{{ user.language }}">
{{ user.body }}
</ticket>

{% if retrieved %}
<runbooks>
{% for chunk in retrieved %}
  <chunk id="{{ chunk.chunk_id }}" runbook="{{ chunk.runbook_id }}" score="{{ '%.3f' | format(chunk.score) }}">
{{ chunk.text }}
  </chunk>
{% endfor %}
</runbooks>
{% endif %}
```

Three Jinja hygiene rules for context assembly:

1. **`StrictUndefined`.** Configure the Jinja environment with
   `undefined=StrictUndefined` so a missing variable is a raised exception,
   not an empty string:
   ```python
   from jinja2 import Environment, FileSystemLoader, StrictUndefined
   env = Environment(
       loader=FileSystemLoader("envelope/templates"),
       undefined=StrictUndefined,
       keep_trailing_newline=True,
       autoescape=False,      # we are not emitting HTML
   )
   ```
2. **One template per slot.** Not one big template. Slots cache
   independently; keep them independent in code too.
3. **No I/O in templates.** The template does not fetch, retrieve, or call
   tools. Everything it renders is inside the typed context object it was
   handed.

### Step 3 — the assembler

The assembler is the single function that turns `EnvelopeContext` into a
provider-specific payload. Separate adapters per provider; each is thin.

```python
# envelope/assemble.py
from jinja2 import Environment, FileSystemLoader, StrictUndefined
import anthropic
from openai import OpenAI
from google import genai
from google.genai import types

from .models import EnvelopeContext

env = Environment(
    loader=FileSystemLoader("envelope/templates"),
    undefined=StrictUndefined,
    keep_trailing_newline=True,
    autoescape=False,
)


def _render_system(ctx: EnvelopeContext) -> str:
    return env.get_template("system_persona.md.j2").render(
        persona=ctx.system.persona,
        policy=ctx.system.policy,
        policy_provenance=ctx.system.policy_provenance,
    )


def _render_user(ctx: EnvelopeContext) -> str:
    return env.get_template("user_turn.md.j2").render(
        user=ctx.user,
        retrieved=ctx.retrieved,
    )


def _few_shot_messages(ctx: EnvelopeContext) -> list[dict]:
    """Emit few-shots as prior turns."""
    msgs: list[dict] = []
    for ex in ctx.examples:
        msgs.append({"role": "user", "content": ex.user})
        msgs.append({"role": "assistant", "content": ex.assistant})
    return msgs


def assemble_anthropic(ctx: EnvelopeContext) -> dict:
    return {
        "model": ctx.model_id,
        "max_tokens": ctx.decoding["max_tokens"],
        "temperature": ctx.decoding["temperature"],
        "system": [
            {"type": "text", "text": ctx.system.persona},
            {"type": "text", "text": f"<policy ...>\n{ctx.system.policy}\n</policy>",
             "cache_control": {"type": "ephemeral"}},
        ],
        "messages": [
            *_few_shot_messages(ctx),
            {"role": "user", "content": _render_user(ctx)},
        ],
    }


def assemble_openai(ctx: EnvelopeContext) -> dict:
    """OpenAI Chat Completions shape."""
    return {
        "model": ctx.model_id,
        "temperature": ctx.decoding["temperature"],
        "max_tokens": ctx.decoding["max_tokens"],
        "messages": [
            {"role": "developer", "content": _render_system(ctx)},
            *_few_shot_messages(ctx),
            {"role": "user", "content": _render_user(ctx)},
        ],
        "user": ctx.user.ticket_id,            # end-user attribution
    }


def assemble_gemini(ctx: EnvelopeContext) -> dict:
    """Gemini kwargs."""
    return {
        "model": ctx.model_id,
        "config": types.GenerateContentConfig(
            system_instruction=_render_system(ctx),
            temperature=ctx.decoding["temperature"],
            max_output_tokens=ctx.decoding["max_tokens"],
        ),
        "contents": [
            # few-shots as alternating user / model turns
            *[
                types.Content(role=role, parts=[types.Part.from_text(txt)])
                for ex in ctx.examples
                for role, txt in (("user", ex.user), ("model", ex.assistant))
            ],
            types.Content(role="user", parts=[types.Part.from_text(_render_user(ctx))]),
        ],
    }
```

<!-- needs-research: Anthropic's `document` content-block type (with citations) and OpenAI's `developer` vs `system` role naming are the two surfaces most likely to move between the chapter's publication and a given learner's SDK version. Pin SDK versions in the paired lab. -->

Three things to notice:

- **The slot inventory from mod-101 is visible in the code.** Each provider's
  adapter is a thin mapping over the typed context object; there is no
  hidden logic. A design reviewer can read this file and know what is in
  the envelope.
- **The policy sits in its own system content block on Anthropic**, so it can
  cache independently. The OpenAI adapter renders the full system via Jinja
  because OpenAI's cache is prefix-based; the cache boundary is implicit in
  the message order.
- **End-user attribution is set** on the OpenAI adapter (`user=ticket_id`).
  Anthropic has a parallel `metadata.user_id` — add it in your version if
  you ship Anthropic.

### Step 4 — enforce invariants

Pydantic enforces *data* invariants. You also want *rendered* invariants:
"the final system prompt is under N tokens", "no slot is missing its
provenance tag in the rendered payload", "if `retrieved` is non-empty, the
rendered user string contains the `<runbooks>` opening tag."

Two patterns:

**Pre-render validation** goes in a `model_validator` on the Pydantic model:

```python
# in models.py
from pydantic import model_validator

class SystemPersona(BaseModel):
    persona: Annotated[str, StringConstraints(max_length=4_000)]
    policy: Annotated[str, StringConstraints(max_length=40_000)]
    policy_provenance: Provenance

    @model_validator(mode="after")
    def _policy_has_version(self):
        if self.policy_provenance.version is None:
            raise ValueError("policy_provenance.version is required")
        return self
```

**Post-render validation** goes on the assembler. It is the right place for
token-budget checks, because token count is a property of the rendered
string, not of the typed object:

```python
import anthropic

_client = anthropic.Anthropic()

def _check_tokens(system_text: str, user_text: str, model_id: str,
                  system_budget: int, total_budget: int) -> None:
    sys_tokens = _client.messages.count_tokens(
        model=model_id,
        system=system_text,
        messages=[{"role": "user", "content": "_"}],
    ).input_tokens
    full_tokens = _client.messages.count_tokens(
        model=model_id,
        system=system_text,
        messages=[{"role": "user", "content": user_text}],
    ).input_tokens
    if sys_tokens > system_budget:
        raise AssertionError(
            f"system slot {sys_tokens} > budget {system_budget}")
    if full_tokens > total_budget:
        raise AssertionError(
            f"envelope {full_tokens} > budget {total_budget}")
```

Mod-106 details the token-accounting side. The point for this chapter:
**budgets are declared, checked, and failed loudly at assembly time**, not
discovered at the provider's 400.

### Step 5 — snapshot test the envelope

The single highest-leverage test for an assembler is a **snapshot test** on
one representative input:

```python
# tests/test_envelope_snapshot.py
import json
from pathlib import Path
from envelope.assemble import assemble_anthropic
from envelope.models import EnvelopeContext

SNAPSHOT = Path(__file__).parent / "snapshots" / "support_ticket_v3.json"


def test_support_ticket_v3():
    fixture = json.loads(Path("tests/fixtures/support_ticket_v3.json").read_text())
    ctx = EnvelopeContext.model_validate(fixture)
    payload = assemble_anthropic(ctx)
    actual = json.dumps(payload, indent=2, sort_keys=True, default=str)
    expected = SNAPSHOT.read_text()
    assert actual == expected, (
        "Envelope changed. If intentional, update snapshot.\n"
        f"Diff:\n{_diff(expected, actual)}"
    )
```

Why this test earns its keep: an envelope regression (someone added a
whitespace change inside a cache boundary, moved a field, dropped a
provenance tag) reads as a one-line diff in review. Pure functional
assemblers over typed inputs make this test trivial; stringly-typed
`f`-string codepaths make it impossible.

## Per-slot invariants cheat-sheet

The invariants that go on an assembler, learned from production incidents in
the industry:

| Slot | Invariant to enforce |
|---|---|
| 1. System | Max tokens (model-specific). Required provenance/version on policy. |
| 2. User | Max body length. Sanitiser version recorded. |
| 3. Prior turns | Max count OR max cumulative tokens (compression runs if exceeded — see mod-107). |
| 4. Tool defs | Fixed list for the current feature; drift detected by diff vs. a locked snapshot. |
| 5. Tool results | Max size per result; per-tool failure shape is a non-null error object. |
| 6. Retrieved docs | Max number of chunks, max tokens per chunk, mandatory per-chunk provenance. |
| 7. Memory | Expiry / TTL. Classification (profile / episodic / policy). |
| 8. Few-shots | Version tag pinned to system-prompt version. |
| 9. Schema | Schema version tag; whether `strict` mode is on. |
| 10. Metadata | `model`, `temperature`, `top_p`, `max_tokens`, `user` attribution, cache markers — all declared, not defaulted. |
| 11. Formatting | Delimiter style constant per app; whitespace inside cache boundaries protected. |
| 12. Compression | If compression ran, a compression trace is written alongside the payload. |

Your assembler does not need all twelve on day one. It does need the slots
your app uses today, and it needs *a place* for the rest.

## When Jinja + Pydantic is the wrong tool

- **When you need to optimise the template itself.** Jinja renders exactly
  what you wrote. If the application is going to learn which exemplars to
  pick, which instruction phrasing wins, which response schema works best,
  DSPy (chapter 04) is the right tool.
- **When the "template" is really a workflow.** If what you are rendering
  is "call retrieval, then call a planner, then call the main model,"
  that is not a template; that is an agent. See mod-110.
- **When the slots change shape at runtime.** If which slots exist depends
  on user action (today it is tools A, B; tomorrow the user turned on
  integration C), the Pydantic model wants to be dynamic. Consider a
  typed registry + schema-building pattern, or move to DSPy signatures.

The default — Jinja + Pydantic — is right for the majority of
LLM-feature-at-a-time work. The non-defaults are deliberate escapes.

## Summary

- Pair Jinja templates (text layout) with Pydantic models (typed context) to
  get a disciplined, reviewable assembler.
- One template per slot; one Pydantic model per slot (or one `Envelope` with
  typed slot fields).
- Enforce per-slot invariants at the boundary: declared max-length on
  strings, required provenance on content, max-length on lists, token
  budgets checked post-render.
- Emit a single provider-specific payload per adapter; keep adapters
  pure functions of the typed context.
- Snapshot the rendered envelope on a representative input.
- Chapter 04 shows the DSPy alternative, used when the pipeline needs
  optimisation.
