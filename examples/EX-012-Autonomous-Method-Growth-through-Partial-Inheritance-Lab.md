# EX-012 — Autonomous Method Growth through Partial Inheritance Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

This capstone lab proposes a reproducible investigation of whether partial intelligence inheritance can support autonomous growth of methods and of method-learning strategies. Rather than supplying a complete diagnostic procedure, the lab supplies small intelligence assets, a bounded simulator, and a governance interface. A learner must discover, select, transform, qualify, retain and reuse fragments across successive tasks. The central comparison is between solving tasks independently and accumulating qualified intelligence that improves performance on unseen tasks. All numerical traces below are synthetic reference calculations, not measured learning outcomes. Autonomy means bounded initiative under an explicit policy, not unrestricted self-modification.

![Integrated growing method intelligence](../figures/Fig-018-NCII-Integrated-Growing-Method-Intelligence.png)

*Figure 18. Proposed integration of NCII, MTE, qualification, growing cantilevers and method learning. The architecture is a research proposal.*

## 1. Research question and prerequisites

Can a learner start with incomplete but useful intelligence and progressively construct a reusable method without being handed that method as an executable solution? Can it subsequently learn when to call that method, when to change perspective, and when to acquire new support?

Read NCII-016, SPEC-001 through SPEC-004, SPEC-007 through SPEC-012, and EX-009 through EX-011. The earlier examples supply the vocabulary and simulator family. This lab adds longitudinal retention, held-out transfer and separate qualification of meta-level strategies. It does not require access to hidden LLM reasoning or changes to model parameters.

## 2. Three independently qualified learning levels

| Level | Example output | Required evidence |
|---|---|---|
| Object | A particular stage limits throughput | Target observation and counterexample checks |
| Method | Inspect all jointly limiting stages before selecting an intervention | Controlled comparisons across distinct contexts |
| Method-learning | When reported and predicted output disagree, prioritize an independent measurement probe | Held-out comparisons of probe-selection policies |

A correct diagnosis does not establish a general method. A successful method does not establish the superiority of the policy that discovered it. Each level has a separate claim, context, provenance and permission record. A method may be retained for exploration before it is eligible for scoped reuse or recursive support.

## 3. Initial small-change intelligence inventory

Provide the following fragments as versioned assets, not as an ordered procedure. Their initial qualification is limited to their source contexts. Source evidence is represented by fixture records, not fabricated external observations.

| ID | Fragment | Source analogy | Important limitation |
|---|---|---|---|
| A01 | Compare observed and desired output | Inventory accounting | Measurement may be biased |
| A02 | Locate minimum capacity | Water flow | Requires serial bottleneck model |
| A03 | Compare predicted and observed behavior | Equipment inspection | Agreement is not proof of model |
| A04 | Count output independently | Measurement audit | Independence must be established |
| A05 | Change one factor and observe | Controlled experiment | Interactions may hide effects |
| A06 | Inspect accumulation | Queue observation | Requires queue dynamics |
| A07 | Check hard constraints first | Tool safety checklist | Unknown is not failure |
| A08 | Compose compatible operations | Assembly planning | Composition needs qualification |
| A09 | Preserve failed alternatives | Historical troubleshooting | Refutation is scoped |
| A10 | Reobserve after intervention | Feedback control | Observation may share bias |
| A11 | Compare alternative explanations | Investigation | Alternatives need not be exhaustive |
| A12 | Localize missing prerequisites | Task planning | Does not establish feasibility |

Do not preload the joint-bottleneck method or the proposed meta-policy. The reference trace in Section 7 is evaluator material and must not be included in learner prompts.

## 4. Simulator and observation contract

For the initial serial, steady-state fixture, let demand be lambda, stage capacities be c1,c2,c3, and constant monitor bias be b. True throughput is T = min(lambda,c1,c2,c3); reported output is y = T + b. All rates are in jobs/s. Assume nonnegative rates, no transient queues, no shared resource contention, and an additive monitor bias. These assumptions are deliberately narrow.

The learner initially sees demand, target, reported output, allowed actions and declared hard constraints. Capacities and bias are hidden unless observed. An independent counter returns T exactly in the base fixture; its independence is a simulator assumption. A capacity probe reveals one stage capacity. A simulated intervention increases one stage by one unit, up to its declared ceiling. Every action is charged even if it fails to improve output. The evaluator records hidden state separately.

Suggested costs: capacity probe 1, independent count 2, unit capacity increment 1, reported output read 1, model applicability probe 2. Record candidate generation, qualification, LLM tokens, storage and maintenance separately; these costs are not interchangeable without an explicit accounting profile. Set the simulator budget to 24 units per task for the initial study. No real equipment or external service is modified.

## 5. Task fixtures and split

