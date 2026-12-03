# exercise-02: Trace Shape For Exact Reproducibility

**Estimated effort:** 2 hours

## Objective

Produce **deliverable-2** of mod-111: **one trace, captured
against the exercise-01 app, demonstrably replayable from the
trace alone** against the ch. 04 checklist.

"Replayable from the trace alone" is the bar. A reviewer should
be able to clone your repo, open the trace in the backend, run
`replay.py <trace-id>`, and get the same output — or a diff
whose every line maps to a named caveat in `caveats.md`. No
hidden pins, no "the envelope was in my head", no "it worked on
my laptop yesterday".

This exercise is the smallest end-to-end proof that your
observability stack is actually a replay stack, not just a log
viewer.

## Prerequisites

- Chapter `03-the-minimum-capturable-trace.md` read (what the
  trace must contain).
- Chapter `04-replay-and-determinism.md` read (the replay
  checklist this exercise scores against).
- **Exercise 01 complete** — the slot-tagged tracing app is the
  source of the trace you will replay here. Without it you have
  nothing to capture against.
- Backend access. Whichever backend exercise 01 wired
  (Phoenix / Langfuse / Braintrust / OTel collector + tempo /
  ...). You need read API access to fetch a span tree by id.
- Envelope storage reachable from `replay.py`. Whatever
  content-addressed store exercise 01 writes the envelope bytes
  to — object storage, a local snapshot dir, a blob service —
  with sha256-verifiable fetch.
- Provider credentials for the model under test. Same
  provider, same account as the original call.

## What to produce

```
notes/mod-111/
  replay/
    trace-id.txt               # the trace id under test
    pins.yaml                  # extends ex. 01's pins with model dated-snapshot,
                               #   retriever version, index snapshot id,
                               #   embedder version, decoding config
    envelope-snapshot.txt      # the fetched envelope bytes, hashed
    replay.py                  # script that takes the trace id and replays the call
    replay-output.txt          # the replayed output
    original-output.txt        # the output stored at the time of the original call
    diff.txt                   # unified diff of replay vs original
    checklist.md               # the ch. 04 replay checklist with every line checked
    caveats.md                 # documented caveats (unseedable model?
                               #   time-sensitive tool call? name each one)
```

Every file is load-bearing. `checklist.md` with half-checks
("mostly", "see note") does not pass.

## The replay checklist (ch. 04, restated)

Restated here so the exercise is self-contained. Your
`checklist.md` must have a ☑ or a named caveat for every line.

1. **Trace id resolves.** The id in `trace-id.txt` opens a span
   tree in the backend with the full ch. 03 capture (envelope
   pointer, model id, decoding config, tool-call results,
   output).
2. **Envelope is content-addressed.** The trace carries
   `context.envelope.sha256` and a snapshot URI. Fetching the
   URI yields bytes whose sha256 matches the trace attribute.
3. **Model pin is a dated snapshot.** Not `claude-sonnet-4-5`
   (an alias) — the dated snapshot id the provider resolves it
   to. The exact format varies by provider (e.g. Anthropic's
   dated snapshots are `claude-{name}-{major}-{minor}-YYYYMMDD`
   on pre-4.6 generations; OpenAI returns `system_fingerprint`
   alongside the resolved `model`); name the field you captured
   in your pins.
4. **Decoding config is complete.** Temperature, top_p,
   max_tokens, stop sequences, and seed where supported.
   Seed availability varies by provider — OpenAI and Google
   Gemini expose a `seed` parameter but document it as
   best-effort (same seed + same params can still drift,
   especially across model updates); Anthropic's Messages
   API does not currently expose a public `seed`. Pin what
   the provider accepts; name what it does not.
5. **Retrieval is pinned.** Retriever version, embedder
   version, and the **index snapshot id** at call time — not
   "the current index".
6. **Tool calls replay from capture.** The trace stores the
   tool arguments *and the tool results* for every call. The
   replay reads the stored results; it does not re-invoke the
   tool. (Re-invocation is a different verification; name it
   separately if you do it.)
