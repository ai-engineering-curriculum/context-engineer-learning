# lab-01: Render One Tool Definition Across Three Provider Shapes

**Estimated effort:** 40 minutes

## Objective

Internalise the chapter-01 "author once, render per provider"
discipline by taking one hand-authored `ToolDefinition` and
rendering it to Anthropic `tool_use`, OpenAI function-calling,
and Gemini `function_declarations` by hand — no SDK calls, no
model. By the end you will be able to point at a
`ToolDefinition` field and say which wrapper key each provider
uses, which three keys are *common* across providers, and
where the schema subsets diverge, without re-reading the
chapter. You will also exit with a ~40-line `renderer.py`
helper you can lift into exercise 01.

This lab is deliberately narrower than exercise 01. Exercise
01 authors three or more tools, picks one provider, and stands
up the full behavioural-delta harness against a live model.
This lab skips the harness and the model entirely and drills
only the provider-wrapper diff — the single piece exercise 01
is most likely to get subtly wrong (hard-coding Anthropic
shape in the authoring layer, mis-nesting `function` /
`function_declarations`, forgetting `additionalProperties:
false` under OpenAI strict mode).

## Prerequisites

- `01-tool-definitions-as-a-context-slot.md` read end-to-end,
  especially the "The three provider shapes, and what is
  common" section and the `ToolDefinition` /
  `ArgumentSpec` / `ToolSlot` / `ToolRegistry` interface.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-105/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- name the two keys that differ between Anthropic's
  `input_schema` and OpenAI's `parameters` (and the extra
  OpenAI wrapper at `{"type": "function", "function": {...}}`);
- point at `description`, argument `description`, and the JSON
  Schema core as the three surfaces that are *shared* across
  providers — and why the chapter calls these "the bytes the
  model literally reads";
- state why the authoring layer (`ToolDefinition`) stays
  provider-agnostic and the render step produces the wrapper,
  not the other way around; and
- lift the `renderer.py` helper into exercise 01 without
  rewriting it.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-105
touch labs/mod-105/lab-01-three-shape-render.py
```

### 2. Author one `ToolDefinition` by hand

Type (do not paste) the definition below into
`labs/mod-105/lab-01-three-shape-render.py`. The tool is the
chapter-01 canonical `get_weather` example, tweaked so each
field exercises one of the chapter-02 craft rules (verb +
scoped noun in the name, four-job description, enum on a
closed set, per-argument description with an example value
and a "Do NOT" line).

```python
"""Lab 01 — render one tool definition across three provider shapes.

Author a chapter-01 ToolDefinition once; render it to Anthropic
tool_use, OpenAI function, and Gemini function_declarations.
Print each wrapper side by side. No SDK, no model.
"""

from dataclasses import dataclass, field
from typing import Any, Callable, Literal
import json


# -- Chapter 01 types, minimal subset -------------------------------

ToolCategory = Literal["retrieval", "memory", "action", "compute", "handoff"]


@dataclass(frozen=True)
class ArgumentSpec:
    name: str
    json_schema: dict
    required: bool = True


@dataclass(frozen=True)
class ToolDefinition:
    name: str
    description: str
    arguments: list[ArgumentSpec]
    category: ToolCategory
    callable: Callable[..., Any] | None
    version: str
    cost_class: Literal["cheap", "medium", "expensive"] = "cheap"


# -- The authored tool, once ----------------------------------------

GET_WEATHER = ToolDefinition(
    name="get_weather",
    description=(
        "Get the current weather for a US ZIP code. "
        "Use when the user asks about the current weather in a specific US "
        "location given by city, state, or ZIP. "
        "Do NOT use for historical weather, forecasts beyond today, or "
        "non-US addresses (use `get_weather_international` for the latter). "
        "Returns temperature, conditions, humidity, and wind."
    ),
    arguments=[
        ArgumentSpec(
            name="zip_code",
            json_schema={
                "type": "string",
                "description": (
                    "The 5-digit US ZIP code, e.g. '94103'. Do NOT include "
                    "country, region, or ZIP+4 extension."
                ),
            },
            required=True,
        ),
        ArgumentSpec(
            name="units",
            json_schema={
                "type": "string",
                "enum": ["imperial", "metric"],
                "description": (
                    "Temperature units. Default to 'imperial' for US ZIP codes."
                ),
            },
            required=False,
        ),
    ],
    category="retrieval",
    callable=None,         # the backend callable is somebody else's job (ch. 01)
    version="1.0.0",
    cost_class="cheap",
)
```

Before you write the renderer, *pause and predict*. In a
scratch doc, draw a table with four columns — `field` |
`Anthropic key` | `OpenAI key` | `Gemini key` — and fill in
rows for:

- the tool's top-level `name`,
- the tool's top-level `description`,
- the schema that holds the argument properties,
- the OpenAI strict-mode `additionalProperties` key,
- the OpenAI outer wrapper that nests the whole function.

Three cases to think hardest about:

- Which provider puts the whole thing under an outer `{"type":
  "function", "function": {...}}` wrapper?
- Which provider uses `input_schema` instead of `parameters`?
- Where does the `enum` for `units` live? (Hint: it lives
  under exactly the same key on all three — the JSON Schema
  core is shared.)

Write your prediction for all five rows before step 3.

### 3. Implement the renderer

Append the renderer to the same file. Each function takes a
`ToolDefinition` and returns a `dict` in the provider's shape.
Type it out — the point of the lab is feeling the three diffs
in your hands.

```python
# -- Renderer ------------------------------------------------------

