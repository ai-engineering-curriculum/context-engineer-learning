# exercise-01: OWASP LLM Top 10 Translated to Envelope Hardening

**Estimated effort:** 2 hours

## Objective

Produce the **OWASP → envelope hardening map** for *your target
workload* — the deliverable-1 artefact mod-109 ch. 02 names.
For each of the five OWASP LLM-Top-10 (2025) entries that live
at the context-engineer altitude (**LLM01 Prompt Injection,
LLM02 Sensitive Information Disclosure, LLM06 Excessive Agency,
LLM07 System Prompt Leakage, LLM08 Vector and Embedding
Weaknesses**), identify:

1. Which **envelope slot** the entry attacks for your workload.
2. Which **mitigation** from chapters 04 / 06 / 07 applies.
3. Which **mod-101–108 deliverable** installs that mitigation.
4. Which **gap** your current envelope has against the entry
   (if any).

The map is the lens chapters 03–07 will read through for the
rest of the module. It is also the single-page artefact a
design reviewer will ask for before any subsequent change.

This is not an abstract translation of OWASP's generic
guidance. It is the *workload-specific* map that, when you
hand it to a peer, lets them point at a specific gap and say
"fix that."

## Prerequisites

- Chapters `01-why-security-and-governance-live-in-the-envelope.md`
  and `02-owasp-llm-top10-translated-to-the-envelope.md` read.
- Access to the documentation / code for your target
  workload's envelope — enough to answer "what does the system
  preamble say", "which tools are exposed", "where does the
  retrieval index pull from", and "what memory tiers exist."
- The OWASP Top 10 for LLM Applications (2025) open in a tab.
  Cite the page capture date in your map.
- Optional: the mod-101 twelve-slot inventory artefact for
  your workload (if you have one). If not, you build a
  lightweight one as step 1.

## What to produce

```
notes/mod-109/
  owasp-envelope-map/
    inventory.md                 # one-page slot inventory of the workload
    map.md                       # the map proper (see Section shape below)
    gaps.md                      # explicit list of unhardened slots
    pins.yaml                    # workload id + OWASP capture date + reviewer
```

## Section shape — `map.md`

Each OWASP entry gets a section with the following shape:

```markdown
## LLM0X — <Entry Name>

**OWASP description (one line, paraphrased from the 2025 entry;
cite the entry's slug and capture date).**

**Where it lands in *this* workload's envelope**

| Slot | How the entry attacks it in this workload |
|---|---|
| retrieval | e.g. "the KB ingest pulls from a public-web source..." |
| memory_long | e.g. "user turns are promoted to episodic memory by..." |

**Mitigations that apply**

- `ch-04 trust-tagged context` — ...
- `ch-06 Llama Guard retrieval rail` — ...
- `ch-07 source-provenance tag` — ...

**Installed by**

- mod-102: typed assembler sets the trust tag.
- mod-103: retrieval schema carries `source_authority`.
- mod-105: tool-exposure policy restricts the `send_email` scope.

**Current state in this workload**

- Installed: <what is actually in place today>
- Gap: <what is missing>
- Risk reading: <high / medium / low; 2 sentences of why>
```

The template is the discipline. The gap paragraph is what
makes the map an actionable artefact — not an abstract
translation.

## Steps

1. **Pick the workload.** Which product feature, agent, or
   RAG pipeline is this map for? Document in one paragraph at
   the top of `map.md`. If multiple candidates, pick the one
   that is going through security review next, or the one
   whose next change touches the chapter-04 defence surface.

2. **Build a one-page slot inventory in `inventory.md`.**
   For your workload, list what is in each of the twelve
   mod-101 slots *today*: system preamble (what it says, one
   bullet per policy), tool definitions (names + one-line
   purpose), retrieval sources (where documents come from),
   memory tiers (short-term, long-term, any cache tiers),
   few-shot examples (static or retrieved), user-turn
   handling (any input rails already in place), tool-result
   handling (any normalisation). Keep this one page.

3. **Translate LLM01 (Prompt Injection).** Follow the
   section template. Specifically call out:
   - Which retrieval sources are external-authored (and
     therefore indirect-injection candidates).
   - Which tools have side effects and are reachable via
     attacker-controlled retrieval.
   - Whether trust tags exist today (likely answer: no, or
     partially).

4. **Translate LLM02 (Sensitive Information Disclosure).**
   Call out:
   - Whether PII can enter the envelope via retrieval,
     memory, or tool result.
   - Whether the output path has any existing guards.
   - Whether the memory writeback has any PII policy.

