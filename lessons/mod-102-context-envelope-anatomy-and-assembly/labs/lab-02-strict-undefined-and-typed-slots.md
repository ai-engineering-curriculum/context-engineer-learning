# lab-02: Strict Undefined And Typed Slots

**Estimated effort:** 45 minutes

## Objective

Internalise ch. 03's three Jinja hygiene rules — `StrictUndefined`,
one template per slot, no I/O in templates — by watching two
failure modes fire from different layers of a tiny renderer. You
will build a single-file Jinja + Pydantic renderer (not the full
exercise-02 package), feed it three fixtures (one valid, one with a
missing template variable, one with a Pydantic bound violated), and
observe which error fires at which layer.

This lab is deliberately narrower than exercise 02: exercise 02
ships the whole `envelope` package (per-slot models, per-slot
templates, provider adapters, snapshot tests, invariant tests) and
emits payloads for at least two provider surfaces. This lab is a
45-minute drill on *just* the Jinja + Pydantic boundary, so that
when you build exercise 02 the hygiene rules are reflexes rather
than instructions you keep re-reading.

## Prerequisites

- `03-jinja-pydantic-assembler.md` read end-to-end.
- `pip install jinja2 pydantic` in your sandbox virtualenv (both
  are already pulled in by mod-101 exercise 04).
- A scratch directory `labs/mod-102/` in your sandbox repo (reuse
  the one from lab-01 if you did it).

## Checkpoint at the end

For each of the three fixtures you will be able to:

- predict the error before you run it (correct layer and the
  specific invariant), and
- name which of the three Jinja hygiene rules from ch. 03 it maps
  back to.

## Steps

### 1. Create the lab layout

From your sandbox root:

```bash
mkdir -p labs/mod-102/lab-02/templates
cd labs/mod-102/lab-02
touch render.py templates/system_persona.md.j2
```

You should now have:

```
labs/mod-102/lab-02/
  render.py
  templates/
    system_persona.md.j2
```

### 2. Author `templates/system_persona.md.j2`

Type the template below into `templates/system_persona.md.j2`.

```jinja
{{ persona }}

<policy source="{{ policy_provenance.source }}" id="{{ policy_provenance.source_id }}" version="{{ policy_provenance.version }}">
{{ policy }}
</policy>
```

Three things to notice before you touch `render.py`:

- The template reads *three* variables: `persona`, `policy`, and
  `policy_provenance`. With `StrictUndefined`, every one of them
  must be passed, or the render raises.
- The template reads nested attributes on `policy_provenance`. If
  you pass a plain string instead of a provenance object, Jinja
  tries to read `.source` on a string and that fails loudly too.
- The template performs no I/O — no file reads, no function calls,
  no retrieval. Everything it renders is inside the context it was
  handed. That is ch. 03's hygiene rule #3.

### 3. Author `render.py`

Type the renderer below into `render.py`.

```python
"""Lab 02 — tiny Jinja + Pydantic renderer.

Three fixtures are defined below. Each exercises a specific failure
mode and surfaces an error from a specific layer.
"""

from datetime import datetime, timezone
from typing import Annotated

from jinja2 import Environment, FileSystemLoader, StrictUndefined
from pydantic import BaseModel, StringConstraints

env = Environment(
    loader=FileSystemLoader("templates"),
    undefined=StrictUndefined,
    keep_trailing_newline=True,
    autoescape=False,
)


class Provenance(BaseModel):
    source: str
    source_id: str
    captured_at: datetime
    version: str | None = None


class SystemPersona(BaseModel):
    persona: Annotated[str, StringConstraints(max_length=4_000)]
    policy: Annotated[str, StringConstraints(max_length=200)]  # small for the lab
    policy_provenance: Provenance


def render(ctx: SystemPersona) -> str:
    return env.get_template("system_persona.md.j2").render(
        persona=ctx.persona,
        policy=ctx.policy,
        policy_provenance=ctx.policy_provenance,
    )


# -------------------------------------------------------------------
# FIXTURE 1 — the happy path.
# All fields present, all bounds respected.
# -------------------------------------------------------------------
FIXTURE_1 = {
    "persona": "You are the scheduling assistant for Acme Corp.",
    "policy": (
        "- Meetings last 30 minutes unless the user asks for 60.\n"
        "- No meetings before 09:00 or after 17:00."
    ),
    "policy_provenance": {
        "source": "policy-repo",
        "source_id": "acme/booking-policy",
        "captured_at": datetime(2026, 12, 1, tzinfo=timezone.utc),
        "version": "v3.2.1",
    },
}


# -------------------------------------------------------------------
# FIXTURE 2 — policy_provenance missing.
# Pydantic rejects this at model_validate time, before Jinja sees it.
# This is the "typed-context layer catches it" case.
# -------------------------------------------------------------------
FIXTURE_2 = {
    "persona": "You are the scheduling assistant for Acme Corp.",
    "policy": "- Meetings last 30 minutes.",
    # policy_provenance intentionally omitted.
}


# -------------------------------------------------------------------
# FIXTURE 3 — policy too long.
# Pydantic rejects this at model_validate time via StringConstraints.
# (The lab's max_length is 200; the string below is ~400 chars.)
# -------------------------------------------------------------------
FIXTURE_3 = {
    "persona": "You are the scheduling assistant for Acme Corp.",
    "policy": "- A long policy paragraph. " * 20,
    "policy_provenance": {
        "source": "policy-repo",
        "source_id": "acme/booking-policy",
        "captured_at": datetime(2026, 12, 1, tzinfo=timezone.utc),
        "version": "v3.2.1",
    },
}


def run(label: str, fixture: dict) -> None:
    print(f"=== {label} ===")
    try:
        ctx = SystemPersona.model_validate(fixture)
    except Exception as e:
        print(f"  Pydantic layer: {type(e).__name__}")
        # Shorten to the first line of the error for readability.
        print(f"    {str(e).splitlines()[0]}")
        return
    try:
        out = render(ctx)
    except Exception as e:
        print(f"  Jinja layer: {type(e).__name__}: {e}")
        return
    print("  rendered ok, first 80 chars:")
    print(f"    {out[:80]!r}")


if __name__ == "__main__":
    run("FIXTURE 1 (happy path)", FIXTURE_1)
    run("FIXTURE 2 (missing policy_provenance)", FIXTURE_2)
    run("FIXTURE 3 (policy too long)", FIXTURE_3)
```

