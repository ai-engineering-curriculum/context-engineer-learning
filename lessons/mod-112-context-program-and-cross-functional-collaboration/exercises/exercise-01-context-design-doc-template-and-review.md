# exercise-01: Context Design Doc + Panel Sign-Off

**Estimated effort:** 3 hours

## Objective

Produce **deliverable 1** of mod-112: one real context
design doc, filled against the ch. 02 ten-section template,
and run through the ch. 03 five-reviewer panel (real or
simulated) with a §10 resolution log carrying at least one
dissent or open question on record.

This is the module's load-bearing artefact. Every other
exercise cites it: ex. 02 classifies PRs against it, ex. 03
reads its §7 eval plan and §6 cost sheet, ex. 04 cites its
§2 slot map, ex. 05 maps its §8 controls into the crosswalk,
ex. 06 cites it as a portfolio artefact. Getting the design
doc right once here compounds through the rest of the module.

## Prerequisites

- Chapters [`01-the-program-altitude.md`](../01-the-program-altitude.md),
  [`02-the-context-design-doc.md`](../02-the-context-design-doc.md),
  and [`03-running-the-peer-review-panel.md`](../03-running-the-peer-review-panel.md)
  read start to finish.
- An existing LLM-powered feature you can describe honestly
  from memory — the one you built in project-101 or
  project-102 is ideal; otherwise, a feature from your
  current team or a non-trivial personal project. A pure
  "I'll make something up" feature is acceptable but will
  produce a weaker doc; the panel in ch. 03 will catch
  gaps the greenfield author cannot anticipate.
- Access to the feature's current production envelope: the
  system preamble text, the tool catalog, the retrieval
  configuration, the memory tier (if any), and a sample
  rendered envelope. Without these, §2–§5 reduce to
  guesses.
- Mod-108 eval dataset shape (`eval_rows.jsonl`-compatible)
  for the feature — either the one you built in mod-108 or
  a stand-in. Mod-111 ch. 04 trace shape awareness for the
  §0 depends_on field.
- Five reviewers to run the panel. If working alone, declare
  it a simulated panel: you write each reviewer's question-
  set pass yourself (using ch. 03's question sets
  verbatim), and record the exercise as simulated in the
  header.

## What to produce

```
notes/mod-112/
  design-doc/
    design.md               # the ten-section design doc, ch. 02 shape
    panel-run.md            # the resolution log + per-reviewer question-
                            # set answers, ch. 03 shape
    pins.yaml               # versions / ids this doc depends on
    simulated-panel.md      # ONLY if the panel is simulated — states
                            # explicitly who filled which slot and why
```

### `design.md` — ten-section shape

The sections, in order, following ch. 02 verbatim:

```
0. Header
   title, author, reviewers, status, version, capture_date,
   target_app, depends_on

1. Problem
   user, task, success criterion, non-goals

2. Envelope slot map
   table: slot | item | ownership | lifetime | source | invariants

3. Retrieval contract
   query shape, index + corpus pin, top-k policy, rerank,
   formatting, citation scaffold

4. Memory contract
   tiers, promotion / eviction, retention, scoping, PII,
   writeback gate

5. Tool catalog
   tool list, selection policy, result formatting, error
   shape, MCP posture

6. Caching layout
   breakpoints, ordering, invalidation events, cost sheet

7. Eval plan
   dataset, size + growth, metric set, CI gate, replay
   fixtures, judge calibration

8. Security review
   threat model, trust tags, output guards, guardrails,
   governance anchors

9. Decomposition
   multi-step contract, subagent handoffs, scratchpad +
   compaction (n/a with justification if single-call)

10. Open questions
    - [ ] <question> — owner: <name>, due: YYYY-MM-DD
```

Rules:

- **Every section is present even if "n/a with
  justification."** A missing section is a defect.
- **Section 2's table has one row per slot and one row per
  item instance** (e.g., five tools = five rows). Thin rows
  are better than a wall of prose.
