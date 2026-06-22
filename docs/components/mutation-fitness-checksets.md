---
title: "Mutation-Fitness Check-Sets (m2_check)"
tags: [mutation-engine, mutation-score, frozen-oracle, counterexample-accumulation, independence-ladder, component]
---

# Mutation-Fitness Check-Sets (m2_check)

**Role:** Build the three pluggable verifier configurations (`check_set` callables) whose mutation scores form the M2 held-out fitness curve — the bare oracle, the oracle plus accumulated counterexamples, and the oracle plus Hypothesis properties.
**Source:** `verifier/m2_check.py` (consumes `verifier/oracle.py`, `verifier/accumulator.py`, `verifier/properties.py`; scored by `verifier/mutation.py`)
**Status:** Implemented (MVP → v3; csvnorm default, `task_spec`-parameterized in v2)

## How it works in this stack

The [mutation engine](mutation-engine.md) measures a verifier's strength by how many injected defects a `check_set` kills. `m2_check.py` is the factory for those check-sets. A `check_set` is a callable `(src_dir) -> bool` following the engine's convention: **`True` = mutant SURVIVED** (every check passed), **`False` = mutant KILLED** (a check failed). By holding the mutants fixed and swapping the check-set, M2 isolates *what the verifier knows* — the bare frozen oracle vs. the oracle augmented by a growing CE bank. The difference between those two scores is the entire RSI signal: does accumulating counterexamples make the verifier strictly stronger?

This is the code embodiment of the [independence ladder](../concepts/independence-ladder.md): the oracle is rung 1 (the frozen acceptance suite), accumulated CEs are rung 5 (banked replay), and properties are a separate differential rung reported only as context.

## Key behavior / interfaces

All three builders take `task_spec=None`, which defaults to **csvnorm** byte-identically to the MVP behaviour, and an explicit `task_spec` parameterizes them per the [TaskSpec contract](task-spec-contract.md).

- **`oracle_only_check_set(ref_src, task_spec=None)`** — the baseline rung. Uses `verifier.oracle.passes` (it is forbidden to re-implement the suite as a subprocess). It performs an **existence check at build time**: if the frozen oracle artifact (`task_spec.frozen_json`, or the csvnorm resolver's `runs/frozen.json`) is missing, it raises `RuntimeError` *immediately* — so a missing oracle can never silently let every mutant "survive". This is the [frozen-oracle anchor](../concepts/frozen-oracle-anchor.md) enforced in code.
- **`accumulated_check_set(ref_src, task, k=None, task_spec=None)`** — the RSI rung. Checks `oracle.passes` first (fast kill), then replays each banked CE via `accumulator.ce_holds`. `ce_holds` returns `True` when the candidate **still diverges** from the reference on that CE (the CE still discriminates), so the mutant is **killed the moment any banked CE holds**. A surviving mutant must agree with the reference on *every* CE. `k=None` uses all banked CEs; `k` truncates to the first `k` (this is how the harness sweeps the bank size to draw the trajectory).
- **`oracle_plus_properties_check_set(ref_src, max_examples=200, task_spec=None)`** — the **context line only**. Checks the oracle, then runs `properties.find_counterexample` (Hypothesis differential vs. the reference). It is reported **separately** and is **never mixed into the headline accumulation metric** — it answers "how much could a property search add?", not "did accumulation help?".

### What calls it

`mutation_score(...)` from the [mutation engine](mutation-engine.md) is invoked once per check-set, against the same held-out **exam** mutants from [`exam.py`](exam-partition.md). The experiment harnesses (`experiment*.py`) call the `accumulated` builder with increasing `k` to produce the curve that [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md) reports.

## Gotchas

- **The `ce_holds` polarity is the easy place to invert.** A CE that "holds" means the candidate is **wrong** on it; that *kills* the mutant. Reading it backwards silently zeroes the RSI signal.
- **Properties must stay out of the headline.** Folding `oracle_plus_properties` into the main curve would conflate a one-shot property search with the accumulation effect under test — see [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md) and the [Defer SMT / Spec-Mining / LLM-Judge](../decisions/defer-formal-specmining-llmjudge.md) decision.
- A flat oracle-vs-accumulated gap is exactly the [MVP M2 flat / saturation](../findings/mvp-m2-flat-saturation.md) result — and the root cause traced to the verifier being [passive](../findings/v3-root-cause-passive.md), which motivated [v4's pivot to active search](../decisions/pivot-to-active-search-v4.md).

## Related
- Concepts: [Independence Ladder](../concepts/independence-ladder.md) · [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md)
- Components: [Mutation Engine](mutation-engine.md) · [Train/Exam Mutant Partition](exam-partition.md) · [Oracle Harness](oracle-harness.md) · [Counterexample Accumulator](counterexample-accumulator.md) · [Property / Differential Checks](property-differential.md) · [Reference Generator](reference-generator.md)
- Decisions: [Defer SMT / Spec-Mining / LLM-Judge](../decisions/defer-formal-specmining-llmjudge.md) · [TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md)
- Findings: [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md) · [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md)
