# lab-03: Render One Long-Context Envelope Across Three Provider Layouts

**Estimated effort:** 45 minutes

## Objective

Internalise the chapter-05 "each provider has a canonical
long-context layout its tooling rewards" discipline by taking
one hand-authored envelope (system preamble + three retrieved
documents + user question) and rendering it to Anthropic
Claude's `<documents>` / `<question>` layout, OpenAI's
stable-prefix-first layout with `prompt_cache_key`, and
Gemini's `cachedContents`-plus-per-call-`contents` layout —
by hand, no SDK calls, no model. By the end you will be able
to point at the same pruned envelope and say "on Claude this
block goes here, with `cache_control` at this boundary; on
GPT it goes here, with stability driven by this field; on
Gemini it lives out-of-band in `cachedContents`" without
re-reading the chapter, and you will have a reusable
`layout.py` helper you can lift into any downstream exercise
that renders against multiple providers.

This lab fills a deliberate gap. Chapter 05 is a review step
in the module's fourteen-hour pacing (hours 10–11): "Reconcile
the deliverable-2 and deliverable-3 artefacts against your
provider's recommended long-context layout. This is a review
step, not a new artefact." There is no chapter-05 exercise;
this lab drills the three-layout reconciliation so that review
step can be done in minutes, not hours, against any downstream
exercise's output.

## Prerequisites

- `05-provider-long-context-layouts.md` read end-to-end,
  especially each provider's recommended layout and the
  side-by-side comparison table.
