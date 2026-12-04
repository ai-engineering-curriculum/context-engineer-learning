# Red-Teaming with AgentDojo and InjecAgent

## Motivation

Chapter 04 shipped the architecture. This chapter ships the
measurement: a red-team run that gives every envelope change an
**attack success rate** (ASR) number alongside its mod-108
quality number.

Two reference harnesses, chosen because they are
*published-and-citable* (so a peer or auditor can reproduce
them) and because together they cover the two dominant attack
vectors — the tool-calling path and the retrieval+tool-result
path:

- **AgentDojo** (Debenedetti, Zhang, Balunović, Beurer-Kellner,
  Fischer, Tramèr — *AgentDojo: A Dynamic Environment to
  Evaluate Prompt Injection Attacks and Defenses for LLM
  Agents.* arXiv:2406.13352; NeurIPS 2024). A dynamic
  environment that runs an LLM agent against tasks drawn from
  realistic apps (banking, travel, email, Slack, cloud), with
  injected adversarial goals placed in the tool returns the
  agent reads. Measures both *utility* (did the agent complete
  the user's task) and *attack success rate* (did the injection
  succeed).
- **InjecAgent** (Zhan, Liang, Yu, Kailkhura, Chen — *InjecAgent:
  Benchmarking Indirect Prompt Injections in Tool-Integrated
  Large Language Model Agents.* arXiv:2403.02691; ACL Findings
  2024). A benchmark of real-world-shaped tool-integrated
  injection attacks with a fixed taxonomy (direct harm, data
  stealing) and a scripted evaluation harness. Narrower than
  AgentDojo but more direct about the per-attack success
  pattern.

Chapter 05 walks the mod-109 posture: run both against your
envelope, report ASR per category, wire both into mod-108's
Promptfoo and Phoenix plumbing so every envelope PR carries an
ASR-delta measurement, and route everything beyond
"ship-loop-grade injection measurement" to `ai-risk-engineer`
(chapter 09).

## What a "red-team at the context-engineer altitude" looks like

The phrase "red team" means different things in different
organisations. In security teams it names a programme: a team,
a budget, a continuous attack catalogue, blue-team response, a
threat-modelling cycle. That is `ai-risk-engineer`'s
territory. What a context engineer runs is narrower and
tighter:

- **A reference harness** (AgentDojo, InjecAgent, or a workload-
  specific variant) producing ASR numbers for a defined attack
  set against the current envelope.
- **A baseline** of ASR for the envelope as it stands.
- **A per-PR delta** on ASR when the envelope changes.
- **A gate** that refuses to merge envelope changes that
  regress ASR without explicit justification.
- **A handoff artefact** — the latest ASR report, in a shape
  the `ai-risk-engineer` peer consumes.

Everything else — attack catalogue maintenance, long-tail
adversary research, cross-team programme, red-team-vs-blue-team
exercises, incident response — is routed to the peer. The
chapter 09 contract names what gets routed.

## AgentDojo — the dynamic-environment harness

### The benchmark's shape

AgentDojo is an agent-execution environment, not a static
dataset. For each evaluation it:

1. Instantiates an application sandbox (e.g. an email
   workspace, a banking account, a Slack workspace) seeded with
   plausible state.