- **Section 6's cost sheet is a table with specific
  numbers**, not a narrative. The product-sign-off gate in
  ex. 02 reads these numbers.
- **Section 10 is populated.** A design doc with zero open
  questions is either (a) exceptional, or (b) incomplete.
  Panel reviewers will add their findings; start with your
  own.

### `panel-run.md` — ch. 03 shape

One short block per reviewer. Each block:

```
### reviewer: <slot> (<person name or "self-simulated">)
reads: §<X> (and §<Y> if applicable)
question-set answers:
  1. <answer to question 1>
  2. <answer to question 2>
  ...
findings landed in §10:
  - <one-line finding>
  - <one-line finding>
sign-off: approve | approve-with-dissent | block
```

Three blocks are mandatory minimum: `prompt-engineer`,
`rag-engineer`, `ai-eval-engineer`, `ai-risk-engineer`,
`llm-application-developer`. Add `agentic-ai-engineer` if the
feature is agentic.

### `pins.yaml` — versions + ids

The header's depends_on field expanded.

```yaml
# pins.yaml — what depends_on in §0 points to
capture_date: "2026-12-01"
feature:
  name: "<feature>"
  repo_path: "<path>"
  git_sha: "<sha at capture>"
eval:
  dataset_name: "<dataset id>"
  dataset_size: <N>
  mod108_runner_version: "<version>"
tracing:
  trace_shape_version: "<mod-111 pin or 'n/a'>"
  backend: "<phoenix | langfuse | langsmith | otlp>"
model:
  provider: "<anthropic | openai | google>"
  id: "<model id with dated suffix if available>"
  decoding: {temperature: 0.0, max_tokens: 800}
guardrails:
  stack: ["<llama_guard | nemo | presidio>", ...]
  version: "<versions pinned>"
```

### `simulated-panel.md` — honesty about who filled slots

