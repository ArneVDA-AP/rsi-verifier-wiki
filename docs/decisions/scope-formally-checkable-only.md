---
title: "Scope: Formally-Checkable Only"
tags: [scope, domain-boundary, falsifier, llm-judge, decision]
---

# Scope: Formally-Checkable Only

**Status:** Fixed
**Date/version:** Spec §1 (final build spec); foundational, applies to all of MVP–v4.

## Context

A verifier earns its keep by being a *different machine* from the generator — it
**executes** or **formally checks** the candidate rather than opining on it. That
leverage only exists where a candidate can be objectively falsified. The spec draws
a hard, non-negotiable line up front (`uploads/rsi-verifier-final-spec.md` §1)
between domains where a counterexample is a real, executable object and domains where
"is this correct?" has no falsifier.

The whole architecture downstream of this decision — the
[falsifier](../components/falsifier.md), the [frozen oracle](../concepts/frozen-oracle-anchor.md),
[mutation-score fitness](../concepts/mutation-score-fitness.md) — presupposes that
"wrong" is *checkable*. If the output were fuzzy prose, none of those rungs would
have anything to grip.

## Options

| Option | What it covers | Why kept / rejected |
|---|---|---|
| **Formally-checkable domains only** (chosen) | code, structured data, math, logic — anywhere you can execute or formally check | The verifier's entire leverage (a counterexample is *objectively real*) exists only here. |
| General outputs incl. fuzzy/open-ended | research, judgment, prose | **Rejected as out of scope.** "Is this insight correct?" has no falsifier; that regime falls back to an LLM-judge — the exact *same machine* the design rejects (see [Different-Machine Leverage](../concepts/different-machine-leverage.md)). |

## Decision

Restrict the verifier to **formally-checkable domains**: code, structured data,
math, logic — anywhere a candidate can be **executed** or **formally checked**. The
target tasks named in the spec are `csvnorm`, agentic code, and structured outputs.
Fuzzy/open-ended outputs are **explicitly out of scope**: there is no falsifier for
"is this insight correct," so that regime is left to an LLM-judge, which this project
deliberately is not.

The spec is blunt that this boundary is *why* execution-grounded self-improving
verification is **not** a general RSI/AGI solution — it does not generalize past
checkable domains — and *why* it is the right tool for a bounded build that lives
entirely inside that domain.

## Consequences

- The boundary is a feature, not a limitation: it is what lets every rung of the
  [independence ladder](../concepts/independence-ladder.md) be grounded in execution
  rather than in another model's opinion.
- It forecloses an entire class of escape hatches. When a task saturates (e.g.
  [EvalPlus MBPP+ saturated for Haiku](../findings/evalplus-mbpp-saturated.md)), the
  response is to find a *harder formally-checkable* task, never to relax into fuzzy
  judgment.
- It pairs with the [invariant that the verifier never calls an LLM](verifier-never-calls-llm.md):
  staying inside checkable domains is what makes that invariant *possible*.
- It scopes the deferral decisions: the [LLM-judge / spec-mining / SMT path is deferred](defer-formal-specmining-llmjudge.md),
  and the no-oracle LLM-judge path in particular is the regime *outside* this
  boundary.

## Sources

- `uploads/rsi-verifier-final-spec.md` §1 (Domain boundary), §0 (why a non-LLM
  verifier), §8 (what this is and isn't).

## Related

- Concept: [Formally-Checkable Scope Boundary](../concepts/formally-checkable-scope-boundary.md)
- Concept: [Different-Machine Leverage](../concepts/different-machine-leverage.md)
- Concept: [Execution Grounding](../concepts/execution-grounding.md)
- Decision: [Invariant: The Verifier Never Calls an LLM](verifier-never-calls-llm.md)
- Decision: [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md)
- Component: [Falsifier (multi-rung)](../components/falsifier.md)
