# Cooperation With The Inference Engineer

## Motivation

Chapters 01 through 04 engineered the *billable* prefix — what the
provider counts, how to lay it out, how to read the invoice, how
to route a trade-off decision. That whole surface sits in front of
the serving stack. Behind it is a KV cache on GPUs, a batching
scheduler, prefill and decode kernels, speculative decoding,
possibly a paged-attention runtime, and an inference engineer who
owns all of it.

This module *defers depth* on that serving stack to
`ai-infra-inference-engineer` — the peer at level 30 in the Infra
family. That deferral is not a hand-wave; it is a cooperation
contract. When your envelope-side move changes the warm-prefix
working set, you need a peer on the other side who can model the
impact and either absorb it or push back. This chapter writes that
contract.

The deliverable is small: a one-page document naming what each side
owns, what each side decides unilaterally, what requires co-sign,
and how the two sides observe the same system from different
angles. Exercise 05 is where you produce it.

## Why the seam is specifically here

Mod-103 draws a seam at the retrieval last mile with `rag-engineer`.
Mod-104 draws one at the memory store with platform. Mod-105 draws
one at the backend behind each tool. The seam in this module runs
through *the KV cache*:

- **Above the seam (your side).** The *billable* prefix — what the
  provider API counts as cached input tokens. Measured at the
  provider's `usage` endpoint. Keyed by the serialised bytes the
  provider receives.
- **Below the seam (inference-engineer side).** The *physical* KV
  cache — the attention-key and attention-value tensors sitting on
  the GPU that the model never has to recompute. Measured in GPU
  memory occupancy, prefill FLOPs saved, batch admission latency.
  Keyed by prefix tree sharing across tenants / requests.

In managed-provider deployments (Anthropic / OpenAI / Gemini as a
service), the inference engineer is at the provider; you only see
the billable surface. In self-hosted deployments (vLLM, TGI,
TensorRT-LLM, SGLang, LMDeploy, etc.), the inference engineer is
in-house and shares an org chart with you. The contract applies
symmetrically to both — the names of the parties change, the
contract does not.

## The two sides, named

```
┌─────────────────── context-engineer (this track, level 30) ─────────────────┐
│  envelope layout · cache-key stability · TTL policy · breakpoint placement │
│  per-call token budget · cost / latency / quality memo (chapter 04)        │
│  warm-prefix enumeration · hit-rate observability on the billing surface  │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼   cooperation contract
┌──────── ai-infra-inference-engineer (peer, level 30, Infra family) ─────────┐
│  on-GPU KV cache sizing · paged-attention policy · prefix-tree sharing    │
│  continuous batching · speculative decoding · in-flight scheduling        │
│  serving p50 / p95 latency · throughput · GPU utilisation / cost-of-GPU   │
│  (for self-host): engine choice (vLLM / TGI / SGLang / TRT-LLM) tuning    │
└──────────────────────────────────────────────────────────────────────────────┘
```

Three kinds of decisions:

1. **Yours alone.** Chapter 02 ordering rules. Chapter 03 budget
   sheet. TTL choice (5m vs. 1h on Anthropic, explicit on
   Gemini). Which content lives above / below the cache boundary.
2. **Theirs alone.** KV-cache chunk size, paged-attention block
   count, batching policy, speculative decoder draft model, engine
   choice. You should not even have opinions on these; they are
   the serving-side's craft.
3. **Jointly.** Anything that changes the shape or size of the
   warm-prefix working set on their servers. New long-lived
   preamble, new large tool catalogue, large shared retrieval
   corpus, a workload shape change that spikes the number of
   concurrent sessions sharing (or not sharing) a cached prefix.

The contract is mostly about the third bucket: the handful of
changes where neither side can decide alone.

## The cooperation contract — one page

The document below is a template. Each team fills in the bracketed
spans against the actual workload and serving stack. Exercise 05
walks you through authoring one.

