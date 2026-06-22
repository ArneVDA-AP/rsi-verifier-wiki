---
title: "Oracle Harness (frozen suite)"
tags: [oracle, frozen-oracle, rung-1, execution-grounding, anti-gaming, component]
---

# Oracle Harness (frozen suite)

**Role:** Rung-1 of the falsifier — run the task's *frozen* `pytest` acceptance suite against a candidate and return a pass/fail verdict (plus per-subset rates) that no later rung can overrule.
**Source:** `verifier/oracle.py` (+ `runs/frozen.json`, `task/acceptance/test_acceptance.py`)
**Status:** Implemented (MVP), parameterized by `TaskSpec` (v2)

## How it works in this stack

The oracle is the verifier's **non-negotiable ground truth**. It executes the candidate against a suite of acceptance tests that were *frozen* before any search began — the suite file and its `conftest.py` are sha256-locked in `runs/frozen.json` (`acceptance_test_sha256`, `files`). For csvnorm that lock covers `test_acceptance.py` and `task/acceptance/conftest.py`, recording `test_count: 26` (12 `happy`, 14 `edge`), `frozen_at: 2026-06-19T20:45:37Z`. The frozen note is explicit: *"READ-ONLY after freeze … never edit this suite."* This is what makes the oracle the [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) — the one rung that cannot drift while the verifier self-improves.

`score()` runs the candidate by **subprocess** `pytest`, prepending `cand_src` to `PYTHONPATH` (`_pytest_env`) so `import <pkg>` resolves to the candidate under test rather than any installed copy. It runs the `happy` and `edge` marker subsets **separately** (two `--junitxml` runs), then parses the JUnit XML with stdlib `xml.etree` only — no third-party XML dependency. This is the most literal form of [Execution Grounding](../concepts/execution-grounding.md): the verdict comes from actually running the code, not from inspecting it.

A candidate's frozen-suite result is the **floor** the rest of the [Independence Ladder](../concepts/independence-ladder.md) builds on. If the oracle fails, [Falsifier (multi-rung)](falsifier.md) returns `FALSIFIED` at rung 1 immediately and never consults the banked counterexamples or the property differential.

## Key behavior / interfaces

- **`score(cand_src, task_spec=None) -> dict`** — returns `{pass_rate, happy_rate, edge_rate, passed, total}`. `task_spec` defaults to the csvnorm `TaskSpec` (back-compat: every MVP caller is unchanged). Resolves the task via `_resolve_task`, then guards on `task.frozen_json`.
- **`passes(cand_src, task_spec=None) -> bool`** — `True` iff `total > 0 and passed == total`. This is the boolean that [Falsifier (multi-rung)](falsifier.md) calls at rung 1.
- **Frozen guard (`_require_frozen`)** — both `score()` and `passes()` raise `FileNotFoundError` if the task's `frozen_json` is absent. Critical for [Mutation-Fitness Check-Sets (m2_check)](mutation-fitness-checksets.md): a missing oracle must *raise*, never silently return a passing bool that would mis-score a mutant as killed/survived.
- **Tight 20s timeout (`_run_marker`, `timeout_s=20`)** — the frozen suite runs in <1s on a correct candidate, so 20s is a 7–10× margin for legitimate code but catches a pathological mutant (e.g. an infinite loop from a mutated parser) fast. The docstring records the cost of getting this wrong: a 300s default once let one CPU-spin mutant burn ~600s (both markers) and stall whole M2 runs. See [Engineering Gotchas](../findings/engineering-gotchas.md).
- **Timeout semantics** — a hang on *any* marker fails the **whole** candidate (`pass_rate=0.0`, `passed=0`, `total=0`). It deliberately does **not** partial-credit the markers that finished, because summing across markers could otherwise yield `passed==total>0` and mis-score a hanging mutant as *survived*.
- **Parameterization (v2)** — for non-csvnorm tasks the suite at `task_spec.acceptance_file` runs with rootdir `task_spec.acceptance_dir`. For csvnorm specifically the code takes a `_is_mvp_paths` fast path that calls `_run_marker` with the original positional signature, keeping the MVP byte-identical and letting the MVP monkeypatch in `verifier/tests/test_oracle_timeout.py` keep working unchanged.

For library-grounded tasks (e.g. `mini_sql` → `sqlite3`) the "frozen pytest" is an **auto-generated** differential suite that replays frozen cases against the trusted reference — see [TaskSpec Contract + Registry](task-spec-contract.md) and [mini_sql Escalation](../decisions/mini-sql-escalation.md).

## Gotchas

- **PATH shadowing:** never import `oracle` from inside `verifier/` on `sys.path` — `types.py` would shadow stdlib `types`. Always `from verifier import oracle`. (Module docstring; see [Core Types + Machine Safety](core-types.md) and [Engineering Gotchas](../findings/engineering-gotchas.md).)
- **The frozen suite is read-only.** An objection to a test goes in `REPORT.md` limitations, never into the suite. Editing it would break the sha-lock and forfeit the anchor.
- The frozen oracle being *correct but coarse* is what surfaced in [MVP 'Verifier > Oracle' is the Static Rung](../findings/mvp-claim2-static-rung.md) and [MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md): a suite-level pass/fail gives a weak gradient compared to a concrete failing input.

## Related

- Concepts: [Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md) · [Execution Grounding](../concepts/execution-grounding.md) · [Independence Ladder](../concepts/independence-ladder.md) · [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [Binary vs Graded Verdict](../concepts/verdict-binary-vs-graded.md)
- Components: [Falsifier (multi-rung)](falsifier.md) · [Property / Differential Checks](property-differential.md) · [Counterexample Accumulator](counterexample-accumulator.md) · [TaskSpec Contract + Registry](task-spec-contract.md) · [Mutation-Fitness Check-Sets (m2_check)](mutation-fitness-checksets.md)
- Decisions: [Falsifier Rung Order (1-5-3)](../decisions/falsify-rung-order.md) · [Compose Mature Primitives](../decisions/compose-mature-primitives.md) · [csvnorm as First Target](../decisions/csvnorm-first-target.md) · [mini_sql Escalation](../decisions/mini-sql-escalation.md)
- Findings: [MVP 'Verifier > Oracle' is the Static Rung](../findings/mvp-claim2-static-rung.md) · [MVP Falsify Stalls at Coarse Rung-1](../findings/mvp-coarse-gradient-rung1.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
