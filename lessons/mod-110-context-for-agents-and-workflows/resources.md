# Resources for mod-110-context-for-agents-and-workflows

Primary documentation, papers, essays, and tooling for the
topics covered in mod-110. Curated primary sources only. Capture
dates and version pins live in each exercise's `pins.yaml`;
treat URLs as potentially drifting — verify version / section
at capture time.

## Framing (ch. 01)

- Anthropic — *Effective context engineering for AI agents.*
  The framing document the context-engineer track reads
  against; motivates the trajectory-level envelope contract
  this module ships.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Anthropic — *Building effective agents.* Complementary
  design-pattern catalogue (prompt chaining, routing,
  parallelisation, orchestrator-workers, evaluator-optimiser,
  agents). Useful for situating chapter 02's four phases
  against a broader taxonomy.
  <https://www.anthropic.com/engineering/building-effective-agents>

## ReAct and CodeAct (ch. 02)

- Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao — *ReAct:
  Synergizing Reasoning and Acting in Language Models.*
  arXiv:2210.03629 (2022, revised 2023); ICLR 2023. The
  canonical reference for the interleaved
  Thought / Action / Observation pattern that the chapter-02
  actor envelope (E₂) reads against.
  <https://arxiv.org/abs/2210.03629>
- Wang, Xu, Fung, Peng, Han, Ji — *Executable Code Actions
  Elicit Better LLM Agents.* arXiv:2402.01030 (CodeAct, 2024);
  ICML 2024. The executable-code action space and the
  CodeAct-shaped E₂ chapter 02 covers.
  <https://arxiv.org/abs/2402.01030>
- Schick, Dwivedi-Yu, Dessì, Raileanu, Lomeli, Zettlemoyer,
  Cancedda, Scialom — *Toolformer: Language Models Can Teach
  Themselves to Use Tools.* arXiv:2302.04761 (2023); NeurIPS
  2023. Background for mod-105 ch. 06; occasionally referenced
  in this module for the inline-call shape.
  <https://arxiv.org/abs/2302.04761>

## Plan-and-Execute / Plan-and-Solve (ch. 02)

- Wang, Xu, Lan, Hu, Lan, Lee, Lim — *Plan-and-Solve Prompting:
  Improving Zero-Shot Chain-of-Thought Reasoning by Large
  Language Models.* arXiv:2305.04091 (2023); ACL 2023. The
  academic reference for the explicit-planner shape (E₁).
  <https://arxiv.org/abs/2305.04091>
- LangChain / LangGraph — *Plan-and-Execute agent template.*
  The framework-level implementation of the E₁+N·E₂ pattern.
  <https://langchain-ai.github.io/langgraph/tutorials/plan-and-execute/plan-and-execute/>
  <!-- needs-research: confirm the current canonical URL;
  LangGraph tutorials have moved between docs sites and
  examples repos. -->

## Reflexion and self-reflection (ch. 02, ch. 04)

- Shinn, Cassano, Berman, Gopinath, Narasimhan, Yao —
  *Reflexion: Language Agents with Verbal Reinforcement
  Learning.* arXiv:2303.11366 (2023); NeurIPS 2023. The
  canonical reference for the E₃ reflector phase pattern.
  <https://arxiv.org/abs/2303.11366>
- Madaan, Tandon, Gupta, Hallinan, Gao, Wiegreffe, Alon,
  Dziri, Prabhumoye, Yang, Welleck, Majumder, Gupta,
  Yazdanbakhsh, Clark — *Self-Refine: Iterative Refinement
  with Self-Feedback.* arXiv:2303.17651 (2023). Adjacent
  self-feedback pattern frequently fused with Reflexion in
  framework implementations.
  <https://arxiv.org/abs/2303.17651>

## Scratchpad and chain-of-thought background (ch. 03)

