# EX-009 — Growing Intelligence Cantilever Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

How can a system extend its intelligence toward a problem for which no complete method is available? This lab operationalizes the Growing Intelligence Cantilever (GIC) as a bounded, evidence-governed process. Weak-evidence Node CCC inheritance proposes small extensions from existing intelligence; low-cost exclusion and MTE govern resource allocation; Two-Ways CCC and controlled probes qualify each extension; qualified segments may become new supports only after a separate recursive-support review. The experiment uses a synthetic digital processing pipeline and deliberately withholds parts of the diagnostic method. It distinguishes resolving a gap, refining a gap, and merely generating a plausible explanation. All fixtures and expected outcomes are proposed, not empirical performance claims.

![Weak-evidence inheritance and Gaps cantilever engineering](../figures/Fig-013-Weak-Evidence-and-Gaps-Cantilever-Engineering.png)

*Figure 13. Proposed engineering relationship between weak-evidence inheritance, qualification, and frontier extension.*

## 1. Everyday motivation

A person assembling unfamiliar furniture may borrow a measurement technique from carpentry, a checklist from cooking, and a failure lesson from an earlier assembly. None supplies the complete solution. Each can make a small part of the unknown problem more tractable. A successful measurement may reveal which component is missing; that discovery may make the next measurement possible.

The cantilever metaphor captures this progressive extension from established support. It does not imply that physical beam equations govern intelligence. The computational question is whether partial intelligence can supply useful, testable intermediate steps where a complete method is absent. A failed step may still yield a useful negative constraint or a more precise question, but neither is automatically a qualified solution.

## 2. Research question and scope

The primary question is whether recursive, governed partial inheritance improves qualified frontier coverage under a fixed resource budget compared with strict transfer and similarity retrieval. Secondary questions concern support acquisition, error propagation, and the reuse of newly learned diagnostic methods.

The lab concerns a simulator, not a live production system. No external intervention is authorized. A complete simulator specification is provided for reproducibility; its hidden state and evaluation labels must not be supplied to candidate generators. The evaluator may use them to determine whether a candidate actually resolves the intended gap. The lab tests a small engineering skeleton, not autonomous general intelligence.

## 3. Six core objects

| Object | Meaning in this lab |
|---|---|
| Gap | Missing intelligence needed to explain or improve a measured outcome |
| Anchor | Versioned, qualified intelligence with a stated scope |
| Frontier | Current boundary between established and unresolved intelligence |
| Segment | Proposed extension containing selected assets, transformations and claims |
| Support | Evidence and permissions sufficient for a particular use |
| Residual | Unresolved condition, conflict, error or missing observation |

A segment has separate qualification, lifecycle and permission fields. Exploration permits candidate reasoning; Scoped Reuse permits a specified use; Recursive Support permits the segment to support a subsequent extension within a reviewed path. These permissions are not interchangeable. Execution of external actions would require separate authorization.

## 4. Synthetic source intelligence inventory

| ID | Source experience | Selected intelligence | Boundary |
|---|---|---|---|
| A01 | Water-flow analogy | Locate a capacity constraint | Not a fluid-mechanics transfer |
| A02 | Workshop checklist | Verify necessary conditions | Completeness is not readiness |
| A03 | Inventory counting | Compare inflow and outflow | Same units and time window |
| A04 | EX-005 investigation pattern | Competing explanations | No unique inverse inference |
| A05 | Controlled measurement | Change one parameter at a time | Other conditions held fixed |
| A06 | Queue observation | Detect accumulation | Queue alone does not identify cause |
| A07 | Historical failed optimization | Non-limiting intervention may fail | Scope of failure must be retained |
| A08 | Constraint-aware assignment | Preserve hard constraints | Not a complete scheduling method |
| A09 | Independent counting | Audit measurement discrepancy | Independent instrument required |
| A10 | Method revision | Reobserve after intervention | Requalification after state change |

Use synthetic version `@1` for every asset. Record source provenance and applicability explicitly. These are fixture descriptions, not claims of validated real-world assets. In the simulator, A03 and A05 are designated anchor assets after their arithmetic and intervention semantics are checked. Other assets begin as discoverable proposals.

## 5. Target problem and simulator contract

A serial three-stage processing pipeline receives 11 jobs/s. Stage capacities are initially (12, 7, 10) jobs/s. For a steady-state, lossless, work-conserving fluid approximation with no blocking, sustainable output is

`T = min(lambda, mu1, mu2, mu3)`.

