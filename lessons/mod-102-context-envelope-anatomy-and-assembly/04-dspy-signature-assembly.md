# DSPy Signature-Based Assembly

## Motivation

Chapter 03 built a context assembler out of Jinja and Pydantic. That pattern
is explicit: *you* write the system prompt, *you* pick the exemplars, *you*
decide the delimiters. Every byte on the wire was written by a human.

This chapter introduces a different stance: declare **what** goes in and
**what** comes out, let a compiler produce the exact prompt, and keep the
prompt as a compiled artefact rather than a source file. That stance is
DSPy's. DSPy is useful specifically when the pipeline needs to be
*optimised* — when picking the best instructions, best exemplars, or best
intermediate steps for your eval set is cheaper to *compile* than to tune
by hand.

You are not obligated to use DSPy in this role. You *are* obligated to know
when string templating is the wrong tool, and DSPy is the industry's most
developed alternative. The deliverable from exercise 03 is a rewrite of one
piece of your Jinja+Pydantic assembler as a DSPy signature + module, so you
can defend the choice either way in a design review.

## What DSPy is, in one paragraph

DSPy ("Declarative Self-improving Python") separates the *declaration* of
what an LM should do (a **signature** — typed inputs and outputs, with
docstrings as free-form instructions) from the *strategy* used to run it
(a **module**, like `Predict`, `ChainOfThought`, or `ReAct`) and from the
*prompt bytes* (the template DSPy compiles from the signature on each
call). On top of that, DSPy provides **optimisers** (sometimes called
teleprompters) that take a signature, a module, a metric, and a set of
examples, and produce an improved version of the signature — typically by
choosing better few-shot exemplars, rewriting the instructions, or both.

The practical consequence: you write Python that says "this call takes a
ticket and some runbooks and produces a draft, a confidence, and a
citations list," and DSPy turns that into the actual provider payload for
Anthropic / OpenAI / Google via its unified model client.

Canonical reference: <https://dspy.ai/>. Repo:
<https://github.com/stanfordnlp/dspy>.

## Three primitives: signature, module, predictor

### Signature

A signature is a *typed, documented interface* for an LM call. In modern
DSPy it looks like a dataclass with `dspy.InputField` and `dspy.OutputField`
annotations:

```python
import dspy
from typing import Literal


class DraftSupportResponse(dspy.Signature):
    """Draft a response to a support ticket.

    - Follow the policy embedded in the runbook excerpts.
    - Be concise. Cite the runbook chunk id for any claim.
    - If the ticket cannot be answered from the runbooks, say so.
    """

    ticket_body: str = dspy.InputField(
        desc="The sanitised body of the customer's ticket.",
    )
    language: Literal["en", "es", "fr", "de", "ja"] = dspy.InputField()
    runbooks: list[str] = dspy.InputField(
        desc="Up to five retrieved runbook chunks, formatted as "
             "'<chunk id=...>text</chunk>'.",
    )

    draft: str = dspy.OutputField(desc="The draft response to the ticket.")
    confidence: float = dspy.OutputField(desc="0..1 subjective confidence.")
    citations: list[str] = dspy.OutputField(
        desc="Chunk ids cited by the draft.",
    )
```

The signature carries three kinds of context:

- **Instructions** — the docstring.
- **Typed inputs** — slot content, with descriptions used in the compiled
  prompt.
- **Typed outputs** — effectively the structured-output schema (see
  chapter 05 for how DSPy enforces it).

What you *don't* write: the actual system prompt, the delimiters, the
few-shot examples, the output format spec. DSPy compiles those at call
time.

### Module

A module is the *strategy* used to run the signature. The small ones you
will reach for most:

- `dspy.Predict(Signature)` — one call, no reasoning scaffolding. Closest to
  a plain Jinja template.
- `dspy.ChainOfThought(Signature)` — adds a scratchpad reasoning field
  before the outputs. Automates the CoT prompt shape from mod-101 ch. 03.
- `dspy.ReAct(Signature, tools=[...])` — tool-using loop. Automates the
  ReAct prompt shape.
- `dspy.BestOfN`, `dspy.MultiChainComparison`, custom composed modules.

```python
draft_response = dspy.ChainOfThought(DraftSupportResponse)
```

The module is a Python object; calling it invokes the model. Internally it
compiles the signature + a few-shot layout + output-formatting instructions
into a provider payload.

### Predictor (and "predictor" terminology)

"Predictor" is DSPy's name for *any* callable produced from a signature
plus a strategy. `dspy.Predict`, `dspy.ChainOfThought`, etc., are all
predictor classes; the instance is a predictor. Where a Jinja-based
assembler has one function "render-the-envelope," DSPy has one object per
LM-call shape, and your program composes those objects.

## Running a signature

DSPy needs a configured LM to run against. The LM object is provider-agnostic:

