# exercise-06: Context-Engineer Career Portfolio Plan

**Estimated effort:** 1 hour

## Objective

Produce **deliverable 5b** of mod-112: a short IC
signalling portfolio plan in the chapter-08 shape, listing
the six-to-eight anonymisable artefacts drawn from the full
Context Engineer track, noting which you currently have,
which are missing, which you would lead with for each of
three org archetypes (frontier lab / eval-mature org /
regulated or governance-forward org), and a 12-month gap-
close plan.

The plan is for *you*. It is the only exercise in the
module whose primary reader is the IC rather than a peer,
a reviewer, or an auditor. The acceptance criteria below
are deliberately looser than other exercises; honesty and
calibration against the ch. 08 artefact set matter more
than polish.

## Prerequisites

- Chapter [`08-career-positioning-and-portfolio.md`](../08-career-positioning-and-portfolio.md)
  read start to finish.
- Chapters [`01-the-program-altitude.md`](../01-the-program-altitude.md)
  and [`09-what-this-module-ships.md`](../09-what-this-module-ships.md)
  skimmed — the ownership rule and the five-artefact
  deliverable list are the base.
- Exercises 01–05 at least drafted (not necessarily
  polished). The portfolio inventory depends on what
  you've built.
- Honest self-assessment of what you've shipped outside
  this curriculum: real production features, real
  incidents handled, real design docs authored, real
  policies installed. The portfolio is strongest when it
  draws from real work; the exercises are necessary but
  not sufficient.

## What to produce

```
notes/mod-112/
  portfolio/
    portfolio-plan.md          # the full plan, one document
```

One file. Short. Two to four pages.

### `portfolio-plan.md` — shape

Nine sections:

```
# <your name> — context-engineer portfolio plan
capture_date: YYYY-MM-DD

## §1 Target market
Which role variants are you aiming at? Which org
archetypes? Three to five lines. "Context Engineer or
LLM Context Engineer at a frontier lab or an AI-native
startup; also open to Applied AI Engineer with context
framing at an eval-mature consumer product org."

## §2 Current portfolio inventory
The eight ch. 08 artefacts. For each: have / don't have;
real / exercise-only; anonymisation status; a one-
sentence note.

| # | artefact                      | status                        | anonymisable? | origin               |
|---|-------------------------------|-------------------------------|---------------|----------------------|
| 1 | slot inventory                | have (ex / real)              | yes / no      | <where it came from> |
| 2 | typed assembler + writeup     | have (ex / real)              | yes / no      | <where it came from> |
| 3 | retrieval + caching memo      | have / missing                | yes / no      | ...                  |
| 4 | eval-gated CI writeup         | have / missing                | yes / no      | ...                  |
| 5 | replay + fixture back-feed    | have / missing                | yes / no      | ...                  |
| 6 | context design doc            | have (ex-01) / real / missing | yes / no      | ...                  |
| 7 | code-review policy            | have (ex-02) / real / missing | yes / no      | ...                  |
| 8 | governance crosswalk          | have (ex-05) / real / missing | yes / no      | ...                  |

## §3 Portfolio gaps
For each missing artefact, one line naming when and how
you'll produce it.

## §4 Lead artefacts per target
For each of the three org archetypes named in ch. 08,
which two or three artefacts you'd lead with, with a
one-sentence reason.

### §4.1 frontier lab (e.g., Anthropic, OpenAI, Google
DeepMind, Meta FAIR)
lead: <artefact #s>
reason: <one sentence>

### §4.2 eval-mature consumer product org
lead: <artefact #s>
reason: <one sentence>

### §4.3 regulated or governance-forward org
lead: <artefact #s>
reason: <one sentence>

## §5 Anti-signals to avoid
Three specific things your portfolio should NOT claim
(ch. 08's "signal the specialist altitude" rule). Model
training? Full RAG pipeline ownership? Full eval harness?
Agent architecture? Name which you're explicitly NOT
claiming and route-tag it.

## §6 Signals the portfolio needs to carry explicitly
Three signals a hiring manager needs to see and where in
the portfolio each surfaces.
  1. shipped-an-envelope-end-to-end: <artefact + writeup>
  2. installed-invariants-at-team-scope: <artefact + writeup>
  3. routed-seams-cleanly: <artefact + writeup>

## §7 12-month plan
Four quarters. One to three bullets per quarter.
- Q1 YYYY: <what you'll produce or polish>
- Q2 YYYY: <...>
- Q3 YYYY: <...>
- Q4 YYYY: <...>

## §8 Open questions about the market
Two to five questions you have about the 2026 context-
engineer hiring market that your plan doesn't yet answer.
Examples: "do frontier labs actually treat 'context
engineer' as a leveled title or is it collapsed into MTS?";
"is the governance crosswalk more useful for EU-market
companies or for US-regulated-sector companies?"

These are the questions the plan admits are open.
Answering them is out of scope; naming them is the point.

## §9 Follow-up cadence
When will you re-read this plan? ch. 08 recommends
<=18 months for artefact freshness; recommend a shorter
cadence for the plan itself (quarterly, half-yearly).
```

