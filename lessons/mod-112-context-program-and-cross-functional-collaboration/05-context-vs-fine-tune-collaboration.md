# Context-vs-Fine-Tune — Collaboration with the Fine-Tuning Engineer

## Motivation — the one decision that leaves the discipline

Every other chapter of this module keeps the artefact inside
context engineering. This one does not. The context-vs-fine-
tune decision is the single question where the right answer is
sometimes "stop engineering context and go change weights."
When that is the right call, the context engineer's job is to
*hand off cleanly, with evidence* to `fine-tuning-engineer`
(peer, level 30) — not to defend the envelope to the death.

Two framings that justify the chapter's posture:

- **Context engineering is the usual *first* alternative
  considered.** The CURRICULUM.md ownership rule names this
  explicitly: "the usual first alternative considered —
  bigger, smarter, more-structured context before new
  weights." A context engineer who never routes to fine-
  tuning is as suspect as a fine-tuning engineer who never
  routes to context. Both roles have a bias; the
  collaboration is the counterweight.
- **The decision framework is already in the curriculum —
  mod-107.** Chapter 05 does not reinvent it. Mod-107's
  "many-shot ICL as a budget trade-off" chapter installs the
  framework; this chapter installs the *handoff ritual*: how
  the context engineer reads the evidence, writes the memo,
  and routes to the fine-tuning engineer when the framework
  points there.

The chapter's load-bearing content is the evidence packet
shape and the handoff ritual. The decision framework itself
is the mod-107 reference; re-read it before using this
chapter.

## The decision framework, in one picture

Lifted from mod-107 and compressed to the four-quadrant form
a context engineer uses to classify a given regression or new
requirement:

```
                                CAPABILITY GAP
                                       │
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         │                             │                             │
         │ A. KNOWLEDGE GAP            │ B. STYLE / FORMAT GAP       │
         │ "model doesn't know X"      │ "model knows but phrases    │
         │                             │  wrong"                     │
         │                             │                             │
         │ default: CONTEXT            │ default: CONTEXT            │
         │   add retrieval, add        │   add few-shots, tighten    │
         │   memory, pin fact in       │   schema, system-prompt     │
         │   preamble                  │   the voice                 │
         │                             │                             │
         │ escalate to FT if:          │ escalate to FT if:          │
         │   - fact is uniform and     │   - the format is uniform   │
         │     known at train time     │     and the many-shot       │
         │   - retrieval cost too high │     window is too expensive │
         │   - fact is behavioural,    │   - the voice is a brand    │
         │     not retrievable         │     asset the model must    │
         │                             │     carry without few-shot  │
         ├─────────────────────────────┼─────────────────────────────┤
         │ C. REASONING / SKILL GAP    │ D. SAFETY / POLICY GAP      │
         │ "model can't do the task"   │ "model does the wrong       │
         │                             │  thing on a specific input" │
         │                             │                             │
         │ default: CONTEXT (CoT /     │ default: CONTEXT (guardrail │
         │   scratchpad / tool-use /   │   stack, trust tags,        │
         │   decomposition)            │   output guards)            │
         │                             │                             │
         │ escalate to FT if:          │ escalate to FT if:          │
         │   - task is known at train  │   - the policy is a hard    │
         │     time and specific       │     rule the model must     │
         │   - many-shot ICL is more   │     carry in-weights        │
         │     expensive than a        │   - prompt-level guards are │
         │     distilled model         │     bypassable              │
         │                             │                             │
         └─────────────────────────────┴─────────────────────────────┘
```

Four readings:

- **The default is always context.** The quadrant's first
  line is "default: context." A fine-tune is never the
  first attempt; it is an escalation that requires
  evidence.
- **The escalation criteria are specific, not vibe-based.**
  "Retrieval cost too high" has a number; "many-shot window
  is too expensive" has a token budget. Chapter 05 does not
  escalate on gut.
- **The quadrant classifies the *gap*, not the solution.**
  Quadrant A ("knowledge gap") is a classification of what
  is wrong. Both the context default (retrieval) and the
  fine-tune escalation (distill the fact in-weights) are
  solutions to quadrant-A problems; the framework picks
  between them.
- **Many-shot ICL is the pressure bridge.** The frontier
  context engineering gets to before fine-tuning becomes
  the better answer is "many-shot in-context learning at
  budget." Mod-107 ch. 05 is the reference. If the
  many-shot budget has been exercised and the gap remains,
  context engineering has tried its best shot.

