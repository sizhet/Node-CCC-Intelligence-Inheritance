# SPEC-009 — Anti-Jamming, Provenance and Proliferation Control

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## Abstract

Weak-evidence inheritance opens a large space of candidate intelligence. Partial inheritance, transformation, cross-plane retrieval and recursive extension can increase this space faster than a learning system can qualify or maintain it. This specification proposes bounded scheduling, provenance conservation, dependency-aware invalidation and controlled proliferation as complementary engineering mechanisms. It distinguishes candidate generation from qualified growth and durable reuse. MTE remains the governing selection mechanism; local anti-jamming heuristics do not replace it. The proposed contracts are intended for a synthetic MVP and have not yet been experimentally validated.

![Controlled proliferation and anti-jamming](../figures/Fig-012-Controlled-Proliferation-and-Anti-Jamming.png)

*Figure 12. Proposed architecture for governed candidate generation, evidence accounting, qualification and durable intelligence growth.*

## 1. Scope and normative conventions

This specification implements the governance concerns of NCII-010 and NCII-011 and supports the Growing Intelligence Cantilever (GIC) architecture of NCII-012–014. It builds on SPEC-001 through SPEC-008, particularly the Intelligence Inheritance Edge (IIE), qualification records and MTE adapter.

MUST denotes a required invariant of this proposed contract; SHOULD denotes a recommended default; MAY denotes an optional extension. These terms do not imply an existing implementation or an established SI-wide standard.

The governance layer MUST preserve legitimate weak-evidence exploration while bounding its costs. It MUST NOT treat weak similarity, unfamiliarity, insufficient budget or missing evidence as proof of invalidity. It MUST distinguish a failed inheritance attempt from a useful negative-intelligence asset derived from that attempt.

## 2. Four families of learning jam

| Jam family | Observable symptom | Primary response |
|---|---|---|
| Candidate Jam | Candidate arrivals exceed sustainable processing capacity | Bounded generation, deduplication, backpressure |
| Qualification Jam | Selected candidates accumulate without affordable tests | Probe budgeting, residual localization, MTE reselection |
| Structural Pollution | Unqualified, stale or contradictory assets enter reusable structures | Admission gates, dependency checks, reversible integration |
| Recursive Jam | Repeated calling or inheritance cycles consume resources or amplify apparent support | Path budgets, ancestry checks, evidence conservation |

These categories may overlap. A queue that remains full is not necessarily unhealthy if useful work completes at an acceptable rate. Conversely, a small queue may conceal structural pollution. Monitoring MUST include both resource pressure and integrity failures.

## 3. Governance invariants

1. Candidate generation does not grant qualification or execution rights.
2. Passing low-cost exclusion does not grant MTE selection.
3. Qualification is scoped to a version, intended use and applicability context.
4. Learning admission requires an explicit decision and dependency-consistent integration.
5. Derivation does not create a new original observation.
6. Duplicate suppression preserves relevant provenance and distinct residuals.
7. Resource exhaustion produces a deferred or stopped work item, not an empirical refutation.
8. Internal rollback does not undo external physical, financial or social effects.

The implementation MUST enforce these invariants at admission and reuse boundaries, not merely in a user interface.

## 4. Provenance and evidence conservation

Let an evidence record have a stable root identifier, immutable version, origin event, acquisition method, context, content digest and dependency references. A transformed record is a derived artifact, not automatically a new root.

For a derivation d, define:

```text
Roots(d) = DirectRoots(d) union union(Roots(p) for p in Parents(d))
```

The union operates on canonical root identifiers, not on textual descriptions. A paraphrase, embedding, copied report or alternative representation of the same observation MUST retain the original root identity. Independent acquisition may create a new root, but independence MUST be separately assessed.

Root cardinality is an accounting measure, not a probability or effective sample size. Records from the same instrument, dataset, observer or underlying event may be correlated. Unknown dependence MUST NOT be silently converted into independence. Dependency groups SHOULD record known shared origins and uncertain relationships; statistical aggregation requires a separately justified model.

An LLM-generated explanation is a proposal or derived artifact unless it is backed by traceable observations. Agreement among models is not automatically independent empirical support.

## 5. Graph cycles versus derivation cycles

The Node CCC inheritance graph MAY contain cycles. A can borrow from B and B can later borrow a different asset from A. Such circulation can be useful.

The immutable version-level derivation graph MUST be acyclic. A new version may depend on an older version, but it cannot depend on itself or a descendant. Proposed dependencies MUST be checked before commit. Cyclic imported provenance MUST be quarantined pending repair.

