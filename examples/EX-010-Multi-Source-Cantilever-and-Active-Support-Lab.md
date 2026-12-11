# EX-010 — Multi-Source Cantilever and Active Support Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

A growing intelligence cantilever need not extend from a single source. Different historical experiences, organizational planes, perspectives, and Brain Units may contribute complementary intelligence fragments to a common unresolved gap. This lab proposes a reproducible synthetic experiment in which multiple candidate cantilevers explore a processing-system diagnosis and improvement problem. It distinguishes complementary support from repeated evidence, local qualification from path qualification, and a promising join from an admissible join. Active support acquisition is treated as a learnable method rather than an unlimited search operation. Low-cost exclusion, MTE-governed selection, Two-Ways CCC qualification, and reversible structural updates constrain the exploration. All numerical fixtures are synthetic; the comparative experiments are proposed, not completed.

![Multi-source and multi-plane gap exploration](../figures/Fig-015-Multi-Source-and-Multi-Plane-Gap-Exploration.png)

*Figure 15. Proposed multi-source exploration and convergence of intelligence cantilevers. A join is a candidate until its conditions, evidence and path are qualified.*

## 1. Motivation: More Than One Way Across a Gap

A person trying to repair an unfamiliar process may borrow a measurement technique from one experience, a diagnostic question from another, and a constraint from a third. None of these experiences alone supplies the complete solution. Their combination may nevertheless reveal a useful next step.

NCII treats such small-change intelligence as selectable, transformable assets. A growing intelligence cantilever (GIC) extends from qualified support into an unresolved region. Several cantilevers can explore the same region without sharing identical assumptions or directions. Their convergence is not automatic: incompatible assumptions, duplicated evidence, or missing interfaces can make a seemingly attractive combination invalid.

The research question is whether governed multi-source exploration can resolve more gaps, or resolve them with less cost and distortion, than a comparable single-source strategy. This is a testable hypothesis, not a demonstrated advantage.

## 2. Learning Objectives and Prerequisites

The lab requires EX-009 and the candidate interfaces in SPEC-003, SPEC-007 through SPEC-011. A reader may perform the deterministic calculations with paper and pencil; a software implementation may use versioned records and a small simulator.

The participant should be able to distinguish a source asset, an evidence root, a support contract and a cantilever segment; construct multiple candidate paths; identify shared evidence; request a discriminating observation; qualify a join; and stop or branch when resources or constraints prevent further progress.

No live production system is needed. All interventions below operate only on a toy model. The lab does not grant authorization for physical or production changes.

## 3. Synthetic Target and Hidden State

A serial processing system receives 11 jobs/s. Its dashboard reports 6 jobs/s. The target is to establish actual sustainable throughput of at least 11 jobs/s while respecting a maximum capacity of 11 jobs/s at stages 2 and 3. Stage 1 has capacity 12 jobs/s. The learner initially knows only demand, dashboard output, and intervention limits; the evaluator holds the remaining state.

For the base fixture, capacities are (12, 7, 10), and the dashboard has an additive bias of -1 jobs/s. The simplified model is

```
T = min(lambda, mu1, mu2, mu3)
y = T + b
G = max(0, lambda - T)
```

Here T is actual throughput, y is dashboard output, b is measurement bias, and G is the actual throughput gap. Assume steady state, sufficient buffering, no loss, fixed service capacities and no other bottleneck. These assumptions are part of the fixture, not general laws of processing systems. The initial reported deficit is 5, whereas the actual gap is 4. A model that equates the two may make an incorrect intervention or stopping decision.

## 4. Source Intelligence Inventory

