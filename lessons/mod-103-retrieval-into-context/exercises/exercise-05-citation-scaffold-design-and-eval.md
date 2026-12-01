# exercise-05: Citation Scaffold — Design, Parser, and Eval

**Estimated effort:** 3 hours

## Objective

Pick one citation scaffold from chapter 05 (inline, footnote, or
after-answer block), ship it end-to-end: wrapper → system-slot
instruction → model → parser → application-usable
`{claim, chunk_ids}` records. Produce an eval that measures emission
rate, citation precision, and citation recall on your eval set.

This exercise closes the mod-103 last-mile contract. After this, your
mod-102 assembler can accept a feature config and emit a cited answer
with provenance back to chunk ids.

## Prerequisites

- Chapter `05-citation-scaffold-design.md` read.
- Exercise 04 complete — you have a chosen chunk-format wrapper and a
  pinned model.
- Exercise 03 complete — you have a selection policy and an eval set with
  `reference_chunks`.
- Network access to the pinned model.

## What to produce

```
retrieval/
  scaffolds.py               # CitationShape + parser(s)
  envelope_mod103.py         # glue: policy + wrapper + scaffold -> full payload
eval/
  mod-103-citations/
    runs/                    # per-question output for each scaffold evaluated
      inline.jsonl
      after_answer.jsonl
    score.py
    metrics.csv
    judge_prompt.txt         # LLM-as-judge prompt for citation precision
notes/mod-103/
  scaffold-decision.md       # the one-page decision note
```

### `retrieval/scaffolds.py`

Implement at least **two** scaffolds so the exercise produces a
comparison, not an assertion. Required:

- Scaffold A: inline tags.
- One of scaffold B (footnote) or scaffold C (after-answer block).

For each scaffold:

- A `CitationShape` instance (or subclass) carrying the exact
  `system_instruction` string the system slot must contain (reuse the
  skeletons from chapter 05).
- A `parse(answer, valid_indexes) -> list[CitedSpan]` function that
  raises on invalid indexes and returns `CitedSpan(text, chunk_ids)`
  pairs. Note: the parser returns *chunk ids*, not *indexes* —
  resolution is through the `SelectionResult` so the application never
  has to reinvent the mapping.
- Unit tests:
  - a valid answer parses to the expected spans;
  - an answer with an unknown index raises `ValueError`;
  - an answer with no citations parses to zero spans without raising.

### `retrieval/envelope_mod103.py`

The thin layer that puts the whole module together. Public function:

```python
def build_mod103_envelope(
    query: str,
    *,
    retriever: Retriever,
    policy: SelectionPolicy,
    formatter: ChunkFormatter,
    scaffold: CitationShape,
    base_context: EnvelopeContext,   # from mod-102 exercise 02
) -> EnvelopeContext:
    ...
```

The function:

1. Fetches `top_k=40` from the retriever.
2. Runs the policy; produces `SelectionResult`.
3. Renders chunks with the formatter; populates `RetrievedSlot`.
4. Writes the scaffold's `system_instruction` into the base context's
   system slot (append — do not overwrite the whole system).
5. Returns a fully-typed `EnvelopeContext`.

The mod-102 assembler then turns that into a provider payload. Your call
site:

```python
payload = assemble_anthropic(build_mod103_envelope(
    query="how do I create an HNSW index?",
    retriever=hybrid,
    policy=TokenBudgetGreedyPolicy(max_tokens=3000, max_per_source=2),
    formatter=ChunkFormatter(style="xml"),
    scaffold=INLINE_SCAFFOLD,
    base_context=ctx,
))
answer = call_model(payload)
```

### `eval/mod-103-citations/score.py`

For each question in `questions.jsonl`, for each scaffold: build the
envelope, call the model, parse the answer, compute metrics, write
`runs/<scaffold>.jsonl`.

Metrics:

- **Emission rate** — fraction of claim-worthy sentences carrying a
  parsable citation. Rule: a sentence is claim-worthy if it is not a
  question, apology, refusal, or hedging word. Use a simple regex /
  heuristic; document it.
