---
title: "Property / Differential Checks"
tags: [rung-3, differential, property-based, hypothesis, trusted-reference, gradient-granularity, component]
---

# Property / Differential Checks

**Role:** Rung-3 of the falsifier — use property-based search (Hypothesis) to hunt for a *concrete minimal input* on which the candidate disagrees with the trusted reference, the candidate is non-deterministic, or (csvnorm only) it violates schema typing.
**Source:** `verifier/properties.py` (+ `verifier/tasks/csvnorm.py` for the csvnorm strategy/adapter)
**Status:** Implemented (MVP), made task-agnostic (v2)

## How it works in this stack

Where the [Oracle Harness](oracle-harness.md) gives a coarse suite-level pass/fail, this rung produces the verifier's **finest-grained gradient**: a single minimal failing input, shrunk by Hypothesis. That granularity is the load-bearing distinction explored in [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) and the still-open question in [Granularity to Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md).

The mechanism is **differential** ([Trusted-Reference Validation](../concepts/trusted-reference-validation.md)): the verifier does not need an independent specification of "correct" — it treats the trusted reference at `ref_src` as the oracle and searches for any input where `call(candidate, x) != call(reference, x)`. Comparing two *executions* (candidate vs the zero-LLM [Reference Generator](reference-generator.md)) is the verifier being a [Different Machine](../concepts/different-machine-leverage.md) from the generator, and another instance of [Execution Grounding](../concepts/execution-grounding.md).

Hypothesis drives the search with the task's strategy (`task_spec.hypothesis_strategy()`), configured for reproducibility: `derandomize=True`, `database=None`, `deadline=None`, `report_multiple_bugs=False`, with `Phase.generate` + `Phase.shrink` so a found counterexample is **minimized** before it is returned and banked. For csvnorm the strategy yields a `(text, schema, on_error)` tuple (see `verifier/tasks/csvnorm.py`).

This rung runs **last** in the [Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md): only after the frozen oracle passes and the banked [Counterexample Accumulator](counterexample-accumulator.md) replay finds nothing does the (relatively expensive) Hypothesis search run. A counterexample found here is fed back to the [CEGIS Loop (verify_refine)](cegis-loop.md) and banked permanently — see [Counterexample Accumulation](../concepts/counterexample-accumulation.md).

## Key behavior / interfaces

- **`find_counterexample(cand_src, ref_src, task_spec=None, max_examples=200) -> dict | None`** — returns a counterexample dict (`property_broken="prop:<name>"`, `rung=3`) or `None` if none found within `max_examples`. `task_spec` defaults to the csvnorm `TaskSpec` (back-compat), so MVP callers `find_counterexample(cand, ref)` are unchanged.
- **Three properties checked per example:**
  - **(a) differential** — `call(cand_mod, case) != call(ref_mod, case)`. The primary, task-agnostic check.
  - **(b) determinism** — two in-process calls on the same input must agree (catches non-deterministic candidates).
  - **(c) schema-conformance** — *csvnorm only* (`pkg == "csvnorm"`): coerced record values must match their declared type, validated by `_value_matches_type` (`int`/`float`/`bool`/`date`/`str`, with `bool` excluded from `int` and a canonical `YYYY-MM-DD` ISO check for dates). All other tasks rely on (a) + (b) only.
- **Import-failure sentinel** — a candidate that does not even import is falsified *here* (not crashed) with `input=""`, `diagnosis="candidate <pkg> failed to import"`. By contrast, a reference that fails to import returns `None` (no ground truth → no signal).
- **Counterexample shape (`_build_ce`)** — for csvnorm the legacy flat fields (`input`/`schema`/`on_error`) are preserved so render/refine/accumulator stay byte-compatible with the MVP; for other tasks the whole input tuple is carried in `input` (the task-agnostic shape). The diagnosis embeds the (truncated) minimal input.
- **Isolation (`_load_pkg`)** — each candidate/reference `pkg` is loaded via `importlib` under a unique synthetic module name (`_<pkg>_iso_<n>`), so two packages of the *same* name (candidate and reference both expose `pkg`) coexist in one interpreter without clobbering each other. Supports both package (`<src>/<pkg>/__init__.py`) and single-module (`<src>/<pkg>.py`) layouts; `_load_csvnorm` remains as a back-compat alias.

## Gotchas

- **Task-agnostic since v2.** The csvnorm-specific strategy and `normalize()` call/outcome adapter were *moved out* of this module into `verifier/tasks/csvnorm.py`; only the `pkg == "csvnorm"` schema-conformance branch remains here. Do not re-add task-specific logic to `properties.py`.
- **The `call` adapter must be equality-exact.** Per the [TaskSpec Contract + Registry](task-spec-contract.md) invariant, `call(module, input)` must return a comparable outcome that is equal for candidate and reference *iff* they agree — otherwise the differential produces false counterexamples or misses real ones.
- A correct-but-coarse oracle plus this gradient is exactly the wedge in [MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md): the depth-vs-breadth bet in [Depth vs Breadth (Conditional Bet)](../concepts/depth-vs-breadth-conditional.md) turns on whether this rung's fine input gradient actually speeds convergence.

## Related

- Concepts: [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [Counterexample Gradient Granularity](../concepts/gradient-granularity.md) · [Granularity to Convergence Efficiency (Open)](../concepts/granularity-convergence-efficiency-open.md) · [Different-Machine Leverage](../concepts/different-machine-leverage.md) · [Execution Grounding](../concepts/execution-grounding.md) · [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Independence Ladder](../concepts/independence-ladder.md)
- Components: [Falsifier (multi-rung)](falsifier.md) · [Oracle Harness (frozen suite)](oracle-harness.md) · [Reference Generator (zero-LLM twin)](reference-generator.md) · [Counterexample Accumulator](counterexample-accumulator.md) · [Active Discovery Search (discover)](active-discovery-search.md) · [TaskSpec Contract + Registry](task-spec-contract.md)
- Decisions: [Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md) · [Re-architect the Input-Level Rung (v2)](../decisions/rearchitect-falsify-input-rung.md) · [Compose Mature Primitives](../decisions/compose-mature-primitives.md)
- Findings: [MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md) · [MVP Depth Tested Outside Validity](../findings/mvp-depth-outside-validity.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
