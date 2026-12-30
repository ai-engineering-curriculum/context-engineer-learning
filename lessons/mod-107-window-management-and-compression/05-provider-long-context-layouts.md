# Provider Long-Context Layouts — Claude, GPT, Gemini

## Motivation

Chapters 02 through 04 named three families of pruning primitives.
Chapter 05 asks the orthogonal question: **given the pruned
envelope, which shape does each provider read best at length?**

The three major providers have advertised different context
ceilings and — more importantly — recommend different layouts for
long inputs. The advertised number is not actionable on its own:

- Claude families — 200k+ token context on the current flagship
  models.
- GPT families — 128k+ on the current flagship models, with some
  variants / endpoints offering more.
- Gemini families — 1M+ on the current flagship models, 2M on
  specific releases.

Treat these as rough minima, not exact ceilings — the live
model-card / docs pages are the authoritative source and the
numbers move with every release: Anthropic
(<https://platform.claude.com/docs/en/about-claude/models/overview>),
OpenAI (<https://platform.openai.com/docs/models>), Google
(<https://ai.google.dev/gemini-api/docs/models>). Read the
current model-card before pricing or sizing a workload.

Chapter 01 has already narrowed the useful reading of those
numbers from "how much can I put in" to "how much will the model
actually read at this task shape". This chapter adds the second
narrowing: **where in the prompt the provider wants the structure.**

Three claims to internalise before the per-provider walk-through:

1. **Each provider has a canonical envelope layout its docs lean
   into.** Anthropic recommends system / documents / query;
   OpenAI's prompt caching rewards stable-prefix-first;
   Gemini's `cachedContents` + user-turn split is explicit.
2. **The layout the provider recommends matches what its tooling
   is optimised for.** On Anthropic, `cache_control`
   breakpoints align with the recommended envelope. On Gemini,
   `cachedContents` lives above the per-call turn. Fighting the
   layout costs cache, latency, and sometimes quality.
3. **No provider recommends "paste the whole document into the
   user turn."** Even the 1M-token Gemini layout has an
   above-the-turn structure for the long content.

## Anthropic Claude — system → documents → query

Anthropic's long-context guidance (see `resources.md` for the
current URL) names an explicit three-slot layout for retrieval /
long-context work:

```
system:
    <stable instructions, role, output format, style guides>

messages[*].content:
    <documents>
        <document index="1">
            <source>...</source>
            <document_content>...</document_content>
        </document>
        <document index="2">...</document>
        ...
    </documents>
    <question>
        ...the user's query...
    </question>
```

Four design decisions baked into that shape:

- **Documents above the query, both inside the `user` role.**
  The user turn carries *both* the long content and the question.
  The question sits at the *end* — chapter 01's lost-in-the-
  middle result predicts this placement will outperform
  "question first".
- **XML-ish tags around each block.** Anthropic's models are
  trained to recognise semantic boundaries at tags like
  `<document>`, `<document_content>`, `<question>`, `<example>`.
  The tags are not magic — they are prompt structure the model
  reads reliably. Chapter 01's task-shape sensitivity is
  partially mitigated by making the structure explicit.
- **`cache_control` breakpoints at the end of each stable
  block.** The system block is one breakpoint; the documents
  block (if stable across calls) is another; a per-conversation
  preamble a third. Mod-106 chapter 01 covers the mechanics.
- **Tools block goes *after* system, *before* messages.** The
  Messages API serialises `system → tools → messages` in that
  order; tool definitions are naturally part of the stable
  prefix (mod-105).

### What the layout earns on Claude at length

- **Needle-at-end benefits.** The question at the end of the
  user turn sits in the attention sweet spot. In Anthropic's own
  long-context eval guidance, layouts that place the question
  near the end consistently beat layouts that place it near the
  top at long contexts.
- **Per-document provenance.** The `<source>` tag per document
  lets the model cite back. Chapter 01's recommendation to cite
  the specific chunk — and mod-103's citation scaffold — line up
  exactly with this structure.
- **Cache compatibility.** The stable blocks (system, tools,
  possibly a shared documents block) are above the volatile
  user turn. Mod-106 chapter 02's rule 1 — long-lived before
  short-lived — is the Anthropic layout as written.

A small canonical example:

```python
import anthropic

client = anthropic.Anthropic()

SYSTEM = """You are a legal-document assistant. Answer only from
the <documents> provided. Cite each claim with <cite index="N"/>.
If the documents do not answer the question, say so."""

DOCUMENTS_XML = "\n".join(
    f"<document index=\"{i}\"><source>{d.source}</source>"
    f"<document_content>{d.text}</document_content></document>"
    for i, d in enumerate(retrieved_documents, start=1)
)

resp = client.messages.create(
    model="claude-sonnet-4-5",   # verify current model id
    max_tokens=1024,
    system=[{"type": "text", "text": SYSTEM,
             "cache_control": {"type": "ephemeral"}}],
    messages=[{"role": "user", "content": [
        {"type": "text",
         "text": f"<documents>\n{DOCUMENTS_XML}\n</documents>",
         "cache_control": {"type": "ephemeral"}},
        {"type": "text",
         "text": f"<question>{user_question}</question>"},
    ]}],
)
```

### Claude anti-patterns at length

- **Question at the top, documents below.** Puts the question in
  the attention-depressed zone and the documents in the
  high-attention tail. Costs both quality and cache.
- **Documents not tagged.** The model has to infer boundaries
  from whitespace. Measurable drop on multi-document QA at
  length.
- **`cache_control` on the user turn.** The user turn rotates
  every call; a breakpoint there writes a new cache entry on
  every call. Mod-106 chapter 02 covers this; chapter 02 of this
  module names it as a layout error.

## OpenAI GPT — automatic caching, stable-prefix-first

OpenAI's prompt caching is automatic (mod-106 chapter 01); the
layout implication for long-context work is:

```
system:                                                    <- cached when stable
    <stable instructions, role, output format>

messages:
    [optional] stable few-shot examples                    <- cached when stable
    [stable, if any] shared retrieved documents            <- cached when stable
    [volatile, per-call] user query / per-turn retrieval   <- below cache boundary
```

Three operational points:

- **No explicit breakpoints.** The provider chooses the
  cacheable prefix automatically. The context engineer's lever
  is *ordering* — put the stable material first so the longest
  possible prefix is cacheable (mod-106 chapter 02 rule 1).
- **`prompt_cache_key` for routing.** Grouping requests that
  share a prefix (same workload, same tenant, same session) into
  the same cache partition improves hit-rate. For long-context
  workloads this is the difference between a hit on the
  retrieved-documents block and a miss.
- **No `<documents>` XML convention enforced by the model.**
  OpenAI's models respond well to structured prompts (JSON,
  Markdown, numbered lists) but there is no single
  provider-recommended wrapper. Still, structure the retrieval
  block consistently — the structure helps the model, and a
  stable serialisation helps the cache.

### What the layout earns on OpenAI at length

- **Automatic caching on the long stable prefix.** The provider
  caches whatever prefix is longest-and-stable. The caller does
  not manage breakpoints; the caller manages *stability*.
- **Minimum prefix threshold.** OpenAI caches when the prompt
  exceeds a minimum size (1024 tokens at the time of writing;
  verify in the live docs). Long-context workloads trivially
  clear this bar.
- **Granularity.** Cache hits round down to a 128-token
  boundary. For long workloads the rounding is negligible.

```python
from openai import OpenAI

client = OpenAI()

resp = client.responses.create(
    model="gpt-5",  # verify current model id
    input=[
        {"role": "system", "content": SYSTEM},
        {"role": "user", "content": [
            {"type": "input_text", "text": f"# Documents\n{DOCUMENTS_MD}"},
            {"type": "input_text", "text": f"# Question\n{user_question}"},
        ]},
    ],
    extra_body={"prompt_cache_key": f"ctx-engineer:{workload_id}"},
)
```

### OpenAI anti-patterns at length

- **Rotating something inside the long stable block.** A
  timestamp, a nonce, a user id in the system or documents
  block. The whole prefix is invalidated from that token
  onwards; cache hit-rate collapses silently.
- **Not pinning `prompt_cache_key`.** Multi-tenant deployments
  without an explicit cache key route requests across backend
  partitions; the automatic cache cannot amortise.
- **Pasting the long document inside the system block.** System
  blocks are conceptually for stable instructions; the provider
  does not enforce this, but a long user-provided document
  inside `system` mixes stable-and-volatile semantics and
  encourages future regressions.

## Google Gemini — `cachedContents` and the 1M-token layout

Gemini's long-context posture is distinguished by a 1M+ token
window and the explicit `cachedContents` resource (mod-106
chapter 01). The recommended long-context layout:

```
cachedContents:
    system_instruction: <stable instructions>              <- create once, TTL-bound
    tools:              <stable tool definitions>
    contents:           <stable retrieved documents / long doc>

generateContent request:
    cached_content:     <reference to the cachedContents by name>
    contents:           <volatile user turn / fresh retrieval>
```

Three design decisions baked into that shape:

- **The long stable content is out-of-band.** Instead of sitting
  inside every call's prompt, it is a managed resource. The
  per-call request references it by name.
- **TTL is caller-chosen and tunable.** Short TTL (minutes) for
  session-level caches; long TTL (hours) for workload-wide
  shared caches. Mod-106 chapter 01 covers the storage-cost
  arithmetic.
- **The 1M-token window is additive.** `cached_content` + the
  per-call `contents` + the output must fit together. Gemini
  does not charge the cached portion at full input-token price
  on hit, but it still counts toward the window.

### What the layout earns on Gemini at length

- **One-time create cost amortises.** Create the cache once, hit
  it many times. The shape fits "one long document, many
  questions" workloads exceptionally well (interactive legal
  analysis, repo-scale code QA, long-PDF chat).
