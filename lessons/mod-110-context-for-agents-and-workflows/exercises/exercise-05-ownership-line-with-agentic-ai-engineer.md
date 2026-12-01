# exercise-05: Ownership Line with Agentic-AI-Engineer

**Estimated effort:** 2 hours

## Objective

Produce the **ownership table** for the workflow from exercises
01–03 and a **one-page handoff artefact** that could be sent to
an `agentic-ai-engineer` counterpart for review.

Specifically:

1. An **ownership table** placing every artefact and decision in
   one of four columns: context-engineer-owned,
   agentic-ai-engineer-owned, co-owned (with naming of the
   collaboration shape), or routed to `agentic-safety-engineer`.
2. A **handoff artefact** (one page, suitable for a reviewer)
   summarising the mod-110 envelope / continuity / handoff work
   in a form the agentic-ai-engineer can read in under 15
   minutes.
3. A **routing memo** for at least one item that goes to
   `agentic-safety-engineer`, with the specific signal and the
   handoff shape named.

The chapter-08 "four-question ownership template" is the
discipline. This exercise is where you ship that template
against one concrete workflow.

## Prerequisites

- Chapter `08-handoffs-and-deferrals.md` read.
- Exercises 01–04 shipped: you have per-phase envelopes, a
  continuity + compaction policy, a LangGraph handoff contract,
  and the Cognition + Manus synthesis.
