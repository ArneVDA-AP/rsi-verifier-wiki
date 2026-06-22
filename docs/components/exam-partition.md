---
title: "Train/Exam Mutant Partition"
tags: [mutation-engine, mutation-score, exam-partition, held-out, anti-gaming, component]
---

# Train/Exam Mutant Partition

**Role:** Split the full mutant set into two disjoint halves — a **train** split the verifier may learn from and a frozen **exam** split it is scored on — so the reported fitness is held-out and cannot be gamed by overfitting CEs to the very mutants being measured.
**Source:** `verifier/exam.py` (uses `verifier/mutation.py` for `generate_mutants` / `Mutation`)
**Status:** Implemented (M2 / Plan 3 "honesty guard #1")

## How it works in this stack

The RSI claim is "accumulating counterexamples makes the verifier kill *more* mutants." If you measure that on the same mutants the CEs were derived from, you measure memorization, not generalization. `exam.py` is the honesty guard that prevents this: it draws every mutant once, deterministically shuffles them by `seed`, and slices the list into two **disjoint** sets. Only the **train** split feeds the discovery / accumulation process; the **exam** split is the held-out yardstick that [`mutation_score`](mutation-engine.md) scores via its `mutants=` argument. This is what makes the [MVP M2 held-out trajectory](../findings/mvp-m2-flat-saturation.md) an honest curve rather than a training-accuracy artifact.

The partition is written **once**, before any accumulation, and is **immutable** thereafter — re-deriving it mid-run would let the exam set drift, so `save()` refuses to overwrite.

## Key behavior / interfaces

Public surface:

- **`build_partition(target_src, seed, exam_frac=0.5)`** → `dict{train: list[Mutation], exam: list[Mutation]}`. Calls `generate_mutants(target_src, seed=seed)`, then `random.Random(seed).shuffle(...)` and slices: `n_exam = max(1, int(len(shuffled) * exam_frac))`, `exam = shuffled[:n_exam]`, `train = shuffled[n_exam:]`. **`train ∩ exam = ∅` by construction** (shuffle, then a single slice). Returns empty splits if there are no mutants; does **not** persist (call `save` after).
- **`save(partition, path)`** → `None`. Serializes each `Mutation` as `{index, file, lineno, op, snippet}` to JSON. **Raises `FileExistsError` if the path already exists** — the partition is immutable once built; deleting it is an explicit, manual reset of the whole M2 run.
- **`load(path)`** → `dict{train, exam}`. Rebuilds `Mutation` objects from the saved dicts. Raises `FileNotFoundError` if absent.
- **`partition_exists(path=None)`** → `bool`. Defaults to `runs/_m2/partition.json`.

### Why `Mutation.index` is the load-bearing field

Each saved mutant carries its stable global **`index`** (the canonical ordinal from `generate_mutants`). On reload, `materialize_mutant` uses that `index` to reconstruct the *exact* mutation site, so a partition saved in one process scores identically in another. This is the same invariant the [mutation engine](mutation-engine.md) fixed in its seed-vs-index bug — if `index → site` ever drifted, the exam split would silently materialize different mutants than were partitioned. See [Engineering Gotchas](../findings/engineering-gotchas.md).

### What calls it

The M2 experiment harness (`experiment*.py`) builds + saves the partition once, then scores each [check-set from `m2_check.py`](mutation-fitness-checksets.md) against the **exam** list while only the **train** list informs the CE bank.

## Gotchas

- **Default `exam_frac=0.5`** halves an already small mutant pool. On a small target this leaves few exam mutants and is part of why M2 results carry a standing low-N caveat (see findings).
- **Immutability is enforced, not advised.** `save` raising `FileExistsError` is deliberate; a "convenience" overwrite would void the held-out guarantee.

## Related
- Concepts: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Coverage Anti-Gaming](../concepts/coverage-anti-gaming.md) · [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md)
- Components: [Mutation Engine](mutation-engine.md) · [Mutation-Fitness Check-Sets (m2_check)](mutation-fitness-checksets.md) · [Anti-Gaming Coverage Gate](anti-gaming-coverage.md) · [Counterexample Accumulator](counterexample-accumulator.md)
- Findings: [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md) · [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