- **Per-hour storage cost is predictable.** Chapter 03's
  map-reduce can pre-compute per-document summaries into the
  cached content. The storage-cost line is explicit in the
  budget (mod-106 chapter 01 three-line model for Gemini).
- **Lost-in-the-middle mitigation through structure.** Gemini's
  guidance on long-context prompts — use structured markers
  (headings, section numbers) — maps to chapter 01's
  recommendation. The question in the per-call `contents` sits
  after the cached long content, at the end of the composed
  prompt, in the high-attention tail.

```python
from google import genai
from google.genai import types

client = genai.Client()

cache = client.caches.create(
    model="gemini-2.5-pro",   # verify current model id
    config=types.CreateCachedContentConfig(
        system_instruction=SYSTEM,
        tools=TOOLS,
        contents=[long_document_part],
        ttl="3600s",
        display_name="contract-cache-tenant-42",
    ),
)

resp = client.models.generate_content(
    model="gemini-2.5-pro",
    contents=[user_question],
    config=types.GenerateContentConfig(cached_content=cache.name),
)
```

### Gemini anti-patterns at length

- **Recreating `cachedContents` on every call.** The create cost
  dominates; the discount never pays back. Create long-TTL
  caches ahead of time and update rather than recreate.
- **Mixing volatile content into `cachedContents.create`.**
  Anything that changes per-call invalidates the whole cached
  object. The chapter-02 ladder's warm and hot tiers must stay
  in the per-call `contents`.