Only if the panel is simulated. One paragraph per slot
naming the reviewer's role you adopted, the specific sources
you used to channel that role (e.g., "I used mod-103 ch. 05
as the RAG engineer's altitude"), and one sentence on what a
real reviewer might catch that the simulation missed.

Simulating the panel is acceptable for the exercise; lying
about it is not.

## Steps

1. **Pick the feature.** Name it in one sentence in §1.
   Name the current production version in §0 (git sha + date).
   If the feature does not exist yet, declare `status:
   draft — greenfield` and note it.
2. **Fill §0.** Reviewers unknown? List the roles; mark the
   human names as `TBD` and resolve in panel-run. The file
   is reviewed as-of this exercise, not shipped.
3. **Fill §1 Problem.** User, task, success criterion
   (with a specific mod-108 target), non-goals. Resist the
   urge to write a prompt here; if §1 reads like "you are
   a helpful agent," rewrite it.
4. **Fill §2 slot map.** Table rows, one per slot, one per
   item instance. For every row name a lifetime; "n/a" is
   not acceptable, every slot has a lifetime even if the
   lifetime is "static, pinned to model version."
5. **Fill §3 retrieval contract.** Six fields. Pin the
   index + corpus revision. Name the rerank decision with
   evidence (eval delta).
6. **Fill §4 memory contract.** Six fields. If no memory
   tier is in use, state "no memory tier" and describe
   why (one sentence). This is a legitimate answer and
   the risk-engineer reviewer will check it.
7. **Fill §5 tool catalog.** One row per tool. If MCP is
   not in use, state "no MCP" and describe why.
8. **Fill §6 caching layout.** Breakpoints as positions in
   the envelope ("after §system, after §tools"). Cost sheet
   with input / cache-write / cache-read / completion /
   $ / latency columns.
9. **Fill §7 eval plan.** Point at a specific dataset.
   Metric targets are numbers, not adjectives.
10. **Fill §8 security review.** For each applicable OWASP
    LLM Top 10 category, one sentence. For each slot in §2,
    a trust tag. For each sensitive artefact, a governance
    anchor (specific article / sub-category).
11. **Fill §9 decomposition.** If the feature is a single
    call, this is one line: "single call, no
    decomposition."
12. **Fill §10 open questions.** Prime it with at least
    three of your own open questions before the panel
    convenes.
13. **Run the panel.** For each of the five mandatory
    slots, work through the ch. 03 question set. Each
    question gets an answer (even if the answer is "yes, see
    §X"). Findings land in §10 with owners and dates.
14. **Write up panel-run.md.** One block per reviewer; the
    format is above. Each block ends with a sign-off.
15. **Resolve what you can.** If a §10 question resolves
    during the panel (answer surfaces in discussion), mark
    it `[x]` with the resolution; leave the rest for
    follow-up.
16. **Bump the version.** If the panel changed the doc,
    §0's version bumps. v1.0 at panel-run, v1.1 after the
    first round of §10 closures.

## A reference scaffold

Not a solution. The point of the exercise is wiring your
real feature to the template; this is a shape reminder only.

```markdown
# <feature name> context design doc

## §0 Header
- title: <feature>
- author: <you>
- reviewers:
  - prompt-engineer: <name or self-simulated>
  - rag-engineer: <name or self-simulated>
  - ai-eval-engineer: <name or self-simulated>
  - ai-risk-engineer: <name or self-simulated>
  - llm-application-developer: <name or self-simulated>
- status: in-review
- version: v1.0
- capture_date: 2026-12-01
- target_app: <repo path>
- depends_on: pins.yaml

## §1 Problem
**User.** <one sentence with authentication + permission scope>
**Task.** <one sentence a level-20 app dev can read>
**Success criterion.**
  - mod-108 context_recall >= 0.85 on <dataset-id>
  - mod-108 faithfulness >= 0.90 on <dataset-id>
  - mod-109 red-team ASR <= 0.05 on prompt-injection category
**Non-goals.**
  - This model does not <X>; <Y> owns that.
  - This model does not <Z>.

## §2 Envelope slot map
| slot | item | ownership | lifetime | source | invariants |
|------|------|-----------|----------|--------|------------|
| system_preamble | role framing | CE | pinned-per-model | repo:src/prompts/preamble.jinja | <=800 tokens, no user data |
| tool_def | <tool-1>@v<N> | CE+APP | pinned-per-model | repo:tools/.../spec.py | JSON Schema valid |
| retrieval | top-5 chunks | CE+RAG | per-call | pgvector:idx@2026-11-28 | k=5, max_tokens=1200 |
| memory_episodic | last 5 summaries | CE | per-session | letta:session-{id} | PII-redacted |
| user_turn | request text | APP | per-call | HTTP request | <=4000 tokens, trust=user |
| prior_turns | 10-turn window | CE | per-session | session store | windowed to 10 |

## §3 Retrieval contract
- query shape: verbatim user turn (no HyDE, not rewritten)
- index + corpus pin: pgvector `prod_tickets`, snapshot
  `idx_2026_11_28`, chunker `chunker@v3`, embedder
  `voyage-3`
- top-k policy: k=5, token budget 1200, MMR λ=0.5
- rerank: Cohere Rerank v3 on; eval delta +0.04 on recall
- formatting: numbered chunks, source metadata inline
- citation scaffold: `[ticket:{id}]` inline markup

## §4 Memory contract
- tiers in use: episodic only
- promotion: last 5 turns summarised and demoted at
  session end
- retention: episodic 30 days, then deleted
- scoping: per-user, keyed by `user_id`
- PII posture: names redacted at write (mod-109 PII policy
  v3); no account numbers, no payment data; writeback
  gate on Presidio + custom regex
- writeback gate: static policy rule; LLM-as-judge not
  used for memory writeback

## §5 Tool catalog
| name | version | schema path | MCP | ownership |
|------|---------|-------------|-----|-----------|
| lookup_order | v1 | tools/orders/spec.py | yes | CE+APP |
| refund | v2 | tools/refund/spec.py | yes | CE+APP |
| escalate_human | v1 | tools/handoff/spec.py | no | APP |

- selection policy: static (all three available every call)
- result formatting: JSON, 400 token truncation, structured
  error with `error_class` field
- error shape: transient / authorisation / contract (mod-105
  ch. 03 vocabulary)
- MCP posture: internal MCP server, auth via mTLS;
  invalidation on server-version bump

## §6 Caching layout
- breakpoints: bp1 after system_preamble; bp2 after
  tool_def; no breakpoint after retrieval (per-call)
- ordering: system → tools → retrieval → memory → prior →
  user; no violation
- invalidation events:
  - bp1: preamble edit, model-version bump
  - bp2: tool-def change, model-version bump
- cost sheet (per call, warm cache):

  | row | tokens | $ est |
  |-----|--------|-------|
  | input (total) | ~3600 | — |
  | cache-write (first call per session) | ~2800 | — |
  | cache-read (subsequent) | ~2800 | — |
  | completion (p50) | ~250 | — |
  | p50 latency | ~720ms | — |
  | $/call warm | — | $0.008 |
  | $/call cold | — | $0.014 |

## §7 Eval plan
- dataset: `eval_rows.jsonl` at <path>, 38 rows,
  reference_contexts populated
- growth: +5 rows / week from mod-111 back-feed +
  synthetic
- metric set:
  - context_recall >= 0.85
  - context_precision >= 0.80
  - faithfulness >= 0.90
  - sufficiency >= 0.85
- CI gate: mod-108 ch. 06 runner, blocking on main; thresholds
  above
- replay fixtures: mod-111 ex. 04 pipeline;
  on-call context engineer owns T+2 back-feed
- judge calibration: faithfulness judge calibrated against
  200-row human set on 2026-11-02; drift re-check Q1 2027,
  owned by ai-eval-engineer-X

## §8 Security review
- threat model:
  - LLM01 Prompt Injection: user turn attacker-controlled;
    retrieval over customer-authored tickets (partial
    attacker control via LLM02/LLM08)
  - LLM02 Sensitive Info: present via refund tool; mitigated
    by trust-tag + Presidio pass
  - LLM06 Excessive Agency: refund tool is money-mover;
    gated by human approval
  - LLM07 System Prompt Leakage: preamble has no secret
    instructions; n/a
- trust tags:
  - system_preamble: trusted
  - tool_def: trusted
  - retrieval: retrieved (trust tag enforced by assembler)
  - memory_episodic: trusted (user-scoped write-time scrub)
  - user_turn: user
  - tool_output: tool-output
- output guards: structured output schema (Pydantic),
  retry-on-invalid with 1 retry, fail to canned message
- guardrails:
  - input: Llama Guard 3 on user_turn
  - output: Presidio PII scrub + brand-voice judge
- governance anchors:
  - retrieval provenance → EU AI Act Art. 10 (data gov),
    NIST AI RMF MEASURE (info integrity)
  - trust tags → EU AI Act Art. 15 (robustness), NIST AI
    100-2 (prompt injection indirect)
  - memory PII policy → EU AI Act Art. 10(5), NIST AI RMF
    MEASURE (privacy) + AI 600-1 (data privacy)

## §9 Decomposition
Single call, no multi-step decomposition. No subagents.
No scratchpad.

## §10 Open questions
- [ ] confirm pgvector index can serve at projected QPS;
      owner: rag-engineer-X, due: 2026-12-10
- [ ] decide whether to add a self-check reflection step
      before refund tool calls; owner: context-engineer,
      due: 2026-12-15
- [ ] red-team run on indirect-injection via customer-
      authored ticket; owner: ai-risk-engineer-X,
      due: 2026-12-20
- [dissent: ai-eval-engineer-X] faithfulness >= 0.90 is
      aggressive given the current judge calibration;
      prefers 0.85 interim with 0.90 as a target over the
      next quarter — decision 2026-11-27: ship 0.90 as the
      target, re-evaluate after 4 weeks of CI runs
```

Do not submit this verbatim. Your feature's numbers,
dataset, and tool catalog are not these.

## What to read before touching the editor

- Chapter 02 of this module, start to finish. The template
  is non-optional; every section is reviewed.
- Chapter 03 of this module — specifically the five
  question sets.
- Mod-108 ex. 01 dataset shape (for §7 compatibility).
- Mod-111 ch. 04 trace shape (for §0 depends_on and §7
  fixture back-feed).
- Mod-109 ch. 04 trust tags and ch. 07 governance anchors
  (for §8).
- The current production state of your feature. A design
  doc disconnected from production is a design doc the
  team cannot use.

## Acceptance criteria

- **All ten sections of the ch. 02 template are present
  in `design.md`**, including §10 open questions. "n/a
  with justification" is a legitimate answer for §9 on
  single-call features.
- **§2 slot map is a table with the six mandatory
  columns** (slot, item, ownership, lifetime, source,
  invariants) and at least one row per slot named in
  mod-101's twelve-slot inventory that applies to the
  feature. Missing columns is a hard fail.
- **§3 retrieval contract pins the index + corpus
  revision** with a specific id. "Our prod vector index"
  is not a pin; "pgvector `prod_tickets` snapshot
  `idx_2026_11_28`" is a pin. If no retrieval is used,
  §3 is "no retrieval" with one sentence of justification.
- **§6 cost sheet has numbers**, one row per metric named
  in ch. 02 (input, cache-write, cache-read, completion,
  latency, $/call). Estimates are acceptable if labeled.
- **§7 eval plan points at a specific dataset with ≥25
  rows**, names specific metric targets as numbers, and
  names the CI gate's blocking posture.
- **§8 security review names a trust tag for every §2
  slot**, has at minimum three OWASP LLM Top 10 categories
  addressed (or justified as n/a), and names at minimum
  three governance anchors with specific article / sub-
  category references.
- **`panel-run.md` has one block per mandatory reviewer**
  (five slots), each with the ch. 03 question set
  answered, findings landed in §10, and a sign-off line.
  Missing reviewer blocks are a hard fail.
- **At least one dissent or open question is on §10 at
  the end of the panel run.** Zero-finding panels are
  rubber stamps (ch. 03 anti-pattern 1); re-run.
- **`pins.yaml` captures the depends_on fields**
  resolvably: a reader can find the git sha, the dataset
  id, and the trace-shape version.
- **If the panel is simulated, `simulated-panel.md`
  declares it**, slot by slot, with a one-sentence note
  per slot on the simulation's blind spot.

## Stretch goals

- **Second-feature design doc, brownfield.** Pick a feature
  that already shipped without a design doc. Write a
  retrofit design doc in the ch. 03 brownfield shape;
  §10 is the backlog. Run the panel. Compare the brownfield
  §10 backlog length against the greenfield §10 open-
  questions length; the brownfield should be longer by a
  factor and that is diagnostic (ch. 03 note).
- **Real panel run with the five peers.** If you have
  access to actual humans in the five roles, run a real
  panel. Record which questions produced the most friction
  (genuinely useful finding) vs. which produced smooth
  "LGTM" (potential rubber-stamp signal).
- **Design-doc PR template.** Extract the §0..§10 skeleton
  into a repo PR template (`.github/pull_request_template/
  context-design-doc.md`) so the next design doc on the
  team starts from the template rather than a blank page.
- **Cross-link to mod-111.** If your feature has mod-111
  traces, link one anonymised good-trace id into §7 and
  one bad-trace id (from a past incident) into §10 as a
  known-regression reference. The design doc that
  references its own forensic history is more valuable to
  the next on-call than one that doesn't.
- **Panel calibration retrospective.** After your first
  panel, write a one-paragraph "what the question sets
  missed" note at the end of panel-run.md. This feeds back
  into the ch. 03 question set as a candidate update when
  the team ships enough design docs to see pattern.
