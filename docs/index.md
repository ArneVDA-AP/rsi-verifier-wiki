---
title: "RSI Verifier Wiki"
tags: [rsi-verifier, architecture]
---

# RSI Verifier Wiki

The **RSI Verifier** is a standalone, **execution-grounded, self-improving verifier**: it hunts for
inputs on which an LLM-generated candidate disagrees with a trusted reference, **banks** those
counterexamples permanently, and drives the generator to refine until none are found. The control
loop is [CEGIS](concepts/cegis.md) (counterexample-guided inductive synthesis); the recursive
self-improvement (RSI) lives on the **verifier**, not the generator
([RSI on the Verifier](concepts/rsi-on-the-verifier.md)). It is deliberately **not** an LLM-judge —
its leverage is being a [different machine](concepts/different-machine-leverage.md) from the
generator (execution, differential checks, adversarial input search), and its scope is strictly the
[formally-checkable domains](concepts/formally-checkable-scope-boundary.md) (code, structured data,
math) where execution is ground truth. The project has run an **MVP → v2 → v3 → v4 → v5** arc. The
MVP–v4 headline claims came back **null/flat** (each adversarially re-checked); the diagnosed root
cause was a **[passive](concepts/passive-vs-active-search.md)** verifier measured by a **flat,
binary** signal. **v5 changed the measurement** — a
[calibrated, non-binary verdict](concepts/calibrated-confidence-verdict.md) (Bayesian Beta-Binomial
+ Clopper–Pearson over execution outcomes) — and **broke the flat-aggregate wall**: it is calibrated
(gate PASS) and strongly discriminative where the binary mutation-score had been flat
([v5 result](findings/v5-calibrated-verdict-breaks-wall.md)). See the
[Architecture Overview](architecture.md) for the full data-flow.

---

## Catalog

### Components

The real subsystems — one page per module under `verifier/` (and `verifier/tasks/`).

| Page | What it is |
|------|------------|
| [CEGIS Loop (verify_refine)](components/cegis-loop.md) | The outer generate → falsify → bank-CE → refine loop that turns an isolated falsifier into a self-improving CEGIS engine. |
| [Falsifier (multi-rung)](components/falsifier.md) | The hunting engine — searches a ladder of independent checks and returns the first counterexample (or a clean survival + coverage reading). |
| [Counterexample Accumulator](components/counterexample-accumulator.md) | The verifier's permanent memory — banks every CE forever and re-checks each against new candidates so a fix can't silently regress. |
| [Reference Generator (zero-LLM twin)](components/reference-generator.md) | Supplies the generate/refine callables — a deterministic zero-LLM twin for tests and the budget-capped Haiku solver for real runs — plus the trusted reference. |
| [Mutation Engine + Equivalent-Mutant Filter](components/mutation-engine.md) | Generates deterministic single-point AST mutants and scores how many a check-set kills, with an opt-in filter that subtracts un-killable (equivalent) mutants. |
| [Mutation-Fitness Check-Sets (m2_check)](components/mutation-fitness-checksets.md) | Builds the three verifier configurations (`check_set` callables) whose mutation scores form the M2 held-out fitness curve. |
| [Train/Exam Mutant Partition](components/exam-partition.md) | Splits the mutant set into a learnable **train** half and a frozen **exam** half so reported fitness is held-out and cannot be overfit. |
| [Anti-Gaming Coverage Gate](components/anti-gaming-coverage.md) | Rejects degenerate candidates that "pass" without executing the relevant code by measuring real line coverage. |
| [Active Discovery Search (discover)](components/active-discovery-search.md) | The v4 offensive engine — for each surviving train mutant, actively searches for an input that diverges from the reference. |
| [Line-Coverage Tracer](components/line-coverage-tracer.md) | Answers *which reference lines does this input execute?* so the active search can steer probing at the mutated line. |
| [Oracle Harness (frozen suite)](components/oracle-harness.md) | Rung-1 — runs the task's frozen `pytest` acceptance suite and returns a verdict no later rung can overrule. |
| [Property / Differential Checks](components/property-differential.md) | Rung-3 — uses Hypothesis to find a concrete minimal input on which the candidate disagrees with the trusted reference. |
| [TaskSpec Contract + Registry](components/task-spec-contract.md) | The frozen per-task contract (reference, oracle, candidate surface, `call` adapter, strategy, prompt, mutation targets) that lets one machinery drive any task. |
| [Core Types + Machine Safety](components/core-types.md) | The single structured verdict every rung speaks (`FalsificationResult` / `Counterexample`), the rung vocabulary, and the run-scoped tempdir discipline. |
| [v4 Calibration Gate](components/calibrate-v4.md) | Screens a benchmark for in-band Haiku headroom (two-part gate) **before** it is admitted as a v4 task. |
| [Experiment Harnesses (MVP–v4)](components/experiment-harnesses.md) | The per-milestone entrypoints (one canonical CLI extended four times) plus the zero-LLM self-test that wires the stack. |
| [Task Ladder & Benchmarks](components/tasks-and-benchmarks.md) | The concrete problems — a ladder of registered `TaskSpec`s escalating from csvnorm to a documented function-synthesis benchmark. |
| [Calibrated Verdict (confidence + verdict + gate)](components/calibrated-verdict.md) | **(v5)** The calibrated non-binary verdict — Beta-Binomial `conf_correct` + a Clopper–Pearson guaranteed bound + SPRT over execution outcomes, plus the calibration gate that validates it. |

