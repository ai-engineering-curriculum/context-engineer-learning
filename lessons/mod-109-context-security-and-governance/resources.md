# Resources for mod-109-context-security-and-governance

Primary documentation, papers, and tooling for the topics
covered in mod-109. Curated primary sources only — no
second-hand summaries. Standards and regulatory texts drift;
cite the version and the capture date when authoring a
deliverable.

## Framing (ch. 01)

- Anthropic — *Effective context engineering for AI agents.*
  The framing document the context-engineer track reads
  against; names the envelope as the surface security and
  governance both read against.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>

## OWASP Top 10 for LLM Applications 2025 (ch. 02, ex. 01)

- OWASP Gen AI Security Project — *OWASP Top 10 for LLM
  Applications (2025).* The primary reference document for
  LLM01 / 02 / 06 / 07 / 08 and the five entries this module
  does not own. Cite the entry slug and capture date.
  <https://genai.owasp.org/llm-top-10/>
- OWASP Gen AI Security Project — *Previous releases and
  changelog.* Useful for workloads that historically cited
  the 2023 edition and need to map forward.
  <https://genai.owasp.org/>
- OWASP — *OWASP Top 10 for LLM Applications 2025 PDF*
  (downloadable, v2025 / v2.0 released November 18, 2024).
  Pin the PDF SHA256 in `pins.yaml` so the captured citation
  is immutable.
  <https://owasp.github.io/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-v2025.pdf>

## Indirect prompt injection (ch. 03, ex. 02)

- Greshake, Abdelnabi, Mishra, Endres, Holz, Fritz — *Not
  what you've signed up for: Compromising Real-World
  LLM-Integrated Applications with Indirect Prompt
  Injection.* arXiv:2302.12173 (2023). The paper that
  systematised the indirect-injection shift and named the
  four goal categories (passive / active / user-driven /
  hidden) chapter 03 walks.
  <https://arxiv.org/abs/2302.12173>
- Greshake et al. — *AISec '23* proceedings version of the
  above (ACM Workshop on Artificial Intelligence and
  Security 2023). Peer-reviewed version; cite alongside the
  arXiv preprint where venue matters.
  <https://dl.acm.org/doi/10.1145/3605764.3623985>
- Simon Willison — *Prompt injection* archive tag on
  simonwillison.net. The running corpus of real-world
  injections, reproductions, and failure stories referenced
  throughout chapter 03.
  <https://simonwillison.net/tags/prompt-injection/>
- Simon Willison — *Prompt injection attacks against
  GPT-3* (Sept 12, 2022). The original write-up that named
  the attack class.
  <https://simonwillison.net/2022/Sep/12/prompt-injection/>
- Simon Willison — *The dual LLM pattern for building AI
  assistants that can resist prompt injection* (April 2023).
  The architectural-defence reading chapter 04 echoes.
  <https://simonwillison.net/2023/Apr/25/dual-llm-pattern/>

## Trust-tagged context and architectural defences (ch. 04)

- Anthropic — *Prompt engineering* documentation, in
  particular use of XML tags to structure prompt content.
  Reference for the XML-tagged envelope the chapter-04
  implementation uses.
  <https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags>
- Anthropic — *Tool use* documentation. Reference for the
  tool-call shape the chapter-04 orchestrator gates.
  <https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview>
- OpenAI — *Function calling and other API updates.*
  Reference for the equivalent tool-calling shape in an
  OpenAI-based stack.
  <https://platform.openai.com/docs/guides/function-calling>
- Wallace, Xiao, Leike, Weng, Heidecke, Beutel — *The
  Instruction Hierarchy: Training LLMs to Prioritize
  Privileged Instructions.* arXiv:2404.13208 (2024). A
  model-side complement to the envelope-side trust tagging
  chapter 04 installs.
  <https://arxiv.org/abs/2404.13208>

## Red-team benchmarks (ch. 05, ex. 03)

- Debenedetti, Zhang, Balunović, Beurer-Kellner, Fischer,
  Tramèr — *AgentDojo: A Dynamic Environment to Evaluate
  Prompt Injection Attacks and Defenses for LLM Agents.*
  arXiv:2406.13352 (2024); NeurIPS 2024 Datasets and
  Benchmarks.
  <https://arxiv.org/abs/2406.13352>
- AgentDojo — GitHub repository.
  <https://github.com/ethz-spylab/agentdojo>
- Zhan, Liang, Yu, Kailkhura, Chen — *InjecAgent:
  Benchmarking Indirect Prompt Injections in Tool-Integrated
  Large Language Model Agents.* arXiv:2403.02691 (2024); ACL
  Findings 2024.
  <https://arxiv.org/abs/2403.02691>
- InjecAgent — GitHub repository.
  <https://github.com/uiuc-kang-lab/InjecAgent>

## Mod-108 plumbing reused in mod-109 (ch. 05)

