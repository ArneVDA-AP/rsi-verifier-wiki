---
title: "v5: Calibrated Non-Binary Verdict (SMC)"
tags: [v5, calibrated-verdict, smc, possibility, decision]
---

# v5: Calibrated Non-Binary Verdict (SMC)

!!! success "Shipped — the flat-aggregate wall is broken"
    v5 attacks the *measurement*, not the search. The calibrated verdict is built, the
    calibration gate PASSes, and on EvalPlus it is strongly discriminative where the binary
    mutation-score was flat. See [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](../findings/v5-calibrated-verdict-breaks-wall.md).

**Status:** Shipped
**Date/version:** v5 · 2026-06-23 · branch `build/v5` → merged to `master`

## Context

Four iterations produced a unified pattern: the per-instance mechanism always worked, but every *aggregate* signal was eaten by a different mechanism — v1/csvnorm generator saturation, [v2 degenerate convergence](../findings/v2-convergence-degenerate.md), [v3 passive-misses-survivors + equivalent mutants](../findings/v3-root-cause-passive.md), [v4 saturation + counterexample-mutant-specificity](../findings/v4-ab-smoke-null.md). The common cause: a **flat, binary** target (counterexample-found / [mutation-score](../concepts/mutation-score-fitness.md)) on a **saturating** generator has no headroom for the self-improvement loop to climb.

A 2026-06-23 research pass chose to attack the *measurement*: make the aggregate verdict graded and calibrated via Statistical Model Checking. A JEPA/learned-energy verdict was refuted as the arbiter but its graded-possibility *framing* was endorsed ([JEPA / World-Model: Framing Kept, Net Parked](jepa-world-model-parked.md)). This realizes the graded verdict already recommended in [Quantum: Keep Binary, Add Graded](quantum-keep-binary-add-graded.md).

## Options

| Option | What it changes | Why kept / rejected |
|---|---|---|
| **Calibrated SMC non-binary verdict** (chosen) | The *verdict* — graded confidence over `D` | Attacks the measurement (the actual root cause); has headroom even when binary pass-rate saturates; execution stays the arbiter; cheapest sound path to a smooth RSI target. |
| Reframe the v4 A/B to search-efficiency | The *metric*, same binary search | Well-trodden prior art (DART/KLEE/EvoSuite); modest, incremental. **Folded into v5's efficiency metric instead.** |
| Write up & pause | Nothing | Banks the findings but adds no new signal. |
| JEPA / learned-energy *verdict* | A learned arbiter | **Rejected** — gamed, uncalibrated, below the execution ceiling (see [JEPA / World-Model: Framing Kept, Net Parked](jepa-world-model-parked.md)). |

## Decision

Build a **calibrated, non-binary, execution-grounded verdict**: a Bayesian Beta-Binomial `conf_correct = P(theta < eps | data)` plus a **Clopper–Pearson guaranteed upper bound** on the violation rate plus a Wald SPRT, with the exact oracle as the **sole per-input arbiter**, and a `directed_then_calibrate` variant whose calibrated rate obeys the **i.i.d. wall**. See [Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md) and the [Calibrated Verdict component](../components/calibrated-verdict.md). The pre-registered questions: is the bound *calibrated*? is the graded verdict *discriminative + smooth* where binary was flat? does directed search lift bug-detection per budget?

## Consequences

- **Calibration gate PASS** — Clopper–Pearson coverage **0.9706** (nominal 0.95) across 4 tasks / 1260 trials; the Bayesian credible bound (0.723) under-covers at `theta -> 1` and is demoted to a discrimination-only signal.
- **Discrimination** — aggregate AUC of `conf_correct` (correct vs buggy candidates) **0.985 → 1.0** across budgets, Brier **0.071 → 0.019**, where the binary mutation-score had been flat/null.
- **Efficiency POSITIVE** — `directed_then_calibrate` vs i.i.d.: mean detection Δ **+0.148**, Wilcoxon **p = 5.1e-8**, bootstrap CI **[0.104, 0.195]**, concentrated on rare-edge bugs (Mbpp/771 +0.51).
- **Honest NULL** — the pre-registered *smoothness-rise* verdict is NULL (AUC rose only 0.0145), an AUC-ceiling artifact (already 0.985 at budget 8); the budget-response is carried by Brier and the hardest task. The clean un-ceilinged witness is deferred ([v5 No-Timeout Limit on Open-Ended D](../findings/v5-no-timeout-open-ended-d.md)).
- 65 tests green; an independent fresh-context audit found no CRITICAL issues. v5 = the first grounded instance of the possibility-grounding north-star.

## Sources

- `runs/v5/REPORT.md` — pre-registered rules + all results and the verdict-verification.
- `docs/superpowers/plans/2026-06-23-rsi-verifier-v5-calibrated-verdict.md` — the implementation plan.
- `runs/v5/calib/confidence_manifest.json` — the frozen calibration gate.

## Related

- Decisions: [v4: Pivot to Active Search](pivot-to-active-search-v4.md) · [v6 — Deepen the Calibrated Verdict](v6-deepen-calibrated-verdict.md) · [Quantum: Keep Binary, Add Graded](quantum-keep-binary-add-graded.md) · [JEPA / World-Model: Framing Kept, Net Parked](jepa-world-model-parked.md) · [Watchdog Layer Deferred to v5+](watchdog-layer-deferred.md) · [Two Falsifiable Success Criteria](two-falsifiable-success-criteria.md)
- Concepts: [Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md) · [RSI on the Verifier](../concepts/rsi-on-the-verifier.md)
- Components: [Calibrated Verdict (confidence + verdict + gate)](../components/calibrated-verdict.md)
- Findings: [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](../findings/v5-calibrated-verdict-breaks-wall.md) · [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)
