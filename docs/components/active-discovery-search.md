---
title: "Active Discovery Search (discover)"
tags: [active-search, coverage-directed, counterexample-search, rung-4, mutation, v4, component]
---

# Active Discovery Search (discover)

**Role:** Hunt the *hard region* — for every still-surviving train mutant, actively search for an input that makes the reference and the mutant diverge, instead of waiting for one to fall out of generation.
**Source:** `verifier/search.py` (`discover()`), backed by `verifier/_linecov.py`
**Status:** Implemented (v4) — adopted, A/B result pending

!!! warning "Adopted — result pending"
    This is the v4 active-search mechanism. Whether *active* discovery actually beats *passive*
    accumulation on held-out mutants is the open v4 question — see
    [Finding: v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md). It is **not** proven.

## How it works in this stack

The MVP/v2/v3 verifier was **passive**: it banked whatever counterexamples fell out of generator
failures, which systematically missed the *survivor* mutants (the ones the banked CEs never
exercised). `discover()` is the v4 answer to that root cause — a generator-independent, deterministic
searcher that directs its budget at exactly the mutants still alive, using *coverage* as the steering
signal (see [Concept: Passive vs Active Search](../concepts/passive-vs-active-search.md) and
[Concept: Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md)).

The core insight is **coverage-directed restriction**: an input can only distinguish a mutant from
the reference if it *executes the mutated line*. So for each surviving mutant at reference line
`mut.lineno`, `discover()` only probes pool inputs whose execution covers that line — computed once
up front via the [Line-Coverage Tracer](line-coverage-tracer.md). This prunes the search from "all
inputs × all mutants" down to "covering inputs × surviving mutants", which is what makes a directed
search affordable within a small eval budget. It serves **Rung 4** of the falsifier
([Concept: Independence Ladder](../concepts/independence-ladder.md)).

This is the operational core of [Decision: v4 Pivot to Active Search](../decisions/pivot-to-active-search-v4.md)
and of the directed arm in the [Experiment Harnesses](experiment-harnesses.md) A/B.

## Key behavior / interfaces

```python
discover(task_spec, train_mutants, accumulated_ces, budget, seed,
         *, max_ces_per_mutant=1, max_rounds=3,
         exam_indices=None, pool_cap=64) -> list[dict]
```

Algorithm (per the docstring and code):

1. **Build a deterministic input pool** from `task_spec.hypothesis_strategy()` (`_collect_pool`).
   If the strategy exposes `.elements` (e.g. `st.sampled_from`), it tuple-normalizes each element and
   slices to `pool_cap` (`[tuple(e) if isinstance(e,(list,tuple)) else (e,) for e in strat.elements][:pool_cap]`);
   otherwise it harvests up to `pool_cap` inputs via a bounded, `derandomize=True` `@given` loop. The
   harvest just appends each generated case (no dedup), so with `derandomize=True` the pool can contain
   repeats — it is *not* guaranteed distinct. The pool is then seed-shuffled for a stable order across
   calls with the same seed.
2. **Precompute coverage once** (`_precompute_coverage`) per unique target file: `coverage[i]` = the
   set of reference lines covered by `pool[i]`. This is **not** charged to the eval budget. Coverage
   is keyed by *pool position*, not by the input value, to avoid the unhashable-type problem when an
   input contains a dict (e.g. csvnorm's schema argument).
3. **Per-round boosting.** Each round, for each mutant not yet at its CE quota, restrict to covering
   pool indices not already tried; materialize the mutant
   ([Mutation Engine](mutation-engine.md)'s `materialize_mutant`), load it, and probe covering inputs
   one at a time. The **first divergence** (`ref_out != mut_out`) becomes a killing CE. Killed mutants
   drop out and the budget is reallocated to survivors (Amin-style boosting).
4. **Convergence stop.** A round ends when the budget is exhausted *or* a full round kills nothing.

Returns **only NEW CEs** — deduped against `accumulated_ces` via `_task_agnostic_ce_key` (a stable
JSON key on the serialized input). The CE shape is **task-agnostic**:

```python
{input, expected, actual, property_broken, rung, diagnosis}
```

with `rung = 4` and `property_broken` like `search:directed:line{lineno}:idx{index}`.

**Anti-leakage guard.** If `exam_indices` is passed and *any* train mutant's index appears in it,
`discover()` raises `RuntimeError` **before any evaluation** — the train/exam wall is enforced at the
search entry point, not just at scoring (see [Train/Exam Mutant Partition](exam-partition.md)).

**Cleanup safety.** Every materialized mutant's temp dir is removed in a `finally` block
(`shutil.rmtree(..., ignore_errors=True)`) — important given the v4 temp-dir-leak hardening
(see [Engineering Gotchas](../findings/engineering-gotchas.md)).

**Determinism & independence.** No LLM is ever called — `discover()` is a *different machine* from the
generator ([Concept: Different-Machine Leverage](../concepts/different-machine-leverage.md),
[Decision: The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md)). Given the same
seed it is fully deterministic.

**Back-compat note (from the docstring):** the old positional signature
`discover(ref_src_str, ...)` is **not** preserved — the first argument is now a `task_spec`
([TaskSpec Contract](task-spec-contract.md)); csvnorm tests were migrated to pass `get_task("csvnorm")`.

## Gotchas

- **Uncoverable = exhausted, not killed.** If no covering inputs remain for a mutant, it is marked at
  quota and skipped — it is *not* recorded as a kill. A mutant with no covering input in the pool can
  be either genuinely equivalent or merely under-covered by `pool_cap` inputs; `discover()` does not
  distinguish these (that is the [Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md),
  handled separately by the [Equivalent-Mutant Filter](mutation-engine.md)).
- **Coverage is measured on the REFERENCE only.** `mut.lineno` is a reference line; mutant line numbers
  shift under `ast.unparse`. See [Line-Coverage Tracer](line-coverage-tracer.md).
- **`pool_cap` bounds recall.** A divergence that only shows up on inputs outside the 64-input pool is
  invisible to the search — the pool is a sample, not the whole input space.
- Whether this directed search actually lifts held-out mutation score over passive accumulation is
  **unproven** — [Finding: v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md).

## Related

- **Concepts:** [Passive vs Active Search](../concepts/passive-vs-active-search.md) ·
  [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md) ·
  [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) ·
  [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md) ·
  [Counterexample Accumulation](../concepts/counterexample-accumulation.md) ·
  [Different-Machine Leverage](../concepts/different-machine-leverage.md) ·
  [Independence Ladder](../concepts/independence-ladder.md) ·
  [Counterexample Gradient Granularity](../concepts/gradient-granularity.md)
- **Components:** [Line-Coverage Tracer](line-coverage-tracer.md) ·
  [Mutation Engine + Equivalent-Mutant Filter](mutation-engine.md) ·
  [Train/Exam Mutant Partition](exam-partition.md) ·
  [Falsifier (multi-rung)](falsifier.md) ·
  [Counterexample Accumulator](counterexample-accumulator.md) ·
  [TaskSpec Contract + Registry](task-spec-contract.md) ·
  [Experiment Harnesses (MVP–v4)](experiment-harnesses.md)
- **Decisions:** [v4: Pivot to Active Search](../decisions/pivot-to-active-search-v4.md) ·
  [RSI Driven by Coverage (Mechanisms 1-3)](../decisions/rsi-driven-by-coverage.md) ·
  [The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md)
- **Findings:** [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md) ·
  [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md) ·
  [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md) ·
  [Cross-mutant CE-replay — NULL](../findings/v6-ce-replay-null.md) ·
  [Engineering Gotchas](../findings/engineering-gotchas.md)
