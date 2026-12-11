# SPEC-011 — Cantilever Extension and Active Support Algorithms

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## Abstract

This specification defines a bounded computational procedure for extending a Growing Intelligence Cantilever (GIC) across an identified intelligence gap. Rather than requiring a complete solution before exploration begins, the procedure discovers inheritable fragments, constructs candidate extensions, excludes infeasible alternatives, delegates selection to MTE, qualifies selected extensions, and establishes explicitly authorized support for subsequent growth. Active Support Acquisition (ASA) addresses missing evidence, cumulative transformation distortion and unresolved dependencies. Extension, branching, joining, deferral and termination are treated as legitimate competing actions. The specification builds on SPEC-001 through SPEC-010 and proposes implementation contracts, pseudocode, storage interfaces and acceptance tests. It is a research-stage design, not a report of demonstrated autonomous learning performance.

![Growing cantilever and recursive support](../figures/Fig-014-Growing-Cantilever-and-Recursive-Support.png)

*Figure 14. Proposed recursive extension architecture. Qualification of a segment does not automatically authorize its use as support for a subsequent segment.*

## 1. Scope and normative conventions

MUST denotes a required property of a conforming candidate implementation; SHOULD denotes a recommended default; MAY denotes an optional capability. These terms describe the proposed NCII interface, not an established SI standard.

The implementation MUST preserve the distinction between discovery, candidate construction, selection, qualification, integration and recursive-support authorization. It MUST NOT substitute a local similarity or utility score for MTE selection. Existing SI, CCC, Two-Ways CCC, MTE and CDE semantics remain external dependencies; adapters require compatibility verification.

The cantilever is an engineering abstraction for intelligence frontier expansion, not a physical beam model. Segment count is not a universal measure of intelligence distance.

## 2. Input state and extension objective

At iteration t, the state contains a versioned GIC snapshot, an active Gap, an Anchor, one or more Frontiers, Segments, Supports, Residuals, applicable Perspectives, remaining resource budgets and permission records (SPEC-010).

A gap MUST specify an intended use, target capability, observable success criteria, hard constraints and an evaluation procedure. An unknown target direction MAY be represented as a residual and explored before a concrete solution is selected.

Let K_t be the currently available intelligence state, F_t its selected frontier and G_t the active gap. The proposed update is:

```text
C_t = NCII(F_t, G_t, Perspectives, available_assets)
C'_t = Exclude(C_t, context, permissions)
A_t = Select_MTE(C'_t, remaining_budget)
D_t = Qualify(A_t, evidence, constraints)
K_(t+1) = Update(K_t, authorized_delta(D_t))
```

Update includes revision, invalidation and branching, not only addition. A failed extension MAY generate a negative intelligence asset, but that asset requires its own qualification and scope.

## 3. Extension primitive registry

| ID | Primitive | Candidate output | Principal guard |
|---|---|---|---|
| CE-01 | Upstream support localization | Earlier method, prerequisite or abstraction | Source applicability |
| CE-02 | Downstream direction discovery | Candidate consequence or next operation | Target constraints |
| CE-03 | Sibling borrowing | Local substitute or method fragment | Dependency closure |
| CE-04 | Cross-branch transfer | Remote complementary intelligence | Role mapping |
| CE-05 | Structural-pattern inheritance | Relation or Calling Path fragment | Path qualification |
| CE-06 | Granularity relay | Smaller or larger extension unit | No hidden prerequisite |
| CE-07 | Multi-source composition | Candidate combined segment | Join compatibility |
| CE-08 | Negative-intelligence inheritance | Exclusion, constraint or failure lesson | Refutation scope |

These operations are non-exclusive. SPEC-004 provides masks and transformation operators; SPEC-005 provides differential-tree discovery routes. Unorganized spaces MAY be searched through SPEC-006 networks or external retrieval adapters. MES-style cross-plane discovery MAY supply additional source candidates.