- Wei, Wang, Schuurmans, Bosma, Ichter, Xia, Chi, Le, Zhou —
  *Chain-of-Thought Prompting Elicits Reasoning in Large
  Language Models.* arXiv:2201.11903 (2022); NeurIPS 2022.
  Background for the scratchpad-as-visible-reasoning pattern
  chapter 03 extends to multi-step.
  <https://arxiv.org/abs/2201.11903>
- Nye, Andreassen, Gur-Ari, Michalewski, Austin, Bieber,
  Dohan, Lewkowycz, Bosma, Luan, Sutton, Odena — *Show Your
  Work: Scratchpads for Intermediate Computation with Language
  Models.* arXiv:2112.00114 (2021). Early formal reference
  for the "scratchpad" terminology.
  <https://arxiv.org/abs/2112.00114>

## Long-context attention and compaction (ch. 04, ch. 07 lesson 4)

- Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang —
  *Lost in the Middle: How Language Models Use Long Contexts.*
  arXiv:2307.03172 (2023). Empirical foundation for the
  attention-over-long-context problem Manus lesson 4
  (recitation) and chapter 04 compaction both address.
  <https://arxiv.org/abs/2307.03172>
- Xu, Wang, Chen, Chen, Liu — *Retrieval Meets Long Context
  Large Language Models.* arXiv:2310.03025 (2023). Related
  evidence on long-context retrieval dynamics relevant to the
  chapter-04 compaction policy's trade-offs.
  <https://arxiv.org/abs/2310.03025>

## LangGraph (ch. 05, ex. 03)

- LangChain — *LangGraph documentation.* Primary reference for
  the state-machine / sub-graph primitives chapter 05 uses.
  <https://langchain-ai.github.io/langgraph/>
- LangChain — *LangGraph conceptual guide: multi-agent
  systems.* The framework-level walk of the three primitives
  chapter 05 names (sub-graphs, Send, Command).
  <https://langchain-ai.github.io/langgraph/concepts/multi_agent/>
  <!-- needs-research: verify the canonical URL at capture
  date; LangGraph documentation reorganises periodically. -->
- LangChain — *LangGraph: Persistence and checkpointing.* The
  state-persistence surface referenced in chapter 05's
  continuity-across-sessions section.
  <https://langchain-ai.github.io/langgraph/concepts/persistence/>
- LangGraph — GitHub repository.
  <https://github.com/langchain-ai/langgraph>

## Letta (formerly MemGPT) (ch. 05, ex. 03 stretch)

- Packer, Fang, Patil, Lin, Wooders, Gonzalez — *MemGPT:
  Towards LLMs as Operating Systems.* arXiv:2310.08560 (2023).
  The academic foundation for Letta's memory-tier shape.
  <https://arxiv.org/abs/2310.08560>
- Letta — *Documentation.* Primary reference for the
  memory-tier primitives (core, recall, archival) and
  agent-to-agent tool calls.
  <https://docs.letta.com/>
- Letta — GitHub repository.
  <https://github.com/letta-ai/letta>

## Model Context Protocol (MCP) (ch. 05)

- Anthropic — *Introducing the Model Context Protocol*
  (announcement).
  <https://www.anthropic.com/news/model-context-protocol>
- Model Context Protocol — *Specification and documentation.*
  Primary reference for the server / client / resources /
  tools / prompts primitives chapter 05 walks.
  <https://modelcontextprotocol.io/>
- MCP — GitHub organisation (spec, SDKs, servers).
  <https://github.com/modelcontextprotocol>
- Anthropic — *Build with Model Context Protocol.* Claude-side
  developer docs.
  <https://docs.claude.com/en/docs/build-with-claude/mcp>

## Cognition essay (ch. 06, ex. 04)

- Cognition — *Don't Build Multi-Agents.* Walden Yan, 2025.
  Cognition engineering blog. The primary source for the
  chapter-06 walk.
  <https://cognition.ai/blog/dont-build-multi-agents>
  <!-- needs-research: confirm publication date at capture;
  essay was published mid-2025 and may have been revised. -->
- Cognition — company site; context for the essay's authorial
  vantage point (Devin, autonomous software engineer).
  <https://cognition.ai/>