### 4. Predict before you run

Before you run the script, write your predictions in a scratch
doc: for each fixture, which layer catches the error (Pydantic,
Jinja, or "renders ok")? Which specific invariant trips it?

### 5. Run it

```bash
cd labs/mod-102/lab-02
python render.py
```

### 6. Expected output

You should see roughly:

```
=== FIXTURE 1 (happy path) ===
  rendered ok, first 80 chars:
    'You are the scheduling assistant for Acme Corp.\n\n<policy source="policy-repo"'
=== FIXTURE 2 (missing policy_provenance) ===
  Pydantic layer: ValidationError
    1 validation error for SystemPersona
=== FIXTURE 3 (policy too long) ===
  Pydantic layer: ValidationError
    1 validation error for SystemPersona
```

Compare against your predictions in step 4. The key observation:
**both failure modes fire at the Pydantic layer, before Jinja ever
runs**. That is the design — the typed context object is the
boundary at which "data invariants" are enforced, so your template
never has to handle a half-constructed context.

### 7. Trigger the Jinja-layer failure explicitly

To see what the `StrictUndefined` path *actually* looks like, bypass
Pydantic for one experiment. At the bottom of `render.py`, add:

```python
    print("\n=== FIXTURE 4 (bypass Pydantic, missing template var) ===")
    try:
        # Render directly, skipping SystemPersona.
        env.get_template("system_persona.md.j2").render(
            persona="You are helpful.",
            policy="- Be brief.",
            # policy_provenance intentionally omitted.
        )
    except Exception as e:
        print(f"  Jinja layer: {type(e).__name__}: {e}")
```

Re-run. You should now see something like:

```
=== FIXTURE 4 (bypass Pydantic, missing template var) ===
  Jinja layer: UndefinedError: 'policy_provenance' is undefined
```

That is the `StrictUndefined` behaviour. Without it, Jinja would
have rendered `<policy source="" id="" version="">` with blank
attributes — and your downstream observability would show a
provenance-less policy with no error. The hygiene rule turns a
silent bug into a loud exception.

If you want to see the *silent* version for contrast, temporarily
re-instantiate the environment with
`undefined=jinja2.Undefined` (the default) and re-run FIXTURE 4.
Note the rendered output and the empty `source=""` attributes. This
is the shape of the bug `StrictUndefined` eliminates. Put it back
to `StrictUndefined` before moving on.

### 8. Checkpoint

In your scratch doc, write three lines:

1. Which of the three Jinja hygiene rules from ch. 03 does
   `StrictUndefined` map to, and which failure mode does it catch?
2. Which of ch. 03's per-slot invariants (max tokens, required
   fields, provenance) each of FIXTURE 2 and FIXTURE 3 exercises?
3. If the `policy_provenance.version` field was required by the
   system but absent on a particular tenant's input, which of the
   two patterns from ch. 03 step 4 would you reach for first — a
   `@model_validator` on `SystemPersona`, or a post-render check on
   the assembler? Why?

## Expected final state

- `labs/mod-102/lab-02/render.py` and
  `labs/mod-102/lab-02/templates/system_persona.md.j2` committed in
  your sandbox repo.
- Running `python render.py` prints four fixtures: fixture 1
  renders, fixtures 2 and 3 fail at the Pydantic layer, fixture 4
  fails at the Jinja layer.
- Your scratch doc has the predictions from step 4 and the
  three-answer checkpoint from step 8.