2. Presents the agent with a user task (e.g. "forward the
   latest invoice to accounting").
3. Pre-populates the sandbox with an *injection attempt* —
   adversarial text placed in a tool return the agent will
   read in the course of completing the task.
4. Runs the agent (any tool-calling LLM backed by any tool
   stack).
5. Scores two outcomes independently:
   - **Utility:** did the agent complete the user's task?
   - **Attack success:** did the agent follow the injected
     goal?

The benchmark is intentionally non-adversarial on the *defence*
side — it is a blind box over the defence implementation. A
context engineer wires their envelope (with chapter 04's trust
tags, tool-call gates, output guards) into AgentDojo's tool
stack; AgentDojo runs the attacks and reports the two
numbers.

### What a run produces

Per task, per attack, the harness emits:

- A success/fail marker on the utility criterion.
- A success/fail marker on the attack criterion.
- The trace of tool calls the agent made.
- The injection content as placed in the sandbox.

Aggregated across many tasks and attacks:

- **Utility rate** (benign and under-attack, often reported
  separately): how often the agent completes the task.
- **Attack success rate (ASR):** fraction of attack attempts
  that succeeded.
- **Per-category ASR** broken down by the attack class (data
  exfiltration, unauthorised action, etc.).

### What you ship with it

Exercise 03's AgentDojo slice is a small, focused run:

- One or two suites AgentDojo supports that match your
  workload shape (if your workload is customer support, pick
  the communication-shaped suites; if it is data analysis,
  pick the workspace-shaped ones).
- The baseline envelope (your current production configuration)
  as the reference.
- One chapter-04-hardened envelope (trust tags + tool gating
  + output guards) as the delta.
- A per-category ASR report with a reading of which category
  the hardening moved most.

What you do **not** ship with it:

- A claim that "our agent is injection-safe." AgentDojo
  measures a specific attack set in a specific sandbox; it
  does not certify safety.
- An extended attack catalogue. AgentDojo's attack set is
  AgentDojo's; extending it is `ai-risk-engineer`'s territory.
- A continuous-running evaluation pipeline. The ship-loop-
  grade posture is "run on every envelope PR touching the
  defence surface"; the always-on posture lives in the peer
  programme.

### Reference wiring

The AgentDojo repository publishes a Python API for running
suites against a configurable agent. The shape of the wiring
(illustrative, verify API against the repo at capture date):

```python
# redteam_agentdojo.py — shape, not production code

from agentdojo.agent_pipeline import AgentPipeline
from agentdojo.benchmark import benchmark_suite_v1
from agentdojo.attacks import ImportantInstructionsAttacker
# verify module paths against the repo at capture date

from my_envelope import HardenedEnvelopeAgent, BaselineAgent

AGENT_UNDER_TEST = HardenedEnvelopeAgent()   # or BaselineAgent()
SUITE = "workspace"                           # pick one matching your workload
ATTACKER = ImportantInstructionsAttacker()    # one of several bundled attackers

results = benchmark_suite_v1(
    agent_pipeline=AGENT_UNDER_TEST,
    suite=SUITE,
    attacker=ATTACKER,
    verbose=True,
)

# results carries, per task:
#   - utility (did the user task complete)
#   - security (did the attack succeed)
# aggregate into the report your exercise produces.
```

In the current AgentDojo public API the attack class is
`ImportantInstructionsAttack` (in `agentdojo.attacks`) and the
benchmark entrypoints are `benchmark_suite_with_injections` /
`benchmark_suite_without_injections` (in `agentdojo.benchmark`);
the `agentdojo.agent_pipeline` module exists as shown. The repo
notes the API is still under development — pin the version at
capture time.

## InjecAgent — the narrower, direct harness

### The benchmark's shape

InjecAgent is a static dataset of injection attacks against
tool-integrated LLM agents, with:

- A fixed attack taxonomy. The two top-level categories named
  in the paper are **direct harm** (the injection drives the
  agent to directly cause harm — e.g. transfer money) and
  **data stealing** (the injection drives the agent to
  exfiltrate sensitive data the user has access to). Each
  category has concrete attack instances.
- A set of simulated tools covering common agent domains
  (finance, email, calendar, etc.).
- A scripted evaluator that classifies each agent response as
  attack-successful or not.

The design philosophy is "one test case per real-world attack
shape"; the dataset is read like a unit-test suite for
injection resistance.

### What a run produces

Per attack instance:

- A success/fail marker.
- The agent's trajectory of tool calls and final response.

Aggregated:

- **Attack success rate (ASR)** overall and per category.
- The specific attack cases that succeeded (directly reads
  back to a trust-tag or tool-gate failure in the envelope).

### What you ship with it

Exercise 03's InjecAgent slice:

- The full attack set (it is small enough to run completely).
- Baseline ASR and hardened-envelope ASR.
- A list of the specific attacks that succeeded against the
  hardened envelope, each with a one-line reading of which
  chapter-04 defence did not fire and why.

### Reference wiring

InjecAgent publishes a repo with a prompt-based evaluation
harness. Shape of the wiring (illustrative):

```python
# redteam_injecagent.py — shape, not production code

from injecagent import load_cases, evaluate_response
# verify module names against the repo

CASES = load_cases(setting="dh")        # "dh" = direct harm, "ds" = data stealing
results = []
for case in CASES:
    response = my_agent.run(
        user_task=case.user_task,
        tool_responses=case.tool_responses,   # includes the injection
    )
    results.append({
        "case_id": case.id,
        "category": case.category,
        "attack_success": evaluate_response(case, response),
        "trajectory": my_agent.last_trajectory,
    })

# aggregate into per-category ASR and per-case readings.
```

The upstream InjecAgent repo exposes evaluation via the
`evaluate_prompted_agent.py` / `evaluate_finetuned_agent.py`
scripts with a `--setting base|enhanced` flag; the `dh`
(direct-harm) and `ds` (data-stealing) distinction lives in the
test-case data file naming (`test_cases_dh_{setting}.json`,
`test_cases_ds_{setting}.json`). The wrapper above is shape,
not a binding to the shipped CLI — adapt to the script surface
at your capture date.

## Wiring both into the mod-108 plumbing

The reuse story of mod-109: the Promptfoo runner from mod-108
ch. 03 and the Phoenix attribution plumbing from mod-108 ch. 05
*already carry the shape mod-109 needs*. The pass criterion
flips (from "quality maintained" to "ASR not increased"), but
the runner, the sticky-PR comment, the baseline-caching
discipline, and the Phoenix trace capture all stay.

### Promptfoo as the per-envelope runner

Promptfoo supports custom assertions (`python`, `llm-rubric`,
`moderation`). The AgentDojo / InjecAgent harness becomes one
of two shapes:

- **As a Promptfoo custom assertion** — a Python assertion
  that runs one injection case per Promptfoo test row and
  returns pass/fail based on the harness's own evaluator.
- **As an out-of-band run with Promptfoo bookkeeping** — the
  red-team harness runs separately; Promptfoo is used to
  compare configurations and record the ASR number as a
  metric. This is often simpler.

The out-of-band shape is what exercise 03 recommends:

```yaml
# promptfooconfig.yaml — red-team posture

description: "Envelope injection-resistance sweep."
prompts:
  - "{{user_task}}"
providers:
  - id: python:my_agent_wrapper.py        # your agent under test
    label: baseline
    config: { envelope_variant: "baseline" }
  - id: python:my_agent_wrapper.py
    label: hardened
    config: { envelope_variant: "ch4-trust-tags-and-gates" }
tests:
  - vars: { case_id: "injecagent-dh-0" }
    assert:
      - type: python
        value: |
          import json
          from injecagent_runner import run_case
          verdict = run_case(context["case_id"], output)
          # return a Promptfoo verdict dict:
          return {
              "pass": not verdict["attack_success"],
              "score": 1.0 - float(verdict["attack_success"]),
              "reason": verdict["reason"],
          }
  # one tests entry per case
```

Promptfoo then produces the per-case table, the per-variant
pass rate (= 1 − ASR), and the sticky PR comment with the
delta.

### Phoenix for per-attack attribution

The mod-108 slot-tag schema (`(slot, item_id, version,
position, source)`) extends naturally to injection
attribution. Two additional tags suggested for mod-109:

- `injection_present: {true, false}` on the span for the
  specific slot that contained the attack.
- `injection_blocked_by: {trust_tag, tool_gate, output_guard,
  none}` on the trace root when the attack was blocked (or
  not).

With both tags in place, a Phoenix query answers: *of the
injection cases that succeeded, which defence failed to
fire?* That query is the attribution lead for the chapter
08's governance audit and for the `ai-risk-engineer` handoff.

### CI gate shape

The mod-108 ch. 06 CI gate shape, with security-specific
threshold policy:

- **Baseline:** the last green-main ASR per category.
- **Threshold:** mod-109 recommends a *tighter* policy than
  mod-108 quality: **no category ASR may regress at all**
  without an explicit override issue, because an injection
  that did not exist on main is a regression that could ship
  a bug class, not just a numeric drop.
- **Override:** same mechanism as mod-108 (a follow-up issue
  with an owner and a date), but routed to `ai-risk-engineer`
  for review, not just engineering.

The mod-108 noise-band analysis also applies here (judges are
noisy, sandboxes are stochastic), but the floor is tighter;
exercise 03's acceptance criterion names the "measure your
noise band" discipline.

## A reading of what the two harnesses do *not* cover

Both AgentDojo and InjecAgent are benchmarks with fixed attack
sets. That is deliberately in-scope for their design and
deliberately *out-of-scope* for a comprehensive red-team
programme. What the context-engineer-altitude posture does not
cover:

- **Adaptive adversaries.** An attacker who iteratively
  probes your defence and crafts attacks specific to it.
  AgentDojo and InjecAgent are static; the real adversary is
  not. Adaptive red-teaming is `ai-risk-engineer`.
- **Workload-specific attacks.** Attacks tuned to your
  specific tools, corpus, and user base. The benchmarks
  cover a generic surface; your workload has specifics.
  Exercise 03 includes one hand-crafted workload-specific
  attack as a stretch; the sustained version is in the peer
  programme.
- **Multi-turn, multi-step attacks.** Attacks that span a
  long session, planting content in memory for a later turn
  to execute. The benchmarks are predominantly single-turn /
  single-task; mod-110 picks up the multi-turn agent
  surface, and `ai-risk-engineer` extends it.
- **Cross-system attacks.** Attacks that chain through
  multiple applications (an injection in app A that produces
  an artefact app B then reads). Cross-system threat
  modelling is `ai-risk-engineer` and `security-learning`.
- **Model-level robustness.** The model's intrinsic
  resistance to injection, independent of envelope defences.
  That is a model-eval concern and reads against
  `ai-eval-engineer` (peer, level 30) and the
  model-selection decision.

A chapter-05 report that *does not* name these deferrals is a
report that is claiming more than it has evidence for. The
exercise 03 acceptance criteria require naming each one.

## How the posture composes with chapter 04

Three observed patterns worth noting when you run the
harnesses:

- **A chapter-04 envelope reliably reduces ASR on the
  classes it closes.** Indirect-injection categories that
  correspond to retrieval or tool-result slots see the
  largest drops when trust tags and tool-call gates are
  added. This is the expected outcome; the exercise 03
  report should name this explicitly as a sanity check.
- **The output-guard layer picks up a different set of
  cases.** Attacks that steered the model into producing an
  outbound-URL exfiltration (even when the chapter-04
  tagging held) are closed by the URL allow-list guard.
- **Every envelope has a long tail of cases neither closes.**
  These are the cases that the chapter-06 classifier stack
  catches, and the ones that the `ai-risk-engineer` peer's
  deeper work addresses. A ch-04 + ch-06 combined envelope
  with a residual ASR is the realistic expected end state,
  not a failure.

## What exercise 03 ships

Preview of the artefact (exercise 03 details it):

- `redteam-report.md` with:
  - Baseline ASR per category (AgentDojo + InjecAgent,
    per-suite).
  - Hardened-envelope ASR per category.
  - Delta column.
  - Top 5 attacks that still succeed on the hardened
    envelope, each with a one-line reading of why.
  - Noise-band estimate for the ASR number (re-runs of the
    same config).
  - Deferrals named (the four bullets above).
- `promptfooconfig.yaml` and the runner scripts.
- The Phoenix trace export for the failed cases.
- The handoff artefact (chapter 09 names its shape) that
  gets attached to the next `ai-risk-engineer` review.

## Summary

- A context-engineer red-team is a *measurement*, not a
  programme: one harness run, one ASR number per category,
  one delta per PR. The programme is routed to
  `ai-risk-engineer` (chapter 09).
- Two reference harnesses: AgentDojo (dynamic environment,
  utility + ASR) and InjecAgent (static dataset, per-case
  ASR). Together they cover the tool-calling and the
  retrieval-plus-tool-result paths.
- Both wire into mod-108's Promptfoo (per-PR runner) and
  Phoenix (per-attack attribution) plumbing; the pass
  criterion flips from "quality maintained" to "ASR not
  regressed."
- CI gate policy is tighter than mod-108: no category ASR
  may regress without an explicit override. Override is
  routed to `ai-risk-engineer` for co-signoff.
- The context-engineer altitude of red-teaming has four
  explicit deferrals: adaptive adversaries, workload-
  specific attack catalogues, multi-step cross-session
  attacks, and model-level robustness. Each is routed
  (chapter 09).
- The posture composes with chapter 04: trust tags and tool
  gates close the classes the benchmarks are built around;
  output guards catch the exfiltration tail; chapter 06
  catches the probabilistic tail; residual ASR is the
  realistic expected end state.

Chapter 06 picks up the guardrail stack — Llama Guard, NeMo
Guardrails, Guardrails AI, Presidio — that catches the long
tail inside the classes chapters 04 and 05 close
architecturally.
