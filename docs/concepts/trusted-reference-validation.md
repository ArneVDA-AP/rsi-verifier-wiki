---
title: "Trusted-Reference Validation"
tags: [trusted-reference, differential-testing, mutation, mini-sql, frozen-oracle, concept]
---

# Trusted-Reference Validation

**One line:** Before a hand-written reference implementation is allowed to be the *mutation target* for the RSI/fitness gate, it must be proven byte-for-byte equivalent to a separately-trusted oracle across a large differential test — so the thing we mutate is known-correct, not merely plausible.

## Why this concept exists in this stack

The mutation-fitness machinery (see [Mutation Score as Fitness](mutation-score-fitness.md)) needs a *reference implementation it can mutate*: it injects faults into the reference and asks whether the verifier's check-set catches each fault. But that only measures something meaningful if the un-mutated reference is itself correct. A buggy reference would make "mutants" indistinguishable from the baseline, or would bank counterexamples that encode the reference's own bugs.

`mini_sql`'s reference is the C-backed SQLite engine — trusted, but **not AST-mutatable** (it's compiled C, not Python source the [Mutation Engine](../components/mutation-engine.md) can rewrite). So `mini_sql` could anchor correctness but could *not* feed the mutation gate. The fix (see decision [mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md)) was to author a **pure-Python** re-implementation of the same SQL-evaluation subset — which *is* mutatable — and then **validate it against SQLite** before trusting it.

Trusted-reference validation is that validation step: the discipline that turns a hand-written Python evaluator into a defensible mutation target.

## How it applies here

The gate lives in `task/mini_sql_py_reference/validate_minisql_py.py`. Its job is a one-directional differential test: the pure-Python evaluator vs. the trusted SQLite reference, on the same inputs, with the **same comparator** the verifier itself uses.

Mechanically:

- **Two engines, one comparator.** Both `minisql` packages (Python and SQLite-backed) are loaded under isolated synthetic module names (`_load_pkg`, mirroring `verifier/properties.py`), then run through the exact `call()` from `verifier.tasks.mini_sql`. Using the *verifier's own* comparator is deliberate — it guarantees the validation harness and the live verifier see divergences the same way.
- **Two input sources.** (1) Every hand-authored case from the frozen acceptance suite (`test_mini_sql.py`) plus the held-out half (`held_out.py`) — these cover the hard NULL/edge cases random sampling under-covers; (2) Hypothesis-driven random generation over `minisql_inputs()`, run with `derandomize=False` across explicit seeds for reproducible-but-varied coverage. Full gate = 20 000 examples × seeds (0,1,2).
- **Agreement rate, not pass/fail-on-first.** On a mismatch the harness records the divergence to `divergences.jsonl` and **continues** (never stops on the first), so a single run surfaces the full divergence set. The result is `agreement_rate = (n_checked - real_divergences) / n_checked`; freeze requires `1.0`.
- **Principled exclusions.** Genuine SQLite behaviours *outside the intended subset* are excluded from the rate — but only via a registered `(tag, justification, match_fn)` entry. The one shipped exclusion is `order_by_tie_undefined`: when `ORDER BY` keys tie, SQL leaves row order undefined, so the Python (cross-product insertion order) and SQLite (B-tree order) results are *both correct* if their multisets match. Every exclusion carries a one-line justification, so the gate never silently waives a real divergence.
- **A SHA-locked freeze.** After a clean full run, `freeze_manifest()` writes `manifest.json` (SHA-256 of every evaluator `.py`, plus sqlite/python versions, seeds, case counts). `manifest_is_current()` re-hashes and returns `True` only if no evaluator file changed since the freeze. This is the link to the [Frozen-Oracle Anchor](frozen-oracle-anchor.md) idea: once validated, the reference is *pinned*, and any later edit invalidates the trust until re-validated.

So the trust chain is: **SQLite (trusted oracle) → differential gate → pure-Python reference (now trusted *and* mutatable) → mutation-fitness gate.** The oracle anchor for live verification stays SQLite-backed; the validated Python reference is used only as the AST-mutation target.

## Where it appears in the stack

- **TaskSpec wiring:** `verifier/tasks/mini_sql_py.py` declares `reference_src` = the pure-Python source, `mutatable=True`, and `mutate_targets=("minisql/evaluate.py", "minisql/sqlvalues.py")` — while keeping `acceptance_file`/`frozen_json` shared with (sqlite-anchored) `mini_sql`. The validation gate is what licenses that `mutatable=True`.
- The validation manifest lives under `runs/v3/minisql_py_validation/`.

## Key distinctions

- **vs. the [Frozen-Oracle Anchor](frozen-oracle-anchor.md):** the frozen oracle is the *acceptance* authority used at verification time; trusted-reference validation is a *one-time gate* that certifies a second artifact (the mutation target) against that authority before use. Different artifacts, both pinned by SHA.
- **vs. [Property / Differential Checks](../components/property-differential.md) inside the falsifier:** the falsifier's differential checks run *during* verification to catch a candidate's bugs. Trusted-reference validation runs *before* verification to certify the reference itself. Same differential-testing technique, opposite target.
- **vs. [Execution Grounding](execution-grounding.md):** execution grounding is the general principle (run the code, don't reason about it); trusted-reference validation is one specific, high-stakes application of it — grounding *the mutation target's* correctness in two engines agreeing on real executions.

## Sources

- `verifier/tasks/mini_sql_py.py` — the TaskSpec that declares the validated Python reference as the mutation target.
- `task/mini_sql_py_reference/validate_minisql_py.py` — the differential validation gate, exclusion registry, and SHA-256 manifest/freeze logic.

## Related

- Concepts: [Frozen-Oracle Anchor](frozen-oracle-anchor.md) · [Execution Grounding](execution-grounding.md) · [Mutation Score as Fitness](mutation-score-fitness.md) · [The Equivalent-Mutant Problem](equivalent-mutant-problem.md) · [Independence Ladder](independence-ladder.md)
- Components: [Reference Generator (zero-LLM twin)](../components/reference-generator.md) · [Mutation Engine](../components/mutation-engine.md) · [Property / Differential Checks](../components/property-differential.md) · [Oracle Harness](../components/oracle-harness.md) · [TaskSpec Contract + Registry](../components/task-spec-contract.md)
- Decisions: [mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md) · [mini_sql Escalation](../decisions/mini-sql-escalation.md) · [Custom AST Mutation Engine](../decisions/custom-ast-mutation-engine.md)
