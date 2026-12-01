# Resources for mod-108-context-evaluation-and-attribution

Primary documentation, papers, and tooling for the topics
covered in mod-108. Curated primary sources only — no
second-hand summaries. Benchmark leaderboards, provider docs,
and OSS harness versions drift; cite the live page with capture
date when authoring a deliverable.

## Framing (ch. 01)

- Anthropic — *Effective context engineering for AI agents.*
  The framing document the context-engineer track reads
  against; names evaluation and attribution as
  context-engineering responsibilities.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- OpenAI — *Prompt engineering best practices.* Reference for
  the application-layer prompt / envelope evaluation posture.
  <https://platform.openai.com/docs/guides/prompt-engineering>

## Ragas — the context-shaped metric set (ch. 02, ex. 01)

- Es, James, Espinosa Anke, Schockaert — *RAGAs: Automated
  Evaluation of Retrieval Augmented Generation.* arXiv:
  2309.15217 (2023). The paper that introduced the metric
  framework Ragas implements.
  <https://arxiv.org/abs/2309.15217>
- Ragas — official documentation.
  <https://docs.ragas.io/>
- Ragas — GitHub repository (reference implementation of
  context precision, context recall, faithfulness, context
  sufficiency, and more).
  <https://github.com/explodinggradients/ragas>
- Ragas — metrics reference (per-metric definition, inputs,
  score range). Pin the version you use; schemas changed
  between v0.1 and v0.2.
  <https://docs.ragas.io/en/stable/concepts/metrics/>

## Promptfoo — envelope variant sweeps (ch. 03, ex. 03)

- Promptfoo — official documentation (config shape,
  providers, prompts, tests, assertions).
  <https://www.promptfoo.dev/docs/intro>
- Promptfoo — assertion reference (equals / contains / regex /
  latency / python / javascript / llm-rubric / factuality /
  similar / is-json / is-valid-json-schema / moderation).
  <https://www.promptfoo.dev/docs/configuration/expected-outputs/>
- Promptfoo — provider reference (Anthropic, OpenAI, Google,
  local / Ollama, HuggingFace, custom). Verify the current
  provider id shape at capture date.
  <https://www.promptfoo.dev/docs/providers/>
- Promptfoo — GitHub repository (CLI, test harness,
  integrations).
  <https://github.com/promptfoo/promptfoo>

## Needle-In-A-Haystack (ch. 04, ex. 02)

- Greg Kamradt — *LLMTest_NeedleInAHaystack*. The canonical
  position-swept needle protocol the exercise is modelled on.
  <https://github.com/gkamradt/LLMTest_NeedleInAHaystack>
- Kamradt — *Pressure testing GPT-4's 128K context window*
  (original NIAH write-up).
  <https://x.com/GregKamradt/status/1722386725635580292>
- `nelsonjchen/lost-in-the-middle-explorer` — community
  reproduction of Liu et al. that is often a cleaner starter
  for a NIAH-shaped exercise than Kamradt's original.
  <https://github.com/nelsonjchen/lost-in-the-middle-explorer>

## RULER (ch. 04, ex. 02)

- Hsieh, Nassar, Bai, Yang, Lee, Zhao, Saxena, Rohini, Wang,
  Vosoughi — *RULER: What's the Real Context Size of Your
  Long-Context Language Models?* arXiv:2404.06654 (2024).
  <https://arxiv.org/abs/2404.06654>
- NVIDIA — RULER repository (the thirteen synthetic tasks,
  scoring scripts, leaderboard).
  <https://github.com/NVIDIA/RULER>

## LongBench (ch. 04, ex. 02)

- Bai, Lv, Zhang, Lyu, Tang, Huang, Du, Liu, Zeng, Hou, Dong,
  Tang, Li — *LongBench: A Bilingual, Multitask Benchmark for
  Long Context Understanding.* arXiv:2308.14508 (2023).
  <https://arxiv.org/abs/2308.14508>
- THUDM — LongBench repository (tasks, loaders, evaluation
  scripts).
  <https://github.com/THUDM/LongBench>
- Bai, Tu, Tao, Du, Lv, Zhang, Qi, Xie, Liu, Li, Ding, Lv,
  Wang, Yu, Zhang, Li, Dong, Tang — *LongBench v2: Towards
  Deeper Understanding and Reasoning on Realistic
  Long-context Multitasks.* arXiv:2412.15204 (2024). The v2
  revision with harder tasks; use when the workload sits at
  the longer end.
  <https://arxiv.org/abs/2412.15204>

