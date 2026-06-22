---
title: "Task Ladder & Benchmarks"
tags: [tasks, benchmarks, taskspec, csvnorm, mini-sql, evalplus, mutation, component]
---

# Task Ladder & Benchmarks

**Role:** the concrete problems the verifier is run against — a ladder of registered `TaskSpec`s that escalated, version by version, from a hand-rolled CSV normaliser to a documented function-synthesis benchmark, each chosen to expose the next limit the previous task hid.
**Source:** `verifier/tasks/csvnorm.py`, `verifier/tasks/mini_sql.py`, `verifier/tasks/mini_sql_py.py`, `verifier/tasks/evalplus_task.py` (+ `task/PROBLEM.md`, `task/mini_sql_acceptance/held_out.py`, `task/evalplus/materialize.py`, `task/evalplus/pools.json`)
**Status:** Implemented (MVP / v2 / v3); v4 EvalPlus **In-flight (result pending)**

## How it works in this stack

Every task the verifier touches is one `TaskSpec` (see [Component: TaskSpec Contract + Registry](task-spec-contract.md)). A `TaskSpec` bundles, in one frozen record, everything the CEGIS loop needs to drive a single problem: the generator prompt, the trusted reference source, the frozen pytest oracle, the Hypothesis input strategy, the differential `call` adapter, and the mutation configuration. The verifier code is task-agnostic — swapping the task means registering a different `TaskSpec`, not editing the engine. This page catalogs the four tasks that exist and the empirical reason each one was added.

The through-line is **headroom hunting.** Each task was adopted to answer "is there a gap between the LLM candidate and ground truth that an active verifier could exploit?" — and each one (except the v4 benchmark, whose result is pending) answered by *saturating*: the generator solves it well enough that the held-out / mutation signal flattens. The ladder is the record of chasing a non-trivial gap up successively harder problems.

| Version | Task | `pkg` | Reference / oracle | Mutatable | Why it was added |
|---|---|---|---|---|---|
| MVP | `csvnorm` | `csvnorm` | hand-written Python reference; frozen `test_acceptance.py` | ✅ | First build target: a fully-owned, AST-mutatable spec to stand up the whole CEGIS + RSI loop. |
| v2 | `mini_sql` | `minisql` | **sqlite3** (stdlib C lib); `test_mini_sql.py` | ❌ | Escalate to a richer semantic surface (SQL/3VL/NULLs) where a stronger oracle could find gaps csvnorm couldn't. |
| v3 | `mini_sql_py` | `minisql` | sqlite **anchor** + pure-Python mutation target | ✅ | Re-enable the mutation/RSI gate that `mini_sql` had to defer — keep the sqlite oracle but mutate a Python twin. |
| v4 | `evalplus_*` (per problem) | `p<num>` | EvalPlus MBPP+ `canonical_solution`; generated frozen pytest | ✅ | Stop hand-rolling tasks that saturate — adopt a *documented* execution-grounded benchmark with a base→plus edge pool. |

## Key behavior / interfaces

### MVP — `csvnorm` (`verifier/tasks/csvnorm.py`)

The MVP task, re-expressed as one registered `TaskSpec` (`CSVNORM_TASK`). The spec is `task/PROBLEM.md`: a Python 3 library + CLI normalising CSV text against a column-type schema — eight required behaviors (header-keyed records, RFC-4180 quoting, BOM strip, line-ending normalisation, field trimming, schema coercion across `str/int/float/bool/date`, ragged-row `on_error` handling, empty-input). The differential input is the tuple `(text, schema, on_error)`; `call(module, input_tuple)` returns the comparable outcome shape `("ok", records, errors) | ("raise", line, reason) | ("error", repr)`, so candidate and reference agree iff their tuples are equal.

- **Hypothesis strategy** (`csvnorm_inputs`) is bespoke and adversarial: it draws schemas with a possible `ghost_col`, mixes `\n`/`\r\n`/`\r` line endings, injects a leading BOM, quotes fields per RFC-4180, and deliberately emits `short`/`long` ragged rows and type-edge cell values (`"  7 "`, `"inf"`, `"2020-13-01"`, `'with"quote'`). This is the strategy that was **moved out of** `properties.py` to make that module task-agnostic.
- `mutatable=True`, `mutate_targets=()` → the [Mutation Engine](mutation-engine.md) walks the whole `csvnorm` package.
- Paths mirror the original MVP constants (`task/csvnorm_reference/src`, `task/acceptance/`, `runs/frozen.json`), so `get_task("csvnorm")` reproduces MVP behavior exactly.

