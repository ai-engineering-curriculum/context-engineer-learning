# Resources for mod-102-context-envelope-anatomy-and-assembly

Primary documentation and specs for the topics covered in mod-102.
Where multiple providers host equivalent information, each provider is
listed separately so the learner can compare the shapes end-to-end.

## Provider API references (ch. 01, ch. 02)

### Anthropic

- Messages API reference.
  <https://docs.anthropic.com/en/api/messages>
- Messages API — token counting (`messages.count_tokens`).
  <https://docs.anthropic.com/en/api/messages-count-tokens>
- Tool use overview (`tools`, `input_schema`, `tool_use` / `tool_result`).
  <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>
- Prompt caching (`cache_control`, breakpoints).
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>
- Citations (the `document` content block).
  <https://docs.anthropic.com/en/docs/build-with-claude/citations>

### OpenAI

- Chat Completions reference.
  <https://platform.openai.com/docs/api-reference/chat>
- Responses reference.
  <https://platform.openai.com/docs/api-reference/responses>
- Function calling / tools guide.
  <https://platform.openai.com/docs/guides/function-calling>
- Structured outputs guide (JSON Schema, `strict`).
  <https://platform.openai.com/docs/guides/structured-outputs>
- Prompt caching guide.
  <https://platform.openai.com/docs/guides/prompt-caching>

### Google

- Gemini API `generateContent` reference.
  <https://ai.google.dev/api/generate-content>
- Gemini API — system instructions.
  <https://ai.google.dev/gemini-api/docs/system-instructions>
- Gemini API — function calling.
  <https://ai.google.dev/gemini-api/docs/function-calling>
- Gemini API — structured output / response schemas.
  <https://ai.google.dev/gemini-api/docs/structured-output>
- Gemini API — context caching.
  <https://ai.google.dev/gemini-api/docs/caching>

## Toolchain references (ch. 03, ch. 04)

### Jinja

- Jinja2 documentation.
  <https://jinja.palletsprojects.com/>
- Jinja2 `Environment` — `undefined=StrictUndefined` and
  `keep_trailing_newline`.
  <https://jinja.palletsprojects.com/en/stable/api/#jinja2.Environment>

### Pydantic

- Pydantic v2 documentation.
  <https://docs.pydantic.dev/latest/>
- Model validators and field constraints.
  <https://docs.pydantic.dev/latest/concepts/validators/>
- JSON Schema export (`model_json_schema`).
  <https://docs.pydantic.dev/latest/concepts/json_schema/>

### DSPy

- DSPy home.
  <https://dspy.ai/>
- DSPy repository (Stanford NLP).
  <https://github.com/stanfordnlp/dspy>
- DSPy Signatures tutorial.
  <https://dspy.ai/learn/programming/signatures/>
- DSPy Modules.
  <https://dspy.ai/learn/programming/modules/>
- DSPy Optimizers (teleprompters).
  <https://dspy.ai/learn/optimization/optimizers/>

## Structured output / JSON Schema (ch. 05)

- JSON Schema specification.
  <https://json-schema.org/specification>
- OpenAPI Specification — Schema Object subset used by Google Gemini.
  <https://spec.openapis.org/oas/latest.html#schema-object>

## Framing essays (industry)

- Anthropic — *Effective context engineering for AI agents.*
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Cognition — *Don't build multi-agents.*
  <https://cognition.ai/blog/dont-build-multi-agents>
- Manus — *Context engineering lessons from building Manus.*
  <https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus>

## Foundational papers that keep showing up in ch. 03–06

- Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large
  Language Models.* arXiv:2201.11903 (2022).
  <https://arxiv.org/abs/2201.11903>
- Yao et al., *ReAct: Synergizing Reasoning and Acting in Language
  Models.* arXiv:2210.03629 (2022).
  <https://arxiv.org/abs/2210.03629>
- Khattab et al., *DSPy: Compiling Declarative Language Model Calls into
  Self-Improving Pipelines.* arXiv:2310.03714 (2023).
  <https://arxiv.org/abs/2310.03714>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/` — the
  slot inventory and toolchain this module assumes.
- `../mod-103-retrieval-into-context/` — picks up slot 6 behind the
  typed field this module ships.
- `../mod-104-memory-and-state/` — picks up slot 7.
- `../mod-105-tool-definitions-and-mcp-context/` — picks up slots 4
  and 5 in depth.
- `../mod-106-prompt-caching-and-context-economics/` — picks up the
  caching markers referenced in ch. 01 / ch. 06.
- `../mod-108-context-evaluation-and-attribution/` — picks up schema
  invariants and retry-policy gates.
- `../mod-111-context-observability-and-replay/` — picks up the
  envelope-replay surface implied by ch. 06.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage map.
