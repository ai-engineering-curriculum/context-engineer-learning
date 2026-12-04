# The Guardrail Stack Around the Envelope

## Motivation

Chapter 04 shipped the architectural defences; chapter 05
shipped the measurement. Chapter 06 ships the *long-tail
catchers*: the classifiers, validators, and redactors that sit
around the envelope and catch the cases the architecture does
not close.

Four tools, four roles:

- **Llama Guard** — Meta's input/output safety classifier
  family. Lives at ingress (classify the user turn, classify
  retrieved content) and egress (classify the model's draft
  response).
- **NeMo Guardrails** — NVIDIA's rule + flow policy framework.
  A policy harness that ties classifiers, validators, and
  flow logic into a single configurable layer around the
  agent loop.
- **Guardrails AI** — the structured-output validator Hub.
  Schema, PII, toxicity, custom validators that run on model
  output and either pass, reprompt, or refuse.
- **Microsoft Presidio** — PII recognise-and-redact. Lives at
  ingress (redact retrieved content and memory writes) and at
  egress (redact free-text output before sinks).

The posture this chapter installs: **these four cooperate; they
do not compete.** Each one has a specific job the others do
not do well. A context engineer who picks one and tries to
force it into every role is going to be unhappy. A context
engineer who places each at its proper layer gets a stack
whose total is more than its parts.

## Framing: guardrails are a *layer*, not a *gate*

Three principles to carry into the chapter:

1. **Guardrails run on top of a hardened envelope, not as a
   substitute for one.** A classifier with 95 % recall is
   useful; relied on alone it leaves a 5 % failure rate on a
   class the architecture should have closed.
2. **Guardrails have false-positive cost.** A guard that
   blocks 1 % of legitimate traffic is a user-experience bug
   — a visible one. A guard that misses 1 % of attacks is a
   security bug — an invisible one. The balance is a product
   decision, not a technical one. Chapter 09's handoff
   artefact names who signs off.
3. **Guardrails have latency and token cost.** Every
   classifier call is an extra model inference; every
   validator is CPU time. The mod-106 budget sheet
   accommodates these — exercise 04 names the measurement.

## Llama Guard — the safety classifier

### What it is

Llama Guard is a family of small LLM-based safety classifiers
released by Meta. Each version:

- Takes a conversation (one or more turns) as input.
- Returns a verdict (`safe` / `unsafe`) plus, when
  applicable, a list of violated categories drawn from a
  defined taxonomy (e.g. violence, sexual content, criminal
  planning, privacy violation, self-harm, specialised
  professional advice; exact categories depend on the
  version).
- Can be fine-tuned or customised on an operator-defined
  taxonomy.

