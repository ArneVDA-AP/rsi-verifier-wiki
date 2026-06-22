---
title: "Custom AST Mutation Engine"
tags: [mutation, fitness, check-set, equivalent-mutant, decision]
---

# Custom AST Mutation Engine

**Status:** Implemented (MVP) — extended in v3 (parameterized) and v4 (equivalent-mutant filter).
**Date/version:** MVP; `verifier/mutation.py`.

!!! warning "v4 portion adopted — result pending"
    The engine core (operators, `index→site` invariant, scoring) is MVP-proven and
    used across every prior RSI claim. The **v4 equivalent-mutant filter**
    (`exclude_equivalent` / `effective_total` denominator, committed @77048cb) is an
    **adopted mechanism whose denominator-correction has no settled empirical result
    yet** — its "likely-equivalent" verdict is a measurement *ceiling* (see the
    Consequences caveat), not a proof of semantic equivalence. Treat the v4 filter as
    in-flight, not validated.

## Context

The verifier's fitness is **mutation score**: seed single-point faults into the
trusted reference, then count how many a check-set kills (see
[Mutation Score as Fitness](../concepts/mutation-score-fitness.md)). The spec names
`mutmut`/`cosmic-ray` as candidate tooling, but those tools run **pytest** against
each mutant. This project's check-set is not a pytest suite — it is an arbitrary
callable `(src_dir) -> bool` built from the frozen oracle plus accumulated
counterexamples plus (optionally) the property rung. The fitness metric has to score
*that* callable, not a test file.

## Options

| Option | Why kept / rejected |
|---|---|
| **`mutmut` / `cosmic-ray`** | Rejected — they invoke pytest per mutant; the project scores an arbitrary `check_set` callable (oracle + banked CEs + properties), not a test suite, so the off-the-shelf runners don't fit the fitness contract. |
| **Custom stdlib-`ast` engine** (chosen) | Runs *any* `check_set` callable against each materialized mutant; deterministic given `(target_src, seed)`; stdlib-only (`ast`, `os`, `shutil`, `tempfile`, `subprocess`); gives full control over the `index→site` invariant the train/exam partition depends on. |

## Decision

Author a **custom single-point AST mutation engine** in `verifier/mutation.py`:

- **Operators:** comparison swaps (`Eq↔NotEq`, `Lt↔LtE`, `Gt↔GtE`, `Is↔IsNot`,
  `In↔NotIn`), bool-op flips (`And↔Or`), arithmetic swaps (`Add↔Sub`, `Mult↔Div`),
  constant tweaks (`int±1`, bool flip, `""↔" "`), negate an `if` test, and
  remove-a-statement (drop a body stmt / replace a non-`None` return value with
  `None`). Docstrings are excluded as trivially equivalent.
- **Determinism:** `generate_mutants(target_src, seed)` walks each module file,
  sorts mutations by `(lineno, op)` within a file, then **round-robin interleaves**
  per-file mutations so a cap draws proportionally from every module. Each mutation
  gets a **canonical `index`** assigned *before* the seed rotates the returned list
  order — the seed rotates which subset a cap selects without ever decoupling
  `index → site`.
- **The `index→site` invariant (load-bearing):** `materialize_mutant` reconstructs
  the *same* interleaved list and applies the mutation at `m.index`, so two mutations
  with identical `(op, lineno)` but different `index` produce **distinct** mutants
  (no first-match aliasing). This invariant is what lets the
  [train/exam partition](../components/exam-partition.md) split mutants into disjoint
  pools by index. A historical bug — rotating *before* indexing — decoupled
  `index→site` for `seed!=0` and made M2 (seed=42) materialize the wrong mutants; the
  fix (index first, rotate the list only) is documented in the code.
- **Scoring:** `mutation_score(target_src, check_set, mutants=None)` returns
  `{score, killed, total, survivors}`. Only **importable** mutants count toward
  `total` (an unimportable or syntactically-broken mutant is skipped, never counted);
  a `check_set` that raises is treated as killing the mutant.

`kills(check_set, mutant_src)` is `True` iff the check-set returns `False`
(`True` = survived). The whole engine is deterministic, so only the generator is
stochastic — clean attribution.

## Consequences

- The engine is the verifier's **fitness instrument** for every RSI claim (MVP
  Claim 2, v3 Claim 2, the v4 A/B). It feeds the
  [mutation-fitness check-sets](../components/mutation-fitness-checksets.md) and the
  [train/exam partition](../components/exam-partition.md).
- It was **csvnorm-hardcoded** at first (`find_module_files` only found `csvnorm`;
  `_importable` ran `import csvnorm; csvnorm.normalize`). v3 parameterized it by
  `pkg` / `entrypoint` / `mutate_targets` — threaded through
  `generate_mutants`/`materialize_mutant`/`mutation_score` **in lockstep** to preserve
  `index→site` — so a non-csvnorm package (the
  [mini_sql_py evaluator](mini-sql-py-reenable-mutation.md)) could be mutated, with
  csvnorm defaults kept byte-identical.
- v4 added an **opt-in equivalent-mutant filter** (`exclude_equivalent=True`,
  requires `ref_src` + `task_spec`): surviving mutants are classified via
  `find_counterexample` on the train split into *coverable* vs *likely-equivalent*,
  and the score is recomputed against an `effective_total = total − equivalent`
  denominator. **Caveat (in the code and the deliverable):** "likely-equivalent"
  means "not killable within the task's Hypothesis pool at `diff_examples` draws" — a
  measurement *ceiling*, **not** a proof of semantic equivalence; it is also unsafe
  for `atol>0` (float) outputs where float noise yields spurious CEs. See
  [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md).

## Sources

- `verifier/mutation.py` (operators, `generate_mutants`, `materialize_mutant`,
  `mutation_score`, `is_likely_equivalent`, `classify_survivors`; the `index→site`
  invariant and the seed-rotation bug note).

## Related

- Component: [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md)
- Component: [Mutation-Fitness Check-Sets (m2_check)](../components/mutation-fitness-checksets.md)
- Component: [Train/Exam Mutant Partition](../components/exam-partition.md)
- Concept: [Mutation Score as Fitness](../concepts/mutation-score-fitness.md)
- Concept: [The Equivalent-Mutant Problem](../concepts/equivalent-mutant-problem.md)
- Decision: [mini_sql_py Re-enables Mutation](mini-sql-py-reenable-mutation.md)
- Decision: [Compose Mature Primitives](compose-mature-primitives.md)
- Finding: [Engineering Gotchas](../findings/engineering-gotchas.md)
