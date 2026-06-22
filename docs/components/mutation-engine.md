---
title: "Mutation Engine + Equivalent-Mutant Filter"
tags: [mutation-engine, mutation-score, equivalent-mutant, fitness, ast, component]
---

# Mutation Engine + Equivalent-Mutant Filter

**Role:** Generate deterministic single-point AST mutants of the target module and score how many a given check-set kills — turning "how good is this verifier configuration?" into a number, with an opt-in filter that subtracts un-killable (likely-equivalent) mutants from the denominator.
**Source:** `verifier/mutation.py` (+ `verifier/m2_check.py` for the check-sets it scores, `verifier/exam.py` for the train/exam split, `verifier/properties.py` for the differential CE used by the filter)
**Status:** Implemented (MVP → v4)

## How it works in this stack

The mutation engine is this project's measuring stick for [mutation score as fitness](../concepts/mutation-score-fitness.md). Instead of asking whether a candidate is "good", it injects deliberate single-point defects into the *reference* module and asks how many of them a verifier configuration (a `check_set`) detects. A configuration that kills more mutants is a stronger verifier. This is the headline metric the experiment harnesses plot as CE banks grow.

A deliberate decision (see [Custom AST Mutation Engine](../decisions/custom-ast-mutation-engine.md)) was to **not** use `mutmut`/`cosmic-ray`. Those tools run `pytest` against each mutant; this engine runs an *arbitrary `check_set` callable*, so the same mutants can be scored against the bare oracle, the oracle-plus-accumulated-CEs, or oracle-plus-properties — exactly the configurations the RSI experiment compares. The engine is **stdlib-only** (`ast`, `os`, `shutil`, `tempfile`, `subprocess`) and **deterministic** given `(target_src, seed)`.

## Key behavior / interfaces

The public surface (declared in `__all__`):

- **`@dataclass Mutation{file, lineno, op, snippet, index}`** — one single-point mutation. `index` is the stable, global, 0-based ordinal into the canonical (un-rotated) interleaved mutant list; it is the identity that lets [`exam.py`](exam-partition.md) build disjoint train/exam partitions and reload them later without re-deriving sites.
- **`generate_mutants(target_src, seed=0, pkg="csvnorm", mutate_targets=())`** → `list[Mutation]`. Walks each module file's AST, collects every supported single-point mutation, sorts within a file by `(lineno, op)`, then **round-robin interleaves** across files so a cap (`max_mutants`) draws proportionally from every module. Canonical indices are assigned **before** the seed rotation — a fix for a real bug (see Gotchas).
- **`materialize_mutant(target_src, m, …)`** → temp src dir (caller `rmtree`s). Copies the whole source tree to a temp dir and applies mutation `m` by reconstructing the same interleaved list and applying the `m.index`-th site. Returns `""` on invalid syntax or out-of-range index (caller skips).
- **`kills(check_set, mutant_src)`** → `bool`. `True` iff `check_set(mutant_src)` returns `False`. Convention: a `check_set` returns **`True` = mutant SURVIVED** (all checks passed) and **`False` = mutant KILLED** (a check failed). A `check_set` that *raises* is treated as killing the mutant.
- **`mutation_score(target_src, check_set, max_mutants=None, mutants=None, …)`** → `{score, killed, total, survivors}`. The core scorer. `total` counts **only importable** mutants (broken-syntax and unimportable mutants are skipped, never counted as survived). `score = killed / total`. Pass `mutants=` to score a fixed subset — this is how M2 scores the held-out **exam** split. `survivors` is a list of `{op, lineno, snippet, file}`.

### Mutation operators

Comparison swaps (`Eq↔NotEq`, `Lt↔LtE`, `Gt↔GtE`, `Is↔IsNot`, `In↔NotIn`), bool-op flips (`And↔Or`), arithmetic swaps (`Add↔Sub`, `Mult↔Div`), constant tweaks (`int ±1`, `bool` flip, `"" ↔ " "`), negate an `if` test, and remove-a-statement (drop a body statement → `Pass`, or replace a `return` value with `None`). **Docstrings are excluded** (mutating them is equivalent by construction), and the engine refuses to empty a single-statement function body.

### Equivalent-mutant filter (opt-in)

