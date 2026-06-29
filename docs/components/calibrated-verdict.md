---
title: "Calibrated Verdict (confidence + verdict + gate)"
tags: [calibrated-verdict, confidence, smc, clopper-pearson, gate, v5, component]
---

# Calibrated Verdict (confidence + verdict + gate)

**Role:** Produce the v5 calibrated, non-binary verdict — a graded confidence that a candidate is correct under `D` — and validate that its bound is calibrated. Execution stays the sole per-input arbiter.
**Source:** `verifier/confidence.py`, `verifier/verdict.py`, `task/evalplus/validate_confidence.py`, `verifier/experiment_v5.py`
**Status:** Shipped (v5, merged to `master`); deepened (v6, `build/v6`).

!!! success "Shipped and audited"
    The mechanism is built, 65 unit/smoke tests pass, the calibration gate PASSes, and an
    independent fresh-context audit found no CRITICAL issues. See
    [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](../findings/v5-calibrated-verdict-breaks-wall.md).

## How it works in this stack

The MVP–v4 verifier emitted a binary signal — falsified or not. v5 adds a graded layer *on top of* the exact oracle (see [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md) and [Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md)): it draws i.i.d. inputs from the task distribution `D`, runs the exact differential `phi`, and turns `k` violations in `n` draws into a calibrated confidence via Statistical Model Checking. A pure-stdlib statistics core (no scipy/numpy) keeps it dependency-free and deterministic; the exact execution oracle remains the only thing that decides `phi(x)`, so this is a [Different Machine](../concepts/different-machine-leverage.md), not a learned judge.

It composes the v4 machinery: the directed variant reuses [Active Discovery Search](active-discovery-search.md) (`discover()`) and the [Line-Coverage Tracer](line-coverage-tracer.md) for its hard-region probe, the [Mutation Engine](mutation-engine.md) supplies mutants as buggy candidate programs, and the [Experiment Harnesses](experiment-harnesses.md) score verdict quality.

## Key behavior / interfaces

**`verifier/confidence.py`** — the statistics core:

```python
betainc(x, a, b)                 # regularized incomplete beta (Lentz continued fraction)
beta_ppf(q, a, b)                # inverse CDF (bisection)
conf_correct(k, n, eps, a0=.5, b0=.5)   # Bayesian P(theta < eps | data) — discrimination signal
credible_upper(k, n, delta, ...)         # Bayesian (1-delta) upper bound (under-covers at theta->1)
clopper_pearson_upper(k, n, delta)       # EXACT frequentist (1-delta) upper bound; =1.0 at k==n
class Sprt(p0, p1, alpha=.05, beta=.05)  # Wald SPRT; .update(viol); .decision
```

**`verifier/verdict.py`** — wiring to a [TaskSpec](task-spec-contract.md):

```python
iid_inputs(ts, n, seed)                  # n i.i.d. draws from D (full .elements pool, or harvested)
differential_viol(ref_mod, cand_mod, ts, x) -> int   # exact phi; a raising/unimportable candidate counts as a violation
exact_theta(ts, cand_src)                # ground-truth theta* over the full finite pool
calibrated_verdict(ts, cand_src, budget, seed, *, eps=.02, delta=.05, p0=.01, p1=.10, early_stop=True) -> Verdict
directed_then_calibrate(ts, cand_src, mutant, budget, seed, *, directed_frac=.5, ...) -> Verdict

@dataclass Verdict:  # k, n, conf_correct, credible_upper, cp_upper, posterior_mean,
                     # sprt_decision, n_directed, n_iid, status
```

**The i.i.d. wall.** `directed_then_calibrate` spends part of the budget on a coverage-directed probe (`discover`) whose only output is a boolean "found a counterexample?" that flips the *decision*; the calibrated rate `(k, n)` is taken entirely from `calibrated_verdict` on a **disjoint seed**. Directed observations never enter `(k, n)` — verified by `test_directed_then_calibrate_soundness_iid_only`.

**v6 additions (build/v6):**

