# Map-Reduce Composition Over Long Documents

## Motivation

Chapter 02 shaped the conversation-shaped input. This chapter
shapes the document-shaped input: a 400-page contract, a 2-million-
line log bundle, a chapter book, a repository. The common feature:
**no time axis** — the input is an object with structure (sections,
chapters, directories), not a sequence of turns.

Three bad defaults a context engineer must refuse:

- **"Just paste the whole thing."** Even at a 1M window, chapter
  01's effective-length and lost-in-the-middle results say the
  model will not read evenly across it. On most providers, most
  task shapes, most of the document will not survive the
  attention budget.
- **"Retrieval will handle it."** Mod-103 retrieval works when the
  question fits a top-K chunk search. It does not work for
  whole-document questions like "summarise the terms of this
  contract" or "list every function that calls `db.commit()`."
  The semantic space over the full document is too wide for
  top-K.
- **"Fine-tune on the document."** Fine-tuning does not make the
  document available to inference; it biases weights. Mod-107
  routes the context-vs-fine-tune decision in chapter 06; the
  answer for "I need to reason over *this document* right now" is
  almost never fine-tuning.

Map-reduce is the primitive that answers the remaining shape:
decompose the document into pieces the model *can* read, apply a
per-piece transform (map), and combine the per-piece outputs into
a document-level answer (reduce). Two variants matter — parallel
map-reduce and sequential **refine** — and chapter 03 covers both.

## The three shapes of document-scale tasks

Before composition, the taxonomy of workloads this chapter serves:

| Shape | Example | Right composition |
|---|---|---|
| **Extract** — find all occurrences of X in the document | "List every clause that references data retention." | Map(extract) → Reduce(union / dedup). |
| **Summarise** — produce a document-level artefact | "Summarise this 300-page policy document in one page." | Map(local summary) → Reduce(merge summaries), or Refine. |
| **Aggregate / count** — compute a document-level scalar / small set | "How many defendants are named?" "What is the total settlement?" | Map(extract per chunk) → Reduce(aggregate). |

A fourth shape — *pointwise QA over a document* — is where mod-103
retrieval wins, not map-reduce. If the question is "what does
section 4.2.1 say about X", chunk + retrieve; map-reduce is
over-engineered for that.

## The vocabulary

Three operations on a chunked document. Pick the two that fit the
task.

### Map

Apply a per-chunk transform. The transform's output is typically
shorter than the input chunk (summary, extraction list, score).
Map is inherently parallel: every chunk's map call is independent
of every other.

```python
def map_step(chunks: list[Chunk], instructions: str, model) -> list[str]:
    """Apply the transform to each chunk independently. Parallel-safe."""
    return [model(prompt=f"{instructions}\n\n{chunk.text}") for chunk in chunks]
```

In production: parallelise with `asyncio.gather`, a thread pool,
or batch APIs where available. Serial map on a 500-chunk document
is a latency disaster.

### Reduce

