# exercise-05: Cooperation Contract With Inference Engineer

**Estimated effort:** 1 hour

## Objective

Fill in the chapter-05 cooperation-contract template for your
workload, with a real peer (or peer-equivalent — see "The peer
question" below) on the inference side. Co-sign. Wire the
reconciliation surface so both sides can compare their numbers on
the same requests.

The deliverable is a one-page document. The quality bar is not
length; it is whether the peer, reading it cold, can mirror back
the owned-unilaterally lists and name the three escalation paths.

## Prerequisites

- Chapter `05-cooperation-with-inference-engineer.md` read.
- Exercises 02 and 03 complete (so the context-side instrumentation
  exists).
- A peer on the inference / serving side identified. (If none
  exists in your org, see "The peer question.")

## What to produce

```
notes/mod-106/
  cooperation-contract.md     # the filled-in template, co-signed
observability/
  reconciliation.md           # how the two sides see the same system
```

### `notes/mod-106/cooperation-contract.md` — the contract

Follow the chapter-05 template exactly. Required sections:

1. **Owners (both sides).** Name real people (or team handles).
2. **Workload scope.** Which feature / system this contract
   governs. One sentence.
3. **Shared mental model.** ≤ 100 words. The billable-vs-physical
   distinction must appear.
4. **Owned-unilaterally lists.** Both sides. Reproduce the
   chapter-05 lists verbatim unless your deployment requires a
   tweak; if you tweak, note why in a comment.
5. **Joint sign-off thresholds.** Fill in the bracketed numbers
   with real values for your workload:
   - `<N>` — preamble-size threshold above which a new long-lived
     preamble requires joint sign-off.
   - `<M>` — expected concurrent-session count threshold.
   - `<P>` — long-lived retrieval-block size threshold.
   - `<X>` — expected hit-rate distribution shift threshold.
6. **Observability surfaces.** Three sub-bullet lists:
   context-side, inference-side, reconciliation. Pull the
   context-side list from exercise 02's instrumentation and
   exercise 03's budget-sheet CI.
7. **Escalation paths.** The three chapter-05 cases, adapted to
   your deployment (names of channels, SLAs, incident severity
   mapping).
8. **Non-goals.** Explicit.
9. **Co-signature.** Name + date on both sides. If the peer is
   external to the org (provider-side), note that the signature
   is the internal escalation contact instead.
10. **Review cadence.** Named (quarterly / on-change / incident).

### `observability/reconciliation.md` — the shared surface

A short document naming the shared instruments the two sides agree
to compare at review. Shape:

```markdown
## Reconciliation surface — Workload X

### Context-side instruments (captured in trace)
- `cache_read_tokens` per call (p50 / p95 per workload)
- `cache_write_tokens` per call
- Budget-sheet actual-vs-estimate delta (weekly)
- Quality signal (mod-108 posture)

### Inference-side instruments
- GPU KV cache occupancy (whatever metric your serving stack
  exposes; e.g., vLLM's `gpu_cache_usage_perc`)
- Prefill vs. decode time breakdown
- Admission queue depth p95
- Per-tenant cache-share skew

### Reconciliation events
- **Quarterly review:** context + inference walk through the two
  instrument sets on the same workload window; log divergences.
- **On release:** any release that changes the envelope above the
  joint-sign-off thresholds in the contract.
- **On incident:** SEV-2 or higher involving cost or latency; the
  two sides walk the three chapter-05 divergence patterns.
```

## The peer question

If your deployment uses a managed provider (Anthropic / OpenAI /
Google) you likely do not have a direct inference-engineer peer —
the inference engineer is at the provider. In that case:

- **The internal "peer" is whoever owns the provider relationship
  and the escalation channel.** Typically a platform engineer,
  SRE, or an applied-AI-engineer on the product team.
- **The joint-sign-off thresholds still apply.** The escalation
  path on a divergence is "open a support ticket with the
  provider," but it is still worth having thresholds in writing
  so the ticket has concrete numbers.
- **Reconciliation is one-sided.** You see the billable-side
  numbers; the provider sees the physical-side numbers. Your
  contract's reconciliation section documents this asymmetry and
  names what you *would* ask the provider for if a divergence
  occurred.

If your deployment is self-hosted (vLLM, TGI, SGLang, TRT-LLM, …),
there is a real internal peer. The contract is symmetric.

## Steps

1. Read chapter 05. Identify your peer (or peer-equivalent).
2. Share the chapter-05 template with them before writing;
   collect their inputs on the "owned unilaterally"
   inference-side list.
3. Fill in the joint-sign-off thresholds with numbers you can
   defend against your current traffic profile.
4. Write the reconciliation surface. Pull the context-side
   instruments from the real code you wrote in exercises 02 and
   03.
5. Walk the three chapter-05 divergence patterns with your peer.
   For each one, agree on the escalation channel (e.g., "PagerDuty
   service X" or "SRE slack channel Y") and the SLA.
6. Both sign the document (git commit with both handles is
   sufficient; a real signature line is better).
7. Set the review cadence on a shared calendar.

## Acceptance criteria

- `notes/mod-106/cooperation-contract.md` contains all ten
  required sections. Joint-sign-off thresholds have numbers, not
  placeholders.
- `observability/reconciliation.md` names concrete instruments
  on both sides and the three reconciliation events.
- Both parties' names appear on the document.
- The peer, reading the document cold, can:
  - Name three things they own unilaterally that are on the list.
  - Name three things you own unilaterally.
  - Name the three escalation patterns from chapter 05 and which
    one applies in a representative scenario (e.g., "p95 TTFT
    just doubled on a workload that used to hit cache — which
    divergence pattern are we in?"). Document the result of
    that walk-through in the note.
- Review cadence is set and on a shared calendar.

## Stretch goals

- **Scenario walk-throughs.** Beyond the three canonical
  divergences, draft two workload-specific scenarios: one where a
  product-driven envelope change would cross a joint-sign-off
  threshold, and one where an inference-side engine change would
  need your side's attention. Walk them through.
- **Cross-team dashboard.** Build a single dashboard (or at least
  a saved view in your existing one) that overlays the context-
  side hit-rate and the inference-side cache-occupancy on the
  same time axis. The quarterly review becomes "open the
  dashboard."
- **Managed-provider ticket template.** If you are on a managed
  provider, draft a template support ticket for the "billable
  high, serving low" divergence. Pre-fill the numbers you would
  include. Future-you will be glad.
- **Append to the trace.** Add a `cache_segment` field to the
  context-side trace (mod-111 will consume it) that identifies
  which cache boundary each call hit. The reconciliation surface
  becomes trace-level, not just aggregate.
