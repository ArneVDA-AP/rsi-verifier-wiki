---
title: "TaskSpec Parameterization (v2)"
tags: [taskspec, v2, task-abstraction, store-key, registry, decision]
---

# TaskSpec Parameterization (v2)

**Status:** Implemented (v2)
**Date/version:** v2 build contract 2026-06-20 (`docs/superpowers/specs/2026-06-20-v2-build-contract.md`); `verifier/task_spec.py`.

## Context

The MVP **couples csvnorm into the engine**: `oracle.py` imports csvnorm and its
frozen suite, `properties.py` carries the csvnorm Hypothesis strategy and the
`normalize()` call, `generator.py` hard-codes the csvnorm prompt, and
`mutation.py`/`coverage.py` do csvnorm module discovery. Only `cegis.py`,
`accumulator.py`, and `falsify.py` were thought to be generic. To run the same
machinery on a *different* task — required for v2's headroom experiment, since
csvnorm proved near-ceiling — the csvnorm-specific pieces had to be lifted out into
a per-task data object without breaking the MVP.

## Options

| Option | Why kept / rejected |
|---|---|
| Keep csvnorm hard-coded; fork the engine per task | Rejected — duplicates the whole verifier per task; drift guaranteed. |
| Pass loose callables/paths into each function | Rejected — no single source of truth for a task's invariants; easy to wire one rung to the wrong reference. |
| **One frozen `TaskSpec` dataclass + a registry** (chosen) | A single immutable object captures *everything* task-specific; the engine takes a `TaskSpec` (or defaults to csvnorm); a registry resolves it by name. |

## Decision

Add `verifier/task_spec.py` — a **frozen `TaskSpec` dataclass** + a name registry.
A `TaskSpec` captures every task-specific thing in one place:

- `name` (registry key, default accumulator store-key), `pkg` (the importable name a
  candidate exposes), `reference_src` (trusted reference root), `acceptance_file` +
  `acceptance_dir` (the frozen pytest oracle and its happy/edge `conftest.py`
  rootdir), `frozen_json` (sha-lock covering acceptance file + conftest),
  `entrypoints` (public callables the import-check uses), `hypothesis_strategy`
  (`() -> strategy` yielding one call-input tuple), `call`
  (`(module, input_tuple) -> ("ok", value) | ("raise", err) | ("error", repr)` — the
  differential comparator), `gen_prompt`, `mutate_targets` (reference-relative files,
  in deterministic order), and `mutatable` (`False` when the reference is a non-Python
  lib, e.g. sqlite — see [mini_sql](mini-sql-escalation.md)).

The engine modules are re-parameterized to take a `TaskSpec`, with **csvnorm kept as
the default** so every MVP test stays green. csvnorm itself becomes one registered
TaskSpec (`verifier/tasks/csvnorm.py`).

**Two design points that are load-bearing:**

- **`task_spec` vs `store_key` dual carriage.** The MVP's `task: str` argument was
  the accumulator's *store-namespace*, not a task descriptor. v2 keeps **both,
  distinct, everywhere**: a `TaskSpec` describes the task; a separate `store_key`
  string names the CE bank (defaulting to `task_spec.name`). This is why
  [`falsify`](falsify-rung-order.md) accepts a positional `task` that may be *either*
  a store-key string *or* a TaskSpec, plus keyword `task_spec`/`store_key`.
- **The `pkg` invariant (§9.7).** `task_spec.pkg` == the importable name the
  candidate exposes == the reference subdir under `reference_src` == the package name
  `gen_prompt` instructs. The mutation `_importable` check and the coverage
  import-check build from `pkg` + `entrypoints`, not from a hardcoded
  `csvnorm.normalize`.

The registry (`register`/`get_task`/`registered`) lazily imports built-in task
modules (`csvnorm`, `mini_sql`, `mini_sql_py`) on first lookup — done lazily, not at
import time, to avoid a cycle (a task module imports the now-generic
properties/oracle helpers, which import `task_spec`).

## Consequences

- The accumulator was **not** actually generic (the v2 contract §9.1 corrects §2):
  its subprocess runner hard-coded `csvnorm.normalize`/`.records`/`.errors`. It was
  folded into the refactor — `replay`/`add`/`ce_holds` re-threaded to take the
  TaskSpec + store_key and call `task_spec.call(module, input_tuple)`.
- This abstraction is the foundation for every later task: it is what made the
  [mini_sql escalation](mini-sql-escalation.md) and the
  [mini_sql_py mutation re-enable](mini-sql-py-reenable-mutation.md) possible, and
  what the v4 EvalPlus tasks plug into.
- `mutatable=False` cleanly **defers the RSI/mutation gate** for tasks whose trusted
  reference is not AST-mutatable (sqlite-backed), without disabling the oracle and
  property rungs for them.

## Sources

- `verifier/task_spec.py` (the dataclass, the registry, the design-invariant
  docstring).
- `docs/superpowers/specs/2026-06-20-v2-build-contract.md` (§2 task abstraction,
  §9.1 accumulator coupling, §9.2 dual carriage, §9.7 TaskSpec completeness).

## Related

- Component: [TaskSpec Contract + Registry](../components/task-spec-contract.md)
- Component: [Counterexample Accumulator](../components/counterexample-accumulator.md)
- Component: [Falsifier (multi-rung)](../components/falsifier.md)
- Decision: [csvnorm as First Target](csvnorm-first-target.md)
- Decision: [mini_sql Escalation](mini-sql-escalation.md)
- Decision: [mini_sql_py Re-enables Mutation](mini-sql-py-reenable-mutation.md)
- Decision: [Re-architect the Input-Level Rung (v2)](rearchitect-falsify-input-rung.md)
- Concept: [Independence Ladder](../concepts/independence-ladder.md)