Fold the per-chunk outputs into a single document-level answer.
Reduce is *not* parallel-safe in general — the fold is a
sequence — but it is often parallelisable as a *tree* (reduce
pairs, then reduce the pairs' outputs, etc.).

```python
def reduce_step(mapped: list[str], instructions: str, model) -> str:
    """Fold mapped outputs into a single answer.

    Two implementations below — pick by the size of the mapped list.
    """
    joined = "\n\n".join(mapped)
    if count_tokens(joined) < model.effective_context:
        # Single-pass reduce: cheapest and highest quality when it fits.
        return model(prompt=f"{instructions}\n\n{joined}")
    # Tree reduce: pair up until a pass fits.
    while len(mapped) > 1:
        next_level = []
        for i in range(0, len(mapped), 2):
            pair = "\n\n".join(mapped[i:i+2])
            next_level.append(model(prompt=f"{instructions}\n\n{pair}"))
        mapped = next_level
    return mapped[0]
```

Two design decisions buried in that function:

- **Single-pass reduce is preferred when it fits.** A single
  reducer sees all the mapped outputs at once and can resolve
  cross-chunk references. Tree reduce loses some of that.
- **Tree reduce keeps each level inside the model's effective
  context.** Chapter 01's effective-length number is the *actual*
  budget; the pair size is tuned so that each level's prompt
  (joined pair + instructions + overhead) stays inside it.

### Refine

A **sequential** alternative to reduce. Instead of folding all
mapped outputs at the end, carry a running answer and update it
chunk-by-chunk:

```python
def refine(chunks: list[Chunk], initial_instructions: str,
           refine_instructions: str, model) -> str:
    """Build a running answer by walking the chunks in order."""
    answer = model(prompt=f"{initial_instructions}\n\n{chunks[0].text}")
    for chunk in chunks[1:]:
        answer = model(prompt=(
            f"{refine_instructions}\n\n"
            f"CURRENT ANSWER:\n{answer}\n\n"
            f"NEW CHUNK:\n{chunk.text}"
        ))
    return answer
```

Refine is the right shape when **order matters** and **context
carries forward**. Examples: narrative summary (the later
chapters depend on characters established earlier); code-review
walkthrough (later files reference earlier ones). It is the wrong
shape when chunks are independent — then map + tree-reduce beats
it on both cost and latency, and avoids the "early-chunk framing
locks in the answer" failure mode where refine cannot recover
from a misleading first chunk.

## The three canonical pipelines

Three pipelines that cover the great majority of document-scale
tasks.

### Pipeline A — map → reduce (parallel, independent chunks)

```
┌──────┐  ┌──────┐  ┌──────┐          ┌─────────────┐
│ ch 1 │  │ ch 2 │  │ ch N │          │             │
│  map │  │  map │  │  map │ ──────▶  │  reduce     │ ──▶ answer
└──────┘  └──────┘  └──────┘          │  (single-   │
   │         │         │               │   pass or   │
   └─────────┴─────────┘               │   tree)     │
       parallel                        └─────────────┘
```

Use when: chunks are independent, task is extract / summarise /
aggregate, document fits chunk layout without cross-chunk
references.

### Pipeline B — map → tree-reduce (large output, many chunks)

Same as A, but reduce is a tree because the concatenated map
outputs do not fit the model's effective context. Cost is roughly
`O(N)` map calls plus `O(N)` reduce calls at tree-reduce; latency
is `O(log N)` once the map step is parallelised.

Use when: pipeline A overflows at reduce time.

### Pipeline C — refine (sequential, order-sensitive)

```
ch 1 ──▶ init ──▶ ans₁
                   │
ch 2 ──▶ refine ───┘──▶ ans₂
                        │
ch 3 ──▶ refine ────────┘──▶ ans₃
                            │
...                         ▼
                        final answer
```

Use when: order matters and later chunks modify earlier
conclusions. Slower (`O(N)` serial model calls), higher quality on
narrative-style tasks, more fragile to misleading early chunks.

## Chunking — the step every pipeline depends on

Chunking is where the context engineer lives *before* the map
call. The three-decision checklist:

1. **Chunk unit.** Natural boundaries first (chapters, headings,
   function definitions, log-event boundaries). Token-count
   boundaries only as a fallback.
2. **Chunk size.** Below the model's effective length by enough
   margin that the map prompt (chunk + instructions + any
   examples) fits comfortably. A chunk at 95 % of effective length
   leaves no room for instructions or for the model's own
   reasoning space.
3. **Chunk overlap.** Overlapping chunks (10–20 % overlap) are a
   cheap insurance against boundary-straddling items: an entity
   named right at a chunk boundary is otherwise cut in half.
   Overlap costs tokens and introduces deduplication work in
   reduce, so it is a tunable knob, not a default.

A concrete chunker, with the three decisions explicit:

```python
@dataclass
class ChunkerConfig:
    boundary: str                    # "heading" | "paragraph" | "line" | "token"
    target_tokens: int               # per-chunk budget; stays below effective_context
    overlap_tokens: int              # usually 10–20 % of target_tokens
    tokenizer: Callable[[str], int]  # the provider's own tokenizer, not an estimate

def chunk_document(doc: Document, cfg: ChunkerConfig) -> list[Chunk]:
    boundaries = find_boundaries(doc, cfg.boundary)
    chunks = pack_until_budget(doc, boundaries, cfg.target_tokens)
    if cfg.overlap_tokens:
        chunks = add_overlap(chunks, cfg.overlap_tokens)
    return chunks
```

Anti-patterns in chunking that bite map-reduce pipelines:

- **Fixed-size chunking that cuts mid-sentence.** Map calls get
  mangled fragments; map outputs are low-quality; reduce
  inherits the noise.
- **Chunks far below effective length.** Over-chunking inflates
  the number of model calls without buying quality. If chunks are
  100 tokens and effective length is 32k, you are paying 300×
  the call overhead.
- **No overlap on boundary-sensitive tasks.** Extraction tasks
  are especially sensitive: a defendant name that straddles two
  chunks will be missed by both map calls.

## Where effective-length (chapter 01) bites each pipeline

Chapter 01's single most load-bearing claim for this chapter:
**the effective length is what the pipeline must fit, not the
advertised length.**

- **Map step.** Each chunk must fit the effective-length budget
  for *the map task's shape* (chapter 01, single-NIAH vs.
  multi-value, etc.). A chunk short enough for vanilla NIAH may
  be too long for a multi-key extraction.
