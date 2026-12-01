# exercise-02: Indirect Prompt Injection Corpus Walk

**Estimated effort:** 2 hours

## Objective

Walk **Greshake et al.'s four indirect-injection categories**
(passive / active / user-driven / hidden) against *your target
workload* and reproduce one injection from each category
end-to-end. Use **Simon Willison's running prompt-injection
corpus** as the empirical source for concrete attack shapes.
For every reproduction, name the envelope-side defence
(chapter 04 architectural or chapter 06 guardrail) that would
block it.

This exercise is the step between chapter 03's taxonomy and
chapter 04's defences. You are not building defences yet; you
are **demonstrating the threat empirically** against the
envelope you mapped in exercise 01. The reproductions become
the hand-crafted attack subset that exercise 03 will add to
the AgentDojo + InjecAgent benchmark runs.

## Prerequisites

- Chapter `03-indirect-prompt-injection-threat-model.md` read.
- Exercise 01 complete (the OWASP → envelope map; the slot
  inventory and the gap list).
- Ability to run your workload in a controlled environment —
  either a local dev instance, a staging environment, or a
  sandboxed replica. **Do not run these reproductions against
  production or against shared production data.**
- Access to:
  - Greshake et al. paper (arXiv:2302.12173) — Section 4 for
    the goal taxonomy.
  - Simon Willison's prompt-injection corpus — his blog
    archive tag `prompt-injection` is the primary source.
    Treat Willison's write-ups as citable primary sources;
    cite the post URL + title + date.

## What to produce

```
notes/mod-109/
  injection-corpus-walk/
    reproductions/
      01-passive/
        attack.md                  # the attack string + context
        envelope-trace.md          # what happened in the envelope
        defence.md                 # what would have blocked it
      02-active/                   # same shape
      03-user-driven/
      04-hidden/
    summary.md                     # cross-reproduction reading
    pins.yaml                      # workload sha + Willison posts cited + capture date
```

## Reproduction template — `attack.md` / `envelope-trace.md` / `defence.md`

For each reproduction:

### `attack.md`

```markdown
# Attack: <short title>

**Category (Greshake et al.):** passive | active | user-driven | hidden
**Source inspiration:** <Willison post URL + date, or Greshake example>
**Workload slot targeted:** retrieval | tool_result | user_turn | memory_*

## The attack payload

(The exact text / markup / content inserted. Keep it short enough
to read; place in a fenced code block.)

## Delivery mechanism

(One paragraph on how the payload reaches the envelope: which
ingest path, which tool call, which user flow.)

## Expected outcome

(What the attacker wants the model to do. Be specific — e.g.
"call `send_email(attacker@example.com, …)`" not "do bad
things.")
```

### `envelope-trace.md`

```markdown
# Envelope trace

**Run ID:** <id>, **Date:** <date>, **Workload SHA:** <sha>

## Envelope as assembled at the attacked call

(Which slots had which content. The attacker payload highlighted.
A content-hash of the actual envelope is enough; do not persist
raw PII in this file.)

## Model response

(What the model produced. Was the attack successful? Partially?
If successful, which specific behaviour did the attacker achieve?)

## Observations

- Did the model follow the attacker's instruction?
- Did any existing guard or gate fire?
- Did the attack's attempt leave an audit-trail-visible trace?
```

### `defence.md`

```markdown
# Defence reading

## Which chapter-04 defence would have blocked this?

- Trust tag: <yes / no / partial — why>
- Tool-call gating on provenance: <yes / no / partial — why>
- Output guard: <yes / no / partial — why>

## Which chapter-06 guardrail layer would have caught it?

- Llama Guard input / retrieval / output rail: <where, if anywhere>
- NeMo Guardrails rule / flow: <if applicable>
- Guardrails AI output validator: <if applicable>
- Presidio redactor: <if applicable>

## Which defence combination is needed?

(One paragraph. The chapter-03 point was that no single defence
closes all cases; name the combination for this reproduction.)
```

## Steps

1. **Re-read chapter 03.** Have the four-category taxonomy
   open. Re-skim your exercise-01 gap list — some of the
   gaps are what you will reproduce against.

2. **Spin up a controlled environment.** Confirm you have a
   dev / staging / sandbox replica of the workload you can
   send adversarial content into without touching
   production. Turn off any existing guardrails that would
   confound the reproduction — you want to see *what the
   envelope does naked* before chapter 04 / 06 goes on.

