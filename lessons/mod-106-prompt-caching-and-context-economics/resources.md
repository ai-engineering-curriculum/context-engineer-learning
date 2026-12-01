# Resources for mod-106-prompt-caching-and-context-economics

Primary documentation and specs for the topics covered in mod-106.
Curated reading and tooling links only — no second-hand summaries.
Where the live doc version matters (pricing, cache multipliers,
minimum prefix sizes, model ids), the URL points at the vendor's
live page; verify before you ship.

## Framing

- Anthropic — *Effective context engineering for AI agents.* Names
  cache layout and token budgeting as a context-engineering
  surface explicitly.
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Anthropic — *Prompt caching cookbook* (practical patterns and
  the write-vs-read economics).
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>

## Anthropic — `cache_control`, 5-min / 1-hour TTLs (ch. 01, 02)

- Anthropic — *Prompt caching with Claude* (authoritative reference
  for `cache_control`, breakpoints, TTLs, and the `usage` fields).
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>
- Anthropic — Messages API reference (where `cache_control`,
  `cache_creation_input_tokens`, and `cache_read_input_tokens`
  are defined).
  <https://docs.anthropic.com/en/api/messages>
- Anthropic — Token counting endpoint reference.
  <https://docs.anthropic.com/en/docs/build-with-claude/token-counting>
- Anthropic — Pricing page (verify current cache-write / cache-read
  multipliers per model family and TTL tier).
  <https://www.anthropic.com/pricing>
- Anthropic — Models page (verify current model ids; they move).
  <https://docs.anthropic.com/en/docs/about-claude/models>

## OpenAI — automatic prompt caching (ch. 01, 02)

- OpenAI — *Prompt caching* reference (automatic behaviour,
  minimum prompt size, `prompt_cache_key`, and
  `prompt_tokens_details.cached_tokens`).
  <https://platform.openai.com/docs/guides/prompt-caching>
- OpenAI — Chat Completions API reference (legacy surface, still
  widely used; `usage.prompt_tokens_details`).
  <https://platform.openai.com/docs/api-reference/chat>
- OpenAI — Responses API reference (current recommended surface).
  <https://platform.openai.com/docs/api-reference/responses>
- OpenAI — Pricing page (verify current cache-read discount per
  model family).
  <https://openai.com/api/pricing/>
- OpenAI — *How to count tokens with tiktoken* (the authoritative
  pre-call token-counting recipe, including per-message
  overhead).
  <https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken>
- `tiktoken` — the open-source OpenAI tokenizer.
  <https://github.com/openai/tiktoken>

## Google Gemini — `cachedContents` (ch. 01, 02)

- Google — *Context caching with the Gemini API* (authoritative
  reference for `cachedContents`, TTL, storage cost, cached-input
  pricing).
  <https://ai.google.dev/gemini-api/docs/caching>
- Google — Gemini API `cachedContents` reference.
  <https://ai.google.dev/api/caching>
- Google — `countTokens` method reference.
  <https://ai.google.dev/api/tokens>
- Google — Gemini pricing page (verify per-model cached-input
  pricing, create cost, and per-hour storage pricing).
  <https://ai.google.dev/pricing>
- Google — Gemini models page (verify current model ids and
  per-model minimum cacheable sizes).
  <https://ai.google.dev/gemini-api/docs/models>

## Token counting and budgeting (ch. 03)

- OpenAI cookbook — *How to count tokens with tiktoken* (see above).
- Anthropic token counting endpoint (see above).
- Google Gemini `countTokens` reference (see above).
- `tiktoken` repository and encodings table (`cl100k_base`,
  `o200k_base`, etc.).
  <https://github.com/openai/tiktoken>
- `pricing` — community utility helpers for per-model pricing
  (useful as a reference shape, not as the source of truth; always
  reconcile against the live provider page).
  <https://github.com/AgentOps-AI/tokencost>

## Cost / latency / quality trade-off (ch. 04)

- Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang —
  *Lost in the Middle: How Language Models Use Long Contexts.*
  arXiv:2307.03172 (2023). The seminal result that more context
  is not monotone in quality.
  <https://arxiv.org/abs/2307.03172>
- Hsieh, Nassar, Bai, Yang, Lee, Zhao, Saxena, Rohini, Wang,
  Vosoughi — *RULER: What's the Real Context Size of Your Long-
  Context Language Models?* arXiv:2404.06654. The long-context
  benchmark this track reads at depth in mod-107.
  <https://arxiv.org/abs/2404.06654>
- Bai, Lv, Zhang, Lyu, Tang, Huang, Du, Liu, Zeng, Hou, Dong, Tang,
  Li — *LongBench: A Bilingual, Multitask Benchmark for Long
  Context Understanding.* arXiv:2308.14508 (2023). Mod-107 reads
  this; useful background for move 1 (more context) decisions.
  <https://arxiv.org/abs/2308.14508>
- Anthropic — *Building effective agents* (practical trade-off
  guidance on when to use richer context vs. smarter retrieval
  vs. a different model).
  <https://www.anthropic.com/research/building-effective-agents>
- Jiang, Wu, Lin, Yang, Qiu, Mao, Bennett — *LLMLingua: Compressing
  Prompts for Accelerated Inference of Large Language Models.*
  arXiv:2310.05736. Background on the compression move mod-107
  picks up at depth.
  <https://arxiv.org/abs/2310.05736>

## Serving / inference stack (ch. 05, defer target)