| ID | Source experience | Selected intelligence | Excluded or unresolved content |
|---|---|---|---|
| A01 | Water-flow bottleneck | Locate limiting capacity | Fluid pressure equations |
| A02 | Inventory accounting | Compare arrivals and completions | Physical inventory units |
| A03 | Instrument calibration | Compare independent reference and display | Instrument-specific calibration constants |
| A04 | Fault investigation | Maintain competing hypotheses | Assumption of unique cause |
| A05 | Controlled experiment | Change one factor and observe | Unbounded intervention permission |
| A06 | Historical failed optimization | A tied bottleneck may mask improvement | Historical numerical capacities |
| A07 | Constrained assignment | Reject infeasible configurations | Original assignment objective |
| A08 | Process planning | Compose compatible operations | Original execution sequence |
| A09 | Measurement audit | Track provenance and uncertainty | Assumed independence of all readings |
| A10 | Post-change verification | Reobserve after intervention | Automatic permanent qualification |
| A11 | Expert review | Identify missing model assumptions | Authority as proof |
| A12 | Residual analysis | Localize remaining deficit | Assumption that every gap is solvable |

These are proposed source fragments, not empirically qualified universal methods. The fixture grants scoped initial support for the elementary arithmetic and observation interfaces. Every transformed use must be evaluated in the target context.

## 5. Three Complementary Perspectives

P-FLOW represents capacities, arrivals and completions. P-MEASURE represents observations, instrument bias and evidence quality. P-PLAN represents interventions, dependencies, costs and feasibility. These are lab-local perspectives, not a replacement for the canonical Subject-SOS organization.

The same node may participate in several planes. A metric neighborhood can retrieve a similar process, a method differential tree can retrieve a reusable diagnostic operation, and a measurement registry can retrieve a calibration procedure. MES-style calling may propose additional sources. None of these retrieval routes establishes membership, inheritance qualification or evidence independence by itself.

A cross-plane mapping must retain the target role, units, version, conditions and provenance. A source's popularity or repeated appearance across planes is not additional independent evidence.

## 6. Five Multi-Source Exploration Patterns

| Pattern | Proposed operation | Example |
|---|---|---|
| Parallel | Explore alternatives under separate budgets | Capacity diagnosis versus measurement diagnosis |
| Opposing | Seek discriminating counterevidence | Actual deficit versus dashboard bias |
| Complementary | Combine distinct functional fragments | Diagnosis plus feasible intervention |
| Cross-plane | Map intelligence between organizational views | Measurement audit informs flow estimation |
| Cross-support | Acquire support for another path's residual | Independent counter supports throughput claim |

A path may remain useful even if it never joins another path. Opposing paths may both be partly correct, as in the base fixture. A forced single-cause explanation would miss the coexistence of a real capacity limitation and a biased dashboard.

## 7. Initial Cantilevers and Candidate Join

Cantilever C-FLOW starts from the observed deficit and borrows A01, A02 and A04. Its initial hypotheses include insufficient arrival, a stage capacity limitation, and an invalid flow model. It requests capacity observations.

Cantilever C-MEASURE borrows A03 and A09. It asks whether the reported output corresponds to actual completions. It requests an independently instrumented completion count. The reference counter is defined as exact in the base simulator; real counters would require uncertainty analysis.

Cantilever C-PLAN borrows A05 through A08. It can propose a feasible intervention only after the relevant capacities and objective are established. It must not interpret an unqualified dashboard reading as the target truth.

A candidate join combines the flow diagnosis, measurement audit and feasible intervention plan. Its output is a versioned target-specific method, not a universal processing-system optimization method.

## 8. Active Support Acquisition Registry

| Operation | Support request | Expected contribution |
|---|---|---|
| ASA-01 | Historical retrieval | Find comparable tied bottlenecks |
| ASA-02 | Active observation | Measure capacities and actual completions |
| ASA-03 | Perspective change | Reexpress reported deficit as measurement residual |
| ASA-04 | Controlled Delta | Test capacity intervention in simulator |
| ASA-05 | Counterexample search | Test demand-limited or coupled system |
| ASA-06 | Cross-source alignment | Check units, assumptions and evidence roots |
| ASA-07 | Expert or tool relay | Request missing model or instrument knowledge |

