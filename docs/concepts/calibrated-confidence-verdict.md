---
title: "Calibrated Confidence Verdict (SMC)"
tags: [verdict, graded-confidence, smc, calibration, clopper-pearson, possibility, v5, concept]
---

# Calibrated Confidence Verdict (SMC)

**One line:** v5 makes the *aggregate* verdict graded and **calibrated** — "how possible is it that this candidate is correct under the input distribution `D`?" — computed by Statistical Model Checking over **execution outcomes**, with the exact oracle still the sole per-input arbiter and no learned score anywhere.

## Why this concept exists in this stack

[Binary vs Graded Verdict](verdict-binary-vs-graded.md) argued that the *atomic* "does `c` pass on input `x`?" verdict must stay binary, but the *aggregate* "does any counterexample exist across a huge/infinite input space?" deserves a **calibrated** expression — and that this is a classical calibration/abstention problem, not a quantum one. That page recorded it as a *recommended direction* ("no graded verdict exists in the code today"). **v5 built it.** This page describes the realized mechanism.

It also answers a second pull: the possibility-grounding north-star ("is this *possible* / how possible / is it *impossible*"). A calibrated confidence is exactly a graded possibility judgment — but here every number on that axis is computed from execution, never from a learned energy (see [JEPA / World-Model: Framing Kept, Net Parked](../decisions/jepa-world-model-parked.md)).

## How it applies here

The verifier can never exhaustively check an infinite input space, so "I searched and found nothing" is turned into a calibrated statement about `D` (the task's Hypothesis strategy). For a candidate, the verifier draws `n` i.i.d. inputs from `D`, runs the exact differential `phi(x) = (cand(x) != ref(x))` on each, and observes `k` violations. From `(k, n)` it emits — via the [Calibrated Verdict component](../components/calibrated-verdict.md):

- **`conf_correct = P(theta < eps | data)`** — a Bayesian Beta-Binomial posterior tail: the graded "how possible is it correct under `D`" signal (high for the reference, low for a buggy candidate). Used for *discrimination/ranking*.
- **`cp_upper`** — a **Clopper–Pearson exact frequentist** `(1-delta)` upper bound on the violation rate `theta` (`=1.0` when `k==n`). This is the **guaranteed** "at-most-this-buggy" possibility envelope, with coverage `>= 1-delta` for *all* `theta`. The Bayesian credible upper bound under-covers near `theta -> 1` (prior shrinkage), so it is **demoted to a discrimination-only signal**; the Clopper–Pearson bound is the one the [calibration gate](../findings/v5-calibrated-verdict-breaks-wall.md) validates.
- **A Wald SPRT** decision (`accept_correct` / `accept_buggy` / `continue`) for budget-efficient early-stop.

**The i.i.d. wall (soundness crux).** When a coverage-directed probe is layered on (`directed_then_calibrate`, reusing [Active Discovery Search](../components/active-discovery-search.md)), the Beta-Binomial rate `(k, n)` is built **only** from the i.i.d. tail (a disjoint seed). A directed counterexample flips the *decision* to `accept_buggy` but never enters `(k, n)` — so the calibrated rate stays an honest i.i.d. estimate.

This broke the project's recurring [flat-aggregate wall](../findings/v5-calibrated-verdict-breaks-wall.md): a continuous, calibrated metric has headroom even where the binary [mutation-score fitness](mutation-score-fitness.md) saturated flat.

!!! warning "Relative to `D`, not a worst-case proof"
    Every number is a statement about the input distribution `D` (the task's Hypothesis strategy / sampled pool), **not** an exhaustive correctness proof. A true worst-case *necessity* certificate — correct for all inputs, including out-of-`D`/adversarial — needs formal methods (SMT/Lean) and is the open frontier beyond v6. The exact execution oracle remains the sole per-input arbiter; SMC only quantifies *how much* of `D` has been checked.

## Key distinctions

- **`conf_correct` (Bayesian) vs `cp_upper` (Clopper–Pearson).** The former is the smooth signal for *discrimination* (AUC/ranking — calibration not required for ranking); the latter is the *guaranteed* bound for *claims*. Don't read a guarantee off `conf_correct`.
- **Graded aggregate ≠ graded atomic.** The per-input verdict stays an irreducibly binary execution fact ([Binary vs Graded Verdict](verdict-binary-vs-graded.md)); only the whole-space "no bug found" verdict is graded.
- **Calibrated-classical (SMC) vs learned-energy (JEPA).** This is a calibrated *classical* score over execution outcomes — emphatically not a soft learned opinion. The JEPA/world-model *framing* (graded possibility) is kept; a learned score as the arbiter is refuted ([JEPA / World-Model: Framing Kept, Net Parked](../decisions/jepa-world-model-parked.md), [The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md)).
- **vs the v4 directed search.** [Passive vs Active Search](passive-vs-active-search.md) made the *search* active; v5 makes the *verdict* graded. Directed search now feeds the decision layer while the i.i.d. tail feeds the calibrated rate.

## Related

- Concepts: [Binary vs Graded Verdict](verdict-binary-vs-graded.md) · [RSI on the Verifier](rsi-on-the-verifier.md) · [Different-Machine Leverage](different-machine-leverage.md) · [Mutation Score as Fitness](mutation-score-fitness.md) · [Passive vs Active Search](passive-vs-active-search.md) · [The Equivalent-Mutant Problem](equivalent-mutant-problem.md)
- Components: [Calibrated Verdict (confidence + verdict + gate)](../components/calibrated-verdict.md) · [Active Discovery Search](../components/active-discovery-search.md) · [Falsifier (multi-rung)](../components/falsifier.md)
- Decisions: [v5: Calibrated Non-Binary Verdict (SMC)](../decisions/v5-calibrated-verdict.md) · [Quantum: Keep Binary, Add Graded](../decisions/quantum-keep-binary-add-graded.md) · [JEPA / World-Model: Framing Kept, Net Parked](../decisions/jepa-world-model-parked.md)
- Findings: [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](../findings/v5-calibrated-verdict-breaks-wall.md) · [v5 No-Timeout Limit on Open-Ended D](../findings/v5-no-timeout-open-ended-d.md) · [csvnorm open-ended-D witness — Brier, not AUC](../findings/v6-csvnorm-witness-brier.md)

## Sources

- `verifier/confidence.py` — Beta-Binomial posterior, `conf_correct`, `credible_upper`, `clopper_pearson_upper`, `Sprt`.
- `verifier/verdict.py` — `iid_inputs`, `differential_viol`, `exact_theta`, `calibrated_verdict`, `directed_then_calibrate` (the i.i.d. wall).
- `runs/v5/REPORT.md` — the v5 results and pre-registered decision rules.