## Lost-in-the-middle (background on ch. 04)

- Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang —
  *Lost in the Middle: How Language Models Use Long Contexts.*
  arXiv:2307.03172 (2023). Cited for the U-shape that the
  pressure tests measure against.
  <https://arxiv.org/abs/2307.03172>

## Arize Phoenix — attribution and tracing (ch. 05, ex. 04)

- Arize AI — Phoenix documentation.
  <https://docs.arize.com/phoenix>
- Arize AI — Phoenix GitHub repository.
  <https://github.com/Arize-ai/phoenix>
- Arize AI — *OpenTelemetry instrumentation for LLM
  applications* (the `openinference` instrumentation libraries
  that produce OTel-shaped spans compatible with Phoenix,
  LangSmith, Langfuse).
  <https://github.com/Arize-ai/openinference>
- Arize AI — Phoenix evaluators (Ragas integration, LLM-as-
  judge wrappers).
  <https://docs.arize.com/phoenix/evaluation/evaluators>

## OpenTelemetry GenAI semantic conventions (ch. 05)

- OpenTelemetry — *Semantic conventions for generative AI
  systems.* The span names and attribute keys the mod-108
  slot-tag schema extends.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- OpenTelemetry — specification repository (verify the
  stable version at capture date; the GenAI conventions are
  still stabilising).
  <https://github.com/open-telemetry/semantic-conventions/tree/main/model/gen-ai>

## Adjacent LLM-observability stacks (ch. 05 alternatives)

Not the mod-108 reference, but a context engineer should know
they exist and share the OTel shape:

- LangSmith — tracing, evaluation, dataset management.
  <https://docs.smith.langchain.com/>
- Langfuse — open-source LLM observability.
  <https://langfuse.com/docs>
- Weights & Biases — Weave (LLM tracing + eval).
  <https://weave-docs.wandb.ai/>

## Eval-gated CI, delta thresholds (ch. 06, ex. 05)

- GitHub — Actions documentation (`paths` filter, `cache`
  action, `concurrency`, custom outputs).
  <https://docs.github.com/en/actions>
- GitHub — `actions/cache` reference (keying on content
  hash).
  <https://github.com/actions/cache>
- `marocchino/sticky-pull-request-comment` — the sticky-
  comment action the reference workflow uses.
  <https://github.com/marocchino/sticky-pull-request-comment>
- Promptfoo — *CI/CD* integration docs (reference patterns
  for wiring Promptfoo into GHA / GLCI / etc.).
  <https://www.promptfoo.dev/docs/integrations/ci-cd/>

## Classical eval statistics (ch. 07 handoff to `model-evaluation-engineer`)

Background reading for the statistical methodology that the
peer handoff covers. Not implemented by a context engineer; a
context engineer should recognise the techniques by name.

- Cohen — *A Coefficient of Agreement for Nominal Scales.*
  Educational and Psychological Measurement 20 (1), 37–46.
  (1960). The original kappa coefficient paper.
  <https://doi.org/10.1177/001316446002000104>
- Fleiss — *Measuring nominal scale agreement among many
  raters.* Psychological Bulletin 76 (5), 378–382. (1971).
  Kappa for more than two raters.
  <https://doi.org/10.1037/h0031619>
- Efron, Tibshirani — *An Introduction to the Bootstrap.*
  Chapman & Hall, 1993. The reference text for bootstrap
  confidence intervals.
- Dror, Baumer, Shlomov, Reichart — *The Hitchhiker's Guide
  to Testing Statistical Significance in Natural Language
  Processing.* ACL 2018. Significance testing in NLP eval
  contexts.
  <https://aclanthology.org/P18-1128/>

## LLM-as-judge methodology (ch. 02 judge-choice + ch. 07 handoff)

- Zheng, Chiang, Sheng, Zhuang, Wu, Zhuang, Lin, Li, Li,
  Xing, Zhang, Gonzalez, Stoica — *Judging LLM-as-a-Judge
  with MT-Bench and Chatbot Arena.* arXiv:2306.05685 (2023).
  The reference paper on LLM-judging.
  <https://arxiv.org/abs/2306.05685>
- Dubois, Galambosi, Liang, Hashimoto — *Length-Controlled
  AlpacaEval: A Simple Way to Debias Automatic Evaluators.*
  arXiv:2404.04475 (2024). Bias-correction for LLM-judges.
  <https://arxiv.org/abs/2404.04475>