- Promptfoo — official documentation (reused for the
  per-PR red-team runner).
  <https://www.promptfoo.dev/docs/intro>
- Arize AI — Phoenix documentation (reused for per-attack
  attribution traces).
  <https://docs.arize.com/phoenix>
- OpenTelemetry — *Semantic conventions for generative AI
  systems.* The span-shape the chapter-05 `injection_present`
  tag extends.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>

## Llama Guard (ch. 06, ex. 04)

- Inan, Upasani, Chi, Rungta, Iyer, Mao, Tontchev, Hu,
  Fuller, Testuggine, Khabsa — *Llama Guard: LLM-based
  Input-Output Safeguard for Human-AI Conversations.*
  arXiv:2312.06674 (2023). The original paper.
  <https://arxiv.org/abs/2312.06674>
- Meta — *Llama Guard 4* model card (current release at
  authoring time: 12B parameters, natively multimodal,
  aligned to the MLCommons hazards taxonomy). Verify the
  current version at capture date — multiple generations
  have shipped and the taxonomy has evolved.
  <https://huggingface.co/meta-llama/Llama-Guard-4-12B>
- Meta — Llama Guard repository / usage examples.
  <https://github.com/meta-llama/PurpleLlama>

## NeMo Guardrails (ch. 06, ex. 04)

- NVIDIA — *NeMo Guardrails* documentation.
  <https://docs.nvidia.com/nemo/guardrails/latest/index.html>
- NVIDIA — NeMo Guardrails GitHub repository.
  <https://github.com/NVIDIA/NeMo-Guardrails>
- NVIDIA — *Colang* language reference. The DSL the
  chapter-06 rails are written in. Colang 1.0 is the
  indentation-based syntax used in most existing configs;
  Colang 2.0 is a Python-like redesign. Both the 1.0 and
  2.x runtimes are deprecated as of NeMo Guardrails 0.25.0
  with removal targeted no earlier than 0.27.0 — pin the
  NeMo Guardrails version and re-check at capture date.
  <https://docs.nvidia.com/nemo/guardrails/configure-guardrails/colang>
- Rebedea, Dinu, Sreedhar, Parisien, Cohen — *NeMo
  Guardrails: A Toolkit for Controllable and Safe LLM
  Applications with Programmable Rails.* arXiv:2310.10501
  (2023). The paper introducing the framework.
  <https://arxiv.org/abs/2310.10501>

## Guardrails AI (ch. 06, ex. 04)

- Guardrails AI — official documentation.
  <https://www.guardrailsai.com/docs>
- Guardrails AI — GitHub repository.
  <https://github.com/guardrails-ai/guardrails>
- Guardrails AI — *Validator Hub*. Catalogue of
  community-contributed validators.
  <https://hub.guardrailsai.com/>

## Microsoft Presidio (ch. 06, ch. 07, ex. 04, ex. 05)

- Microsoft — *Presidio* documentation (SDK, Analyzer,
  Anonymizer, Image Redactor).
  <https://microsoft.github.io/presidio/>
- Microsoft — Presidio GitHub repository.
  <https://github.com/microsoft/presidio>
- Microsoft — Presidio built-in recognisers reference (for
  the per-entity policy table in exercise 05).
  <https://microsoft.github.io/presidio/supported_entities/>
- Microsoft — Presidio custom recogniser authoring guide.
  <https://microsoft.github.io/presidio/analyzer/customizing_analyzer/>

## EU AI Act (ch. 08, ex. 05)

- European Union — *Regulation (EU) 2024/1689* (Artificial
  Intelligence Act). The authoritative text; cite by
  Official Journal reference.
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- Future of Life Institute — *The AI Act Explorer*
  (practical navigation of the published articles). Useful
  for reviewers who want a clickable article structure.
  Not official and not maintained by the European Union —
  the Official Journal text at the eur-lex link above is
  the binding source; cite the Explorer only for
  navigation convenience.
  <https://artificialintelligenceact.eu/the-act/>
- European Commission — Article 10 implementing acts and
  guidance (as they publish through 2025–2027).
  <https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai>

## NIST AI Risk Management Framework (ch. 08, ex. 05)

- NIST — *Artificial Intelligence Risk Management Framework
  (AI RMF 1.0).* NIST AI 100-1 (January 2023). The
  authoritative framework document.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>
- NIST — *AI RMF Playbook* (companion suggested actions per
  sub-category). Useful for mapping mod-109 artefacts to
  MEASURE sub-categories.
  <https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook>
- NIST — *Artificial Intelligence Risk Management Framework:
  Generative Artificial Intelligence Profile.* NIST AI 600-1
  (July 2024). Extends AI RMF 1.0 with gen-AI-specific
  risks and actions.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- NIST — AI Resource Center (AIRC). Central portal for
  AI RMF resources, crosswalks, and updates.
  <https://airc.nist.gov/>