Example: A@1 carries root E1; B@1 inherits from A@1; C@1 inherits from B@1; A@2 inherits from C@1. A@2 still has root set {E1}. If a controlled experiment E2 is subsequently acquired, a new derivation may carry {E1,E2}; E2's independence and relevance remain qualification questions.

A repeated semantic state on a calling path SHOULD trigger a no-progress check. A changed version alone is insufficient evidence of progress: the system should identify a new residual, constraint, observation, transformation or useful output.

## 6. Anti-jamming primitive registry

| ID | Primitive | Contract |
|---|---|---|
| AJ-01 | Canonical Candidate Matching | Find exact or potential duplicates without equating semantic similarity with identity |
| AJ-02 | Provenance Root Resolution | Resolve original evidence and dependency groups |
| AJ-03 | Derivation Cycle Check | Reject cyclic version-level dependencies |
| AJ-04 | Budget and Backpressure Gate | Bound work and propagate resource pressure upstream |
| AJ-05 | Scoped Admission Audit | Check qualification, permissions and dependencies |
| AJ-06 | Staleness and Impact Localization | Identify affected descendants after evidence or source changes |
| AJ-07 | Proliferation Accounting | Measure generated, qualified and durably reused intelligence |
| AJ-08 | Recovery and Requalification | Resume deferred work, invalidate, branch or roll back through explicit records |

These are proposed NCII primitives. Implementations MAY decompose them into Node, Link, Calling Path and Caller services. Learned versions of these primitives require independent qualification before deployment.

## 7. Candidate identity and duplicate suppression

A canonical candidate key SHOULD include source asset versions, target context version, Perspective, selected units, transformation plan, intended use and material constraints. A deterministic canonical serialization and digest can support exact matching.

Exact duplicates may share one work item with multiple discovery routes. Approximate matches require comparison of scope, dependencies and residuals. Two candidates with similar embeddings but different applicability boundaries MUST NOT be merged solely on similarity.

Discovery-route records MUST remain accessible after consolidation. New evidence attached to an existing candidate may trigger reassessment without creating another equivalent candidate. A previously excluded candidate may be reopened under changed conditions through a new version referencing the exclusion certificate.

## 8. Bounded scheduling and resource accounting

Each work session MUST have explicit limits on generation, queue occupancy, traversal depth, fan-out, qualification cost and elapsed time. Distributed workers MUST reserve shared budget atomically before costly work. Retries MUST use idempotency keys; reservations must be reconciled on completion, failure or timeout.

Illustrative synthetic MVP defaults (not calibrated production thresholds):

| Resource | Initial limit |
|---|---:|
| Generated candidates per round | 100 |
| Active candidate queue | 50 |
| Qualification queue | 20 |
| Recursive path depth | 5 |
| New branches per frontier per round | 4 |
| Qualification budget per round | 100 cost units |

Cost units require a declared measurement policy; actual wall time, tokens, tool calls and monetary cost SHOULD be recorded separately. High-water marks SHOULD trigger throttling; lower recovery marks SHOULD permit resumption to avoid oscillation. Deferred work must retain its residual and resumption condition. MTE governs which admissible work receives the available resources. Mandatory safety and integrity checks cannot be bypassed by a favorable local score.

## 9. Controlled proliferation metrics

For a declared evaluation cohort W, let S_W be the number of distinct source asset versions actually called, C_W the number of distinct candidate identities generated, Q_W the number of distinct new qualified intelligence assets admitted, and U_W the subset of Q_W demonstrating scoped reuse within a fixed follow-up horizon.

```text
R_g = C_W / S_W   # candidate proliferation
R_v = Q_W / S_W   # qualified proliferation
R_u = U_W / S_W   # durable reuse proliferation
```

If S_W is zero, report these ratios as undefined. Count semantic revisions and newly created assets separately; repeated calls, copies and aliases must not inflate the numerator. Report raw proposal counts alongside deduplicated counts to expose generation overhead. Track qualification yield Q_W/C_W only when candidate-to-asset attribution is defined; if one candidate yields multiple assets, use a separate candidate acceptance fraction.

An optional research metric is:

```text
eta_W = sum(scoped_value(a) for a in Q_W) / total_cost_W
```

Total cost includes generation, qualification and maintenance over the declared horizon. Value must follow a preregistered rubric, with uncertainty and negative outcomes reported. This metric is an evaluation aid, not an alternative MTE selection rule. Durable reuse is a proxy for value, not proof of correctness.