### Concepts

Cross-cutting ideas that recur across the sources.

| Page | In one line |
|------|-------------|
| [CEGIS](concepts/cegis.md) | Counterexample-Guided Inductive Synthesis — propose a candidate, find a counterexample, refine, repeat; the project's control loop. |
| [RSI on the Verifier](concepts/rsi-on-the-verifier.md) | The recursive self-improvement lives on the *verifier*, not the generator — the verifier gets stronger as it banks CEs. |
| [Execution Grounding](concepts/execution-grounding.md) | Verify by *running* the thing against reality, not by asking a model whether it looks right. |
| [Different-Machine Leverage](concepts/different-machine-leverage.md) | The verifier earns its keep by being a *different machine* from the generator (execution, formal checks, adversarial search). |
| [Formally-Checkable Scope Boundary](concepts/formally-checkable-scope-boundary.md) | The verifier only works where output can be executed or formally checked — code, structured data, math; fuzzy outputs are out of scope. |
| [Independence Ladder](concepts/independence-ladder.md) | The ordered set of progressively-more-independent checkers the falsifier climbs; passing all is stronger than passing one. |
| [Frozen-Oracle Anchor](concepts/frozen-oracle-anchor.md) | The human-authored acceptance suite, hashed and immovable — the non-vanishing grounding the whole loop hangs from. |
| [Counterexample Accumulation](concepts/counterexample-accumulation.md) | The core of CEGIS and RSI mechanism #1 — banked CEs are re-checked forever, making improvement monotonic. |
| [Mutation Score as Fitness](concepts/mutation-score-fitness.md) | The verifier's own fitness metric — the fraction of injected bugs (mutants) the current configuration kills. |
| [Coverage Anti-Gaming](concepts/coverage-anti-gaming.md) | The safeguard that rejects candidates which pass *without doing real work*, by measuring execution coverage. |
| [Depth vs Breadth (Conditional Bet)](concepts/depth-vs-breadth-conditional.md) | The project's central wager, re-scoped: deeper CE granularity beats breadth *only* under residual-headroom + localized-gradient conditions. |
| [Counterexample Gradient Granularity](concepts/gradient-granularity.md) | The *resolution* of the failure signal handed back to refine — the single manipulated variable in the v2/v3 A/B. |
| [Granularity → Convergence Efficiency (Open)](concepts/granularity-convergence-efficiency-open.md) | The project's clearest claim to genuine novelty — and still formally *open* (Jha–Seshia). |
| [Passive vs Active Search](concepts/passive-vs-active-search.md) | The distinction the v3 post-mortem named as the root cause of flat RSI; v4's pivot is from passive accumulation to active search. |
| [RSI Soundness (Non-Vanishing Grounding)](concepts/rsi-soundness-non-vanishing-grounding.md) | Why the self-improvement loop does not collapse: it keeps a non-vanishing grounding (oracle + banked CEs). |
| [The Equivalent-Mutant Problem](concepts/equivalent-mutant-problem.md) | A mutation that changes source but not behavior — unkillable by any input, so it must be subtracted from the fitness denominator. |
| [Trusted-Reference Validation](concepts/trusted-reference-validation.md) | A mutation-target reference must be proven byte-equivalent to a trusted oracle before it can be mutated — so what we mutate is known-correct. |
| [Binary vs Graded Verdict](concepts/verdict-binary-vs-graded.md) | The atomic verdict stays irreducibly binary; only the *aggregate* "no CE exists" is graded — and classically, not quantumly. |
| [Watchdog + Terminal Verifier Vision](concepts/watchdog-terminal-verifier-vision.md) | The north-star — a multi-layer verifier running both continuously (watchdog) and terminally; the current build is only the terminal layer. |
| [Calibrated Confidence Verdict (SMC)](concepts/calibrated-confidence-verdict.md) | **(v5)** "How possible is it correct under `D`?" — a calibrated graded verdict via Statistical Model Checking, execution still the sole arbiter; the realized graded verdict. |

