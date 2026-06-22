---
title: "Architecture Overview"
tags: [architecture, cegis, independence-ladder, mutation-fitness, rsi, active-search]
---

# Architecture Overview

The RSI Verifier is a standalone, **execution-grounded** machine that hunts for inputs on which an
LLM-generated candidate disagrees with a trusted reference, **banks** those counterexamples
permanently, and drives the generator to refine until none are found. The control loop is
[CEGIS](concepts/cegis.md) (counterexample-guided inductive synthesis); the recursive
self-improvement (RSI) lives on the **verifier**, not the generator
([RSI on the Verifier](concepts/rsi-on-the-verifier.md)). It is deliberately **not** an
LLM-judge — its leverage is being a [different machine](concepts/different-machine-leverage.md)
from the generator: execution, differential checks, and adversarial input search.

This page is the map: how the pieces fit, how data flows, and which rung does what. Every box
links to its own component or concept page.

**Source of this synthesis:** `verifier/cegis.py`, `verifier/falsify.py`, `verifier/types.py`,
`verifier/task_spec.py`, `verifier/search.py`, and the build contract
`docs/superpowers/specs/2026-06-19-rsi-verifier-mvp-build-contract.md` (intent — superseded where
the code diverges).

---

## The one-loop view (CEGIS)

The outer loop is [`verify_refine`](components/cegis-loop.md) in `verifier/cegis.py`. It never
calls an LLM ([invariant](decisions/verifier-never-calls-llm.md)): `generate` and `refine` are
injected callables. Each round it asks the [Falsifier](components/falsifier.md) for a
counterexample; if one is found it is banked by the
[Accumulator](components/counterexample-accumulator.md) and handed to `refine`; if none is found
(and the [anti-gaming coverage gate](components/anti-gaming-coverage.md) clears `>= 0.6`) the
candidate has **converged**.

```mermaid
flowchart TD
    G["generate()  (injected; LLM lives here, outside the verifier)"] --> C0["candidate src"]
    C0 --> F{"falsify(cand, ref)"}
    F -->|"FALSIFIED + CE"| ACC["accumulator.add(store_key, CE)<br/>(bank permanently, monotonic)"]
    ACC --> R["refine(cand, CE, diagnosis)  (injected)"]
    R --> C0
    F -->|"NOT_FALSIFIED and coverage >= 0.6"| CONV["converged → best-by-oracle snapshot"]
    F -->|"M rounds spent"| EXH["exhausted → best candidate seen"]
```

Key control facts, all from `verifier/cegis.py`:

- **Best-by-oracle selection.** On exhaustion the loop returns the *best* candidate seen
  (ordered by `(pass_rate, edge_rate)` via `_oracle_key`), never the last — refine can regress.
- **Convergence gate is two-part.** `result.status == NOT_FALSIFIED` **and**
  `result.coverage >= 0.6`. Surviving with low coverage is treated as a likely degenerate
  passer, not a win ([Coverage Anti-Gaming](concepts/coverage-anti-gaming.md)).
- **The decisive A/B knob is `gradient_mode`** (`None` = MVP, `"minimal"`, `"coarse"`). All
  three bank the *same* full CEs and run the *same* localizing falsify — they differ **only** in
  the granularity of the signal handed to `refine` (`_coarsen_ce` strips the concrete input for
  the coarse arm). This isolates [gradient granularity](concepts/gradient-granularity.md) as the
  single variable behind [depth vs breadth](concepts/depth-vs-breadth-conditional.md).

---

## The Independence Ladder (inside `falsify`)

A single CEGIS round's verdict comes from [`falsify`](components/falsifier.md)
(`verifier/falsify.py`), which queries progressively **more independent** checkers and **stops at
the first counterexample**. The rung order is **1 → 5 → 3**
([by design](decisions/falsify-rung-order.md)): the cheapest, most authoritative anchor first,
then the permanent bank, then expensive fresh search. Rung constants are defined in
`verifier/types.py` (`RUNG_ORACLE=1`, `RUNG_PROPERTY=3`, `RUNG_ACCUMULATOR=5`; `RUNG_NONE=0`).

The per-round ladder runs three rungs, **1 → 5 → 3**:

| Rung | Checker | Module | What it asserts | Independence |
|------|---------|--------|-----------------|--------------|
| **1** | [Frozen oracle suite](components/oracle-harness.md) | `oracle.py` | sha256-frozen pytest passes (`oracle.passes`) | the immovable [anchor](concepts/frozen-oracle-anchor.md) |
| **5** | [Accumulator replay](components/counterexample-accumulator.md) | `accumulator.py` | candidate re-fails no **banked** CE | memory of all past failures |
| **3** | [Property / differential](components/property-differential.md) | `properties.py` | Hypothesis finds no fresh divergence vs the trusted reference | adversarial fresh search |

Rung 4 (active discovery) is a separate offensive engine and **does not** run in the per-round
ladder — it lives in the M2 mutation-driven RSI loop, called out below the diagram:

| Rung | Checker | Module | What it asserts | Independence |
|------|---------|--------|-----------------|--------------|
| **4** | [Active discovery](components/active-discovery-search.md) | `search.py` | mutation-directed search finds no surviving-mutant input (v4) | coverage-directed offensive search |

The rung that produced a verdict is reported as `rung_used` on the
[`FalsificationResult`](components/core-types.md). Climbing the
[Independence Ladder](concepts/independence-ladder.md) is the design principle: each rung is a
*different machine* from the one above it, so passing all of them is stronger evidence than
passing any one.

```mermaid
flowchart LR
    IN["candidate src + ref src"] --> R1{"Rung 1<br/>frozen oracle"}
    R1 -->|fail| CE1["oracle CE (rung 1)"]
    R1 -->|pass| R5{"Rung 5<br/>accumulator replay"}
    R5 -->|re-fails banked CE| CE5["banked CE (rung 5)"]
    R5 -->|clean| R3{"Rung 3<br/>Hypothesis differential"}
    R3 -->|divergence| CE3["minimal CE (rung 3)"]
    R3 -->|none| COV["anti-gaming coverage probe → NOT_FALSIFIED"]
```

!!! note "Rung 4 (active discovery) is not in the per-round `falsify` ladder"
    The v4 [active discovery search](components/active-discovery-search.md) (`search.discover`,
    `property_broken=f"search:directed:line{lineno}:idx{index}"`, rung 4) runs in the
    **M2 mutation-driven RSI loop**,
    not inside `verify_refine`'s per-round `falsify`. It is the offensive engine that *generates*
    CEs to bank, where the MVP loop only banks the CEs the oracle/properties happen to surface.
    See [Passive vs Active Search](concepts/passive-vs-active-search.md).

### Localization (change b)

When `falsify` is called with `localize_oracle_fail=True` (which `verify_refine` passes whenever
`gradient_mode is not None`), an **oracle-level failure** is re-run through the differential rung
to surface a **concrete minimal failing input** (rung 3 CE carrying an `oracle_summary`), instead
of the suite-level "pass_rate=…" CE the MVP emits. This is the mechanism that lets the
`"minimal"` arm hand `refine` a localized gradient while the `"coarse"` arm coarsens it back
([Re-architect the Input-Level Rung](decisions/rearchitect-falsify-input-rung.md)).

---

## The fitness loop (mutation score as the scoreboard)

Convergence answers "is *this* candidate falsifiable right now?". The separate question —
"is the **verifier** getting stronger as it banks CEs?" — is measured by
[mutation score](concepts/mutation-score-fitness.md), the project's fitness metric.

The [Mutation Engine](components/mutation-engine.md) (`mutation.py`, a custom stdlib-AST engine —
[not mutmut/cosmic-ray](decisions/custom-ast-mutation-engine.md)) emits deterministic, indexed
mutants of the reference. The [Exam Partition](components/exam-partition.md) (`exam.py`) splits
them into a **train** pool the search may target and a **disjoint held-out exam** pool used only
for scoring. The [check-sets](components/mutation-fitness-checksets.md) (`m2_check.py`) define
what "kills" a mutant: `oracle_only` (cycle-0 baseline), `accumulated[1..k]` (the headline
curve), and `oracle+properties` (context line only).

