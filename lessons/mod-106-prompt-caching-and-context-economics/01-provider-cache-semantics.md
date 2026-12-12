# Provider Prompt-Cache Semantics

## Motivation

Mod-101 named the twelve-slot envelope. Mod-102 shipped the typed
assembler. Mod-103, mod-104, and mod-105 plugged retrieval, memory,
and tool definitions behind slots 6, 7, and 5. Every one of those
slots is now producing bytes on every call. Those bytes are not free:
the model charges for each token in, each token out, and — on every
major provider — gives a steep discount when it recognises a prefix
it has already processed.

This module is the slot-12 counterpart to the previous four: **what
do we pay for the envelope we are shipping, and how do we shape it so
the provider's cache pays most of it back?**

Chapter 01 reads the three provider surfaces side by side — Anthropic
`cache_control` with its 5-minute / 1-hour TTLs, OpenAI's automatic
prompt caching, and Google Gemini's explicit `cachedContents` API —
and names the write-cost / read-savings math on each. Chapter 02 picks
up envelope ordering so caches actually hit. Chapter 03 picks up the
token-budget sheet. Chapter 04 picks up the cost / latency / quality
trade-off as a routed decision. Chapter 05 picks up the cooperation
contract with the inference-engineer peer who owns the serving-side
KV cache.

If this chapter does its job, you can stand in front of a design
review with a real envelope on screen, point at each range of bytes,
and defend why it is in that position — in terms the three providers'
cache rules actually enforce.

## The two engineering surfaces

Prompt caching lives on a seam with the serving stack that is easy
to conflate:

```
┌──────── ai-infra-inference-engineer (peer, level 30, Infra family) ─────────┐
│  on-GPU KV cache · attention-state reuse · continuous batching              │
│  speculative decoding · prefix sharing across tenants · eviction policy     │
│  serving-side p50 / p95 latency · throughput · GPU utilisation              │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼   (billable prompt-cache surface)
┌─────────────────── context-engineer (level 30, this track) ─────────────────┐
│  envelope layout — what goes at the top (cached) vs. the bottom (volatile) │
│  cache-key stability — which fields may mutate and how often                │
│  TTL choice — 5-minute vs. 1-hour, with the write-cost math                │
│  per-call token budget — prompt / completion / cache-write / cache-read     │
│  cost / latency / quality trade-off routed to product                       │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                     envelope bytes · provider cache · the invoice
```

Same seam as mod-103 against `rag-engineer`, mod-104 against the
memory platform, and mod-105 against the backend behind each tool:
**if it changes the bytes the model sees on this call, it is yours.**
If it is on-GPU attention-state reuse or batching inside the model
server, it is the inference-engineer peer's — chapter 05 names the
cooperation contract.

The thing to notice first is that on all three providers the
caching surface is *the billable prefix the provider sees*, not the
`attention-KV` the serving engine holds internally. You engineer the
former. You do not touch the latter.

## The thing all three providers agree on

Before the differences, the common denominator:

1. **The cache is keyed on a stable prefix of tokens.** Every provider
   caches starting from the first token of the request and ending at
   some well-defined cut. If a single token changes inside that
   prefix, the cache is invalidated from the first differing token
   onwards.
2. **There is a minimum prefix size.** None of the three will cache a
   trivially short request. The exact floor is provider- and
   model-specific (chapter 02 of your workload's budget sheet needs
   this number explicitly).
3. **Cache reads are cheaper than fresh input.** The entire point.
   The read-vs-write ratio is where the economics live.
4. **Cache writes may be more expensive than a normal input token
   (Anthropic) or free (OpenAI / Gemini).** The write premium is
   where the "is this cache worth paying for" math lives.
5. **Cache entries have a TTL.** If the same prefix is not seen again
   within the window, the entry is evicted. All three support a
   "short-lived" default; two of three expose a longer explicit
   option.

That common denominator is why chapter 02's ordering rules work
cross-provider. The absolute numbers differ, but the direction of the
gradient — stable preamble at the top, volatile user input at the
bottom — is the same on all three.

## Anthropic — `cache_control` with 5-minute and 1-hour TTLs

Anthropic exposes prompt caching as an *explicit, opt-in* mechanism.
You mark the end of a cacheable prefix with a `cache_control` block;
the provider caches the span of tokens *up to and including* that
marker.

