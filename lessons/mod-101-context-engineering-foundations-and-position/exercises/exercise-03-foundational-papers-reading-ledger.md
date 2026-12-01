# exercise-03: Foundational Papers Reading Ledger

**Estimated effort:** 3 hours

## Objective

Produce a **reading ledger** — four one-page notes, one per paper — covering
the four foundational context-shaping papers from `03-foundational-papers.md`:

1. Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large Language
   Models* (arXiv:2201.11903).
2. Wang et al., *Self-Consistency Improves Chain-of-Thought Reasoning in
   Language Models* (arXiv:2203.11171).
3. Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models*
   (arXiv:2210.03629).
4. Bai et al., *Constitutional AI: Harmlessness from AI Feedback*
   (arXiv:2212.08073).

The ledger is the reference you will reach for during mod-102 (assembly),
mod-105 (tool definitions and ReAct), mod-108 (evaluation), and mod-109
(policy text). It is not a summary of each paper for its own sake — it is
a working artefact that converts each paper into envelope decisions.

## Prerequisites

- `03-foundational-papers.md` read.
- Comfortable reading one short ML paper in a sitting (see
  `PREREQUISITES.md`).

## What to produce

One markdown file per paper, in your sandbox repo:

- `notes/mod-101/paper-01-cot-wei-2022.md`
- `notes/mod-101/paper-02-self-consistency-wang-2022.md`
- `notes/mod-101/paper-03-react-yao-2022.md`
- `notes/mod-101/paper-04-constitutional-ai-bai-2022.md`

Each file follows the same template:

### Header (5 lines)

- Paper title (exact).
- Author list (first + "et al." is fine).
- arXiv ID + publication year.
- URL.
- Date you read it.

### Four-line core (one line per label)

- **Claim.** One sentence a reviewer would accept as "yes, that is the
  point."
- **Setup.** Model(s), tasks, baselines.
- **Why it holds.** The mechanism in your own words, one sentence.
- **Envelope consequence.** Which of the twelve slots this paper changes
  how you design, and how.

### Reproduction note (≤ 5 lines)

A short note on *how you confirmed the pattern on a current model* using
your toolchain from exercise 04. This does not need to reproduce the
paper's metrics; it needs to confirm the *shape* of the claim on a modern
provider:

- CoT: run a reasoning-style question zero-shot and with a 2-shot
  chain-of-thought prompt; note whether the answer changed. For reasoning
  models (Claude extended thinking, OpenAI reasoning models), note
  whether an explicit CoT prompt adds anything.
- Self-Consistency: sample N=5 completions; majority-vote the answer;
  note whether aggregation changed the result.
- ReAct: wire one toy tool and run a 2-step thought → action →
  observation loop; capture the trace.
- Constitutional AI: write a 5-line "constitution" and test the model
  against a prompt that violates one of the rules; note the refusal
  shape.

Keep the artefacts committed under `notes/mod-101/reproductions/`.

### Disagreements or caveats (2–4 bullets)

Where the paper's recipe does or does not survive on today's models.
Examples (do not copy these verbatim — write your own):

- "Reasoning models' own thinking may already cover the CoT scaffold;
  explicit CoT text must be evaluated per task, not assumed."
- "Self-Consistency assumes an aggregable answer; chat-style free text
  is often not aggregable without a judge."

### Carry-forward

One sentence that names which downstream module in this track picks the
paper up and why. (E.g., "ReAct's thought → action → observation shape
is the dominant pattern in mod-105 and mod-110.")

## Steps

1. Read each paper in one sitting. Do not take notes on the first pass.
2. On the second pass, fill in the four-line core.
3. Do the reproduction note using your exercise-04 toolchain. Keep the
   runs short (5–10 examples each). Commit the reproduction scripts.
4. Write the disagreements. These should reflect your reading of the
   paper against 2026-era models, not a general critique.
5. Write the carry-forward. Reference a specific module by number and
   name.

## Acceptance criteria

- Four markdown files exist at the committed paths.
- Each has the header + four-line core + reproduction note +
  disagreements + carry-forward.
- Each file links its reproduction script(s) under
  `notes/mod-101/reproductions/`, and the scripts run against your
  exercise-04 toolchain without errors.
- Every "envelope consequence" line names at least one of the twelve
  envelope slots from ch. 01.
- No file exceeds roughly one printed page; the point is density, not
  length.

## Stretch goals

- Add a fifth entry for *Lost in the Middle* (Liu et al., 2023;
  arXiv:2307.03172). It is the single most-cited finding in mod-107 and
  reading it here is a natural extension of the ledger.
- Add a sixth entry for *MemGPT* (Packer et al., 2023; arXiv:2310.08560).
  It is the opening reading for mod-104.
- Translate each paper's claim into a one-sentence "if you see X in a
  design doc, ask Y" review heuristic you would apply in a code review
  this week.
