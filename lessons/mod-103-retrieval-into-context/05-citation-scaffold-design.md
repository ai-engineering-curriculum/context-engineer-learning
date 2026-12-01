# The Citation Scaffold

## Motivation

Chapter 04 shipped a wrapper that lets the model see each chunk as an
addressable piece of evidence. That gets the model to *read* evidence; it
does not, by itself, get the model to *cite* it. The scaffold is the shape
the model must emit in its answer so the application can tell, programmatically,
"this sentence is backed by these chunks." Without it, your UI renders a
paragraph of plausible prose and the user has to take it on faith.

This chapter presents three scaffolds — inline tags, footnote tags, and an
after-answer citation block — and the eval you need to decide which one the
feature ships with. LlamaIndex's `CitationQueryEngine` and Anthropic's
Messages-API `document` / `citations` block are the reference shapes; both
are linked in `resources.md`.

## What a citation scaffold is

A citation scaffold is a *contract between two surfaces*:

- **In** to the model: the wrapper (chapter 04) exposes each chunk with a
  stable, referenceable handle (`index=1`, `[1]`, `<document id="42">`).
- **Out** of the model: the model's answer must emit tokens that the
  application can parse into `{claim: str, supporting_chunk_ids: list[str]}`
  pairs.

The system slot stitches the two: "Each chunk is labelled with an index.
When you state a fact, cite the supporting index(es)." Without the
system-side rule, the wrapper alone does not guarantee emission.

## Three canonical scaffolds

### A. Inline tags

The model writes claims and places citation tokens immediately after the
claims they support.

```
Checkout V2 moved the tax calculation to the server-side API [1], which
eliminated the race between discount application and tax computation [1].
A UI bug that shows a stale tax line for up to 250ms is tracked separately
[2]. Discounts are now validated against live inventory rather than a
cached copy [3].
```

**When it wins.** Chat UIs, product-docs assistants, places where the user
wants to see provenance *per sentence*. The rendering layer can turn `[1]`
into a clickable chip or footnote marker.

**When it hurts.** Responses that require long prose — the inline markers
clutter the reading experience. Legal/clinical copy where the user wants the
source list separate from the answer.

**Parsing.** Simple regex over the output: `r"\[(\d+(?:\s*,\s*\d+)*)\]"`
captures a single citation or a comma-joined group.

### B. Footnote tags

The model writes an unmarked answer and places numeric footnotes as a
separate section, with definitions.

```
Checkout V2 moved the tax calculation to the server-side API, which
eliminated the race between discount application and tax computation.¹
A separate UI bug for stale tax lines is tracked in CKT-1183.² Discounts
are now validated against live inventory rather than a cached copy.³

---
1. Checkout V2 Release Notes, 2025-11-14.
2. Checkout V2 Release Notes, CKT-1183 UI fix.
3. Discount Engine Changelog, 2025-11-10.
```

**When it wins.** Formal reports, PDF-style outputs, long-form content where
the reader scans the body and consults sources separately.

**When it hurts.** Short responses. Footnotes add verbosity per unit of
prose. Multiple-citation claims get awkward (`.¹²³`).

**Parsing.** Footnote markers (unicode superscripts or `[^1]` Markdown
footnote syntax) match a regex; the `---` separator and the trailing list
are matched separately.

### C. After-answer citation block (structured)

The model writes a clean prose answer and emits a structured citation block
at the end.

```
Checkout V2 moved the tax calculation to the server, eliminating the race
between discount application and tax computation. A stale tax line can
still appear in the UI for up to 250ms — this is being fixed separately.
Discounts are now validated against live inventory rather than the cached
copy.

<citations>
  <citation claim="moved tax calculation to the server; eliminated race">
    <source index="1"/>
  </citation>
  <citation claim="stale tax line in UI">
    <source index="2"/>
  </citation>
  <citation claim="discounts validated against live inventory">
    <source index="3"/>
  </citation>
</citations>
```

Or as JSON (when the model is already emitting JSON structured output):

```json
{
  "answer": "Checkout V2 moved the tax calculation to the server, ...",
  "citations": [
    {"claim": "moved tax calculation ...", "source_indexes": [1]},
    {"claim": "stale tax line ...", "source_indexes": [2]},
    {"claim": "discounts validated ...", "source_indexes": [3]}
  ]
}
```

**When it wins.** The application does something with the citations — renders
them as a sidebar, posts them to a reviewer, feeds them to a downstream check,
runs faithfulness evaluation in mod-108. The block is machine-parsable without
regex surgery over prose.