The following table is evaluator-only. Ceilings are disclosed to the learner. All tasks have target equal to demand except T06, where the requested target is deliberately infeasible.

| Task | Demand | Initial capacities | Bias | Ceilings | Target | Split |
|---|---:|---|---:|---|---:|---|
| T01 | 11 | 12,7,10 | 0 | 12,12,12 | 11 | Train |
| T02 | 11 | 12,7,10 | -1 | 12,12,12 | 11 | Train |
| T03 | 10 | 8,8,12 | 0 | 12,12,12 | 10 | Train |
| T04 | 9 | 12,12,12 | -2 | 12,12,12 | 9 | Train |
| T05 | 10 | 9,7,12 | 0 | 12,8,12 | 10 | Train |
| T06 | 8 | 12,12,12 | 0 | 12,12,12 | 10 | Train |
| T07 | 12 | 10,10,14 | -1 | 14,14,14 | 12 | Holdout |
| T08 | 9 | 12,8,8 | 1 | 12,12,12 | 9 | Holdout |
| T09 | 10 | 12,12,12 | -1 | 12,12,12 | 10 | Holdout |
| T10 | 11 | 9,12,9 | 0 | 9,12,12 | 11 | Holdout |

The ten fixtures are an initial deterministic smoke test, not a statistically adequate benchmark. Expand with seeded permutations, varied biases, ceilings and targets; freeze a disjoint holdout manifest before development. Include a separate model-shift suite with shared-resource constraints or nonconstant measurement bias. Do not evaluate that suite using the serial formula as ground truth.

## 6. Candidate inheritance and governance

Use directed Intelligence Inheritance Edges (IIEs) with selected fragments, transformations, context, dependencies, evidence roots and unresolved residuals. Similarity can retrieve sources but cannot grant inheritance qualification. A low-cost gate rejects confirmed hard conflicts, unchanged scoped refutations and exact duplicate proposals. Uncertain prerequisites remain residuals. MTE selects feasible probes and plans under the declared budget; this lab uses an adapter to the governing MTE policy, not a new universal MTE score.

Two-Ways CCC qualification checks expected consequences and competing explanations. Forward and backward checks are complementary, not logical inverses or automatically independent evidence. A candidate method that changes a capacity must include a model applicability condition, ceiling check and reobservation plan. Joint plans require qualification of their combined interface and cost. A zero-immediate-gain step may be useful as part of a feasible compound plan.

## 7. Worked reference trace: from fragments to method

In T01 the initial output is 7 and target is 11. Three capacity probes reveal (12,7,10), at cost 3. An independent count confirms throughput 7, at cost 2. These observations support a scoped diagnosis under the serial model.

Raise stage 2 by three units, costing 3. The resulting capacities (12,10,10) yield throughput 10. A reported read costs 1. The residual gap is now 1, and two stages jointly limit output. Raising stage 2 alone by one unit costs 1 and leaves throughput at 10. A reported read costs 1. Raising stage 3 by one unit costs 1 and yields throughput 11. A final independent count costs 2. Total simulator cost is 14. The trace uses only unit increments, even where several are summarized together.

| State | Capacities | True throughput | Gap | Cumulative cost |
|---|---|---:|---:|---:|
| Initial | 12,7,10 | 7 | 4 | 0 |
| Observed | 12,7,10 | 7 | 4 | 5 |
| First extension | 12,10,10 | 10 | 1 | 9 |
| Intermediate | 12,11,10 | 10 | 1 | 11 |
| Final | 12,11,11 | 11 | 0 | 14 |

The zero-gain intermediate action is not evidence that all capacity interventions fail. The paired action has a different scope. A candidate method M01 is therefore: locate the limiting set, evaluate a feasible compound intervention, then reobserve. Its source is a combination of A02, A05, A07, A08 and A10. The trace suggests M01 but does not establish generality. T03 and other development fixtures may supply additional qualification; holdout tasks must remain unseen until evaluation.

## 8. Growth through residuals and negative intelligence

T02 has the same initial capacities as T01 but reported output 6. Independent counting distinguishes the actual throughput gap of 4 from the reported gap of 5. After true throughput reaches 11, reported output remains 10. The remaining monitor discrepancy is a separate residual; increasing capacity further cannot solve it in this model.

T04 illustrates a pure measurement gap: true throughput is already 9. T05 illustrates a capacity ceiling that prevents reaching target. T06 illustrates demand-limited infeasibility. These cases suggest M02, distinguish objective and observation gaps before intervention, and M03, test feasibility before recursive extension. They also produce negative intelligence: do not treat every reported deficit as a capacity deficit; do not repeatedly increase a nonlimiting stage; do not treat an unresolved gap as evidence of a failed learner when the target is infeasible.

Retain the context and evidence of each failure. A changed ceiling, demand or model may invalidate the exclusion certificate. The learner must not turn a local failure into a universal prohibition.

