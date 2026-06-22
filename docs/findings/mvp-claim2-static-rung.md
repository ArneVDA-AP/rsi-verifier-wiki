---
title: "MVP 'Verifier > Oracle' is the Static Rung"
tags: [claim2, rsi, mutation-score, property-rung, accumulation, different-machine, finding]
---

# MVP 'Verifier > Oracle' is the Static Rung

**Component:** [Property / Differential Checks](../components/property-differential.md) · [Mutation Engine](../components/mutation-engine.md) · [Counterexample Accumulator](../components/counterexample-accumulator.md)
**Severity:** Insight

The MVP's gate-4 "the verifier exceeds its own human-authored oracle" **HOLDS** — but the
honesty note matters more than the verdict: the entire lift comes from the **static
differential-property rung**, *not* from counterexample accumulation. The RSI-via-accumulation
claim is gate 5, which is [flat](mvp-m2-flat-saturation.md).

## What happened (the numbers)

Gate 4 compared two check sets against the same 116 importable mutants of the trusted
reference (`runs/results.json`, `gate4_claim2_rsi_snapshot`):

- **oracle-only:** kills **76/116** (score 0.655)
- **enriched (oracle + properties + accumulator):** kills **81/116** (score 0.698)
- **+5 mutants** the 26-test human oracle misses; `holds: true`.

So the verifier *is* a [different machine](../concepts/different-machine-leverage.md) than its
own oracle: it kills defects the human test suite cannot see. That part is real.

## Root cause — where the +5 actually comes from

The load-bearing honesty note (`runs/REPORT.md` gate 4, and the `detail` field in
`results.json`): **all +5 kills are produced by the static Hypothesis differential-property
rung** — a fixed checker that is genuinely a different machine than the oracle. It is **NOT**
evidence of self-improvement or accumulation:

- The lone banked counterexample in the `csvnorm` store is a **non-discriminating rung-1
  placeholder** — `input=None`, `property_broken="oracle:suite"` (the same coarse CE described
  in [MVP Falsify Stalls at Coarse Rung-1](mvp-coarse-gradient-rung1.md)). *(Provenance: the
  committed `runs/` records do not preserve the gate-4 `csvnorm` store file, so these exact
  field values are read off the **code path** — `run_m0` banks the rung-1 `oracle:suite` CE via
  `_acc.add('csvnorm', ce)` and `run_m1_claim2` reloads that same store, both in
  `verifier/experiment.py` — and corroborated by the gate-4 `detail` in `runs/results.json`
  ("non-discriminating placeholder, 0 marginal kills"), not from a citable store artifact.)*
- That placeholder contributes **0 marginal kills**: props-only and props+accumulator both
  kill 81/116. `accumulator_size: 1`, but that one entry is inert.

In short: gate 4 proves *"adding a property rung helps once"* — a one-shot **snapshot**, not a
trajectory. It does not prove the accumulation **mechanism**. That distinction was anticipated
in the MVP design, which explicitly flagged M1/Claim-2 as a "single before/after snapshot"
whose accumulator naturally holds whatever the loop banked, separate from the recursive M2
trajectory.

## Resolution / workaround

No code fix — this is a **claim-attribution** finding, and the report states it plainly so the
+5 is never over-read as RSI. The follow-on hardening did tighten the bookkeeping around it:
the Claim-2 denominator was unified to the importable count `/116` (was mixing `/116` and
`/120`) with a defensive equality assert (`988bf47`), and the null-placeholder CE inflating
`accumulator_size` was **logged for v2** as a representation/provenance issue.

The real RSI question — does the *accumulated* set rise across cycles — is gate 5
([MVP M2 Held-Out Trajectory Flat](mvp-m2-flat-saturation.md)) and stays flat, then is
re-tested at higher scope in [v3 Claim-2](v3-claim2-flat-null.md).

## Lessons

- **Separate the property rung's lift from accumulation's lift, always.** A combined check set
  can let the strong static rung mask a dead accumulator. This is exactly why M2 isolates
  `oracle + accumulated[1..k]` as its headline curve.
- **"Verifier > oracle" and "verifier self-improves" are different claims.** The first is a
  static-rung property (held here); the second is the accumulation trajectory (not held). Do
  not let a held #4 borrow credibility for #5.
- A non-discriminating placeholder CE counts toward `accumulator_size` but kills nothing —
  treat store *size* as a poor proxy for store *value*.

!!! note "Low-N caveat"
    First-measurement result, one task (`csvnorm`), one model (Haiku-4.5), single before/after
    snapshot (N=1 measurement). Directional, not robust.

## Related

- [Concept: Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Concept: RSI on the Verifier](../concepts/rsi-on-the-verifier.md) · [Concept: Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Concept: Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Concept: Independence Ladder](../concepts/independence-ladder.md)
- [Component: Property / Differential Checks](../components/property-differential.md) · [Component: Mutation Engine](../components/mutation-engine.md) · [Component: Counterexample Accumulator](../components/counterexample-accumulator.md) · [Component: Mutation-Fitness Check-Sets](../components/mutation-fitness-checksets.md)
- [Finding: MVP M2 Held-Out Trajectory Flat](mvp-m2-flat-saturation.md) — the accumulation-mechanism gate, which is flat.
- [Finding: MVP Falsify Stalls at Coarse Rung-1](mvp-coarse-gradient-rung1.md) — why the banked CE is a non-discriminating placeholder.
- [Decision: Invariant: The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md)