```markdown
# Cooperation Contract — Context Engineering × Inference Engineering

**Owner (context side):** <context-engineer>
**Owner (inference side):** <inference-engineer>
**Workload scope:** <feature / system>
**Review cadence:** <quarterly / on-change>
**Date:** 2026-12-01

## Shared mental model

The billable prefix (what the provider counts as cached input
tokens, measured on the `usage` object) and the physical KV cache
(what the serving stack reuses on the GPU) are correlated but
not identical. The context side owns the billable prefix. The
inference side owns the physical cache. Both sides monitor hit-
rate from their angle and reconcile on a schedule.

## What context engineering owns unilaterally

- The envelope layout and ordering (mod-106 chapter 02).
- TTL selection among the options the provider exposes.
- Breakpoint placement (where supported — Anthropic
  `cache_control`).
- The per-call token budget sheet (chapter 03).
- The cost / latency / quality trade-off memo and the
  recommendation to product (chapter 04).

## What inference engineering owns unilaterally

- KV-cache sizing and block / page geometry.
- Batching policy — continuous batching, prefill chunking,
  admission control.
- Speculative decoding configuration and draft-model choice.
- Engine choice (for self-host: vLLM / TGI / SGLang / TRT-LLM / …).
- Serving-side scheduling and GPU placement.
- Serving-side p50 / p95 latency SLO on the model server.

## What requires joint sign-off

Any proposed change that materially alters the warm-prefix working
set, specifically:

- Introducing a new long-lived preamble above <N> tokens that is
  expected to be referenced by > <M> concurrent sessions.
- Introducing a long-lived shared retrieval block (session-scope
  or longer) above <P> tokens.
- Adding a new cache TTL tier at a size that would double the
  warm working set.
- Workload-shape changes (traffic pattern, tenant skew, burst
  profile) that are expected to shift cache-hit distributions by
  more than <X>%.
- Any provider or model swap (mod-106 chapter 04 move 4): the
  cache resets, and the serving stack re-warms from cold.

The sign-off artefact is a one-page change note referencing (a)
the chapter-03 budget sheet, (b) the chapter-02 ordering diff,
(c) the inference-side projection for cache occupancy and p50/p95
impact.

## How we observe the same system

### Context-side observability (owned by context engineer)
- `cache_hit_tokens / input_tokens` per call, from the provider
  `usage` object, aggregated to p50 / p95 per workload.
- `cache_write_tokens` per call.
- Budget-sheet actuals vs. estimate (chapter 03 CI check).
- Quality signal from the mod-108 eval posture.

### Inference-side observability (owned by inference engineer)
- GPU KV cache occupancy; hit rate at the prefix-tree level.
- Prefill vs. decode time breakdown.
- Admission / scheduling queue depth; p95 batch wait time.
- Per-tenant cache-share skew (if multi-tenant).

### Reconciliation
Every <quarter / release / incident>, both sides compare their
numbers on the same workload. Divergence is a signal — e.g.,
billable hit-rate up but serving occupancy flat usually means the
provider's cache is not translating into fewer prefills (chapter
05 appendix "when the two numbers disagree").

## Escalation paths

- **Context-side detects billable hit-rate below budget.** Context
  engineer runs the chapter-02 leak audit and reorders; only
  escalates to inference engineer if the leak is in traffic shape
  (tenant skew, timing) rather than envelope bytes.
- **Inference-side detects warm-prefix pressure.** Inference
  engineer escalates to context engineer with a proposed working-
  set budget. Context engineer prioritises stable-preamble
  shrink, breakpoint consolidation, or TTL downshift.
- **Either side detects a cost / latency regression linked to a
  cache behaviour change.** Joint review inside one business day
  for a production regression.

## Non-goals

- Context side does not advise on engine tuning, draft-model
  selection, batching parameters, or GPU placement.
- Inference side does not advise on envelope content, retrieval
  posture, or product trade-off decisions.
- Neither side runs the cost / latency / quality memo
  unilaterally when both sides' numbers are inputs.
```

## When the two numbers disagree — a short field guide

A good contract anticipates the ways the two sides can see
different realities on the same request. Three common cases:

**Billable hit-rate high, serving occupancy low.** The provider is
counting a prefix as served from cache (on the API billing side)
even when the GPU-resident KV state had been evicted. This can
happen on managed providers whose cache has multi-tier storage
behind it; the user pays the discount rate, but the serving stack
reruns prefill. On self-host, it is typically a sign that eviction
runs faster than TTL and the serving layer is re-prefilling to
honour the API's advertised hit. Discuss with the inference side.

**Billable hit-rate low, serving occupancy high.** The reverse. The
serving stack has the state warm but the billable surface does not
recognise the prefix as cached — usually because of byte-level
drift above the boundary (chapter 02, rule 4) that is invisible to
the GPU but visible to the hash-keying layer. Fix on the
context side: re-audit for leaks.

