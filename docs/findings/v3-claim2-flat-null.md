---
title: "v3 Claim-2 (RSI Real) Flat/Negative"
tags: [v3, rsi, mutation-score, mini-sql, flat-trajectory, negative-result, finding]
---

# v3 Claim-2 (RSI Real) Flat/Negative

**Component:** [Counterexample Accumulator](../components/counterexample-accumulator.md) · [Mutation-Fitness Check-Sets](../components/mutation-fitness-checksets.md)
**Severity:** Result (pre-registered negative)

!!! note "Low-N caveat"
    v3 Claim-2 is **one task (mini_sql), one model (Haiku-4.5), 100 fixed mutants, 5
    accumulation cycles** — a first measurement, **directional, not robust.**

## What happened

Claim-2 asks the RSI question directly: does **passively accumulating counterexamples**
from a Haiku candidate stream strengthen the check-set's fitness above the bare oracle?
Fitness = **mutation score** on the validated pure-Python mini_sql evaluator (100 fixed
mutants; ground-truth oracle = `sqlite3`). The trajectory over 5 accumulation cycles:

| cycle | 0 (oracle) | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| mutation score | 0.81 | 0.81 | 0.81 | 0.81 | 0.81 | 0.81 |
| unique CEs (`n_ces`) | — | 4 | 7 | 7 | 7 | 8 |

`decision = False`, `monotone = true` (no drop), `plateau_at = 1`
(`runs/v3/results_claim2.json`). The 20 banked counterexamples **deduplicated to ~8
unique** and added **zero** marginal kills: killed stayed 81/100 at every cycle.

**Verdict = NEGATIVE (flat).** This is the same shape as the
[MVP M2-flat saturation](mvp-m2-flat-saturation.md) — a textbook *no-new-information*
plateau.

## Root cause

Passive accumulation does not strengthen the check-set here because the accumulated
counterexamples **do not target the surviving mutants**. The
[Gate-0 survivor diagnostic](v3-survivor-diagnostic.md) decomposed the 19 oracle survivors
and showed the flat curve is **two things at once**:

- **A genuine ceiling** — 11 of 19 survivors are
  [likely-equivalent mutants](../concepts/equivalent-mutant-problem.md) (no counterexample
  in 1,500 examples → semantically identical to the reference, unkillable by *any* input).
  Excluding them, the true oracle mutation score is **81 / 89 = 0.91**, not 0.81.
- **A missing mechanism** — 8 of the 19 survivors *are* killable (a differential input
  kills them), but **passive accumulation never targeted them**. The CEs that fall out of
  generator failures are not aimed at the survivor mutants' code sites.

So flat RSI is not "RSI is impossible here"; it is "the **denominator is dirty** and the
**search is passive**." Both are fixable.

## Resolution / workaround

v4 attacks both halves of the diagnosis:

1. **Clean the denominator** — filter equivalent mutants so the score is measured against
   the 0.91 reachable ceiling, not the 0.81 contaminated one
   ([The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md),
   [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md)).
2. **Replace passive with active** — direct the verifier to *hunt* the 8 coverable
   survivors instead of waiting for CEs to fall out
   ([Passive vs Active Search](../concepts/passive-vs-active-search.md),
   [Active Discovery Search](../components/active-discovery-search.md)).

The decisive v4 test is the held-out **ARM-DIRECTED vs ARM-PASSIVE** mutation-score lift.
As of this wiki build only a [smoke A/B has run (NULL)](v4-ab-smoke-null.md) — the rise is
**not yet demonstrated**.

## Lessons

- **Mechanism ≠ measured gain.** The accumulation loop mechanically *works* (it banks and
  replays real CEs against the Python reference — verified live, not a wiring bug; see
  [v3 Verdicts Hold](v3-verdicts-hold-adversarial.md)). It just produces **0 marginal
  kills** because the CEs are redundant and untargeted.
- **A flat trajectory can hide a contaminated denominator.** Reporting 0.81 without the
  equivalent-mutant split would have understated the real ceiling by 10 points and
  mislabeled an unkillable-mutant floor as "RSI failed".
- A cosmetic artifact: `results_claim2.json`'s `new_ces` field reports pre-dedup
  *attempts* (4/cycle), not unique additions (0 in cycles 3–4); the score uses the 8
  unique CEs and is unaffected ([engineering gotchas](engineering-gotchas.md)).

## Related

- [RSI on the Verifier](../concepts/rsi-on-the-verifier.md) · [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- [v3 Gate-0 Survivor Diagnostic](v3-survivor-diagnostic.md) — why the curve is flat (8 coverable + 11 equivalent).
- [v3 Root Cause: The Verifier Is Passive](v3-root-cause-passive.md) — the unifying diagnosis with Claim-1.
- [MVP M2 Held-Out Trajectory Flat](mvp-m2-flat-saturation.md) — the same flat shape at MVP scope.
- [RSI Soundness (Non-Vanishing Grounding)](../concepts/rsi-soundness-non-vanishing-grounding.md) — why the loop is sound even when flat.
- [RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md) · [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md)

## Sources

- `runs/v3/results_claim2.json` — per-cycle mutation score, `n_ces`, `decision`, `plateau_at`.
- `runs/v3/REPORT.md` — Claim-2 section and the unifying root-cause analysis.
