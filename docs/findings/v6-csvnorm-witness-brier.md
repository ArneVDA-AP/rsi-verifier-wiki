---
title: "csvnorm open-ended-D witness — Brier, not AUC"
tags: [csvnorm, calibrated-verdict, calibration, smc, timeout, subprocess, v6, result, finding]
---

# csvnorm Open-ended-D Witness — Budget-Response by Brier, AUC Inconclusive-by-Construction

**Component:** [Calibrated Verdict](../components/calibrated-verdict.md)
**Severity:** Result

---

## What happened

The v6 csvnorm open-ended-`D` run completed in **1 067 s with no hang** (`runs/v6/results_csvnorm.json`, `runs/v6/REPORT.md §4`). That completion is itself the headline: in v5, a loop-prone csvnorm mutant stalled the in-process differential indefinitely on Windows (no `signal.alarm`, no thread-interruptible CPU-bound loop); the run had to be killed and was never scored. The kill-on-timeout subprocess executor added in v6 (`verifier/verdict.py:_phi_stream_timeout`) makes the open-ended-`D` witness *runnable at all* — the fix is a primary deliverable, logically prior to whatever numbers it produces.

**Run parameters:** 81 candidates (reference + 80 mutants); `label_cap=2048 > score_cap=1024`; `timeout_s=5`.

### θ\* histogram (mutant population)

| bin | count |
|---|---|
| θ\*=0 (equivalent / correct) | 48 |
| rare (0, 0.01) | 1 |
| **window \[0.01, 0.30\] (rare-but-resolvable)** | **7** |
| high (> 0.30) | 25 |

`n_in_window = 7 < 10` → `informative = False` (per-task flag at `verifier/experiment_v5.py` line 295; the aggregate gate that emits the verdict is lines 322–327) → `smoothness = INCONCLUSIVE_BY_CONSTRUCTION`.

### Budget sweep (pooled, n=81)

| budget | AUC | AUC CI-lo | Brier |
|---|---|---|---|
| 8 | 0.9848 | 0.95 | 0.1914 |
| 16 | 1.0 | 1.0 | 0.1052 |
| 32 | 1.0 | 1.0 | 0.0414 |
| 64 | 1.0 | 1.0 | 0.0101 |
| 128 | 1.0 | 1.0 | 0.0055 |

- **AUC rise = 0.0152 < 0.02 → `auc_rises=false`** (ceiling artifact; see Root cause).
- **Brier fall = 0.1914 → 0.0055 (≈35×) → `brier_falls=true`** — the un-ceilinged budget-response witness: calibration sharpens monotonically where AUC cannot.

Efficiency (directed vs i.i.d.) was skipped for csvnorm because the directed probe (`discover()`) is in-process and not timeout-hardened; the directed edge was already established on EvalPlus (p=5e-8, v5).

---

## Root cause

Two compounding effects explain the pattern.

**1. Bimodal mutant population.** csvnorm's mutation population — like EvalPlus — splits into two well-separated clusters: nearly half the mutants are semantically equivalent (θ\*=0, killed by zero inputs) and most of the rest are obviously broken (θ\*>0.30, killed at budget 8). Only 7 mutants occupy the rare-but-resolvable window \[0.01, 0.30\] where a higher budget actually matters for discrimination. AUC measures rank ordering between correct and buggy candidates; when the θ\* gap is already wide at budget 8, the ranking is already saturated — AUC cannot rise further regardless of how well-calibrated the confidence becomes. This is a property of the *task's mutant distribution*, not of the verifier.

**2. AUC ceilings but Brier does not.** AUC is a rank-order metric: once every buggy candidate scores above every correct one, it is exactly 1.0 and no further improvement is measurable. Brier score is a *calibration* metric: it penalizes overconfidence, so a verdict of `conf_correct=0.55` on a θ\*=0.8 mutant is much worse than `conf_correct=0.01`, even though both rank-invert correctly. As budget grows, the SPRT collects more draws and the Clopper–Pearson bound tightens, shrinking `cp_upper` toward θ\* — Brier continues to improve long after AUC saturates. The 35× Brier fall (0.1914→0.0055) is therefore the *genuine* signal that the calibrated verdict extracts more information from a larger sample. This replicates v5's EvalPlus finding on a genuinely infinite-`D` task.

**3. Informativeness pre-gate.** Without the gate (`verifier/experiment_v5.py`, lines 322–331), the flat AUC curve would surface as a verdict of `NULL`, indistinguishable from a case where the budget-headroom thesis genuinely failed. The gate counts `n_in_window` across all tasks; if the total is below 10, it replaces the verdict with `INCONCLUSIVE_BY_CONSTRUCTION`, which carries a specific semantic: *the experimental design cannot produce a discriminating signal, so the result says nothing about the thesis either way*.