Every request records the residual it addresses, expected discrimination, cost, authorization, and stopping condition. MTE selects among admissible requests using the configured policy. This lab does not replace MTE with a scalar score. A failed request or exhausted budget produces an unresolved residual, not evidence that a hypothesis is false.

## 9. Deterministic Reference Trace

The following trace is a scripted oracle for implementation tests, not a result of autonomous method learning. Costs are arbitrary resource units, with total budget 20. Candidate generation and maintenance overhead are excluded from this small trace and must be included in comparative experiments.

| Step | Operation | Cost | Cumulative | Actual T | Display y | Actual gap |
|---|---|---:|---:|---:|---:|---:|
| 0 | Initial observation | 0 | 0 | 7 | 6 | 4 |
| 1 | Observe capacities | 4 | 4 | 7 | 6 | 4 |
| 2 | Independent completion count | 3 | 7 | 7 | 6 | 4 |
| 3 | Join diagnosis and plan; audit interfaces | 2 | 9 | 7 | 6 | 4 |
| 4 | Raise stage 2 from 7 to 10 | 4 | 13 | 10 | 9 | 1 |
| 5 | Raise stage 2 from 10 to 11 | 2 | 15 | 10 | 9 | 1 |
| 6 | Raise stage 3 from 10 to 11 | 3 | 18 | 11 | 10 | 0 |
| 7 | Independent post-change verification | 2 | 20 | 11 | 10 | 0 |

Steps 1 and 2 establish different aspects of the gap. Step 5 has no immediate throughput gain because stage 3 remains limiting. It is justified only as part of a feasible, selected compound plan. Step 7 confirms the actual target while preserving a dashboard residual of -1. The throughput gap is closed in the model; the measurement defect is not repaired.

The intermediate state at step 4 reveals a tied bottleneck. A06 suggests a candidate method for addressing it, but the simulator supplies the target-specific evidence. The historical source alone does not establish the actual capacities.

## 10. Join Contract and Versioned Representation

A join must check common target, compatible units and roles, dependency closure, consistent assumptions, feasible operation order, evidence provenance, intended permission and remaining budget. Local segment support is necessary but not sufficient for recursive path support.

```yaml
schema_version: '0.1.0'
join_id: J-001
version: 1
gap_ref: GAP-THROUGHPUT@1
input_paths: [C-FLOW@1, C-MEASURE@1, C-PLAN@1]
selected_assets: [A01@1, A03@1, A05@1, A06@1, A07@1]
perspectives: [P-FLOW, P-MEASURE, P-PLAN]
interface_contract:
  throughput_unit: jobs_per_second
  objective: actual_throughput_at_least_11
  stage2_max: 11
  stage3_max: 11
  assumptions_ref: SERIAL-MODEL@1
evidence_roots: [E-CAPACITY-01, E-REFERENCE-01, E-DASHBOARD-01]
residuals: [R-DASHBOARD-BIAS, R-POSTCHANGE-VERIFICATION]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
```

This is an illustrative candidate record at step 3 before join qualification. A subsequent immutable version records the checks and decision. The evidence identifiers refer to simulator observations, not external empirical evidence. A join that fails may be revised, deferred or branched without destroying its individually useful inputs.

## 11. Evidence Conservation and Independent Support

Suppose C-FLOW and C-PLAN both cite E-CAPACITY-01. C-MEASURE cites E-REFERENCE-01 and E-DASHBOARD-01. The union has three distinct roots, not four. Distinct roots are not necessarily statistically independent: two readings from one sensor may share bias. Record dependency groups and audit independence separately.

```
Roots(join) = union(Roots(path) for path in inputs) union DirectRoots(join)
```

A new explanation, paraphrase, LLM response or organizational link does not create a new observation root. The independent reference counter is a new support source only because the fixture explicitly defines a separate measurement mechanism. In a real implementation this independence claim itself needs evidence.

## 12. Cumulative Distortion and Support Renewal