```mermaid
flowchart TD
    REF["trusted reference src"] --> MUT["mutation.generate_mutants (seeded, indexed)"]
    MUT --> PART["exam.build_partition (train ∩ exam = ∅)"]
    PART -->|train| DISC["search.discover targets SURVIVING train mutants"]
    DISC --> BANK["accumulator banks new CEs"]
    BANK --> SCORE["mutation_score(oracle + accumulated[1..k], mutants = EXAM)"]
    PART -->|exam, held out| SCORE
    SCORE --> CURVE["RSI curve across cycles k (should rise, then plateau)"]
```

The honesty guards live in the structure: the exam is fixed **before** any accumulation, the
search is passed **only** train mutants (anti-leakage `RuntimeError` if an exam index leaks in —
`search.py`), and the property-rung contribution is a separate context line, never mixed into the
headline curve. A **flat** curve is a valid, reportable result — and is exactly what was
observed: see [MVP M2 flat](findings/mvp-m2-flat-saturation.md) and
[v3 Claim-2 flat/negative](findings/v3-claim2-flat-null.md).

The v4 [equivalent-mutant filter](concepts/equivalent-mutant-problem.md) refines the denominator:
mutants no input can distinguish from the reference are excluded (train-only) so the score is over
*effective* mutants. The [coverage-directed active search](components/active-discovery-search.md)
restricts each survivor's input pool to inputs that **execute the mutated line**
(`_linecov.py` → [Line-Coverage Tracer](components/line-coverage-tracer.md)) before probing for a
divergence.

---

## Task parameterization (one machine, many tasks)

The MVP hard-coded csvnorm. v2 lifted every task-specific fact into a frozen
[`TaskSpec`](components/task-spec-contract.md) (`verifier/task_spec.py`) — the trusted reference,
the frozen oracle, the candidate package surface (`pkg` + `entrypoints`), the differential
invocation adapter (`call(module, input_tuple) -> ("ok"|"raise"|"error", …)`), the Hypothesis
strategy, the generator prompt, and the mutation targets ([TaskSpec
parameterization](decisions/taskspec-parameterization-v2.md)). `falsify`/`cegis`/`accumulator`
additionally carry a separate `store_key` so the CE bank can be namespaced per trial. The
`mutatable` flag is `False` when the reference is a non-Python library (e.g. mini_sql →
sqlite3), which defers the mutation-driven RSI loop for that task.

The task ladder runs csvnorm → mini_sql → mini_sql_py → an adopted documented benchmark
([EvalPlus MBPP+](decisions/evalplus-over-bird.md)) — see
[Task Ladder & Benchmarks](components/tasks-and-benchmarks.md). The escalation off hand-rolled
tasks was forced by [headroom saturation](findings/evalplus-mbpp-saturated.md).

---

## Where the LLM is — and is not

The generator is the **only** stochastic part. `verifier/generator.py` supplies both an offline
zero-LLM twin ([Reference Generator](components/reference-generator.md), used for deterministic
self-tests) and a real `claude -p --model claude-haiku-4-5` driver behind a CallBudget. The
verifier — every rung, the accumulator, the mutation engine — is **fully deterministic** and
**never calls an LLM** ([invariant](decisions/verifier-never-calls-llm.md)). That separation is
the whole bet: the verifier earns its leverage by being a
[different machine](concepts/different-machine-leverage.md), and stays inside the
[formally-checkable scope boundary](concepts/formally-checkable-scope-boundary.md) where execution
is ground truth.

---

## Experiment harnesses (MVP → v4)

Each milestone has its own entrypoint, all extending one canonical CLI
([Experiment Harnesses](components/experiment-harnesses.md)): `experiment.py` (MVP self-test +
M0/M1/M2), `experiment_v2.py` (the `gradient_mode` A/B), `experiment_v3.py` (powered-up claim
trials + the Gate-0 survivor diagnostic), and `experiment_v4.py` (ARM-DIRECTED vs ARM-PASSIVE
active-search A/B). The v4 [calibration gate](components/calibrate-v4.md) (`calibrate_v4.py`)
screens a benchmark for in-band Haiku headroom **before** a task is admitted.

!!! warning "v4 is adopted — result pending"
    The v4 active-search pivot ([Pivot to Active Search](decisions/pivot-to-active-search-v4.md))
    is **adopted, not proven**. The only v4 experiment run so far is a 2-problem smoke A/B that
    returned **null** ([v4 Directed-vs-Passive Smoke Null](findings/v4-ab-smoke-null.md)). Never
    read v4 here as a demonstrated win.