### Decisions

Significant architectural / empirical decisions, each with a Status field.

| Page | Status |
|------|--------|
| [Scope: Formally-Checkable Only](decisions/scope-formally-checkable-only.md) | Fixed |
| [Compose Mature Primitives](decisions/compose-mature-primitives.md) | Fixed |
| [Two Falsifiable Success Criteria](decisions/two-falsifiable-success-criteria.md) | Fixed |
| [RSI Driven by Coverage (Mechanisms 1-3)](decisions/rsi-driven-by-coverage.md) | Fixed |
| [Invariant: The Verifier Never Calls an LLM](decisions/verifier-never-calls-llm.md) | Implemented |
| [Defer SMT / Spec-Mining / LLM-Judge](decisions/defer-formal-specmining-llmjudge.md) | Deferred |
| [Clean-Room Staged Rebuild (M0-M2)](decisions/clean-room-rebuild-staged.md) | Implemented (MVP) |
| [csvnorm as First Target](decisions/csvnorm-first-target.md) | Implemented (MVP) — superseded as the experiment task once near-ceiling |
| [Custom AST Mutation Engine](decisions/custom-ast-mutation-engine.md) | Implemented (MVP), extended v3/v4 |
| [TaskSpec Parameterization (v2)](decisions/taskspec-parameterization-v2.md) | Implemented (v2) |
| [Re-architect the Input-Level Rung (v2)](decisions/rearchitect-falsify-input-rung.md) | Implemented (v2) |
| [Falsifier Rung Order (1-5-3)](decisions/falsify-rung-order.md) | Implemented (MVP), preserved v2/v3 |
| [mini_sql Escalation](decisions/mini-sql-escalation.md) | Implemented (v2/v3) |
| [mini_sql_py Re-enables Mutation](decisions/mini-sql-py-reenable-mutation.md) | Implemented (v3) |
| [EvalPlus over BIRD (v4)](decisions/evalplus-over-bird.md) | Adopted (result pending) |
| [v4 Two-Part Calibration Gate](decisions/v4-two-part-calibration-gate.md) | Implemented |
| [v3: Prove the Claims](decisions/v3-prove-the-claims.md) | Implemented (both claims returned null/negative) |
| [v4: Pivot to Active Search](decisions/pivot-to-active-search-v4.md) | Adopted (result pending) |
| [Adopt a Documented Benchmark](decisions/adopt-documented-benchmark.md) | Adopted (result pending) |
| [Watchdog Layer Deferred to v5+](decisions/watchdog-layer-deferred.md) | Deferred |
| [Refuted v4 Angles](decisions/refuted-v4-angles.md) | Rejected |
| [Quantum: Keep Binary, Add Graded](decisions/quantum-keep-binary-add-graded.md) | Rejected (quantum) / Adopted-direction (classical graded) |
| [v5: Calibrated Non-Binary Verdict (SMC)](decisions/v5-calibrated-verdict.md) | Shipped |
| [JEPA / World-Model: Framing Kept, Net Parked](decisions/jepa-world-model-parked.md) | Decided (framing kept, learned net parked) |
| [v6 — Deepen the Calibrated Verdict](decisions/v6-deepen-calibrated-verdict.md) | Deepen v5 — possibility/necessity pair + first-class ABSTAIN + CE-replay + kill-on-timeout differential; not a learned net; v7 = GO generator-in-the-loop. |
| [v7 — Generator-in-the-Loop RSI](decisions/v7-generator-in-the-loop-rsi.md) | The real generator-in-the-loop experiment (A0/A1/A2 + ablations); Haiku-4.5 primary (rev.3); Phase B built, Phase C pending. IN PROGRESS. |