A candidate MUST identify its source versions, selected intelligence units, transformation plan, intended use, estimated resource demand, evidence dependencies and unresolved residuals. Candidate generation MUST be bounded even when recursive calls produce new candidates.

## 4. Competing frontier actions

The scheduler presents the following actions to MTE, subject to authorization and hard constraints:

| Action | Meaning |
|---|---|
| Extend | Probe a candidate segment at the current frontier |
| Branch | Explore a distinct method or direction without silently replacing the original |
| Join | Test compatibility of multiple frontier paths |
| AcquireSupport | Obtain additional evidence or complementary intelligence |
| Relay | Delegate a bounded residual to another capable unit or human |
| Defer | Preserve a candidate and its reactivation conditions |
| Stop | End this exploration episode with a recorded reason |

The system MUST distinguish a gap resolved under stated criteria from a gap abandoned, deferred or blocked by resources. No progress is guaranteed merely because a frontier exists. MTE MAY prefer acquiring support or stopping over further extension.

## 5. Active Support Acquisition primitives

| ID | Primitive | Expected output |
|---|---|---|
| ASA-01 | Historical Retrieval | Relevant source cases and provenance |
| ASA-02 | Active Observation | Newly collected target observations |
| ASA-03 | Perspective Change | Alternative representation and role alignment |
| ASA-04 | Controlled Delta Experiment | Observations under specified intervention and controls |
| ASA-05 | Counterexample Search | Refutation, competing explanation or boundary case |
| ASA-06 | Cross-Source Alignment | Compatible or conflicting support from other sources |
| ASA-07 | Expert or Tool Relay | Auditable external response and limitations |

Each request MUST specify which residual it addresses, what result would change the decision, required permissions, cost limit and stopping condition. External experiments MUST respect operational safety and authorization; simulation is the default for the initial MVP.

Perspective change and reinterpretation can yield new candidate intelligence without yielding new original evidence. An expert or LLM response MUST NOT be treated as independent empirical evidence merely because it is generated by another agent. New observations may also be correlated with existing observations; provenance and dependence are separately recorded.

## 6. Support selection and qualification

Support acquisition begins with residual localization. A missing parameter, incompatible role mapping, untested assumption, missing prerequisite or uncertain outcome calls for different support actions. RDI-style residual and directional interfaces MAY assist this localization.

The following local heuristic MAY be used to order support requests before MTE selection:

```text
priority = estimated_decision_relevance / max(estimated_cost, epsilon)
```

Relevance MUST be defined against the intended decision and recorded as an estimate. Unknown relevance or cost MUST remain explicit. Mandatory safety and authorization checks are not optional heuristic actions. This heuristic is not MTE and does not establish truth or permission.

Acquired support MUST be checked for applicability, version, provenance, dependence, conflicting evidence and its effect on the targeted residual. Unresolved residuals remain visible. A support request that fails to obtain useful evidence MUST NOT be marked as a successful qualification.

## 7. Recursive support and path qualification

A segment MAY be qualified for scoped reuse without being authorized as recursive support. The latter requires a separate decision for the proposed downstream use.

For each path, the qualifier MUST inspect adjacent input/output contracts, role mappings, carried constraints, transformation assumptions, evidence dependencies and cumulative residuals. Local segment success does not establish composition success. A path join requires a new compatibility and qualification record, including cross-branch conflicts.

Three support use classes are inherited from SPEC-010: Exploration, Scoped Reuse and Recursive Support. The permission record MUST identify the asset version, context, intended use, expiry or review conditions, and authority. Execution permissions remain separate.

![Cantilever distortion, active support and rollback](../figures/Fig-016-Cantilever-Distortion-Active-Support-and-Rollback.png)

*Figure 16. Proposed distortion monitoring and active support acquisition. Additional support can trigger requalification, revision or rollback rather than automatic confidence growth.*

## 8. Cumulative distortion and error bounds

