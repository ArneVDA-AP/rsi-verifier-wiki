---
title: "Experiment Harnesses (MVP–v4)"
tags: [experiment-harnesses, cegis-loop, mutation-score-fitness, machine-safety, component]
---

# Experiment Harnesses (MVP–v4)

**Role:** The per-milestone entrypoints that actually *run* the verifier — one canonical CLI extended four times (MVP self-test + M0/M1/M2, the v2 gradient A/B, the v3 powered-up claim trials + Gate-0 diagnostic, and the v4 directed-vs-passive active-search A/B) — and the home of the deterministic zero-LLM self-test that wires the whole stack.
**Source:** `verifier/experiment.py`, `verifier/experiment_v2.py`, `verifier/experiment_v3.py`, `verifier/experiment_v4.py`
**Status:** Implemented (MVP → v4); v4 result pending.

## How it works in this stack

Each milestone has its own runner, but they share one CLI shape and one safety discipline. The
MVP `experiment.py` carries `self_test()` — a **zero-LLM**, 10-check end-to-end wiring test that
exercises the complete stack deterministically (it is the harness's own regression gate). The
later runners drive real Haiku candidates through the [CEGIS Loop](cegis-loop.md) and the
[mutation-fitness](mutation-fitness-checksets.md) loop, each isolating one experimental variable.

```text
experiment.py     MVP self-test + M0/M1/M2 milestones
experiment_v2.py  the gradient_mode A/B (minimal vs coarse vs MVP)
experiment_v3.py  powered-up claim-1/claim-2 trials + the Gate-0 survivor diagnostic
experiment_v4.py  ARM-DIRECTED vs ARM-PASSIVE active-search A/B (EvalPlus)
```

## Key behavior / interfaces

- **`experiment.py`** — `self_test() -> {ok, checks:[…]}` (zero-LLM, 10 checks),
  `build_arg_parser()`, `main(argv)`. Defines the deliverable-path constants (`_RUNS_DIR`) — a
  known trap, see Gotchas.
- **`experiment_v2.py`** — runs the decisive `gradient_mode` A/B from paired snapshots; isolates
  [gradient granularity](../concepts/gradient-granularity.md). Produced
  [v2 convergence degenerate (0/0)](../findings/v2-convergence-degenerate.md).
- **`experiment_v3.py`** — powers up both falsifiable claims and adds the
  [Gate-0 survivor diagnostic](../findings/v3-survivor-diagnostic.md). Produced the two
  pre-registered nulls ([claim-1](../findings/v3-claim1-null.md),
  [claim-2](../findings/v3-claim2-flat-null.md)).
- **`experiment_v4.py`** — `run_v4_ab(...)`: ARM-DIRECTED vs ARM-PASSIVE at **equal total budget**
  (the gap-1 fix). Both arms draw candidates from the *same* Hypothesis-strategy pool (gap-3 fix),
  not LLM candidates; the directed arm's coverage-precompute "free look" is charged to its ledger
  so the comparison is fair. Train/exam split is by `Mutation.index` parity for determinism.

## Gotchas

- **Deliverable-path hygiene.** `_RUNS_DIR` constants must never overwrite the committed MVP
  deliverable (`runs/results.json`, `runs/REPORT.md`); `--self-test` writes to gitignored
  `runs/_self_test_report.{json,md}`. See [Engineering Gotchas](../findings/engineering-gotchas.md).
- **Background-run launching.** Don't nest `nohup <cmd> &` inside a backgrounded launch — it
  detaches the real process and the harness only sees the launcher exit; run the plain command
  under the background runner instead (gotcha #2).
- **Machine safety.** Any runner that triggers mutation/CEGIS must wrap work in
  `scoped_tempdir` ([Core Types + Machine Safety](core-types.md)) or it leaks `%TEMP%` dirs.
  The MVP self-test's mutation check `_c10` was the last unscoped path — it leaked 15
  `mutant_*` dirs per `--self-test` run until it was wrapped (fixed @`6a82a6e`); see
  [Engineering Gotchas #6](../findings/engineering-gotchas.md).

## Related

- Concepts: [CEGIS](../concepts/cegis.md) · [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md) · [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
- Components: [CEGIS Loop (verify_refine)](cegis-loop.md) · [Reference Generator (zero-LLM twin)](reference-generator.md) · [Active Discovery Search (discover)](active-discovery-search.md) · [v4 Calibration Gate](calibrate-v4.md) · [Core Types + Machine Safety](core-types.md)
- Decisions: [Clean-Room Staged Rebuild (M0-M2)](../decisions/clean-room-rebuild-staged.md) · [v3: Prove the Claims](../decisions/v3-prove-the-claims.md) · [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md) · [Re-architect the Input-Level Rung (v2)](../decisions/rearchitect-falsify-input-rung.md)
- Findings: [v2 Convergence Degenerate (0/0)](../findings/v2-convergence-degenerate.md) · [v3 Claim-1 (Depth>Breadth) Null](../findings/v3-claim1-null.md) · [v3 Verdicts Hold Under Adversarial Re-Check](../findings/v3-verdicts-hold-adversarial.md) · [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
