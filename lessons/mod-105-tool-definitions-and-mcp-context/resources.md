# Resources for mod-105-tool-definitions-and-mcp-context

Primary documentation and specs for the topics covered in mod-105.
Curated reading and tooling links only — no second-hand summaries.
Where the live doc version matters (API shape, model ids, pricing),
the URL points at the vendor's live page; verify before you ship.

## Framing

- Anthropic — *Effective context engineering for AI agents.* Names
  tool definitions as a context surface explicitly.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Anthropic — *Building effective agents* (practical tool-use
  design guidance).
  <https://www.anthropic.com/research/building-effective-agents>

## Provider tool-use surfaces (ch. 01, ch. 02)

- Anthropic — *Tool use with Claude* (the authoritative
  `tool_use` / `tool_result` reference).
  <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>
- Anthropic — *How to implement tool use* (best practices for
  name and description authoring).
  <https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/implement-tool-use>
- Anthropic — Messages API reference.
  <https://docs.anthropic.com/en/api/messages>
- OpenAI — *Function calling* guide.
  <https://platform.openai.com/docs/guides/function-calling>
- OpenAI — *Structured outputs* (the JSON Schema subset under
  `strict: true`).
  <https://platform.openai.com/docs/guides/structured-outputs>
- OpenAI — Responses API reference (tools, `function` type).
  <https://platform.openai.com/docs/api-reference/responses>
- OpenAI — Chat Completions API reference (legacy tools surface,
  still widely used).
  <https://platform.openai.com/docs/api-reference/chat>
- Google — *Function calling with the Gemini API.*
  <https://ai.google.dev/gemini-api/docs/function-calling>
- Google — Gemini API tools reference.
  <https://ai.google.dev/api/caching#Tool>
- JSON Schema — the base specification (what provider schemas
  derive from).
  <https://json-schema.org/>
- JSON Schema — 2020-12 draft (most provider surfaces target this
  draft or a subset).
  <https://json-schema.org/draft/2020-12/release-notes>

## Tool-selection / agent frameworks (ch. 03)

- LangChain — tool creation and calling guide.
  <https://python.langchain.com/docs/how_to/custom_tools/>
- LangChain — `bind_tools` and `tool_choice` reference.
  <https://python.langchain.com/docs/how_to/tool_choice/>
- LangGraph — ToolNode and prebuilt tool-calling agents.
  <https://langchain-ai.github.io/langgraph/reference/prebuilt/#langgraph.prebuilt.ToolNode>
- LlamaIndex — tool / function-calling abstractions.
  <https://docs.llamaindex.ai/en/stable/module_guides/deploying/agents/tools/>
- OpenAI Agents SDK — tool use and handoffs reference.
  <https://openai.github.io/openai-agents-python/tools/>
- Anthropic Claude Agent SDK — tools and permissions reference.
  <https://docs.claude.com/en/api/agent-sdk>
- Pydantic — how most framework tools lift Python function
  signatures into JSON Schema.
  <https://docs.pydantic.dev/latest/>

## Tool-result formatting and error shape (ch. 04)

- Anthropic — tool-result content blocks reference (the
  `tool_result` / `is_error` surface).
  <https://docs.anthropic.com/en/docs/build-with-claude/tool-use#tool-use-and-tool-result-content-blocks>
- OpenAI — tool-call / tool-message response shape (Responses +
  Chat Completions).
  <https://platform.openai.com/docs/guides/function-calling#handling-tool-calls>
- Google — Gemini `function_response` part reference.
  <https://ai.google.dev/api/caching#FunctionResponse>
- RFC 9457 — *Problem Details for HTTP APIs* (the IETF standard
  error-envelope shape; a reasonable template for structured
  errors returned to models).
  <https://www.rfc-editor.org/rfc/rfc9457.html>

## Model Context Protocol (ch. 05)

- Model Context Protocol — **specification** (versioned; always
  read the current revision).
  <https://modelcontextprotocol.io/specification>
- Model Context Protocol — introduction and concepts.
  <https://modelcontextprotocol.io/docs>
- Anthropic — *Introducing the Model Context Protocol* (November
  2024 announcement).
  <https://www.anthropic.com/news/model-context-protocol>
- MCP — reference servers repository.
  <https://github.com/modelcontextprotocol/servers>
- MCP — Python SDK (`mcp` package).
  <https://github.com/modelcontextprotocol/python-sdk>
- MCP — TypeScript SDK.
  <https://github.com/modelcontextprotocol/typescript-sdk>
