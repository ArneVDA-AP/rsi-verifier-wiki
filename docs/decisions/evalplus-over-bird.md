---
title: "EvalPlus over BIRD (v4)"
tags: [v4, benchmark, evalplus, bird-sql, headroom, decision]
---

# EvalPlus over BIRD (v4)

!!! warning "Adopted — result pending"
    This is a v4 build decision. The benchmark was adopted and calibrated, but the
    headline v4 result (active vs passive search) is **not proven** — see
    [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md).

**Status:** Adopted (result pending)
**Date/version:** v4 · 2026-06-21 · branch `build/v4`

## Context

v4 needed to escape the recurring task-saturation trap (see
[Adopt a Documented Benchmark](adopt-documented-benchmark.md)). The v3 report and the
deep-research survey had both pointed at **BIRD-SQL** as the top pick: a frozen SQLite
execution oracle, thousands of curated hard queries, and documented ~0.30–0.58 execution
accuracy for accessible models — squarely in-band, and it reuses the project's SQL/sqlite
machinery (`runs/v3/REPORT.md`).

The v4 design doc opened with **BIRD adoption** as Component 1
(`docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md`). A dedicated readiness
research pass (`docs/superpowers/research/2026-06-21-bird-readiness.json`, 102 agents,
25 claims verified) returned a qualified **GO** for a bounded local BIRD subset — but
surfaced two facts that, read against *this verifier's shape*, flipped the decision.

## Options

| Option | Oracle shape | Why kept / rejected |
|---|---|---|
| **EvalPlus (MBPP+/HumanEval+)** (chosen) | function synthesis; candidate = a function, oracle = base+plus tests, reference = the canonical solution | **Exact fit** to the v1–v3 loop: a *mutatable* canonical reference, input-based counterexamples, drops straight into `oracle/falsify/mutation/cegis/search`. pip-installable, native Anthropic backend, no DB. |
| BIRD-SQL (bounded subset) | query synthesis against a fixed DB | **Rejected for v4.** Genuine execution oracle with real headroom, **but shape-mismatched**: no varying *input* to search, gold SQL carries 20–40% noise, nothing clean to mutate. Would need synthetic-DB-instance generation — a side-project. |
| BigCodeBench | function synthesis (harder) | **Held as the escalation target**, not the first pick — same shape as EvalPlus, deeper headroom. |

## Decision

**Adopt EvalPlus (MBPP+) as the v4 benchmark; supersede the planned BIRD adoption.** The
decisive reason is **architecture fit, not grounding or headroom** (BIRD scored well on
both). The v4 loop, proven across v1–v3, is *function-synthesis + input-search +
mutate-the-reference*. EvalPlus **is** that shape — candidate is the `entry_point`
function, oracle is the frozen base+plus test suite, the reference is the
`canonical_solution` which is **directly mutatable**, and counterexamples are function
arguments drawn from the `base_input`/`plus_input` edge pool. BIRD is *query synthesis
against a fixed database*: there is no input to search over, so the active-search thesis
has nothing to grip, and its gold SQL would silently poison the oracle.

The implementation lives in `verifier/tasks/evalplus_task.py`: `get_evalplus_task(task_id)`
builds one `TaskSpec` per MBPP+ problem, with `mutatable=True` and
`mutate_targets=("{pkg}/__init__.py",)` pointing at the materialized canonical solution.
MBPP+ was chosen over HumanEval+ for its **larger base→plus drop** (more edge-case
headroom against a strong Haiku-4.5).

The decision was made under delegated authority ("research thoroughly, then decide; no
confirmation needed"), with the **Phase-0 calibration gate as the final empirical check**
— see [v4 Two-Part Calibration Gate](v4-two-part-calibration-gate.md).

## Consequences

- The whole v4 active-search build reuses the existing machinery unchanged — no
  synthetic-DB side-project, no gold-SQL re-validation step.
- BIRD's documented **gold-SQL noise** (20.7% erroneous gold in Financial, ~40% in
  California Schools) is sidestepped entirely; that noise is recorded as a finding for
  the record (see [BIRD Gold-SQL Noise](../findings/bird-gold-sql-noise.md)).
- The risk shifted from *grounding* to *saturation*: a strong Haiku-4.5 may simply solve
  MBPP+ problems outright. The calibration gate confirmed exactly that — MBPP+ saturated
  (see [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md)). The
  pre-registered escape is **BigCodeBench-Hard**, the same function-synthesis shape — never
  back to BIRD.
- The differential `call` adapter compares outputs with `==`; for float-output problems
  (atol>0) it can over-fire, so the pools prefer atol==0 problems. The materialized pytest
  oracle still handles atol correctly (`verifier/tasks/evalplus_task.py` docstring).

## Sources

- `docs/superpowers/specs/2026-06-21-v4-active-cegis-design.md` — the BIRD→EvalPlus pivot
  note (Component 1 marked SUPERSEDED).
- `docs/superpowers/plans/2026-06-21-rsi-verifier-v4.md` — the Phase-0 benchmark-decision
  note (architecture-fit rationale).
- `docs/superpowers/research/2026-06-21-bird-readiness.json` — BIRD readiness GO verdict +
  gold-SQL-noise + EvalPlus-fallback claims.
- `verifier/tasks/evalplus_task.py` — the EvalPlus TaskSpec factory (implemented).

## Related

- Decision: [Adopt a Documented Benchmark](adopt-documented-benchmark.md)
- Decision: [v4 Two-Part Calibration Gate](v4-two-part-calibration-gate.md)
- Decision: [v4: Pivot to Active Search](pivot-to-active-search-v4.md)
- Component: [Tasks & Benchmarks](../components/tasks-and-benchmarks.md) · [TaskSpec Contract + Registry](../components/task-spec-contract.md) · [v4 Calibration Gate](../components/calibrate-v4.md)
- Concept: [Execution Grounding](../concepts/execution-grounding.md) · [Trusted-Reference Validation](../concepts/trusted-reference-validation.md)
- Finding: [EvalPlus MBPP+ Saturated for Haiku](../findings/evalplus-mbpp-saturated.md) · [BIRD Gold-SQL Noise](../findings/bird-gold-sql-noise.md) · [v4 Directed-vs-Passive Smoke Null](../findings/v4-ab-smoke-null.md)
