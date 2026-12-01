# mod-112-context-program-and-cross-functional-collaboration: Context Engineering Program and Cross-Functional Collaboration

**Estimated effort:** 14 hours

The twelfth and final module of the Context Engineer track.
Raises the mod-101..mod-111 craft to the **program altitude**:
the artefacts a team uses *next quarter* to ship envelopes
without the module author in the room. Mod-111 traces were
per-call; mod-112 artefacts are per-team-per-quarter.

Installs five committed artefacts: a **context design doc**
(ch. 02) that unifies every mod-101..mod-110 engineering
surface onto one 6–10 page document; a **five-reviewer
peer-review panel** (ch. 03) with named slots for
`prompt-engineer`, `rag-engineer`, `ai-eval-engineer`,
`ai-risk-engineer`, and `llm-application-developer`; a
**code-review policy** (ch. 04) classifying every context-
touching PR as safe-to-ship, eval-gate, red-team, or
product-sign-off; an **incident post-mortem context slice**
(ch. 06) with a fixed three-field writeup; and a
**governance crosswalk** (ch. 07) that anchors the mod-109
control shape to EU AI Act Articles 10 / 15, NIST AI RMF
MEASURE / MANAGE, NIST AI 100-2, and the enterprise AI risk
register. Chapter 05 threads the **context-vs-fine-tune**
collaboration seam with `fine-tuning-engineer` (peer,
level 30). Chapter 08 closes the module and the track with
the **IC signalling portfolio** — the title variants and
artefact set that make the discipline legible in the 2026
hiring market.

Routes the ownership lines the module cannot close alone:
`senior-ai-governance-architect` (level 50) for the shared
control-library architecture (ch. 07); `ai-risk-engineer`
(peer, level 25) for the enterprise AI risk register and the
red-team programme (ch. 07); `fine-tuning-engineer` (peer,
level 30) for weights-side work when the context-vs-FT memo
recommends it (ch. 05); `ai-eval-engineer` (peer, level 30)
for broader eval methodology (ch. 06); `agentic-ai-engineer`
(peer, level 30) as a sixth design-review panelist when the
feature is agentic (ch. 03).

## Learning objectives

- Author a 'context design doc' template — problem,
  envelope slot map, retrieval contract, memory contract,
  tool catalog, caching layout, eval plan, security review,
  decomposition — and run one through peer review with
  `prompt-engineer`, `rag-engineer`, `ai-eval-engineer`,
  `ai-risk-engineer`, and `llm-application-developer`.
- Own the context slice of code review — what change to the
  envelope is safe to ship, what requires an eval-gate, what
  requires a red-team pass, what requires product sign-off —
  and defend the policy.
- Collaborate on the context-vs-fine-tune decision with
  `fine-tuning-engineer` (peer, level 30) using the
  framework from mod-107 (many-shot ICL vs. post-training)
  and route the hand-off with evidence.
- Own the context slice of post-incident reviews — which
  envelope field caused the regression, what regression
  fixture is now in the eval suite, what control change is
  proposed.
- Reconcile the context-governance control shape with NIST
  AI RMF MEASURE / MANAGE sub-categories, EU AI Act Articles
  10 / 15, and the enterprise AI risk register; route
  control-library architecture to
  `senior-ai-governance-architect` (level 50) and program-
  level AI risk ownership to `ai-risk-engineer` (peer,
  level 25).
- Position the discipline inside the hiring market — know
  the title variants (Context Engineer, LLM Context
  Engineer, Applied AI Engineer with context framing,
  Member of Technical Staff — Context Engineering, Agent
  Context Engineer) and the signalling portfolio an IC uses
  to be legible to hiring managers in 2026.

## Chapters

- [`01-the-program-altitude.md`](01-the-program-altitude.md)
  — the altitude shift from mod-111 (per-trace) to mod-112
  (per-team-per-quarter); the five artefacts the module
  ships; the three-question ownership template at program
  scope; what the module is explicitly not teaching;
  the seam map against five cross-functional peers plus
  two downstream routes.
- [`02-the-context-design-doc.md`](02-the-context-design-doc.md)
  — the ten-section template (header, problem, envelope
  slot map, retrieval contract, memory contract, tool
  catalog, caching layout, eval plan, security review,
  decomposition, open questions); section-by-section
  content; three anti-patterns the template catches; the
  three downstream artefacts that depend on the doc.
- [`03-running-the-peer-review-panel.md`](03-running-the-peer-review-panel.md)
  — the five-reviewer panel with named slots and specific
  question sets per reviewer; three cadences (greenfield,
  brownfield, per-change micro-review); the resolution log
  shape; three ritual anti-patterns; one-person-team and
  emergency-hotfix exceptions.
- [`04-code-review-policy-for-context-changes.md`](04-code-review-policy-for-context-changes.md)
  — the four-classification policy (safe-to-ship, eval-gate,
  red-team, product sign-off); the decision tree; what each
  gate checks and who signs off; five pushback patterns and
  their rebuttals; three code-review anti-patterns; graceful
  vs ungraceful policy failure.
- [`05-context-vs-fine-tune-collaboration.md`](05-context-vs-fine-tune-collaboration.md)
  — the mod-107 four-quadrant decision framework (knowledge
  / style / reasoning / safety); the four-piece evidence
  bar before escalation; the eight-section co-signed memo
  template; a worked quadrant-B example; the symmetric
  case (FT engineer pushing context change); three memo
  anti-patterns.