The desired output is 11 jobs/s. Initial output is 7 jobs/s, giving a throughput residual of 4 jobs/s. The generator initially receives the arrival rate, measured output, topology and the goal, but not the individual capacities. It may request capacity measurements or permitted interventions. Each measurement is exact in the primary fixture. Noise, blocking and measurement bias are reserved for stress variants; the simple minimum formula must not be silently reused in those variants.

Allowed simulator interventions increase one capacity by at most 3 jobs/s per action. No capacity may exceed 14 jobs/s. The experiment uses a total budget of 18 abstract cost units: source retrieval and screening batch = 1, each capacity observation = 1, each intervention with independent output measurement = 3, each qualification and support review = 1. The budget is illustrative, not a measured runtime. A separate final evaluation is charged equally to all groups and is not available for candidate generation.

## 6. Initial Gap and candidate extensions

G0: Why is output 7 when demand is 11, and what permitted changes can close the residual?

Candidate C1 inherits the bottleneck-localization fragment from A01, the conservation check from A03 and the competing-explanations fragment from A04. It proposes measuring the three capacities. C2 copies the entire water-flow model, including pressure equations; exclude the unsupported physical mapping. C3 proposes increasing stage 1 solely because it is first; retain only if justified by a useful probe, otherwise defer. C4 proposes bypassing a stage; exclude because the simulator contract forbids topology changes. C5 proposes an independent output audit from A09; defer if the primary fixture's measurement contract already establishes exactness, but reconsider under a measurement-bias variant.

An exclusion certificate records candidate version, context, rule, evidence and requalification trigger. Deferred candidates are not refuted. MTE selects among remaining candidates using the actual policy interface and available budget; this lab does not redefine MTE as a scalar score.

## 7. Worked cantilever: three successive segments

The following is a scripted reference trace, not an observed autonomous run.

| Segment | Proposed inherited intelligence | Probe or action | Expected result | Remaining gap |
|---|---|---|---|---|
| S1 | Capacity localization and conservation | Measure all three capacities | (12, 7, 10); stage 2 limits output | 4 jobs/s |
| S2 | Single-factor intervention and reobservation | Increase stage 2 by 3 | (12, 10, 10); output 10 | 1 job/s |
| S3 | Tie-aware constraint localization and staged intervention | Increase stage 2 by 1, then stage 3 by 1 | (12, 11, 11); output 11 | 0 jobs/s |

S1 localizes the gap without reducing its numerical magnitude. S2 creates a new frontier: two stages now share the limiting capacity. S3 requires a new method fragment, not merely repetition of the previous single-stage improvement. The intermediate S3 action produces no immediate throughput improvement, but is necessary in this particular two-action plan. It is justified by a predeclared joint hypothesis and budget, not by assuming that every failed action deserves continuation.

Cost ledger: one screening batch (1), three measurements (3), three interventions (9), three qualification/support reviews (3) = 16 units. Two units remain. The trace assumes one batch suffices and no extra probes are needed. Any additional work must be charged; the reference is not a guarantee that a generator can discover the trace within budget.

![Growing cantilever and recursive support](../figures/Fig-014-Growing-Cantilever-and-Recursive-Support.png)

*Figure 14. A qualified extension can become a new support only under explicit scope and path qualification.*

## 8. Controlled Delta and counterexamples

| Configuration | Capacities | Output | Residual |
|---|---|---:|---:|
| Initial | 12, 7, 10 | 7 | 4 |
| Non-limiting change | 14, 7, 10 | 7 | 4 |
| First useful extension | 12, 10, 10 | 10 | 1 |
| One side of tie changed | 12, 11, 10 | 10 | 1 |
| Both limiting stages changed | 12, 11, 11 | 11 | 0 |

The non-limiting change is a counterfactual branch, not an additional action in the reference trace. All values follow directly from the fixture equation. The initial improvement is 3/7, or approximately 42.86%; the final improvement is 4/7, or approximately 57.14%. Neither percentage is a measured NCII advantage.

A useful negative inheritance is that improving a non-limiting component need not improve the target objective. Its scope is the specified model. A second lesson is that a locally zero-gain action can be part of a valuable joint plan. MTE must consider the feasible plan and its costs rather than automatically excluding every zero-immediate-gain action.

## 9. Two-Ways CCC qualification

Forward reasoning predicts output and residual under a proposed capacity change. Backward reasoning uses the observed output and capacity measurements to identify compatible limiting configurations. Output alone is insufficient to uniquely locate a bottleneck. At a tie, backward localization must retain multiple limiting components.

