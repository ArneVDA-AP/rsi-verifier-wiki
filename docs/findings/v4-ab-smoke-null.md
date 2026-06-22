---
title: "v4 Directed-vs-Passive Smoke Null"
tags: [v4, active-search, ab-test, mutation-score, smoke, null-result, finding]
---

# v4 Directed-vs-Passive Smoke Null

**Component:** [Active Discovery Search](../components/active-discovery-search.md) · [Experiment Harnesses](../components/experiment-harnesses.md)
**Severity:** Result (smoke — wiring-validation, not a verdict on the hypothesis)

!!! warning "smoke only"
    This is a **2-problem smoke run**, not the decisive v4 experiment. `smoke: true` is set
    in the result file. It validates that the directed-vs-passive harness *runs end-to-end*
    on EvalPlus; it does **not** test whether active search beats passive. Active-beats-passive
    remains **unproven**.

!!! note "Low-N caveat"
    N=2 problems, `n_nonzero = 0`, one model (Haiku-4.5). The result file's own caveat:
    *"n_nonzero=0 < 10: Wilcoxon normal-approx may overstate significance; treat result
    with caution."* This is **not robust** — it is a smoke check.

## What happened

v4's central experiment is **ARM-DIRECTED vs ARM-PASSIVE**: does coverage-directed active
search lift **held-out (exam) mutation score** above passive accumulation, at **equal
budget**? The smoke run (`runs/v4/results_ab.json`, 2 EvalPlus MBPP problems, git 77048cb):

| problem | exam coverable | directed CEs / killed | passive CEs / killed | exam score (both) | Δ |
|---|---|---|---|---|---|
| evalplus_Mbpp_771 | 19 / 20 | 3 / **0** | 13 / **0** | 0.0 | 0.0 |
| evalplus_Mbpp_67 | 18 / 20 | 2 / **0** | 56 / **0** | 0.0 | 0.0 |

Aggregate: **mean Δ = 0.0**, `n_nonzero = 0`, Wilcoxon W=0 / p=1.0, bootstrap CI [0,0].
**Verdict = NULL.** Both arms killed **0 exam mutants** on both problems — the comparison
is degenerate because *neither* arm scored.

The budget is equalized (the "gap-1 fix"): both arms draw 164 evals total — the directed
arm spends `pool_size (64) coverage-precompute + 100 directed search`; the passive arm gets
`64 + 100 = 164` random differential evals.

## Root cause

This is a **smoke run** — its purpose is to prove the harness wires together (train/exam
partition, equivalent-mutant filtering, equal-budget accounting, both arms' search loops)
end-to-end on a real EvalPlus problem. The 0/0 exam scores are **not informative about the
hypothesis**: with only 2 problems and both arms at zero kills on the held-out exam, there
is no signal to separate directed from passive. The `n_nonzero = 0` aggregate is exactly
the degenerate case the result file flags. Note both problems have **clean exam coverable
sets** (19 and 18 of 20 mutants are coverable, only 1–2 equivalent), so the target set is
real — the smoke simply didn't run at the scale needed to land kills on held-out mutants.

## Resolution / workaround

The smoke confirms the v4 plumbing; the **real** directed-vs-passive run — more problems,
a budget tuned to actually land exam kills — is still pending. Until it runs, the v4
hypothesis (active search makes flat RSI rise) is **adopted but unproven**.

This page exists to keep that honest: a NULL smoke must never be read as either "active
search works" or "active search failed". It is a wiring check that passed.

## Lessons

- **Mark smoke runs as smoke.** The `smoke: true` flag and the explicit `n_nonzero=0`
  caveat are what stop a degenerate 0/0 from being mis-cited as a v4 verdict.
- **0/0 is neither pass nor fail** — it is no-signal. Per the project's build-and-verify
  discipline, an empty signal is re-probed at scale, not reported as a result.
- The equal-budget accounting (the gap-1 fix) is the load-bearing fairness property of the
  whole A/B; getting it right in the smoke is worth more than the (absent) effect size.

## Related

- [Active Discovery Search](../components/active-discovery-search.md) — the directed arm under test.
- [Passive vs Active Search](../concepts/passive-vs-active-search.md) — the distinction the A/B measures.
- [Train/Exam Mutant Partition](../components/exam-partition.md) — the held-out split being scored.
- [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md) · [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md) — the filter cleaning the exam denominator.
- [v3 Root Cause: The Verifier Is Passive](v3-root-cause-passive.md) · [v3 Gate-0 Survivor Diagnostic](v3-survivor-diagnostic.md) — the v3 findings this experiment is built to answer.
- [EvalPlus MBPP+ Saturated for Haiku](evalplus-mbpp-saturated.md) — the task this smoke ran on.
- [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md) · [v4 Calibration Gate](../components/calibrate-v4.md)
- [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)

## Sources

- `runs/v4/results_ab.json` — per-problem directed/passive CEs and exam kills, equal-budget note, `verdict: NULL`, `smoke: true`.
