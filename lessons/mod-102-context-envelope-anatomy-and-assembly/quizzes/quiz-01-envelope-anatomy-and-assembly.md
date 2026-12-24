# quiz-01: Envelope Anatomy And Assembly

**Estimated effort:** 30 minutes

## Objective

Twelve multiple-choice questions covering every chapter of
mod-102. The questions test whether you can *use* the
role-to-slot translation, the assembler patterns, and the
pre/in/post-call contract — not whether you can recall exact
wording.

## Prerequisites

- All seven chapters read at least once:
  - `01-message-role-conventions-across-providers.md`
  - `02-slot-to-role-translation.md`
  - `03-jinja-pydantic-assembler.md`
  - `04-dspy-signature-assembly.md`
  - `05-structured-output-schemas.md`
  - `06-pre-in-post-call-context-contract.md`
  - `07-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer
key covered until you are done. A passing score is 10 / 12; if you
miss a question, re-read the chapter named in the explanation
before moving on. The answer key at the bottom cites the chapter
each answer comes from.

## Questions

### 1. On Google Gemini, what role name does the model's turn carry inside `contents`?

- A. `assistant`
- B. `model`
- C. `system`
- D. `agent`

### 2. Where does a tool result ride on an Anthropic Messages payload?

- A. Its own top-level `tool_results` list, parallel to `messages`.
- B. A message with `role: "tool"` interleaved with `user` / `assistant` turns.
- C. A `tool_result` content block inside a `user`-role message, carrying a `tool_use_id` that matches the assistant's prior `tool_use`.
- D. A `function_response` part inside a `role: "model"` content object.

### 3. The team is porting an app from OpenAI Chat Completions to OpenAI Responses. Where does the content that currently lives in the first `role: "developer"` message go on Responses?

- A. Into the first `input` entry with `role: "developer"`.
- B. Into a request-level `instructions` field.
- C. Into `config.system_instruction`.
- D. Into the top-level `system` parameter.

### 4. Per ch. 02, which placement of a retrieved runbook chunk is called out as a **common misplacement**?

- A. Wrapping the chunk in a `<chunk id="...">` tag and placing it in the current user message.
- B. Concatenating retrieved chunks into the user content with no delimiter or provenance tag.
- C. Carrying `chunk_id`, `runbook_id`, and `captured_at` on each chunk for later attribution.
- D. Marking turn-stable retrieval with `cache_control: ephemeral` on Anthropic.

### 5. Ch. 03 insists the Jinja environment be configured with `undefined=StrictUndefined`. Why?

- A. It lets the template silently skip any variable that is `None`.
- B. It turns a missing template variable into a raised exception at render time, instead of a silent empty string being interpolated.
- C. It reduces token count by removing undefined variable placeholders.
- D. It allows the template to perform filesystem I/O when a variable is missing.

### 6. An envelope has a pre-render Pydantic validator that bounds `policy` to 40 000 characters. Why does ch. 03 *still* add a separate post-render check against a token budget on the assembler?

- A. Pydantic's `StringConstraints` only counts bytes, not characters.
- B. Token count is a property of the rendered string across every text slot together, not of a single typed field — you need the rendered output to compute it.
- C. Post-render checks replace Pydantic validation when `strict=True` is used.
- D. The provider rejects any `policy` field above 40 000 characters.

### 7. According to ch. 04, which of the following is **not** something a DSPy optimiser typically produces as "the compiled artefact"?

- A. A selection of few-shot exemplars baked onto the predictor.
- B. A rewritten instruction block from the signature's docstring and field descriptions.
- C. A tuned LoRA adapter for the target model's weights.
- D. (Occasionally) a different internal module structure.

### 8. The team has no eval set and no metric yet, but wants pixel-perfect control over cache-boundary bytes in the system prompt. Which choice does ch. 04 recommend for this feature, and why?

- A. DSPy with `BootstrapFewShot`, because its compiler will find the best cache layout.
- B. Jinja + Pydantic, because without a metric the DSPy optimiser cannot help and DSPy's adapter owns the formatting slot — you lose byte-level control.
- C. DSPy with `MIPROv2`, because it respects hand-picked byte layouts.
- D. Either — ch. 04 treats the two as interchangeable.

### 9. Ch. 05 presents three strategies for shaping model output: schema-constrained decoding, post-hoc validation, and retry-on-invalid. Which combination does the chapter recommend as the **production default** when the provider supports constrained decoding?

- A. Schema-constrained decoding only — Pydantic validation and retry are redundant.
- B. Post-hoc validation only — constrained decoding is too restrictive.
- C. Retry-on-invalid only — the loop converges to a valid response eventually.
- D. Layer all three: schema-constrained decoding at the provider, Pydantic validation always, retry-on-invalid only for parse failures.

### 10. Anthropic Messages does not advertise a direct JSON-Schema-constrained decoding mode. Which pattern does ch. 05 name as the idiomatic replacement?

- A. Put the JSON Schema inside the system prompt as prose and ask the model to follow it.
- B. Set `response_format={"type": "json_schema", ...}` on the request.
- C. Declare a tool whose `input_schema` is the desired output shape, set `tool_choice` to force that tool, and read the model's `tool_use.input` as the structured payload.
- D. Call the provider twice and take the intersection of the two outputs.

### 11. In the pre/in/post-call contract from ch. 06, where does **turn-specific retrieval** (retrieval parameterised by this user turn) belong?

- A. Pre-call, inside a `cache_control: ephemeral` system block, so it caches with the policy.
- B. In-call — it changes every turn, so it must not be marked for caching alongside the stable layer.
- C. Post-call, so it gets carried into the next turn's pre-call state.
- D. It does not belong in the envelope at all; it is a tool call.

### 12. Ch. 07 names five deliverables this module ships. Which of the following is **not** one of them?

- A. A cross-provider envelope shape walkthrough.
- B. A Jinja + Pydantic context assembler.
- C. A DSPy signature-based rewrite with one optimiser pass.
- D. A production retrieval pipeline with a reranker.

## Answer key

1. **B.** Ch. 01 is explicit: Gemini uses `role: "user"` and `role: "model"` inside `contents`; the role name `"assistant"` is not accepted. Expecting `"assistant"` to work on Gemini is listed as a "pitfall that costs you a day."

2. **C.** Ch. 01 and ch. 02 both state that on Anthropic, tool results are *not* a new role: they are `type: "tool_result"` content blocks inside a `role: "user"` message, each with a `tool_use_id` matching the assistant's prior `tool_use` block. Option B describes OpenAI Chat Completions; option D describes Gemini.

3. **B.** Ch. 01 (OpenAI Responses) and ch. 02 (slot 1) both say the Responses equivalent of a `developer`/`system` message is the request-level `instructions` field. `system_instruction` (C) is the Gemini field; `system` (D) is Anthropic's.

4. **B.** Ch. 02's slot 6 "common misplacements" lists concatenating documents without delimiters or source tags as the canonical mistake, because the model conflates them and you lose the ability to debug. The translation rule on the same slot requires always carrying a provenance tag.

5. **B.** Ch. 03's Jinja hygiene rule #1 is `StrictUndefined`: "configure the Jinja environment with `undefined=StrictUndefined` so a missing variable is a raised exception, not an empty string." The naive f-string anti-example at the top of the chapter is exactly the failure mode this guards against.

6. **B.** Ch. 03's step 4 distinguishes pre-render (Pydantic) from post-render (assembler) invariants explicitly: "token count is a property of the rendered string, not of the typed object," which is why the `_check_tokens` sketch runs on the rendered system and user strings, not on individual Pydantic fields.

7. **C.** Ch. 04's optimiser section lists three typical improvements: selected / generated few-shot exemplars, rewritten instruction blocks, and (occasionally) a different internal module structure. Fine-tuning weights is explicitly out of scope — DSPy compiles *prompts*, not weights; see also ch. 04's note that retrieval, memory, metadata, and compression are not in DSPy.

8. **B.** Ch. 04's "When to pick Jinja + Pydantic" list names both conditions: (a) no eval set / metric yet (DSPy's optimisers cannot help) and (b) pixel-perfect cache-boundary control (DSPy's adapter owns formatting and does not respect a hand-picked byte layout). A and C invert the recommendation.

9. **D.** Ch. 05's "three strategies, one picture" section: "Most production stacks use a layered version: schema-constrained decoding when the provider supports it, post-hoc validation always (because schemas are expressive enough to pass but semantically wrong), and retry-on-invalid only when the validation failure is likely transient."

10. **C.** Ch. 05's Anthropic subsection names the "tool-as-schema" pattern — declare a tool whose `input_schema` is the desired output and force it via `tool_choice`, then read `tool_use.input`. Option A is called out as a pitfall ("Shoving the schema into the system prompt ... you lose the provider-side guarantee"); B is the OpenAI surface.

11. **B.** Ch. 06 draws this distinction sharply: "Turn-specific retrieval. If retrieval is parameterised by the user turn ('fetch runbooks that match *this* ticket'), the retrieved docs are *in-call*, not pre-call, and they should not be inside a cached block." Putting it inside a cached system block (option A) is called out as the canonical bug — it breaks caching *and* misattributes user-specific content to the stable layer.

12. **D.** Ch. 07's deliverables are (1) the cross-provider walkthrough, (2) the Jinja + Pydantic assembler, (3) the DSPy rewrite, (4) the structured-output schemas and validator, and (5) the pre/in/post-call contract diagram. A retrieval pipeline is explicitly on the "Not shipped by this module" list — it is mod-103's deliverable.