- [`06-incident-post-mortem-context-slice.md`](06-incident-post-mortem-context-slice.md)
  — the three-field writeup (which envelope field, which
  fixture, which control change); field-by-field steps
  including mod-111 envelope-diff + minimal-pair replay;
  the mod-111 ex. 04 fixture co-signed by
  `ai-eval-engineer`; the T+1 / T+2 / T+5 / T+10 timing
  contract; when a recurring incident re-opens the ch. 05
  memo.
- [`07-governance-crosswalk-and-routing.md`](07-governance-crosswalk-and-routing.md)
  — the single-table crosswalk (control × EU AI Act × NIST
  AI RMF × NIST AI 100-2 × risk-register row × implementing
  design docs); the four reading directions; routing to
  `ai-risk-engineer` (risk register, red-team programme)
  and `senior-ai-governance-architect` (control-library
  architecture, cross-team reconciliation); refresh cadence
  (T+6 months, event-driven, post-incident); three
  anti-patterns; the not-attestation rule.
- [`08-career-positioning-and-portfolio.md`](08-career-positioning-and-portfolio.md)
  — the 2026 title variants and how to read them; the
  three signals hiring managers read for; the six-to-eight
  anonymisable artefact portfolio drawn from the full
  track; what each artefact signals; disciplined-altitude
  signalling (route rather than claim model training, full
  RAG pipeline, full eval harness, agent architecture);
  interview signals; when to down-level, up-level, or
  side-step a search.
- [`09-what-this-module-ships.md`](09-what-this-module-ships.md)
  — the five concrete deliverables; the 14-hour pacing
  split; seven explicit deferrals outward; composition
  into project 103 (the capstone); a reading map for
  return visits; the closing argument on program altitude
  as craft.

## Exercises

- [`exercise-01`](exercises/exercise-01-context-design-doc-template-and-review.md)
  — draft one full context design doc against the ch. 02
  template for a real feature and run it through the
  ch. 03 five-reviewer panel (real or simulated), landing
  the §10 resolution log with at least one dissent or
  open question.
- [`exercise-02`](exercises/exercise-02-code-review-policy-for-context-changes.md)
  — write the one-page code-review policy in the ch. 04
  shape, pin a version, and apply it to three real
  PRs from the exercise-01 repo (or an existing repo),
  classifying each and running the associated gate.
- [`exercise-03`](exercises/exercise-03-context-vs-fine-tune-decision-memo-with-finetune-engineer.md)
  — draft a context-vs-FT memo in the ch. 05 shape,
  co-signed by a `fine-tuning-engineer` peer (real or
  simulated), filling all eight sections with concrete
  numbers from the exercise-01 feature's current eval + cost
  sheet.
- [`exercise-04`](exercises/exercise-04-incident-post-mortem-context-slice.md)
  — compose a ch. 06 three-field post-mortem over a real or
  synthesised regression on the exercise-01 feature,
  feeding a mod-111 ex. 04 fixture and landing at least one
  control-change PR.
- [`exercise-05`](exercises/exercise-05-rmf-euaiact-crosswalk-for-context-controls.md)
  — write a ch. 07 crosswalk for the exercise-01 feature
  (or a team of features), listing at least five controls
  with specific anchors (article / sub-category, named
  attack class, risk-register pointer); route one control
  explicitly to `senior-ai-governance-architect`.
- [`exercise-06`](exercises/exercise-06-context-engineer-career-portfolio-plan.md)
  — assemble the IC signalling portfolio plan in the
  ch. 08 shape: list which artefacts you currently have
  (across the whole track), which are missing, which lead
  for which org archetype, and the 12-month gap-close
  plan.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent
  content cycles.
- `quizzes/` — knowledge checks land here on subsequent
  content cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — the
Anthropic effective-context-engineering post, the EU AI Act
Official Journal references, the NIST AI RMF 1.0 + AI 600-1
documents, NIST AI 100-2, the Anthropic / OpenAI / Google
fine-tuning product docs, OWASP LLM Top 10 and MITRE ATLAS,
public hiring-signal sources (Latent Space job board,
Levels.fyi), and the peer-track handoff pointers to
`ai-eval-engineer-learning`, `ai-risk-engineer-learning`,
`rag-engineer-learning`, `fine-tuning-engineer-learning`,
`agentic-ai-engineer-learning`, and
`senior-ai-governance-architect-learning`.

## Next

Mod-112 closes the lesson-module sequence. The remaining
scope for the track is the three integration projects:
[`../../projects/project-101-context-envelope-for-one-feature/`](../../projects/project-101-context-envelope-for-one-feature/),
[`../../projects/project-102-memory-tools-and-retrieval-for-a-tool-calling-agent/`](../../projects/project-102-memory-tools-and-retrieval-for-a-tool-calling-agent/),
and
[`../../projects/project-103-end-to-end-context-engineering-package-for-one-production-agent/`](../../projects/project-103-end-to-end-context-engineering-package-for-one-production-agent/).
Mod-112's five artefacts compose into project 103 directly
as the senior-IC-track slice of the full end-to-end
context-engineering package.