```python
import anthropic

client = anthropic.Anthropic()

resp = client.messages.create(
    model="claude-sonnet-4-5",      # verify current model id in the live docs
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": LONG_STABLE_PREAMBLE,   # policies, tool-use guidance, style
            "cache_control": {"type": "ephemeral"},  # breakpoint #1
        },
    ],
    tools=TOOLS_WITH_CACHE_BREAKPOINT,       # breakpoint #2 (typically last tool)
    messages=[
        {"role": "user", "content": [
            {"type": "text", "text": PRIOR_TURN_SUMMARY,
             "cache_control": {"type": "ephemeral"}},   # breakpoint #3
            {"type": "text", "text": CURRENT_USER_TURN},  # NOT cached
        ]},
    ],
)
```

The field-by-field model to internalise:

- **The breakpoint marks the *end* of a cacheable span, not the
  start.** Everything from the beginning of the request up to that
  marker is one cacheable prefix; the breakpoints are nested — if
  breakpoint 3 hits, breakpoints 1 and 2 are read from cache as
  well.
- **There is a hard cap on breakpoints per request** (currently four;
  verify against the live docs, see `resources.md`). Four is enough
  for most envelopes if you plan: system / tools / retrieved-corpus /
  prior-turn.
- **`"type": "ephemeral"` with no `ttl` field is the 5-minute TTL.**
  The cache entry survives for approximately 5 minutes since the
  last hit. Any hit refreshes the clock.
- **`"ttl": "1h"` extends the cache entry to approximately 1 hour.**
  The write premium is higher than the 5-minute variant (see the
  "Writes vs. reads" subsection below). Verify current pricing on
  the live docs; chapter 02's math needs the exact ratios.
- **There is a minimum prefix size below which the request is not
  cached.** The floor is model-dependent — 1,024 tokens on current
  Opus- and Sonnet-class models, 2,048 tokens on Haiku 3 / 3.5, and
  higher on some smaller or more recent Haiku variants (verify in
  the live docs).
  Below the floor, your `cache_control` is a no-op.

### Writes vs. reads — the Anthropic math

The write and read pricing is published on Anthropic's pricing /
caching pages; verify the exact multipliers before you ship. The
structure that matters for chapter 02:

- A **cache write** costs more than a normal input token, because
  the provider has to allocate the prefix entry in addition to
  running the call. The 1-hour TTL costs more than the 5-minute TTL
  per cached token.
- A **cache read** costs a fraction of a normal input token. The
  read price is the same for both the 5-minute and 1-hour TTLs; the
  TTL only affects write economics and eviction.
- A call that is **not** a cache hit (first call of a new session,
  or any call where the prefix changed) pays the write premium, not
  the read discount. If the prefix never gets reused, you paid more
  than if you had not used the cache at all.

That last bullet is the one every budget sheet fights over. A cache
breakpoint only pays back if the next few calls on the same session
hit it. Chapter 02's ordering rules exist to make that payback
likely; chapter 03's budget sheet exists to see it in a table.

At the time of writing, Anthropic publishes cache writes at
`1.25×` base input for the 5-minute TTL and `2×` base input for
the 1-hour TTL, with cache reads at `0.1×` base input across both
TTLs on the current Opus / Sonnet / Haiku families. Verify on the
pricing page linked in `resources.md` before shipping a sheet; the
chapter-03 budget-sheet example is stamped with those ratios.

### What enters the Anthropic cache

In the Anthropic Messages API the cacheable prefix spans `system` →
`tools` → `messages`, in that order, up to the last `cache_control`
marker. That ordering is why chapter 02's rule "tool definitions
before dynamic retrieval, stable system before volatile user"
actually hits the cache on Anthropic — the API already serialises
those blocks in that order.

## OpenAI — automatic prompt caching

OpenAI exposes prompt caching as an *automatic* mechanism: the
provider caches eligible prefixes without an explicit opt-in. You
do not place breakpoints. You do get a response-side field telling
you how many of the input tokens were served from cache, and —
optionally — a routing hint that tells the backend to prefer a
specific cache partition for your workload.

The field-by-field model:

- **Eligibility.** Prompt caching applies to requests whose prompt
  exceeds a minimum size (1024 tokens at the time of writing; verify
  against the live docs). Below the floor, no caching occurs.
- **Granularity.** Cache hits are granular to a 128-token increment:
  after the minimum, the cached portion of a hit rounds down to the
  nearest 128-token boundary.
- **Routing hint.** Recent OpenAI APIs accept a `prompt_cache_key`
  (or equivalent; verify in the live docs) that groups requests
  likely to share a prefix. This improves hit-rate when the same
  envelope is served across many tenants / sessions by routing them
  to the same backend partition.
