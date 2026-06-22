---
title: "TaskSpec Contract + Registry"
tags: [task-spec-contract, tasks-and-benchmarks, execution-grounding, frozen-oracle-anchor, component]
---

# TaskSpec Contract + Registry

**Role:** The frozen, per-task contract that lets one set of machinery (oracle / properties / mutation / coverage / generator) drive *any* formally-checkable task — it captures the trusted reference, the frozen oracle, the candidate surface, the differential invocation adapter, the Hypothesis strategy, the generator prompt, and the mutation targets, behind a single registry.
**Source:** `verifier/task_spec.py` (`TaskSpec`, `register`, `get_task`); task modules under `verifier/tasks/`
**Status:** Implemented (v2), extended through v3/v4.

## How it works in this stack

The MVP hard-coded csvnorm into every module. v2 lifted every task-specific fact into a **frozen
dataclass** `TaskSpec`, so the same [Falsifier](falsifier.md), [Accumulator](counterexample-accumulator.md),
[Mutation Engine](mutation-engine.md), and [CEGIS Loop](cegis-loop.md) run unchanged across the
whole [task ladder](tasks-and-benchmarks.md)
([TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md)). The CEGIS/falsify/
accumulator layers additionally carry a separate `store_key` string (spec §9.2) so the CE bank can
be namespaced per trial — distinct from the `TaskSpec` itself.

The contract is what makes the verifier [execution-grounded](../concepts/execution-grounding.md)
per task: the `call` adapter defines exactly how a candidate is invoked and how its outcome is
compared to the trusted reference, and the `frozen_json` sha-locks the
[oracle anchor](../concepts/frozen-oracle-anchor.md) so it cannot drift.

## Key behavior / interfaces

```text
@dataclass(frozen=True) TaskSpec:
    name, pkg, reference_src, acceptance_file, acceptance_dir, frozen_json,
    entrypoints, hypothesis_strategy, call, gen_prompt,
    mutate_targets=(), mutatable=True

register(spec) / get_task(name)   # registry; get_task lazily imports the built-in task module
```

- **`call(module, input_tuple) -> comparable outcome`** — the per-task invocation+outcome adapter:
  `("ok", value) | ("raise", error_type_name) | ("error", repr)`. The same `call` applied to the
  candidate and to the trusted reference must be equal **iff** they agree on that input. This is
  what the [property/differential rung](property-differential.md) compares.
- **`pkg` invariant (§9.7).** `pkg` is simultaneously the importable top-level name a candidate
  exposes, the reference subdir under `reference_src`, and the package name `gen_prompt` instructs
  — they must all match.
- **`mutate_targets`** — reference-relative file paths in deterministic order (preserves the M2
  index→site invariant); empty `()` means walk the whole `pkg`.
- **`mutatable=False`** when the trusted reference is a non-Python library (e.g. mini_sql →
  sqlite3), which **defers the mutation-driven RSI loop** for that task
  ([mini_sql Escalation](../decisions/mini-sql-escalation.md),
  [mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md)).
- **Oracle mechanism** — the rung-1 oracle runs the frozen pytest at `acceptance_file` with rootdir
  `acceptance_dir`. For library-grounded tasks the acceptance suite is an auto-generated pytest of
  frozen differential cases against the trusted reference; `frozen_json` sha-locks
  `acceptance_file` + `conftest`.

## Gotchas

- A `TaskSpec` is `frozen=True` on purpose — the contract must not mutate mid-run.
- `mutatable=False` silently skips the fitness curve for that task; the RSI signal only exists where
  there is a Python reference to mutate.

## Related

- Concepts: [Execution Grounding](../concepts/execution-grounding.md) · [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [Formally-Checkable Scope Boundary](../concepts/formally-checkable-scope-boundary.md)
- Components: [Task Ladder & Benchmarks](tasks-and-benchmarks.md) · [Falsifier (multi-rung)](falsifier.md) · [CEGIS Loop (verify_refine)](cegis-loop.md) · [Oracle Harness (frozen suite)](oracle-harness.md) · [Property / Differential Checks](property-differential.md) · [Reference Generator (zero-LLM twin)](reference-generator.md) · [v4 Calibration Gate](calibrate-v4.md)
- Decisions: [TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md) · [csvnorm as First Target](../decisions/csvnorm-first-target.md) · [mini_sql Escalation](../decisions/mini-sql-escalation.md) · [mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md) · [EvalPlus over BIRD (v4)](../decisions/evalplus-over-bird.md)
- Findings: [Engineering Gotchas](../findings/engineering-gotchas.md)