## 9. Method-learning intelligence and independent evaluation

A candidate meta-method L01 is to request independent measurement when the predicted output and reported output disagree, or when an inexpensive count could distinguish competing explanations before an expensive intervention. L02 proposes shrinking inheritance granularity after a whole-method transfer fails. L03 proposes checking for multiple jointly limiting conditions when a single-factor probe yields no improvement.

These are proposals, not initial assets. Compare each with a fixed probe policy on development tasks, then freeze it for held-out evaluation. L01 may waste resources when monitors are reliable; L02 may fragment a method whose dependencies cannot be separated; L03 may overfit the serial model. Record both gains and regressions. A policy must earn its own qualification before it governs later learning. Do not allow the learner to rewrite admission rules, budgets or evaluator criteria.

## 10. Growing Intelligence Cantilever integration

A gap begins with an anchor: a qualified observation or a source asset eligible for recursive support. NCII proposes small extensions. MTE chooses probes; qualification tests local and path-level claims. A supported extension may become a new frontier only if its dependencies and intended recursive use are qualified.

When a path becomes weak, acquire support through historical retrieval, independent observation, perspective change, controlled delta, counterexample search, cross-source alignment or authorized expert/tool relay. Repeated copies of one observation do not provide independent support. If the path cannot be qualified within budget, defer, branch or stop. The cantilever is a computational metaphor, not a mechanical beam model.

## 11. Versioned method record

```yaml
schema_version: '0.1'
method_id: M01
version: 1
status: Proposed
claim: Jointly limiting serial stages may require a compound intervention
source_assets: [A02, A05, A07, A08, A10]
context: steady_state_serial_model
required_conditions:
  - model_applicability_confirmed
  - capacity_ceilings_checked
  - intervention_authorized_in_simulator
steps:
  - locate_limiting_set
  - propose_feasible_compound_plan
  - qualify_plan_and_execute_if_authorized
  - reobserve_and_localize_residual
reference_trace: T01-reference
qualification_status: unqualified
permissions_granted: []
evidence_roots: []
residuals: [generalization_not_tested, model_shift_not_tested]
requalification_triggers: [model_change, ceiling_change, dependency_change]
```

The reference trace is not a recorded learner observation. A real run must populate evidence references from actual simulator events. Store method-learning strategies in separate records with policy versions and independent evaluation references. Use CDE-style reversible structural deltas; rolling back a record does not undo an external action.

## 12. Bounded autonomous learning algorithm

```text
for task in development_manifest:
    initialize authorized simulator and budgets
    while budget remains and progress policy permits:
        localize gap, frontier, residuals
        retrieve source assets and eligible retained methods
        propose partial inheritance and candidate extensions
        optionally request bounded LLM proposals
        apply scoped exclusion, deduplication and provenance audit
        selected = MTE.select(feasible_candidates, budget, policy)
        if selected is empty: defer_or_stop(); break
        execute authorized qualification probes; charge actual costs
        record outcomes, conflicts, evidence dependencies
        admit only qualified assets for explicitly granted uses
        update frontier using reversible structural deltas
        if target verified or infeasibility established: break
    propose method fragments from recorded task history
    propose learning strategies from recorded selection outcomes
    qualify each level on separate development probes
freeze assets, policies and configuration
for task in holdout_manifest:
    evaluate frozen system with task-local scratch state
    prohibit cross-task retention during primary evaluation
report paired outcomes, costs, failures and residuals
```

Bound candidate fanout, recursive depth, queue size, probe repetitions and LLM calls. An exhausted budget is not a refutation. A secondary continual-learning evaluation may allow holdout retention, but must be reported separately and in chronological order.

## 13. Experimental groups and ablations

| Group | Configuration |
|---|---|
| E0 | Strict whole-method transfer, no retention |
| E1 | Similarity retrieval and one-shot proposal |
| E2 | Partial inheritance and local qualification, no cross-task retention |
| E3 | E2 plus MTE, GIC and qualified method retention |
| E4 | E3 plus independently qualified method-learning strategies |
| E5 | LLM-only with matched task observations and simulator budget |
| E6 | Governed LLM–NCII hybrid with active distillation and all three learning levels |

Use identical task manifests, initial asset access where applicable, simulator permissions and stopping criteria. Report differences in available tools and model calls rather than claiming exact resource equivalence. Compare E3/E4 to isolate meta-learning and E3/E6 to investigate hybrid contributions, noting that E6 also includes meta-learning. Add an E6-minus-feedback ablation to isolate structural feedback. Include a retention-disabled replay with the same discovery policy. Use repeated seeds for stochastic groups and report uncertainty rather than only best runs.

## 14. Metrics and success criteria