### v2 — `mini_sql` (`verifier/tasks/mini_sql.py`)

Evaluate a `SELECT` (a subset of SQL) over in-memory tables; the trusted oracle is **Python's stdlib `sqlite3`**. The input tuple is `(tables, sql)` where `tables = {name: {"columns": [...], "rows": [[...]]}}` with `int/str/None` cells. The Hypothesis strategy is category-driven — it samples one of `where`, `agg`, `groupby`, `having`, `join`, `orderby`, `limit` and synthesises a query biased toward NULLs and three-valued-logic edges (small repeated value domains so group/equality keys collide; `IS NULL` / `IS NOT NULL` comparisons; `AND`/`OR`/`NOT` nesting).

- `call(module, (tables, sql))` returns `("ok", canonical_rows) | ("error", repr)`. Canonicalisation is order-aware: when the SQL contains `ORDER BY` the result is an ordered list of `repr`s; otherwise it is an order-insensitive multiset (`sorted(map(repr, rows))`). The **same** `call` runs the candidate (`module.run_query`) and the sqlite reference, so equality means "candidate agrees with sqlite."
- **Crucially `mutatable=False`** (`mutate_targets=()`): the reference delegates to a C library, so it is **not AST-mutatable**, and the RSI/mutation gate defers for this task. This is the limitation v3 was built to remove.
- The generator prompt is loaded from a frozen `spec.txt`; the task carries a separate **held-out** case set (below).

### v3 — `mini_sql_py` (`verifier/tasks/mini_sql_py.py`)

The *same* SQL evaluation task as `mini_sql`, but the **mutation target is a pure-Python reference** at `task/mini_sql_py_reference/src/` (validated to match sqlite 100%, manifest at `runs/v3/minisql_py_validation/`). The trick: the oracle **anchor** stays sqlite-backed — `acceptance_file`, `acceptance_dir`, and `frozen_json` are all *imported directly* from `MINI_SQL_TASK`, so rung-1 correctness is still grounded in sqlite — while the mutatable Python twin makes the task eligible for the mutation/RSI gate (`mutatable=True`, `mutate_targets=("minisql/evaluate.py", "minisql/sqlvalues.py")`). Strategy, `call`, and prompt are imported from `mini_sql` — nothing is duplicated. This is the cleanest expression of the [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md): the thing you *trust* (sqlite) and the thing you *mutate* (the Python twin) can be different machines.

### v4 — `evalplus_task` (`verifier/tasks/evalplus_task.py`)

A **per-problem `TaskSpec` factory**, not a single task. `get_evalplus_task(task_id)` builds one `TaskSpec` for one MBPP+ problem (e.g. `Mbpp/404`):

- **reference** = the curated EvalPlus `canonical_solution`, materialized to `task/evalplus/<safe_id>/src/<pkg>/__init__.py` and used as the mutatable trusted reference (`mutate_targets=("<pkg>/__init__.py",)`, `mutatable=True`).
- **oracle** = a frozen acceptance pytest generated by `task/evalplus/materialize.py`, with expected outputs computed from the canonical at materialize time (atol-aware for float problems).
- **inputs** = sampled (`st.sampled_from`) from the problem's `base_input + plus_input` — the EvalPlus "plus" edge pool is what gives this benchmark its claimed headroom.
- **call** = `("ok", fn(*input)) | ("error", repr)` for the problem's `entry_point`.

`get_evalplus_task` raises `FileNotFoundError` unless the problem was materialized first (`python task/evalplus/materialize.py <task_id>`); the factory reads the frozen `frozen.json` for `pkg`/`entry_point` and pulls the prompt + input pool from the EvalPlus dataset.

#### Materialization & the benchmark pool