!!! warning "Adopted — result pending"
    The filter is **v4 machinery** (committed at `77048cb`, Task 2.3) that supports the [pivot to active search](../decisions/pivot-to-active-search-v4.md). The *code* is implemented and verified, but the v4 active-search programme it feeds has **no proven empirical result yet** — only a smoke A/B (N=2, null). Read the numbers below as a v3 diagnostic and committed interfaces, never as evidence the v4 bet has paid off.

`mutation_score(..., exclude_equivalent=True, ref_src=…, task_spec=…)` adds the [equivalent-mutant](../concepts/equivalent-mutant-problem.md) correction. It classifies the surviving mutants with:

- **`is_likely_equivalent(target_src, m, ref_src, task_spec, diff_examples=1500, …)`** → `True | False | None`. Materializes the mutant and runs `properties.find_counterexample` as a differential against the trusted reference. `True` = no CE found within the draw budget (**likely equivalent**); `False` = a CE exists (**coverable** — at least one input kills it); `None` = could not materialize/import (**indeterminate**).
- **`classify_survivors(...)`** → `{coverable, likely_equivalent, indeterminate}`.

When enabled, the result gains `equivalent`, `effective_total = total − equivalent`, and a **re-computed `score = killed / effective_total`**; each survivor dict also gets an `equivalent: bool`. `total` itself is left unchanged for back-compat. **Indeterminate mutants stay in the denominator** so a classification failure can never under-count.

!!! warning "Measurement ceiling, not a proof"
    "Likely equivalent" means *"not killable within the task's `hypothesis_strategy` pool at `diff_examples` draws"* — an empirical **ceiling**, not a proof of semantic equivalence. The filter is computed on the **train split only**, reference-relative, and membership-agnostic, so applying it identically to both A/B arms introduces no bias. It is **only safe for `atol == 0` tasks**: with `atol > 0` (float outputs), float-noise can fabricate a CE and mislabel a true equivalent as coverable, inflating the denominator and *understating* the score.

### What calls it

The check-sets it scores are built by [`m2_check.py`](mutation-fitness-checksets.md) (`oracle_only`, `accumulated`, `oracle_plus_properties`). The experiment harnesses (`experiment*.py`) drive `mutation_score` over a growing CE bank to plot the held-out trajectory; `exam.py` consumes `generate_mutants` for the partition.

## Gotchas

- **The seed-vs-index bug.** Earlier code rotated the mutant list by `seed` *before* assigning `m.index`, which decoupled `index → site`, so M2 (seed=42) materialized the *wrong* mutants. The fix (in `generate_mutants`): assign canonical indices first, then rotate only the returned **list order** while each `Mutation` keeps its canonical `index`. See [Engineering Gotchas](../findings/engineering-gotchas.md).
- **The survivor diagnostic (Gate-0).** Running the filter over the first 100 csvnorm mutants (`runs/v3/_survivor_diag.json`) found **19 survivors → 8 coverable, 11 likely-equivalent** at `diff_examples=1500`. That ≥8 coverable count is the survivor-killability evidence that cleared the [v4 active-search pivot](../decisions/pivot-to-active-search-v4.md). See [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md).
- `mutate_targets` / `pkg` / `entrypoint` passed to `generate_mutants` and `materialize_mutant` **must match**, or the reconstructed file list breaks the `index → site` invariant.

## Related
- Concepts: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md) · [Trusted-Reference Validation](../concepts/trusted-reference-validation.md) · [Counterexample Accumulation](../concepts/counterexample-accumulation.md) · [Passive vs Active Search](../concepts/passive-vs-active-search.md)
- Components: [Mutation-Fitness Check-Sets (m2_check)](mutation-fitness-checksets.md) · [Train/Exam Mutant Partition](exam-partition.md) · [Reference Generator](reference-generator.md) · [Property / Differential Checks](property-differential.md) · [Active Discovery Search](active-discovery-search.md)
- Decisions: [Custom AST Mutation Engine](../decisions/custom-ast-mutation-engine.md) · [mini_sql_py Re-enables Mutation](../decisions/mini-sql-py-reenable-mutation.md)
- Findings: [v3 Gate-0 Survivor Diagnostic](../findings/v3-survivor-diagnostic.md) · [Engineering Gotchas](../findings/engineering-gotchas.md)