Where a meaningful common metric exists, let d_i be an upper bound on deviation after transformation i, L_i a verified Lipschitz bound for the relevant transformation over its qualified domain, and epsilon_i a bound on local approximation error. Under these assumptions:

```text
d_i <= L_i * d_(i-1) + epsilon_i

d_n <= d_0 * product(L_i, i=1..n)
       + sum(epsilon_j * product(L_i, i=j+1..n), j=1..n)
```

The empty product equals one. These bounds require compatible metrics, domains and valid local error estimates; they are not general semantic error formulas. For example, with d_0=0.02, three transformations each having L=1.2 and epsilon=0.01 yield a bound of 0.07196. A hypothetical tolerance of 0.06 would block further recursive use pending requalification. This is an arithmetic illustration, not measured performance.

When numeric bounds cannot be justified, the implementation MUST retain typed semantic residuals, such as role ambiguity, lost constraints, missing causal assumptions or untested context changes. Unknown distortion MUST NOT be recorded as zero. New support can reduce uncertainty only through an explicit updated assessment; it does not erase earlier transformation history.

## 9. Minimum algorithm records

The following illustrative YAML references the core objects in SPEC-010 rather than duplicating them. Identifiers and resource units are synthetic.

```yaml
schema_version: '0.1.0'
episode_id: GIC-EP-001
snapshot_ref: GIC-001@3
gap_ref: GAP-001@1
frontier_ref: F-002@1
candidate:
  id: EXT-003@1
  action: Extend
  primitives: [CE-03, CE-06]
  source_asset_refs: [ALIGN-CHECK@2]
  mask_ref: MASK-003@1
  transformation_ref: TRANS-003@1
  iie_ref: IIE-003@1
  intended_use: simulated_alignment_diagnosis
  residual_refs: [RES-LOAD-001@1]
  estimated_cost_units: 4
support_request:
  id: ASA-REQ-001
  primitive: ASA-04
  residual_ref: RES-LOAD-001@1
  decision_question: Does the check remain valid under target load?
  expected_observation: alignment_error_under_controlled_load
  environment: simulation
  max_cost_units: 6
  authorization_ref: SIM-POLICY@1
  stop_condition: budget_or_probe_completion
  status: Proposed
  result_ref: null
selection_ref: null
qualification_ref: null
path_qualification_ref: null
recursive_support_permission_ref: null
lifecycle: Proposed
```

A result record MUST retain actual costs, outcome, raw evidence references, evidence dependency groups, residual changes and the next recommended action. Estimated and actual resource consumption MUST be distinguishable.

## 10. Bounded extension algorithm

```text
GrowCantilever(snapshot, policy, budget):
    while budget.has_capacity() and policy.episode_limit_not_reached():
        snapshot = refresh_and_check_versions(snapshot)
        if gap_success_criteria_qualified(snapshot):
            return record_outcome(ResolvedWithinScope)
        frontier = localize_frontier_and_residuals(snapshot)
        if frontier is absent:
            return record_outcome(Blocked)
        proposals = bounded_NCII_discovery(frontier, budget)
        proposals += bounded_support_and_other_actions(frontier, budget)
        feasible = low_cost_exclusion_and_dedup(proposals)
        action = MTE.select(feasible, budget.remaining, policy)
        if action is absent or action.kind in [Stop, Defer, Relay]:
            return record_action_and_outcome(action)
        reservation = reserve_resources(action, budget)
        if reservation fails:
            return record_outcome(DeferredBudget)
        result = execute_authorized_probe_or_acquisition(action, reservation)
        settle_actual_cost(reservation, result)
        assessment = qualify_two_ways(result, snapshot)
        audit_provenance_and_path(assessment)
        delta = construct_authorized_delta(assessment)
        snapshot = commit_if_versions_match(snapshot, delta)
        if no_meaningful_progress(snapshot, policy):
            return record_outcome(Stalled)
    return record_outcome(DeferredBudgetOrLimit)
```

