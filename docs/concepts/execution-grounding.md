---
title: "Execution Grounding"
tags: [execution-grounding, oracle, grounding-strength, concept]
---

# Execution Grounding

**Verify by running the thing against reality, not by asking a model whether it looks
right.** Execution grounding is the strongest verifier signal available, and it is the
property that gives this project its leverage: the verifier's counterexamples are real
because a candidate either fails on a concrete input or it does not. No model judgment
sits between the verdict and the truth.

## How it applies here

The verifier's entire ladder is ranked by **grounding strength**, and the rule is to
place each oracle as high as the domain allows
(`uploads/NOTE-autoverify-grounded-oracle.md`):

1. **Grounded execution** — run it, observe reality. **Strongest.** Possible wherever a
   deterministic/observable runtime exists.
2. **Formal check** — sound, but needs a spec to check against.
3. **Model-as-judge** — cheap and general, but shares the generator's blind spots.
   *Fallback, not default.*

Every grounded rung in this stack is tier 1: the [frozen pytest oracle](frozen-oracle-anchor.md)
runs candidate code against a real acceptance suite; the
[property / differential checks](../components/property-differential.md) execute the
candidate and a [zero-LLM reference](../components/reference-generator.md) and compare
outputs; [mutation testing](mutation-score-fitness.md) injects real bugs and runs the
check set to see which die. None of these is a model judging a model.

The NOTE frames the auto-verify loop in Claude Code Desktop (edit → run server →
screenshot/inspect DOM → re-edit) as a *shipped reference implementation* of tier-1
grounding in a domain where execution is cheap. Its oracle is "the real running app,
real DOM, real console errors" — not a model. Same CEGIS skeleton, with the oracle
pushed to the strongest possible rung.

## Why it is the leverage point

A verifier's value is its **gap** from the generator. Execution grounding *maximizes*
that gap because the verifier is not a model at all — it cannot share the generator's
systematic blind spots. This is the perpendicular line against the earlier finding that
same-family model panels share blind spots: the lever is the *verifier*, and the
strongest verifier signal is execution, "which no model panel can match"
(`uploads/NOTE-autoverify-grounded-oracle.md`). See
[Different-Machine Leverage](different-machine-leverage.md).

Execution grounding is also what makes the verifier's **self-improvement honest**: the
verifier can measure its own gains against reality without a meta-model, because the
measurement (does this check kill this bug? does this input still fail?) is itself
executed. See [RSI on the Verifier](rsi-on-the-verifier.md) and
[RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md).

## Where it appears in the stack

- [Frozen-Oracle Anchor](frozen-oracle-anchor.md) · [Oracle Harness](../components/oracle-harness.md) — tier-1 grounding, rung 1.
- [Property / Differential Checks](../components/property-differential.md) — executed invariants and twin-comparison.
- [Independence Ladder](independence-ladder.md) — the full rung ordering this grounding strength induces.
- [Scope: Formally-Checkable Only](../decisions/scope-formally-checkable-only.md) — the boundary that keeps execution grounding *possible*.

## Key distinctions

- **Execution grounding vs formal check.** Both sit *above* model-as-judge. Execution
  observes a concrete run (cheap, but only the inputs you ran); a formal check is sound
  over all inputs but needs a spec the candidate can be checked against
  ([deferred here](../decisions/defer-formal-specmining-llmjudge.md)).
- **Execution grounding vs model-as-judge.** The whole point of the project is to *not*
  default to a model panel because it is convenient — push the oracle toward grounded
  execution as hard as the domain permits, and fall back to model-judgment only for what
  genuinely cannot be executed. The verifier here never calls an LLM at all —
  [The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md).

## The open question this concept carries

For domains where execution is **expensive, partial, or impossible**: what is the
closest grounded surrogate, and how far up the strength ladder can the oracle be pushed
before model-judgment is unavoidable? (`uploads/NOTE-autoverify-grounded-oracle.md`,
open question.) The project's own escalation history is a case study — the SQL tasks lost
the AST-mutatable reference (sqlite is a C engine, not Python), forcing differential
grounding against a Python re-implementation; see
[mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md) and
[BIRD Gold-SQL Noise](../findings/bird-gold-sql-noise.md).

## Sources

- `uploads/NOTE-autoverify-grounded-oracle.md` — the grounding-strength ladder, the auto-verify reference, the carried-forward open question.
- `uploads/rsi-verifier-final-spec.md` §0, §3, §4 (the independence ladder is ordered by grounding).