## NIST AI 100-2 adversarial-ML taxonomy (ch. 08, ex. 03)

- NIST — *Adversarial Machine Learning: A Taxonomy and
  Terminology of Attacks and Mitigations.* NIST AI
  100-2e2025 (second expanded edition), published
  March 24, 2025. Re-check for subsequent revisions on
  irregular cycles.
  <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>
- Vassilev, Oprea, Fordyce, Anderson — reference authors on
  the NIST AI 100-2 document series. Verify authors list
  against the current revision's cover page.

## Related model-safety and alignment context (background)

Background reading for the agentic-safety / model-safety
deferrals (ch. 09). Not implemented by a context engineer;
useful vocabulary.

- Anthropic — *Responsible Scaling Policy*. Reference for
  how a frontier-model operator frames safety-case
  obligations at deployment.
  <https://www.anthropic.com/responsible-scaling-policy>
- Anthropic — *Claude Constitution* writeup. Background on
  constitutional AI as a model-side safety approach.
  <https://www.anthropic.com/news/claudes-constitution>
- UK AI Safety Institute — publications on evaluation and
  safety-case methodology.
  <https://www.aisi.gov.uk/>

## Tooling

- `agentdojo` — pip package for the red-team benchmark.
  `pip install agentdojo`.
  <https://pypi.org/project/agentdojo/>
- `nemoguardrails` — pip package for NeMo Guardrails.
  `pip install nemoguardrails`.
  <https://pypi.org/project/nemoguardrails/>
- `guardrails-ai` — pip package.
  `pip install guardrails-ai`.
  <https://pypi.org/project/guardrails-ai/>
- `presidio-analyzer` + `presidio-anonymizer` — pip
  packages.
  `pip install presidio-analyzer presidio-anonymizer`.
  <https://pypi.org/project/presidio-analyzer/>
  <https://pypi.org/project/presidio-anonymizer/>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/`
  — the twelve-slot inventory this module's OWASP map
  reads against.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the
  typed assembler that sets the chapter-04 trust tag.
- `../mod-103-retrieval-into-context/` — the retrieval
  surface the chapter-07 provenance tag attaches to.
- `../mod-104-memory-and-state/` — the memory tiers the
  chapter-07 writeback policy acts on.
- `../mod-105-tool-definitions-and-mcp-context/` — the
  tool-def slot chapter-04 least-privilege acts on.
- `../mod-106-prompt-caching-and-context-economics/` — the
  budget sheet chapter-06's guardrail-call cost reads
  against.
- `../mod-107-window-management-and-compression/` — the
  long-context primitives the chapter-05 harnesses
  pressure-test against.
- `../mod-108-context-evaluation-and-attribution/` — the
  Promptfoo + Phoenix plumbing chapter-05 reuses.
- `../mod-110-context-for-agents-and-workflows/` — the
  trajectory-level extension of the chapter-04 trust-tag
  defence and the chapter-07 audit shape.
- `../mod-111-context-observability-and-replay/` — the
  observability + replay posture that consumes the
  chapter-07 audit-trail shape.
- `../mod-112-context-program-and-cross-functional-collaboration/`
  — the design-review template that consumes the chapter-08
  cross-reference table and chapter-05 ASR report.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage
  map.

## External peer tracks (linked out)

- `ai-risk-engineer-learning` — peer track at level 25
  (Governance family); owns the mature red-team programme,
  risk register, bias-audit coordination, and regulatory
  engagement with counsel. Primary chapter-09 handoff.
  <https://github.com/ai-governance-curriculum/ai-risk-engineer-learning>
- The AI infrastructure / ML security track (level 35)
  owns the platform-scale defences the context engineer
  routes to — index isolation, serving-stack security,
  model-extraction defence, supply-chain security. At
  authoring time this material lives in the
  `security-learning` repository below rather than a
  separate `ai-infra-security-learning` slug; re-check the
  org structure at capture date.
- `security-learning` — adjacent track at level 35 (the
  AI/ML Security & Governance Engineer track) that covers
  broader ML-infrastructure, model, and compliance security
  topics the context engineer routes to.
  <https://github.com/ai-governance-curriculum/security-learning>
- `agentic-safety-engineer-learning` — downstream track at
  level 40; owns frontier-agent context-safety methodology,
  trajectory-level safety analysis, high-stakes autonomy
  safety cases. Chapter-09 downstream handoff.
  <https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning>
- `ai-eval-engineer-learning` — peer track at level 30;
  owns judge calibration, eval drift, online eval. Mod-109
  reads against this track for ASR-related eval-methodology
  claims (chapter 05 noise band, chapter 06 FP measurement).
  <https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning>
- `rag-engineer-learning` — peer track at level 30; the
  retrieval pipeline whose provenance tag chapter 07
  requires.
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
