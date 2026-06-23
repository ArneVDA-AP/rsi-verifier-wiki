---
title: "v5 Calibrated Verdict Breaks the Flat-Aggregate Wall"
tags: [v5, calibrated-verdict, auc, calibration, clopper-pearson, result, finding]
---

# v5 Calibrated Verdict Breaks the Flat-Aggregate Wall

**Component:** [Calibrated Verdict](../components/calibrated-verdict.md) · [Experiment Harnesses](../components/experiment-harnesses.md)
**Severity:** Result (positive — the headline v5 result)

!!! success "The 4-iteration flat-aggregate wall is broken"
    A calibrated, continuous, execution-grounded verdict is strongly discriminative where the
    binary mutation-score had been flat/null — with a passing frequentist calibration gate and a
    statistically robust directed-search advantage. One honest NULL is reported (smoothness-rise,
    a ceiling artifact).

## What happened

v5 replaced the flat binary aggregate signal with a calibrated graded one ([Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md)). Mutants act as candidate programs labeled by exact `theta*` (0 = correct, >0 = buggy).

**Calibration gate — PASS.** The Clopper–Pearson exact upper bound covers `theta*` at the nominal rate across coverable-mutant × seed trials:

| metric | value |
|---|---|
| Clopper–Pearson coverage (overall) | **0.9706** (nominal 0.95) |
| by `theta*` bin | lo(<0.05) **1.0** · mid(0.05–0.30) **0.98** · hi(≥0.30) **0.955** |
| Bayesian credible-upper coverage (secondary) | 0.723 — under-covers at `theta→1`, **demoted** to discrimination-only |
| cohort | 4 tasks (Mbpp/771, 67, 404, 126), 1260 trials |

**Discrimination — strongly positive.** Aggregate AUC of `conf_correct` separating correct from buggy candidates, swept over i.i.d. budget:

| budget | AUC | AUC CI-lo | Brier |
|---|---|---|---|
| 8 | 0.9855 | 0.973 | 0.0709 |
| 16 | 0.9879 | 0.9762 | 0.0483 |
| 32 | 0.9976 | 0.9926 | 0.0334 |
| 64 | 1.0 | 1.0 | 0.0185 |
| 128 | 1.0 | 1.0 | 0.0194 |

**Efficiency — POSITIVE.** `directed_then_calibrate` vs pure i.i.d. (paired, equal budget): mean detection Δ **+0.148**, Wilcoxon **p = 5.1e-8**, bootstrap CI **[0.104, 0.195]** (excludes 0), n = 207 — concentrated on rare-edge bugs (Mbpp/771 **+0.51**; easy-bug tasks 67/126/239/245 ≈ 0, because i.i.d. already catches them).

## Root cause

The recurring [flat-aggregate wall](mvp-m2-flat-saturation.md) ([v3](v3-claim2-flat-null.md), [v4](v4-ab-smoke-null.md)) was a **flat binary metric on a saturating generator** — the self-improvement loop had nothing to climb. A calibrated **continuous** metric (`conf_correct`, Brier) has headroom even when binary pass-rate saturates, and the directed-search edge from [Active Discovery Search](../components/active-discovery-search.md) becomes a statistically-robust *aggregate* in the calibrated frame.

!!! note "Honest NULL: the pre-registered smoothness-rise verdict"
    The pre-registered "smoothness" rule (AUC rises >0.02 across budgets) came out **NULL** — AUC rose only **0.0145**. This is an **AUC ceiling artifact**: the verdict is already so discriminative that AUC is 0.985 at budget 8, leaving almost no room to rise. The budget-response is real but better witnessed by **Brier** (a 3.7× drop, 0.071 → 0.019, un-ceilinged) and by the hardest task **Mbpp/771 (AUC 0.956 → 1.0)**. The clean un-ceilinged witness (open-ended `D`) is deferred — see [v5 No-Timeout Limit on Open-Ended D](v5-no-timeout-open-ended-d.md).

## Resolution / workaround

v5 shipped and merged to `master`. The literal smoothness-rise test moves to the open-ended-`D` witness once the timeout-subprocess hardening lands in v6.

## Lessons

- **Pre-register and report NULLs honestly.** A ceiling NULL is not a failure; hiding it would be the failure.
- **A guaranteed bound beats an optimistic one.** The first gate run *failed* on the Bayesian credible bound (under-covers at `theta→1`); switching to the Clopper–Pearson exact frequentist bound earned the PASS.
- **Independent verification.** A fresh-context audit (separate agent) found spec PASS, the i.i.d. wall VERIFIED, the gate EARNED, every reported number matching the evidence, and no CRITICAL issues.

## Related

- Components: [Calibrated Verdict](../components/calibrated-verdict.md) · [v4 Calibration Gate](../components/calibrate-v4.md) · [Experiment Harnesses](../components/experiment-harnesses.md)
- Concepts: [Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md) · [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [RSI on the Verifier](../concepts/rsi-on-the-verifier.md)
- Decisions: [v5: Calibrated Non-Binary Verdict (SMC)](../decisions/v5-calibrated-verdict.md) · [JEPA / World-Model: Framing Kept, Net Parked](../decisions/jepa-world-model-parked.md)
- Findings: [v5 No-Timeout Limit on Open-Ended D](v5-no-timeout-open-ended-d.md) · [MVP M2 Held-Out Trajectory Flat](mvp-m2-flat-saturation.md) · [v3 Claim-2 Flat/Negative](v3-claim2-flat-null.md) · [v4 Directed-vs-Passive Smoke Null](v4-ab-smoke-null.md) · [EvalPlus MBPP+ Saturated for Haiku](evalplus-mbpp-saturated.md)

## Sources

- `runs/v5/REPORT.md`, `runs/v5/results.json`, `runs/v5/calib/confidence_manifest.json`