- **Not sizing the cache to the workload.** A one-user, one-
  question shape should use a short TTL. A corpus-wide, many-
  tenants shape should use a long TTL and invest in the create
  cost. Mod-106 chapter 03's budget sheet is the right
  decision aid.

## The side-by-side comparison

| Axis | Claude | GPT | Gemini |
|---|---|---|---|
| **Advertised context (current flagship, verify)** | 200k+ | 128k+ | 1M+ (2M on some releases) |
| **Recommended long-content placement** | `<documents>` in the `user` role, before `<question>` | Stable blocks first in `messages`, user query last | `cachedContents` resource, referenced by name |
| **Structure convention** | XML-ish tags (`<documents>`, `<question>`, `<cite>`) | Markdown / JSON / numbered — no single enforced convention | Markdown / section headings; structure in `cachedContents` |
| **Cache boundary control** | Explicit `cache_control` breakpoints (four per request) | Automatic on stable prefix; `prompt_cache_key` for routing | Explicit `cachedContents` resource with TTL |
| **Question placement** | At the end of the user turn (post-documents) | At the end of the input (post-stable-prefix) | In the per-call `contents`, after the cached content |
| **Natural fit workload** | Retrieval-heavy with explicit citation (legal / compliance) | Stable-prefix repeated-tenant workloads (support, SaaS) | One-long-document, many-questions (interactive document chat) |
| **Headline anti-pattern at length** | Question-first | Rotating value inside the cached prefix | Recreating the cache every call |