## Manus essay (ch. 07, ex. 04)

- Manus — *Context Engineering for AI Agents: Lessons from
  Building Manus.* Yichao "Peak" Ji, 2025. Manus engineering
  blog. The primary source for the chapter-07 walk.
  <https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus>
  <!-- needs-research: confirm the exact section titles and
  ordering at capture date; the chapter-07 walk relies on the
  lesson structure in the essay at time of writing. -->
- Manus — product site; context for the essay's authorial
  vantage point.
  <https://manus.im/>

## Other agent / orchestration frameworks (ch. 05 background)

Mentioned in chapter 05 and chapter 08 but not implemented in
this module's exercises; included for context.

- Microsoft — *AutoGen* framework (multi-agent conversation
  programming).
  <https://microsoft.github.io/autogen/>
- CrewAI — framework site.
  <https://www.crewai.com/>
- OpenAI — *OpenAI Agents SDK.* Primary docs for the
  OpenAI-hosted agent-building surface.
  <https://platform.openai.com/docs/guides/agents>
  <!-- needs-research: confirm current canonical URL; OpenAI
  has shipped multiple generations of agent-building primitives
  (Assistants API, Agents SDK, Swarm). The chapter-08 ownership
  line applies independent of which generation your agentic-
  ai-engineer picks. -->
- Anthropic — *Claude Agent SDK.* Primary docs for the
  Anthropic-hosted agent-building surface.
  <https://docs.claude.com/en/api/agent-sdk/overview>

## Attribution and evaluation plumbing (ch. 03, ch. 04 cross-refs)

- Arize AI — Phoenix documentation. Replay-surface tooling
  reused here for trajectory attribution.
  <https://docs.arize.com/phoenix>
- OpenTelemetry — *Semantic conventions for generative AI
  systems.* The span-shape mod-108 uses, extended across
  trajectories in mod-110's handoff_id chain.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- Promptfoo — documentation. Per-PR runner that trajectory-
  level evals can plug into (mod-108 posture; mod-110 reads
  against).
  <https://www.promptfoo.dev/docs/intro>

## Trust-tag and envelope-security carryover (mod-109 → mod-110)

- OWASP Gen AI Security Project — *OWASP Top 10 for LLM
  Applications (2025).* The LLM01 indirect-injection and
  LLM06 excessive-agency entries that chapter 04's
  tag-inheritance rule and chapter 05's tool_allowlist
  address at trajectory altitude.
  <https://genai.owasp.org/llm-top-10/>
- Greshake et al. — *Not what you've signed up for*
  (arXiv:2302.12173). Indirect prompt injection; mod-110's
  cross-call trust-tag inheritance is the trajectory-shaped
  continuation of this threat model.
  <https://arxiv.org/abs/2302.12173>

## Benchmarks (contextual background; not run by this role)

Agent-level benchmarks are `agentic-ai-engineer` /
`ai-eval-engineer` territory per chapter 08; listed here so
the reader can situate the mod-108/mod-110 context-level
evaluation against them.

- Liu et al. — *AgentBench: Evaluating LLMs as Agents.*
  arXiv:2308.03688 (2023).
  <https://arxiv.org/abs/2308.03688>
- Mialon, Fourrier, Swift, Wolf, LeCun, Scialom — *GAIA: A
  Benchmark for General AI Assistants.* arXiv:2311.12983
  (2023).
  <https://arxiv.org/abs/2311.12983>
- Jimenez et al. — *SWE-bench: Can Language Models Resolve
  Real-World GitHub Issues?* arXiv:2310.06770 (2023).
  <https://arxiv.org/abs/2310.06770>
- Yao, Shi, Song, Yan — *τ-bench: A Benchmark for Tool-Agent-
  User Interaction in Real-World Domains.* arXiv:2406.12045
  (2024).
  <https://arxiv.org/abs/2406.12045>

## Related model / provider documentation (background)

