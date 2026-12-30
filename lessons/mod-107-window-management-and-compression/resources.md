# Resources for mod-107-window-management-and-compression

Primary documentation, papers, and tooling for the topics
covered in mod-107. Curated primary sources only — no
second-hand summaries. Benchmark leaderboards and provider
docs drift; cite the live page with capture date when
authoring a deliverable.

## Framing

- Anthropic — *Effective context engineering for AI agents.*
  The framing document the context-engineer track reads
  against; names long-context layout and compression as
  context-engineering responsibilities.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>

## Lost in the Middle and the dead-zone (ch. 01, ex. 01)

- Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang —
  *Lost in the Middle: How Language Models Use Long Contexts.*
  arXiv:2307.03172 (2023). The seminal U-shape result the
  module stands on.
  <https://arxiv.org/abs/2307.03172>
- `nelsonjchen/lost-in-the-middle-explorer` — community
  reproduction of the Liu et al. experiment; useful starter
  code for exercise 01.
  <https://github.com/nelsonjchen/lost-in-the-middle-explorer>
- Greg Kamradt — *Needle in a Haystack* reproducible test
  suite; the position-swept-needle protocol exercise 01 is
  modelled after.
  <https://github.com/gkamradt/LLMTest_NeedleInAHaystack>

## RULER (ch. 01)

- Hsieh, Nassar, Bai, Yang, Lee, Zhao, Saxena, Rohini, Wang,
  Vosoughi — *RULER: What's the Real Context Size of Your
  Long-Context Language Models?* arXiv:2404.06654 (2024).
  <https://arxiv.org/abs/2404.06654>
- NVIDIA — RULER repository (the thirteen synthetic tasks,
  scoring scripts, leaderboard).
  <https://github.com/NVIDIA/RULER>

## LongBench (ch. 01)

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
  revision with harder tasks.
  <https://arxiv.org/abs/2412.15204>

## Sliding windows, ladders, recursive summarisation (ch. 02)

- Wu, Ouyang, Ziegler, Stiennon, Lowe, Leike, Christiano —
  *Recursively Summarizing Books with Human Feedback.*
  arXiv:2109.10862 (2021). The foundational recursive-
  summarisation paper the chapter 02 primitive is descended
  from.
  <https://arxiv.org/abs/2109.10862>
- LangChain — *Memory types* documentation
  (`ConversationBufferWindowMemory`,
  `ConversationSummaryBufferMemory`,
  `ConversationSummaryMemory`). Reference implementations of
  the primitives in chapter 02.
  <https://python.langchain.com/docs/modules/memory/types/>
- LlamaIndex — *Chat engine memory* documentation; the
  `ChatMemoryBuffer` + summariser pattern.
  <https://docs.llamaindex.ai/en/stable/module_guides/deploying/chat_engines/>

## Map-reduce over long documents (ch. 03)

- LangChain — *Summarize* chain; the three chain types
  (`stuff`, `map_reduce`, `refine`) are the chapter-03
  taxonomy named concretely.
  <https://python.langchain.com/docs/tutorials/summarization/>
- LlamaIndex — *Response synthesizers* (`refine`,
  `tree_summarize`, `compact`) — alternative packaging of
  the same primitives.
  <https://docs.llamaindex.ai/en/stable/module_guides/querying/response_synthesizers/>
- Chang, Mortaheb, Agrawal, Marcus, Li — *BooookScore: A
  systematic exploration of book-length summarization in the
  era of LLMs.* arXiv:2310.00785 (2023). Empirical study of
  summarisation chains over very long documents.
  <https://arxiv.org/abs/2310.00785>

## LLMLingua / LongLLMLingua / LLMLingua-2 (ch. 04)

- Jiang, Wu, Lin, Yang, Qiu, Mao, Bennett — *LLMLingua:
  Compressing Prompts for Accelerated Inference of Large
  Language Models.* arXiv:2310.05736 (2023).
  <https://arxiv.org/abs/2310.05736>
- Jiang, Wu, Luo, Li, Lin, Yang, Qiu — *LongLLMLingua:
  Accelerating and Enhancing LLMs in Long Context Scenarios
  via Prompt Compression.* arXiv:2310.06839 (2023).
  <https://arxiv.org/abs/2310.06839>
- Pan, Wu, Jiang, Zhao, Tian, Lin, Dreyer, Yang — *LLMLingua-2:
  Data Distillation for Efficient and Faithful Task-Agnostic
  Prompt Compression.* arXiv:2403.12968 (2024).
  <https://arxiv.org/abs/2403.12968>
- Microsoft — LLMLingua repository (reference implementation
  of all three variants; `pip install llmlingua`).
  <https://github.com/microsoft/LLMLingua>

