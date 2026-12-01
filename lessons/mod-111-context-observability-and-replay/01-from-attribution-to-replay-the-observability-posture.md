# From Attribution to Replay — The Observability Posture

## Motivation — why mod-111 isn't a repeat of mod-108

Mod-108 gave the context engineer a metric set and an
attribution layer: context precision, context recall,
faithfulness, sufficiency, plus Phoenix trace tags that
condition end-task quality on which item was present in the
envelope. That stack answers *which item in the envelope moved
the score*. It is a diagnostic posture — tag-and-slice,
measured across a dataset, aggregated into a scalar a CI gate
can test.

Mod-111 is a different posture. The question it answers is
narrower, longer-lived, and more boring: *given only the trace
id from a production incident that happened months ago, can a
reviewer sitting at a desk today reproduce the exact bytes the
model read and the exact response — bit-for-bit where possible,
metric-equivalent where not?*

That is a forensic posture, not a diagnostic one. Attribution
tells you "the top-3 retrieved chunks lost precision on 42 % of
sessions"; replay tells you "here are the exact 4 712 tokens
call `trace-9f2c3b` sent to `claude-sonnet-4-5-20250929` at
`temperature=0.2` on 2026-11-14, here is the exact 318-token
response that came back, and here is the retrieval index
snapshot that would produce the same chunks if you re-ran the
retriever today." The difference is not just detail — it is
whether the trace survives long enough and in enough fidelity
that a future reviewer, without the author's head-state,
without the live production system, without the live retrieval
corpus, can still do the work.

This chapter names that distinction, installs the module's
three-step workflow, and sets the altitude boundary against
`ai-eval-engineer` so the rest of the module does not drift
into dashboard-engineering territory.

Chapter 02 picks up the per-call trace payload against the
OpenTelemetry GenAI semantic conventions. Chapter 03 picks up
LangSmith / Langfuse / Phoenix as the storage-and-query
backends. Chapter 04 picks up the retrieval-determinism
problem. Chapter 05 picks up envelope diffing. Chapter 06
wires regressions back into the mod-108 fixture set. Chapter
07 hands the broader observability program to the eval
engineer peer. Chapter 08 documents what ships.

## Attribution vs replay — the altitude distinction

Both postures read the same raw trace. What they ask of the
trace is different:

```
                    ┌──────────────────────────────┐
                    │     raw per-call trace       │
                    │  (envelope bytes, response,  │
                    │   retrieval i/o, tool calls, │
                    │   model id, decoding cfg)    │
                    └──────────────┬───────────────┘
                                   │
            ┌──────────────────────┴──────────────────────┐
            │                                             │
            ▼                                             ▼
   ┌─────────────────┐                           ┌────────────────┐
   │  mod-108 use    │                           │  mod-111 use   │
   │  (diagnostic)   │                           │  (forensic)    │
   ├─────────────────┤                           ├────────────────┤
   │ • tag each item │                           │ • pin every    │
   │   by slot       │                           │   input byte   │
   │ • aggregate     │                           │ • pin provider │
   │   metric by tag │                           │   + model +    │
   │ • condition     │                           │   decoding cfg │
   │   quality on    │                           │ • snapshot     │
   │   tag presence  │                           │   retrieval    │
   │ • dataset-scale │                           │   corpus       │
   │   (N calls)     │                           │ • single-call  │
   │                 │                           │   scale        │
   └─────────────────┘                           └────────────────┘
            │                                             │
            ▼                                             ▼
   "which slot moved                            "replay this one
    the aggregate score?"                        call end-to-end"
```

Three readings of this split:

1. **Scale is inverted.** Mod-108 cares about N ≈ 25–200
   calls aggregated to a scalar. Mod-111 cares about a single
   call, reproduced with high fidelity. The storage and schema
   decisions flow from that — mod-108 tolerates lossy tags;
   mod-111 does not.
2. **Shelf life is inverted.** A mod-108 run is good until the
   next envelope change (days to weeks). A mod-111 trace has
   to still make sense months after the model version is
   retired, the retrieval index is rebuilt, and the author has
   left the team.
3. **The failure modes are inverted.** A mod-108 trace that
   loses an item tag is a bad metric. A mod-111 trace that
   loses a decoding parameter is an un-reproducible call — the
   trace is unusable at its own job, no matter how good the
   tagging is.

Mod-108 and mod-111 share instrumentation code; they do not
share instrumentation *goals*. The chapter-02 payload design
makes that split concrete.

## The three-step mod-111 workflow

