---
title: "Falsifier Rung Order (1-5-3)"
tags: [falsify, rung-order, independence-ladder, oracle, accumulator, decision]
---

# Falsifier Rung Order (1-5-3)

**Status:** Implemented (MVP) — preserved through v2/v3.
**Date/version:** MVP; `verifier/falsify.py`.

## Context

The falsifier runs several independent checks (rungs) against a candidate and
**stops at the first counterexample** (`rungs="highest"`). The rungs differ in cost,
in how concrete a gradient they produce, and in what they ground against. The order
in which they fire decides which CE the loop sees first — and therefore what feedback
`refine` gets. The available rungs are: rung 1 the **frozen acceptance suite**
(oracle, ground truth), rung 5 **accumulator replay** (banked counterexamples), and
rung 3 the **Hypothesis property differential** (vs the trusted reference). Rung 2
(formal/SMT) is deliberately deferred (see
[Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md)).

The rung *numbers* come from the spec's independence ladder; the *execution order*
is a separate engineering decision.

## Options

| Order | Why kept / rejected |
|---|---|
| 3 → 5 → 1 (properties first) | Rejected — the Hypothesis differential is the most expensive rung; running it before the cheap, ground-truth oracle wastes work and can surface a CE the authoritative oracle would have caught for free. |
| **1 → 5 → 3** (chosen) | Cheapest-and-most-authoritative first (frozen oracle), then the cached banked CEs (a fast regression check that prior counterexamples stay fixed), then the expensive open-ended property search. |

## Decision

`falsify(cand_src, ref_src, ...)` runs **rung 1 → rung 5 → rung 3**, stopping at the
first counterexample:

1. **Rung 1 — frozen acceptance suite (oracle).** Score the candidate against the
   sha-locked pytest suite. If `total == 0` (candidate does not run/import) or it
   fails any test, return a CE immediately. By default this is the suite-level
   `oracle:suite` summary; with `localize_oracle_fail=True` it also localizes a
   concrete minimal failing input (the v2
   [re-architecture](rearchitect-falsify-input-rung.md)).
2. **Rung 5 — accumulator replay.** Replay every banked counterexample for this
   `store_key`; if the candidate re-fails one, return it. This makes the banked set a
   permanent, growing **regression check** — the substrate of RSI on the verifier.
3. **Rung 3 — Hypothesis property differential.** Only reached if the candidate
   passes the oracle *and* every banked CE. Search for a fresh diverging input
   against the trusted reference; return it if found.

If the candidate survives all three, it is `not_falsified`, and the
[anti-gaming coverage gate](../components/anti-gaming-coverage.md) is computed (relaxed to `1.0`
for non-csvnorm tasks, whose coverage probe is csvnorm-specific) with a low-coverage
warning below 0.6.

**Why oracle-first and accumulator-before-properties:**

- The frozen oracle is the immovable ground-truth anchor — anything it rejects is
  *definitionally* wrong, so it should gate before any reference-relative rung.
- Banked CEs (rung 5) are O(replay) cheap and are precisely the failures the
  verifier already *learned*; checking them before the open-ended property search
  catches regressions immediately and cheaply.
- The property differential (rung 3) is the most expensive (Hypothesis search), so it
  runs last and only when nothing cheaper has already falsified.

## Consequences

- The order makes rung 5 the **mechanism of accumulation**: every cycle, more banked
  CEs gate before the property search, so the verifier's learned, concrete checks
  accumulate as a permanent front-line. This is the heart of
  [Counterexample Accumulation](../concepts/counterexample-accumulation.md).
- `rung_used` is reported on every result, so experiments can see *which* rung
  falsified — this surfaced the finding that the MVP's depth-vs-breadth signal was
  driven by the **static rung-1 oracle**, not by accumulation. See
  [MVP 'Verifier > Oracle' is the Static Rung](../findings/mvp-claim2-static-rung.md).
- Because rung 1 fires first and (pre-v2) returned only a coarse suite-level CE, the
  concrete input-level gradient was gated behind passing the oracle — the exact
  stall the [v2 re-architecture](rearchitect-falsify-input-rung.md) fixed.

## Sources

- `verifier/falsify.py` (rung order, the stop-at-first-CE logic, `localize_oracle_fail`,
  the coverage gate).

## Related

- Component: [Falsifier (multi-rung)](../components/falsifier.md)
- Component: [Oracle Harness (frozen suite)](../components/oracle-harness.md)
- Component: [Counterexample Accumulator](../components/counterexample-accumulator.md)
- Component: [Property / Differential Checks](../components/property-differential.md)
- Concept: [Independence Ladder](../concepts/independence-ladder.md)
- Concept: [Counterexample Accumulation](../concepts/counterexample-accumulation.md)
- Concept: [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md)
- Component: [Anti-Gaming Coverage Gate](../components/anti-gaming-coverage.md)
- Decision: [Re-architect the Input-Level Rung (v2)](rearchitect-falsify-input-rung.md)
- Decision: [Defer SMT / Spec-Mining / LLM-Judge](defer-formal-specmining-llmjudge.md)
- Finding: [MVP 'Verifier > Oracle' is the Static Rung](../findings/mvp-claim2-static-rung.md)