For a numerical representation with a justified local Lipschitz bound L_i and local transformation error epsilon_i, a path may propagate an error bound as d_i <= L_i d_(i-1) + epsilon_i. This is not a universal semantic distance law.

For a synthetic sensitivity test, use d0 = 0.02, L = 1.2 and epsilon = 0.01. Three extensions give bounds 0.034, 0.0508 and 0.07096. With a proposed maximum of 0.06, the third extension cannot obtain recursive support on this bound alone. A new independently qualified reference may establish a fresh bound for a specified interface; it cannot erase errors elsewhere in the path. Without a justified bound, retain explicit semantic residuals instead of inventing numerical precision.

![Active support and rollback](../figures/Fig-016-Cantilever-Distortion-Active-Support-and-Rollback.png)

*Figure 16. Proposed distortion monitoring, active support acquisition and reversible structural revision.*

## 13. Bounded Exploration Algorithm

```text
Explore(gap, anchors, budget, policy):
    frontier = initialize_versioned_paths(gap, anchors)
    while budget.remaining > 0 and frontier.has_work():
        proposals = bounded_NCII_calls(frontier, budget)
        proposals += bounded_support_requests(frontier.residuals, budget)
        survivors = scoped_low_cost_exclusion_and_dedup(proposals)
        selected = MTE.select(survivors, policy, budget)
        if selected is empty: break
        for item in selected:
            if not authorized_and_affordable(item, budget): defer(item); continue
            result = probe_and_charge_actual_cost(item, budget)
            audit_evidence_dependencies(result)
            decision = TwoWaysCCC.qualify(result, item.intended_use)
            if decision.supports_requested_use:
                update_versioned_structure_with_CDE(item, decision)
            else:
                retain_scoped_residual_or_refutation(item, decision)
        joins = bounded_compatible_join_proposals(frontier)
        enqueue_for_same_governance(joins)
        refresh_gap_and_frontier()
        if target_verified() or no_progress_limit_reached(): break
    return qualified_assets, unresolved_residuals, deferred_work, cost_log
```

Charge generation, screening, joins and maintenance as well as probes in an implementation. Reserve budget before dispatch, cap branching and avoid identical repeated probes. A qualified local result does not automatically authorize recursive support or execution. CDE rollback revises digital state; it cannot undo an external action. This lab uses a reversible simulator only.

## 14. Stress Fixtures and Expected Boundaries

| Fixture | Change from base | Expected behavior under reference rules |
|---|---|---|
| F0 | Base state | Resolve throughput; retain display residual |
| F1 | Dashboard bias zero | Avoid unnecessary calibration action after audit |
| F2 | Stage 3 maximum 10 | Do not claim full gap closure; residual at least 1 |
| F3 | Both counters share the same bias | Mark independence unknown or failed; request alternative |
| F4 | Stage 2 and 3 initially both 7 | Test compound plan, not only immediate gain |
| F5 | Demand 6, capacities unchanged | No actual throughput gap; investigate display separately |
| F6 | Coupled capacities or blocking | Reject unsupported serial-model prediction; acquire model support |
| F7 | Source version invalidated after join | Localize dependencies and requalify affected paths |

F6 requires a separately specified simulator before numerical comparison. F3 requires an explicit dependency fixture. The table defines expected safety and reasoning behavior, not observed performance.

## 15. Comparative MVP Protocol

Use the same source inventory, hidden-state fixtures, allowed observation interfaces, final qualification criteria and resource accounting across groups. Prevent hidden-state leakage to candidate generators. Use budgets 10, 20 and 40 units, and fixed seeds for any randomized candidate order.

| Group | Configuration |
|---|---|
| E0 | Single-source, one-shot proposal |
| E1 | Single-source recursive GIC with MTE |
| E2 | Multi-source GIC with governed joins, no adaptive support requests |
| E3 | E2 plus active support acquisition and provenance audit |
| E4 | E3 plus cross-plane exploration and residual-driven revision |

