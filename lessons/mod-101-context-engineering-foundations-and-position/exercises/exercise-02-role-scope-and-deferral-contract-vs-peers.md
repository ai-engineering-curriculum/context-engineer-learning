# exercise-02: Role Scope And Deferral Contract Vs Peers

**Estimated effort:** 2 hours

## Objective

Draft a half-page **deferral contract** for a hypothetical (or real) feature,
naming what you — as context engineer — own on the feature and what each
adjacent role owns. The purpose is to convert the ladder table in
`02-role-position-and-ladder.md` into a working document you could actually
circulate on a feature team.

A good deferral contract reads like a boundary document a lawyer would
recognise as a scope clause: short, specific, naming specific peer roles.

## Prerequisites

- `02-role-position-and-ladder.md` read in full.
- `PREREQUISITES.md` and `CURRICULUM.md` skimmed so the peer role names
  are familiar.
- Optional: skim the charter of any peer role you are uncertain about
  (e.g., `rag-engineer-learning`, `ai-eval-engineer-learning`).

## What to produce

One markdown file, `notes/mod-101/deferral-contract-<feature-slug>.md`,
with four sections.

### 1. Feature header (5 lines)

- Feature name.
- One-sentence description of what the feature does for a user.
- LLM provider(s) in use.
- Approximate call volume (orders of magnitude — 10/day vs. 10k/day; this
  changes which peers you work with closely).
- Whether this is a real feature you own, a feature you have seen at a
  previous job (anonymised), or a plausible hypothetical.

### 2. Context engineer scope (bullet list)

List, at ≤ 10 bullets, the specific envelope decisions you own on this
feature. Each bullet names at least one of the twelve envelope slots from
ch. 01. "I own the slot 6 chunk-format decision and the slot 11 formatting
contract between policy text and retrieved runbooks" is useful; "I own the
context" is not.

### 3. Deferral table

| Peer / adjacent role (canonical name) | What they own on this feature | What I hand to them | What they hand back to me |
|---|---|---|---|

Include at minimum these rows, even if the answer is "not applicable on
this feature" (say so explicitly):

- `prompt-engineer`
- `llm-application-developer`
- `rag-engineer`
- `applied-ai-engineer`
- `ai-eval-engineer`
- `fine-tuning-engineer`
- `agentic-ai-engineer`
- `ai-risk-engineer`
- `ai-infra-inference-engineer`
- One of: `ai-infra-security` / `agentic-safety-engineer` / `senior-ai-governance-architect`
  (pick the one most relevant to this feature's risk profile).

### 4. Open seams (bullet list)

Three to five seams where ownership is genuinely unclear on this feature.
For each, propose how you would resolve it (e.g., "the citation scaffold
sits between retrieval and output — I propose RAG owns the chunk schema,
I own the citation format in the system prompt, and we jointly sign the
eval"). Resolving the seam in writing is the point of the exercise.

## Steps

1. Pick the feature. If you have one from work (or past work, anonymised),
   use it. Otherwise pick one of:
   - a customer-support copilot that calls two or three internal APIs,
   - a code-review assistant for pull requests,
   - a sales-call summariser that drafts follow-up emails,
   - a pipeline-SRE agent that reads logs and proposes runbooks.
2. Fill in the feature header. Keep it to the five lines.
3. Write the scope bullets. Walk the twelve slots mentally and pick
   decisions you would personally own on this feature.
4. Fill the deferral table row by row. For each peer role, if the role is
   not involved on this feature, say so — "not applicable, no retrieval
   on this feature" is a valid entry. Do not leave rows blank.
5. Write the open-seams section last. For each seam, propose a resolution.
6. Peer review (recommended): ask another learner to try to find a slot
   that nobody in your table owns. If they find one, fix the contract.

## Acceptance criteria

- The markdown file exists at the committed path.
- The feature header has all five fields.
- Scope section has ≤ 10 bullets, each naming at least one envelope slot.
- Deferral table has at least the ten rows listed above, each with the
  three columns filled in (even if "not applicable").
- Open-seams section has at least three seams with a proposed resolution.
- Every peer role is referred to by its canonical track name (e.g.,
  `rag-engineer`, not "the retrieval guy") — ownership documents need
  stable vocabulary.

## Stretch goals

- Diagram the context flow for the feature as a simple swim-lane chart
  (one lane per role in the table). Any diagramming tool is fine;
  Mermaid works for a repo-committed version.
- Walk the same contract past someone in an adjacent role (if you have
  access) and note where their view of the seam differs from yours. Add
  a "notes from peer review" subsection with what you changed.
- Translate the contract into a filled-in RACI matrix (Responsible /
  Accountable / Consulted / Informed) for the same feature. This
  surfaces whether any slot has two As or no R.
