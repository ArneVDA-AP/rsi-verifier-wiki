---
title: "mini_sql Escalation"
tags: [mini-sql, headroom, sqlite-oracle, three-valued-logic, mutatable, decision]
---

# mini_sql Escalation

**Status:** Implemented (v2/v3)
**Date/version:** v2 calibration → v3; `verifier/tasks/mini_sql.py`.

## Context

[csvnorm](csvnorm-first-target.md) proved **near-ceiling** for Haiku — Haiku's
best-of-K saturated, so the depth-vs-breadth premise was tested *outside its
validity region* (no residual headroom). The
[depth-vs-breadth bet is conditional](../concepts/depth-vs-breadth-conditional.md)
on headroom *remaining*, so the project needed a **harder** formally-checkable task
where Haiku's best-of-K lands in the in-band ~30–70% region, with a *trustworthy*
oracle and a rich edge-case surface.

The v2 research stream calibrated several candidates with authorable trusted
references (expression-evaluator, semver, ISO-8601 duration) and `mini_sql` — a SQL
`SELECT` subset evaluator. `mini_sql` had the property the others lacked at the
needed difficulty: **SQL's three-valued (NULL) logic is genuinely hard**, and its
ground truth can be a *real, independent machine* — Python's stdlib `sqlite3` — not
a hand-authored reference that could be wrong the same way the candidate is.

## Options

| Option | Why kept / rejected |
|---|---|
| Stay on csvnorm | Rejected — near-ceiling; can't make depth-vs-breadth or RSI visible. |
| expr_eval / semver / iso8601 | Calibration candidates; `mini_sql` chosen for measured Haiku headroom (best-of-K edge ~0.73–0.81) and a genuinely independent oracle. |
| **`mini_sql` with a sqlite oracle** (chosen) | Hard NULL/3VL semantics; sqlite3 is an independent trusted reference (no two-Claude-artifacts-wrong-the-same-way risk); broad edge surface (WHERE+3VL, aggregates, GROUP BY/HAVING, JOIN, ORDER BY, LIMIT). |

## Decision

Escalate to **`mini_sql`**: evaluate a single `SELECT` (a bounded subset of SQL —
WHERE with 3-valued logic, aggregates, GROUP BY/HAVING, INNER JOIN, ORDER BY
ASC/DESC, LIMIT) over in-memory tables. Registered as a `TaskSpec`
(`verifier/tasks/mini_sql.py`) under the v2
[parameterization](taskspec-parameterization-v2.md):

- **Trusted oracle = Python stdlib `sqlite3`** (`task/mini_sql_reference/src/minisql`).
  An independent C-backed implementation — the strongest possible
  [trusted-reference](../concepts/trusted-reference-validation.md): the candidate is
  diffed against *real SQL semantics*, not against another LLM-authored artifact.
- **Hypothesis strategy** (`minisql_inputs`) generates tables (int/str cells **biased
  toward NULLs** so 3VL and group keys collide) and a `SELECT` from the supported
  categories, biased toward the hard cases.
- **`call(module, (tables, sql))`** returns `("ok", canonical_rows)` / `("error",
  repr)`. The canonical form is **order-significant** (list of reprs) when the SQL has
  `ORDER BY`, else an order-insensitive sorted multiset — and `repr()` keeps cell
  types distinct (`1` vs `1.0`), matching sqlite. Two calls are equal iff the
  candidate agrees with sqlite on that `(tables, sql)`.

**The critical limitation that this decision builds in:** sqlite delegates to a C
library, so the reference is **NOT AST-mutatable**. The TaskSpec sets
`mutatable=False`, which **defers the RSI/mutation gate** for `mini_sql` — the
[custom AST mutation engine](custom-ast-mutation-engine.md) has no Python source to
mutate.

## Consequences

- `mini_sql` gave the project a task with **measured Haiku headroom**, so v3 could
  test the [two falsifiable claims](two-falsifiable-success-criteria.md) *inside* the
  validity region — the headroom condition csvnorm violated.
- But `mutatable=False` means `mini_sql` alone can prove **Claim 1 (depth>breadth)**
  and exercise the falsifier, yet **cannot** carry **Claim 2 (RSI is real)**, which
  is measured by mutation score. That gap is exactly what
  [mini_sql_py re-enables mutation](mini-sql-py-reenable-mutation.md) closes — a
  pure-Python evaluator, validated to match sqlite, as the mutation target while
  sqlite stays the oracle anchor.
- The ORDER-BY-aware canonical comparator is load-bearing: without it, order-sensitive
  and order-insensitive queries would both be compared the same way, producing
  spurious or masked divergences.

## Sources

- `verifier/tasks/mini_sql.py` (the TaskSpec, the NULL-biased strategy, the
  ORDER-BY-aware `call` comparator, `mutatable=False`).
- `docs/superpowers/research/2026-06-20-v2-design.md` (§1: the calibration candidates
  with authorable trusted references — expression-evaluator, semver-2.0.0,
  ISO-8601 duration — and the "measure headroom per-task, don't assume" verdict that
  motivated the escalation).
- `docs/superpowers/specs/2026-06-20-v3-prove-the-claims-design.md` (mini_sql as the
  measured-headroom task; the mutatability gap).

## Related

- Component: [Task Ladder & Benchmarks](../components/tasks-and-benchmarks.md)
- Component: [TaskSpec Contract + Registry](../components/task-spec-contract.md)
- Component: [Oracle Harness (frozen suite)](../components/oracle-harness.md)
- Concept: [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md)
- Concept: [Trusted-Reference Validation](../concepts/trusted-reference-validation.md)
- Concept: [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md)
- Decision: [csvnorm as First Target](csvnorm-first-target.md)
- Decision: [TaskSpec Parameterization (v2)](taskspec-parameterization-v2.md)
- Decision: [mini_sql_py Re-enables Mutation](mini-sql-py-reenable-mutation.md)
- Decision: [Custom AST Mutation Engine](custom-ast-mutation-engine.md)