- **Reduce step.** The joined map outputs must fit the
  effective-length budget for the *reduce task's shape*. Reduce
  is usually a multi-value aggregation shape, which has a
  shorter effective length than single-NIAH.
- **Refine step.** The running-answer + new-chunk prompt must fit
  the effective-length budget. Over a long document the answer
  tends to grow; cap the answer with explicit "under K words"
  instructions or an overflow truncation step.

The operational rule: **before shipping a map-reduce pipeline,
run a RULER-style probe at the per-step prompt length on the
target model, on a task shape matched to the step.** Numbers
from the model card do not transfer across task shapes (chapter
01 again).

## Cache economics — reading back to mod-106

Three things the pipeline designer gets to decide that change the
cache bill:

1. **Instructions / system prefix per step.** The map
   instructions are the *same* across all N map calls in a
   single document. On Anthropic, put the instructions behind a
   `cache_control` breakpoint and the chunk below. On OpenAI
   with automatic caching, put them first. On Gemini, consider
   creating a `cachedContents` for the map-step preamble and
   reusing it across chunks. The write cost amortises over N
   chunks.
2. **Document-level caching across queries.** If the *document*
   is the stable input and the *question* varies (common for an
   interactive "ask this contract" workflow), the document is the
   cacheable prefix. Gemini's `cachedContents` is purpose-built
   for this; Anthropic's 1-hour TTL extends the horizon; OpenAI
   caches it for free on hit.
3. **Reduce-step prompt stability.** Reduce instructions change
   less than map outputs. If the design puts instructions above
   mapped outputs, the instruction portion is cacheable even as
   the mapped content varies — provided the ordering (mod-106
   chapter 02) is respected.

## Three reference implementations

### Reference 1 — extract clauses from a long contract (map → reduce)

```python
async def extract_clauses(doc: Document, model) -> list[Clause]:
    chunks = chunk_document(doc, ChunkerConfig(
        boundary="heading",
        target_tokens=8_000,
        overlap_tokens=200,
        tokenizer=provider_tokenizer,
    ))
    MAP_INSTR = (
        "Extract every clause that defines, modifies, or waives the data-"
        "retention policy. Output a JSON array of {clause_id, text, "
        "page_number}. If no matching clause is in this chunk, return []."
    )
    mapped = await asyncio.gather(*[
        model.generate(system=MAP_INSTR, user=chunk.text) for chunk in chunks
    ])
    all_clauses = flatten([parse_json(m) for m in mapped])

    # Reduce is a dedup + merge: often a plain code step, not a model call.
    deduped = dedup_by_text_similarity(all_clauses, threshold=0.9)
    return sort_by(deduped, "page_number")
```

Note the reduce is **code**, not a model call. A plain Python
dedup/merge handles this shape better than a reducer prompt would;
the model is only good at reduce when reduce is a judgement task.
When a code reducer suffices, prefer it.

### Reference 2 — one-page summary of a long policy document (map → tree-reduce)

```python
async def summarise_document(doc: Document, target_tokens: int, model) -> str:
    chunks = chunk_document(doc, chunker_config(doc, model))
    MAP_INSTR = (
        f"Summarise this chunk in at most {target_tokens // len(chunks) * 2} "
        f"tokens. Preserve named entities, dates, and numeric constraints."
    )
    mapped = await asyncio.gather(*[
        model.generate(system=MAP_INSTR, user=chunk.text) for chunk in chunks
    ])
    return await tree_reduce(
        mapped,
        instruction=f"Merge these summaries into one coherent summary of at most {target_tokens} tokens.",
        model=model,
    )
```

### Reference 3 — narrative summary of a novel (refine)