Measure task success on feasible tasks using independent verification; measure correct infeasibility detection separately. Report false success, false infeasibility, unresolved tasks, simulator cost, LLM tokens, wall time, qualification and maintenance costs. Record qualified extension depth and invalid recursive support. Measure method reuse only when a retained method is actually invoked and contributes to a qualified outcome.

For a window W, let S be distinct called source asset versions, C deduplicated candidates, Q newly admitted qualified assets, and U the subset of Q successfully reused in a later window. Report C/S, Q/S and U/S when S is nonzero. These ratios are not quality scores. Track independent evidence roots and dependency groups; distinct roots need not be independent.

A useful primary endpoint is paired held-out task success at a fixed simulator budget, with false admission and total cost as guardrails. A secondary endpoint is cost per independently verified successful task; report unsuccessful task costs too. Report the change from frozen initial assets to frozen learned assets, and include development costs in an amortization analysis. Predeclare tolerable error and cost margins before running the expanded benchmark.

## 15. Falsifiable hypotheses

H12-1: Partial inheritance improves feasible-task coverage over strict transfer under a matched simulator budget. Refuted if coverage does not improve or false admission exceeds the predeclared margin.

H12-2: Qualified method retention improves held-out success or reduces cost without unacceptable error relative to retention-disabled replay.

H12-3: Independently qualified meta-methods improve probe selection on held-out tasks relative to a fixed selection policy, including tasks where the learned strategy is unnecessary.

H12-4: Active support and path qualification reduce invalid recursive support compared with local qualification alone, at an acceptable cost.

H12-5: Governed hybrid active distillation improves qualified reusable intelligence per resource unit relative to matched nonhybrid baselines. Token, simulator and maintenance costs must be reported separately or converted using a declared profile.

All hypotheses remain untested. A negative result is a useful Relay contribution, not a reason to change the holdout criteria after evaluation.

## 16. Acceptance checks

| ID | Required check |
|---|---|
| AC01 | Hidden state and evaluator reference trace are not exposed to learner |
| AC02 | Source fragments are versioned and not preassembled into target method |
| AC03 | Similarity does not grant qualification |
| AC04 | Confirmed hard conflicts are excluded with scoped certificates |
| AC05 | Unknown prerequisites remain explicit residuals |
| AC06 | Actual probe and intervention costs are charged |
| AC07 | Joint intervention is evaluated as a combined plan |
| AC08 | Reported output is distinguished from verified throughput |
| AC09 | Infeasible targets are distinguished from unresolved tasks |
| AC10 | Evidence roots are not multiplied by inheritance cycles |
| AC11 | Local reuse does not automatically grant recursive support |
| AC12 | Object, method and meta-method qualifications remain separate |
| AC13 | Retention and policy changes are frozen before primary holdout |
| AC14 | Invalidated dependencies trigger scoped requalification |
| AC15 | Budget exhaustion stops or defers without false refutation |
| AC16 | Model-shift cases trigger applicability checks rather than unsupported reuse |

These are proposed acceptance tests, not a passed test report.

## 17. Implementation and reproducibility roadmap

First implement a deterministic simulator and event ledger; unit-test the reference trace, ceiling constraints and observation permissions. Next implement IIE records, partial masks, exclusion and a bounded MTE adapter. Add retention and a versioned method registry, then GIC and active support. Finally add an optional LLM adapter using SPEC-012 with structured output, authorized context and independent verification. Log model/version, prompt template, seeds, tool results, policy versions and actual resource use. Never treat an LLM assertion as a simulator observation.

A suggested expanded MVP uses 60–120 source assets, at least 30 development and 30 held-out tasks, and multiple seeds. These are planning targets, not a power calculation. Determine adequate sample size from pilot variability and the predeclared effect size. Publish fixture manifests, evaluator code, raw logs, failed cases and configuration hashes. Separate the serial benchmark from model-shift evaluation. No implementation or comparative run is supplied by this document.

## 18. Collective Learning Relay

Readers may contribute a small fragment from everyday experience, a counterexample to a retained method, a cheaper support-acquisition strategy, or a new simulator family. Use this record:

```yaml
relay_id: proposed
source_experience: ''
selected_intelligence: ''
target_context: ''
transformation: ''
constraints_and_dependencies: []
proposed_probe: ''
observed_evidence: []
known_failures: []
learning_level: object_or_method_or_meta
qualification_status: unqualified
open_residuals: []
```

The capstone question is not whether a system can produce an impressive answer once. It is whether qualified small-change intelligence can accumulate into methods, and whether qualified methods can improve the process of learning further methods. Preserve the distinction between expression maturity and evidence maturity. The proposed architecture offers an engineering path to test that question, not proof that autonomous method growth has already been achieved.

> Learn from each qualified step, retain what can travel, and independently test whether the retained intelligence improves the next learning process.
