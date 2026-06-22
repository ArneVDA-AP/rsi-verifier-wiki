---
title: "Mutation Score as Fitness"
tags: [mutation-score-fitness, mutation-testing, rsi, calibration, concept]
---

# Mutation Score as Fitness

**Mutation score** is the verifier's own fitness metric — the fraction of injected bugs
("mutants") that its current check set *kills*. It is the spec's answer to "who tests the
tests": a check set that catches more deliberately-broken programs is objectively more
discriminating, and that judgement is grounded in execution, not opinion. The central RSI
claim of the project is operationalized here: **RSI is real iff mutation score rises over
time.**

## How it applies here

The spec (`uploads/rsi-verifier-final-spec.md` §6) names mutation score as "the verifier's
own fitness metric … grounded in execution. RSI is working iff mutation score rises over
time." Mechanism #3 of RSI (§3) is "mutation testing as fitness": the verifier measures
its *own* discriminative power and self-improves by generating checks that kill survivors.
And the second of the two falsifiable success criteria (§7) is stated in mutation-score
terms — the self-improved check set (oracle + accumulated counterexamples + properties)
must out-kill the static frozen suite alone.

The implementation is a **custom stdlib AST engine**, `verifier/mutation.py` — deliberately
*not* `mutmut`/`cosmic-ray`, because it must run an arbitrary `check_set` *callable* against
each mutant rather than a pytest invocation (see
[Custom AST Mutation Engine](../decisions/custom-ast-mutation-engine.md)):

- **`generate_mutants(target_src, seed=0)`** produces all single-point AST mutations:
  comparison swaps (`Eq↔NotEq`, `Lt↔LtE`, …), bool-op flips (`And↔Or`), arithmetic swaps
  (`Add↔Sub`, `Mult↔Div`), constant tweaks (`int±1`, bool flip, `""↔" "`), `if`-test
  negation, and statement removal / `return→None`. Docstrings are excluded as trivially
  equivalent. Each mutant carries a **stable global `index`** so disjoint partitions and
  held-out subsets stay reproducible.
- **`mutation_score(target_src, check_set, ...)`** materializes each mutant, skips ones
  that are non-importable or syntactically broken (they are *not* counted), runs
  `check_set` against the rest, and returns `{score, killed, total, survivors}` where
  `score = killed / total`. A `check_set` is a callable `(src_dir) -> bool` where `True`
  means the mutant **survived** (all checks passed) and `False` means it was **killed**.

The metric's whole purpose is *self-comparison*: run `mutation_score` with the static
frozen suite as `check_set`, then again with the self-improved check set (oracle +
accumulated counterexamples + properties), and the rise — if any — is the RSI signal.

## The equivalent-mutant correction

A naive mutation score is biased *down* by **equivalent mutants** — mutants no input can
distinguish from the reference, so they survive any check set yet should not count against
it. `verifier/mutation.py` adds an opt-in filter (`exclude_equivalent=True`, requires
`ref_src` + `task_spec`):

- `classify_survivors` / `is_likely_equivalent` run the property differential
  (`find_counterexample`) against the reference on the **train split only** and bucket each
  surviving mutant into `coverable` (a killing input exists), `likely_equivalent` (none
  found within `diff_examples` draws), or `indeterminate` (could not materialize/import).
- The score is then recomputed against `effective_total = total − equivalent`.

The code is explicit about the limit, and so is this page: **"likely_equivalent" is a
measurement *ceiling*, not a proof of semantic equivalence** — it means "not killable
within the task's strategy pool at `diff_examples` draws." For tasks with `atol > 0`
(float outputs) the filter is *meant to be skipped by the caller* — this is a documented
semantics caveat in `mutation.py`, not an automatic branch: neither `mutation_score` nor
`classify_survivors` inspects `atol`, so it is the caller's responsibility not to invoke
the filter on a float-output task, where float noise could fake a counterexample and
mislabel a true equivalent (the experiment pool is all `atol == 0`, so the case does not
arise in practice). The filter runs identically on both A/B arms, so it adds no bias
between them. See [The Equivalent-Mutant Problem](equivalent-mutant-problem.md).

## Key distinctions

- **Fitness of the *verifier*, not the candidate.** Mutation score measures how good the
  *check set* is at catching bugs — it is the RSI objective. The candidate's own
  correctness is the oracle's job ([frozen-oracle anchor](frozen-oracle-anchor.md)).
- **Train vs. exam.** To avoid the verifier "studying for its own test," mutants are split
  into a train partition (where the check set may be tuned) and a held-out **exam**
  partition (where it is scored). A score that rises on train but is flat on exam is *not*
  RSI — it is overfitting. See [Train/Exam Mutant Partition](../components/exam-partition.md).
- **Score ≠ proof.** A high mutation score means "kills many injected bugs," not "provably
  correct." Equivalent mutants and the strategy-pool ceiling both cap the achievable score
  below 1.0.

## Gotchas / findings

!!! note "Low-N caveat"
    All quantitative results here are first-measurement, low-N (MVP N=5, v2 N=4, v3 N=12,
    v4 smoke N=2), 1–2 tasks, one model (Haiku-4.5) — **directional, not robust.**

- The MVP's **held-out** mutation trajectory was **flat** as the check set grew — the RSI
  signal did not appear on this task. See
  [MVP M2 Held-Out Trajectory Flat](../findings/mvp-m2-flat-saturation.md).
- The "verifier > oracle" gap measured in the MVP was the *static* rung difference, not a
  self-improvement over time. See
  [MVP 'Verifier > Oracle' is the Static Rung](../findings/mvp-claim2-static-rung.md).
- v3 Claim-2 (RSI real) came back **flat/negative**. See
  [v3 Claim-2 (RSI Real) Flat/Negative](../findings/v3-claim2-flat-null.md).

## Where it appears in the stack

- [Mutation Engine + Equivalent-Mutant Filter](../components/mutation-engine.md) — the engine.
- [Mutation-Fitness Check-Sets (m2_check)](../components/mutation-fitness-checksets.md) — the
  `check_set` callables scored.
- [Train/Exam Mutant Partition](../components/exam-partition.md) — held-out scoring.

## Related concepts

- [RSI on the Verifier](rsi-on-the-verifier.md)
- [The Equivalent-Mutant Problem](equivalent-mutant-problem.md)
- [Counterexample Accumulation](counterexample-accumulation.md)
- [Coverage Anti-Gaming](coverage-anti-gaming.md)
- [Execution Grounding](execution-grounding.md)

## Sources

- `uploads/rsi-verifier-final-spec.md` §3 (mechanism 3), §6 ("RSI is working iff mutation
  score rises over time"), §7 (success criterion 2).
- `verifier/mutation.py` (`generate_mutants` operators + stable `index`, `mutation_score`
  `killed/total` with non-importable mutants skipped, `check_set` survive/kill convention,
  `is_likely_equivalent` / `classify_survivors` train-split filter and its
  measurement-ceiling caveat, the docstring `atol>0` caller-skip note — no programmatic
  `atol` branch in `mutation_score`/`classify_survivors`).