All discovery, exclusion, selection, qualification and maintenance costs MUST be charged to the episode budget, not just external probes. Subcalls MUST have their own finite allocations drawn from the parent budget. A version conflict MUST cause a bounded refresh or deferral, never an unbounded retry. Support acquisition updates evidence and residuals; it does not automatically integrate a segment. Integration requires the applicable qualification and permission checks.

## 11. Branching, joining and progress

A branch MUST retain its parent snapshot and reason for divergence. A join MUST specify source frontiers, mapping of roles and interfaces, ordering constraints, conflicts, evidence overlap and a proposed combined use. The joined path remains a candidate until separately qualified.

Progress SHOULD be measured against gap-specific criteria: newly satisfied prerequisites, reduced blocking residuals, qualified extension depth, or newly demonstrated target capability. A longer path alone is not progress. Repeated candidate generation without a new residual resolution, useful evidence or changed context SHOULD trigger backpressure and a stall decision.

Alternative branches MAY remain valuable even when one branch succeeds. MTE governs whether their prospective value warrants further maintenance.

## 12. Provenance, invalidation and rollback

For every derived version d, the evidence roots are the union of its direct roots and the roots of its versioned parents. Repeated inheritance does not create new evidence roots. Version-level derivation dependencies MUST be acyclic even when the Node CCC inheritance graph contains cycles (SPEC-009).

If a source asset, support permission or qualification becomes invalid, affected segments and downstream paths MUST be localized through dependency links. Recursive-support permissions dependent on invalidated records MUST be suspended pending review. Unaffected branches SHOULD remain usable.

CDE-style deltas SHOULD record preconditions, inverse internal updates, affected versions and commit identifiers. Internal rollback cannot undo physical actions or erase historical observations. External effects require separately authorized compensation where feasible. Failed and superseded records remain auditable.

## 13. Synthetic engineering example

Consider a simulated conveyor alignment diagnosis gap. An existing cabinet alignment method supplies a geometric comparison fragment, but its fastening operation is incompatible with the conveyor. CE-03 and CE-06 select only the comparison fragment; SPEC-004 masks exclude the fastening operation and retain calibration prerequisites.

A candidate segment passes inexpensive interface checks. MTE selects a simulation probe. Forward qualification predicts an alignment observation; backward qualification considers sensor offset and load deformation as competing explanations. The first probe supports the geometric comparison only under unloaded conditions.

The segment receives Scoped Reuse permission for unloaded simulation, not Recursive Support for loaded operation. ASA-04 proposes a controlled load experiment; ASA-05 proposes a counterexample search. MTE selects an affordable experiment. If the observation exposes load-dependent error, the system may branch to a load-corrected comparison or defer until a suitable sensor model is available. If independently qualified support establishes the necessary loaded-use conditions, the new version may receive recursive-support authorization.

A second cantilever from sensor calibration may propose a join with the geometric comparison path. Their shared calibration data must not be counted twice. The combined diagnostic procedure requires path-level qualification. All outcomes in this example are hypothetical.

## 14. Service interfaces and SQL-friendly storage

Proposed service operations:

```text
localize_frontier(snapshot_ref, gap_ref)
propose_extensions(frontier_ref, limits)
propose_support_requests(residual_refs, limits)
select_action(candidate_refs, budget_ref, mte_policy_ref)
execute_authorized_probe(action_ref, reservation_ref)
record_support_result(request_ref, result)
qualify_extension(candidate_ref, evidence_refs)
qualify_path(segment_refs, intended_use)
authorize_recursive_support(qualification_ref, intended_use)
commit_extension(snapshot_ref, delta_ref, idempotency_key)
propose_join(frontier_refs, mapping_ref)
invalidate_and_requalify(version_ref, reason)
```

A relational implementation MAY use tables `gic_episode`, `frontier_action`, `extension_candidate`, `support_request`, `support_result`, `path_qualification`, `support_permission`, `resource_ledger`, `derivation_dependency` and `structural_delta`. Primary keys SHOULD include stable identity and version. Foreign keys MUST resolve immutable versions. Evidence roots and dependency groups SHOULD be normalized rather than stored only in opaque text. Optimistic concurrency and idempotency keys SHOULD prevent duplicate commits and resource charges. A transaction MUST atomically record internal structural updates and their audit records.