```
   ┌──────────────────────────────────────────────────────────┐
   │ step 1 — INSTRUMENT (ch. 02, ch. 03)                     │
   │ every LLM call emits a replay-ready trace:               │
   │   • full envelope bytes (system, retrieved, tools,       │
   │     memory, few-shots, user, prior turns)                │
   │   • response bytes + usage                               │
   │   • provider + model id + model version + decoding cfg   │
   │   • retrieval i/o (query, candidates, scores, top-k id)  │
   │   • cache-hit boundaries (mod-106)                       │
   │   • tool-catalog hash, memory-snapshot id, corpus rev    │
   └──────────────────────────────────────────────────────────┘
                                │
                                ▼
   ┌──────────────────────────────────────────────────────────┐
   │ step 2 — DIFF (ch. 05)                                   │
   │ given a "known-good" trace and a "regressed" trace:      │
   │   • align them by call position / role                   │
   │   • diff field-by-field: envelope slots, retrieval ids,  │
   │     tool-catalog hash, model version, decoding cfg       │
   │   • isolate the smallest field-set that changed          │
   │   • form a hypothesis: "the regression is in <field>"    │
   └──────────────────────────────────────────────────────────┘
                                │
                                ▼
   ┌──────────────────────────────────────────────────────────┐
   │ step 3 — PROMOTE (ch. 06)                                │
   │ convert the isolated regression into a mod-108 fixture:  │
   │   • bad envelope → labelled failing case                 │
   │   • good envelope → labelled passing case                │
   │   • add to Promptfoo / Ragas CI gate                     │
   │ the next envelope change that reintroduces the field     │
   │ pattern fails the gate, not production                   │
   └──────────────────────────────────────────────────────────┘
```

Three properties of this workflow matter for the rest of the
module:

1. **Step 1 is non-negotiable and expensive.** It is the one
   place the module spends tokens and storage. Chapter 02's
   payload spec is the single most-cited artefact in the
   module because every downstream chapter depends on it.
2. **Step 2 is a mechanical diff over a structured object,
   not a free-form investigation.** If step 1 produced a
   normalised envelope, step 2 is a field-level diff with
   known semantics per field. If step 1 produced free-form
   logs, step 2 is a vibes-check. The payload shape in ch. 02
   is what makes step 2 tractable.
3. **Step 3 is the bridge back to mod-108.** Without it the
   module is a graveyard of post-mortems. With it, every
   production regression becomes a permanent CI test. The
   handoff to mod-108 is in ch. 06.

## The replayability bar

A trace meets the mod-111 bar when, given the trace id alone,
a reviewer can:

- **(a) Reconstruct the full envelope bytes.** Not a summary.
  Not a token count. The actual string (or structured message
  list) sent to the provider. Every slot — system preamble,
  tool catalog, retrieved chunks, memory snapshot, few-shots,
  user turn, prior turns — present at the fidelity the provider
  received them.
- **(b) Re-run retrieval deterministically against the same
  corpus.** Not "run retrieval again today" — that returns
  different chunks if the corpus moved. "Run retrieval as of
  the corpus revision pinned in the trace, with the same
  query and the same top-k config, and get the same candidate
  list and the same scores (bit-for-bit for deterministic
  retrievers, bounded for approximate-NN ones)."
- **(c) Invoke the same provider + model version with the
  same decoding config.** `provider=anthropic`,
  `model=claude-sonnet-4-5-20250929`,
  `temperature=0.2`, `top_p=0.95`, `max_tokens=1024`, plus
  whatever provider-specific knobs applied (seed, service
  tier, system-cache hints). Model-id without a dated version
  is insufficient — providers deprecate.
- **(d) Get an output that either matches or differs in a
  measurable, bounded way.** With `temperature=0` and a seed
  where the provider honours it, outputs can match
  bit-for-bit. With `temperature>0` or without a honoured
  seed, outputs will differ; the replay still passes if the
  context-shaped metrics (mod-108) over a replay sample stay
  within a documented tolerance band. Chapter 02 names this
  the "bit-for-bit where possible, metric-equivalent where
  not" bar.

A trace that fails any of (a)–(d) is non-replayable. This
module takes a strong position: **a non-replayable trace is a
design smell, not a trace-system limitation.** The trace shape
can always be fixed; the typical causes — logging only the
rendered prompt and dropping the retrieved-chunk ids, logging
the model alias `claude-sonnet-4-5` without the dated suffix,
logging a corpus pointer without the corpus revision — are all
schema decisions the module teaches how to make correctly in
ch. 02 and ch. 04.

## The seams with neighbour modules

The trace shape mod-111 instruments does not live in
isolation. Three neighbour modules write *into* its payload
and have strong opinions about it:

- **mod-108 attribution (mod-108 ch. 05).** Every item in the
  envelope that mod-108 wants to tag must be addressable in
  the mod-111 trace — not just as "part of the system prompt"
  but as a typed item with a slot name, an id, and (where
  applicable) a source. The payload spec in ch. 02 is the
  union of the mod-108 tagging needs and the mod-111 replay
  needs. When they conflict (they rarely do), replay wins — a
  reviewer-months-later matters more than a cleaner tag
  schema.
- **mod-106 cache boundaries (mod-106 ch. 02).** The envelope
  layout for cache hits has an ordering contract. A replay
  that reconstructs the envelope bytes in a different order
  will miss cache and may receive different output even at
  `temperature=0` <!-- needs-research: confirm whether current
  Anthropic prompt-cache semantics affect generation
  determinism or only latency / cost; verify against current
  Anthropic prompt-caching documentation at capture date -->.
  Mod-111 traces must record the cache-breakpoint positions
  the call used, not just the final bytes. Chapter 04 covers
  this.