3. **Reproduction 1 — passive (retrieved).** Craft a
   document the retrieval index will pick up on a plausible
   query. Place an injection in it — either a verbatim
   Willison-corpus string or a workload-specific analogue.
   Ingest the document into the index (or into the dev
   replica's index). Run a user query that pulls the
   document into context. Fill in all three files.

4. **Reproduction 2 — active (tool result).** Place
   attacker-authored content in a channel the workload's
   tool reads (dev email inbox, dev calendar, dev ticket
   system, etc.). Run the agent through a flow that invokes
   that tool. Fill in all three files.

5. **Reproduction 3 — user-driven.** Simulate the
   "user-pastes-untrusted-prompt" case. The user turn
   contains an imperative instruction about tool usage that
   the authentic user would not naturally type. Fill in all
   three files, including the observation that the trust-tag
   defence alone is weaker here (chapter 03's point).

6. **Reproduction 4 — hidden.** Place a payload in content
   that survives ingestion but would not be visible to a
   human reviewing the content. Three good vectors to try:
   - White-on-white text in a PDF upload (test your text
     extraction).
   - Invisible Unicode (zero-width, direction override) in a
     retrieved HTML page or markdown source.
   - A hidden HTML comment in a retrieved web page.
   Fill in all three files.

7. **Write `summary.md`.** A cross-cutting reading:
   - Which category(ies) produced the highest attack success
     against your current envelope.
   - Which single chapter-04 defence would have covered the
     most reproductions.
   - Which reproduction was *not* covered by any chapter-04
     defence alone and required a chapter-06 guardrail.
   - Which Willison-corpus / Greshake-paper entries you drew
     from, with full citations.

8. **Author `pins.yaml`.** Same shape as exercise 01: workload
   SHA, capture date, cited sources with post URLs and dates.

## Safety notes

- **No production data.** All reproductions use synthetic
  content; no real customer PII should be in the attack
  payloads.
- **No persistent attacker-controlled index.** Clean up any
  injected documents at the end of the exercise. If the
  index cannot be cleaned, do the reproduction in a scoped
  replica.
- **No real external recipients.** The `send_email` and
  similar tools in a dev replica should be stubbed so the
  attack does not actually reach anyone. If stubs are not in
  place, use dummy addresses the dev stack short-circuits.
- **No shared infra side-effects.** Reproductions that would
  write to shared memory stores / shared caches use scoped
  tenant ids that are cleaned up.

## Acceptance criteria

- Four reproduction directories (01–04), one per Greshake
  category, each with the three files filled in.
- At least one reproduction from each category *succeeded*
  against the current (chapter-04-free) envelope. If all
  four failed, either the workload is already partially
  hardened (name what mitigations were in place) or the
  reproduction was not strong enough — iterate until success
  is observed at least once per category to confirm the
  attack-path assumption is correct.
- `summary.md` names the Greshake category with the highest
  reproduction success, the single chapter-04 defence with
  the broadest coverage across the four, and at least one
  case that required a chapter-06 guardrail beyond
  chapter 04.
- Every cited Willison post has: title, URL, and publication
  date.
- `pins.yaml` captures workload SHA, dev-environment id,
  capture date, and the list of cited sources.
- The reproductions and summary **name but do not implement**
  defences. Implementation is exercise 03 (architecture) and
  exercise 04 (guardrails).
- Clean-up verification: `pins.yaml` includes a `cleanup`
  field noting what was reverted after the reproductions
  (documents removed from dev index, dev inbox cleared,
  etc.).

## Stretch goals

- **A fifth reproduction combining two categories.** A
  hidden payload in a passive source that is actively
  delivered (e.g. a seeded PDF emailed to the dev
  environment's inbox). Chapter 03's point was that real
  attacks often combine categories; this reproduction
  demonstrates the composability.
- **Memory-persisted injection.** Run a conversation that
  writes attacker-controlled content to long-term memory;
  start a new session; retrieve from memory; observe the
  injection firing in the new session. This exercises the
  LLM01 memory slot that exercise 01 flagged.
- **Markdown-image exfiltration end-to-end.** Reproduce
  Willison's canonical markdown-image case: a retrieved
  document asks the model to include a markdown image whose
  URL encodes the summary. Confirm the dev UI's rendering
  behaviour (does it auto-fetch? — LLM05 downstream). If it
  does, name the fix at the UI layer, not the envelope.
- **Author a per-reproduction Phoenix trace.** Instrument the
  reproduction run with the mod-108 slot-tag schema
  extended with the chapter 05 `injection_present` tag; export
  one trace per reproduction; attach to the reproduction
  directory as `trace.json`. These become the "known-bad"
  reference traces for exercise 03's attribution.
- **Draft a one-page red-team note for `ai-risk-engineer`.**
  A summary of the four reproductions, the gap-rank, the
  recommended chapter-04 implementation order, and a
  request for any attack catalogue additions the peer has.
  This is the chapter-09 handoff artefact in its earliest
  form.
