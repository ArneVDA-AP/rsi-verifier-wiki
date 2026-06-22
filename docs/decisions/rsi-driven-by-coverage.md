---
title: "RSI Driven by Coverage (Mechanisms 1-3)"
tags: [rsi, coverage, mutation-testing, counterexample-accumulation, overfitting, decision]
---

# RSI Driven by Coverage (Mechanisms 1-3)

**Status:** Fixed
**Date/version:** Spec §3 + §5 (final build spec); the policy for *how* the verifier
self-improves.

## Context

The spec lists four RSI mechanisms, ordered **grounded → speculative**
(`uploads/rsi-verifier-final-spec.md` §3). A separate safeguard (§5) names a real
danger: **verifier overfitting to one generator** — if RSI is driven *only* by where
*this* generator fails, the verifier narrows to that generator's failure modes and
gives false security. The decision is which mechanisms to actually drive RSI with, and
the answer is dictated by both grounding and that overfitting risk.

## Options

The four mechanisms (§3 table), ordered by grounding:

| # | Mechanism | Grounding | Drive RSI with it? |
|---|---|---|---|
| 1 | **Counterexample accumulation** (= CEGIS core) | execution — honest | **Yes (primary).** Every failing input becomes a permanent check; verifier strengthens monotonically. |
| 2 | **Coverage-guided adversarial search** (fuzzing/concolic) | execution — honest | **Yes (primary).** Self-directs toward unexplored behavior; coverage is its own fitness. |
| 3 | **Mutation testing as fitness** | execution — honest | **Yes (primary).** Verifier measures its own discriminative power; self-improves by generating checks that kill survivors. |
| 4 | **Specification mining** (Daikon-style) | **speculative** — can mine spurious invariants | **No / subordinate.** Always validate mined properties against the oracle before trusting them. |

## Decision

**Drive RSI primarily by mechanisms 1–3 (the grounded ones); treat mechanism 4 as
subordinate.** Concretely the spec sharpens this in the overfitting safeguard:

> Drive RSI primarily by **coverage / structure** (fuzz toward unexplored behavior,
> mutate against the spec), **not only** by observed generator failures.

So the engine of self-improvement is *coverage and structure* — fuzzing toward
unexplored behavior and mutating against the spec — rather than purely the set of
inputs where the current generator happened to fail. Mechanism 4 (spec mining) is
[deferred](defer-formal-specmining-llmjudge.md) and, when present, must validate every
mined property against the [frozen oracle anchor](../concepts/frozen-oracle-anchor.md)
before it is trusted.

## Consequences

- This is the design lever behind the [v4 pivot to active search](pivot-to-active-search-v4.md):
  the diagnosed [root cause of the flat v3 results was that the verifier was passive](../findings/v3-root-cause-passive.md)
  — it accumulated counterexamples (mechanism 1) but never *self-directed* search
  (mechanism 2). v4 adds the [active discovery search](../components/active-discovery-search.md)
  and a [line-coverage tracer](../components/line-coverage-tracer.md) to make
  coverage an actual driver, exactly as this decision prescribes.
- Mechanism 3 (mutation as fitness) is the measuring stick for
  [success criterion 2](two-falsifiable-success-criteria.md) *and* a driver: the
  verifier generates checks that kill surviving mutants. The
  [mutation engine](../components/mutation-engine.md) and
  [check-sets](../components/mutation-fitness-checksets.md) implement this.
- The "coverage, not just generator failures" rule is the antidote to overfitting,
  and it pairs with the [anti-gaming coverage gate](../components/anti-gaming-coverage.md)
  that guards the *other* direction (the generator gaming the verifier).
- Keeping mechanism 4 subordinate is why the spec's
  [Mechanisms-1-3 grounding](../concepts/rsi-soundness-non-vanishing-grounding.md)
  keeps RSI sound: improvement is measured against execution reality, never against a
  meta-model.

## Sources

- `uploads/rsi-verifier-final-spec.md` §3 (RSI mechanisms table, grounded →
  speculative), §5 (overfitting safeguard: drive by coverage/structure), §6
  (mutation score as the fitness metric).

## Related

- Concept: [RSI on the Verifier](../concepts/rsi-on-the-verifier.md)
- Concept: [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md)
- Concept: [Passive vs Active Search](../concepts/passive-vs-active-search.md)
- Concept: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- Concept: [RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md)
- Decision: [v4: Pivot to Active Search](pivot-to-active-search-v4.md)
- Decision: [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md)
- Finding: [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md)
- Component: [Active Discovery Search (discover)](../components/active-discovery-search.md)
- Component: [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md)
