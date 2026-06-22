---
title: "v4 Calibration Gate"
tags: [calibrate-v4, tasks-and-benchmarks, headroom, evalplus, component]
---

# v4 Calibration Gate

**Role:** Screen a candidate benchmark for *in-band* Haiku-4.5 headroom **before** it is admitted as a v4 task — a two-part gate (headroom + variance) that returns PROCEED / ESCALATE / FLOOR / DEGENERATE so the experiment never runs on a saturated or floored task.
**Source:** `verifier/calibrate_v4.py` (`calibrate_v4`, `--smoke` / `--full` CLI)
**Status:** Implemented (v4).

## How it works in this stack

The recurring failure mode of the project is hand-rolled tasks that *saturate* — the model solves
them near-perfectly, so there is no headroom for RSI to show up
([Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md)). The calibration gate
makes that failure mode *measurable up front*: it runs Haiku-4.5 best-of-K against a benchmark's
calibration pool, scored only by the frozen oracle (generate + oracle, **no mutation**), and
decides whether the benchmark is worth building a full experiment on.

It is the keystone of the [EvalPlus over BIRD](../decisions/evalplus-over-bird.md) escalation: it
is exactly the harness that found EvalPlus MBPP+ to be saturated for Haiku and produced the
[escalate decision](../findings/evalplus-mbpp-saturated.md).

## Key behavior / interfaces

```text
python -m verifier.calibrate_v4 --smoke           # K=4, 3 problems
python -m verifier.calibrate_v4 --full [--K 8]    # K=8, all calibration problems
python -m verifier.calibrate_v4 --full --resume   # skip already-completed problems
```

The two-part gate ([v4 Two-Part Calibration Gate](../decisions/v4-two-part-calibration-gate.md)):

| Gate | Test | Why |
|------|------|-----|
| **A — headroom** | `mean_best_of_k ∈ [0.30, 0.70]` | not so easy it saturates, not so hard it floors |
| **B — variance** | mean per-problem pass-rate variance `> 0.01` | not all-identical ceiling ties (a degenerate way to land in-band) |

Decision matrix: **PROCEED** iff A ∧ B; **ESCALATE** if `mean_best_of_k > 0.70` (saturated → try a
harder slice / BigCodeBench); **FLOOR** if `< 0.30` (too hard for Haiku-4.5); **DEGENERATE** if A
passes but B fails.

- **Incremental writes.** Each problem result is written to
  `runs/v4/calib/evalplus_calibration.json` as it completes; an interrupted run resumes with
  `--resume`.
- **Concurrency.** The K candidates per problem are generated concurrently
  (`ThreadPoolExecutor`); problems run sequentially to keep incremental writes clean.
- **Machine safety.** Calibration is generate+oracle only — no mutation — so it needs no
  `scoped_tempdir`; candidate workspaces live under `runs/candidates/`.

## Gotchas

- A benchmark passing Gate A by *all problems tying at the ceiling* is exactly what Gate B exists
  to catch — see [v4 Two-Part Calibration Gate](../decisions/v4-two-part-calibration-gate.md).
- The first real run hit ESCALATE, not PROCEED: EvalPlus MBPP+ came back saturated
  ([finding](../findings/evalplus-mbpp-saturated.md)).

## Related

- Concepts: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
- Components: [Task Ladder & Benchmarks](tasks-and-benchmarks.md) · [TaskSpec Contract + Registry](task-spec-contract.md) · [Experiment Harnesses (MVP–v4)](experiment-harnesses.md) · [Reference Generator (zero-LLM twin)](reference-generator.md)
- Decisions: [v4 Two-Part Calibration Gate](../decisions/v4-two-part-calibration-gate.md) · [EvalPlus over BIRD (v4)](../decisions/evalplus-over-bird.md) · [Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md)
- Findings: [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md) · [BIRD Gold-SQL Noise](../findings/bird-gold-sql-noise.md)