```python
def summarise_narrative(doc: Document, model) -> str:
    chunks = chunk_document(doc, chunker_config(doc, model))
    INITIAL = "Summarise this opening chapter in under 200 words. Preserve character names and setting."
    REFINE = (
        "Update the running summary with any new characters introduced, "
        "plot developments, or changes to established facts. Keep the "
        "running summary under 400 words. Resolve pronouns to named "
        "characters."
    )
    answer = model.generate(system=INITIAL, user=chunks[0].text)
    for chunk in chunks[1:]:
        answer = model.generate(
            system=REFINE,
            user=f"CURRENT SUMMARY:\n{answer}\n\nNEW CHUNK:\n{chunk.text}",
        )
    return answer
```

The refine example uses chapter 02's "resolve pronouns" lesson —
once the running summary is being compressed through many
iterations, the same pronoun-resolution instruction keeps the
answer from drifting into ambiguity.

## Common failure modes

- **Over-trust of the reducer.** A reducer prompt that says
  "combine these" without naming what to keep and what to drop
  will drop load-bearing specifics. The map and reduce
  instructions should both contain the same keep/drop policy.
- **Boundary bleed, unnoticed.** An entity split across chunk
  boundaries is extracted zero times, not two. **Signal:**
  spot-checking find-counts against a search of the raw doc
  gives lower counts than expected. **Fix:** add overlap; or
  pre-process to find natural boundaries aligned with the entity
  type.
- **Refine dominated by early framing.** The first chunk's
  summary becomes the skeleton the rest of the document is
  forced to fit. **Signal:** the final summary reads like the
  introduction. **Fix:** switch to map + tree-reduce, or add an
  explicit "update your frame if the document's thesis shifts"
  instruction to the refine prompt.
- **Reduce as a hidden `O(N^2)`.** Single-pass reduce that
  concatenates all mapped outputs blows up as `N` grows. **Fix:**
  tree-reduce.
- **Running the pipeline on the advertised, not effective,
  length.** Chapter 01: it sort-of works on short documents, and
  then silently degrades as documents grow. **Fix:** probe
  effective length at step-shape; shrink chunks and reduce fanout
  accordingly.

## What to measure

Four numbers that belong on the design-review table:

- **Total model calls per document** = `N_map + N_reduce_calls`.
  A 500-chunk tree-reduce is close to `2 × N` calls; a refine
  is `N` calls serially. Both are much higher than a naive "paste
  into the window" count.
- **End-to-end latency** at p50 and p95 per document size. Map
  parallelism dominates p50; reduce depth dominates p95.
- **Token totals per step**, broken into map input / map output /
  reduce input / reduce output. Reads directly into mod-106's
  budget-sheet shape.
- **Quality signal on a task-matched probe** (chapter 01's
  LongBench equivalent for the workload shape — single-doc QA,
  summarisation, multi-doc QA). The pipeline must beat raw
  truncation at the same final-answer length.

## What this chapter is *not* teaching

- **Not retrieval.** If the task is pointwise QA against a known
  document, use mod-103's retrieval stack. Map-reduce is for
  whole-document tasks.
- **Not agent orchestration.** Map-reduce in this chapter is a
  single pipeline over a document. The mod-110 agent loop can
  *use* map-reduce as a tool, but the loop's orchestration is
  not in scope here.
- **Not external memory for cross-document reasoning.** Multi-
  document cross-references belong in mod-104's memory store,
  with map-reduce run per-document and the results composed
  through the memory layer.
- **Not compression.** The reducer compresses by *rewriting*; a
  prompt-compression pass (LLMLingua) acts on token spans
  directly. Chapter 04 is the right primitive if the mapped
  outputs themselves overflow the reduce step.

## Summary

- Document-shaped inputs call for map-reduce, not retrieval and
  not window-stuffing. Three task shapes — extract, summarise,
  aggregate — fit the primitive cleanly; pointwise QA does not.
- Three pipeline shapes: parallel map → single-pass reduce,
  parallel map → tree-reduce, and sequential refine. Pick by
  whether chunks are independent and whether order matters.
- Chunking is the step every pipeline rests on: natural
  boundaries, below-effective-length target size, modest overlap
  on extraction tasks.
- Effective length (chapter 01) bounds each step individually;
  advertised length does not.
- Cache economics (mod-106): shared instructions amortise over
  the fan-out; document-level `cachedContents` or long-TTL
  Anthropic cache fits the "ask-this-doc-many-questions"
  interactive case.
- Four measurements belong on the design-review table: model
  calls per doc, p95 latency, token totals per step, and a
  task-matched quality signal.

Chapter 04 picks up the compression primitive that applies when
the ladder (chapter 02) and the map-reduce pipeline (this chapter)
have pruned as far as editing can prune, and the prompt is still
too long.