- **Observability.** The response includes a `usage` object with a
  `prompt_tokens_details.cached_tokens` field (shape has evolved
  across API versions; verify). That number is the only way to
  confirm a cache hit.
- **TTL.** OpenAI documents the cache as typically clearing after
  5–10 minutes of inactivity and always evicting within one hour
  of the cache's last use. The automatic-caching surface exposes
  no explicit per-request TTL knob; you do not get to choose a
  longer or shorter window.

```python
from openai import OpenAI

client = OpenAI()

resp = client.chat.completions.create(
    model="gpt-5",                           # verify current model id
    messages=[
        {"role": "system",    "content": LONG_STABLE_PREAMBLE},
        {"role": "user",      "content": CURRENT_USER_TURN},
    ],
    tools=TOOLS,
    # Route all requests that share this envelope to the same cache partition:
    extra_body={"prompt_cache_key": f"ctx-engineer:{workload_id}"},
)

cached = resp.usage.prompt_tokens_details.cached_tokens
print(f"cache hit: {cached}/{resp.usage.prompt_tokens} input tokens served from cache")
```

### Writes vs. reads — the OpenAI math

OpenAI's economics are simpler than Anthropic's: there is **no
explicit write premium** — the first call pays normal input-token
price for the whole prefix, and subsequent hits pay the cache-read
discount for the cached portion. The discount is published on the
pricing page and applies automatically. Verify the current discount
multiplier against the live docs before authoring a budget sheet.

At the time of writing, OpenAI's automatic prompt caching applies
a 50% discount on cached input tokens (`0.5×` base input) on the
supported model families. The multiplier has shifted across model
generations, so verify your target model's rate against the live
pricing page before authoring a budget sheet.

The upshot for chapter 02: with no write premium, the only risk of a
"wasted" cache on OpenAI is operational — a reorder that breaks
prefix stability drops your hit-rate, but it does not make calls
cost *more* than the no-cache baseline. On Anthropic it can.

### What enters the OpenAI cache

OpenAI caches the longest prefix of the serialised request that it
can match against recent traffic for the same routing key. Message
order matters; tool definitions and system blocks that mutate on
every call will shift the cached boundary down. The chapter-02
ordering rules apply directly, even though the API does not expose a
breakpoint.

## Google Gemini — explicit `cachedContents`

Google Gemini exposes caching through an *explicit* resource called
`cachedContents`. Instead of marking a span inline on the generation
request, you create a long-lived cache object ahead of time and
reference it by name on subsequent `generateContent` calls.

```python
from google import genai
from google.genai import types

client = genai.Client()

cache = client.caches.create(
    model="gemini-2.5-pro",                 # verify current model id
    config=types.CreateCachedContentConfig(
        system_instruction=LONG_STABLE_PREAMBLE,
        tools=TOOLS,
        contents=PRIOR_TURN_SUMMARY_PARTS,   # messages that are stable across calls
        ttl="3600s",                         # explicit 1-hour TTL
        display_name="workload-X-preamble",
    ),
)

resp = client.models.generate_content(
    model="gemini-2.5-pro",
    contents=[CURRENT_USER_TURN],
    config=types.GenerateContentConfig(cached_content=cache.name),
)

print("cached tokens:", resp.usage_metadata.cached_content_token_count)
```

The field-by-field model:

- **The cache is a first-class resource.** `cachedContents.create`
  returns a `name` you reference on subsequent calls. The resource
  has its own lifecycle (list, get, update, delete).
- **TTL is explicit and tuneable.** You set `ttl` on create and can
  update it. The default is 1 hour; shorter values are allowed. The
  upper bound is published in the live docs; verify.
- **Minimum content size.** There is a per-model minimum (on the
  order of 1,024 to 4,096 tokens depending on model and cache type;
  the number has shifted across Gemini generations, so verify
  against the live docs). Below the minimum, the API rejects the
  create.
- **Storage cost.** Unlike Anthropic (where the write premium is
  per-cached-token, one-shot) and OpenAI (where there is no write
  premium at all), Gemini charges a *storage cost per cached token
  per hour* while the cache object is alive, plus a cheaper per-token
  input cost for the cached portion on hit. If your envelope sits
  idle for most of the TTL, this is pure cost.
- **Observability.** `usage_metadata.cached_content_token_count` on
  the response confirms the hit size.

### Writes vs. reads — the Gemini math

The Gemini cost model has three moving parts, not two:

- **Create cost.** A one-shot fee proportional to the cached content
  size — verify in the live pricing page.
- **Storage cost per hour.** A per-token-per-hour accrual for the
  lifetime of the cache object. Chosen by TTL at create time.