## When to escalate — the evidence bar

The context engineer does not route a fine-tune on a vibe.
The route-out requires four concrete pieces of evidence, all
in the design doc's §10 (open questions) and packaged into
the chapter-05 memo:

1. **The gap is quadrant-classified.** A, B, C, or D, with
   a one-sentence justification tied to the mod-108 metric
   that fails.
2. **The context-side path has been exercised to the
   escalation criterion.** For quadrant A: retrieval has
   been tuned, the retrieval cost sheet is on record, the
   context recall has a measured ceiling, and that ceiling
   is below the target. For quadrant B: few-shot and
   system-prompt-voice interventions have been tried, with
   mod-108 attribution numbers showing the ceiling. For
   quadrant C: scratchpad / decomposition / tool-use have
   been tried; mod-110 experience points at ceiling. For
   quadrant D: the guardrail stack is deployed, the
   red-team ASR number is on record, and it is not
   improving with context-side fixes.
3. **The economic case is quantified.** Tokens per call,
   dollars per call, latency per call under the many-shot
   or heavy-context solution, versus a credible estimate
   of tokens per call under a fine-tuned alternative. If
   the fine-tune number is "unknown," the memo is
   incomplete.
4. **The maintenance story is credible.** A fine-tuned
   model has its own cost: data curation, training-run
   maintenance, drift monitoring, eval set extension,
   deprecation planning. If the memo does not name who
   owns those, the fine-tune is a regression loaded onto
   another role.

All four pieces live in the context engineer's artefacts —
§7 eval plan, §6 cost sheet, §10 open questions, mod-111
replay traces — before the memo is written. If an item is
missing, the memo is not ready; more context-side work is
the right first step.

## The handoff memo — a fixed shape

The memo is the artefact. Two to four pages, in a fixed
template so the fine-tuning engineer can read it the same
way every time.

```
┌──────────────────────────────────────────────────────┐
│ CONTEXT-VS-FINE-TUNE MEMO                            │
│                                                      │
│ 0. Header                                            │
│    feature, author, co-signer, date, version         │
│                                                      │
│ 1. The gap                                           │
│    quadrant (A/B/C/D), one-paragraph description,    │
│    mod-108 metric(s) that are below target           │
│                                                      │
│ 2. The context-side baseline                         │
│    what shipped, current cost sheet, current eval    │
│    numbers, specific ceiling evidence                │
│                                                      │
│ 3. What context-side still has in reserve            │
│    the interventions the context engineer has NOT    │
│    tried, with a one-line reason each (why not or    │
│    why insufficient)                                 │
│                                                      │
│ 4. The fine-tune hypothesis                          │
│    which gap the fine-tune is intended to close,     │
│    what the training data would look like, what the  │
│    evaluation would be, what the production cost     │
│    looks like                                        │
│                                                      │
│ 5. Economic comparison                               │
│    side-by-side table: tokens, $, latency, quality   │
│    under three columns — current context, best-case  │
│    context-only, best-case fine-tuned                │
│                                                      │
│ 6. Maintenance comparison                            │
│    who owns the artefact, what drift monitoring      │
│    looks like, what deprecation looks like, how the  │
│    eval suite extends                                │
│                                                      │
│ 7. Recommendation                                    │
│    one of: (a) keep context, with named next step    │
│    (b) escalate to fine-tune, with named owner       │
│    (c) hybrid (context-primary, fine-tune for X)     │
│                                                      │
│ 8. Open questions                                    │
│    things the fine-tuning engineer needs from the    │
│    context engineer, with owners and dates           │
└──────────────────────────────────────────────────────┘
```

Three rules for the memo:

- **Co-sign both ways.** The memo is drafted by the context
  engineer and reviewed by the fine-tuning engineer; both
  names are on it. A memo without a co-sign is a context
  engineer's position paper, not a joint decision artefact.
- **Pick a specific recommendation.** "It's complicated"
  is not an answer; "keep context with the retrieval-rerank
  intervention planned for next quarter" is an answer, as
  is "escalate to fine-tune; `fine-tuning-engineer-X`
  owns the next step." Hybrid is an answer as long as it
  pins the slice.
- **Date it and expire it.** The economic numbers age.
  Memos older than six months without a re-read are stale;
  bump the version or mark `status: expired` and re-draft
  before using.

## Worked example — quadrant B style gap

An illustration, not a prescription. The example is kept
generic; a real memo cites real numbers from the pipeline.

