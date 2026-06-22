---
title: "Invariant: The Verifier Never Calls an LLM"
tags: [invariant, different-machine, llm-judge, cegis, decision]
---

# Invariant: The Verifier Never Calls an LLM

**Status:** Implemented
**Date/version:** Spec §0/§4 (design intent); enforced in code at
`verifier/cegis.py` (MVP onward).

## Context

The single sharpest design constraint in the project: **the verifier is a different
machine from the generator.** An LLM-judge is the *same machine* as the generator, so
it shares the generator's bias and has the smallest possible verification *gap* — and
the gap is the whole source of leverage (the P/NP asymmetry: verification cheaper and
independent of generation). The spec therefore makes the generator the *only* LLM in
the picture; the verifier is "a test runner + property engine + fuzzer + mutation
harness + a growing counterexample store" (`uploads/rsi-verifier-final-spec.md` §4).

This page records the constraint as an *enforced invariant*, because it is the kind of
property that quietly erodes unless guarded: it would be easy, under pressure to make a
rung "smarter," to slip an LLM into the verifier and silently collapse the gap.

## Options

| Option | Description | Why kept / rejected |
|---|---|---|
| **Verifier never calls an LLM** (chosen) | every rung is execution / formal check / search; generate & refine are injected callables | Maximizes the verification gap; the verifier's self-improvement stays honestly groundable without a meta-model. |
| Allow an LLM rung in the verifier | LLM-judge as a fallback rung | **Rejected.** Same machine as the generator → minimal gap, shared bias; this is the regime the project defines itself *against* (§0, §1). |

## Decision

The verifier **never calls an LLM.** The LLM lives *only* on the generator side, and
even there it is injected into the loop as opaque callables — the verifier core does
not own or invoke the model.

This is enforced concretely in `verifier/cegis.py`:

- The module docstring states the contract in plain text:
  **"NEVER calls an LLM. generate/refine are injected callables."**
- `verify_refine(generate, refine, ...)` takes `generate` and `refine` as
  **parameters** — the loop calls `generate()` / `refine(cand_src, ce, diag)` but has
  no knowledge of, or dependency on, any model. Every module it imports is the
  verifier's own execution machinery — `falsify`, `accumulator`, `oracle`, `types` at
  the top level, plus a lazy `verifier.task_spec.get_task` inside `_resolve_task`. None
  is an LLM.
- Everything the loop does between candidate and verdict —
  [falsify](../components/falsifier.md), [accumulate](../components/counterexample-accumulator.md),
  oracle scoring — is deterministic execution against the
  [frozen oracle](../concepts/frozen-oracle-anchor.md) and properties.

## Consequences

- The injected-callable shape is what makes the [CEGIS loop](../components/cegis-loop.md)
  reusable across the depth-vs-breadth A/B arms without the verifier ever touching a
  model: the same `verify_refine` drives the csvnorm experiments (MVP/v2/v3) regardless
  of which generate/refine callables are injected. (The v4 EvalPlus harness takes a
  different, also LLM-free path — [`discover()`](../components/active-discovery-search.md)
  plus mutant generation/classification rather than `verify_refine` — so the invariant
  holds there too, but via a separate entry point, not this loop.)
- It keeps [RSI on the verifier sound](../concepts/rsi-soundness-non-vanishing-grounding.md):
  because no rung is a model, the verifier can measure its own improvement against
  execution reality rather than against a meta-model's opinion of itself.
- It is the operational form of [Different-Machine Leverage](../concepts/different-machine-leverage.md)
  and the reason the [LLM-judge path is deferred / out of scope](defer-formal-specmining-llmjudge.md).
- It composes with the [formally-checkable scope](scope-formally-checkable-only.md):
  staying inside checkable domains is *what makes* a no-LLM verifier possible — there
  is always an execution or formal check to fall back on, so no rung needs a model.

## Sources

- `verifier/cegis.py` — module docstring ("NEVER calls an LLM. generate/refine are
  injected callables") and the `verify_refine(generate, refine, ...)` signature /
  imports (top-level `falsify`, `accumulator`, `oracle`, `types`; a lazy
  `verifier.task_spec.get_task` in `_resolve_task` — none an LLM). `verify_refine`'s
  task resolution defaults to `csvnorm`; the v4 EvalPlus path lives in
  `verifier/experiment_v4.py` via `discover()` / `generate_mutants` /
  `classify_survivors`, not `verify_refine`.
- `uploads/rsi-verifier-final-spec.md` §0 (why a non-LLM verifier), §4 (the verifier
  is a different machine; the generator is the only LLM).

## Related

- Concept: [Different-Machine Leverage](../concepts/different-machine-leverage.md)
- Concept: [Independence Ladder](../concepts/independence-ladder.md)
- Concept: [RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md)
- Decision: [Scope: Formally-Checkable Only](scope-formally-checkable-only.md)
- Decision: [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md)
- Component: [CEGIS Loop (verify_refine)](../components/cegis-loop.md)
- Component: [Falsifier (multi-rung)](../components/falsifier.md)