## Provider long-context layouts (ch. 05)

### Anthropic Claude

- Anthropic — *Long-context prompting tips* (the recommended
  `<documents>` / `<question>` layout; citation scaffold).
  <https://docs.anthropic.com/en/docs/build-with-claude/long-context-tips>
- Anthropic — Messages API reference
  (`cache_control`, structured content blocks, `usage`
  fields).
  <https://docs.anthropic.com/en/api/messages>
- Anthropic — *Prompt caching with Claude* (ch. 05 reads
  the cache mechanics from mod-106 and ch. 05's layout from
  here).
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>
- Anthropic — Models page (verify current flagship model
  ids and advertised context sizes).
  <https://docs.anthropic.com/en/docs/about-claude/models>

### OpenAI GPT

- OpenAI — *Prompt caching* reference (automatic caching,
  minimum prompt size, `prompt_cache_key`).
  <https://platform.openai.com/docs/guides/prompt-caching>
- OpenAI — Responses API reference (current recommended
  surface).
  <https://platform.openai.com/docs/api-reference/responses>
- OpenAI — Models page (verify current flagship model ids
  and context sizes).
  <https://platform.openai.com/docs/models>

### Google Gemini

- Google — *Long context* guide (the 1M+ token regime,
  recommended layout, caveats).
  <https://ai.google.dev/gemini-api/docs/long-context>
- Google — *Context caching with the Gemini API* (the
  `cachedContents` resource mod-106 ch. 01 cites).
  <https://ai.google.dev/gemini-api/docs/caching>
- Google — Gemini API `cachedContents` reference.
  <https://ai.google.dev/api/caching>
- Google — Gemini models page (verify current flagship model
  ids and advertised context sizes).
  <https://ai.google.dev/gemini-api/docs/models>

## Many-shot ICL vs. fine-tuning (ch. 06)

- Agarwal, Singh, Zhang, Bohnet, Rosias, Chan, Anand, Abbas,
  Nova, Co-Reyes, Chu, Behbahani, Faust, Larochelle —
  *Many-Shot In-Context Learning.* arXiv:2404.11018 (2024).
  The paper chapter 06 reads at depth.
  <https://arxiv.org/abs/2404.11018>
- Brown, Mann, Ryder, Subbiah, Kaplan, Dhariwal, Neelakantan,
  Shyam, Sastry, Askell, et al. — *Language Models are
  Few-Shot Learners.* arXiv:2005.14165 (2020). The original
  few-shot ICL paper many-shot extends.
  <https://arxiv.org/abs/2005.14165>
- Bertsch, Ivgi, Alon, Berant, Gormley, Neubig — *In-Context
  Learning with Long-Context Models: An In-Depth Exploration.*
  arXiv:2405.00200 (2024). Follow-up on many-shot behaviour
  across model families.
  <https://arxiv.org/abs/2405.00200>

## Frontier long-context architecture (deferral target, ch. 07)

Read as *background on what is deferred*, not as
context-engineer craft.

- Su, Lu, Pan, Murtadha, Wen, Liu — *RoFormer: Enhanced
  Transformer with Rotary Position Embedding.* arXiv:
  2104.09864 (2021). RoPE, the positional encoding most
  frontier long-context work modifies.
  <https://arxiv.org/abs/2104.09864>
- Peng, Quesnelle, Fan, Shippole — *YaRN: Efficient Context
  Window Extension of Large Language Models.* arXiv:
  2309.00071 (2023). The positional-encoding extension
  technique chapter 07 defers to the ML tracks.
  <https://arxiv.org/abs/2309.00071>
- Liu, Hu, Qian, Lu, Ma, Zhuang, Tang, Chen, Chen — *LongRoPE:
  Extending LLM Context Window Beyond 2 Million Tokens.*
  arXiv:2402.13753 (2024).
  <https://arxiv.org/abs/2402.13753>
- Chen, Wong, Chen, Tian — *Extending Context Window of Large
  Language Models via Positional Interpolation.* arXiv:
  2306.15595 (2023).
  <https://arxiv.org/abs/2306.15595>
- Liu, Yan, Abbeel — *Ring Attention with Blockwise
  Transformers for Near-Infinite Context.* arXiv:
  2310.01889 (2023). The ring-attention serving-side depth
  mod-107 defers.
  <https://arxiv.org/abs/2310.01889>
- Munkhdalai, Faruqui, Gopal — *Leave No Context Behind:
  Efficient Infinite Context Transformers with
  Infini-attention.* arXiv:2404.07143 (2024).
  <https://arxiv.org/abs/2404.07143>