- Thakur, Parikh, Mukherjee, Faisal, Agarwal — *Judging the
  Judges: A Systematic Investigation of Position Bias in
  Pairwise Comparative Assessments by LLMs.* arXiv:
  2406.07791 (2024). The failure modes an `ai-eval-engineer`
  peer calibrates away.
  <https://arxiv.org/abs/2406.07791>

## Model-level benchmarks (deferral target, ch. 07)

Background for the `model-evaluation-engineer` peer handoff.
Do not reuse these as mod-108 deliverables.

- Liang, Bommasani, Lee, et al. — *Holistic Evaluation of
  Language Models (HELM).* arXiv:2211.09110 (2022).
  <https://arxiv.org/abs/2211.09110>
- Hendrycks, Burns, Basart, et al. — *Measuring Massive
  Multitask Language Understanding (MMLU).* arXiv:
  2009.03300 (2020).
  <https://arxiv.org/abs/2009.03300>
- Chiang, Zheng, Sheng, et al. — *Chatbot Arena: An Open
  Platform for Evaluating LLMs by Human Preference.* arXiv:
  2403.04132 (2024).
  <https://arxiv.org/abs/2403.04132>

## Tooling

- `ragas` — pip package implementing the metric suite
  (`pip install ragas`).
  <https://pypi.org/project/ragas/>
- `promptfoo` — npm package implementing the sweep harness
  (`npm install -g promptfoo`).
  <https://www.npmjs.com/package/promptfoo>
- `arize-phoenix` — pip package for the local Phoenix app
  (`pip install arize-phoenix`).
  <https://pypi.org/project/arize-phoenix/>
- `openinference-instrumentation-*` — pip packages for OTel
  instrumentation of common LLM SDKs (OpenAI, Anthropic,
  LlamaIndex, LangChain, etc.).
  <https://github.com/Arize-ai/openinference/tree/main/python/instrumentation>
- `opentelemetry-sdk` — the Python OTel SDK the slot-tag
  schema is set on.
  <https://opentelemetry.io/docs/languages/python/>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/`
  — the twelve-slot inventory this module's metric and
  attribution schema reads against.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the
  typed assembler the slot-tag schema is installed into.
- `../mod-103-retrieval-into-context/` — the retrieval slot
  ch. 02's context precision / recall measures.
- `../mod-104-memory-and-state/` — the memory tiers the
  attribution schema needs `tier`-aware item ids for.
- `../mod-105-tool-definitions-and-mcp-context/` — the
  tool-def slot whose version drift ch. 05 attributes.
- `../mod-106-prompt-caching-and-context-economics/` — the
  budget sheet ch. 06's latency + token thresholds reference.
- `../mod-107-window-management-and-compression/` — the
  long-context primitives ch. 04's pressure tests measure
  against.
- `../mod-109-context-security-and-governance/` — the
  security-shaped eval that reuses mod-108's Promptfoo +
  Phoenix plumbing.
- `../mod-110-context-for-agents-and-workflows/` — the
  agent-trajectory eval that extends mod-108's slot-tag
  schema across turns.
- `../mod-111-context-observability-and-replay/` — the full
  observability + replay posture mod-108's attribution
  traces feed into.
- `../mod-112-context-program-and-cross-functional-collaboration/`
  — the design-review template that consumes mod-108's
  thresholds and override log as artefacts.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage
  map.

## External peer tracks (linked out)

- `ai-eval-engineer-learning` — peer track at level 30; owns
  application-layer eval methodology (judge calibration,
  dataset lifecycle, online eval, drift detection). The
  ch. 07 primary handoff.
  <https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning>
- `model-evaluation-engineer-learning` — peer track at
  level 30 (ML Engineering family); owns statistical
  methodology (kappa, bootstrap CIs, power analysis,
  benchmark comparison statistics). The ch. 07 secondary
  handoff.
  <!-- needs-research: confirm the exact track slug / URL for
  `model-evaluation-engineer-learning` in the
  ml-engineering-curriculum org space. -->
- `rag-engineer-learning` — peer track at level 30; the
  retrieval pipeline whose output ch. 02's context precision
  and recall measure.
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
- `prompt-engineer-learning` — lower, Workforce family;
  prompt-text sweeps live there, not in mod-108.
  <https://github.com/ai-workforce-curriculum/prompt-engineer-learning>
- `ai-risk-engineer-learning` — peer track at level 25
  (Governance family); the red-team / security-eval seam
  mod-109 picks up.
  <https://github.com/ai-governance-curriculum/ai-risk-engineer-learning>