- vLLM — *Efficient memory management for large language model
  serving with PagedAttention* (Kwon et al., SOSP 2023).
  <https://arxiv.org/abs/2309.06180>
- vLLM — documentation (automatic prefix caching, continuous
  batching, chunked prefill — the KV-cache depth this track
  defers to).
  <https://docs.vllm.ai/>
- Text Generation Inference (TGI) — Hugging Face serving stack.
  <https://huggingface.co/docs/text-generation-inference>
- SGLang — *SGLang: Efficient Execution of Structured Language
  Model Programs.* arXiv:2312.07104 (RadixAttention and prefix
  tree sharing — the serving-side analogue of what mod-106
  engineers on the billable side).
  <https://arxiv.org/abs/2312.07104>
- SGLang — repository and docs.
  <https://github.com/sgl-project/sglang>
- NVIDIA — TensorRT-LLM (production serving framework; KV cache
  reuse via paged attention and prefix caching).
  <https://github.com/NVIDIA/TensorRT-LLM>
- LMDeploy — alternative serving framework with KV cache management.
  <https://github.com/InternLM/lmdeploy>
- Leviathan, Kalman, Matias — *Fast Inference from Transformers
  via Speculative Decoding.* arXiv:2211.17192 (2022, ICML 2023).
  Background on the serving-side latency primitive mod-106 defers.
  <https://arxiv.org/abs/2211.17192>
- Chen, Borgeaud, Irving, Lespiau, Sifre, Jumper — *Accelerating
  Large Language Model Decoding with Speculative Sampling.*
  arXiv:2302.01318 (2023). Companion speculative-decoding
  reference.
  <https://arxiv.org/abs/2302.01318>

## Tokenizer / BPE background (ch. 03)

- Sennrich, Haddow, Birch — *Neural Machine Translation of Rare
  Words with Subword Units.* arXiv:1508.07909 (2015). The original
  BPE paper; the encoding tiktoken implements descends from
  this.
  <https://arxiv.org/abs/1508.07909>
- Kudo, Richardson — *SentencePiece: A simple and language
  independent subword tokenizer and detokenizer for Neural Text
  Processing.* arXiv:1808.06226 (2018). The tokenizer family used
  by Gemini and others.
  <https://arxiv.org/abs/1808.06226>

## Related background reading

- Anthropic — *Context windows and model behaviour* (practical
  guidance from the Anthropic engineering blog; useful for
  chapter-04 "more context" decisions).
  <https://www.anthropic.com/engineering>
- OpenAI — *Model pricing and token usage* overview page.
  <https://platform.openai.com/docs/pricing>
- Google — *Understanding token costs* (Gemini documentation).
  <https://ai.google.dev/pricing>
- *A Survey on Efficient Inference for Large Language Models* —
  Zhou et al., arXiv:2404.14294. Broad background on inference-
  efficiency research (the serving-side counterpart to this
  module). Mod-106 reads this as context for chapter 05's
  deferral.
  <https://arxiv.org/abs/2404.14294>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/` — the
  twelve-slot inventory this module reads against for slot 12.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the typed
  assembler the chapter-02 reorder plugs into.
- `../mod-103-retrieval-into-context/` — slot 6; the retrieval
  bytes this module's ordering rules sit on top of.
- `../mod-104-memory-and-state/` — slot 7; the memory bytes above /
  below the cache boundary matter for chapter-02 rule 1.
- `../mod-105-tool-definitions-and-mcp-context/` — slot 5; the
  tool-block prefix is one of the highest-value cache targets
  (chapter 02 rule 2). The `ToolDefinition.version` field from
  mod-105 chapter 01 is this module's cache invalidation key.
- `../mod-107-window-management-and-compression/` — picks up the
  long-context layout when the reorder still does not fit the
  window; compression trades off against cache boundary
  placement.
- `../mod-108-context-evaluation-and-attribution/` — the eval
  posture that confirms quality held across any chapter-02
  reorder or chapter-04 move.
- `../mod-109-context-security-and-governance/` — the injection
  surface over cached prefixes.
- `../mod-110-context-for-agents-and-workflows/` — agent-loop
  cache behaviour; which scratchpad bytes amortise.
- `../mod-111-context-observability-and-replay/` — the context
  trace schema that consumes the three billable numbers
  instrumented in this module.
- `../mod-112-context-program-and-cross-functional-collaboration/`
  — FinOps and budget governance at program scope.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage map.

## External peer tracks (linked out)

- `ai-infra-inference-engineer-learning` — the peer track at
  level 30 in the Infra family; the deferral target for KV cache,
  batching, speculative decoding, and engine tuning. The
  chapter-05 cooperation contract co-signs with a peer from this
  track (or a peer-equivalent, see exercise 05).
  <https://github.com/ai-infra-curriculum/ai-infra-inference-engineer-learning>
- `rag-engineer-learning` — the peer track at level 30; move 2
  (smarter retrieval) in chapter 04 routes here.
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
- `fine-tuning-engineer-learning` — the peer track at level 30;
  move 3 (fine-tune) in chapter 04 routes here.
  <https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning>
- `ai-infra-ml-platform-learning` — the peer track at level 30 in
  the Infra family; owns the platform surface where the
  context-side instrumentation from exercise 02 lands.
  <https://github.com/ai-infra-curriculum/ai-infra-ml-platform-learning>
- `ai-eval-engineer-learning` — the peer track at level 30;
  methodology depth for the quality signal cited in exercises 02
  and 04.
  <https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning>
