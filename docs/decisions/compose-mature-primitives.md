---
title: "Compose Mature Primitives"
tags: [cegis, property-testing, mutation-testing, maturity, decision]
---

# Compose Mature Primitives

**Status:** Fixed
**Date/version:** Spec §0 (final build spec); foundational design stance.

## Context

The spec opens with an unusual claim for a research-flavored project:
**"This is not novel, and that is the point."** (`uploads/rsi-verifier-final-spec.md`
§0). The core loop is CEGIS — counterexample-guided inductive synthesis
(Solar-Lezama, 2006–2008) — and every supporting piece is a battle-tested primitive
with years of field use. The deliberate decision is to *compose* these primitives for
one specific use case rather than invent a new mechanism.

The motivation is risk: a personal harness aiming to get frontier-like quality out of
accessible models on structured tasks cannot afford to bet on unproven research. The
maturity of the parts is the **insurance**.

## Options

| Option | Description | Why kept / rejected |
|---|---|---|
| **Compose ~18 years of mature primitives** (chosen) | CEGIS + property-based testing + mutation testing + (deferred) spec mining, wired for one use case | The value is *fit to the use case*, not invention; each part is independently de-risked. |
| Invent a novel verification mechanism | new RSI/verification research | **Rejected.** Adds research risk to a build whose goal is reliability, not a paper; the spec explicitly disclaims novelty (§8: "Isn't: novel research"). |

## Decision

Build the verifier by **composing mature primitives**, each chosen for being
battle-tested:

- **CEGIS** (Solar-Lezama, 2008) — the [verify-refine loop](../components/cegis-loop.md):
  a learner proposes, a verifier exposes counterexamples, counterexamples accumulate,
  corner cases are discovered automatically.
- **Verifiable rewards (RLVR)** — verifiable-reward signal, mainstream 2025–26.
- **Property-based testing** (QuickCheck / Hypothesis) — the
  [property / differential rung](../components/property-differential.md) and the
  Hypothesis example database as the [accumulator](../components/counterexample-accumulator.md).
- **Mutation testing** (`mutmut` / `cosmic-ray`) — the verifier's own
  [fitness metric](../concepts/mutation-score-fitness.md).
- **Specification mining** (Daikon) — present in the design but **subordinate and
  deferred** (see below).
- **Formal-verifier-guided synthesis** (AlphaVerus) — the source of the
  [reward-hacking safeguard](../concepts/coverage-anti-gaming.md).

The build composes roughly **18 years of CEGIS / property-based-testing /
mutation-testing work** for a single purpose: getting frontier-like quality out of
accessible models on structured tasks, in a personal harness.

## Consequences

- **The bet is the composition, not any single part.** The two
  [falsifiable success criteria](two-falsifiable-success-criteria.md) test whether
  this *particular* composition delivers — depth over breadth, and real RSI — not
  whether CEGIS or mutation testing work in general (they do).
- Maturity de-risks the engineering but does **not** guarantee the result: the
  MVP/v2/v3 runs returned [null](../findings/v3-claim1-null.md) and
  [flat](../findings/v3-claim2-flat-null.md) on the headline claims even with mature
  parts, because the open question is in the *coupling*, not the components.
- It shapes the build order: established primitives go in first (frozen oracle,
  property tests, accumulation); the one speculative primitive (spec mining) is
  [deferred](defer-formal-specmining-llmjudge.md) until the grounded core stands.
- It explains the [csvnorm-first](csvnorm-first-target.md) and
  [clean-room staged rebuild](clean-room-rebuild-staged.md) choices: prove the mature
  composition on a small target before scaling the task ladder.

## Sources

- `uploads/rsi-verifier-final-spec.md` §0 (honest provenance), §3 (mechanisms table),
  §7 (first build with real tools), §8 (closing), Sources section.

## Related

- Concept: [CEGIS](../concepts/cegis.md)
- Concept: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- Decision: [Two Falsifiable Success Criteria](two-falsifiable-success-criteria.md)
- Decision: [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md)
- Decision: [csvnorm as First Target](csvnorm-first-target.md)
- Component: [CEGIS Loop (verify_refine)](../components/cegis-loop.md)