7. **Output is captured verbatim.** `original-output.txt` is
   the exact bytes the trace recorded, not a reconstruction.
8. **Replay script is hermetic.** `replay.py` reads only
   `trace-id.txt` and the backend. It does not import the
   original app's config, hard-code the envelope, or hard-code
   the pins.
9. **Diff is empty or bounded.** `diff.txt` is empty, or
   `caveats.md` explains every differing region (unseedable
   sampler, time-sensitive tool output, provider drift).
10. **Caveats are specific.** "The model is non-deterministic"
    is not a caveat. "Provider X does not honour `seed` for
    model Y as of capture date; we observe ~N-token drift on
    free-form generation" is.

## Steps

1. **Pick the trace.** From exercise 01's running app, pick
   one trace to put under the microscope. Prefer a trace that
   exercises retrieval + at least one tool call — the replay
   bar is uninteresting on a trace that is just "prompt in,
   completion out". Record the id in `trace-id.txt`.
2. **Audit the trace against ch. 03.** Open it in the backend.
   Is every attribute from ch. 03 present? If not, the fix is
   in exercise 01, not here — go patch the instrumentation,
   capture a new trace, come back.
3. **Pin the model snapshot.** Extend exercise 01's `pins.yaml`
   with the **dated** model id the provider resolved the alias
   to at call time. Not the alias. Read the resolved id off the
   response metadata (Anthropic returns `model` on the response
   object as a dated snapshot id; OpenAI returns `model` plus
   `system_fingerprint`); check your provider's response schema
   at capture date.
4. **Pin the retrieval stack.** Retriever version, embedder
   model + version, index snapshot id. If your index is
   mutable and you have no snapshot id, your pipeline fails
   the replay bar — name that in `caveats.md` and as a
   stretch note the instrumentation change that would fix it.
5. **Pin the decoding config.** Temperature, top_p,
   max_tokens, stop sequences, seed. Include seed even when
   the provider ignores it — the pin is still a claim.
6. **Fetch the envelope snapshot.** Pull bytes via the
   snapshot URI on the trace. Compute sha256. Compare to
   `context.envelope.sha256`. Write both bytes and hash to
   `envelope-snapshot.txt` (or the bytes to a sibling file
   and the hash into the txt — your choice, be explicit).
7. **Write `replay.py`.** It takes a trace id, fetches the
   envelope + pins + decoding config from the trace, calls
   the provider, writes `replay-output.txt`. No hard-coded
   values. The reference scaffold below is the shape, not the
   solution.
8. **Diff.** `diff -u original-output.txt replay-output.txt
   > diff.txt`. Inspect every hunk.
9. **Explain every hunk.** Each non-empty region in `diff.txt`
   gets a named caveat in `caveats.md`. If you cannot name the
   caveat, you do not yet understand your pipeline — keep
   digging.
10. **Fill the checklist.** Walk `checklist.md` top to bottom.
    ☑ or caveat for every line.

## A reference scaffold

A reference shape for `replay.py`. Do **not** submit this
exact script — fit it to your backend and provider SDK.

```python
# replay.py
import hashlib, json, pathlib, sys, yaml

from your_backend_client import fetch_trace            # ex. 01's backend
from your_blob_store import fetch_bytes                # content-addressed store
from your_provider_sdk import complete                 # same provider as the call

TRACE_ID = pathlib.Path("trace-id.txt").read_text().strip()

trace = fetch_trace(TRACE_ID)

# 1. Envelope: fetch by URI, verify hash.
env_uri    = trace.attributes["context.envelope.uri"]
env_sha    = trace.attributes["context.envelope.sha256"]
env_bytes  = fetch_bytes(env_uri)
assert hashlib.sha256(env_bytes).hexdigest() == env_sha, "envelope drift"

# 2. Pins: read from the trace, not from a local file.
model_snapshot = trace.attributes["model.snapshot_id"]
decoding       = json.loads(trace.attributes["model.decoding_config"])
# retriever/index/embedder pins are informational for this replay —
# the envelope bytes already encode what retrieval produced.

# 3. Tool-call replay reads captured results, not re-invocation.
#    If your provider SDK needs the tool-result messages threaded back,
#    pull them from trace.events[...] where kind == "tool.result".

# 4. Call the provider.
resp = complete(
    model=model_snapshot,
    messages=json.loads(env_bytes),          # or however your envelope deserialises
    **decoding,                               # temperature, top_p, max_tokens, seed, ...
)

pathlib.Path("replay-output.txt").write_text(resp.output_text)
```