def _build_input_schema(defn: ToolDefinition) -> dict:
    """The shared JSON Schema core. All three providers read this."""
    return {
        "type": "object",
        "properties": {a.name: a.json_schema for a in defn.arguments},
        "required": [a.name for a in defn.arguments if a.required],
    }


def render_anthropic(defn: ToolDefinition) -> dict:
    return {
        "name": defn.name,
        "description": defn.description,
        "input_schema": _build_input_schema(defn),
    }


def render_openai(defn: ToolDefinition, strict: bool = True) -> dict:
    schema = _build_input_schema(defn)
    if strict:
        # OpenAI strict mode requires additionalProperties: false.
        schema["additionalProperties"] = False
    return {
        "type": "function",
        "function": {
            "name": defn.name,
            "description": defn.description,
            "parameters": schema,
            "strict": strict,
        },
    }


def render_gemini(defn: ToolDefinition) -> dict:
    # Gemini's outer shape is {"function_declarations": [<decl>, ...]}
    # at the tools-array level. Per-tool, the declaration is:
    return {
        "name": defn.name,
        "description": defn.description,
        "parameters": _build_input_schema(defn),
    }


if __name__ == "__main__":
    for label, wrapper in [
        ("anthropic", render_anthropic(GET_WEATHER)),
        ("openai",    render_openai(GET_WEATHER)),
        ("gemini",    render_gemini(GET_WEATHER)),
    ]:
        print(f"\n--- {label} ---")
        print(json.dumps(wrapper, indent=2))
```

Three invariants worth saying out loud as you type:

- The **JSON Schema core** (`type: "object"`, `properties`,
  `required`, per-property `type` / `enum` / `description`)
  is identical across providers. This is why chapter 01 says
  "author provider-agnostic; render per-provider" — the bytes
  the model literally reads are the same three surfaces
  (description, argument descriptions, JSON Schema core) on
  all three.
- The **wrappers differ**. Anthropic puts the schema under
  `input_schema`; OpenAI under `parameters` nested inside a
  `{"type": "function", "function": {...}}` wrapper; Gemini
  uses `parameters` but at the declaration level under a
  top-level `function_declarations` array.
- **OpenAI strict mode** requires `additionalProperties:
  false`. Chapter 02's craft rule — "A schema that tolerates
  extra properties … invites the model to invent argument
  names when it is uncertain. Reject at the schema layer." —
  applies on every provider; OpenAI just enforces it.

### 4. Run it

```bash
python labs/mod-105/lab-01-three-shape-render.py
```

Expected output (abridged — full JSON prints under each
label):

```
--- anthropic ---
{
  "name": "get_weather",
  "description": "Get the current weather for a US ZIP code. ...",
  "input_schema": {
    "type": "object",
    "properties": { "zip_code": {...}, "units": {... "enum": [...] ...} },
    "required": ["zip_code"]
  }
}

--- openai ---
{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get the current weather for a US ZIP code. ...",
    "parameters": {
      "type": "object",
      "properties": { "zip_code": {...}, "units": {... "enum": [...] ...} },
      "required": ["zip_code"],
      "additionalProperties": false
    },
    "strict": true
  }
}

