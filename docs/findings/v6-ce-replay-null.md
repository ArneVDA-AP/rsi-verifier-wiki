---
title: "Cross-mutant CE-replay — NULL"
tags: [counterexample, active-search, ab-test, null-result, v6, v4, finding]
---

# Cross-Mutant CE-Replay — NULL (Confirms v4 Mutant-Specificity)

**Component:** [Active Discovery Search](../components/active-discovery-search.md)
**Severity:** Result

---

## What happened

Task 3 of `build/v6` (commit `470b7ea`) added opt-in cross-mutant CE-replay to `discover()` in
`verifier/search.py` as a pre-pass controlled by the `replay_first` flag. Before spending any
fresh coverage-directed budget on a surviving mutant, the pre-pass replays every banked CE input
(reconstructed to task tuples, sorted by historical kill-frequency descending) against that mutant.
A replay hit — where the banked input causes a ref/mutant divergence — is a kill at zero fresh-eval
cost: the `fresh_evals` field on the resulting CE is `0` and `property_broken` carries the
`search:replay:…` prefix (`verifier/search.py`, lines 390–392), making replay hits structurally
distinguishable from fresh discoveries.

The A/B experiment ran on Mbpp/771 with paired seeds 0–4 (bank=10 mutants, test=10 mutants,
budget=30, `runs/v6/ce_replay_ab.json`):

| metric | value |
|---|---|
| mean fresh-eval delta (replay − baseline) | **0.000** (identical across all 5 seeds) |
| kills delta | **0** (equal kills, both arms) |
| Wilcoxon p / W | **1.0 / 0** (n_nonzero = 0) |
| bootstrap 95% CI | **[0.000, 0.000]** |
| bank | 3 CEs from 10 bank mutants |
| replay-only hits | **0** across all 5 seeds |
| verdict | **NULL** |

All five paired trials were identical: one kill each, one fresh eval each, zero replay divergences.

---

## Root cause

The 3 banked CEs were not discriminating on any of the 10 held-out mutants. This is a direct
instance of **mutant-specificity**: counterexamples found for one mutant are tuned to that mutant's
particular fault — they do not generalise to the distinct behavioural boundaries of other mutants.
The finding replicates v4's conclusion (`runs/v4/_task1.1_report.md`; see
[v4 A/B smoke — NULL](v4-ab-smoke-null.md)) using a different code base, a different budget, and a
five-seed paired design, strengthening the empirical case.

The bank of 3 CEs from 10 mutants is itself informative: most Mbpp/771 mutants at budget=30 are
killed by inputs the baseline already finds, leaving few novel CEs to bank. When the bank is thin
and mutant-specific the replay pre-pass has nothing to offer.

---

## Resolution / workaround

The replay mechanism was kept as an opt-in default-off parameter (`replay_first=False`). Three
reasons:

1. **Honest NULL reporting.** Zero overhead when disabled; the feature adds no cost to the default
   path.
2. **Scale hypothesis still open.** At larger banks (hundreds of accumulated CEs from diverse
   mutant populations) or on tasks with a broader fault space, cross-mutant transfer could become
   non-zero. The mechanism is available to test that hypothesis without re-engineering.
3. **Soundness wall preserved.** The replay pre-pass is entirely internal to `discover()` (the
   directed search probe). It cannot feed the i.i.d. calibrated `(k, n)` stream that drives the
   Clopper–Pearson verdict — the soundness guarantee of `test_directed_then_calibrate_soundness_iid_only`
   is untouched.

---

## Lessons

**Replay wiring is correct; transfer does not follow automatically.** The mechanism is correctly
implemented: a replay hit, if found, costs zero fresh evals and is distinguishable by the
`property_broken` prefix. The dedicated test (`verifier/tests/test_search.py`, lines 172–226)
verifies the *shape* of a replay hit when one exists — it asserts `fresh_evals == 0` on any
`search:replay:`-prefixed CE and asserts that `replay_first=False` never produces such a CE.
However, that test only `pytest.skip`s when a batch yields no CEs at all (batch A empty, or batch
B empty); when CEs exist but none transfer, its assertion loop runs over an empty `replay_hits`
list and the test passes *vacuously* — so it validates the mechanism's contract, not that any CE
will in fact transfer. The A/B
found no transfer: the mechanism is sound, the transfer rate at this scale is zero.

**NULL is the correct headline; "mechanism broken" is the wrong reading.** The replay pre-pass ran
without errors in the worktree (`worktree-agent-a273504cf51cd2538`; test_search 15/15, i.i.d.-wall
test green, self-test 10/10, no temp leak). The result is a precise, informative negative at the
scale tested, not an implementation failure.

**Mutant-specificity is now a two-task empirical regularity.** The finding holds across v4
(EvalPlus, Mbpp/67 and Mbpp/771) and v6 (Mbpp/771 cross-bank). Any future active-search strategy
that depends on CE reuse across mutants should budget for this empirical prior.

---

## Related

- [Active Discovery Search](../components/active-discovery-search.md)
- [Counterexample Accumulator](../components/counterexample-accumulator.md)
- [v4 A/B smoke — NULL](v4-ab-smoke-null.md) — prior instance of mutant-specificity across tasks
- [v6: Deepen calibrated verdict](../decisions/v6-deepen-calibrated-verdict.md) — the v6 plan that
  scoped and predicted this NULL
- [Passive vs active search](../concepts/passive-vs-active-search.md)

---

## Sources

| artifact | role |
|---|---|
| `runs/v6/REPORT.md` §5 | authoritative A/B numbers, design, and verdict |
| `runs/v6/ce_replay_ab.json` | raw per-seed trial data (5 seeds, bank\_size=3) |
| `verifier/search.py` lines 260–408 | `discover()` implementation — replay\_bank setup (lines 291–304), replay pre-pass (lines 362–408), `fresh_evals` and `property_broken` tagging (lines 390–392, 399) |
| `verifier/tests/test_search.py` lines 172–226 | `test_discover_replay_zero_fresh_evals_for_replay_kills` — contract verification for replay hits when transfer occurs |