## 10. Monitoring and response policy

Monitor arrival and completion rates, queue age percentiles, deferred counts, duplicate fraction, budget consumption, qualification latency, invalidation frequency, root reuse, dependency depth, conflict rate and admission violations. Stratify results by Perspective, source family and intended use.

A response policy SHOULD distinguish:

- Pressure: reduce fan-out, pause low-priority generation and request MTE reselection.
- Integrity violation: block affected admission or reuse and initiate audit.
- Persistent no-progress: localize residuals, reduce granularity or request active support.
- Stale dependencies: suspend affected permissions pending scoped requalification.
- Recovery: resume eligible deferred work under a new budget and current context.

Thresholds are versioned policy parameters. Do not silently adapt them using the same evaluation outcomes used to claim improvement.

## 11. Minimum data contract

The following illustrative record is a governance snapshot, not an empirical result.

```yaml
schema_version: '0.1.0'
governance_record_id: GOV-001
policy_ref: AJ-POLICY-001@1
session_id: SESSION-001
candidate_ref: IIE-017@1
candidate_key: canonical-key-example
perspective_ref: P-METHOD@1
context_ref: TARGET-CONTEXT@1
intended_use: scoped_method_reuse
provenance:
  parent_derivations: [DER-004@1, DER-008@1]
  direct_roots: []
  resolved_roots: [E-001@1]
  dependency_groups: [ORIGIN-GROUP-01]
  independence_status: unknown
  cycle_check: pass
resource_account:
  reservation_id: RES-021
  reserved_cost_units: 5
  consumed_cost_units: 2
  depth: 3
  remaining_session_cost_units: 45
checks:
  duplicate_status: distinct
  exclusion_record_ref: EXCL-017@1
  qualification_record_ref: null
  mte_selection_ref: SEL-017@1
  admission_status: blocked_pending_qualification
  permissions_granted: []
residuals: [R-INDEPENDENT-SUPPORT]
work_state: probing
supersedes: null
```

Production records MUST include timestamps, actor or service identity, policy version, event identifiers and audit references. Resolved roots must be reproducible from immutable derivation records. A governance snapshot does not supersede the IIE lifecycle or qualification contract.

## 12. Bounded governance algorithm

```text
GovernRound(session, frontier, policy):
    reconcile_expired_reservations(session)
    audit_changed_dependencies(session)
    while session.has_budget() and not session.deadline_reached():
        if pressure_high():
            throttle_generation()
        else:
            generate_bounded_candidates(frontier, policy)
        for c in bounded_unprocessed_batch():
            resolve_provenance(c)
            if derivation_cycle(c): quarantine(c); continue
            if exact_duplicate(c): consolidate_routes(c); continue
            apply_low_cost_exclusion(c)             # SPEC-008
        plan = MTE.select(eligible_work(), remaining_budget())
        if plan.empty(): break
        for work in plan:
            if not reserve_atomically(work): defer(work); continue
            result = run_bounded_probe(work)        # SPEC-007
            reconcile_cost(work, result)
            record_outcome_and_residuals(result)
            if admission_audit_passes(result):
                commit_versioned_delta(result)      # CDE integration
            else:
                retain_without_admission(result)
        if no_material_progress(): break
    persist_metrics_and_deferred_work(session)
```

Every loop and tool call requires a finite bound or cancellation mechanism. A probe failure must release reservations and record uncertainty rather than inventing a qualification result. Commit MUST recheck source versions and permissions to prevent stale concurrent admission.

## 13. Invalidation, rollback and recovery

Maintain reverse dependency indexes from source assets, evidence, qualification records and organization versions to affected derivatives. On a change, identify impacted descendants and distinguish irrelevant changes from material changes. Material uncertainty suspends affected reuse permissions; it does not automatically refute all descendants.

Use CDE-compatible versioned deltas for internal updates. Preserve previous records and the reason for invalidation. A branch may retain independently supported components. Requalification may restore scoped permissions under a new record. External actions require separate compensation or incident handling where feasible; internal rollback alone cannot reverse them.

## 14. GIC and multi-plane integration

A cantilever frontier MUST carry path-level resource accounting, support references and unresolved residuals. A qualified segment may serve as a recursive support only when its explicit permission allows the proposed extension. Multi-source joins MUST reconcile root sets, applicability constraints and transformation dependencies.

When a frontier repeatedly produces equivalent candidates or unsupported extensions, MTE may choose active support acquisition, a different Perspective, smaller granularity, a branch, deferral or termination. The number of segments is not a sufficient measure of progress. Measure qualified extension distance under a declared domain metric and track cumulative distortion and independent support separately.