`task/evalplus/materialize.py` turns each MBPP+ problem into TaskSpec-compatible files (`src/<pkg>/__init__.py`, `test_evalplus_<sid>.py`, `conftest.py`, `frozen.json`). It maps EvalPlus `base_input` → the oracle's `happy` marker and `plus_input` → `edge` (the oracle runs `pytest -m happy` and `-m edge` separately, so the original `base`/`plus` markers would collect 0 tests). Each materialization **self-validates**: the canonical must pass 100% of its own frozen suite, and a deliberately-broken candidate (returns `None`) must fail ≥1 case — otherwise the problem is rejected as non-discriminating. The pool (`task/evalplus/pools.json`) is selected as MBPP+ problems with `30 ≤ len(plus_input) ≤ 400`, ranked by canonical AST-node count as a hardness proxy. The `selection_rule` picks the top 40 (`calib=first12 experiment=next28`), but only **33 of those 40 materialized** and the file was trimmed to what materialized (`Mbpp/630` excluded for an acceptance timeout). The materialized arrays in `pools.json` are therefore a disjoint **calibration** set (10) and **experiment** set (23) — 33 total. The calibration run below used those 10 calibration problems.

!!! warning "Adopted — result pending"
    EvalPlus is the v4 benchmark and is **in-flight**. It was pivoted to from BIRD-SQL (see [Decision: EvalPlus over BIRD](../decisions/evalplus-over-bird.md)) and is itself under review: calibration found MBPP+ **saturated** for Haiku-4.5, failing the in-band headroom gate for all but one problem — see [Finding: EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md) for the figures (mean best-of-K ≈ 0.97 over 10 calibration problems, one model, low-N — directional, not robust). The v4 active-search A/B that uses these tasks is a 2-problem smoke and **null** so far ([Finding: Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)). Do not treat EvalPlus headroom as established.

### Held-out cases (anti-overfit measurement surface)

`task/mini_sql_acceptance/held_out.py` defines `HELD_OUT_CASES` — the odd-position-within-category half (24 cases) of the 50 calibration cases in `runs/v2/calib/mini_sql/edge_tests.py`. They are **deliberately excluded** from the frozen oracle so the v2 differential can measure behavior the frozen suite never pinned; both halves cover every category (WHERE+3VL, aggregates, GROUP BY/HAVING, INNER JOIN, ORDER BY, LIMIT). The module is data/documentation only — expected results are computed from the trusted sqlite reference at use time. This is the held-out trajectory whose flatness is reported in the MVP/v2/v3 findings (the same measurement idea as the MVP held-out suite).

## Gotchas

- **`mini_sql` mutation is deferred, not broken.** `mutatable=False` is a property of a C-backed reference, not a bug — see the rationale in [Decision: mini_sql Escalation](../decisions/mini-sql-escalation.md) and the fix in [Decision: mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md).
- **EvalPlus differential can over-fire on float noise.** The differential `call` compares with `==`; for problems with `atol > 0` (float outputs) it may flag float-precision differences that the *oracle* rung (which honors `atol` via `math.isclose`) would accept. Prefer `atol == 0` problems in the pools.
- **Every hand-rolled task saturated.** csvnorm, mini_sql, and mini_sql_py all flattened the held-out / mutation signal once the generator was competent — the recurring "hand-rolled tasks saturate" problem that motivated adopting a documented benchmark ([Decision: Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md)).

## Related

- **Concepts:** [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Execution Grounding](../concepts/execution-grounding.md) · [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md) · [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Formally-Checkable Scope Boundary](../concepts/formally-checkable-scope-boundary.md)
- **Components:** [TaskSpec Contract + Registry](task-spec-contract.md) · [Reference Generator (zero-LLM twin)](reference-generator.md) · [Oracle Harness (frozen suite)](oracle-harness.md) · [Mutation Engine](mutation-engine.md) · [Property / Differential Checks](property-differential.md) · [Falsifier (multi-rung)](falsifier.md) · [v4 Calibration Gate](calibrate-v4.md)
- **Decisions:** [csvnorm as First Target](../decisions/csvnorm-first-target.md) · [mini_sql Escalation](../decisions/mini-sql-escalation.md) · [mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md) · [EvalPlus over BIRD (v4)](../decisions/evalplus-over-bird.md) · [Adopt a Documented Benchmark](../decisions/adopt-documented-benchmark.md) · [TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md)
- **Findings:** [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md) · [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md) · [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md) · [BIRD Gold-SQL Noise](../findings/bird-gold-sql-noise.md)
