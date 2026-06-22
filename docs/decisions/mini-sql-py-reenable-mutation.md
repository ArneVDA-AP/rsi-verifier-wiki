---
title: "mini_sql_py Re-enables Mutation"
tags: [mini-sql, v3, mutation-target, sqlite-anchor, validated-reference, decision]
---

# mini_sql_py Re-enables Mutation

**Status:** Implemented (v3)
**Date/version:** v3 design 2026-06-20 (`docs/superpowers/specs/2026-06-20-v3-prove-the-claims-design.md`); `verifier/tasks/mini_sql_py.py`.

## Context

[mini_sql](mini-sql-escalation.md) gave v3 a task with **measured Haiku headroom**,
but its trusted reference is Python's stdlib `sqlite3` — a C library that is **not
AST-mutatable**, so `mini_sql` set `mutatable=False`. That blocks **Claim 2 (RSI is
real)**, which is measured by [mutation score](../concepts/mutation-score-fitness.md):
the [AST mutation engine](custom-ast-mutation-engine.md) needs *Python source* to
seed single-point faults into. v3's whole purpose was to prove (or cleanly refute)
*both* spec claims in a valid region — and one of them was un-measurable on the only
headroom task available.

The way out: keep sqlite as the **ground-truth oracle anchor**, but build a
**pure-Python SQL evaluator** — which *is* mutatable — as the mutation target, and
make it trustworthy by cross-validating it to match sqlite exactly.

## Options

| Option | Why kept / rejected |
|---|---|
| Drop Claim 2 on mini_sql | Rejected — leaves the central RSI claim unproven on the only headroom task. |
| Mutate sqlite | Impossible — C library, no Python AST. |
| Replace the sqlite oracle with a Python one | Rejected — would lose the *independent* ground truth (a Python oracle and a Python candidate can be wrong the same way). |
| **Add a validated pure-Python reference as the mutation target; keep sqlite as the oracle** (chosen) | Restores mutatability *and* keeps the independent sqlite anchor; the Python evaluator is trusted only after a hard agreement gate vs sqlite. |

## Decision

Add the **`mini_sql_py` TaskSpec** (`verifier/tasks/mini_sql_py.py`): the *same* SQL
evaluation task as `mini_sql`, but with the **mutation target** pointed at a
pure-Python evaluator at `task/mini_sql_py_reference/src/` instead of sqlite.

It is deliberately a thin clone — it **imports** `GEN_PROMPT`, `call`,
`hypothesis_strategy`, and the acceptance paths from `verifier.tasks.mini_sql`, so
nothing is duplicated:

- `pkg = "minisql"` (shared — keeps the generator prompt and candidate naming
  unchanged);
- `reference_src` = the **pure-Python evaluator** (the mutation target);
- `acceptance_file` / `acceptance_dir` / `frozen_json` = **the same sqlite-anchored
  oracle** as `mini_sql` (so rung-1 correctness stays grounded in sqlite);
- `mutate_targets = ("minisql/evaluate.py", "minisql/sqlvalues.py")` — restricted to
  the semantics-bearing files so the score is not diluted by tokenizer/parser sites;
- `mutatable = True` — eligible for the RSI/mutation gate.

**The crux is trust.** A buggy Python reference would silently poison the mutation
metric (the "iso8601 failure mode"). The v3 design gates it behind
`validate_minisql_py.py`: drive `mini_sql.hypothesis_strategy` at ≥20k examples + the
51 frozen/held-out hand cases, asserting `mini_sql.call(py_mod, case) ==
mini_sql.call(sqlite_mod, case)` using the task's own equality. **Hard gate: 100%
agreement (modulo documented exclusions), two consecutive multi-seed zero-divergence
passes; fix the evaluator, never sqlite.** A sha-locked `manifest.json` (file shas +
sqlite/python versions + exclusions) is frozen and asserted before any RSI run trusts
the evaluator. This is [trusted-reference validation](../concepts/trusted-reference-validation.md)
applied to the mutation target.

## Consequences

- This is what made the v3 **Claim 2** measurable on a headroom task: the property
  rung diffs candidates against the validated evaluator (== sqlite), and the mutation
  score is computed over the evaluator's AST mutants — with sqlite still the oracle
  anchor, so the [independence ladder](../concepts/independence-ladder.md) stays
  grounded.
- It forced the **generalization of the mutation engine** (a v3 prerequisite): the
  csvnorm-hardcoded `find_module_files`/`_importable` were parameterized by
  `pkg`/`entrypoint`/`mutate_targets`, threaded in lockstep to preserve the
  `index→site` invariant, with csvnorm kept byte-identical. See
  [Custom AST Mutation Engine](custom-ast-mutation-engine.md).
- Despite the valid region, v3's RSI trajectory still came out **flat/negative** — the
  verifier behaved as a *passive* accumulator. See
  [v3 Claim-2 (RSI Real) Flat/Negative](../findings/v3-claim2-flat-null.md) and
  [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md). That
  null is what motivated the [v4 pivot to active search](pivot-to-active-search-v4.md).

## Sources

- `verifier/tasks/mini_sql_py.py` (the TaskSpec; shared imports from `mini_sql`;
  `mutate_targets`, `mutatable=True`).
- `docs/superpowers/specs/2026-06-20-v3-prove-the-claims-design.md` (the
  mutatable-evaluator decision, the validation hard gate, the mutation-engine
  generalization, the sqlite-stays-oracle invariant).

## Related

- Component: [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md)
- Component: [Mutation-Fitness Check-Sets (m2_check)](../components/mutation-fitness-checksets.md)
- Component: [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md)
- Component: [TaskSpec Contract + Registry](../components/task-spec-contract.md)
- Concept: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- Concept: [Trusted-Reference Validation](../concepts/trusted-reference-validation.md)
- Concept: [Independence Ladder](../concepts/independence-ladder.md)
- Decision: [mini_sql Escalation](mini-sql-escalation.md)
- Decision: [Custom AST Mutation Engine](custom-ast-mutation-engine.md)
- Decision: [TaskSpec Parameterization (v2)](taskspec-parameterization-v2.md)
- Decision: [v3: Prove the Claims](v3-prove-the-claims.md)
- Decision: [v4: Pivot to Active Search](pivot-to-active-search-v4.md)
- Finding: [v3 Claim-2 (RSI Real) Flat/Negative](../findings/v3-claim2-flat-null.md)
- Finding: [v3 Root Cause: The Verifier Is Passive](../findings/v3-root-cause-passive.md)