```python
import dspy

lm = dspy.LM("anthropic/claude-sonnet-4-5", max_tokens=1024)
# or: dspy.LM("openai/gpt-4o")
# or: dspy.LM("google/gemini-2.5-pro")

dspy.configure(lm=lm)

result = draft_response(
    ticket_body="The dashboard shows a 500 error after SSO login.",
    language="en",
    runbooks=[
        "<chunk id=rb_42>SSO 500 errors usually mean the tenant...</chunk>",
        "<chunk id=rb_19>Dashboard logs live in...</chunk>",
    ],
)

print(result.draft)
print(result.confidence, result.citations)
```

The call uses the LM configured in context. DSPy produces the full prompt
shape — instruction block, field definitions, few-shots (if any were
attached), output-format spec — and parses the model's output back into the
typed outputs on `result`. If the model returns unparseable output, DSPy
retries by default, using the signature's typed shape to constrain the
retry.

## How a signature maps back to the twelve slots

The envelope is still an envelope. DSPy's strategy classes write into
specific slots on your behalf:

| Slot | How DSPy writes it |
|---|---|
| 1. System | Composed from the signature's docstring + output-format instructions + global `system_prompt` on the LM. |
| 2. User | Composed from the input field values, labelled by field name/description. |
| 3. Prior turns | Only used when the module's strategy needs them (`ReAct` tool turns). |
| 4. Tool defs | Compiled from the `tools=[...]` argument to `ReAct` (or equivalents). |
| 5. Tool results | Fed back through `ReAct` loop as user-side turns in the DSPy format. |
| 6. Retrieved docs | *You* still fetch and pass them, as input fields. DSPy does not do retrieval for you. |
| 7. Memory | Not in-signature — you still write the memory layer. |
| 8. Few-shots | Attached to the predictor via optimisers (next section). |
| 9. Structured output | Guaranteed by DSPy's field types; parse failures retry. |
| 10. Metadata | On the LM object and `dspy.settings`. |
| 11. Formatting | Owned by DSPy's **adapter** (default: a chat-style adapter; others are available). |
| 12. Compression | Not in DSPy — your assembler still handles it. |

Two of those bear emphasis:

- **Retrieval is still your job.** DSPy signatures take typed inputs; the
  runbook chunks still come from your retriever. DSPy is not a RAG system
  (mod-103 is where retrieval lives).
- **Formatting is owned by the DSPy adapter, not by you.** DSPy's current
  chat adapter writes the prompt in a specific shape (section headers like
  `[[ ## field_name ## ]]`). You trade control for consistency across
  providers and for compiler access. If pixel-perfect prompt layout is a
  requirement (e.g., for cache-boundary optimisation at provider level),
  go back to Jinja + Pydantic.

## Optimisers — the point of using DSPy at all

Everything above would be a lossy wrapper over an LLM call if you kept
writing the instructions and few-shots by hand. The **leverage** is DSPy's
optimisers.

Given:

- a signature,
- a module (strategy),
- a labelled dataset (`list[dspy.Example]`), and
- a metric function `metric(example, prediction) -> float`,

a DSPy optimiser produces an improved predictor. The improvements are
usually:

- selected / generated few-shot exemplars baked onto the predictor,
- a rewritten instruction block (docstring + field descriptions),
- occasionally, a different internal module structure.

Minimal shape:

```python
import dspy

trainset = [
    dspy.Example(
        ticket_body="...",
        language="en",
        runbooks=[...],
        draft="...",
        citations=[...],
    ).with_inputs("ticket_body", "language", "runbooks"),
    ...
]


def metric(example, prediction, trace=None) -> float:
    cited = set(prediction.citations or [])
    required = set(example.required_citations)
    return 1.0 if required.issubset(cited) else 0.0


optimised = dspy.teleprompt.BootstrapFewShot(metric=metric).compile(
    student=dspy.ChainOfThought(DraftSupportResponse),
    trainset=trainset,
)

optimised.save("compiled/draft_response.json")
```

The compiled artefact is JSON; it is the thing you ship. You can load it at
inference:

```python
compiled = dspy.ChainOfThought(DraftSupportResponse)
compiled.load("compiled/draft_response.json")
```

Pin to the DSPy version used in exercise 03: the optimiser roster
(`BootstrapFewShot`, `MIPROv2`, `BootstrapFinetune`, and the `teleprompt`
namespace used above) shifts between DSPy releases. The docs at
<https://dspy.ai/> are the source of truth for the current names.

Mod-108 (evaluation) is where you build the metric and the dataset in
earnest. For mod-102, the point is: **the thing you use DSPy for is
compiling, not rendering.** If you are not going to compile, Jinja +
Pydantic is simpler and gives you more control.

## When to pick DSPy over Jinja + Pydantic

Pick DSPy when:

1. **You already have an eval set and a metric** (mod-108 output). The
   optimiser needs these to do anything useful.
2. **The task is a stable "input → output" shape that you can run many
   times offline.** Few-shot selection and instruction rewriting both
   assume many training-time calls.