> **Feature.** Multi-turn support chat that must respond in
> the company's brand voice ("warm, concise, and always
> close the conversation with a specific next step").
>
> **Gap.** Quadrant B. The model follows the preamble's
> brand-voice instruction ~75 % of the time. Mod-108
> faithfulness-to-voice-rubric judge pegs out at 0.78 across
> all context-side interventions; target is 0.92. Context
> recall and sufficiency are at target.
>
> **Context-side baseline.** Preamble is 420 tokens of brand
> voice + role framing. Six few-shots at 180 tokens each
> (~1080 total) have been added with 0.03 improvement. A
> JSON-schema-constrained response structure (`next_step`
> field required) lifted the "close with a next step"
> sub-rubric from 0.68 to 0.95 but did not touch tone. Cost
> sheet: 1500 cached preamble tokens + 1080 few-shot
> tokens, cache-hit ratio 72 %, per-call $0.0084.
>
> **Reserve.** Mod-107 many-shot could extend to 20 few-
> shots (~3600 tokens). Preliminary one-row test shows
> marginal 0.02 gain per 6 extra shots; projected ceiling
> ~0.84 at 20 shots. The context engineer judges this
> insufficient.
>
> **Fine-tune hypothesis.** A LoRA adapter on
> `claude-sonnet-4-5` trained on ~2000 curated
> before-voice / after-voice pairs sourced from the
> company's own historical support corpus. Target: 0.92
> faithfulness-to-voice at <0.5 % latency delta vs base;
> the preamble drops from 420 to ~140 tokens; the six
> few-shots are removed. <!-- needs-research: confirm LoRA
> adapter availability on hosted Anthropic models at your
> capture date; the fine-tuning options Anthropic exposes
> have changed and the exact product name may differ. -->
>
> **Economic comparison.**
>
> | metric                | context-best | fine-tune-best |
> |-----------------------|--------------|----------------|
> | input tokens / call   | 2580         | 1340           |
> | $ / call              | $0.0084      | $0.0051        |
> | p50 latency / call    | 740 ms       | 760 ms         |
> | voice faithfulness    | 0.84 (est)   | 0.92 (target)  |
> | quality on non-voice  | at baseline  | risk of drift  |
>
> **Maintenance comparison.** Context: owned entirely by CE,
> preamble revised quarterly, no retraining. Fine-tune:
> owned by FT engineer, data curation on a quarterly cadence,
> re-train on model-base updates, requires an additional
> eval slice to detect on-target voice without off-target
> quality regression.
>
> **Recommendation.** Hybrid. Context keeps the preamble at
> 140 tokens (brand-voice floor); a LoRA adapter on
> `claude-sonnet-4-5` carries the voice fluency into
> weights. `fine-tuning-engineer-X` owns the adapter and
> extends the eval suite with a voice-off-target slice.
> Context engineer owns the preamble and the eval slice
> that checks the slot-level invariants.

The illustration is not evidence a fine-tune is warranted;
it is a template a reader can adapt. The real memo in a real
team cites real numbers from a real eval run; §5's numbers
are the commitment.

## When the context engineer should *not* escalate

Three cases where the memo should recommend "keep context":

- **The gap is specific and local.** A quadrant-A knowledge
  gap on three facts does not warrant a fine-tune; it
  warrants three retrieval entries or three preamble lines.
  Fine-tuning for three facts is a sledgehammer.
- **The fine-tune hypothesis is underspecified.** If the
  memo's §4 is "we would train on some data and the model
  would be better," there is no hypothesis. Close the memo;
  re-open when the hypothesis is testable.
- **The maintenance story is unsustainable.** If the
  context-side intervention has one owner (the CE) and the
  fine-tune would require a new owner the team does not
  have, the honest answer is "keep context" even if the
  fine-tune is technically better. Owning a weights
  artefact without a weights owner is a time bomb.

A memo that recommends "keep context" is a successful memo,
not a failed one. The decision is the artefact; the direction
is not pre-determined.

## When the escalation goes the other way

The symmetric case: the `fine-tuning-engineer` writes a memo
pushing for a *context* shift, not a weights shift. This is
real and happens at the quadrant-B / quadrant-C boundary:
the FT engineer looks at the training data and concludes the
cleanest fix is a context-side change (a system-prompt tweak,
a tool-definition rewrite, a retrieval format change). Two
rules for this direction:

- **The CE reads the memo on the same template.** No
  special shape for inbound memos. The CE's §7 recommendation
  is "yes, adopt the context-side change," or "no, keep the
  current context," with the same evidence bar.
- **The CE owns the context-side implementation.** The FT
  engineer identifies the change; the CE authors it, runs
  the chapter-04 code-review policy on it, and lands it. A
  cross-role PR where the FT engineer writes the
  context-side code without the CE in the review is the
  wrong shape.

The symmetric case is why the handoff is a *collaboration*,
not a routing. Either role can originate the memo; both
sign.

## Routing beyond the pair — when to widen

Two expansions of the collaboration the chapter names so
later chapters do not surprise:

- **`prompt-engineer` joins the quadrant-B case.** When the
  gap is voice / format / tone, the `prompt-engineer`
  altitude is where the surgical context-side work happens.
  The memo widens to three signatures; the context engineer
  chairs, the fine-tuning engineer and the prompt engineer
  co-sign.
- **`ai-eval-engineer` joins any memo with a new eval
  slice.** Both the context-side extension (voice-off-target
  slice) and the fine-tune extension (on-target-voice +
  non-regression slice) require eval-suite changes the eval
  engineer owns. Looping them in at memo-draft time saves a
  back-and-forth at review time.

`senior-ai-governance-architect` is not looped into the
memo; a fine-tune has governance implications (training-data
provenance, bias audit) that `ai-risk-engineer` and
counsel handle at the governance level. The ch. 05 memo is
an engineering decision; the governance roll-up is a
separate thread.

## Three memo anti-patterns

Named so the chapter 06 post-mortem can cite them without
re-arguing:

1. **"Fine-tune as a wishlist."** The memo recommends
   fine-tune, nobody actually commits owner/time/budget, and
   the memo sits in the design doc as "we should fine-tune
   this." Six months later the context-side problem is still
   there and the memo is a receipt that nobody cares. Fix:
   a fine-tune recommendation without a named FT-engineer
   owner and a start date is not a recommendation; it is an
   open question.
2. **"Fine-tune as prestige."** The memo picks fine-tune
   because it is the more impressive artefact, not because
   the quadrant-escalation criterion is met. The context-
   side reserve in §3 is unfilled or dismissed. Fix: the
   co-signer (FT engineer) is responsible for pushing back
   when §3 is thin; a co-sign on a prestige memo is the FT
   engineer's integrity cost.
3. **"Context-first dogma."** The memo always recommends
   context, regardless of the economic comparison in §5.
   The quadrant-A knowledge gap with a 10:1 cost
   disadvantage in context is a legitimate fine-tune route;
   refusing it is the context engineer's dogma. Fix: the
   co-signer (FT engineer) pushes back when §5 is being
   ignored; the CE's "context-first" is a prior, not a
   verdict.

## Summary

- The context-vs-fine-tune decision is the one artefact
  where the right outcome is sometimes "leave context
  engineering." The context engineer's job is to route
  cleanly, with evidence, not to defend the envelope to
  the death.
- The decision framework is mod-107's four-quadrant model
  (knowledge, style, reasoning, safety) with context-as-
  default and fine-tune-as-escalation. The chapter does not
  reinvent it; it installs the handoff ritual on top.
- The escalation evidence bar is four pieces: quadrant
  classification, context-side exercised to ceiling,
  economic comparison, maintenance story. Missing a piece
  means the memo is not ready; more context work is the
  right first step.
- The handoff memo has eight sections: header, gap,
  baseline, reserve, hypothesis, economic comparison,
  maintenance comparison, recommendation + open questions.
  Co-signed by context engineer and fine-tuning engineer.
  Dated, versioned, expires at six months.
- The memo can recommend keep-context, escalate-to-FT, or
  hybrid. "Keep context" is a successful memo. The direction
  is not pre-determined.
- The symmetric case — FT engineer pushing for a context
  change — uses the same template; either role can
  originate, both co-sign; the CE owns the context-side
  implementation.
- Widenings: `prompt-engineer` joins quadrant-B memos;
  `ai-eval-engineer` joins any memo with a new eval slice.
  `senior-ai-governance-architect` is not looped into
  individual memos; governance roll-up is a separate thread.
- Three anti-patterns: fine-tune-as-wishlist, fine-tune-
  as-prestige, context-first-dogma. The co-signer is the
  structural counterweight to each.

Chapter 06 picks up the context slice of post-incident
reviews — the other place where context-side ownership
gets tested and where the fine-tune seam sometimes
re-opens.