What is deliberately missing: envelope deserialisation shape,
tool-result threading, provider-specific SDK calls. Fill those
for your stack.

## What to read before touching the editor

- Chapters 03 and 04 of this module, start to finish.
- Your backend's docs on **fetching a trace / span tree by id
  via API** — not just via the UI. The UI is not an
  acceptance channel for this exercise.
- Your model provider's docs on:
  - how to read the **resolved dated snapshot id** from the
    response metadata (not the request) — typically the
    response's `model` field, plus any fingerprint-style
    field the provider exposes (OpenAI's `system_fingerprint`
    being the canonical example);
  - whether `seed` is accepted, and whether it is best-effort
    or guaranteed. As of capture date no major provider
    guarantees bit-exact determinism from `seed` alone;
    OpenAI and Gemini document it as best-effort, and
    Anthropic's Messages API does not expose a public `seed`.
- Your retriever's docs on **index snapshot ids** —
  specifically whether the index is point-in-time addressable
  at all. If it is not, that is a finding, not a blocker.

## Acceptance criteria

- `trace-id.txt` contains exactly one trace id. That id
  resolves to a span tree in the backend containing the full
  ch. 03 capture.
- `pins.yaml` extends exercise 01's pins with: dated model
  snapshot id (not alias), retriever version, embedder model
  + version, index snapshot id, full decoding config
  including `seed` where the provider supports it.
- `envelope-snapshot.txt` contains (or references) the bytes
  fetched via the trace's snapshot URI, and the sha256
  matches `context.envelope.sha256` on the trace. If they do
  not match, the exercise fails here — do not proceed.
- `replay.py` reads **only** from `trace-id.txt` and the
  backend. A reviewer with the trace id can run it from a
  clean checkout. No hard-coded envelope, no hard-coded pins.
- `original-output.txt` is the output captured on the trace,
  byte-for-byte.
- `replay-output.txt` is produced by running `replay.py`
  against the trace id.
- `diff.txt` is **either** empty **or** every non-empty
  region maps to a named entry in `caveats.md`.
- `checklist.md` contains all 10 ch. 04 checklist lines, each
  with a ☑ **or** a caveat reference. Half-checks ("mostly
  present", "I think so") are not allowed.
- `caveats.md` names each caveat specifically: which
  component, which provider, which behaviour, observed size
  of the drift. Generic hand-waving ("models are stochastic")
  does not count.

## Stretch goals

- **Replay-twice drift.** Run `replay.py` a second time one
  hour later. Capture a second `replay-output.txt` and a
  `drift.txt` diff against the first replay. Document whether
  the drift is dataset drift (your retrieval corpus moved),
  provider drift (snapshot behaviour changed), or
  external-tool drift (a tool returned different bytes). Name
  which.
- **Tool-call capture proof.** Pick a trace whose tool call
  returns something time-sensitive (a "now()", a live query,
  a mutable record). Demonstrate — with a log line or an
  assertion in `replay.py` — that the replay reads the
  **captured result** and does not re-invoke the tool. This
  is the clearest single demonstration that trace capture ≠
  trace re-execution.
- **A failure mode, named.** Write a one-paragraph note
  (`not-yet-replayable.md`, sibling to `caveats.md`) on **one
  case where your pipeline currently does NOT satisfy the
  replay bar** and name the **specific instrumentation
  change** that would fix it. Examples: "the index is not
  snapshot-addressable; we would need to add
  `index.snapshot_id` to every retrieval span and switch to
  a versioned index backend". This note is the
  highest-signal artefact of the whole exercise for your
  team's roadmap.