3. **You care more about model/provider portability than pixel-perfect
   prompt layout.** DSPy's unified adapter is the trade.
4. **You want to compose multi-step reasoning without hand-writing the
   scaffolding** (CoT, ReAct, self-consistency vote).
5. **You expect to migrate between model families** (Claude ↔ GPT ↔
   Gemini). DSPy decouples the signature from the provider.

Pick Jinja + Pydantic when:

1. The pipeline is single-shot, stable, and matters more for its *behaviour
   around the model* (caching, provenance, exact delimiter) than for its
   *compiled quality*.
2. You need **pixel-perfect** cache-boundary control (every byte of the
   system prompt is a cache input). DSPy's adapter is not designed to
   respect a hand-picked byte layout.
3. You have no eval set or metric yet. Without a metric DSPy's optimisers
   cannot help; you are back to prompt engineering by hand, which Jinja +
   Pydantic does better.
4. Your context has heavy formatting demands that a template reads clearly
   and a DSPy adapter does not.

In production stacks both patterns coexist. A common split: DSPy for the
*reasoning* steps that have a clean input→output interface and an eval
set; Jinja + Pydantic for *envelope plumbing* (system prompt with caching,
policy injection, structured preamble).

## A honest comparison on one slot

Taking slot 2 + 6 ("user turn + retrieved documents") from chapter 03:

**Jinja + Pydantic:**

```jinja
<ticket id="{{ user.ticket_id }}" lang="{{ user.language }}">
{{ user.body }}
</ticket>
<runbooks>
{% for chunk in retrieved %}
  <chunk id="{{ chunk.chunk_id }}" ... >
{{ chunk.text }}
  </chunk>
{% endfor %}
</runbooks>
```

- You see the exact bytes.
- Delimiters are yours.
- The provenance tags appear in the rendered text.
- Behaviour change requires editing the template; there is no compiler.

**DSPy signature:**

```python
class DraftSupportResponse(dspy.Signature):
    """Draft a response to a support ticket."""
    ticket_body: str = dspy.InputField()
    language: Literal["en", "es", "fr", "de", "ja"] = dspy.InputField()
    runbooks: list[str] = dspy.InputField()
    draft: str = dspy.OutputField()
    citations: list[str] = dspy.OutputField()
```

- You don't see the exact bytes; the adapter does.
- Delimiters are the adapter's.
- Provenance tags live inside the string you pass as `runbooks[i]`.
- Behaviour change can come from the compiler (new exemplars, rewritten
  instructions) given a metric.

Neither is "better." The question is which problem you are trying to
solve.

## Hybrid: DSPy over a typed context

A pragmatic mid-point used in production: keep the Pydantic model as the
*source of truth* for context slots, render **only the fields that go into
a DSPy input** through plain string formatting (not Jinja), and let DSPy
handle everything after that:

```python
def run_draft(ctx: EnvelopeContext) -> DraftResult:
    runbooks_strs = [
        f'<chunk id="{c.chunk_id}" score="{c.score:.2f}">{c.text}</chunk>'
        for c in ctx.retrieved
    ]
    result = draft_response(
        ticket_body=ctx.user.body,
        language=ctx.user.language,
        runbooks=runbooks_strs,
    )
    return DraftResult.model_validate(
        {"draft": result.draft, "citations": result.citations,
         "confidence": result.confidence}
    )
```

The envelope slot inventory, the Pydantic validation, and the provenance
tags all survive. DSPy covers the slot that benefits from compilation.

## Common failure modes

- **Treating DSPy as a prompt-engineering shortcut without ever compiling.**
  If you never call an optimiser, you have the costs of DSPy's indirection
  and none of the benefit. Go back to Jinja.
- **Hoping optimisers will fix a bad metric.** Optimisers maximise the
  metric. A metric that correlates with the wrong thing produces a very
  good predictor of the wrong thing. Mod-108.
- **Over-trusting DSPy's output parser.** Typed outputs retry on parse
  failure but the retry costs tokens and latency. Structured outputs
  (chapter 05) pair well with DSPy; schema-constrained decoding at the
  provider level is still worth turning on where available.
- **Mixing DSPy for envelope assembly with an unaware observability
  stack.** The traces you capture (mod-111) need to record the *compiled*
  prompt, not just the signature. Decide this up front.

## Summary

- DSPy declares a signature (typed inputs/outputs + instructions) and runs
  it through a module (strategy). The compiler produces the actual prompt.
- Predictors — the (signature, module) pairs — are the unit you optimise.
- Optimisers are the reason to use DSPy at all; without an eval and a
  metric, the indirection is cost without benefit.
- DSPy writes slots 1, 2, 9, 11 on your behalf; you still own retrieval,
  memory, metadata, compression.
- Hybrid pipelines (Pydantic for envelope, DSPy for reasoning steps) are
  the common production shape.
- Chapter 05 covers structured output in depth, which DSPy depends on and
  Jinja + Pydantic has to enforce by hand.