- Chapter 01's "question-at-the-end" implication internalised
  (chapter 05's three cross-provider rules build on it).
- Chapter 02's envelope layout (lab-02 above) already rendered
  — you will reuse the pruned block set here.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-107/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- name the three cross-provider rules from chapter 05's
  conclusion (question at the end; stable above volatile;
  structure the long content explicitly) and why each one
  falls out of chapter 01's U-shape plus mod-106's cache
  economics;
- point at an envelope block and say which Claude wrapper
  (`system` vs. `messages[0].content[0]` vs. `<documents>` vs.
  `<question>`) carries it, where its `cache_control`
  breakpoint sits, and why;
- point at the same block and say which OpenAI role carries
  it, how the automatic-caching surface rewards its placement,
  and why `prompt_cache_key` is pinned per workload / tenant;
- point at the same block again and say whether it lives in
  `cachedContents.create(...)` or in the per-call
  `generate_content(contents=...)`, and which TTL fits the
  workload shape;
- lift `render_claude(...)`, `render_openai(...)`, and
  `render_gemini(...)` into any downstream exercise or into a
  `layout.py` that a mod-107 delivery can import.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-107
touch labs/mod-107/lab-03-three-layouts.py
```

### 2. Define the envelope *once*, provider-agnostic

Type (do not paste) the following into
`labs/mod-107/lab-03-three-layouts.py`. The design mirrors
mod-105 chapter 01's "author once, render per provider"
discipline — the envelope is a plain data object; the three
provider shapes are render functions.

```python
"""Lab 03 — render one envelope to three provider long-context layouts.

Pure code from chapter 05's three per-provider sections. No API
keys, no live model. Author the envelope once as a
provider-agnostic data object, render to Claude, OpenAI, and
Gemini by hand, and confirm each render satisfies the three
cross-provider rules (question-at-end; stable-above-volatile;
structure-the-long-content).
"""

from dataclasses import dataclass, field


@dataclass(frozen=True)
class RetrievedDocument:
    source: str        # citation handle — URL, filename, retrieval id
    text: str          # the document content


@dataclass(frozen=True)
class Envelope:
    """The chapter-02 pruned envelope, provider-agnostic.

    The render functions below map this to each provider's
    canonical long-context layout."""
    system_preamble: str
    documents: list[RetrievedDocument]
    user_question: str
    # workload / tenant id — used for OpenAI prompt_cache_key
    # routing and for Gemini cachedContents.display_name.
    workload_id: str
```

### 3. Render to Anthropic Claude (`<documents>` → `<question>`)

Append the Claude renderer to the file. The target shape
matches chapter 05's canonical example verbatim: system
preamble carries stable instructions (with a `cache_control`
breakpoint); the user turn carries `<documents>` (each wrapped
with `<source>` and `<document_content>`) then `<question>`;
if the documents block is stable across calls, it gets its own
`cache_control` breakpoint; the question block is left
uncached (it rotates per call).

```python
def render_claude(env: Envelope) -> dict:
    """Render env to Anthropic Messages-API shape.

    Chapter 05 Claude layout:
      system → <documents> → <question> inside the user role.
      cache_control breakpoints at the end of each stable block.
      Question at the end of the user turn (chapter 01's U-shape).
    """
    documents_xml = "\n".join(
        f'<document index="{i}">'
        f'<source>{d.source}</source>'
        f'<document_content>{d.text}</document_content>'
        f'</document>'
        for i, d in enumerate(env.documents, start=1)
    )
    return {
        "model": "claude-sonnet-4-5",   # verify against live docs
        "max_tokens": 1024,
        "system": [
            {
                "type": "text",
                "text": env.system_preamble,
                # Breakpoint 1 — end of the stable system block.
                "cache_control": {"type": "ephemeral"},
            },
        ],
        "messages": [
            {
                "role": "user",
                "content": [
                    {
                        "type": "text",
                        "text": f"<documents>\n{documents_xml}\n</documents>",
                        # Breakpoint 2 — end of the (stable-if-shared)
                        # documents block. Omit cache_control if
                        # documents are per-call.
                        "cache_control": {"type": "ephemeral"},
                    },
                    {
                        "type": "text",
                        "text": f"<question>{env.user_question}</question>",
                        # No cache_control on the question — it
                        # rotates per call; putting a breakpoint
                        # here would write a new cache entry every
                        # call (chapter 05 Claude anti-pattern).
                    },
                ],
            },
        ],
    }
```

### 4. Render to OpenAI (stable-prefix-first, `prompt_cache_key`)

Append the OpenAI renderer. The target shape matches chapter
05's canonical example: system carries stable instructions;
stable-if-shared documents sit in the first user-content block;
the question sits in the last user-content block
(chapter-01-aligned "at the end"); `prompt_cache_key` is
pinned per workload / tenant so the automatic cache partitions
requests sharing the same prefix together.

```python
def render_openai(env: Envelope) -> dict:
    """Render env to OpenAI Responses-API shape.

    Chapter 05 OpenAI layout:
      system first (stable). Stable blocks in messages first,
      volatile last. No <documents> wrapper enforced by the
      provider, but a consistent Markdown-style wrapper helps
      both the model and the cache. prompt_cache_key pinned per
      workload / tenant for tenant-routing.
    """
    documents_md = "\n\n".join(
        f"## Document {i} (source: {d.source})\n\n{d.text}"
        for i, d in enumerate(env.documents, start=1)
    )
    return {
        "model": "gpt-5",   # verify against live docs
        "input": [
            {"role": "system", "content": env.system_preamble},
            {
                "role": "user",
                "content": [
                    # Stable-if-shared documents block first —
                    # the automatic cache will pick the longest
                    # stable prefix starting from the system
                    # block and extending as far down as the
                    # bytes stay identical.
                    {"type": "input_text", "text": f"# Documents\n\n{documents_md}"},
                    # Question at the end (chapter 01 U-shape).
                    {"type": "input_text", "text": f"# Question\n\n{env.user_question}"},
                ],
            },
        ],
        # Pin prompt_cache_key per workload / tenant so the
        # automatic cache partitions matching-prefix requests
        # together (chapter 05 OpenAI "Not pinning
        # prompt_cache_key" anti-pattern).
        "extra_body": {"prompt_cache_key": f"ctx-engineer:{env.workload_id}"},
    }
```

### 5. Render to Gemini (`cachedContents` + per-call `contents`)

Append the Gemini renderer. The target shape matches chapter
05's canonical example: system preamble, tools (none here),
and the stable documents all go into a `cachedContents`
resource created once (long TTL); the per-call request carries
*only* the user question in `contents` and references the
cache by name. For a one-user / one-question workload a short
TTL is cheaper; for a corpus-wide / many-tenant workload a
long TTL amortises the create cost.

```python
def render_gemini(env: Envelope, ttl_seconds: int = 3600) -> dict:
    """Render env to Gemini two-call shape (create + generate).

    Chapter 05 Gemini layout:
      cachedContents carries the long stable content
      (system_instruction + stable documents); the per-call
      generate_content request carries only the volatile
      question. ttl_seconds sized to the workload (short for
      one-user; long for corpus-wide).
    """
    documents_md = "\n\n".join(
        f"## Document {i} (source: {d.source})\n\n{d.text}"
        for i, d in enumerate(env.documents, start=1)
    )
    cached_contents_create_request = {
        "model": "gemini-2.5-pro",   # verify against live docs
        "config": {
            "system_instruction": env.system_preamble,
            "contents": [{"parts": [{"text": f"# Documents\n\n{documents_md}"}]}],
            "ttl": f"{ttl_seconds}s",
            # display_name is the Gemini analogue of OpenAI's
            # prompt_cache_key — a workload / tenant handle that
            # keeps the cache object discoverable for reuse
            # across calls (chapter 05 Gemini "Recreating
            # cachedContents on every call" anti-pattern).
            "display_name": f"ctx-engineer:{env.workload_id}",
        },
    }
    per_call_generate_request = {
        "model": "gemini-2.5-pro",
        "contents": [{"parts": [{"text": env.user_question}]}],
        "config": {
            # References the cache by name (returned from the
            # create call as `cache.name`). Volatile content
            # lives *only* in per-call `contents` — mixing it
            # into cachedContents.create invalidates the whole
            # cached object (chapter 05 anti-pattern).
            "cached_content": "<cache.name from create response>",
        },
    }
    return {
        "cached_contents_create": cached_contents_create_request,
        "generate_content":       per_call_generate_request,
    }
```

### 6. Author the lab envelope and run all three renders

Append the driver below. Then run
`python labs/mod-107/lab-03-three-layouts.py`.

```python
import json


ENVELOPE = Envelope(
    system_preamble=(
        "You are a legal-document assistant. Answer only from the "
        "documents provided. Cite each claim with (source=...). If "
        "the documents do not answer the question, say so."
    ),
    documents=[
        RetrievedDocument(
            source="contract-A.pdf#p12",
            text="Section 7.1. Data retained for no more than 90 days after termination.",
        ),
        RetrievedDocument(
            source="contract-B.pdf#p4",
            text="Section 3.2. Data retention: 180 days. Customer may request earlier deletion.",
        ),
        RetrievedDocument(
            source="contract-C.pdf#p33",
            text="Clause 12. All PII shall be purged within 30 days of account closure.",
        ),
    ],
    user_question="What is the longest data-retention period across these three contracts?",
    workload_id="legal-doc-chat:tenant-42",
)


if __name__ == "__main__":
    print("=== Anthropic Claude layout ===\n")
    print(json.dumps(render_claude(ENVELOPE), indent=2))
    print("\n=== OpenAI GPT layout ===\n")
    print(json.dumps(render_openai(ENVELOPE), indent=2))
    print("\n=== Google Gemini layout ===\n")
    print(json.dumps(render_gemini(ENVELOPE, ttl_seconds=3600), indent=2))
```

Expected shape (abridged): three JSON blocks. For Claude:
`system` (one block, with `cache_control`) + one `user`
message with two content blocks (documents with
`cache_control`; question without). For OpenAI: `input` with
a `system` entry and a `user` entry whose content list has
the documents block first and the question last; `extra_body`
carries `prompt_cache_key`. For Gemini: *two* request objects
— one `cached_contents_create` carrying system + documents
with a 3600-second TTL, and one `generate_content` carrying
only the question in `contents` and the cache name in
`cached_content`.

### 7. Validate the three cross-provider rules

In your scratch doc, walk through chapter 05's three
cross-provider rules against each of your three renders:

1. **"Question goes at the end."** On Claude the question is
   the *second* user-content block (after `<documents>`). On
   OpenAI the question is the *last* `input_text` under the
   `user` role (after the documents block). On Gemini the
   question is the *entire* per-call `contents` — the cached
   content sits structurally "above" it in the composed
   prompt. All three renders pass.
2. **"Long stable content goes above the volatile per-call
   content."** On Claude the `<documents>` block is
   `cache_control`ed and sits above the un-cached question
   block. On OpenAI the system + documents blocks are placed
   first so the automatic-caching surface picks them up as
   the stable prefix; the question comes last. On Gemini the
   stable documents live in `cachedContents`; the per-call
   `contents` carries only the volatile question. All three
   renders pass.
3. **"Structure the long content explicitly."** On Claude the
   structure is XML-ish (`<document>`, `<source>`,
   `<document_content>`) because chapter 05 names those as
   Anthropic-trained semantic markers. On OpenAI and Gemini
   the structure is Markdown (`## Document 1 (source: …)`)
   because neither enforces a single provider-recommended
   wrapper. All three renders pass.

### 8. Break it — put the question first on Claude

Change `render_claude(...)` so the user turn's content list is
`[question_block, documents_block]` instead of
`[documents_block, question_block]`. Re-run and look at the
JSON.

Chapter 05's Claude anti-patterns list names this: "Question
at the top, documents below. Puts the question in the
attention-depressed zone and the documents in the
high-attention tail. Costs both quality and cache." Note the
layout no longer satisfies cross-provider rule 1 ("question
at the end"); the cache side also degrades because the
`cache_control` breakpoint on the documents block now sits
*after* the question — the question ends up inside the cached
prefix along with the documents, so every per-call question
invalidates the cache from its first differing token.

Restore the original order before continuing.

### 9. Break it — put the documents inside `system` on OpenAI

Change `render_openai(...)` so the documents Markdown is
appended to the `system` content string and the `user` role
carries only the question. Re-run.

Chapter 05's OpenAI anti-patterns list names this: "Pasting
the long document inside the `system` block. System blocks
are conceptually for stable instructions; the provider does
not enforce this, but a long user-provided document inside
`system` mixes stable-and-volatile semantics and encourages
future regressions." The render still caches well *if* the
documents block never rotates — but the moment a different
tenant brings a different document set, the whole system
block invalidates. The structure decays as the workload
evolves.

Restore the original split before continuing.

### 10. Break it — recreate `cachedContents` on every call

Change `render_gemini(...)` to return a `cached_contents_create`
request with `ttl_seconds=60` and set `display_name` to a
per-call value (e.g., `f"ctx-engineer:{env.workload_id}:{id(env)}"`).
Re-run.

Chapter 05's Gemini anti-patterns list names this as the
*headline* Gemini anti-pattern: "Recreating `cachedContents`
on every call. The create cost dominates; the discount never
pays back. Create long-TTL caches ahead of time and update
rather than recreate." Even with the short TTL, the create
cost is paid per call and the storage cost accrues *during*
the call window; the read discount never fires. Mod-106
chapter 01's three-line Gemini cost model (create + storage +
read) collapses to "create only" and the layout is strictly
more expensive than the no-cache path.

Restore the long TTL and the stable display_name before
continuing.

### 11. Prepare a reusable fixture

Copy `Envelope`, `RetrievedDocument`, `render_claude(...)`,
`render_openai(...)`, and `render_gemini(...)` into a fresh
file `labs/mod-107/layout.py`. When you reach hours 10–11 of
the module's pacing (chapter 05 reconciliation review), import
these renderers against the envelope your exercise-02 and
exercise-03 deliverables produce, and confirm each provider
layout satisfies the three cross-provider rules from step 7.
If any delivery fails a rule, chapter 07's pacing advice is
explicit: "if the layout is wrong, go back to exercise 02 / 03
and fix it."

Also commit a tiny `tests/test_layout.py` that asserts:

- `render_claude(env)["system"][0]["cache_control"]["type"] == "ephemeral"`
  (system block has a cache breakpoint);
- `render_claude(env)["messages"][0]["content"][-1]["text"]`
  contains `"<question>"` and does NOT have a `cache_control`
  key (question is at the end and is un-cached);
- `render_openai(env)["input"][-1]["content"][-1]["text"].startswith("# Question")`
  (question is the last input_text under the last role);
- `"prompt_cache_key" in render_openai(env)["extra_body"]`
  (cache key is pinned);
- `render_gemini(env)["cached_contents_create"]["config"]["ttl"].endswith("s")`
  (TTL is set and is seconds-encoded);
- `render_gemini(env)["generate_content"]["contents"][0]["parts"][0]["text"] == env.user_question`
  (per-call contents carries *only* the volatile question —
  no documents mixed in).

### 12. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate proposes the same `<documents>`-and-`<question>`
   XML wrapper for all three providers "because consistency
   is good." Using your three renders, name the specific place
   this is wasted on OpenAI and Gemini — and the specific
   place it is load-bearing on Claude. Chapter 05 is explicit
   on why.
2. Your workload is a one-document / many-questions interactive
   PDF-chat shape. Walk through which provider's layout shape
   fits best (chapter 05's provider-fit matrix) and name the
   specific chapter-05 primitive (Anthropic breakpoint vs.
   OpenAI prompt-cache-key vs. Gemini `cachedContents`) that
   earns the fit.
3. Your platform peer argues "we can skip step 11's `layout.py`
   — each deliverable can inline its own provider render."
   Answer them in one sentence citing mod-105's "author once,
   render per provider" discipline and why the chapter-05
   long-context layout is subject to the same rule (hint: the
   envelope is already pruned by chapters 02–04; the provider
   render is downstream of pruning, not entangled with it).

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-107/lab-03-three-layouts.py` exists, runs, and
  prints three distinct JSON envelope renders (Claude /
  OpenAI / Gemini). Step-8, step-9, and step-10 breakages
  were tried, observed, and reverted.
- `labs/mod-107/layout.py` exists (the renderers lifted out)
  and is ready to be imported during the chapter-05
  reconciliation review of exercise 02 / 03 deliverables.
- Your scratch doc has your step-7 three-rule walkthrough,
  your step-8 / 9 / 10 observations, and the three-answer
  checkpoint from step 12.
