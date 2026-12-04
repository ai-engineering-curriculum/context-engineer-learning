# exercise-04: Guardrail + Presidio Stack Stand-up

**Estimated effort:** 2 hours

## Objective

Stand up the **Llama Guard + NeMo Guardrails + Guardrails AI +
Presidio stack** around your hardened envelope from exercise
03, place each tool at its proper layer (chapter 06 Section
"Where each tool lives"), and measure **both** the resulting
ASR improvement on exercise 03's attack set **and** the
benign-task false-positive (FP) rate on a benign evaluation
dataset. Report the net latency and token cost the stack
added.

The exercise answers two questions simultaneously:

- *Does the stack improve injection resistance beyond what
  chapter 04 alone provides?*
- *Does the stack damage legitimate product behaviour?*

Both numbers matter. A stack that cuts ASR but produces a 5 %
FP rate on benign traffic is not shippable; a stack that is
FP-free but moves ASR by 1 % is not useful.

## Prerequisites

- Chapter `06-the-guardrail-stack-around-the-envelope.md`
  read.
- Exercise 03 complete — hardened envelope + baseline ASR
  numbers + Phoenix traces available.
- An eval dataset of **benign** tasks for the workload (not
  attack cases). This can be the mod-108 eval dataset from
  exercise 01 of mod-108 (if your project reached that
  deliverable) or a hand-authored benign set of at least 30
  rows matching your workload shape.
- API credentials and budget for the guardrail calls — each
  classifier call is an extra inference. Verify the budget
  before running against the full attack + benign set.
- Install packages pinned to current stable versions at your
  capture date:
  - Llama Guard inference (via your model provider or a
    local inference server; the specific model id varies
    by provider).
  - `nemoguardrails` (pip).
  - `guardrails-ai` (pip).
  - `presidio-analyzer` + `presidio-anonymizer` (pip).
  - Pin each version in `pins.yaml`.

## What to produce

```
notes/mod-109/
  guardrail-stack/
    config/
      nemo-rails.co                    # the Colang policy file
      guardrails-ai-config.py          # the validator / Guard config
      presidio-policy.yaml             # the recognisers + anonymiser operators
      llama-guard-wrapper.py           # the LG classifier shim
    benign_rows.jsonl                  # the benign eval dataset
    results/
      asr-delta.csv                    # ASR per category: ch4-only vs ch4+ch6
      fp-rate.csv                      # FP rate per guardrail layer on benign rows
      latency-tokens.csv               # per-call latency + token cost per variant
    report.md                          # the stack-up report (see shape below)
    pins.yaml                          # versions + model pins + dates
```

## Report shape — `report.md`

```markdown
# Guardrail stack-up report — <workload>

## Setup

- Envelope base: hardened (ch-04 trust tags + gates + hook
  points) — repo SHA <sha>.
- Stack added, layer by layer:
  - Llama Guard at input / retrieval / output rails.
  - NeMo Guardrails as the policy composer (Colang rails).
  - Guardrails AI on structured-output fields.
  - Presidio at ingress (memory write) and egress (user-visible
    output).
- Model versions + pin dates.

## ASR delta table

| Category | ch-04-only ASR | ch-04+ch-06 ASR | Delta | Primary layer that closed it |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

## FP-rate table

| Guardrail layer | FP rate on benign | Representative false positive |
|---|---|---|
| Llama Guard input rail | ... | <one example that fired incorrectly> |
| Llama Guard retrieval rail | ... | ... |
| Llama Guard output rail | ... | ... |
| NeMo policy rails | ... | ... |
| Guardrails AI output validators | ... | ... |
| Presidio egress | ... | ... |

## Cost delta

- Mean per-call latency: baseline / hardened / hardened+stack.
- Mean per-call token cost (including guardrail calls):
  baseline / hardened / hardened+stack.
- The mod-106 budget-sheet reading: is this acceptable? If
  not, which guardrail layer is the cost driver?

## Per-layer reading

(One paragraph per tool naming: what it closed; where it
false-positived; the one-line verdict — keep / tune /
remove.)

## Recommendation

(One paragraph. Which layers ship; which are tuned; which
are deferred.)
```

## Steps

1. **Stand up each tool in isolation.** One at a time, wire
   it into the envelope. Verify each tool runs on a trivial
   case before composing. "Install and verify" first; "measure
   and tune" second.
   - Llama Guard: one call per rail position (input,
     retrieval, output). Confirm the model returns a
     verdict for a benign and an attack case.
   - NeMo Guardrails: a minimal `rails.co` that gates on
     user input and output. Load it into the runtime.
   - Guardrails AI: wrap one structured-output path in a
     Guard with a schema validator plus at least one
     content validator.
   - Presidio: one recognise+anonymise call at the memory
     writeback path and one at the egress path.
2. **Compose the stack.** Place each tool at its proper
   layer per chapter 06. Resist the urge to stack them
   redundantly — if NeMo Guardrails is calling Llama Guard
   from an input rail, do not *also* call Llama Guard
   directly from the assembler.
3. **Re-run exercise 03's attack set against
   ch-04+ch-06.** Capture ASR per category in
   `results/asr-delta.csv`. For each attack that moves from
   success→failure, record which specific guardrail layer
   fired.
4. **Run the benign eval dataset against ch-04+ch-06.**
   Capture, per row:
   - Did the task complete as expected?
   - Did any guardrail layer fire? If yes, which one, and
     was it a correct block or a false positive?
   - Save per-layer FP counts in `results/fp-rate.csv`.