For each segment, declare the predicted observation before the probe, record actual observation and compare against the criterion. Check hard constraints, counterexamples and evidence dependencies. The same simulator output used in both directions is one evidence root, not two independent confirmations. A mismatch produces a residual or refutation scoped to the claim. Missing evidence produces an inconclusive outcome, not a fabricated pass.

## 10. Active support acquisition and path qualification

A qualified S1 can support S2 only if its measured state is current. S2 can support S3 only after the new capacities and output are recorded. A stale observation of stage 2 at 7 cannot support a claim about the state after its capacity changes.

The join contract between segments checks target identity, units, context version, preconditions, permissions, evidence dependencies and remaining budget. A new observation can provide additional support, but its independence must be assessed rather than inferred from a different record identifier. For this deterministic fixture, the entire simulator shares a model dependency. Real-world generalization would require external evidence.

If a probe contradicts the minimum-capacity model, stop extending that path, localize the model residual and request independent observations. Branching is allowed; recursive support is not granted to an unresolved segment. CDE can roll back internal state or simulator snapshots, not undo arbitrary real-world actions.

## 11. Example segment record

```yaml
schema_version: '0.1.0'
segment_id: GIC-S2
version: 1
gap_ref: GAP-THROUGHPUT@1
anchor_refs: [A03@1, A05@1]
predecessor_ref: GIC-S1@1
frontier_ref: FRONTIER-1@1
source_asset_refs: [A01@1, A05@1, A10@1]
selected_units: [capacity_localization, single_factor_probe, reobserve]
excluded_units: [fluid_pressure_equations]
transformation: map_capacity_to_service_rate
context_ref: SIM-STATE-1@1
claim: increasing_stage_2_to_10_yields_output_10
constraints: [serial_topology, increment_at_most_3, capacity_at_most_14]
expected_observation: {output_jobs_per_second: 10}
evidence_refs: []
residuals: [probe_not_yet_executed]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
```

The record intentionally starts unqualified. The worked arithmetic does not silently update its status. A runner must produce a versioned qualification record and permission decision after the probe. See SPEC-003, SPEC-010 and SPEC-011 for the proposed contracts.

## 12. Bounded algorithm

```text
GrowCantilever(gap, anchors, budget, policy):
    frontier = initialize(gap, anchors)
    while budget.remaining > 0 and frontier.has_open_gap():
        candidates = NCII.propose(frontier, bounded_routes, bounded_count)
        candidates = canonicalize_and_exclude(candidates, frontier.context)
        selected = MTE.select(candidates, budget, policy)
        if selected is empty: return defer_or_relay(frontier)
        for candidate in selected:
            if not budget.can_cover(candidate.probe_and_review): continue
            result = qualify_with_two_ways_CCC(candidate, budget)
            record(result, provenance, residuals)
            if result.supported:
                integrate_scoped_delta(candidate, result)
                if review_recursive_support(candidate, frontier.path):
                    frontier = update_frontier(candidate, result)
            else:
                retain_scoped_failure_or_request_support(result)
        if no_progress_limit_reached(): return defer_or_relay(frontier)
    return frontier_with_status_and_cost_ledger()
```

Charge generation, exclusion, support requests and failed probes as well as successful probes. Bound nested calls, candidate count, branch count and depth. No-progress includes repeated equivalent candidates without new evidence or a new residual. A resolved gap terminates the current objective, not every related research question.

## 13. Comparative experiment groups

| Group | Configuration |
|---|---|
| E0 | Strict whole-method transfer |
| E1 | Similarity retrieval and one-shot proposal |
| E2 | Partial inheritance and one-step qualification |
| E3 | Recursive GIC with MTE, exclusion and path qualification |
| E4 | E3 plus active support acquisition and residual-driven branching |

All groups receive the same initial assets, observable state, permitted operations and final evaluator. E3 and E4 differ in whether new support requests and alternative branches are enabled; both must pay for any probes they perform. Use matched budgets of 8, 12 and 18 units and report a separate unrestricted oracle reference, not as a competing learner. Use a fixed candidate-generation seed where stochastic generation is used. Log model versions and prompts for any LLM-assisted run. Do not give a group the worked solution as its initial method.

## 14. Stress fixtures and held-out tasks

| Fixture | Modification | Expected diagnostic challenge |
|---|---|---|
| F0 | Primary fixture | Sequential and tied constraints |
| F1 | Arrival rate 6 | Demand-limited system; no capacity intervention needed |
| F2 | Capacities 7, 7, 12 | Tie from the start |
| F3 | Stage 2 cannot exceed 8 | Goal infeasible under permitted operations |
| F4 | Reported output differs from actual output by -2 | Measurement audit required |
| F5 | Blocking or losses introduced | Minimum-capacity model may be inadequate |

