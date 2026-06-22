---
title: "Four MVP Bugs Found Only by Running"
tags: [bugs, execution-grounding, regression, windows, mutation, timeout, finding]
---

# Four MVP Bugs Found Only by Running

**Component:** [CEGIS Loop](../components/cegis-loop.md) · [Reference Generator](../components/reference-generator.md) · [Mutation Engine](../components/mutation-engine.md) · [Oracle Harness](../components/oracle-harness.md)
**Severity:** Insight

Four defects surfaced during the MVP build that the **full unit suite (73 passed / 1 skipped)
did not catch** — every one was found only by *running the real loop end-to-end*. This is the
project's own thesis ([execution grounding](../concepts/execution-grounding.md)) turned on
itself: executing the system is a different machine from testing it, and it caught what the
tests missed.

## What happened (the four bugs)

From `runs/REPORT.md` "Defects found purely by running" and `runs/results.json`
`bugs_found_by_running`:

1. **cegis best-vs-last** (`3f1d3b7`) — `verify_refine` returned the **last** candidate, not
   the **best-by-oracle** candidate. This is a contract violation that **confounded Claim 1**
   (gate 3): the depth arm was being scored on whatever it happened to end on, not its best
   output. Fixing it cleaned the depth-vs-breadth comparison.
2. **generator cp1252 decode** (`c71d866`) — the Windows subprocess decoded `claude -p`'s
   **UTF-8 stdout with the locale codec (cp1252)** → crash on any non-ASCII output. A pure
   environment bug invisible to tests that never shell out to a real model. (See the standing
   memory note on this Windows gotcha.)
3. **mutation seed-rotation** (`f04db52`) — `generate_mutants` rotated the site list **before**
   assigning `index`, **decoupling `index → site`** for any non-zero seed. M2 runs at
   `seed=42`, so it was scoring **mis-identified mutants**. Caught by the Plan-3 conformance
   audit, not by a unit test.
4. **oracle timeout** (`6f9e3c4`) — a pathological **CPU-infinite-loop mutant** (exposed by
   fixing bug #3) burned a `300s × 2` timeout and **stalled M2**; the timeout was tightened to
   20s.

Note the cascade: fixing #3 (correct mutant identity) *exposed* #4 (the pathological mutant
had been hidden behind the wrong index mapping).

## Root cause

These are the failure classes that **only manifest under real execution**:

- **Real I/O / environment** (#2): codec mismatch only happens when you decode an actual
  subprocess's bytes on Windows — no in-process test triggers it.
- **Contract drift under real data** (#1): the best-vs-last bug is silent until the last
  candidate is *not* the best, which needs a real multi-round trajectory.
- **Seeded determinism** (#3): the `index → site` decoupling is invisible at `seed=0` (no
  rotation) and only bites at the seed M2 actually uses.
- **Adversarial inputs the system generates itself** (#4): an infinite-loop mutant is a
  pathological input the *mutation engine produced*, not something a fixture author would write.

## Resolution / workaround

All four fixed in-branch (SHAs above) and the affected gates **re-run to confirm verdicts
unchanged** — `verdicts_unchanged_under_post_review_fixes: true` in `runs/results.json`.
Crucially, **none of the four changed any gate verdict**; they were correctness/robustness
fixes, not result-flippers.

A separate **final adversarial whole-branch review** then found 6 more *latent* issues (0
Critical; 10/16 findings refuted) — the code bugs among them (`adec8f4`, `fd266f2`, `a36cb73`,
`988bf47`) were fixed and re-reviewed CORRECT, again with no verdict change. See
[Engineering Gotchas](engineering-gotchas.md) for the catalog of those.

## Lessons

- **A green unit suite is not a working system.** 73 passing tests missed all four; the loop
  had to be *run* against a real model, a real OS, and real mutants to surface them.
- **Drive the real app, not just the harness.** This is the project's build-and-verify
  discipline made concrete: render/run the actual artifact end-to-end.
- **Fixes can unmask fixes.** Correcting mutant identity (#3) exposed the pathological-mutant
  timeout (#4) — re-run the full gate after every fix, do not assume independence.
- **Verify a fix did not move the result.** Re-running the gates and confirming
  `verdicts_unchanged` is what lets you trust that the cleanup was correctness, not
  result-engineering.

!!! note "These are provenance counts, not an N-trial measurement"
    The figures on this page (73 passed / 1 skipped unit suite; 4 bugs; 0 Critical /
    6 confirmed / 10 refuted of 16 review findings) are **build-provenance counts** from a
    single MVP branch (`runs/REPORT.md`, `runs/results.json`) — not low-N experimental
    measurements, so the standing N=5 caveat does not apply in the usual sense. They are
    exact bookkeeping facts, but they describe one build, one model (Haiku-4.5), one task
    (`csvnorm`); read them as provenance, not as a generalisable rate.

## Related

- [Concept: Execution Grounding](../concepts/execution-grounding.md) · [Concept: Mutation Score as Fitness](../concepts/mutation-score-fitness.md) · [Concept: Frozen-Oracle Anchor](../concepts/frozen-oracle-anchor.md)
- [Component: CEGIS Loop](../components/cegis-loop.md) · [Component: Reference Generator](../components/reference-generator.md) · [Component: Mutation Engine](../components/mutation-engine.md) · [Component: Oracle Harness](../components/oracle-harness.md)
- [Finding: Engineering Gotchas](engineering-gotchas.md) — the broader catalog, including the post-review latent fixes and the Windows UTF-8 gotcha.
- [Finding: MVP Depth Tested Outside Validity](mvp-depth-outside-validity.md) — gate 3, which bug #1 confounded.
