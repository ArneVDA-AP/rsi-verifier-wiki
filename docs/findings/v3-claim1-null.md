---
title: "v3 Claim-1 (Depth>Breadth) Null"
tags: [v3, depth-vs-breadth, mini-sql, null-result, headroom, finding]
---

# v3 Claim-1 (Depth>Breadth) Null

**Component:** [CEGIS Loop (verify_refine)](../components/cegis-loop.md) · [Experiment Harnesses](../components/experiment-harnesses.md)
**Severity:** Result (pre-registered negative)

!!! note "Low-N caveat"
    v3 Claim-1 is **N=12 paired trials, one task (mini_sql), one model (Haiku-4.5)** — a
    first measurement, **directional, not robust**. Four of the 12 trials tie at the 1.0
    ceiling, so the effective comparison is even thinner.

## What happened

v3 re-ran the spec's central bet — *depth (verify-refine with counterexample
accumulation) beats breadth (best-of-K sampling) at equal call budget* — on **mini_sql**,
the SQL-subset evaluator whose oracle is stdlib `sqlite3`. The arms, scored on
**edge-pass-rate**, were:

- **ARM A — breadth:** best-of-K select, K=4.
- **ARM B — depth:** verify-refine with accumulation, M=4 rounds.

Equal budget (4 generator calls each), N=12 paired trials. The pre-registered decision
rule: a positive verdict requires mean Δ > 0 **and** a bootstrap CI lower-bound > 0
**and** Wilcoxon p < 0.05.

| metric | value |
|---|---|
| mean Δ (depth − breadth) | **+0.067** |
| holds_fraction | 0.50 (6 depth wins / 2 breadth wins / 4 ties) |
| Wilcoxon signed-rank | W=7.5, **p = 0.160** (n_nonzero = 8) |
| bootstrap 95% CI | **[−0.006, +0.139]** |

Per-trial Δ: `+.13, +.20, +.07, +.13, −.13, 0, 0, 0, 0, +.27, +.27, −.13`
(`runs/v3/results_claim1.json`).

**Verdict = NULL** — mean is positive, but the CI lower-bound dips below zero and
p ≥ 0.05. Reported plainly per the pre-registration.

## Root cause

Depth is **directionally** better (+0.067) but the effect is a **tendency, not a clean
conditional**. Two structural forces drag the average to non-significance:

1. **Best-of-K ceiling saturation.** Trials 7–9 tie at edge = 1.0 — best-of-4 already
   saturates the task, leaving depth no headroom to recover. mini_sql, like csvnorm
   before it, saturates best-of-K for a Haiku-class model
   ([the recurring task-saturation lesson](evalplus-mbpp-saturated.md)).
2. **Breadth wins at non-ceiling scores.** Breadth beat depth in 2 trials *with* headroom
   (T5: 0.93 vs 0.80; T12: 0.87 vs 0.73). So *"depth wins wherever there's headroom"*
   **over-states it** — headroom does not guarantee a depth win. The biggest depth wins
   (+0.27, trials 10–11) are real, but they do not generalize into a rule at N=12.

This aligns with the v2-sharpened premise (depth needs **residual headroom**) without
confirming it: on mini_sql the within-headroom signal is a **noisy tendency**, not a rule.

## Resolution / workaround

- **Framing corrected** under adversarial re-check: the original "depth wins wherever
  headroom exists" was an over-claim and was downgraded to a directional tendency
  (see [v3 Verdicts Hold Under Adversarial Re-Check](v3-verdicts-hold-adversarial.md)).
- The literal **iteration-count** question stays **open** — nearly every ARM-B round
  falsified at rung 3 (one round, trial 9 round 3, escalated to rung 5) with
  `tau_converged` reached at round 2 in the wins, but accumulation never bit on the
  ceiling-tie trials, so convergence-efficiency is not separable from the null here
  ([granularity → convergence efficiency, open](../concepts/granularity-convergence-efficiency-open.md)).
- v4's fix is to escape the saturation that keeps masking the effect: adopt a documented
  headroom benchmark ([EvalPlus over BIRD](../decisions/evalplus-over-bird.md)) and switch
  the verifier from passive to active search
  ([v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md)).

## Lessons

- A positive **mean** is not a positive **verdict** — pre-registered CI+p gates are what
  keep a +0.067 from being spun into "depth wins". Honest negatives count.
- **Task ceiling is the recurring confound.** Twice now (csvnorm, mini_sql) best-of-K
  saturation has put the depth bet outside its validity region. Calibrate in-band headroom
  *before* committing a task ([v4 Two-Part Calibration Gate](../decisions/v4-two-part-calibration-gate.md)).
- The instrument is sound: the mini_sql evaluator was validated **100% vs sqlite over
  60,051 cases**; the W=7.5 / p=0.160 and bootstrap CI reproduce byte-exact under
  re-check. The negative is about the *hypothesis on this task*, not a harness bug.

## Related

- [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) — the bet this finding tests.
- [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Granularity to Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md)
- [v3: Prove the Claims](../decisions/v3-prove-the-claims.md) — the decision to power-up and re-run.
- [v2 Convergence Degenerate (0/0)](v2-convergence-degenerate.md) · [MVP Depth Tested Outside Validity](mvp-depth-outside-validity.md) — the prior depth-bet measurements.
- [v3 Claim-2 (RSI Real) Flat/Negative](v3-claim2-flat-null.md) · [v3 Root Cause: The Verifier Is Passive](v3-root-cause-passive.md) — the companion v3 negative and the unifying diagnosis.
- [mini_sql Escalation](../decisions/mini-sql-escalation.md) — why mini_sql was the v3 task.

## Sources

- `runs/v3/results_claim1.json` — per-trial deltas, Wilcoxon, bootstrap CI, verdict.
- `runs/v3/REPORT.md` — Claim-1 section and the corrected framing.
