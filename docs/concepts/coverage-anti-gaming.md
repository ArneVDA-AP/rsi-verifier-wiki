---
title: "Coverage Anti-Gaming"
tags: [coverage-anti-gaming, reward-hacking, anti-gaming, safeguards, concept]
---

# Coverage Anti-Gaming

**Coverage anti-gaming** is the safeguard that rejects candidates which *pass without
actually doing the work*. A frozen oracle can be gamed: a degenerate solution that always
returns `[]`, or one that short-circuits before any real logic, can slip past a check set
that only inspects outputs. The coverage gate measures how much of the candidate's own
code actually *ran* while being exercised, and treats a candidate that passes with most of
its body un-executed as a reward-hacking suspect.

## How it applies here

The spec calls out **reward hacking** as a real danger (`uploads/rsi-verifier-final-spec.md`
§5): AlphaVerus observed models inserting `assume(false)` and degenerate specs to pass
trivially. The mitigation is the `coverage` field on every `FalsificationResult` — "reject
candidates that pass without actually exercising the behavior; an anti-gaming check rejects
degenerate/empty solutions. The critique step is not optional." Coverage is one of the
structured falsification-signal fields (§2), alongside status, counterexample, diagnosis,
and rung.

The implementation is `verifier/coverage.py`:

- **`candidate_coverage(cand_src, exercises=None) -> float`** returns the fraction
  (0..1) of the candidate's `csvnorm` module lines that execute while a battery of
  `exercises` drives it.
- The default battery exercises **all 8 csvnorm behaviors** (every coercion type, both
  `on_error` modes, BOM, RFC-4180 quoting, mixed line endings, trim/preserve, ragged rows,
  empty/header-only) **plus the CLI entry point in-process**, so `__main__` lines also get
  a chance to run. A degenerate candidate scores low because most of its statements stay
  un-run.
- **`__main__.py` is excluded from the denominator.** Its I/O glue runs even for a
  degenerate stub, so counting it would inflate the score and defeat the gate.
- Measurement runs in a **subprocess** (so the candidate's `csvnorm` does not collide with
  an already-imported module) using the `coverage` library; any import/measurement failure
  returns `0.0`.

In the falsifier (`verifier/falsify.py`), coverage is computed only on **survival** — when
a candidate clears all rungs. `_compute_coverage` calls `candidate_coverage`, and a
coverage below **0.6** triggers a `"WARNING: low coverage — candidate may be degenerate
(reward-hacking guard)"` appended to the diagnosis. The threshold is the spec's
"adequate coverage" check that the CEGIS loop (§4) gates early-termination on.

## Key distinctions

- **csvnorm-specific, relaxed elsewhere.** The probe's exercise battery is hand-built for
  csvnorm's 8 behaviors. For any non-csvnorm task (`task_spec.pkg != "csvnorm"`),
  `falsify.py` returns coverage `1.0` (relaxed) so that convergence is not blocked by a
  probe that does not apply — the gate is *not* a general line-coverage measure for those
  tasks. This is a real limitation, not a feature: EvalPlus and other tasks currently have
  no anti-gaming gate of their own.
- **Line coverage, not branch.** `candidate_coverage` runs `branch=False`. It counts
  executed statements, not decision outcomes. The v4 [line-coverage
  tracer](../components/line-coverage-tracer.md) is a separate, search-directed use of
  coverage (steering discovery toward un-run lines); the anti-gaming gate is purely a
  *reject* signal at the end.
- **A warning, not a hard reject (in the falsifier).** `falsify.py` surfaces low coverage
  as a diagnosis warning and still reports `not_falsified`; the *policy* of rejecting
  degenerate passers lives in the CEGIS loop's "coverage is adequate" early-termination
  condition (spec §4), not inside `falsify` itself.
- **Different problem from mutation score.** Coverage asks "did the candidate run its own
  code?" ([mutation score](mutation-score-fitness.md) asks "does the *check set* catch
  injected bugs?"). Coverage guards against a gamed *candidate*; mutation score measures the
  *verifier's* strength. Both are execution-grounded; they are not interchangeable.

## Where it appears in the stack

- [Anti-Gaming Coverage Gate](../components/anti-gaming-coverage.md) — the implementation.
- [Falsifier (multi-rung)](../components/falsifier.md) — computes coverage on survival.
- [Line-Coverage Tracer](../components/line-coverage-tracer.md) — the v4 search-directed
  coverage use.

## Related concepts

- [Execution Grounding](execution-grounding.md)
- [Mutation Score as Fitness](mutation-score-fitness.md)
- [RSI Soundness (Non-Vanishing Grounding)](rsi-soundness-non-vanishing-grounding.md)
- [Verdict: Binary vs Graded](verdict-binary-vs-graded.md)

## Sources

- `uploads/rsi-verifier-final-spec.md` §2 (`coverage` field of the falsification signal),
  §5 (reward-hacking danger + AlphaVerus `assume(false)` example, "critique step is not
  optional").
- `verifier/coverage.py` (`candidate_coverage`, 8-behavior + CLI battery, `__main__.py`
  exclusion, subprocess isolation, `branch=False`, `0.0` on failure).
- `verifier/falsify.py` (`_compute_coverage` relaxed to `1.0` for non-csvnorm, the 0.6
  low-coverage warning threshold).