--- gemini ---
{
  "name": "get_weather",
  "description": "Get the current weather for a US ZIP code. ...",
  "parameters": {
    "type": "object",
    "properties": { "zip_code": {...}, "units": {... "enum": [...] ...} },
    "required": ["zip_code"]
  }
}
```

Compare this against your step-2 prediction. The rows to pay
attention to:

- The Anthropic wrapper uses `input_schema`; the other two
  use `parameters`. (If you got this wrong, re-read the
  chapter-01 provider-shapes section.)
- Only OpenAI wraps the whole payload in `{"type":
  "function", "function": {...}}`. (If you nested every
  provider the same way, your render layer leaked OpenAI
  shape into the "shared" layer.)
- The `enum` on `units` lives at the same key path on all
  three — `properties.units.enum`. The JSON Schema core is
  genuinely shared.

### 5. Break it — hard-code the provider in the authoring layer

Delete the `render_*` functions and move an `input_schema`
block directly into `GET_WEATHER` (e.g. by adding a
`anthropic_input_schema: dict` field to `ToolDefinition` and
constructing `GET_WEATHER` with it pre-rendered). Try to also
render the same tool to OpenAI.

The symptom: your `render_openai(...)` either (a) regenerates
the schema from scratch (duplicating the authoring work), or
(b) parses `anthropic_input_schema` back into the shared form
(duplicating logic the chapter-01 interface already does
once). Either way, the authoring layer now carries provider
shape, and every new provider costs an additional render path
*and* an additional authoring field.

This is the chapter-01 pitfall "the authoring layer
accidentally hard-codes a provider." The fix is the chapter's
rule: `ToolDefinition` is provider-agnostic; `render(...)` is
the output format.

Restore the renderer functions before continuing.

### 6. Break it — drop `additionalProperties: false` from the OpenAI renderer

Change `strict=True` to `strict=False` in `render_openai(...)`
and re-run. The schema still looks valid. Then re-read the
chapter-02 craft note: "A schema that tolerates extra
properties — invites the model to invent argument names when
it is uncertain. Reject at the schema layer."

In a live call under `strict: false`, the model can emit
`{"zip_code": "94103", "units": "imperial", "country": "US"}`
and the backend will see an unexpected `country` key. The
chapter-01 provider-shapes note is explicit that OpenAI
`strict: true` "guarantees structural conformance via
constrained decoding"; dropping it loses that guarantee.

Restore `strict=True` before continuing.

### 7. Prepare the exercise-01 fixture

Rename the file to `labs/mod-105/renderer.py` (or copy
`_build_input_schema`, `render_anthropic`, `render_openai`,
`render_gemini` into a fresh `renderer.py`). When you start
exercise 01, import these helpers directly into
`tools/renderer.py` — the chapter-01 interface said "supporting
one provider is enough; structure it so adding a second
provider is trivial," and you now have the trivial path
wired.

Also commit a tiny `tests/test_renderer.py` that asserts:

- `render_anthropic(GET_WEATHER)["input_schema"] ==
  render_openai(GET_WEATHER)["function"]["parameters"]` up to
  the `additionalProperties` key — proving the JSON Schema
  core is shared;
- `"strict" in render_openai(GET_WEATHER)["function"]` —
  proving the OpenAI strict flag is on by default;
- `render_gemini(GET_WEATHER)["parameters"]["properties"]["units"]["enum"]
  == ["imperial", "metric"]` — proving the enum survives the
  Gemini path.

You now have a three-provider renderer and three sanity
assertions, with zero API keys and zero model calls.

### 8. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A reviewer proposes authoring tools directly as the
   OpenAI `{"type": "function", "function": {...}}` wrapper,
   "because that's the provider we ship against." Why does
   chapter 01 call this an anti-pattern, and which later
   module (hint: slot-5 cache) hits the bill if you violate
   it?
2. The chapter-01 "three things to internalise from the diff"
   lists enforcement modes (OpenAI `strict`, Gemini
   `response_schema`, Anthropic validate-after-generation).
   If you ship with Anthropic and move to OpenAI later, which
   validation code in your application should get *lighter*,
   and which should stay?
3. Your teammate asks whether the per-argument `description`
   text differs across providers. Answer them in one sentence
   naming where the three provider wrappers converge.

Commit the script (or the `renderer.py` that came out of
step 7) and the scratch doc.

## Expected final state

- `labs/mod-105/lab-01-three-shape-render.py` (or
  `labs/mod-105/renderer.py`) exists, runs, and prints the
  three wrapper shapes side by side. Step-5 and step-6
  breakages were tried, observed, and reverted.
- `tests/test_renderer.py` (optional but recommended) asserts
  the three invariants named in step 7.
- Your scratch doc has your step-2 prediction table, your
  actual run observations, and the three-answer checkpoint
  from step 8.