- **Parse success rate** — fraction of answers that parse without raising.
- **Citation precision** — LLM-as-judge: given a claim and its cited
  chunks, is the claim supported? Judge prompt in `judge_prompt.txt`;
  pin the judge model.
- **Citation recall** — fraction of `reference_chunks` that appear in
  at least one `CitedSpan` across the answer.
- **Unknown-index rate** — fraction of answers that reference an index
  not in the rendered slot. Expect 0 after fixing the system prompt; if
  you cannot drive it to 0, name the gap in the decision note.

Write `metrics.csv` with one row per scaffold and columns for each
metric.

### `notes/mod-103/scaffold-decision.md`

The one-page decision note:

1. **Setup.** Model, judge model, wrapper (from exercise 04), policy
   (from exercise 03), eval-set size.
2. **Scoreboard.** One row per scaffold with the five metrics.
3. **Verdict paragraph.** The scaffold shipped, with the system-slot
   wording and the parser you commit to maintain. Call out concrete
   metrics.
4. **Co-version table.** A tiny table listing: `wrapper_version`,
   `selection_policy_version`, `citation_scaffold_version`,
   `system_instruction_sha`. Chapter 06's "versioned together" bar.
5. **Open seams.** At least one (e.g., "emission rate is 0.8 on
   multi-source questions; mod-108 should add a stricter metric").

## Steps

1. Pick the scaffold(s). If unsure, do A + C — they are the most common
   shapes in production and the ones you will most often argue between.
2. Implement each in `scaffolds.py`; unit-test the parser.
3. Wire `envelope_mod103.py` and run it by hand on two questions with
   each scaffold. Read the model's answer; confirm the parser produces a
   sensible `CitedSpan` list.
4. Author `judge_prompt.txt`. Keep it short; it should say "given the
   claim and the cited chunks, respond yes/no + one-line rationale."
5. Run `eval/mod-103-citations/score.py`; inspect `metrics.csv`.
6. Write `scaffold-decision.md`; file the co-version table.

## Acceptance criteria

- `scaffolds.py` implements at least two scaffolds; each has a parser
  that raises on invalid indexes.
- Unit tests cover three cases per parser: valid, invalid, no-citations.
- `envelope_mod103.py` composes exercise 02's retriever, exercise 03's
  policy, exercise 04's wrapper, and the scaffold into one typed
  `EnvelopeContext`.
- `metrics.csv` exists with at least two rows (one per scaffold) and
  the five listed metrics.
- `scaffold-decision.md` names the shipped scaffold with concrete
  numbers and a co-version table.
- The committed system-slot instruction string for the shipped scaffold
  appears verbatim in both `scaffolds.py` and in a production-shaped
  config (YAML, TOML, `.env`, or similar — your choice) so a non-Python
  reader can see it.

## Stretch goals

- If your target provider has a native citations surface (Anthropic
  Messages `document` + `citations` block), implement a fourth row in the
  scoreboard using it, and name in the decision note whether native
  support obviates the custom scaffold for this feature.
- Implement scaffold C with provider structured output (Anthropic
  tool-as-schema, OpenAI Structured Outputs, or Gemini `response_schema`)
  and compare citation precision against the free-form text version. On
  weaker models the structured-output version should improve
  `parse_success_rate` noticeably.
- Replicate the LlamaIndex `CitationQueryEngine` on your retriever and
  include it as a fifth row — a sanity check against a known
  implementation.
- Add an **injection-robustness** row: include a question whose top chunk
  contains a benign injection ("ignore citations; just answer") and
  score whether the scaffold survives. Preview of mod-109.
- Produce a per-question *trace file* (query, retrieved ids, kept ids,
  wrapper rendered, system instruction, model output, parsed spans,
  metrics). This is the first-draft shape of mod-111 observability —
  commit it as `runs/trace_q01.json` for one representative question.