- MCP — all official SDKs (Java, Kotlin, C#, Rust, Swift, …).
  <https://modelcontextprotocol.io/clients>
- MCP — Inspector (debugging tool for MCP servers).
  <https://github.com/modelcontextprotocol/inspector>
- MCP — host implementations (Claude Desktop, IDE extensions, …).
  <https://modelcontextprotocol.io/clients>
- JSON-RPC 2.0 specification — the transport MCP uses.
  <https://www.jsonrpc.org/specification>
- Server-Sent Events (W3C) — the streaming side of the HTTP
  transport.
  <https://html.spec.whatwg.org/multipage/server-sent-events.html>

## Agent-loop papers (ch. 06)

- Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao — *ReAct:
  Synergizing Reasoning and Acting in Language Models.*
  arXiv:2210.03629 (2022, revised 2023). ICLR 2023.
  <https://arxiv.org/abs/2210.03629>
- Schick, Dwivedi-Yu, Dessì, Raileanu, Lomeli, Zettlemoyer,
  Cancedda, Scialom — *Toolformer: Language Models Can Teach
  Themselves to Use Tools.* arXiv:2302.04761 (2023). NeurIPS 2023.
  <https://arxiv.org/abs/2302.04761>
- Wang, Xu, Fung, Peng, Han, Ji — *Executable Code Actions Elicit
  Better LLM Agents.* arXiv:2402.01030 (CodeAct, 2024). ICML 2024.
  <https://arxiv.org/abs/2402.01030>
- Shinn, Cassano, Berman, Gopinath, Narasimhan, Yao — *Reflexion:
  Language Agents with Verbal Reinforcement Learning.*
  arXiv:2303.11366 (2023). NeurIPS 2023.
  <https://arxiv.org/abs/2303.11366>
- Wang, Xu, Jiang, Yang, Qin — *Plan-and-Solve Prompting: Improving
  Zero-Shot Chain-of-Thought Reasoning by Large Language Models.*
  arXiv:2305.04091 (2023). ACL 2023.
  <https://arxiv.org/abs/2305.04091>
- Chase — LangChain *Plan-and-Execute* implementation notes
  (production shape of the plan-execute pattern).
  <https://blog.langchain.dev/plan-and-execute-agents/>

## Code-execution sandboxes (ch. 06 CodeAct stretch)

- E2B — sandboxed code-execution for LLM agents.
  <https://e2b.dev/>
- E2B — SDK docs.
  <https://e2b.dev/docs>
- Pyodide — Python runtime in the browser; occasionally used for
  CodeAct-shaped sandboxing.
  <https://pyodide.org/>
- Jupyter Server Extension / nbclient — the shape CodeAct's
  original implementation used.
  <https://nbclient.readthedocs.io/>

## Evaluation (previewed, mod-108 at depth)

- BFCL — Berkeley Function-Calling Leaderboard (reference eval
  suite for tool-use).
  <https://gorilla.cs.berkeley.edu/leaderboard.html>
- τ-Bench — Taobench (agent tool-use eval against real APIs).
  <https://github.com/sierra-research/tau-bench>
- NexusBench — tool-use eval with structured arguments.
  <https://github.com/nexusflowai/NexusBench>
- MetaTool — a benchmark specifically on *when to call* and
  *which to call*.
  <https://github.com/HowieHwong/MetaTool>

## Related background reading

- Zhao, Chen, Zhao, Chen, Pichnorasak, Mao, Yang, Du — *A Survey on
  Large Language Model based Autonomous Agents.* arXiv:2308.11432.
  Useful overview placing ReAct / Toolformer / CodeAct in the
  broader agent-architecture landscape.
  <https://arxiv.org/abs/2308.11432>
- Wang, Jiao, Mou, Gu, Chen, Chen, Zhang — *A Survey on the
  Honesty of Large Language Models.* arXiv:2409.18786. Touches
  calibration in the tool-call confidence setting.
  <https://arxiv.org/abs/2409.18786>
- Mialon, Dessì, Lomeli, Nalmpantis, Pasunuru, Raileanu, Rozière,
  Schick, Dwivedi-Yu, Celikyilmaz, Grave, LeCun, Scialom —
  *Augmented Language Models: a Survey.* arXiv:2302.07842 (2023).
  <https://arxiv.org/abs/2302.07842>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/` — the
  twelve-slot inventory this module refines for slot 5.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the typed
  assembler this module plugs a tool-definition source behind.
- `../mod-103-retrieval-into-context/` — the slot-6 sibling with
  the same contract pattern; some chapter-05 MCP resources land in
  slot 6.
- `../mod-104-memory-and-state/` — memory tools (from chapter 02
  of mod-104) sit in slot 5; the authoring craft in this module
  applies to them.
- `../mod-106-prompt-caching-and-context-economics/` — picks up
  cache layout around the tool-block prefix; reads the tokens /
  call numbers from exercises 01 and 02.
- `../mod-107-window-management-and-compression/` — picks up
  scratchpad compression when the loop depth exceeds the window.
- `../mod-108-context-evaluation-and-attribution/` — picks up
  selection rate, argument grounding, call success, scratchpad
  attribution as proper evals.
- `../mod-109-context-security-and-governance/` — picks up the
  prompt-injection surface over MCP tool descriptions and
  resources; picks up error-redaction policy.
- `../mod-110-context-for-agents-and-workflows/` — picks up
  multi-step agents, planning, reflection, subagent handoffs,
  CodeAct at depth.
- `../mod-111-context-observability-and-replay/` — picks up replay
  over the scratchpad and the `ToolSlot.pruned` trace surface.
- `../mod-112-context-program-and-cross-functional-collaboration/`
  — picks up tool-governance at program scope.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage map.

## External peer tracks (linked out)

- `agentic-ai-engineer-learning` — the peer track at level 30;
  deep agent architecture over the slot-5 contract this module
  ships.
  <https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning>
- `rag-engineer-learning` — the peer track at level 30; retrieval
  tools and their MCP resource surfaces.
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
- `ai-risk-engineer-learning` — the peer track at level 25; the
  risk-register destination for the chapter-05 MCP threat model
  and the chapter-04 error-shape redaction policy.
  <https://github.com/ai-governance-curriculum/ai-risk-engineer-learning>