All groups must obey hard constraints and final admission checks. Give each access to the same permissible probe primitives; vary the selection and composition policy rather than the evaluator. For E2 use a fixed observation schedule. Record ablations for join checks, evidence audit and active support; unsafe ablations run only in simulation and cannot admit real assets. Repeat across held-out variations of demand, capacities, bias and constraints. Report unresolved cases rather than dropping them.

## 16. Metrics and Falsifiable Hypotheses

Measure verified gap resolution rate, actual remaining gap, qualified extension depth, valid join rate, false join admission, evidence-root duplication, independent-support acquisition cost, total resource consumption, and reuse on held-out tasks. Separate objective progress from intelligence progress: a newly localized residual can be useful without reducing throughput deficit. Count such progress only against predeclared criteria. Report cost per resolved gap with unresolved runs included in aggregate cost; if no gaps resolve, mark the ratio undefined.

H10-1: multi-source governed joins improve verified gap coverage relative to single-source GIC at matched budget.

H10-2: active support acquisition reduces false causal attribution relative to a fixed observation schedule.

H10-3: provenance auditing reduces artificial evidence multiplication without eliminating genuinely complementary sources.

H10-4: path-level qualification reduces invalid recursive support relative to local-only qualification.

H10-5: cross-plane exploration improves held-out method reuse enough to justify its additional search and maintenance costs.

Any hypothesis may fail. Record paired differences, uncertainty across fixtures, and failure cases. Do not infer general superiority from the scripted base trace. Results for all groups remain TBD.

## 17. Acceptance Checks and Implementation Plan

1. Initial actual gap and reported deficit remain distinct.
2. Hidden capacities are not exposed before authorized observations.
3. Each path retains source and target versions.
4. Shared evidence roots are counted once.
5. Distinct roots do not automatically imply independence.
6. Incompatible units or assumptions block a join.
7. Missing dependencies produce residuals rather than fabricated values.
8. Hard capacity limits cannot be overridden by ranking.
9. MTE selection does not itself confer qualification.
10. Zero immediate gain can remain a candidate compound-plan step.
11. The base trace reaches actual throughput 11 at cost 20.
12. The dashboard residual survives throughput closure.
13. F2 cannot be declared fully resolved under the stated model.
14. Budget exhaustion preserves deferred work and unresolved gaps.
15. Source invalidation triggers scoped path requalification.
16. Digital rollback preserves historical evidence and does not claim external reversal.

Implement first a deterministic simulator and versioned event log; then a source registry, join checker and provenance resolver; then MTE adapter and bounded support scheduler; finally comparative runners and held-out reuse tests. Suggested initial scale is 12 assets, eight fixtures and three budgets, expanding to 30–60 assets and 20–30 gaps. These are design choices, not calibrated requirements. No comparative runner or acceptance suite has been executed for this document.

## 18. Collective Learning Relay

Readers can contribute examples of a problem solved by combining several incomplete experiences, including cases where the combination failed. A useful contribution identifies what each source supplied, what remained unknown, and what new observation changed the decision.

```yaml
relay_id: participant-assigned
gap: ''
source_fragments: []
exploration_paths: []
proposed_join: ''
shared_assumptions: []
conflicting_assumptions: []
evidence_roots: []
independence_limitations: []
active_support_request: ''
observed_outcome: ''
resource_cost: unknown
remaining_residuals: []
evidence_status: anecdotal-or-measured
```

Contributions may be everyday observations, controlled experiments, counterexamples or alternative algorithms. Keep personal and confidential data out of public relay records. Distinguish observed facts from interpretations and proposed methods.

Related repository texts: NCII-013, NCII-014, SPEC-007, SPEC-009, SPEC-010, SPEC-011, EX-005 and EX-009. The next lab, EX-011, explores LLM-assisted active distillation as another candidate source of intelligence fragments and support requests.

> Extend from qualified intelligence, seek independent support where the path becomes weak, and join complementary intelligence only when the combined structure earns its qualification.