---

## The storyline this architecture encodes

Three milestones tested two falsifiable claims
([two success criteria](decisions/two-falsifiable-success-criteria.md)) and got **nulls**, each
adversarially re-checked rather than spun:

1. **MVP** — the M2 held-out mutation curve was **flat**
   ([finding](findings/mvp-m2-flat-saturation.md)); "verifier > oracle" turned out to be the
   *static* rung, not RSI ([finding](findings/mvp-claim2-static-rung.md)).
2. **v2/v3** — depth-beats-breadth was **null** and convergence **degenerate (0/0)**
   ([v3 Claim-1 null](findings/v3-claim1-null.md),
   [v2 convergence degenerate](findings/v2-convergence-degenerate.md)), and the verdicts
   [held under adversarial re-check](findings/v3-verdicts-hold-adversarial.md).
3. **Root cause** — the verifier was **passive**: it banked only the CEs the oracle/properties
   happened to surface ([v3 root cause: passive](findings/v3-root-cause-passive.md)). v4's answer
   is to make the verifier **actively** search for surviving-mutant inputs
   ([Passive vs Active Search](concepts/passive-vs-active-search.md)).

!!! note "Low-N caveat"
    Every quantitative result above is first-measurement low-N (MVP N=5, v2 N=4, v3 N=12, v4
    smoke N=2), 1–2 tasks, one model (Haiku-4.5) — **directional, not robust**. See each linked
    finding for the standing caveat.

The longer-term vision — running the verifier **continuously** as a watchdog *during* generation,
not only terminally — is deferred to v5+
([Watchdog + Terminal Verifier Vision](concepts/watchdog-terminal-verifier-vision.md),
[Watchdog Layer Deferred](decisions/watchdog-layer-deferred.md)).

---

## Component index (every box above)

- **Loop & verdict:** [CEGIS Loop](components/cegis-loop.md) ·
  [Falsifier](components/falsifier.md) · [Core Types](components/core-types.md) ·
  [Oracle Harness](components/oracle-harness.md) ·
  [Property / Differential](components/property-differential.md) ·
  [Accumulator](components/counterexample-accumulator.md) ·
  [Anti-Gaming Coverage Gate](components/anti-gaming-coverage.md)
- **Fitness & RSI:** [Mutation Engine](components/mutation-engine.md) ·
  [Mutation-Fitness Check-Sets](components/mutation-fitness-checksets.md) ·
  [Exam Partition](components/exam-partition.md) ·
  [Active Discovery Search](components/active-discovery-search.md) ·
  [Line-Coverage Tracer](components/line-coverage-tracer.md)
- **Task & benchmark:** [TaskSpec Contract](components/task-spec-contract.md) ·
  [Reference Generator](components/reference-generator.md) ·
  [Task Ladder & Benchmarks](components/tasks-and-benchmarks.md)
- **Experiments:** [Experiment Harnesses](components/experiment-harnesses.md) ·
  [v4 Calibration Gate](components/calibrate-v4.md)

## Related

- Concepts: [CEGIS](concepts/cegis.md) ·
  [RSI on the Verifier](concepts/rsi-on-the-verifier.md) ·
  [Execution Grounding](concepts/execution-grounding.md) ·
  [Different-Machine Leverage](concepts/different-machine-leverage.md) ·
  [Independence Ladder](concepts/independence-ladder.md) ·
  [Mutation Score as Fitness](concepts/mutation-score-fitness.md) ·
  [Passive vs Active Search](concepts/passive-vs-active-search.md) ·
  [RSI Soundness](concepts/rsi-soundness-non-vanishing-grounding.md)
- Decisions: [Scope: Formally-Checkable Only](decisions/scope-formally-checkable-only.md) ·
  [Compose Mature Primitives](decisions/compose-mature-primitives.md) ·
  [The Verifier Never Calls an LLM](decisions/verifier-never-calls-llm.md) ·
  [Falsifier Rung Order](decisions/falsify-rung-order.md) ·
  [Clean-Room Staged Rebuild](decisions/clean-room-rebuild-staged.md)
- Home: [Project overview & full catalog](index.md)
