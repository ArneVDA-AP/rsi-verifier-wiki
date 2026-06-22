---
title: "MVP M2 Held-Out Trajectory Flat"
tags: [m2, rsi, mutation-score, accumulation, held-out, saturation, finding]
---

# MVP M2 Held-Out Trajectory Flat

**Component:** [CEGIS Loop](../components/cegis-loop.md) · [Active Discovery Search](../components/active-discovery-search.md) · [Train/Exam Mutant Partition](../components/exam-partition.md)
**Severity:** Result

This is the MVP's gate-5 verdict: the recursive self-improvement trajectory **does not
hold** on the held-out exam — but the failure is *located*, not a mechanism break.

## What happened (the numbers)

Gate 5 ran `mutation_score(oracle + accumulated[1..k])` against a held-out exam across five
cycles. The seeded partition was `n_train=20`, `n_exam=20`, `seed=42`. The held-out curve was
**flat at 0.80 the whole way** (`runs/results.json`, `gate5_m2_trajectory`):

| cycle | exam score | killed/total | surviving train | new CEs |
|---|---|---|---|---|
| 0 | 0.80 | 16/20 | 20 | 0 |
| 1 | 0.80 | 16/20 | 1 | 1 |
| 2 | 0.80 | 16/20 | 0 | 0 |
| 3 | 0.80 | 16/20 | 0 | 0 |
| 4 | 0.80 | 16/20 | 0 | 0 |

Verdict (`runs/REPORT.md` gate 5): **DOES NOT HOLD / flat (trustworthy)**, `rsi_holds: false`,
`plateau_at: 2`.

The crucial detail is the `surviving train` column. **On the training pool the loop closed
mechanically**: cycle 0 had 20 surviving train mutants; one survived the oracle; `discover`
found a counterexample, the accumulator banked it (`new_ces: 1`), and by cycle 2 there were
**0 surviving train mutants**. The CEGIS accumulation loop demonstrably works — find,
bank, kill.

## Root cause

A **generalization gap, not a mechanism failure**. The one banked counterexample that killed
the lone train survivor did **not discriminate any of the four surviving exam mutants**, so
the held-out score never moved off 0.80. With only **one bankable CE** arising from a
20-mutant train pool, there was nothing for transfer to ride on. The M2 run was deliberately
**SCOPED** to 20 train / 20 exam × 4 cycles for tractability (`runs/REPORT.md` Limitations),
which gave it **low power**: held-out transfer is effectively untested at scale, not shown
absent.

This is the textbook **no-new-info saturation** signature — once the accumulated set kills
every train survivor, further cycles add nothing (`new_ces: 0` from cycle 2 on), and the
loop reduces to the static oracle. A flat curve here is a *valid, reportable* outcome by the
M2 gate's own design (the design doc explicitly admits "a flat curve = RSI adds nothing,
loop reduces to the static oracle" as a real result).

## Resolution / workaround

Not a bug to fix — a scope question handed to later iterations. `runs/REPORT.md` logs the
iteration-2 plan: *"Test held-out RSI generalization at full scope — parallelize
`mutation_score` + memory cap so a full 520-mutant M2 is tractable; more train survivors →
more bankable CEs → a real test of transfer."* More train survivors means more banked CEs,
which is the only way to give transfer a fair chance.

The deeper diagnosis carried forward: the verifier here is **passive** — it banks whatever
the generator happens to surface — and v4 pivots to *active* counterexample search to attack
exactly this thinness. See [v3 Root Cause: The Verifier Is Passive](v3-root-cause-passive.md)
and the [Passive vs Active Search](../concepts/passive-vs-active-search.md) concept.

## Lessons

- **A closed loop on train is not RSI.** The mechanism (find → bank → kill) closing on the
  training pool is necessary but not sufficient; the claim lives on the **held-out** measure,
  and that stayed flat.
- **Low scope hides the question.** One bankable CE cannot test transfer. Power the experiment
  before reading a flat curve as a refutation.
- Report the flat plainly — it is the honest M2 result, pre-registered as a valid outcome.

!!! note "Low-N caveat"
    First-measurement, low-N result: MVP M2 was scoped to 20 train / 20 exam × 4 cycles,
    one task (`csvnorm`), one model (Haiku-4.5). Only **one** bankable CE arose, so held-out
    transfer is effectively untested at scale. Directional, not robust.

## Related

- [Concept: RSI on the Verifier](../concepts/rsi-on-the-verifier.md) · [Concept: Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Concept: Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Concept: RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md) · [Concept: Passive vs Active Search](../concepts/passive-vs-active-search.md)
- [Component: CEGIS Loop](../components/cegis-loop.md) · [Component: Active Discovery Search](../components/active-discovery-search.md) · [Component: Train/Exam Mutant Partition](../components/exam-partition.md) · [Component: Mutation-Fitness Check-Sets](../components/mutation-fitness-checksets.md)
- [Finding: MVP 'Verifier > Oracle' is the Static Rung](mvp-claim2-static-rung.md) — the sibling gate that *did* hold, but via the static property rung not accumulation.
- [Finding: v3 Claim-2 (RSI Real) Flat/Negative](v3-claim2-flat-null.md) — the v3 re-run at higher scope.
- [Decision: RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md)