**When it hurts.** Pure human-in-the-loop UIs where the user wants to see the
cite inline. Also: if the structured output constraint is strict, the model
must get the answer *and* the citation array right on one decoding pass, which
can hurt on weaker models.

**Parsing.** If XML: parse with `ElementTree` (do not use `xml.etree` on
untrusted content; use `defusedxml`). If JSON: use provider structured output
(OpenAI Structured Outputs with `strict=true`, Anthropic tool-as-schema,
Gemini `response_schema`) — see mod-102 chapter 05.

### A note on Anthropic's native citations

Anthropic's Messages API has a `document` content block that supports native
citation emission with no scaffold work: you pass the chunks as `document`
blocks and the API returns `citations` on the output content. See
<https://docs.anthropic.com/en/docs/build-with-claude/citations>. When that
surface is available for your target provider, consider it first — you may
not need to build scaffold C at all. The scaffold choice in this chapter is
for the cross-provider case and for features where native support is
unavailable or insufficient.

## LlamaIndex response-synthesiser patterns

LlamaIndex formalised several of these shapes long before the current
provider-native features existed. The two patterns worth knowing:

- **`CitationQueryEngine`** — rewrites each retrieved node to carry a
  `[source-id]` prefix, and instructs the model to cite those source ids
  inline in the answer. Essentially scaffold A, built on top of a numbered
  chunk wrapper (chapter 04's style 2). See LlamaIndex's `CitationQueryEngine`
  reference and the "Citation" example in their docs.
- **Response synthesisers (`compact`, `refine`, `tree_summarize`,
  `simple_summarize`)** — different orchestrations for how retrieved chunks
  are folded into one answer. Each has implicit assumptions about citation
  shape; the `compact` and `simple_summarize` synthesisers align naturally
  with scaffold A, `refine` can align with B or C depending on the prompt.
  See <https://docs.llamaindex.ai/en/stable/module_guides/querying/response_synthesizers/>
  for the current set.

You do not have to use LlamaIndex to apply these patterns. The point is that
these shapes are well-explored prior art; align with one of them rather than
inventing a fourth.

## Writing the system-slot rule

The scaffold does not exist unless the system slot names it. Three example
rules, matched to the three scaffolds:

**Scaffold A (inline).**
> "Answer the user's question using only information inside `<documents>`.
> When you state a fact, cite the supporting documents inline immediately
> after the fact as `[index]` or `[index1, index2]`. Do not cite a document
> unless its `<content>` supports the fact. If no document supports the
> fact, do not state it; say you do not have information about it."

**Scaffold B (footnote).**
> "Answer the user's question using only information inside `<documents>`.
> Add numeric footnote markers (`¹`, `²`, …) immediately after each
> citation-worthy sentence. End your answer with a `---` separator and a
> numbered list of footnote definitions, each of the form `N. <source
> title>, <date>.`"

**Scaffold C (after-answer block).**
> "Answer the user's question using only information inside `<documents>`.
> Return a JSON object with fields `answer` (string, the prose answer with
> no inline citation markers) and `citations` (an array of objects, each
> with `claim` (short string, the specific claim being cited) and
> `source_indexes` (array of integers referring to `<document index=...>`))."

All three include the same anti-drift clause: *only* from the documents.
That clause is not optional. Without it the scaffold gets citations but the
underlying text drifts back to the model's prior.

## Evaluating a citation scaffold

A citation scaffold has four metrics worth tracking. The last two depend on
mod-108 for full implementation.

| Metric | Definition | How to measure |
|---|---|---|
| **Emission rate** | Fraction of claim-worthy sentences that carry a citation. | Rule-based: does every sentence that makes a factual statement contain a citation token? |
| **Citation precision** | Of the citations emitted, fraction that are *correct* — the cited chunk actually supports the claim. | LLM-as-judge against the retrieved chunks, or human eval. |
| **Citation recall** | Of the claims that *should* carry citations, fraction that do. | Compare against a gold labelled by a human. |
| **Faithfulness-to-context** | Separate from citation: fraction of the answer grounded in the retrieved chunks at all. | Ragas `Faithfulness`, LangChain/LangSmith eval, or similar. |

A scaffold that scores 0.95 emission but 0.4 precision is worse than one that
scores 0.6 emission and 0.9 precision — the first one teaches users to trust
wrong citations, which is strictly worse than missing citations. Treat
precision as the first-class metric.

## Parsing and validating the emitted scaffold

Once the scaffold is defined, the application needs to parse it. A
defensive parser for scaffold A:

```python
import re
from dataclasses import dataclass

CITE_RE = re.compile(r"\[(\d+(?:\s*,\s*\d+)*)\]")

@dataclass
class CitedSpan:
    text: str
    citation_indexes: list[int]

def parse_inline_citations(answer: str, valid_indexes: set[int]) -> list[CitedSpan]:
    spans: list[CitedSpan] = []
    cursor = 0
    for m in CITE_RE.finditer(answer):
        raw = m.group(1)
        indexes = [int(x.strip()) for x in raw.split(",")]
        invalid = [i for i in indexes if i not in valid_indexes]
        if invalid:
            raise ValueError(f"model cited unknown index {invalid}")
        # Attribute the preceding text up to the marker.
        text = answer[cursor : m.start()].strip()
        spans.append(CitedSpan(text=text, citation_indexes=indexes))
        cursor = m.end()
    return spans
```

Two properties worth naming:

- **Reject unknown indexes.** The model occasionally invents a citation
  index that was not in the rendered wrapper. Raise, don't ignore.
- **Preserve the original mapping back to chunk ids.** The wrapper rendered
  `index=1` → chunk `cfeat_v2_p3`. The parser returns indexes; the
  application layer maps indexes to chunk ids using the same selection
  result that produced the wrapper. Round-trip through indexes only; never
  invent a mapping from the model's output.

For scaffold C, let the provider's structured-output surface do the parsing:
author a JSON Schema for `{answer, citations[]}` and attach it as the
response schema (mod-102 chapter 05). Then parse the response directly as
typed data.

## Scaffold choice, as a decision table

| Property of the feature | Prefer A (inline) | Prefer B (footnote) | Prefer C (after-answer block) |
|---|---|---|---|
| Chat / short responses | ✓ | | |
| Long-form report / document | | ✓ | ✓ |
| UI renders citations as chips | ✓ | | |
| UI renders citations as sidebar / panel | | | ✓ |
| Application also does structured output | | | ✓ |
| Downstream eval (faithfulness, QA) over citations | partial | partial | ✓ |
| Target model is strongest on text, weak on JSON | ✓ | ✓ | |
| Native provider citation API available | *(consider native first)* | | *(consider native first)* |

If the feature cell lands in two columns, run exercise 05 against both and
decide from numbers, not intuition.

## Pitfalls that cost you a day

- **Citing from the wrapper's chunk text but not the source metadata.**
  The model cites `[1]` but your UI renders it as "Source 1" with nothing
  to link to. The scaffold definition must include *how* an index resolves
  to a user-visible source string.
- **Citing by title / author / date instead of index.** The model
  hallucinates plausible-sounding source names. Always cite by an index
  (or an opaque id) tied to the wrapper.
- **Allowing the model to cite outside the retrieved slot.** The system
  slot must forbid citing anything not inside `<documents>`. Otherwise it
  will invent sources from its prior.
- **Shipping the scaffold without the parser.** An emitted citation that
  nothing parses is the same as no citation. The parser is part of the
  deliverable.
- **Changing the scaffold without re-evaluating the wrapper.** Scaffolds
  and wrappers are co-versioned; a scaffold change forces a wrapper-eval
  rerun.

## The retrieval-into-context contract, completed

At the end of chapter 05 you have everything the mod-103 contract named:

- **Which chunks** — selection policy (ch. 03).
- **In what order** — ordering within the policy (ch. 03).
- **With what dedup / diversity constraint** — per-source caps and MMR
  option (ch. 03).
- **With what formatting** — wrapper style (ch. 04).
- **With what citation scaffold** — inline / footnote / after-answer (this
  chapter).

That is the complete last-mile contract from chapter 01. The remaining
chapter (06) names the five deliverables the module hands forward, and the
exercises build each of them.

## Summary

- A citation scaffold is a contract: wrapper handles in, parsed claims-with-
  citations out. The system slot stitches them together.
- Three shapes: inline tags, footnote tags, structured after-answer block.
  LlamaIndex's `CitationQueryEngine` is the canonical implementation of the
  inline shape; the Anthropic Messages `document` + `citations` API is a
  native implementation of the after-answer shape.
- Evaluate on emission rate, citation precision, citation recall, and
  faithfulness-to-context. Precision is the first-class metric.
- The parser is part of the deliverable; emit indexes, resolve indexes to
  chunk ids via the same selection result that produced the wrapper.
- Wrapper (ch. 04) and scaffold (this chapter) are co-versioned. A change
  in one forces an eval re-run of the other.

Chapter 06 names the five deliverables mod-103 ships and the quality bar
each must clear.