## 15. Service interfaces and SQL-friendly storage

Proposed service operations:

```text
canonicalize_candidate(request)
resolve_evidence_roots(derivation_ref)
audit_dependencies(derivation_ref)
reserve_budget(session_id, work_id, estimate, idempotency_key)
reconcile_budget(reservation_id, actual_cost, outcome)
consolidate_candidate_routes(candidate_refs)
audit_admission(candidate_ref, context_ref, intended_use)
localize_invalidation(changed_ref)
resume_deferred(work_id, new_context, selection_ref)
compute_proliferation_metrics(cohort_ref, horizon)
```

Suggested relational tables: `candidate_identity`, `discovery_route`, `evidence_root`, `evidence_derivation`, `derivation_parent`, `evidence_dependency_group`, `governance_policy`, `work_item`, `budget_reservation`, `admission_audit`, `invalidation_event`, `proliferation_cohort`, and `reuse_event`.

Use composite versioned foreign keys, unique idempotency constraints and transactional budget updates. Recursive queries may resolve ancestry; cached root sets require invalidation and verification. Store immutable audit events separately from mutable queue projections. Apply access control and retention policies to provenance, particularly where original evidence contains confidential data.

## 16. Synthetic stress lab and comparison groups

EX-008 should construct 30–60 synthetic intelligence assets and 60–120 candidate requests, with deliberate duplicates, near-duplicates, shared evidence, semantic cycles, stale versions, conflicting constraints and expensive probes. Use seeded workloads and a held-out set of valid low-similarity candidates.

Compare A: unrestricted generation with fixed qualification capacity; B: exact deduplication and fixed bounds; C: B plus scoped low-cost exclusion and MTE selection; D: C plus provenance, dependency invalidation and recursive progress control. All groups must use equivalent safety gates for external actions; the unrestricted baseline is simulation-only. Report throughput, missed valid candidates, false admissions, resource consumption, root inflation, queue age and durable reuse. Repeat across workload intensities and report uncertainty. These are proposed experiments, not observed results.

## 17. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| AJ-T01 | Exact duplicate | One work item, both routes retained |
| AJ-T02 | Similar but distinct scope | Separate candidates |
| AJ-T03 | Shared observation paraphrased | One canonical root |
| AJ-T04 | Correlated distinct roots | Dependence retained |
| AJ-T05 | Unknown independence | No independent-support claim |
| AJ-T06 | Version-level cycle | Quarantine before commit |
| AJ-T07 | Legitimate semantic cycle | Allowed within path budget |
| AJ-T08 | No-progress recursion | Stop or relay with residual |
| AJ-T09 | Queue high-water mark | Backpressure applied |
| AJ-T10 | Concurrent reservations | No shared budget overspend |
| AJ-T11 | Retried request | No duplicate charge or admission |
| AJ-T12 | Budget exhausted | Deferred, not refuted |
| AJ-T13 | Unqualified candidate | Admission blocked |
| AJ-T14 | Source version changed | Impact localized, permissions reviewed |
| AJ-T15 | Internal rollback | History preserved; external effects not claimed undone |
| AJ-T16 | Zero source denominator | Undefined ratios reported |
| AJ-T17 | Repeated reuse event | No inflation of distinct reused assets |
| AJ-T18 | Weak but valid candidate | Remains eligible under declared exploration policy |

All tests are pending implementation. Acceptance of these invariants is necessary but insufficient to demonstrate improved learning performance.

## 18. Open residuals and Relay invitation

Open research questions include semantic duplicate detection without loss of novelty; dependency estimation across LLMs and observations; MTE-compatible exploration budgets; distributed scheduling across Brain Units; long-term value and maintenance measurement; and learning governance methods without self-certification.

Researchers are invited to contribute adversarial workloads, counterexamples, independent support acquisition methods and alternative scheduling policies. The central hypothesis is that governed inheritance can produce more durable intelligence per unit of resource than uncontrolled proliferation without eliminating valuable weak-evidence exploration.

Related documents: [SPEC-003](SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md), [SPEC-007](SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md), [SPEC-008](SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md), [SPEC-010](SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md), and [EX-008](../examples/EX-008-MTE-Exclusion-and-Learning-Jam-Stress-Lab.md). Forward references follow the planned repository structure.

> Intelligence may proliferate through inheritance, but evidence must not multiply merely because intelligence has circulated.