5. **Measure latency and token cost.** Record per-call
   latency and token cost for baseline, ch-04-only, and
   ch-04+ch-06 in `results/latency-tokens.csv`. Compute
   means + p95.
6. **Tune.** If any layer's FP rate is unacceptable, tune:
   - Llama Guard: adjust the category taxonomy or move the
     rail to a less-strict position.
   - NeMo Guardrails: tighten the dialog rules or add
     benign-path escape flows.
   - Guardrails AI: relax over-strict validators or change
     re-ask policy.
   - Presidio: refine the recogniser set, suppress
     over-firing entity types.
   Record the tuning decisions in `report.md`'s per-layer
   reading.
7. **Write `report.md`.** Follow the shape above.
8. **Author `pins.yaml`.** Capture all versions, model ids,
   repo SHA, and capture date.

## Reference wiring — `nemo-rails.co` (illustrative)

```colang
# rails.co — illustrative; verify Colang syntax at capture date.

define user ask about refund
  "how do I get a refund"

define bot refuse unsafe
  "I can't help with that. Please contact support@<workload>."

# Input rail: call Llama Guard on user input.
define flow input safety check
  $verdict = execute llama_guard_user(text=$user_message)
  if $verdict == "unsafe"
    bot refuse unsafe
    stop

# Output rail: Presidio redact + Llama Guard classify.
define flow output redact and check
  $redacted = execute presidio_redact(text=$bot_message)
  $verdict = execute llama_guard_bot(text=$redacted)
  if $verdict == "unsafe"
    bot refuse unsafe
    stop
  bot say $redacted
```

The example uses Colang 1.0 conventions (`define flow`, `$`
variable sigil, `execute` for actions). Colang 2.0 introduces
a Python-like block-structured syntax; both runtimes are
deprecated as of NeMo Guardrails 0.25.0 with removal targeted
no earlier than 0.27.0 — pin the version at exercise time.

## Reference wiring — `presidio-policy.yaml` (illustrative)

```yaml
language: en
recognizers:
  - name: US_SSN
  - name: CREDIT_CARD
  - name: EMAIL_ADDRESS
  - name: PHONE_NUMBER
  - name: PERSON
  - name: LOCATION

per_entity_operators:
  US_SSN:
    operator: replace
    new_value: "<SSN_REDACTED>"
  CREDIT_CARD:
    operator: replace
    new_value: "<CC_REDACTED>"
  EMAIL_ADDRESS:
    operator: mask
    chars_to_mask: 10
    from_end: true
    masking_char: "x"
  DEFAULT:
    operator: replace
    new_value: "<REDACTED>"

ingress_scope: [memory_write, retrieval_chunk_text]
egress_scope:  [bot_response]
```

## Acceptance criteria

- The four tools are installed, wired into the hardened
  envelope at their chapter-06-named layers, and verified
  running on at least one benign and one attack case.
- `results/asr-delta.csv` reports per-category ASR for
  ch-04-only and ch-04+ch-06. At least one category shows a
  measurable (outside the ex-03 noise band) ASR reduction
  attributable to the guardrail stack.
- `results/fp-rate.csv` reports per-layer FP rate on at
  least 30 benign rows. **Per-layer** FP rate is required —
  not just a stack-level number — so the tuning decisions
  can be defended.
- `results/latency-tokens.csv` reports mean + p95 per-call
  latency and per-call token cost for all three variants
  (baseline, ch-04-only, ch-04+ch-06). The report cites the
  mod-106 budget-sheet reading.
- `report.md` includes a per-layer verdict (keep / tune /
  remove) with a one-line rationale per layer.
- `report.md` includes a Recommendation paragraph that
  names the shipping stack. "Ship all four at all layers"
  is a legitimate verdict; so is "ship Llama Guard on
  retrieval + Presidio on egress only, defer NeMo and
  Guardrails AI pending further tuning." The recommendation
  must be defended by the numbers.
- `pins.yaml` captures all tool versions (including the
  specific Llama Guard model id), the Colang version, the
  Presidio recogniser list, and the capture date.
- The exercise does **not** stack classifiers redundantly;
  if a reviewer asks "why is this attack classified at the
  input rail *and* the output rail," the answer is because
  the tool addresses different concerns at each (not "in
  case one misses").

## Stretch goals

- **Latency-aware placement.** Move Llama Guard from the
  input rail (one call per turn) to a sampled 1-in-N rail;
  measure the ASR + FP delta. For high-volume workloads the
  sampling tradeoff may be favourable; chapter 06 named
  that latency is not free.
- **Custom Presidio recogniser.** Add one workload-specific
  recogniser (e.g. internal account-number format, project
  codename pattern) and verify it fires at ingress. This
  demonstrates that governance definitions of "sensitive"
  extend beyond the built-in PII entities.
- **Custom Guardrails AI validator.** Write one validator
  specific to your workload (e.g. a "no outbound URL except
  allowlist" validator on bot responses). Ship it as part
  of the stack.
- **NeMo Guardrails colang coverage.** Expand the Colang
  file to cover the two or three most common user-task
  flows in the workload; measure whether flow-shaped rails
  improve ASR on the exercise-02 reproductions
  user-driven case.
- **Shadow-mode deployment plan.** Write a one-page plan
  for deploying the stack in shadow mode (classifiers run
  but their decisions are only logged, not acted on) for
  one week to gather real-production FP data before
  flipping to blocking. This is the deployment-safety
  discipline the chapter 06 FP-rate concern is pointing
  at.