- Anthropic — *Tool use* documentation. Background for
  chapter-02 slot 5 rendering and chapter-05 handoff tool
  schemas.
  <https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview>
- OpenAI — *Function calling.* Equivalent background for
  OpenAI-based agents.
  <https://platform.openai.com/docs/guides/function-calling>
- Google — *Gemini function calling.* Background for
  Gemini-based agents.
  <https://ai.google.dev/gemini-api/docs/function-calling>

## Tooling

- `langgraph` — pip package. `pip install langgraph`.
  <https://pypi.org/project/langgraph/>
- `letta` — pip package. `pip install letta`.
  <https://pypi.org/project/letta/>
  <!-- needs-research: verify the current package name for
  Letta at capture date; it was renamed from `pymemgpt` /
  `memgpt` during the MemGPT → Letta rebrand in 2024. -->
- `mcp` — reference SDKs (Python, TypeScript, others).
  <https://github.com/modelcontextprotocol>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/`
  — the twelve-slot inventory this module's per-phase
  envelopes read against.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the
  typed assembler; chapter 02's `assemble(phase, state, ...)`
  is its phase-aware extension.
- `../mod-103-retrieval-into-context/` — the retrieval
  last-mile the chapter-02 actor envelope's slot 4 reads.
- `../mod-104-memory-and-state/` — the memory tiers chapter
  03 extends into typed scratchpad persistence; Letta's
  memory tiers in chapter 05 land cleanly here.
- `../mod-105-tool-definitions-and-mcp-context/` — the
  tool-definition slot (ch. 2–4) and MCP primitive (ch. 5)
  chapter 02 / chapter 05 of this module build on. Mod-105
  ch. 06 (ReAct / CodeAct) is the single-agent baseline.
- `../mod-106-prompt-caching-and-context-economics/` — the
  cache layout surface the Manus lesson 1 (chapter 07) reads
  against.
- `../mod-107-window-management-and-compression/` — the
  crisis-mode complement to chapter 04's continuous
  compaction.
- `../mod-108-context-evaluation-and-attribution/` — the
  per-call attribution plumbing that mod-110 extends to
  trajectories.
- `../mod-109-context-security-and-governance/` — the
  trust-tag model mod-110 inherits across phases and
  compaction.
- `../mod-111-context-observability-and-replay/` — the
  observability + replay surface that consumes mod-110's
  scratchpad schema, handoff contract, and handoff_id chain.
- `../mod-112-context-program-and-cross-functional-collaboration/`
  — the cross-functional artefact library that reads the
  chapter-08 ownership table as a template.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage
  map.

## External peer tracks (linked out)

- `agentic-ai-engineer-learning` — peer track at level 30
  (AI Engineering family); owns planner shape, step policy,
  loop termination, multi-agent decomposition, framework
  selection, whole-agent evaluation. Primary chapter-08
  peer handoff.
  <!-- needs-research: confirm the exact track slug / URL
  for `agentic-ai-engineer-learning` in the ai-engineering
  curriculum org space. -->
- `agentic-safety-engineer-learning` — downstream track at
  level 40; owns frontier-agent context-safety methodology,
  trajectory-level safety analysis, high-stakes autonomy
  safety cases. Chapter-08 downstream handoff.
  <!-- needs-research: confirm slug / URL. -->
- `ai-eval-engineer-learning` — peer track at level 30;
  owns judge calibration, agent-task eval methodology,
  eval drift. Mod-110's trajectory-level attribution hooks
  feed this track's agent-evaluation regime.
  <https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning>
- `rag-engineer-learning` — peer track at level 30; owns the
  retrieval last-mile (mod-103) that chapter 02's actor
  envelope slot 4 reads against.
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
- `ai-risk-engineer-learning` — peer track at level 25
  (Governance family); mod-109 chapter 09 names them as the
  primary red-team handoff; trajectory-level injection
  findings from mod-110 feed back to this track.
  <https://github.com/ai-governance-curriculum/ai-risk-engineer-learning>