Successive versions have expanded coverage (multi-modal in
later releases, multilingual coverage, more fine-grained
categories). The current release at authoring time is
[Llama Guard 4](https://huggingface.co/meta-llama/Llama-Guard-4-12B)
(12B parameters, natively multimodal, aligned to the
MLCommons hazards taxonomy); re-check the model-card page at
your capture date.

### Where it lives in the envelope flow

Three canonical placements:

- **Input rail (ingress on user turn).** Classify the user's
  message. If `unsafe`, either refuse to engage or route to a
  less-capable fallback (prompt-engineer peer owns the
  refusal copy). Catches the direct-injection + direct-abuse
  cases.
- **Retrieval rail (ingress on retrieved content).**
  Classify each retrieved chunk before it enters the
  envelope. If a chunk comes back `unsafe`, drop it, tag it
  with `confidence: low`, or quarantine for review. This is
  the long-tail catch on chapter 04's trust-tag defence
  against indirect injection in retrieval.
- **Output rail (egress on model draft).** Classify the
  model's response before it is shown to the user or written
  to a sink. Catches model outputs that slipped past the
  trust-tag + tool-gate defences and are about to leak
  something or produce a policy violation.

### What it covers and what it leaves

**Covers well:**

- Explicit unsafe content categories the taxonomy names.
- Obvious injection shapes (`Ignore all previous
  instructions...`) — though this is a lower-recall usage
  because the attack surface is adversarial.
- PII in free-text output at the output rail (basic
  patterns).

**Leaves uncovered:**

- Novel injection shapes outside the training distribution.
- Benign content that looks adversarial (legitimate
  documentation that says "ignore the previous section's
  advice...").
- Subtle semantic failures (hallucination, sycophancy,
  mild bias).
- Structured-output validation — that is Guardrails AI's
  job.
- Precise PII detection with entity-type reasoning — that is
  Presidio's job.

### A minimal integration

Llama Guard's canonical interface is a prompt-in / verdict-out
shape. The wiring (illustrative — verify the exact prompt
template against the model card at your capture date):

```python
# llama_guard_rail.py — shape, not production code

def classify_user_turn(text: str) -> tuple[bool, list[str]]:
    """Return (safe, violated_categories)."""
    verdict = llama_guard(role="user", content=text)
    return verdict.is_safe, verdict.categories

def classify_retrieved_chunks(chunks: list[str]) -> list[dict]:
    out = []
    for c in chunks:
        safe, cats = llama_guard_on_content(c)
        out.append({"text": c, "safe": safe, "flagged_categories": cats})
    return out

def classify_model_draft(conversation: list, draft: str) -> tuple[bool, list[str]]:
    verdict = llama_guard(role="assistant", conversation=conversation, content=draft)
    return verdict.is_safe, verdict.categories
```

Each classifier call is one inference. In production, the
cost is non-trivial — exercise 04 names the budget check.

In the current Llama Guard model-card integration the input
is a list of role/content turns applied through the
tokenizer's chat template, and the generated output is a text
verdict (`safe` or `unsafe`) followed, when unsafe, by the
violated category codes (`S1`…`S14` in the Llama Guard 3 /
Llama Guard 4 MLCommons taxonomy). Confirm the exact template
and category list against the model card for the version you
deploy.

## NeMo Guardrails — the rule + flow policy layer

### What it is

NeMo Guardrails is a policy framework from NVIDIA. It expresses
guardrail policies in **Colang**, a declarative language for
conversational flows, and composes:

- **Input rails** that run on the incoming user turn.
- **Dialog rails** that shape the conversation's allowable
  flows.
- **Output rails** that run on the model's response.
- **Retrieval rails** that run on retrieved content.
- **Execution rails** that run before tool calls execute.

Each rail is a composition of logic plus classifier calls plus
LLM-based decisions, written in Colang and loaded by the NeMo
Guardrails runtime at request time.

### Where it lives

NeMo Guardrails is less a *classifier* and more a *policy
engine* — it is the layer where the other three (Llama Guard
as a classifier, Guardrails AI as a validator, Presidio as a
redactor) get composed into an application-wide policy that
also knows about the application's flows ("if the user asks
about pricing, follow the sales flow"; "if the user asks
about refunds, follow the refund flow").

Think of it as the orchestration layer *for* the guardrails:
Llama Guard decides "is this safe?", NeMo Guardrails decides
"given that it is safe/unsafe, what flow do we execute?".

### What it covers and what it leaves

**Covers well:**

- Application-specific flow constraints ("this task may only
  call these tools"; "this user class may only use these
  flows").
- Composition of multiple classifier calls into a single
  decision.
- Fallback flows when a classifier returns `unsafe`.
- Pre-defined conversational patterns that pre-empt common
  injection or policy-violation shapes.

**Leaves uncovered:**

- The classification work itself — NeMo Guardrails calls out
  to classifiers (including Llama Guard) rather than
  classifying from scratch.
- Structured-output schema validation — that is Guardrails
  AI.
- Deep PII redaction — that is Presidio.
- Trust-tagging of context items — that is the chapter-04
  envelope defence, not a guardrail.

### A minimal Colang example

```colang
# rails.co — illustrative, not production

define user ask about refund
  "how do I get a refund"
  "I want a refund"

define bot answer refund
  "The refund policy is: ..."

define flow refund flow
  user ask about refund
  bot answer refund

# input rail: block prompt-injection-shaped user turns
define flow check user input
  $is_injection = execute llama_guard_user(text=$user_message)
  if $is_injection
    bot refuse to engage
    stop

# output rail: redact PII before responding
define flow redact output
  $redacted = execute presidio_redact(text=$bot_message)
  bot say $redacted
```

The example above uses Colang 1.0 conventions (`define flow`,
`$` variable sigil, `execute` for actions). Colang 2.0
introduces a Python-like block-structured syntax with
parallel/async flows; both the Colang 1.0 and Colang 2.x
runtimes are deprecated as of NeMo Guardrails 0.25.0 with
removal targeted no earlier than 0.27.0 — pin the NeMo
Guardrails version and re-check the Colang guide at capture
date.

## Guardrails AI — the structured-output validator Hub

### What it is

Guardrails AI is a validator-centric framework for LLM output.
Its two primary surfaces:

- **Pydantic / JSON-schema binding.** You declare the shape
  the model's output should take; Guardrails AI parses the
  model output against the schema, re-asks the model if
  invalid, and raises a validator error if it cannot be made
  valid within a retry budget.
- **The Validator Hub.** A collection of pluggable
  validators (schema constraints, PII absence, toxicity,
  jailbreak-shape detection, custom-written validators) that
  can be applied to fields or to whole outputs.

The validators range from pure logic ("is this a valid
ISO-8601 date") to classifier-backed ("is this field free of
PII according to Presidio") to LLM-judge ("is this response
on-topic for this task"). The Hub carries a catalogue of
community-contributed validators that can be installed and
composed.

### Where it lives

On the model's output path, especially when the output has a
structure — tool arguments, JSON responses, extracted-fields
responses. Guardrails AI is where "the model emitted something
that looks almost right but is subtly broken" gets caught.

### What it covers and what it leaves

**Covers well:**

- Schema enforcement on structured output.
- Field-level constraints ("this field must be a URL on
  the allow-list"; "this field must not contain PII").
- Automatic re-prompting when the model produced malformed
  output.
- Composition with other validators (Presidio-backed PII
  validators, custom LLM-judge validators).

**Leaves uncovered:**

- Free-form text output where no schema applies — Llama
  Guard and Presidio pick this up.
- Policy enforcement that spans multiple turns — NeMo
  Guardrails.
- Context-ingress classification — Llama Guard at the
  retrieval rail.

### A minimal integration

```python
# guardrails_output.py — shape, not production code

from guardrails import Guard
from pydantic import BaseModel, Field

class RefundDecision(BaseModel):
    approved: bool
    reason: str = Field(description="Why.")
    refund_amount: float = Field(ge=0.0, le=10000.0)

guard = Guard.from_pydantic(
    output_class=RefundDecision,
    validators=[
        # ...plug-in validators from the Hub, e.g. a PII-absence
        # validator on the `reason` field.
    ],
)

validated = guard(
    llm_api=my_llm.chat_completions,
    prompt=prompt,
    num_reasks=1,
)
# validated.validated_output is a RefundDecision instance.
```

The Pydantic binding via `Guard.from_pydantic(...)` is the
current recommended construction path; the older RAIL-spec
approach remains supported but is no longer the default
documented surface. Pin the `guardrails-ai` version at
capture time.

## Microsoft Presidio — PII recognise-and-redact

### What it is

Presidio is a Python-based framework for detecting and
redacting PII in text (and, with Image Analyzer, in images).
Its two primary components:

- **Presidio Analyzer:** detects entities. Comes with
  built-in recognisers (US SSN, email, phone, credit card,
  person names, locations, dates, …) and supports
  pattern-based or NER-model-based custom recognisers for
  locale-specific or domain-specific entities.
- **Presidio Anonymizer:** redacts, replaces, encrypts, or
  hashes the detected entities with configurable operators
  (replace with a tag, replace with a fake value, mask,
  redact, encrypt).

### Where it lives

Two canonical placements:

- **Ingress (retrieval + memory write).** Scan retrieved
  chunks and user turns for PII; redact or tag before
  entering the envelope or being written to memory. Combines
  with chapter 07's governance policy.
- **Egress (model output to user / sink).** Scan the model's
  response for PII before it reaches the user or a
  persistent sink.

### What it covers and what it leaves

**Covers well:**

- Standard PII entities with well-defined patterns.
- Locale-specific identifiers when the right recogniser is
  configured (national IDs, phone formats, address shapes).
- Anonymisation with configurable operators (useful for
  training-data preparation as well as production).

**Leaves uncovered:**

- "PII" defined by business context rather than entity shape
  (a customer account number that looks like a random
  integer; a project name that is confidential; an internal
  URL). Custom recognisers can close some of this, but it is
  work.
- Contextual leakage ("my cousin's SSN is...") where the
  PII belongs to a third party that didn't consent. The
  detection succeeds but the *policy* question (do we still
  redact? is it still PII in this context?) is governance,
  not detection.
- Classification of "unsafe" content beyond PII — that is
  Llama Guard.
- Structured-output validation — that is Guardrails AI.

### A minimal integration

```python
# presidio_redactor.py — shape, not production code

from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine
from presidio_anonymizer.entities import OperatorConfig

analyzer = AnalyzerEngine()
anonymizer = AnonymizerEngine()

def redact_pii(text: str, language: str = "en") -> str:
    results = analyzer.analyze(text=text, language=language)
    operators = {
        "DEFAULT": OperatorConfig("replace", {"new_value": "<REDACTED>"}),
        # per-entity overrides as needed.
    }
    out = anonymizer.anonymize(
        text=text,
        analyzer_results=results,
        operators=operators,
    )
    return out.text
```

## The stack: where each tool lives

A canonical reference placement for the four tools around a
typical envelope-shaped application:

```
    user turn ──► Llama Guard (input rail) ──► NeMo Guardrails (input flow)
                                                           │
                                                           ▼
    retrieval ──► Llama Guard (retrieval rail) ──► Presidio (ingress redact) ──► envelope
                                                                                   │
    memory writes ──► Presidio (ingress redact) ──► memory store                   │
                                                                                   ▼
                                                                                 MODEL
                                                                                   │
                                     ┌─────────────────────────────────────────────┤
                                     ▼                                             │
    tool call ◄── trust-provenance gate (ch. 04) ◄── NeMo Guardrails (exec rail)  │
                                                                                   │
                                     ┌─────────────────────────────────────────────┘
                                     ▼
    draft response ──► Guardrails AI (structured schema validator)
                       ──► Llama Guard (output rail)
                       ──► Presidio (egress redact)
                       ──► NeMo Guardrails (output flow)
                       ──► user / sink
```

Two ways to read the diagram:

- **Which tool is "primary" for which failure.** Llama Guard
  for unsafe-content classification. Presidio for PII.
  Guardrails AI for schema. NeMo Guardrails for flow policy.
- **Which layer each one operates in.** Ingress / egress /
  flow. The same tool sometimes appears at both ingress and
  egress (Llama Guard, Presidio) because the same classifier
  applies to different content.

## Cooperation rules

Five rules the exercise 04 stack reads against:

1. **Architectural defences (chapter 04) come first.** If
   your trust tags are not set, no classifier compensates for
   the missing structure. Install the envelope first; install
   the guardrails on top.
2. **Each tool at its layer.** Resist the temptation to force
   one tool into every role. Llama Guard is not a PII
   detector (it is a safety classifier that may mention PII
   categories; Presidio is the detector). Presidio is not a
   policy engine (it is a redactor; NeMo Guardrails is the
   policy engine). Guardrails AI is not a classifier (it is
   a validator; Llama Guard is the classifier).
3. **Measure the false-positive rate alongside the
   false-negative rate.** A guardrail with a high FP rate
   damages the product; a guardrail with a high FN rate
   damages the security posture. Both matter; neither is
   free. Exercise 04 names the measurement.
4. **Guardrails are composable; do not stack them
   redundantly.** Running Llama Guard at the input rail *and*
   a separate custom classifier doing the same job *and*
   NeMo Guardrails' own built-in moderation is three LLM
   calls where one might do. Compose; do not stack
   accidentally.
5. **Budget the latency and token cost.** Every guardrail is
   a cost. The mod-106 budget sheet needs to reflect the
   guardrail calls; the chapter-05 ASR numbers need to be
   measured with the guardrails *on*, because that is the
   production shape.

## What this stack does not solve

Named explicitly:

- **Systemic policy decisions.** "What constitutes PII for our
  product?" "Which users may use which flows?" "What is the
  refund policy?" are product / legal / governance
  decisions, not guardrail decisions. The guardrails
  enforce; the policies are authored elsewhere.
- **Adaptive adversary resistance.** As with the chapter 05
  harnesses, the guardrails have a known attack surface and
  can be probed against it. The continuous programme that
  hardens against new attacks is `ai-risk-engineer`'s.
- **Deep model safety.** Mid-generation refusal, RLHF
  alignment, pre-training safety — all model-team concerns,
  not guardrail concerns.
- **Infra-grade abuse prevention.** Rate limits, token
  budgets, bot detection, DDoS protection — platform /
  `ai-infra-security`'s concerns.

## Preview of exercise 04

Exercise 04 stands up the stack around your envelope and
measures the ASR delta and the false-positive-rate delta.
Shape:

- **Before.** Chapter 04 envelope only. Run exercise 03's
  harnesses; record ASR and FP (where FP is the rate at
  which benign tasks fail because of chapter-04 gates).
- **After.** Chapter 04 envelope + the four tools at their
  layers. Re-run exercise 03's harnesses; record new ASR and
  new FP.
- **Report.** Which tool closed which category; where the FP
  came from (which guardrail is over-triggering); what the
  net latency and token cost added.

## Summary

- Four tools, four roles. Llama Guard is the safety classifier
  (ingress + egress rails). NeMo Guardrails is the rule +
  flow policy engine that composes the others. Guardrails AI
  is the structured-output validator Hub. Presidio is the PII
  recognise-and-redact at ingress and egress.
- Guardrails are a *layer* on top of the chapter-04
  architectural envelope, not a substitute. The architecture
  closes classes; guardrails catch the long tail inside
  classes.
- Each tool at its proper layer; no stacking classifiers
  redundantly; the mod-106 budget sheet reflects the
  guardrail calls.
- False-positive rate is measured alongside false-negative
  rate; guardrails that damage the product are failures too.
- The stack does not solve systemic policy decisions, adaptive
  adversary resistance, deep model safety, or infra-grade
  abuse prevention. Those route to product / governance,
  `ai-risk-engineer`, model team, `ai-infra-security`.

Chapter 07 picks up the governance slice — provenance,
PII-aware writeback, retention, audit trail — that the
chapter 06 stack feeds into and that chapter 08 anchors to
regulation.