## 15. MVP experiment design

Use 30–60 synthetic intelligence assets and 10–20 predefined gaps, including solvable, blocked, misleading and multi-source cases. Freeze the gap criteria, initial assets, resource accounting and evaluation rules before comparison. Use matched budgets and repeated seeded runs where stochastic components exist.

| Group | Configuration |
|---|---|
| GIC-A | Strict transfer only |
| GIC-B | Similarity retrieval and candidate proposals |
| GIC-C | Partial NCII inheritance with MTE and qualification |
| GIC-D | GIC-C plus recursive extension and path qualification |
| GIC-E | GIC-D plus active support acquisition |

These are local ablation labels, not replacements for the repository-wide G0–G6 experiment groups. Report qualified gap resolution, valid extension depth, false admission, cumulative distortion where measurable, unresolved residuals, independent evidence acquisition, total cost, and subsequent reuse. Include failures and confidence intervals where justified. No comparative result is claimed in this release.

## 16. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | No complete source method | Generate eligible fragments without asserting success |
| T02 | Hard constraint conflict | Exclude scoped candidate before expensive probe |
| T03 | Missing required dependency | Record blocking residual |
| T04 | Low similarity, valid role mapping | Permit candidate discovery |
| T05 | No MTE decision | No automatic resource allocation |
| T06 | Exhausted budget | Defer without false refutation |
| T07 | Local qualification only | Block unauthorized recursive support |
| T08 | Path interface mismatch | Block combined path admission |
| T09 | Numeric distortion above tolerance | Suspend recursive use pending review |
| T10 | Unknown semantic distortion | Retain explicit residual |
| T11 | Rephrased evidence | Do not create a new evidence root |
| T12 | Correlated new observation | Record dependency group |
| T13 | Counterexample acquired | Requalify affected scope |
| T14 | Join with conflicting constraints | Reject or branch candidate join |
| T15 | Source version invalidated | Suspend affected downstream permissions |
| T16 | Concurrent commit or replay | Prevent duplicate structural update |
| T17 | Repeated non-progress | Stop or defer within configured limits |
| T18 | External probe unauthorized | Do not execute; retain reason |

These tests are proposed acceptance criteria. They have not been executed.

## 17. Open residuals and method learning

The extension and support acquisition policies themselves are potential inheritable intelligence assets. Historical outcomes may suggest better granularity selection, probe ordering, source selection and stopping policies. Such meta-level candidates MUST be independently qualified against held-out gaps and MUST NOT authorize their own governance changes.

Open research questions include how to compare heterogeneous gap distances, calibrate semantic distortion, allocate support budgets across competing branches, distinguish genuinely novel support from correlated reinterpretation, and identify when a gap should be relayed rather than pursued locally. The hypothesis that active support improves effective frontier expansion at matched cost remains unvalidated.

## 18. Integration and design principle

Read with [SPEC-010](SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md), [SPEC-007](SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md), [SPEC-008](SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md), [SPEC-009](SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md), [NCII-013](../papers/NCII-013-Growing-Cantilevers-and-Active-Support-Acquisition.md) and the planned [EX-009](../examples/EX-009-Growing-Intelligence-Cantilever-Lab.md) and [EX-010](../examples/EX-010-Multi-Source-Cantilever-and-Active-Support-Lab.md). The subsequent SPEC-012 defines the proposed LLM–NCII hybrid interface. Relative references follow the planned repository layout.

> Grow intelligence from qualified support, seek new support when the frontier demands it, and never confuse the length of an inheritance path with the strength of its evidence.

The purpose of a growing cantilever is not indefinite extension. It is governed, inspectable progress toward a worthwhile gap, including the ability to revise, branch, stop and relay.
