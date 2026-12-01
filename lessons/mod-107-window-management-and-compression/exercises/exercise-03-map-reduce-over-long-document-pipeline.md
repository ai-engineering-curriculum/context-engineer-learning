# exercise-03: Map Reduce Over Long Document Pipeline

**Estimated effort:** 2 hours

## Objective

Build a chapter-03 map-reduce pipeline over a long, document-
shaped input that exceeds your target model's effective length.
Pick a task shape (extract / summarise / aggregate), chunk the
document against *effective* length (not advertised length),
run map in parallel, reduce correctly, and measure cost /
latency / quality against two baselines: naïve window-stuff and
single-pass.

The deliverable is a working pipeline and a four-line table that
shows map-reduce beats window-stuff on quality at the same
answer-length budget.

## Prerequisites

- Chapter 03 read.
- Chapter 01 read and exercise 01 completed — you know the dead
  zone on your model, and you have an effective-length estimate
  for at least one task shape.
- Access to a document that is at least 2× the model's
  effective length on your chosen task. Candidates:
  - A long public document (a 300-page policy document, a long
    legal filing, a book from Project Gutenberg).
  - A LongBench or NarrativeQA sample that fits the chosen
    task shape.
  - A repository's codebase (if the chosen task is
    repo-shaped code analysis).

## What to produce

```
src/mod107/mapreduce/
  __init__.py
  chunker.py          # boundary-aware chunker (chapter 03)
  map_reduce.py       # map(), reduce(), tree_reduce()
  refine.py           # refine() — optional, enable with --refine

notes/mod-107/
  mapreduce/
    pipeline-config.yaml      # task, model id, chunker config, probe
    baseline-stuff.jsonl      # naïve: paste the whole doc in one call
    baseline-single-pass.jsonl # paste the doc in one call at the advertised limit
    pipeline.jsonl            # the map-reduce run
    delta-table.md
    report.md
```

## Design decisions to make explicit

Written in `report.md` § Design before coding:

1. **Task shape.** One of: extract (find all X), summarise
   (produce a one-page summary), aggregate (count / sum).
   Pointwise QA is **not** in scope for this exercise — use
   mod-103 for that.
2. **Model id.** With capture date.
3. **Effective length estimate** on the chosen task shape. Cite
   exercise 01 if applicable; otherwise run a short probe to
   estimate (RULER multi-value or similar).
4. **Chunker config.** Boundary (heading / paragraph / line /
   token), target tokens per chunk (below effective length
   with margin), overlap tokens.
5. **Map prompt.** Written out. Includes keep/drop policy or
   extraction schema.
6. **Reduce path.** Single-pass, tree reduce, refine, or code.
   Justify the choice.
7. **Quality probe.** Task-shape-matched metric. Examples:
   - Extract: recall against a ground-truth list of items.
   - Summarise: rubric-scored coverage of a fixed set of
     required points.
   - Aggregate: exact match on the aggregate scalar.

## Starter scaffold

Chapter 03's code examples are the starter. Fill in the
provider-specific bits (parallel execution, usage logging) for
your stack:

```python
from dataclasses import dataclass
import asyncio

@dataclass
class ChunkerConfig:
    boundary: str
    target_tokens: int
    overlap_tokens: int
    tokenizer: callable

@dataclass
class PipelineConfig:
    model_id: str
    task: str                # "extract" | "summarise" | "aggregate"
    map_instructions: str
    reduce_instructions: str
    reduce_mode: str         # "single" | "tree" | "code" | "refine"
    quality_probe: str

async def run_pipeline(doc_text: str, cfg: PipelineConfig,
                       chunker_cfg: ChunkerConfig, model):
    chunks = chunk_document(doc_text, chunker_cfg)
    mapped = await asyncio.gather(*[
        model.generate(system=cfg.map_instructions, user=c.text) for c in chunks
    ])
    if cfg.reduce_mode == "single":
        joined = "\n\n".join(m.text for m in mapped)
        return await model.generate(system=cfg.reduce_instructions, user=joined)
    if cfg.reduce_mode == "tree":
        return await tree_reduce(mapped, cfg.reduce_instructions, model)
    if cfg.reduce_mode == "code":
        return code_reduce_for_task(cfg.task, mapped)
    if cfg.reduce_mode == "refine":
        return await refine(chunks, cfg, model)
    raise ValueError(cfg.reduce_mode)
```

## What to measure — the delta table

Three runs. Same document, same task, same quality probe:

1. **Baseline A — naïve window-stuff.** Paste the whole doc into
   the prompt. Expect this to either fail (overflow) or
   degrade (chapter 01 dead zone, effective-length exceeded).
2. **Baseline B — single-pass truncation.** Paste the first N
   tokens of the doc up to the advertised limit. Measures the
   cost of "model eats as much as it can."
3. **Map-reduce.** The pipeline. Measures chapter-03's claim
   that decomposition beats stuffing on documents past
   effective length.

Per run, capture:

| Metric | Stuff | Single-pass trunc. | Map-reduce |
|---|---|---|---|
| Model calls per doc | | | |
| Total input tokens | | | |
| Total output tokens | | | |
| Total $ per doc | | | |
| p50 end-to-end latency (s) | | | |
| p95 end-to-end latency (s) | | | |
| Quality probe score | | | |
| Did the call overflow? | | | — |

## Acceptance criteria

- The chunker respects natural boundaries where available
  (headings / paragraphs / function boundaries). Pure
  token-count chunking is a fallback; the report explains
  when and why it was used.
- Chunk size stays below the measured *effective* length from
  exercise 01 or a comparable probe, not the advertised
  maximum. The report cites the number.
- Map calls execute in parallel. Serial map on a many-chunk
  document is not accepted (except for the `refine` branch,
  which is serial by design).
- Reduce path is justified. If reduce is a code step (dedup,
  merge, sum), that is the right call and the report says so;
  if reduce is a model call, the chosen single-pass / tree
  justification is stated.
- Map-reduce beats both baselines on quality at the same
  answer-length budget, or the exercise explicitly identifies
  that it does not (and why — this is a real finding).
- Cache economics: shared map instructions sit above the
  chunk text in each map call, and the cache-hit-rate across
  the N map calls is reported.
- Total cost per document is in the delta table and reconciles
  against a real provider `usage` object.

## Stretch goals

- **Run both map-reduce and refine on a narrative document.**
  Compare quality. Chapter 03 claims refine wins when order
  matters; test the claim.
- **Multi-document variant.** Extend the pipeline to run over
  a *set* of documents (map per document, reduce across
  documents). Measures whether the chapter-03 pattern
  generalises from a single long doc to a corpus.
- **Gemini `cachedContents` path.** For the summarise or
  extract task, create a `cachedContents` out of the
  (map-instruction + document) prefix, and run many different
  questions against the same cache. Measures the chapter-05
  Gemini layout claim against a real workload.
- **Boundary-bleed probe.** Deliberately plant an entity
  across a chunk boundary (an entity named in the last line
  of chunk `i` and referenced in the first line of chunk
  `i+1`). Measure recall at different overlap sizes to
  calibrate the overlap knob.
- **Tree-reduce vs. single-pass at scale.** Chunk a very long
  document so that single-pass reduce overflows. Switch to
  tree reduce. Measure the depth of the tree, the per-level
  input-token budget, and the quality delta.