- **Read cost on hit.** The cached portion of a `generateContent`
  call is billed at the discounted cached-content input rate.

Chapter 03's budget sheet must break Gemini out into those three
lines explicitly; the Anthropic / OpenAI shape (write + read) is
not sufficient to model Gemini cost.

The exact multipliers on all three lines (create, per-hour
storage, cached-input read) vary materially by Gemini model and
service tier — the pricing page linked in `resources.md` is the
source of truth. Verify current rates there before stamping a
workload-specific budget sheet.

### What enters the Gemini cache

Everything you supply at `cachedContents.create` time:
`system_instruction`, `tools`, and the content array. On
`generateContent`, the `cached_content` reference plus any additional
`contents` are concatenated in that order. Chapter 02's rules again
apply: put long-lived preamble into `cachedContents.create`, put the
volatile user turn in the per-call `contents`.

## Comparing the three — a semantics table

| Axis | Anthropic | OpenAI | Google Gemini |
|---|---|---|---|
| **Opt-in model** | Explicit `cache_control` breakpoints on blocks | Automatic for prompts above the minimum size | Explicit `cachedContents` resource, referenced by name |
| **Maximum breakpoints / cache objects per call** | Four `cache_control` markers | N/A (automatic, one prefix) | One `cached_content` reference |
| **TTL control** | 5 min (default) or 1 hour (opt-in) | Not caller-controlled; eviction after inactivity | Caller-chosen `ttl` at create time |
| **Write premium** | Yes; 1-hour write costs more than 5-minute write | No explicit premium; first call pays normal input | One-shot create cost plus per-hour storage |
| **Read discount** | Cache reads at a published fraction of base input | Cache reads at a published fraction of base input | Cache reads at a published fraction of base input |
| **Minimum cacheable size** | Per-model floor (verify live docs) | 1024 tokens (verify live docs) | Per-model floor (verify live docs) |
| **Observability** | Response `usage` breaks out `cache_creation_input_tokens` and `cache_read_input_tokens` | `usage.prompt_tokens_details.cached_tokens` | `usage_metadata.cached_content_token_count` |
| **Where in envelope** | `system` → `tools` → `messages`, breakpoint anywhere in the chain | Longest matching prefix of the serialised request | Fixed at cache create time: `system_instruction` + `tools` + `contents` prefix |

Three generalisations worth committing to memory:

1. **Explicit opt-in buys control; automatic caching buys
   simplicity.** Anthropic lets you pick exactly four cut points;
   OpenAI picks them for you; Gemini lets you build the entire
   cached object out-of-band. Chapter 04 uses this when deciding
   which provider fits a workload.
2. **Write economics vary; read economics do not (much).** All three
   discount cache reads substantially. Only Anthropic and Gemini
   make you pay the write side up front — and Gemini keeps charging
   as long as the object lives. OpenAI's automatic model is the
   lowest-friction and the hardest to over-pay on.
3. **TTL is a workload fit question, not a free knob.** 5 minutes
   fits interactive chat where turns come seconds apart. 1 hour
   fits agent runs and batch workflows where the same envelope is
   hit intermittently over a long span. Gemini's hour-plus TTL fits
   long-lived prefix libraries. Chapter 02 picks the fit per
   workload.

## The "is this cache worth paying for" rule-of-thumb

Before any budget sheet, a cheap mental check for a candidate cache
breakpoint, specifically for Anthropic (where there is a write
premium):

> *If I pay a write-premium today, will the next N calls within the
> TTL window read enough of this prefix to make the amortised cost
> below the no-cache baseline?*

A back-of-envelope version, using Anthropic's 5-minute shape:

- Let `P` = tokens in the cached prefix.
- Let `w` = write multiplier over base input (e.g., 1.25).
- Let `r` = read multiplier over base input (e.g., 0.10).
- Let `N` = expected number of cache hits within the TTL window
  (calls that reuse this prefix).

Amortised cost per call for this prefix:

```
no_cache_cost  = P * 1.0 * (N + 1)               # all N+1 calls pay full input
with_cache     = P * w          +  P * r * N      # 1 write, N reads
break_even_N   = (w - 1) / (1 - r)                # cache pays back from this many hits onward
```

With `w = 1.25` and `r = 0.10`, break-even sits at about `0.28` —
the cache pays back from the *first* hit. With `w = 2.0` (1-hour
TTL) and `r = 0.10`, break-even sits near `1.1` — you need at least
roughly two hits for the 1-hour TTL to be worth the write premium
over base.

