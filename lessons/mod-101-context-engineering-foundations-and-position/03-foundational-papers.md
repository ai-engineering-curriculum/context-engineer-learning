# Foundational Context-Shaping Papers

## Motivation

Four papers published between 2022 and 2023 established the vocabulary this
entire track uses. Every downstream module leans on at least one of them. You
should be able to:

- name the paper,
- state its claim in one sentence,
- state its *context-engineering consequence* in one sentence, and
- recognise the pattern in production code that is descended from it.

This chapter is a curated reading guide, not a replacement for the papers.
Read them in the order given; the chronology is also the dependency order.

## The four papers

| # | Paper | Venue / arXiv | Core claim | Envelope consequence |
|---|---|---|---|---|
| 1 | **Chain-of-Thought Prompting Elicits Reasoning in Large Language Models** — Wei et al. (Google), 2022. | arXiv:2201.11903 | Prompting a sufficiently capable model with intermediate reasoning steps ("let's think step by step" style, or few-shot examples that *show* the reasoning) measurably improves performance on arithmetic, symbolic, and commonsense tasks. | The envelope has a *reasoning-scaffold* slot. Few-shot exemplars and explicit "think step by step" instructions are not decoration; they change behaviour. Mod-102 and mod-108 treat them as a first-class slot with their own eval. |
| 2 | **Self-Consistency Improves Chain-of-Thought Reasoning in Language Models** — Wang et al. (Google), 2022. | arXiv:2203.11171 | Sampling multiple chain-of-thought completions and taking a majority vote (or more sophisticated aggregation) over the final answers improves accuracy over greedy decoding on reasoning tasks. | The envelope is not consumed once per task — it is consumed *N* times, and the aggregation layer is part of the system. Mod-106 treats the economics; mod-108 and mod-111 treat the eval and attribution. |
| 3 | **ReAct: Synergizing Reasoning and Acting in Language Models** — Yao et al. (Princeton / Google), 2022/2023. | arXiv:2210.03629 | Interleaving a "thought → action → observation" loop — where the model emits a reasoning step, then a tool call, then receives the tool's output back — outperforms pure chain-of-thought and pure action-only baselines on knowledge-intensive and decision-making tasks. | This is the dominant shape of tool-using agents in production. It names the envelope slots `scratchpad`, `tool_call`, and `tool_result` as structurally required, and makes their formatting a context-engineering decision. Mod-105 and mod-110 build on it. |
| 4 | **Constitutional AI: Harmlessness from AI Feedback** — Bai et al. (Anthropic), 2022. | arXiv:2212.08073 | A model can be aligned using a written "constitution" of principles plus AI-generated feedback, with far less human feedback than RLHF. The principles themselves are text that steers behaviour. | The *constitution* / *policy* text is an envelope slot the context engineer owns. Mod-109 uses the pattern directly: safety policies, refusal rubrics, and content rules live as curated text, not as code. The post-training half is routed to `fine-tuning-engineer`. |

## How to read each paper (≈ 30 minutes / paper)

Each paper is short enough to read end-to-end in one sitting, but for an
engineer the useful artefact is a one-page note in your own words. Exercise 03
turns that note into a deliverable; what follows is the reading template.

For each paper, answer in four lines:

1. **Claim.** The one sentence a reviewer would accept as "yes, that is the
   point of this paper."
2. **Setup.** What model(s), what tasks, what baselines.
3. **Why the result holds.** The mechanism the authors argue for, in your own
   words. If you cannot say it in a sentence, re-read sections 3 and 4.
4. **Envelope consequence.** The concrete change this makes to how you lay out
   a context payload today. If you cannot name a slot it affects, you have not
   finished reading it.

## Anti-patterns to avoid

- **Reading for the metric.** Every paper has a hero number. The number is not
  the point. The *shape* of the change — "scratchpad before action", "majority
  vote over samples", "principles as text" — is.
- **Confusing the demonstration with the recipe.** CoT was demonstrated on
  arithmetic benchmarks; that does not mean "think step by step" is a free win
  on every task. Self-Consistency assumes an aggregable answer; chat replies
  are not always aggregable. ReAct assumes tools with cheap, frequent calls;
  not every integration tolerates that. Note the preconditions, not just the
  result.
- **Treating "chain-of-thought" as a slot you must always include.** Modern
  Anthropic and OpenAI models already do substantial internal reasoning
  (Claude's extended-thinking mode, OpenAI's reasoning models). Explicit
  scratchpad guidance now interacts with native reasoning in ways that must be
  evaluated, not assumed. Mod-108 revisits this.
- **Reading one paper and extrapolating to a system.** These four together are
  the vocabulary; a production envelope is not a one-paper implementation.

## Suggested reading order and timing

A learner comfortable reading one paper per week can cover the four in the
first two weeks of the track. Pair the reading with the toolchain bootstrap
(ch. 05) so you can try each pattern in a Jupyter notebook as you read.

| Week | Paper | Pair with |
|---|---|---|
| 1 | Chain-of-Thought (Wei) | Toolchain bootstrap (ch. 05). Try a two-shot CoT prompt against a math problem on two providers. |
| 1 | Self-Consistency (Wang) | Extend the CoT notebook to sample N completions and majority-vote. |
| 2 | ReAct (Yao) | Add a toy tool (local Python function wrapped as a tool definition) and run a 3-step ReAct loop. |
| 2 | Constitutional AI (Bai) | Draft a 5-line "constitution" and test the model's behaviour when a user request violates it. |

## What this gives you for the rest of the track

By the end of the four papers you have the terms **scratchpad**, **tool
call**, **tool result**, **few-shot exemplar**, **constitutional / policy
text**, **self-consistency / sampling aggregation**, and **reasoning
chain** as first-class vocabulary. Those terms appear in Anthropic's and
OpenAI's provider docs, in LangGraph / DSPy abstractions, in MCP primitives,
in Phoenix traces, and in every eval harness you will touch. If you can map
each term back to the paper that minted it, your envelope design conversations
stop drifting.

## Summary

- Four papers minted the vocabulary: Chain-of-Thought, Self-Consistency,
  ReAct, Constitutional AI.
- Each has a direct, nameable consequence on the context envelope.
- Read for the *shape* of the change, not for the hero metric.
- Exercise 03 turns the reading into a one-page ledger you can defend to a
  peer.
