# Resources for mod-101-context-engineering-foundations-and-position

Curated primary sources for the topics covered in mod-101. Primary
documentation and the original papers only — no second-hand summaries.

## Framing essays (industry)

- Anthropic — *Effective context engineering for AI agents.* The framing
  essay this track opens on. <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Cognition — *Don't build multi-agents.* Case against multi-agent
  frameworks on context-fragmentation grounds. <https://cognition.ai/blog/dont-build-multi-agents>
- Manus — *Context engineering lessons from building Manus.* Engineering
  rules learned from shipping a long-horizon agent. <https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus>

## Provider prompt / context guides

- OpenAI — *Prompt engineering* (platform guide).
  <https://platform.openai.com/docs/guides/prompt-engineering>
- OpenAI — *Structured outputs* (JSON Schema-constrained generation).
  <https://platform.openai.com/docs/guides/structured-outputs>
- Anthropic — *Prompt engineering* guide.
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>
- Anthropic — *Messages API* reference (includes `system`, `tools`,
  `cache_control`). <https://docs.anthropic.com/en/api/messages>
- Google — *Prompting strategies* / Gemini API prompting intro.
  <https://ai.google.dev/gemini-api/docs/prompting-intro>

## Foundational context-shaping papers (read for ch. 03 / exercise 03)

- Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large
  Language Models.* arXiv:2201.11903 (2022).
  <https://arxiv.org/abs/2201.11903>
- Wang et al., *Self-Consistency Improves Chain-of-Thought Reasoning in
  Language Models.* arXiv:2203.11171 (2022).
  <https://arxiv.org/abs/2203.11171>
- Yao et al., *ReAct: Synergizing Reasoning and Acting in Language
  Models.* arXiv:2210.03629 (2022).
  <https://arxiv.org/abs/2210.03629>
- Bai et al., *Constitutional AI: Harmlessness from AI Feedback.*
  arXiv:2212.08073 (2022).
  <https://arxiv.org/abs/2212.08073>

## Related papers recommended as stretch reading

- Liu et al., *Lost in the Middle: How Language Models Use Long
  Contexts.* arXiv:2307.03172 (2023). Opening finding for mod-107.
  <https://arxiv.org/abs/2307.03172>
- Packer et al., *MemGPT: Towards LLMs as Operating Systems.*
  arXiv:2310.08560 (2023). Opening reading for mod-104.
  <https://arxiv.org/abs/2310.08560>
- Schick et al., *Toolformer: Language Models Can Teach Themselves to
  Use Tools.* arXiv:2302.04761 (2023). Companion reading for mod-105.
  <https://arxiv.org/abs/2302.04761>

## Toolchain documentation (for ch. 05 / exercise 04)

- Anthropic Python SDK. <https://github.com/anthropics/anthropic-sdk-python>
- OpenAI Python SDK. <https://github.com/openai/openai-python>
- Google `google-genai` Python SDK. <https://github.com/googleapis/python-genai>
- Jinja2. <https://jinja.palletsprojects.com/>
- Pydantic (v2). <https://docs.pydantic.dev/latest/>
- DSPy. <https://dspy.ai/> (repo: <https://github.com/stanfordnlp/dspy>)
- tiktoken. <https://github.com/openai/tiktoken>
- Anthropic token counting (Messages API — `count_tokens`).
  <https://docs.anthropic.com/en/api/messages-count-tokens>
- pgvector. <https://github.com/pgvector/pgvector>
- pgvector Python. <https://github.com/pgvector/pgvector-python>
- psycopg (v3). <https://www.psycopg.org/psycopg3/>

## Standards and specs referenced in this module

- Model Context Protocol — specification.
  <https://modelcontextprotocol.io/>
- Model Context Protocol — Python SDK.
  <https://github.com/modelcontextprotocol/python-sdk>

## Internal references

- `../../CURRICULUM.md` — the role-level coverage map and the
  ownership rule this module inherits.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage map.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the next
  module; picks up the assembler from exercise 05's inventory.