## Steps

1. **Read your exercises.** Open ex-01 through ex-05. The
   artefacts you produced are items 6, 7, and 8 on the
   portfolio list. Confirm each is anonymisable; scrub
   any identifiable company / dataset / customer names
   if not.
2. **Inventory items 1–5.** For each, check your work
   history (this curriculum's earlier modules and any
   real-world shipping): do you have a slot inventory
   (mod-101), a typed assembler (mod-102), a retrieval +
   caching memo (mod-103 + mod-106), an eval-gated CI
   writeup (mod-108), a replay + fixture back-feed
   (mod-111)? Mark have / don't have in §2.
3. **Pick your target market.** Frontier lab, eval-mature
   org, regulated-sector, or something else. Multiple
   acceptable. §1 names them.
4. **Draft §4 lead artefacts.** For each target archetype,
   pick two or three artefacts you'd lead with. The ch. 08
   guidance:
   - frontier lab → design doc + something that shows
     craft depth (replay + fixture back-feed, or retrieval
     + caching memo)
   - eval-mature → eval-gated CI writeup + replay +
     fixture
   - regulated/governance-forward → crosswalk + policy
     (or design doc + crosswalk)
   Deviate when your actual portfolio tilts a particular
   way, but name the reason.
5. **Draft §5 anti-signals.** ch. 08's "disciplined
   altitude" list — model training, full RAG, full eval
   harness, agent architecture. Pick which you must
   actively avoid claiming given your actual history.
6. **Fill §3 gaps and §7 12-month plan.** Which missing
   artefacts fill in which quarter? Tie to real
   opportunities where possible (upcoming PR, upcoming
   team work, a side project).
7. **Draft §6 signal map.** For each of the three hiring-
   manager signals, point at a specific artefact + writeup
   that carries it. If any signal isn't carried, flag in
   §3 and §7 for close.
8. **Open questions.** §8. Two to five honest unknowns.
9. **Cadence.** §9. Pick a review cadence and note the
   next review date.

## A reference scaffold

Not a solution — your portfolio is yours. Shape only.

```markdown
# jane doe — context-engineer portfolio plan
capture_date: 2026-12-01

## §1 Target market
- Primary: LLM Context Engineer or Context Engineer at an
  AI-native startup (pre-IPO), ideally agent-forward
  (mod-110-heavy).
- Secondary: Applied AI Engineer (context framing) at an
  eval-mature consumer product org.
- Tertiary: MTS — Context Engineering at a frontier lab
  (acknowledging the title-ambiguity).

## §2 Current portfolio inventory
| # | artefact                     | status                | anon? | origin |
|---|------------------------------|-----------------------|-------|--------|
| 1 | slot inventory               | have (real)           | yes   | mod-101 ex-01; applied to prod feature at prior role |
| 2 | typed assembler              | have (real)           | yes   | mod-102 project; reused as-is |
| 3 | retrieval + caching memo     | have (exercise + partial real) | yes | mod-103, mod-106 exercises |
| 4 | eval-gated CI writeup        | have (real)           | yes   | mod-108 ex-01 shipped against prior role's agent |
| 5 | replay + fixture back-feed   | have (exercise)       | yes   | mod-111 ex-04 |
| 6 | context design doc           | have (mod-112 ex-01)  | yes   | ex-01 |
| 7 | code-review policy           | have (mod-112 ex-02)  | yes   | ex-02 |
| 8 | governance crosswalk         | have (mod-112 ex-05)  | partial | ex-05 — needs a second feature for shared-control row |

## §3 Portfolio gaps
- Artefact 5 is exercise-only, not real-shipping. Will
  install mod-111 trace shape against my current project
  by end of Q1 2027.
- Artefact 8 lacks a shared-control row. Will draft
  feat-B design doc by mid Q1 2027 so the crosswalk gets
  a legitimate cross-feature routing.
- No agent-trajectory writeup yet (optional, but strong
  for the agent-forward startups). Will produce one in
  Q2 2027.

## §4 Lead artefacts per target
### §4.1 frontier lab
lead: #6 (design doc) + #5 (replay + fixture)
reason: shows program altitude and forensic craft; two
most-respected signals at the altitude labs hire for.

### §4.2 eval-mature consumer product
lead: #4 (eval-gated CI) + #5 (replay + fixture)
reason: shows aligned-with-their-priorities and
regression-stops-the-clock discipline.

### §4.3 regulated / governance-forward
lead: #8 (crosswalk) + #6 (design doc)
reason: crosswalk shows I can talk to risk and counsel;
design doc shows that the controls are actually
implemented.

## §5 Anti-signals to avoid
- Not claiming ownership of the base retrieval pipeline
  (chunker + embedder + index tuning); I collaborate with
  rag-engineer.
- Not claiming ownership of judge-model calibration; I
  collaborate with ai-eval-engineer.
- Not claiming agent-architecture ownership; I collaborate
  with agentic-ai-engineer. My artefacts show per-step
  envelope ownership, not planner-architecture.

## §6 Signals the portfolio needs to carry explicitly
1. shipped-an-envelope-end-to-end: #2 assembler + #4
   eval-gated CI + §4's design doc together.
2. installed-invariants-at-team-scope: #6 design doc + #7
   policy.
3. routed-seams-cleanly: #8 crosswalk routing +
   context-vs-FT memo (from ex-03) — the latter not on
   the portfolio but linked from the design doc.

## §7 12-month plan
- Q1 2027: install real mod-111 trace shape on current
  project; draft feat-B design doc; refresh ex-02 policy
  with findings from 90 days of use.
- Q2 2027: ship an agent-trajectory writeup from a side
  project (mod-110 scoped); run the ex-05 crosswalk
  through a real ai-risk-engineer review.
- Q3 2027: write one longer-form post ("how we installed
  the context-review ritual on a team of five") suitable
  for a personal blog or Latent Space / newsletter;
  anonymised.
- Q4 2027: refresh the full portfolio plan; re-read
  ch. 08 against then-current market; artefacts older
  than 18 months get refresh or retirement decisions.

## §8 Open questions about the market
- Do frontier labs treat "context engineer" as a leveled
  title or does it collapse into MTS with a scope read?
- Is the context-vs-FT memo a real conversation at
  AI-native startups, or is fine-tuning less of a lever
  in practice?
- How much does the crosswalk matter in the US market
  outside explicitly regulated sectors (healthcare,
  finance, government)?

## §9 Follow-up cadence
Review quarterly: next review 2027-03-01.
```