**Both metrics good, latency bad.** Hit-rate is not everything.
Decode-side latency (completion tokens, output-pricing multiplier,
decoder throughput) is the inference-engineer's craft to improve.
A memo can route the question to speculative decoding or
continuous batching improvements without changing anything on the
context side.

Each case belongs in the contract's "escalation paths" section so
nobody has to invent the diagnostic from scratch at 2 a.m.

## Where this fits vs. mod-111

Mod-111 picks up observability and replay at depth: the OpenTelemetry
GenAI conventions, LangSmith / Langfuse / Phoenix integration, trace
schema, span structure, replay semantics. That is the tracing of
*the context pipeline*. This chapter is narrower: the specific
instrumentation that two peers (context + inference) share for cache
behaviour reconciliation.

A workable split:

- The *billable-side* instrumentation (hit tokens, write tokens,
  per-call spend) is part of mod-111's context-trace schema.
- The *physical-side* instrumentation (GPU cache occupancy,
  prefill-vs-decode breakdown) lives in the inference team's
  observability stack and is not in scope for mod-111.
- The **reconciliation surface** — "on the same request, what did
  each side see" — is a joint artefact that both tracks reference.

Exercise 05 produces the shared reconciliation surface. Mod-111
makes the context-side trace robust enough to carry it.

## The deliverable

One Markdown page per workload, checked in to `notes/mod-106/`,
with the filled-in template above. Required sections:

1. **Shared mental model.** ≤ 100 words.
2. **Owned-unilaterally lists.** Both sides.
3. **Joint sign-off.** Specific thresholds filled in — real
   numbers, not placeholders.
4. **Observability surfaces.** Three bullet lists: context-side,
   inference-side, reconciliation.
5. **Escalation paths.** The three canonical cases above.
6. **Non-goals.** Explicit, to avoid scope creep.

Co-signed. If the peer cannot read the document and mirror the
owned-unilaterally lists back, it is not done.

## What this chapter is *not* teaching

- **Not KV cache internals.** Paged attention, block / page
  geometry, prefix-tree sharing, continuous batching, chunked
  prefill, speculative decoding — all live in
  `ai-infra-inference-engineer`. See `resources.md` for the link
  to that track and for the vLLM / SGLang / TGI / TRT-LLM docs.
- **Not engine selection.** Picking between vLLM, TGI, SGLang,
  TRT-LLM, LMDeploy, or managed providers is the serving-side
  decision.
- **Not GPU sizing / provisioning.** Capacity planning for the
  serving stack is a platform concern.
- **Not full observability stack.** Mod-111 owns the context-side
  trace schema in depth; this chapter only names the instruments
  the two peers share.

## The hand-off paragraph

The design-review one-liner, closing the module's seam with the
inference-engineer peer:

> "I will own the envelope-side cache surface: layout, TTL,
> breakpoints, budget sheet, trade-off memo. I will instrument
> billable hit-rate, cache-write tokens, and per-call spend. You
> will own the physical-side: KV cache, batching, prefix sharing,
> engine tuning. You will instrument GPU cache occupancy and
> prefill-vs-decode. We co-sign any change that materially moves
> the warm-prefix working set, and reconcile our two views on a
> quarterly cadence. For escalation: a billable-vs-physical
> divergence or a production regression hits a joint review
> inside one business day."

If the inference-engineer peer cannot repeat that back, exercise 05
is not done.

## Summary

- Prompt caching lives on a seam between the billable prefix (your
  side) and the physical KV cache (inference engineer's side).
  Both sides exist in both managed and self-hosted deployments.
- Decisions split three ways: context owns unilaterally, inference
  owns unilaterally, joint. The joint bucket is specifically
  changes that move the warm-prefix working set on the serving
  stack, model / provider swaps, and large TTL-tier additions.
- Each side instruments the system from its own angle. The two
  views correlate but can diverge — three canonical divergence
  patterns (billable high / serving low, billable low / serving
  high, both good / latency bad) each have a specific escalation.
- The deliverable is a one-page cooperation contract, co-signed,
  specifying owned-unilateral lists, joint-sign-off thresholds,
  observability surfaces, and escalation paths.
- The contract defers depth on KV cache internals, engine
  selection, and GPU sizing to `ai-infra-inference-engineer`.
  Mod-111 picks up the context-side trace schema in depth.

Chapter 06 names the five deliverables this module ships and the
quality bar each must clear.
