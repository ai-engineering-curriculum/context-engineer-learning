# Resources for mod-104-memory-and-state

Primary documentation and specs for the topics covered in mod-104.
Curated reading and tooling links only — no second-hand summaries. Where
the live doc version matters (API shape, model ids, pricing), the URL
points at the vendor's live page; verify before you ship.

## Framing

- Anthropic — *Effective context engineering for AI agents.* Names
  just-in-time retrieval, sub-agent architectures, and memory-across-runs
  as context patterns.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Anthropic — *Long context prompting tips.*
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips>
- OpenAI — *Prompt engineering* guide.
  <https://platform.openai.com/docs/guides/prompt-engineering>
- Cognition — *Don't Build Multi-Agents* (2025). The industry argument for
  procedural / state-sharing discipline referenced in ch. 03.
  <https://cognition.ai/blog/dont-build-multi-agents>

## MemGPT (ch. 02)

- Packer, Fang, Patil, Lin, Wooders, Gonzalez — *MemGPT: Towards LLMs as
  Operating Systems.* arXiv:2310.08560 (2023). The canonical paper.
  <https://arxiv.org/abs/2310.08560>
- Letta — docs (the production descendant of the paper).
  <https://docs.letta.com/>
- Letta — repository.
  <https://github.com/letta-ai/letta>

## Short-term memory primitives (ch. 04)

- LangChain — `trim_messages` reference.
  <https://python.langchain.com/api_reference/core/messages/langchain_core.messages.utils.trim_messages.html>
- LangChain — conversational-memory guide (`ConversationBufferWindowMemory`,
  `ConversationSummaryBufferMemory` and successors).
  <https://python.langchain.com/docs/how_to/chatbots_memory/>
- LangGraph — persistence concepts (`MessagesState`,
  `BaseCheckpointSaver`, thread model).
  <https://langchain-ai.github.io/langgraph/concepts/persistence/>
- LangGraph — memory concepts (short-term + long-term distinction).
  <https://langchain-ai.github.io/langgraph/concepts/memory/>
- LangGraph — `SummarizationNode` (short-term summarisation primitive).
  <https://langchain-ai.github.io/langmem/reference/short_term/>
- LangGraph — Postgres checkpointer.
  <https://langchain-ai.github.io/langgraph/reference/checkpoints/#langgraph.checkpoint.postgres.PostgresSaver>
- LangGraph — SQLite checkpointer (dev).
  <https://langchain-ai.github.io/langgraph/reference/checkpoints/#langgraph.checkpoint.sqlite.SqliteSaver>
- OpenAI Agents SDK — sessions (the equivalent short-term primitive).
  <https://openai.github.io/openai-agents-python/sessions/>

## Long-term memory tooling (ch. 05)

- Letta — Python client.
  <https://github.com/letta-ai/letta-python>
- Letta — archival memory + core-memory block concepts.
  <https://docs.letta.com/concepts/letta>
- Mem0 — repository.
  <https://github.com/mem0ai/mem0>
- Mem0 — docs.
  <https://docs.mem0.ai/>
- Mem0 — memory operations (`add`, `search`, `update`, `delete`, the
  fact-extraction pipeline).
  <https://docs.mem0.ai/core-concepts/memory-operations>
- LangGraph — `BaseStore` (framework-native long-term store).
  <https://langchain-ai.github.io/langgraph/reference/store/>
- LangMem (LangChain Labs) — memory-manager and prompt-optimisation
  primitives.
  <https://langchain-ai.github.io/langmem/>
- pgvector — repository (reference backing vector store).
  <https://github.com/pgvector/pgvector>
- Qdrant — docs (common Mem0 backing store).
  <https://qdrant.tech/documentation/>
- Chroma — docs (common Mem0 backing store).
  <https://docs.trychroma.com/>

## Protocols and providers

- Model Context Protocol — memory server reference (one of the official
  reference MCP servers). Mod-105 picks up MCP at depth; useful preview
  for how memory can be exposed cross-tool.
  <https://modelcontextprotocol.io/>
- Model Context Protocol — reference-servers repository (includes a
  memory server).
  <https://github.com/modelcontextprotocol/servers>
- OpenAI — Assistants API (one commercial reference for
  stateful-agent-plus-tools design).
  <https://platform.openai.com/docs/assistants/overview>