This is one person's plan. Yours will look different.

## What to read before touching the editor

- Chapter 08 of this module. The three signals + the
  disciplined-altitude list are the rubric.
- Chapter 01 and chapter 09 of this module — the
  ownership rule and the five-deliverable summary.
- Your own curriculum output. If a module's exercise is
  not done, your portfolio can't claim its artefact yet.
- (Optional) Current listings for context-engineer-
  adjacent roles. The portfolio reads better when
  calibrated against the specific language of listings
  you're aiming at.

## Acceptance criteria

- **All nine sections are present in `portfolio-plan.md`**.
  "n/a" is acceptable for §5 only when the author has
  genuinely no training/retrieval/eval/agent crossover to
  disclaim (rare for a working engineer); every other
  section must have content.
- **§2 inventory is honest.** Marking an exercise-only
  artefact as "have (real)" is a defect bigger than
  simply marking it "have (exercise-only)".
- **§4 names specific artefacts for each archetype**, not
  "all of them". The whole point of §4 is picking.
- **§5 names specific non-claims** that match the author's
  actual history. Generic non-claims ("not claiming to be
  a model trainer") are weaker than specific ones ("my
  mod-109 red-team work is on the ASR surface; I don't
  own the attack-corpus authorship which lives with
  ai-risk-engineer-X").
- **§7 12-month plan has four quarters**, each with at
  least one specific bullet tied to something concrete.
  "Keep practising" is not a plan item.
- **§8 open questions has at least two items.** These are
  honest unknowns about the market, not placeholders.
- **§9 cadence names a specific next-review date.**

## Stretch goals

- **Portfolio website / repo.** Set up a single public URL
  (personal site, GitHub repo, Notion) that hosts the
  artefacts in anonymised form, one per README. The plan
  becomes the public portfolio's TOC. This is the
  "committed artefact beats resume bullet" signal
  concretised.
- **Peer portfolio review.** Trade portfolio plans with
  one other context engineer (your cohort, your org, a
  curriculum peer). Each of you plays a hiring-manager
  for a different archetype and critiques the other's §4
  lead choices. Record findings as a comment block in
  your plan.
- **Listings sampling.** Pull ten current listings that
  match your target archetypes. Note the keywords they
  use (Context Engineer, Applied AI, MTS, etc.) and the
  specific capabilities they call for. Compare to your §2
  inventory; any capability called out in 3+ listings
  you can't signal is a §7 priority. Short writeup.
- **Resume calibration.** Write a one-page resume whose
  bullets *explicitly cite* your portfolio artefacts
  (not generic bullets). This is the resume shape
  ch. 08's portfolio-over-resume posture produces. Keep
  it short.
- **Compensation calibration.** Pull current Levels.fyi
  data for the role variants in your §1 at the companies
  in your target list. Note the bands; do NOT publish the
  specific numbers in your public portfolio, but keep a
  private note. Compensation is out of scope for the
  exercise; being aware is in scope.
  <!-- needs-research: confirm Levels.fyi URL pattern and
  that it covers context-engineer-adjacent roles at your
  target companies. -->