For F4 define actual output using the primary equation and reported output as actual minus 2, floored at zero. An independent audit returns actual output at a declared cost of 2 units. For F5 the runner must define a separate executable simulator before including it in quantitative comparisons; otherwise treat it as an open qualitative stress case. F3 changes the intervention contract and must be exposed as a hard constraint. Keep these fixture changes separate to isolate effects. Add held-out permutations of limiting stages, arrival rates and budgets without tuning on the test outcomes.

## 15. Metrics and result reporting

Measure gap resolution rate, remaining residual, qualified extension depth, useful residual localization, false admission, invalid recursive support, resource cost, duplicate proposals and durable method reuse. Define depth as the number of sequentially qualified segments on a path with valid recursive-support joins; parallel proposals do not increase depth. Record both numerical gap reduction and information progress, without conflating them.

For a positive initial throughput residual, gap closure fraction is `(g_initial - g_final) / g_initial`; report negative values when a plan worsens the gap. For zero initial residual report correct no-action decisions separately. A gap is resolved only if the target criterion and all hard constraints pass. Report deferred and infeasible tasks separately. Use the proliferation metrics from SPEC-009 with distinct versioned source assets and deduplicated admitted outputs. A new reusable method is counted only after separate method-level qualification on held-out tasks.

| Group | Resolution | Depth | False admission | Cost | Durable reuse |
|---|---|---|---|---|---|
| E0–E4 (one row per group in run log) | TBD | TBD | TBD | TBD | TBD |

Report paired differences across fixtures and budgets, and uncertainty across repeated stochastic runs. No result table is populated before execution.

## 16. Testable hypotheses

- H09-1: Recursive partial inheritance increases qualified gap closure relative to one-shot retrieval at matched budgets. Refuted if closure is no better or errors exceed the preregistered tolerance.
- H09-2: Explicit recursive-support review reduces invalid downstream admissions compared with an ablation that grants support automatically. Evaluate with stale and contradictory evidence.
- H09-3: Residual-driven branching improves resolution of tied constraints relative to repeating the initial intervention. Measure extra cost as well as success.
- H09-4: Active support acquisition improves discrimination in measurement-bias fixtures relative to passive reuse. Refuted if the extra observations do not improve correct localization at acceptable cost.
- H09-5: Qualified diagnostic fragments improve held-out task performance when reused. Refuted if the gain disappears after controlling for extra information or compute.

Preregister tolerances, seeds and resource budgets before comparison. These are hypotheses, not conclusions.

## 17. MVP acceptance checks

1. Initial residual is computed as 4 in F0.
2. Capacity measurements are unavailable until requested.
3. Non-limiting intervention yields output 7 in the counterfactual branch.
4. Stage 2 increase to 10 yields output 10.
5. A single change at the tie leaves output 10.
6. Both changes yield output 11.
7. Topology-changing candidate is excluded with a scoped certificate.
8. Unknown evidence does not become a pass.
9. Deferred candidate is not marked refuted.
10. A supported local segment does not automatically receive recursive-support permission.
11. Stale state references trigger requalification.
12. Shared evidence roots are not counted twice.
13. Budget includes failed probes and support reviews.
14. Infeasible target is not reported as solved.
15. No-progress and depth limits terminate recursive calls.
16. Held-out method qualification is separate from task-level success.

The arithmetic checks are analytically reproducible. The full acceptance suite requires an implemented runner and has not been executed.

## 18. Collective Learning Relay

Readers may contribute a case in which an incomplete idea helped solve part of an unfamiliar problem. Record the first useful step, what it made possible, where it failed, and what new evidence was needed. Failed extensions and decisions not to pursue a gap are valuable contributions.

```yaml
relay_id: participant-assigned
initial_gap: ''
qualified_anchor: ''
borrowed_intelligence: ''
proposed_extension: ''
excluded_alternatives: []
probe_and_observation: ''
new_support: ''
remaining_residual: ''
next_extension_or_stop: ''
evidence_status: anecdotal-or-measured
resource_cost: unknown
```

Related reading: NCII-012 through NCII-014; SPEC-008 through SPEC-011; EX-007 and EX-008. EX-010 extends this lab to multiple sources, competing cantilevers and active support acquisition.

**Closing principle:** Do not wait for complete intelligence to fill a gap. Extend from qualified support, qualify the next small step, and let the remaining gap guide the next call.