These `w` values match Anthropic's currently published write
multipliers — 1.25× for the 5-minute TTL and 2× for the 1-hour
TTL — but the pricing page in `resources.md` remains the source
of truth before you ship a workload-specific sheet.

Chapter 03 turns this rule of thumb into a real budget sheet with
real numbers from your workload. For now, carry it as the first
sanity check before adding a breakpoint.

## The three ownership questions, for prompt caching

Same template as mod-103, mod-104, and mod-105:

1. **Does it change the bytes the model reads before the cache
   boundary?** System preamble, tool-definition layout, retrieved
   corpus serialisation, prior-turn summaries. If yes, this is
   slot-12 context. Context engineer owns it. Chapter 02.
2. **Does it change the economics the budget sheet shows?** TTL
   choice, breakpoint placement, number of breakpoints, whether to
   cache at all. Context engineer owns it, with product sign-off
   on the cost / latency / quality trade-off. Chapter 03 and 04.
3. **Does it change the serving-side behaviour of the model?** KV
   cache sizing, batching policy, speculative decoding, GPU
   placement of warm prefixes. Inference-engineer peer owns it.
   Chapter 05 writes the cooperation contract.

If a decision answers "yes" to both (1) and (3) — for example, a
proposed workload shape that would double the warm-prefix working
set on the inference server — chapter 05 names it as a co-authored
decision with the inference-engineer peer.

## What this chapter is *not* teaching

Spelled out so you do not over-build:

- **Not KV-cache internals.** Paged attention, vLLM's blocked KV
  cache, prefix-tree sharing — depth belongs in the
  `ai-infra-inference-engineer` peer track. Chapter 05 names the
  seam.
- **Not inference-batching or speculative-decoding tuning.** Those
  are serving-side knobs. Context engineering shapes the
  *billable* prefix; the inference engineer shapes the *physical*
  reuse of that prefix across requests.
- **Not provider pricing memorisation.** The exact multipliers move.
  This chapter teaches you how to read the live docs and stamp a
  budget sheet; it is not a cached snapshot of numbers.
- **Not window / compression strategy.** When the envelope exceeds
  the window, mod-107 handles sliding windows and summarisation
  ladders. This module shapes the envelope you have; mod-107 shapes
  the envelope when it will not fit.
- **Not evaluation of context quality.** When caching perturbs the
  envelope (reorder, truncate, compress) you need an eval harness
  to confirm quality held. Mod-108 picks that up.

## The hand-off paragraph

The design-review one-liner, in the same shape as mod-103, mod-104,
and mod-105:

> "I will own the prompt-caching layer at the context slice: the
> envelope ordering rules that make provider caches actually hit, the
> `cache_control` / `prompt_cache_key` / `cachedContents` wiring on
> each provider surface, the per-call token-budget sheet that breaks
> out prompt / completion / cache-write / cache-read, and the cost /
> latency / quality trade-off decision routed to product. Your side
> owns the serving stack — KV cache, batching, prefix sharing on the
> GPU, p50 / p95 latency inside the inference server. Where the
> envelope I ship changes the warm-prefix working set on your
> servers, we co-author the change and you approve. Observability
> for the *billable* side — hit-rate, write / read token counts per
> call — is mine; observability for the serving-side side — GPU
> cache occupancy, batch sizes — is yours."

If the inference-engineer peer cannot repeat that back, exercise 05
is not done.

## Summary

- Prompt caching is slot-12 craft: context engineering shapes the
  billable prefix; the inference engineer shapes the serving-side
  reuse of it.
- All three major providers agree on the shape: a stable prefix is
  keyed, reads are cheap, writes may be premium, entries have a TTL.
  They disagree on *control*: Anthropic breakpoints, OpenAI
  automatic, Gemini explicit resource.
- Anthropic exposes four `cache_control` breakpoints, with 5-minute
  and 1-hour TTLs, and a write premium per TTL. OpenAI caches
  automatically for prompts above a minimum size and discounts
  reads. Gemini uses an explicit `cachedContents` resource with a
  caller-chosen TTL, a create cost, and a per-hour storage cost.
- Before adding a breakpoint on Anthropic or paying Gemini storage,
  check the amortised-cost arithmetic: write premium pays back
  once `(w - 1) / (1 - r)` cache hits have occurred within the TTL.
- The three ownership questions are: does it change bytes read, does
  it change economics, does it change serving. The third one routes
  to the inference-engineer peer (chapter 05).

Chapter 02 picks up the envelope ordering rules that turn these cache
semantics into actual hit-rate.