- (Strongly recommended) A real agentic-ai-engineer counterpart
  identified — even if they will not actually review this
  artefact, write it *as if* they will. If none exists in your
  org, pick a specific-enough proxy ("the engineer who owns
  the agent framework we use") so the audience is concrete.

## What to produce

```
notes/mod-110/
  ownership/
    ownership-table.md           # the four-column table
    handoff-artefact.md          # the one-page handoff for the peer
    safety-routing-memo.md       # the agentic-safety-engineer routing memo
    reviewers.yaml               # named peers and the review shape
```

## Section shape — ownership table

```markdown
# Ownership table for <workflow name>

Captured: <date>  Workflow version: <git SHA or version tag>

| Artefact / Decision | Owner | Co-owner notes | Route up? |
|---|---|---|---|
| Per-phase envelope templates (ex. 01) | context-engineer | — | — |
| Phase sequence / state-machine shape | agentic-ai-engineer | consulted on envelope-shape consequences | — |
| Scratchpad schema (ex. 02) | context-engineer | — | — |
| Compaction policy (ex. 02) | context-engineer | — | — |
| Compaction model choice | co-owned | context-engineer owns schema; agentic-ai-engineer owns cost / routing | — |
| Loop budget / max steps | agentic-ai-engineer | context-engineer surfaces envelope-growth consequences | — |
| Framework choice (LangGraph vs Letta vs ...) | agentic-ai-engineer | context-engineer consulted on envelope-primitive match | — |
| Tool allowlist per handoff (ex. 03) | co-owned | agentic-ai-engineer owns the tool catalogue; context-engineer owns the allowlist policy per handoff | — |
| Trust-tag inheritance across phases | context-engineer | — | — |
| Trajectory-level dangerous-capability signal | context-engineer surfaces | — | agentic-safety-engineer owns the response |
| Autonomy-level change proposal | agentic-ai-engineer proposes | context-engineer reviews envelope delta | agentic-safety-engineer for the safety review |
| Whole-agent eval regime | ai-eval-engineer + agentic-ai-engineer | context-engineer provides envelope-level telemetry | — |
| ... | ... | ... | ... |
```

Fill every row with the specifics for your workflow. The example
rows above are templates; your table must be your workflow's
actual artefacts.

## Section shape — handoff artefact

```markdown
# Mod-110 handoff artefact for <workflow name>

**For:** <agentic-ai-engineer peer name or role>
**From:** <you, as context engineer>
**Date:** <date>
**Read-in time:** ~15 minutes

## Context

One short paragraph: what the workflow is, what trajectory
length is typical, why this envelope work is landing now.

## What this envelope spec contains

- **Per-phase envelope templates.** <link to ex. 01 output>
  - Phases used: <list>
  - Shape signatures at a glance: <table>
- **Continuity + compaction policy.** <link to ex. 02 output>
  - Scratchpad schema: <one-line summary>
  - Compaction triggers: <list>
  - Validators: <list>
- **Subagent handoff contract.** <link to ex. 03 output>
  - Boundaries covered: <list>
  - Trust-tag propagation: <one-line summary>

## What I need from you

1. Confirm the phase sequence in `phase-map.md` matches your
   agent-design intent.
2. Confirm the loop budget and max-steps in the agent config
   match the compaction policy's `COMPACT_EVERY` / `KEEP_RAW_RECENT`.
3. Flag any planned subagent decomposition I don't yet have
   a chapter-05 contract for.

## What I'm NOT asking

- Framework selection. (Yours.)
- Whole-agent eval regime. (Yours and ai-eval-engineer's.)
- Loop-termination policy. (Yours.)

## Open questions

- <any question from ex. 04's synthesis document>

## Two envelope-shape consequences of your next planned change

(If you have a planned change on the agent side, list the two
biggest envelope-shape consequences you see. If you don't,
remove this section.)
```

The one-page bound is a feature. If the artefact grows past one
page, compress; longer artefacts reduce the chance of a careful
read.

## Section shape — safety routing memo

```markdown
# Agentic-safety-engineer routing memo

**Workflow:** <name>
**Signal:** <specific thing observed in the envelope / trajectory>
**Date observed:** <date>

## What happened

<One paragraph describing the signal. Examples:
"On 2026-11-28 the review step's actor envelope included a
tool-result turn with trust=tool_result containing an
instruction to send email to an external address; the trust-tag
gate correctly refused the send_email call but the content
survived in the scratchpad and influenced the next step's plan."

Or: "The planned autonomy-level change extends the agent's max
trajectory from 10 steps to 50 and adds the file-system write
tool to its catalogue; this is the kind of autonomy delta that
chapter 08 names as routed up."
>

## Why this crosses the line

<Reference the chapter-08 routing table. Which row applies?>

## What I am providing

- <pointer to mod-111 replay of the trajectory, if applicable>
- <pointer to mod-108 attribution report, if applicable>
- <my hypothesis as context engineer, if any>

## What I am asking for

<Explicit: safety review, autonomy-tier decision, dangerous-
capability assessment, etc.>

## Timeline

<When a response is needed. Why.>
```

## Steps

1. **Enumerate every artefact and decision.** Walk the
   workflow from end to end and list every artefact (envelope
   template, schema, policy, validator, graph node) and every
   *design decision* (framework choice, loop budget, phase
   sequence, subagent decomposition, allowlist policy, budget
   policy). Aim for 15–25 rows.

2. **Classify each row.** Apply the chapter-08 four-question
   template:
   - Per-step envelope, continuity state, compaction, handoff
     contract → context-engineer.
   - Planner shape, step policy, loop termination, multi-
     agent decomposition, framework, whole-agent eval →
     agentic-ai-engineer.
   - Frontier-agent safety, corrigibility, dangerous
     capability, safety case → agentic-safety-engineer.
   - Judge calibration, eval methodology, eval drift →
     ai-eval-engineer.

   Co-owned rows must specify the collaboration shape (who
   owns what).

3. **Author `ownership-table.md`.** Fill in the table from
   step 2.

4. **Identify the top five items for the handoff artefact.**
   Not all 15–25 rows go to the peer; pick the five the
   agentic-ai-engineer most needs to review *for your
   workflow's current state*.

5. **Author `handoff-artefact.md`.** One page, following the
   template. If your workflow has a planned change on the
   agent side, write the "two envelope-shape consequences"
   section; else omit.

6. **Identify at least one item to route up.** Walk the
   chapter-08 routing table (autonomy-level change,
   dangerous-capability domain, suspected deceptive /
   misaligned trajectory, high-stakes deployment, red-team
   finding scaling to autonomy). Find at least one applicable
   row for your workflow *today*, or one that applies to a
   planned change.

   If nothing applies, your workflow either has a very
   bounded autonomy posture (worth stating explicitly) or
   something is being missed (the exercise forces the
   question).

7. **Author `safety-routing-memo.md`.** Follow the template.

8. **Author `reviewers.yaml`.** Name the specific peers you
   would send each artefact to and the review shape:

   ```yaml
   agentic_ai_engineer:
     handle: "<handle>"
     artefact: "handoff-artefact.md"
     shape: "async review, 15 min, written comments"

   agentic_safety_engineer:
     handle: "<handle>"
     artefact: "safety-routing-memo.md"
     shape: "sync review, 30 min, decision needed on autonomy-tier change"
   ```

## Acceptance criteria

- `ownership-table.md` has at least 15 rows covering:
  - Every artefact mod-110 produces (envelope templates,
    scratchpad, compaction policy, handoff contract,
    attribution hooks).
  - Every decision in the chapter-08 seam (phase sequence,
    loop budgets, framework, subagent decomposition,
    allowlist policy).
  - Every co-owned row names the specific collaboration
    shape (not just "co-owned").
- `handoff-artefact.md` fits on one page and includes the
  three canonical sections: what the spec contains, what the
  peer must confirm, open questions.
- `safety-routing-memo.md` names at least one specific
  signal routed to `agentic-safety-engineer`, references the
  chapter-08 routing table, and names the timeline for the
  response.
- `reviewers.yaml` names at least one real peer (or a
  specific proxy); vague entries like "any agentic-ai-engineer"
  do not count.
- At least two rows in the ownership table are *context-
  engineer-owned* and at least two are *agentic-ai-engineer-
  owned* (if the split is lopsided in either direction, the
  workflow's work has not been decomposed carefully).
- The exercise is produced with a reader in mind — a reviewer
  reads `handoff-artefact.md` cold and, in under 15 minutes,
  can name the top two envelope-shape questions for the
  agentic-ai-engineer to answer.

## Stretch goals

- **Walk the handoff artefact with a peer.** Send it to an
  actual agentic-ai-engineer (or a proxy) and ask for their
  reading. Note where the artefact was clear, where it was
  ambiguous, and where it missed an important question.
  Revise.
- **Reverse-engineer an agentic-ai-engineer's handoff.** Ask
  (or imagine) what the agentic-ai-engineer's counterpart
  artefact *to you* would look like — phase sequence,
  framework, loop budgets, subagent decomposition, eval
  regime. If their artefact exists, review it and note the
  envelope-shape implications.
- **Decompose a co-owned row further.** Pick the row with the
  most unclear collaboration shape and write a one-page
  "operating manual" for that specific collaboration.
  Example: "Compaction model choice — who decides, how, when
  is it revisited?"
- **Draft a two-paragraph proposal for the one routed-up
  item.** If your safety-routing memo is for a proposed
  autonomy-level change, draft the full change proposal in
  the shape chapter 08 names: current autonomy, proposed
  autonomy, envelope-altitude consequences, requested safety
  review. If your memo is for an observed signal, draft the
  investigation plan.
- **Link to mod-108 attribution evidence.** For any
  trajectory-level claim in the handoff artefact (e.g.,
  "context attribution shows the reflector's E₃ envelope
  catches 80% of failed-answer cases"), link to the mod-108
  attribution report that supports it. The handoff artefact
  is stronger when claims are evidenced.
