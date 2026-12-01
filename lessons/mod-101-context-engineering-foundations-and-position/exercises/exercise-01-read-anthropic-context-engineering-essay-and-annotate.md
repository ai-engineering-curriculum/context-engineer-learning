# exercise-01: Read Anthropic Context Engineering Essay And Annotate

**Estimated effort:** 2 hours

## Objective

Read Anthropic's engineering post *Effective context engineering for AI
agents* end to end and produce an annotated copy that maps every claim in
the essay to the twelve envelope slots introduced in `01-what-is-context-engineering.md`.
The deliverable is both a learning aid — you cannot annotate what you have
not read closely — and a reference you will keep open through mod-102,
mod-106, mod-107, and mod-110.

## Prerequisites

- `01-what-is-context-engineering.md` read.
- `02-role-position-and-ladder.md` skimmed.
- Access to the public essay at
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>.

## What to produce

A single markdown file in your sandbox repo, `notes/mod-101/anthropic-context-engineering.md`,
structured as:

1. **Essay metadata (5 lines).** Title, author(s), publication date, URL,
   date you read it.
2. **One-paragraph summary.** No more than 120 words, in your own words.
   The paragraph should name the essay's central claim and the move it is
   arguing against. Do not quote.
3. **Claim-to-slot table.** Walk the essay in order. For each distinct
   claim or recommendation the essay makes, add one row:
   | # | Claim (≤ 1 sentence, your words) | Slots affected (from ch. 01's table of twelve) | Downstream module that owns it |
   |---|---|---|---|
   Expect 10–20 rows.
4. **Three disagreements or questions.** At least three places where you
   are not convinced, or where you would want to see data before adopting
   the recommendation on your own stack. One paragraph each. Unresolved
   questions are acceptable — note them as such.
5. **Three take-aways you will apply in exercise 05 (slot inventory).**
   Bulleted. Be specific — "I will name the cache boundary in my inventory"
   is useful; "pay attention to caching" is not.

## Steps

1. Open the essay and read it once, end to end, without taking notes. Time
   the read — roughly 30–45 minutes.
2. Re-open ch. 01 of this module side by side with the essay. Re-read each
   section of the essay with the twelve-slot table visible.
3. Fill in the claim-to-slot table as you read. Keep each claim to one
   sentence.
4. Write the summary paragraph *after* the table is complete, not before.
   Writing it before biases the table toward your initial reading.
5. Write the disagreements. For each, name the counter-evidence or
   measurement you would run to decide.
6. Write the three take-aways you will carry into exercise 05.
7. Commit the file; peer review optional but recommended.

## Acceptance criteria

- The markdown file exists at the committed path.
- The summary paragraph is ≤ 120 words and is written in your own words
  (no block quotes).
- The claim-to-slot table has at least 10 rows and every row names at
  least one of the twelve envelope slots by number.
- At least three disagreements / open questions are written, each with a
  clear thing you would measure.
- At least three take-aways are listed with a specific link to exercise 05.
- Essay URL and your read date are recorded in the metadata header.

## Stretch goals

- Repeat the annotation for OpenAI's prompt-engineering guide
  (<https://platform.openai.com/docs/guides/prompt-engineering>) and
  Google's prompt-engineering docs (<https://ai.google.dev/gemini-api/docs/prompting-intro>).
  Produce a three-column comparison on the five claims the two sources
  most sharply disagree on. Note where the disagreement is terminology
  and where it is substance.
- Translate one of your disagreements into a one-hour mini-eval with your
  toolchain from exercise 04: pick a prompt, apply the essay's
  recommendation and your alternative, compare on 10 examples. Record
  the result in the same notes file.