### Findings

Notable empirical results, insights, and recurring gotchas.

| Page | Severity |
|------|----------|
| [MVP M2 Held-Out Trajectory Flat](findings/mvp-m2-flat-saturation.md) | Result |
| [MVP 'Verifier > Oracle' is the Static Rung](findings/mvp-claim2-static-rung.md) | Insight |
| [MVP Falsify Stalls at Coarse Rung-1](findings/mvp-coarse-gradient-rung1.md) | Insight |
| [MVP Depth Tested Outside Validity](findings/mvp-depth-outside-validity.md) | Insight |
| [Four MVP Bugs Found Only by Running](findings/mvp-bugs-found-by-running.md) | Insight |
| [The Hollow Offline Prototype](findings/hollow-offline-prototype.md) | Insight |
| [v2 Convergence Degenerate (0/0)](findings/v2-convergence-degenerate.md) | Insight |
| [v2 Signal Weak / One-Trial-Deep](findings/v2-weak-one-trial-signal.md) | Result |
| [v3 Claim-1 (Depth>Breadth) Null](findings/v3-claim1-null.md) | Result (pre-registered negative) |
| [v3 Claim-2 (RSI Real) Flat/Negative](findings/v3-claim2-flat-null.md) | Result (pre-registered negative) |
| [v3 Gate-0 Survivor Diagnostic](findings/v3-survivor-diagnostic.md) | Insight |
| [v3 Root Cause: The Verifier Is Passive](findings/v3-root-cause-passive.md) | Insight |
| [v3 Verdicts Hold Under Adversarial Re-Check](findings/v3-verdicts-hold-adversarial.md) | Insight |
| [EvalPlus MBPP+ Saturated for Haiku](findings/evalplus-mbpp-saturated.md) | Result |
| [v4 Directed-vs-Passive Smoke Null](findings/v4-ab-smoke-null.md) | Result (smoke — wiring-validation) |
| [v5 Calibrated Verdict Breaks the Flat-Aggregate Wall](findings/v5-calibrated-verdict-breaks-wall.md) | Result (positive — headline) |
| [v5 No-Timeout Limit on Open-Ended D](findings/v5-no-timeout-open-ended-d.md) | Limitation |
| [csvnorm open-ended-D witness — Brier, not AUC](findings/v6-csvnorm-witness-brier.md) | csvnorm open-ended-D witness: now runnable (kill-on-timeout); budget-response by Brier (35×), AUC inconclusive-by-construction on a bimodal mutant population. |
| [Cross-mutant CE-replay — NULL](findings/v6-ce-replay-null.md) | Cross-mutant CE-replay A/B = NULL (0 transfer); confirms v4 mutant-specificity. |
| [BIRD Gold-SQL Noise](findings/bird-gold-sql-noise.md) | Blocker |
| [V7 Benchmark Selection — Headroom + Differential Fit](findings/v7-benchmark-selection.md) | Insight (methodology, v7 in-flight) |
| [Engineering Gotchas](findings/engineering-gotchas.md) | Gotcha |

