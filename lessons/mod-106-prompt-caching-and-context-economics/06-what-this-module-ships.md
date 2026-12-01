# What This Module Ships

## Motivation

Mod-101 produced the slot inventory. Mod-102 shipped a typed
assembler. Mod-103, mod-104, and mod-105 plugged retrieval, memory,
and tool definitions behind slots 6, 7, and 5. Mod-106 does the same
for slot 12 — the cache / economics layer sitting across the whole
envelope: a cross-provider reading of cache semantics, a reordered
envelope that actually hits the cache, a per-call budget sheet
product can read, a cost / latency / quality decision memo, and a
cooperation contract with the inference-engineer peer.

This chapter names the five artefacts your peer can inspect to tell
whether the module is done.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **Three-provider caching comparison note.** A side-by-side reading of Anthropic `cache_control` + TTL semantics, OpenAI automatic prompt caching, and Google Gemini `cachedContents`. Includes: the opt-in model, breakpoint / cache-object limits, TTL controls, write-premium shape, read-discount shape, minimum cacheable prefix, and observability surface for each provider. Primary-source cited; your current best-estimate numbers for write / read multipliers on the provider you ship against, pulled from the live pricing page with capture date. | Exercise 01 | Input to deliverables 3, 4, 5. Reference for every later mod-106 artefact. |
| 2 | **Cache-aware envelope reorder, with before/after delta table.** Pick one workload (typically the same one you carried from mod-103 / mod-104 / mod-105). Apply the chapter-02 four ordering rules. Instrument `cache_hit_tokens`, `cache_write_tokens`, `input_tokens` on every call. Commit a table: baseline (as-shipped) vs. reordered, with hit-rate, mean input $, mean total $, p50 / p95 time-to-first-token, and quality signal (from mod-108 posture if available; smoke pass/fail otherwise). | Exercise 02 | Baseline for deliverable 3 (budget sheet) and deliverable 4 (decision memo). |
| 3 | **Per-call token-budget sheet.** The chapter-03 markdown sheet for the same workload. One row per envelope component. Two cost columns: cold-call and cache-hit. Input subtotal, completion rows (tool-call turn and final-answer turn, p50 / p95), per-call total, per-session total. Token counts measured via the provider's tokenizer or counting endpoint (`tiktoken` / `messages.count_tokens` / `countTokens`). Unit prices pinned in a checked-in file with capture date. CI check that detects drift > ~5%. | Exercise 03 | Input to deliverable 4; input to project-102 / project-103 cost planning. |
| 4 | **Cost / latency / quality decision memo.** One page per the chapter-04 template. Current-state numbers. Pressure named (which of cost / latency / quality dominates for this workload this quarter). Four candidate moves scored on all three dimensions: more context, smarter retrieval, fine-tune, different model. Recommendation. Rollout + rollback bullets. Review date. Routed to the right approvers (product, `rag-engineer`, `fine-tuning-engineer`, security, inference-engineer per chapter 04's routing table). | Exercise 04 | Baseline for product sign-off on rollout. Input to project-103 end-to-end package. |
| 5 | **Cooperation contract with `ai-infra-inference-engineer`.** One page per the chapter-05 template. Owned-unilaterally lists (both sides). Joint-sign-off thresholds filled in with real numbers for the workload. Observability surfaces: context-side, inference-side, reconciliation. Escalation paths for the three canonical divergence cases. Co-signed by the peer. | Exercise 05 | Reference for every future mod-106-adjacent change. Reading-comprehension check against the `ai-infra-inference-engineer` track's KV-cache / batching material (linked in `resources.md`). |

Each deliverable is scoped so a peer who has read mod-101 through
mod-106 can clone the repo, swap in a new workload, and have the
pipeline produce the same five artefacts end-to-end.

## Quality bar

The bar for each artefact is:

- **Readable by a peer.** A reviewer who did not sit next to you
  can read deliverable 4 and name which of cost / latency /
  quality is dominating, and read deliverable 5 and mirror the
  owned-unilaterally lists back.
- **Measured, not asserted.** Deliverable 2 ships a baseline vs.
  reordered table with real numbers. Deliverable 3 ships a budget
  sheet whose tokens were counted with the provider's own tool
  and whose dollars reconcile against a recent real `usage`
  object. A claim without a table is a hunch.
- **Audit-dated.** Every deliverable that cites provider pricing or
  model ids carries a capture date and the URL it was pulled
  from. Prices and model ids drift; an undated number is
  misinformation.
- **Four-rule-compliant.** Deliverable 2's reordered envelope
  passes the chapter-02 rule 4 leak audit. Render two consecutive
  envelopes, truncate at the intended cache boundary, `diff` the
  bytes: no delta above the boundary.
- **CI-wired.** Deliverable 3's price file is pinned and under CI
  with a drift check. Deliverable 2's hit-rate instrumentation is
  wired to telemetry (mod-111 will consume it).
- **Co-signed.** Deliverable 5 is signed by both parties. If your
  stack uses a managed provider and the "inference engineer" lives
  at the provider, the signature is the internal peer who owns
  the serving-side integration or escalation path.
- **Routed, not centralised.** Deliverable 4 names the right peer
  per move. A memo that silently absorbs a `rag-engineer` or
  `fine-tuning-engineer` commitment without their sign-off is not
  done.

A good self-check: give deliverables 2, 3, and 4 to a peer. Have
them (a) read the ordering-delta table, (b) read the budget sheet
and name the per-session cost at cold vs. steady-state, (c) read
the memo and name which trade-off dimension dominates and the
recommended move. If that round-trip works in 20 minutes on a
fresh clone, the module is shippable.

## Not shipped by this module (and why)

- **KV cache / batching / speculative-decoding depth.** Deferred to
  `ai-infra-inference-engineer`. Chapter 05 writes the cooperation
  contract that routes those decisions; this module does not try
  to teach them.
- **Long-context strategy.** When the envelope you reorder still
  does not fit the window, mod-107 picks up sliding windows,
  summarisation ladders, LLMLingua compression, and the long-
  context layout.
- **Full eval posture.** Deliverable 2 and 4 include quality
  signals as a *check*, not as a methodology. Mod-108 covers
  Ragas / Promptfoo / Needle-In-A-Haystack / RULER / LongBench at
  depth and the attribution pipelines that follow.
- **Prompt-injection surface over caches.** A cached prefix that
  includes untrusted content inherits mod-109's surface. The
  context-security module picks up the threat model.
- **Observability stack at depth.** Mod-111 ships the context
  trace schema, LangSmith / Langfuse / Phoenix integration, and
  the OpenTelemetry GenAI conventions. This module names which
  three billable numbers must be on the trace.
- **FinOps at program scope.** Cost governance, tenant-level
  budgets, chargeback, and quota enforcement at team / org scope
  is mod-112's territory.
- **Reserved / batch / committed-use pricing.** Enterprise
  contracts shift the multipliers in the budget sheet. The
  *structure* of the sheet from chapter 03 accommodates them;
  the negotiation is procurement's.

The point of the "not shipped" list: mod-106 is deliberately
narrow. Resist the urge to turn this into the full FinOps and
serving-stack curriculum. The seams are documented so that when a
problem crosses one, the right peer is named.

## How to pace the twelve hours

A workable split:

- **Hours 1–2.** Read chapter 01. Do exercise 01 — read the three
  provider caching docs; produce the side-by-side comparison
  note with captured write / read multipliers from the live
  pricing pages.
- **Hours 3–5.** Read chapter 02. Do exercise 02 — pick the
  workload, apply the four ordering rules, instrument the three
  token numbers, run baseline vs. reordered, commit the delta
  table.
- **Hours 6–8.** Read chapter 03. Do exercise 03 — author the
  per-call budget sheet with real token counts, reconcile
  against a recent `usage` object, pin the price file, wire the
  CI drift check.
- **Hours 9–10.** Read chapter 04. Do exercise 04 — write the
  decision memo covering the four candidate moves against the
  same workload. Route to the right approver per the chapter-04
  routing table.
- **Hours 11–12.** Read chapter 05. Do exercise 05 — fill in the
  cooperation-contract template with the inference-engineer peer
  (or peer-equivalent). Co-sign.

## Reading forward

By the end of mod-106 you have:

- a three-provider caching comparison note,
- a reordered envelope with a before/after delta table,
- a per-call token-budget sheet that reconciles against real
  invoices and drift-checks in CI,
- a cost / latency / quality decision memo routed to product (and
  the right peers),
- and a cooperation contract with the inference-engineer peer that
  names ownership on both sides.

The next module (`mod-107-window-management-and-compression`) picks
up long-context layout, sliding windows, summarisation ladders, and
LLMLingua-style compression — the shape of the envelope when it no
longer fits the window. The cache-economics shipped here is a
precondition: compression trades off against cache boundary
placement (summarise too aggressively and the stable prefix
shrinks; preserve too much and the window overflows). Mod-107 reads
the ordering rules and the budget sheet from here directly.

Beyond mod-107: mod-108 picks up evaluation of the context-quality
impact of the mod-106 reorder (quality held, moved, which axis).
Mod-109 picks up the injection surface over cached prefixes.
Mod-110 picks up agent-loop cache behaviour (scratchpads are
volatile; which parts amortise). Mod-111 consumes the three
billable numbers (hit / write / read tokens) as context-trace
spans. Mod-112 picks up FinOps at program scope.

The budget-sheet discipline you install here — tokens counted with
the provider's tool, prices pinned with a date, CI drift-check —
is the same discipline every downstream module reads against.

## Summary

- Mod-106 ships five concrete artefacts: a three-provider caching
  comparison note, a cache-aware envelope reorder with a delta
  table, a per-call token-budget sheet, a cost / latency / quality
  decision memo, and a cooperation contract with the
  inference-engineer peer.
- The quality bar is "a peer can clone the repo, read the delta
  table, read the budget sheet, read the memo, name the
  trade-off, and mirror the cooperation lists back — inside 20
  minutes."
- The module is deliberately scoped: KV cache depth, long-context
  compression, full eval, injection surface, observability at
  depth, and program-scope FinOps are all downstream.
- The discipline shipped here — reorder, measure, budget, memo,
  co-sign — is the baseline every subsequent cost / latency / cache
  conversation reads against.