- Anthropic — Memory tool (beta; where available, this is the
  provider-native equivalent of MemGPT's working-context blocks).
  <https://docs.anthropic.com/en/docs/build-with-claude/tool-use/memory-tool>
- Google — Gemini context caching (related to persistent context but
  distinct from memory; relevant to mod-106 coordination).
  <https://ai.google.dev/gemini-api/docs/caching>

## Governance (ch. 06)

- GDPR (Regulation (EU) 2016/679) — official consolidated text.
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- GDPR info — Article 17 (right to erasure).
  <https://gdpr-info.eu/art-17-gdpr/>
- GDPR info — Article 25 (data protection by design and by default).
  <https://gdpr-info.eu/art-25-gdpr/>
- NIST AI RMF 1.0.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI 100-2e2023 — Adversarial Machine Learning: A Taxonomy and
  Terminology of Attacks and Mitigations.
  <https://csrc.nist.gov/publications/detail/sp/ai/100-2e2023/final>
- OWASP — Top 10 for LLM Applications. Items on sensitive information
  disclosure and training-data poisoning transfer to memory layers.
  <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- MITRE ATLAS — adversarial threat landscape for AI systems.
  <https://atlas.mitre.org/>

## PII tooling (ch. 06)

- Microsoft Presidio — PII detection and anonymisation.
  <https://microsoft.github.io/presidio/>
- Microsoft Presidio — repository.
  <https://github.com/microsoft/presidio>
- OpenAI — Moderation API (one complementary classifier).
  <https://platform.openai.com/docs/guides/moderation>

## Observability (previewed, mod-111 at depth)

- OpenTelemetry — semantic conventions for GenAI.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- Langfuse — docs.
  <https://langfuse.com/docs>
- LangSmith — docs.
  <https://docs.langchain.com/langsmith>
- Arize Phoenix — LLM tracing and eval.
  <https://arize.com/docs/phoenix/>

## Related papers

- Khattab et al. — *DSPy: Compiling Declarative Language Model Calls into
  Self-Improving Pipelines.* arXiv:2310.03714. Orthogonal to memory per
  se, but relevant to the "procedural memory as declarative signatures"
  framing in ch. 03.
  <https://arxiv.org/abs/2310.03714>
- Xu et al. — *A-Mem: Agentic Memory for LLM Agents.* arXiv:2502.12110
  (2025). One of several follow-ups to MemGPT that reshapes the
  archival-memory tier.
  <https://arxiv.org/abs/2502.12110>
- Liu et al. — *Lost in the Middle: How Language Models Use Long
  Contexts.* arXiv:2307.03172 (2023). Referenced in ch. 04 on ordering
  within the short-term buffer.
  <https://arxiv.org/abs/2307.03172>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/` — the
  twelve-slot inventory this module refines for slot 7.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the typed
  assembler this module plugs a memory source behind.
- `../mod-103-retrieval-into-context/` — the sibling slot (slot 6) with
  the same contract pattern; retrieval and memory share eval scaffolding.
- `../mod-105-tool-definitions-and-mcp-context/` — picks up the memory
  tools introduced in ch. 02 at proper tool-definition depth and covers
  MCP memory servers.
- `../mod-106-prompt-caching-and-context-economics/` — picks up the
  cache layout around slot 7.
- `../mod-108-context-evaluation-and-attribution/` — picks up write
  precision, recall-of-recent-facts, promotion correctness as proper
  evals.
- `../mod-109-context-security-and-governance/` — picks up the
  prompt-injection surface on memory and the risk-register mapping of
  the ch. 06 policy.
- `../mod-110-context-for-agents-and-workflows/` — picks up memory
  across multi-step agent runs and subagent handoffs.
- `../mod-111-context-observability-and-replay/` — picks up replay over
  the ch. 06 audit log.
- `../mod-112-context-program-and-cross-functional-collaboration/` —
  picks up procedural-memory governance at program scope.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage map.

## External peer tracks (linked out)

- `rag-engineer-learning` — the peer track at level 30; the vector-store
  internals under the semantic tier live there.
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
- `ai-risk-engineer-learning` — the peer track at level 25; the
  risk-register / control-library destination for the ch. 06 policy.
  <https://github.com/ai-governance-curriculum/ai-risk-engineer-learning>
- `agentic-ai-engineer-learning` — the peer track at level 30; agent
  architecture that consumes slot-7 memory at the run level.
  <https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning>