### Architecture

- [Architecture Overview](architecture.md) — the map: CEGIS data-flow, the independence ladder inside `falsify`, the mutation-score fitness loop, task parameterization, and where the LLM is (and is not), with mermaid diagrams.

---

## Project storyline

Three milestones tested [two falsifiable claims](decisions/two-falsifiable-success-criteria.md) and
returned **nulls**, each adversarially re-checked rather than spun. v4 is the active-search response
and is still in-flight.

- **MVP — flat.** The M2 held-out mutation curve was **flat**
  ([MVP M2 flat](findings/mvp-m2-flat-saturation.md)); the apparent "verifier > oracle" win turned
  out to be the *static* rung, not RSI ([MVP static rung](findings/mvp-claim2-static-rung.md)).
- **v2 — degenerate convergence.** The gradient-granularity A/B showed weak directional signal but
  convergence was **degenerate (0/0)**, so the literal iteration-count question stayed open
  ([v2 convergence degenerate](findings/v2-convergence-degenerate.md),
  [v2 weak signal](findings/v2-weak-one-trial-signal.md)).
- **v3 — both claims NULL, root cause = passive verifier.** Powered up, depth-beats-breadth came
  back **null** ([v3 claim-1 null](findings/v3-claim1-null.md)) and RSI **flat/negative**
  ([v3 claim-2 flat](findings/v3-claim2-flat-null.md)); the verdicts
  [held under adversarial re-check](findings/v3-verdicts-hold-adversarial.md). The unifying
  diagnosis: the verifier was **[passive](findings/v3-root-cause-passive.md)** — it banked only the
  CEs the oracle/properties happened to surface.
- **v4 — active-search pivot; benchmark escalated; result pending.** The response is to make the
  verifier **[actively search](decisions/pivot-to-active-search-v4.md)** for surviving-mutant
  inputs. Calibration found the adopted benchmark **saturated** for Haiku
  ([EvalPlus MBPP+ saturated](findings/evalplus-mbpp-saturated.md)), forcing an
  [escalation off hand-rolled tasks](decisions/adopt-documented-benchmark.md). The only v4
  experiment so far is a 2-problem smoke A/B that returned **null**
  ([v4 smoke null](findings/v4-ab-smoke-null.md)).
- **v5 — calibrated verdict; the wall breaks.** v5 attacked the *measurement*, not the search: a
  [calibrated, non-binary verdict](concepts/calibrated-confidence-verdict.md) (Bayesian Beta-Binomial
  `conf_correct` + a Clopper–Pearson guaranteed bound + SPRT, execution as the sole arbiter). The
  [calibration gate PASSed](findings/v5-calibrated-verdict-breaks-wall.md) (coverage 0.971) and the
  verdict is strongly discriminative (AUC 0.985→1.0, Brier 3.7×) where the binary mutation-score had
  been flat; directed search adds a statistically-robust per-budget bug-detection edge (p=5e-8) on
  rare-edge bugs. The one honest NULL is the pre-registered *smoothness-rise* (an AUC-ceiling
  artifact). The JEPA/world-model *framing* is kept while a learned net was
  [parked on evidence](decisions/jepa-world-model-parked.md). Open: the un-ceilinged
  [open-ended-`D` witness](findings/v5-no-timeout-open-ended-d.md) awaits a timeout fix, and no
  worst-case necessity certificate exists without formal methods.

---