---

## Resolution / workaround

Three things are now in place, each addressing a distinct level of the problem.

**The hang is fixed.** `verifier/verdict.py:_phi_stream_timeout` runs each `phi(x)` evaluation in a killable worker subprocess. A per-input timeout (worker silent for `> timeout_s`) counts as `phi=1` — a candidate that hangs disagrees with a reference that returns. The READY handshake (`verifier/verdict.py`, lines 195–198 of the embedded worker script) separates worker startup (~13 s for csvnorm, dominated by Hypothesis harvest) from per-input compute, so startup is never charged against the per-input timeout. The soundness contract is preserved: the timeout changes only *how* each i.i.d. draw is computed, never *what* enters `(k, n)`.

**Brier is the operative witness.** The budget-headroom thesis — more samples yield a sharper, better-calibrated verdict — is confirmed for csvnorm via Brier (`brier_falls=true`). The AUC result (`auc_rises=false`) is a ceiling artifact and carries no evidential weight on the thesis.

**The informativeness gate makes the AUC result honestly reportable.** Rather than surfacing a misleading NULL, the gate emits `INCONCLUSIVE_BY_CONSTRUCTION` when `n_in_window < 10`. Downstream consumers (the smoothness verdict in `results_csvnorm.json`) can then distinguish a design-limited non-result from a true thesis failure.

A clean AUC-rise witness remains possible but requires constructing a task family with a dense rare-edge mutant band — one where many mutants fall in \[0.01, 0.30\] and are therefore distinguishable only at higher budgets. Neither EvalPlus nor csvnorm provides this; it is identified as a secondary v7 option in `runs/v6/REPORT.md §8`.

---

## Lessons

- **Runnability is a pre-condition, not a footnote.** The v5 open-ended-`D` run never produced numbers because the task hung. The kill-on-timeout fix is a load-bearing infrastructure change that gates everything else in this section. Record it as a primary deliverable, not just a precondition to the real result.

- **AUC and Brier measure different things; both are needed.** AUC tells you whether the verdict *ranks* correctly; Brier tells you whether it *quantifies* correctly. On a bimodal mutant population the ranking saturates quickly, but calibration keeps improving. A verifier evaluation that reports only AUC will miss the real signal on csvnorm-like tasks.

- **An honest `INCONCLUSIVE_BY_CONSTRUCTION` is more useful than a `NULL`.** A NULL is ambiguous: it could mean the thesis is wrong, the experiment was underpowered, or the design was unfit. `INCONCLUSIVE_BY_CONSTRUCTION` names the specific failure mode — bimodal population, below-threshold window count — and leaves the thesis unrefuted. The informativeness pre-gate is a small mechanism with a large epistemic payoff.

- **Startup cost and per-input cost must be separated.** In a subprocess executor, failing to issue a READY handshake causes startup time to be charged against the first input's timeout, producing spurious `phi=1` violations. For csvnorm the startup cost (~13 s) far exceeds `timeout_s=5`, so without the handshake the reference-vs-itself run would return `k=16` instead of `k=0`, breaking the soundness contract. The READY handshake is not an optimization — it is a correctness requirement.

---

## Related

- [Calibrated Verdict component](../components/calibrated-verdict.md)
- [v6: deepen calibrated verdict (decision)](../decisions/v6-deepen-calibrated-verdict.md)
- [v5: no-timeout open-ended-D hang (the precursor finding)](../findings/v5-no-timeout-open-ended-d.md)
- [v5: calibrated verdict breaks the flat-binary wall](../findings/v5-calibrated-verdict-breaks-wall.md)
- [Engineering gotchas](../findings/engineering-gotchas.md)
- [Calibrated confidence verdict (concept)](../concepts/calibrated-confidence-verdict.md)

---

## Sources

| source | content used |
|---|---|
| `runs/v6/REPORT.md §3` | Kill-on-timeout design: READY handshake, parent-harvests-once, pool cache; soundness argument |
| `runs/v6/REPORT.md §4` | All numbers: run time, θ\* histogram, budget sweep table, AUC/Brier verdicts, honest headline |
| `runs/v6/results_csvnorm.json` | Machine-readable verification of every number in §4: `theta_hist`, `auc_curve`, `smoothness` block, `verdicts` |
| `verifier/verdict.py` (`_phi_stream_timeout`) | Subprocess executor implementation: READY handshake, respawn-cap fill-to-n soundness guarantee, kill-on-timeout accounting |
| `verifier/experiment_v5.py` | Informativeness pre-gate logic (lines 212–331): `n_in_window`, threshold=10, `INCONCLUSIVE_BY_CONSTRUCTION` branch; `brier_falls` rule |
