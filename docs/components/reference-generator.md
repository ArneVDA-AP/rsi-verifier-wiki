---
title: "Reference Generator (zero-LLM twin)"
tags: [reference-generator, trusted-reference-validation, cegis, execution-grounding, different-machine-leverage, component]
---

# Reference Generator (zero-LLM twin)

**Role:** Supply the generate/refine callables the CEGIS loop needs — both a deterministic zero-LLM "twin" for harness testing and the real budget-capped Haiku solver that drives actual experiments — and provide the trusted reference the differential checks compare against.
**Source:** `verifier/generator.py` (`reference_generator`, `make_generator`, `CallBudget`, `build_refine_prompt`, the break_fns)
**Status:** Implemented (MVP twin), real `make_generator` + `CallBudget` added in "Plan-2", task-parameterized in v2.

## How it works in this stack

The [CEGIS loop](cegis-loop.md) is generator-agnostic: it takes a `(generate, refine)` pair and
never calls an LLM itself ([the verifier never calls an LLM](../decisions/verifier-never-calls-llm.md)).
This module supplies that pair in two flavors.

### `reference_generator` — the zero-LLM twin

`reference_generator(ref_src=None, break_fn=None, work_root=None) -> (generate, refine)`. A pure,
deterministic stand-in used to exercise the loop without spending tokens:

- `generate()` copies `ref_src` (defaulting to `task/csvnorm_reference/src`) into a fresh work
  dir, optionally applying a `break_fn` to *neuter* a specific behavior — producing a candidate
  the falsifier *should* catch.
- `refine(cand_src, ce, diagnosis)` ignores the counterexample and simply returns a fresh clean
  copy of the reference (a perfect one-step fix). This makes the twin a controlled oracle for
  whether the loop's mechanics (bank → replay → converge) work at all.

Two pinned `break_fn`s do **exact-string** replacement on the Task-4 `_core.py` source and raise
`ValueError` (not a silent mismatch) if the target text has drifted:

- `break_drop_bom_strip` — neuters the BOM strip so the leading `﻿` is not removed.
- `break_no_whitespace_trim` — removes the `.strip()` on unquoted data fields so values are not
  trimmed. (The comment in `new` is deliberately omitted because the comprehension's closing `]`
  is on the same source line — a trailing `#` would swallow it and turn a subtle behavioral break
  into a `SyntaxError`/import break.)

The reference these copies come from is also the **trusted reference** the
[accumulator](counterexample-accumulator.md) and [property differential](property-differential.md)
diff candidates against — see [Trusted-Reference Validation](../concepts/trusted-reference-validation.md)
and [Different-Machine Leverage](../concepts/different-machine-leverage.md).

### `make_generator` — the real Haiku solver

`make_generator(task_spec=None, cfg=None) -> (generate, refine)` backs the loop with the real
`claude -p` Haiku solver (`claude-haiku-4-5`), mirroring the Multi_agent harness. It spawns a
budget-capped subprocess per call:

- `generate()` seeds a clean candidate workspace (copies `PROBLEM.md` + fixtures, `git init`s),
  then runs the solver on the [TaskSpec](task-spec-contract.md)'s `gen_prompt`.
- `refine(cand_src, ce, diagnosis)` builds a refine prompt = task description + rendered
  counterexample + diagnosis (`build_refine_prompt` / `render_counterexample`) and reruns the
  solver in place. This is exactly where [gradient granularity](../concepts/gradient-granularity.md)
  bites: the CE the loop hands in (concrete `"minimal"` input vs coarsened summary) is what
  `render_counterexample` turns into the prompt fragment the LLM conditions on.

## Key behavior / interfaces

- **`CallBudget(max_calls)`** — an enforced, shared counter (spec §3). Every `generate()` /
  `refine()` increments it; exceeding the cap raises `BudgetExhaustedError` immediately. A single
  instance is passed in via `cfg["budget"]` (REQUIRED — `KeyError` if absent, by contract).
- **Back-compat** — `make_generator(cfg_dict)` (first positional a dict, not a TaskSpec) is
  treated as the MVP `cfg`-only call and defaults the task to csvnorm.
- **`render_counterexample(ce)`** — compact prompt fragment from the CE dict
  (`input/schema/on_error/expected/actual/property_broken`); `expected`/`actual` are emitted even
  when `None` so the refine prompt always states them.
- **`work_root` coupling** — both `reference_generator` and `make_generator` bare-`mkdtemp` their
  `work_root` when it is `None`. A caller wrapping the [CEGIS loop](cegis-loop.md) in a scoped
  tempdir must pass an explicit `work_root` outside the scope, or the candidate dirs are swept —
  this is the coupling called out in `cegis.py`'s docstring (see
  [Engineering Gotchas](../findings/engineering-gotchas.md)).
- **Solver flags** — runs with `disableAllHooks`, `claudeMdExcludes: ["**/CLAUDE.md"]`,
  `--permission-mode acceptEdits`, `--no-session-persistence`, and a restricted
  `--allowedTools` (Edit/Write/Read/Glob/Grep/MultiEdit). The solver is told to implement *only*
  the behaviors in `PROBLEM.md` and not to write or run tests.

## Gotchas

- The subprocess runner forces `encoding="utf-8", errors="replace"` — Windows otherwise decodes
  `claude -p` output as cp1252 and crashes on non-ASCII. See
  [Engineering Gotchas](../findings/engineering-gotchas.md).
- A `PATH INVARIANT` in the module: only the project root goes on `sys.path`, never `verifier/`
  itself, because `verifier/types.py` would shadow the stdlib `types` module
  ([Core Types + Machine Safety](core-types.md)).
- The twin's `refine` is a *perfect* one-step fix (it returns the clean reference). That makes it
  ideal for testing loop mechanics but means it tells you nothing about real refinement dynamics —
  the real `make_generator` is what the v2/v3/v4 experiments actually used.

## Related

- Concepts: [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [CEGIS](../concepts/cegis.md) · [Execution Grounding](../concepts/execution-grounding.md) · [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [RSI on the Verifier](../concepts/rsi-on-the-verifier.md)
- Components: [CEGIS Loop (verify_refine)](cegis-loop.md) · [Falsifier (multi-rung)](falsifier.md) · [Counterexample Accumulator](counterexample-accumulator.md) · [Property / Differential Checks](property-differential.md) · [TaskSpec Contract + Registry](task-spec-contract.md) · [Core Types + Machine Safety](core-types.md) · [Experiment Harnesses (MVP–v4)](experiment-harnesses.md)
- Decisions: [Invariant: The Verifier Never Calls an LLM](../decisions/verifier-never-calls-llm.md) · [Compose Mature Primitives](../decisions/compose-mature-primitives.md) · [TaskSpec Parameterization (v2)](../decisions/taskspec-parameterization-v2.md) · [csvnorm as First Target](../decisions/csvnorm-first-target.md)
- Findings: [Four MVP Bugs Found Only by Running](../findings/mvp-bugs-found-by-running.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