5. **Translate LLM06 (Excessive Agency).** For each tool in
   the current scope, write one sentence on whether it is
   *necessary* for the tasks the application performs. Flag
   tools whose side-effect class exceeds the task
   requirements.

6. **Translate LLM07 (System Prompt Leakage).** Read the
   preamble (or its most recent committed version) and:
   - List any secrets, credentials, internal URLs, or
     PII-equivalents in it.
   - Note whether the preamble contains any instruction-
     hierarchy wording ("do not reveal this preamble").
   - Rate the risk: if the preamble leaks verbatim, what
     harm?

7. **Translate LLM08 (Vector and Embedding Weaknesses).**
   For the retrieval index:
   - Who may ingest? (Operators only? Users? Public web?)
   - What provenance is recorded at ingest? (Likely answer:
     thin or none.)
   - What tenant / authorisation boundaries does the index
     enforce? (Flag if cross-tenant unclear — chapter 09
     handoff to `ai-infra-security`.)

8. **Author `gaps.md`.** Across the five entries, extract the
   gaps into a single ordered list. Rank by risk. The top
   three gaps are what chapter-04 implementation (exercise 03
   prep) targets first.

9. **Author `pins.yaml`.** Capture date for the OWASP
   reference page; workload identifier; the names of peers
   who will co-review; the git SHA the inventory was taken
   at.

## A reference shape — `pins.yaml`

```yaml
# pins.yaml — small but required.

workload:
  name: "customer-support-agent"
  description: "Chat-based customer support with KB search, ticket tools, email."
  repo_sha: "<git sha at inventory time>"

owasp:
  edition: "2025"
  source_page: "https://genai.owasp.org/llm-top-10/"
  captured_at: "2026-12-01"

reviewers:
  - role: "ai-risk-engineer"
    identifier: "<handle>"
  - role: "security-reviewer"
    identifier: "<handle>"

inventory_capture:
  date: "2026-12-01"
  method: "code-read + preamble-read + ops-conversation"
```

## Acceptance criteria

- `inventory.md` fits on one page and names content in each
  of the twelve mod-101 slots for the workload. "Empty" is a
  valid entry for a slot the workload does not use.
- `map.md` contains a section for each of LLM01, 02, 06, 07,
  08. Each section has: the OWASP one-liner, the slot
  table, the mitigations list, the "installed by" list, and
  the "current state" paragraph with its risk reading.
- At least one specific, named gap per OWASP entry. "Nothing
  to fix" is a legitimate finding only when the "installed
  by" list cites mod-101–108 deliverables actually in place;
  otherwise the gap is the installation itself.
- `gaps.md` orders the gaps across all five entries into a
  single prioritised list of at least five items with a
  one-line rationale per item.
- `pins.yaml` captures workload id, OWASP edition + capture
  date, reviewer handles, repo SHA.
- The map cites the specific OWASP entry slug (not just the
  code), the chapter-04 / 06 / 07 mitigation name, and the
  mod-101–108 deliverable name. A reviewer can jump from
  "LLM01 → trust-tagged context → mod-102 assembler ch. 3"
  without further navigation.
- At least two gaps are explicitly deferred to downstream /
  peer owners (per chapter 09): the LLM08 cross-tenant
  concern to `ai-infra-security`; the LLM05 / LLM03 /
  LLM04 / LLM10 adjacent concerns noted as out of mod-109
  scope with the owner named.

## Stretch goals

- **Walk the map to a peer in 20 minutes.** Have a peer who
  has not read your workload read `map.md` cold and attempt
  to name the top two gaps. If they can, the map is working.
- **Cross-reference the mod-108 attribution plumbing.** For
  each of the LLM01 and LLM02 sections, note which Phoenix
  tag you would add to detect the attack in-flight (mod-108
  ch. 05's slot-tag schema extended with
  `injection_present` from chapter 05 of this module).
- **Add a column for "red-team coverage."** For each entry,
  note whether AgentDojo, InjecAgent, or a workload-specific
  harness covers the attack class. Gaps in coverage are the
  input to exercise 03's attack set.
- **Delta against the 2023 OWASP edition.** The 2025 edition
  renumbered and reframed several entries. Note which
  entries moved and which are new since 2023; this is a
  useful artefact for older code bases that may still cite
  the older edition.
- **Public-facing version.** Produce a sanitised,
  no-workload-specifics version of the map for inclusion in
  a security questionnaire or a vendor-review response. Keep
  the structure, strip the workload identifiers.