!!! warning "Status & caveats"
    **v5 is the first robust positive** (calibration gate PASS; discrimination AUC 0.985→1.0;
    directed-search efficiency p=5e-8 over 207 paired trials) — **but every v5 number is calibrated
    *relative to the input distribution `D`*, not a worst-case correctness proof**, and rests on a
    single model (Haiku-4.5) over EvalPlus + mutants. The earlier MVP–v4 milestones are
    first-measurement **low-N** (MVP N=5, v2 N=4, v3 N=12, v4 smoke N=2), 1–2 tasks — **directional,
    not robust**. The project's null/negative results — and v5's one honest NULL (the smoothness-rise
    ceiling artifact) — are **pre-registered** and **adversarially re-checked**, reported plainly as
    the hallmark they are, not spun. Each findings page carries the standing low-N note.

---

## Ingest log

**2026-06-23 — v6 integrated.**  Deepened the calibrated verdict: 1 decision ([v6 deepen](decisions/v6-deepen-calibrated-verdict.md)), 2 findings ([csvnorm Brier-witness](findings/v6-csvnorm-witness-brier.md), [CE-replay NULL](findings/v6-ce-replay-null.md)); updated [Calibrated Verdict](components/calibrated-verdict.md) (kill-on-timeout differential + possibility/necessity + first-class ABSTAIN), [Binary vs Graded Verdict](concepts/verdict-binary-vs-graded.md) (abstention now shipped), [v5 no-timeout limit](findings/v5-no-timeout-open-ended-d.md) (resolved), + engineering-gotchas #7. The open-ended-D witness is now runnable; budget-response is witnessed by Brier (35×), AUC is inconclusive-by-construction on bimodal mutant populations; CE-replay A/B = NULL (confirms v4 mutant-specificity). 87 pages total.

**2026-06-23 — v5 integrated.** Added the calibrated non-binary verdict (SMC): 1 component
([Calibrated Verdict](components/calibrated-verdict.md)), 1 concept
([Calibrated Confidence Verdict](concepts/calibrated-confidence-verdict.md)), 2 decisions
([v5](decisions/v5-calibrated-verdict.md), [JEPA parked](decisions/jepa-world-model-parked.md)),
2 findings ([wall broken](findings/v5-calibrated-verdict-breaks-wall.md),
[no-timeout limit](findings/v5-no-timeout-open-ended-d.md)); updated
[Binary vs Graded Verdict](concepts/verdict-binary-vs-graded.md) — the recommended graded verdict is
now **shipped**. `master` merged `build/v5`; the flat-aggregate wall is broken (gate PASS; AUC
0.985→1.0). 87 pages total.

**2026-06-22 — corpus ingested, wiki integrated.**

- **Corpus.** The authoritative spec (`uploads/rsi-verifier-final-spec.md`,
  `uploads/NOTE-autoverify-grounded-oracle.md`); the actual engine code (`verifier/*.py`,
  `verifier/tasks/`, `task/`); verified empirical runs (`runs/` — `REPORT.md`, `results*.json`,
  `v2/`, `v3/`, `v4/`); the design/plan/spec docs under `docs/superpowers/`; the git log; the
  durable memory index; and the quantum/graded-verdict report (basis of
  [Binary vs Graded Verdict](concepts/verdict-binary-vs-graded.md) and
  [Quantum: Keep Binary, Add Graded](decisions/quantum-keep-binary-add-graded.md)).
- **Pages created.** 17 components, 19 concepts, 22 decisions, 17 findings, plus
  [Architecture Overview](architecture.md), this home page, and the [Tag index](tags.md).
- **Authority model.** *Verified results + code + git win for "current state."* A plan says what was
  **intended**; the code plus a passing run say what is **true**. Load-bearing claims cite **source
  files**, re-checked at write time; design/plan docs explain the **why** but do not establish
  current state; the stale root-`CLAUDE.md` "no application code exists yet" line is corrected —
  the engine exists.