Three cross-provider generalisations that hold regardless of
which provider you ship against:

1. **Question (or the "do this" verb) goes at the end.** Across
   all three providers, chapter 01's U-shape manifests as a
   preference for the task-defining tokens near the end. If the
   model is going to re-read anything, make it the ask.
2. **Long stable content goes above the volatile per-call
   content.** Cache economics (mod-106 chapter 02 rule 1) and
   attention economics (chapter 01) agree on this.
3. **Structure the long content explicitly.** Tags on Claude,
   Markdown on GPT and Gemini. The model reads structured long
   content better than unstructured long content at every length
   on every provider — at zero additional token cost after the
   tags themselves.

## Picking the right provider for a long-context workload

Chapter 04 of mod-106 (cost / latency / quality) is the routing
venue. Chapter 05 of this module adds the long-context dimension
to that decision. A short matrix:

| Workload shape | Strongest provider fit | Reason |
|---|---|---|
| **Long legal / compliance analysis with required citations** | Claude | Explicit document tags + citation scaffold; 200k+ sufficient; `cache_control` for the document block. |
| **High-volume multi-tenant support / SaaS with a shared prompt** | GPT | Automatic caching rewards stable-prefix-first; `prompt_cache_key` for tenant routing. |
| **One-document, many-questions interactive chat (e.g., "ask this PDF")** | Gemini | `cachedContents` amortises create cost; 1M+ fits whole documents. |
| **Multi-million-token codebase analysis** | Gemini on raw window size; Claude or GPT with chapter-03 map-reduce | Gemini can hold the codebase; chapter 03 says a map-reduce pipeline beats pasting it in on quality regardless. Benchmark both on workload-shape probes. |

The matrix above is a starting lens, not a decision. The actual
decision reads the workload's cost, latency, and quality
pressures (mod-106 chapter 04), the task-shape probe from
chapter 01, and any pre-existing stack lock-in.

Reconfirm the current ranking against a live leaderboard —
RULER (<https://github.com/NVIDIA/RULER>) and LongBench
(<https://github.com/THUDM/LongBench>) are the two primary
sources — before relying on the matrix for a specific workload;
positions at 64k / 128k / 200k shift with every release.

## What this chapter is *not* teaching

- **Not model selection on grounds of quality / cost alone.**
  Mod-106 chapter 04 owns that decision. This chapter adds the
  *long-context layout* dimension.
- **Not a static benchmark ranking.** Rankings move; the
  reasoning (what layout the provider's tooling rewards) does
  not. The chapter teaches the latter.
- **Not the frontier serving stack.** vLLM / SGLang / TGI /
  TRT-LLM's long-context implementations (ring attention,
  long-RoPE, chunked prefill) are the `ai-infra-inference-
  engineer` peer's territory. Chapter 07 names the deferral.
- **Not the eval harness that validates these layouts.** The
  task-shape probes from chapter 01 are *mentioned*; mod-108
  ships the harness.

## Summary

- Advertised context size (200k / 128k / 1M+) is a capacity
  claim, not a quality claim. Each provider has a recommended
  long-context *layout* that its tooling rewards; the layout
  matters more than the ceiling.
- Claude: system → `<documents>` → `<question>` inside the user
  turn, with explicit `cache_control` breakpoints. XML-style
  tags are load-bearing.
- GPT: automatic caching on the longest stable prefix. The
  caller's lever is prefix stability and `prompt_cache_key` for
  routing. No single enforced structure convention.
- Gemini: `cachedContents` as a first-class resource. The long
  stable content lives out-of-band; the per-call `contents`
  carries only the volatile question.
- Three cross-provider rules: question at the end, stable above
  volatile, structure the long content explicitly.
- Provider fit by workload shape: Claude for citation-heavy
  retrieval, GPT for shared-prefix multi-tenant, Gemini for one-
  doc-many-questions. The matrix is a lens, not a decision; the
  decision is routed through mod-106 chapter 04 plus a
  task-shape probe.

Chapter 06 picks up a related but distinct trade-off: many-shot
in-context learning (Agarwal et al. 2024) is a long-context lever
that trades window budget for example count — and sits across the
boundary from fine-tuning, where the peer track owns the decision.