- Dao, Fu, Ermon, Rudra, Ré — *FlashAttention: Fast and
  Memory-Efficient Exact Attention with IO-Awareness.*
  arXiv:2205.14135 (2022).
  <https://arxiv.org/abs/2205.14135>
- Dao — *FlashAttention-2: Faster Attention with Better
  Parallelism and Work Partitioning.* arXiv:2307.08691
  (2023).
  <https://arxiv.org/abs/2307.08691>

## Serving-stack long-context (deferral target, ch. 07)

Background on the serving-engine depth mod-106 ch. 05 is the
primary deferral venue for; mod-107 adds the long-context
dimension.

- Kwon, Li, Zhuang, Sheng, Zheng, Yu, Gonzalez, Zhang, Stoica
  — *Efficient Memory Management for Large Language Model
  Serving with PagedAttention.* arXiv:2309.06180 (SOSP 2023).
  vLLM's paged-attention KV cache.
  <https://arxiv.org/abs/2309.06180>
- vLLM — automatic prefix caching and chunked prefill
  documentation (the serving-side long-context primitive).
  <https://docs.vllm.ai/>
- SGLang — *SGLang: Efficient Execution of Structured
  Language Model Programs.* arXiv:2312.07104.
  <https://arxiv.org/abs/2312.07104>

## Tooling

- `tiktoken` — the open-source OpenAI tokenizer. Used in
  exercises for accurate token counting.
  <https://github.com/openai/tiktoken>
- `transformers` tokenizers — used for RULER-style probes and
  for LLMLingua's own scorer.
  <https://huggingface.co/docs/transformers/main_classes/tokenizer>
- `llmlingua` — pip package implementing LLMLingua,
  LongLLMLingua, and LLMLingua-2 (`pip install llmlingua`).
  <https://pypi.org/project/llmlingua/>
- LangChain — text splitters (boundary-aware chunking for
  chapter 03).
  <https://python.langchain.com/docs/modules/data_connection/document_transformers/>
- LlamaIndex — node parsers (alternative chunking stack).
  <https://docs.llamaindex.ai/en/stable/module_guides/loading/node_parsers/>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/`
  — the twelve-slot inventory and long-context framing this
  module reads against.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the
  typed assembler each ladder / map-reduce / compression step
  plugs into.
- `../mod-103-retrieval-into-context/` — the retrieval layer
  whose output chapter 03's map-reduce and chapter 04's
  compression act on.
- `../mod-104-memory-and-state/` — the persistent memory
  layer that holds state the ladder's cold tier *does not*
  (chapter 02 § "What this chapter is not teaching").
- `../mod-105-tool-definitions-and-mcp-context/` — the
  tool-definition block that sits above the ladder and
  below the system preamble.
- `../mod-106-prompt-caching-and-context-economics/` — the
  cache boundary every mod-107 primitive respects.
- `../mod-108-context-evaluation-and-attribution/` — the
  eval harness that validates every mod-107 deliverable at
  depth.
- `../mod-109-context-security-and-governance/` — the
  injection surface over compressed and cached long
  contexts.
- `../mod-110-context-for-agents-and-workflows/` — long-
  context behaviour inside the agent loop.
- `../mod-111-context-observability-and-replay/` — consumes
  mod-107's ladder budgets, chunker configs, compression
  ratios, and ICL `K` values as trace spans.
- `../mod-112-context-program-and-cross-functional-collaboration/`
  — long-context cost at program scope.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage
  map.

## External peer tracks (linked out)

- `fine-tuning-engineer-learning` — peer track at level 30;
  chapter 06's fine-tune routing destination; co-signs
  exercise 05's decision memo.
  <https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning>
- `ai-infra-inference-engineer-learning` — peer track at
  level 30; the cooperation contract from mod-106 chapter 05
  carries into mod-107 for long-context serving-side
  questions.
  <https://github.com/ai-infra-curriculum/ai-infra-inference-engineer-learning>
- `ai-eval-engineer-learning` — peer track at level 30; the
  methodology peer for the task-shape quality probes
  chapters 01–06 reference and mod-108 formalises.
  <https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning>
- `rag-engineer-learning` — peer track at level 30; the
  retrieval stack whose output chapter 03's map-reduce and
  chapter 04's compression act on.
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
- `senior-ml-engineer-learning` / `principal-ml-engineer-learning`
  — the frontier long-context architecture research deferral
  target (YaRN, LongRoPE, ring attention, positional encoding
  changes).
  <https://github.com/ml-engineering-curriculum/senior-ml-engineer-learning>
  <https://github.com/ml-engineering-curriculum/principal-ml-engineer-learning>