- **Kill-on-timeout subprocess differential — `_phi_stream_timeout`.** Opt-in via `timeout_s` (default `None` = byte-identical in-process path). When enabled, each candidate evaluation runs in a killable child process; a per-input timeout or repeated crash counts as a violation: "timeout = violation". This fixes the v5 no-timeout hang on open-ended `D` (csvnorm). See [v5 No-Timeout Limit on Open-Ended D](../findings/v5-no-timeout-open-ended-d.md) and commit `0bef8e4`. Three load-bearing fixes discovered by measuring, not guessing — see the kill-on-timeout entry in [Engineering Gotchas](../findings/engineering-gotchas.md#7-kill-on-timeout-subprocess-differential-three-fixes-found-by-measuring-not-guessing).

- **Possibility / necessity pair.** The `Verdict` now carries a dual envelope derived from the Clopper–Pearson interval:
  - `necessity = 1 − cp_upper` — guaranteed correctness *floor* under `D` (frequentist lower bound on `1 − θ`).
  - `possibility = 1 − cp_lower` — optimistic *ceiling* (frequentist upper bound on `1 − θ`).
  - `residual_width = cp_upper − cp_lower` — the remaining epistemic gap; narrows with budget.

- **First-class `ABSTAIN` label.** `label ∈ {correct, buggy, abstain}`. If the budget is exhausted before the Wald SPRT crosses either boundary, the verdict is `ABSTAIN` — never collapsed silently into a decided `correct` or `buggy`. This preserves calibration and gives the CEGIS loop a signal to widen search rather than accept a false conviction.

**`task/evalplus/validate_confidence.py`** — the calibration **gate**: on EvalPlus the pool is finite, so `exact_theta` is exact; `coverage_report` checks that `clopper_pearson_upper` covers `theta*` at `>= (1-delta) - 0.05` across coverable-mutant × seed trials; `gate_pass` requires *calibrated AND `>=3` tasks AND `>=200` trials*; the result is frozen to `runs/v5/calib/confidence_manifest.json` (with code shas).

**`verifier/experiment_v5.py`** — `run_v5(...)`: mutants are candidate programs labeled by exact `theta*` (0 = correct, >0 = buggy); Metric 1 = AUC + Brier of `conf_correct` over a budget sweep; Metric 2 = `directed_then_calibrate` vs i.i.d. paired bug-detection efficiency (Wilcoxon + bootstrap).

## Gotchas

- **No per-call timeout (v5 only; resolved in v6).** The v5 differential ran candidate code **in-process** for speed — safe for the bounded, finite, non-looping EvalPlus pool, but a loop-prone mutant on open-ended `D` (csvnorm) could hang it. See [v5 No-Timeout Limit on Open-Ended D](../findings/v5-no-timeout-open-ended-d.md). v6 resolves this via `_phi_stream_timeout` (above); the three engineering fixes are documented in the kill-on-timeout entry in [Engineering Gotchas](../findings/engineering-gotchas.md).
- **Use `cp_upper`, not `credible_upper`, for guarantees.** The Bayesian credible bound under-covers near `theta = 1` (it cannot reach 1.0); the Clopper–Pearson bound is the guaranteed one. `credible_upper` and `conf_correct` are for discrimination only.
- **D-relative, not worst-case.** Every verdict is confidence under `D`, not an exhaustive proof ([Formally-Checkable Scope Boundary](../concepts/formally-checkable-scope-boundary.md)).
- **`exact_theta` is exact only for finite pools.** For composite/open-ended `D` it falls back to a large i.i.d. estimate.
- **A candidate that raises or fails to import is a violation.** `differential_viol` (via `_safe_call`) treats a candidate that errors or cannot be loaded as disagreeing with the reference (`theta* = 1.0`) instead of crashing the run — important for multi-file packages where a mutant can break a module-level import.

## Related

- Concepts: [Calibrated Confidence Verdict (SMC)](../concepts/calibrated-confidence-verdict.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Execution Grounding](../concepts/execution-grounding.md)
- Components: [Active Discovery Search](active-discovery-search.md) · [Line-Coverage Tracer](line-coverage-tracer.md) · [Mutation Engine + Equivalent-Mutant Filter](mutation-engine.md) · [Train/Exam Mutant Partition](exam-partition.md) · [Experiment Harnesses](experiment-harnesses.md) · [Property Differential](property-differential.md) · [Falsifier (multi-rung)](falsifier.md)
- Decisions: [v5: Calibrated Non-Binary Verdict (SMC)](../decisions/v5-calibrated-verdict.md) · [v6: Deepen Calibrated Verdict](../decisions/v6-deepen-calibrated-verdict.md)
- Findings: [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](../findings/v5-calibrated-verdict-breaks-wall.md) · [v5 No-Timeout Limit on Open-Ended D](../findings/v5-no-timeout-open-ended-d.md) · [v6 csvnorm Witness — Brier on Open-Ended D](../findings/v6-csvnorm-witness-brier.md) · [v6 CE-Replay A/B Null](../findings/v6-ce-replay-null.md)

## Sources

- `verifier/confidence.py`, `verifier/verdict.py`, `task/evalplus/validate_confidence.py`, `verifier/experiment_v5.py`
- `runs/v5/REPORT.md`, `runs/v5/calib/confidence_manifest.json`