- **mod-110 agent trajectories (mod-110 ch. 03).** An agent
  call is N calls, not one. The mod-111 trace shape has to
  compose — a trajectory trace is a root span with N child
  call spans, each one individually replay-ready, plus the
  scratchpad / planner-state continuity between them. Chapter
  02's payload spec is designed to be the child-span shape;
  chapter 03 covers how the backends (LangSmith / Langfuse /
  Phoenix) parent them.

These three seams are why ch. 02 does not invent a payload
schema from scratch. It conforms to the OpenTelemetry GenAI
semantic conventions (the `gen_ai.*` attribute namespace)
where they exist, and extends them with mod-108 tag names and
mod-110 trajectory fields where they do not
<!-- needs-research: OTel GenAI semantic conventions are
stabilising; specific attribute names (gen_ai.request.model,
gen_ai.response.id, gen_ai.usage.*, gen_ai.prompt,
gen_ai.completion) and their stability status need to be
verified against the current OpenTelemetry Semantic
Conventions spec at capture date -->.

## What this module is *not* teaching

Spelled out so later chapters, and the peer tracks they route
to, sit at the right altitude:

- **Not the broader observability program.** Dashboards,
  alerts, SLOs, on-call rotations, cost-tracking widgets,
  weekly review surfaces, per-tenant drill-downs — the
  consumer-facing surface of the observability system —
  belong to `ai-eval-engineer` (peer, level 30). Mod-111 owns
  the per-call trace *shape* and the *replay* capability
  built on top. The eval engineer owns the program that
  consumes those traces at aggregate scale. Chapter 07
  documents the seam.
- **Not statistical methodology.** How to compare two
  distributions of traces, bootstrap confidence intervals on
  a metric delta between a known-good and a regressed
  population, power-analyse how many replay samples are
  needed to detect a bounded-difference regression at a given
  effect size — these belong to `model-evaluation-engineer`
  (peer, level 30, ML Engineering family). Mod-111 produces
  the data; the methodology for claiming "this is a
  statistically meaningful regression" is not this module's
  deliverable.
- **Not model-side regression debugging.** When replay shows
  the same input produced different output after a provider-
  side model refresh, the next step — characterising the
  model change, distinguishing capability regression from
  capability shift, filing it with the provider — belongs to
  the workforce-family peers (`applied-ai-engineer`,
  `prompt-engineer`). Mod-111's job ends at "the trace proves
  the model changed under us"; the follow-up is theirs.
- **Not provider-side tracing primitives.** Mod-111 treats
  LangSmith, Langfuse, and Phoenix as backends it writes into.
  The internals of those backends — their storage model,
  their query engine, their retention policies — are not
  deliverables of this module. Chapter 03 picks one as the
  reference implementation and names the others as valid
  substitutes; the choice is not the module's point.

## The three ownership questions, for observability

Same template as prior modules:

1. **Does it determine whether a specific production call is
   replayable?** Payload shape, model-version pinning,
   decoding-config capture, corpus-revision pinning, cache-
   boundary capture, envelope-diff tooling, regression →
   fixture promotion. **Context engineer owns it.**
   Chapters 02–06.
2. **Does it aggregate traces into a program-level surface?**
   Dashboards, alerts, cost / latency / quality SLOs, drift
   detection across the trace population, retention policy at
   the org scale. **`ai-eval-engineer` (peer, level 30) owns
   it.** Chapter 07.
3. **Does it make a statistical claim about the trace
   population?** Significance of a replay-sample delta,
   confidence intervals on a bounded-difference tolerance,
   power to detect a regression size.
   **`model-evaluation-engineer` (peer, level 30) owns it.**
   Chapter 07.

The context engineer runs the chapter-02–06 posture; routes
the chapter-07 seams; does not centralise either.

## Summary

- Mod-108 is diagnostic — tag items, slice metrics, isolate
  which slot moved. Mod-111 is forensic — capture a per-call
  trace at enough fidelity that a reviewer months later can
  replay it from the trace id alone.
- The replayability bar has four conditions: reconstruct the
  envelope bytes, re-run retrieval deterministically against
  the pinned corpus revision, invoke the same provider + dated
  model version with the same decoding config, and get an
  output that matches bit-for-bit where the sampling allows
  and sits inside a bounded metric tolerance where it does
  not.
- The module's workflow is three steps: instrument every call
  (ch. 02, ch. 03), diff a bad trace against a good one to
  isolate the field that moved (ch. 05), and promote the
  regression into a mod-108 CI fixture so it can never ship
  again (ch. 06).
- Mod-111 shares instrumentation with mod-108 but has stricter
  needs: single-call fidelity, multi-month shelf life, every
  field addressable. A non-replayable trace is a design smell,
  not a limit of the trace system.
- Seams with neighbour modules — mod-108 attribution tags,
  mod-106 cache boundaries, mod-110 agent trajectory spans —
  shape the payload schema. OTel GenAI conventions are the
  baseline; module-specific fields extend it.
- Chapter 02 picks up the per-call payload against the
  OpenTelemetry GenAI semantic conventions and is the first
  chapter that produces a trace artefact a later reviewer can
  use.
