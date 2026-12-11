# SPEC-003 — Intelligence Inheritance Edge and Lifecycle

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## 1. Purpose and status

An Intelligence Inheritance Edge (IIE) expresses a directed, scoped proposal or qualified relationship through which intelligence associated with one or more Node CCCs may contribute to intelligence in another context. It makes the inherited content, transformation, evidence, conditions and remaining uncertainty inspectable.

This specification defines a candidate implementation contract, not a validated algorithm or a replacement for existing CCC, SOS, UTN, MTE or CDE specifications. The keywords MUST, SHOULD and MAY express requirements for an implementation claiming conformance to this proposed contract. No conformance testing has yet been performed.

![Intelligence Inheritance Edge and Lifecycle](../figures/Fig-010-Intelligence-Inheritance-Edge-and-Lifecycle.png)

*Figure 10. Proposed IIE structure and lifecycle. Candidate generation, qualification, integration and recursive support are distinct operations.*

## 2. Computational identity and boundaries

An IIE is not merely a similarity link, a differential-tree membership edge, a causal assertion or a proof. It can exist before a differential tree is established, inside a tree, across branches, across organizational planes, or between separately maintained intelligence sources.

Let an edge revision be represented by

\[
 e^v=(id,v,A,B,P,K,T,C,E,R,Q,U,Z).
\]

Here A is the set of version-pinned source references; B is the target context; P is the perspective mapping; K is the selected intelligence; T is the transformation; C is the applicability contract; E is the evidence dependency set; R is the residual set; Q is the qualification record; U is the permission set; and Z is the lifecycle state.

Direction matters: an edge from A to B does not authorize an edge from B to A. The reverse proposal requires its own mapping, conditions and qualification. Multiple edges between the same nodes MAY coexist when their selected assets, perspectives, purposes or transformations differ.

A composite edge MAY refer to multiple source nodes. Implementations restricted to binary graphs MAY represent this as an edge record with a source-membership table. They MUST preserve the joint dependency semantics rather than treat each source as independently sufficient.

## 3. Inheritance descriptors

The following descriptors are nonexclusive:

| Descriptor | Meaning |
|---|---|
| Full | All assets in an explicitly declared selection scope are inherited. |
| Partial | A proper subset of that scope is selected. |
| Conditional | Use depends on an explicit applicability predicate. |
| Transformed | The selected intelligence requires a mapping or adaptation. |
| Composite | Multiple source assets jointly contribute to the result. |
| Negative | A failure, counterexample or exclusion condition is inherited. |

Full never means all intelligence of a source node without a declared scope. Negative inheritance is not permission to negate an arbitrary target assertion. Descriptors describe the proposed operation, not its qualification status.

A separate direction descriptor MAY record upstream, downstream, sibling, cross-branch, cross-level or structural-pattern inheritance. These directions refer to a versioned organizational perspective; they do not establish membership by themselves.

## 4. Minimum data contract

The following YAML is a synthetic example of a candidate edge. Identifiers are local examples, not registered UTNs. Empty evidence and unknown conditions are explicit.

```yaml
IntelligenceInheritanceEdge:
  schema_version: '0.1.0'
  edge_id: IIE-0001
  version: 1
  source_nodes:
    - node_id: CCC-BICYCLE-ALIGNMENT
      version: 3
  target:
    node_id: CCC-CONVEYOR-ALIGNMENT
    version: 1
    context_id: CTX-SIMULATED-BENCH
    purpose: propose_alignment_diagnostic
  perspectives:
    source: geometric_alignment
    target: geometric_alignment
    mapping_ref: MAP-001@1
  inheritance_types: [Partial, Conditional, Transformed]
  direction: structural_pattern
  inherited_intelligence:
    - asset_ref: ASSET-REFERENCE-LINE@2
      selection_ref: MASK-001@1
      required: true
    - asset_ref: ASSET-REPEAT-MEASUREMENT@1
      required: true
  transformation:
    operator_ref: OP-ROLE-MAP@1
    mapping: {wheel_reference: belt_reference}
    output_asset_refs: []
    dependency_closure_status: pending
  applicability:
    required_conditions:
      - condition_id: COND-STABLE-REFERENCE
        evaluation: unknown
    exclusions: [moving_equipment_without_safe_test_authorization]
    scope: simulated_bench_diagnostic_only
  assessment:
    scoring_profile_ref: PROFILE-001@1
    similarity: null
    inheritability_score: null
    assessment_ref: null
  evidence:
    supporting_refs: []
    counterexample_refs: []
    root_evidence_refs: []
    dependency_refs: []
  qualification:
    status: unqualified
    decision_ref: null
    qualified_scope: null
    confidence: null
  permissions:
    discover: true
    propose_inheritance: true
    scoped_reuse: false
    execute: false
    recursive_support: false
  residuals:
    - residual_id: RES-001
      description: Verify reference stability in target context.
      status: open
  provenance:
    proposer: synthetic_example
    source_revision_refs: [CCC-BICYCLE-ALIGNMENT@3]
    parent_edge_refs: []
    created_at: null
  lifecycle:
    state: Proposed
    previous_revision_ref: null
    transition_ref: null
  reversible: true
  integration_delta_ref: null
```

Production records MUST use stable identifiers, resolvable revision references and actual timestamps. The example's null timestamp is permitted only in a fixture. A null confidence is not zero confidence. A score is not a probability unless a separately validated calibration contract establishes that interpretation.

## 5. Field requirements and invariants

| Field group | Required behavior |
|---|---|
| Identity | Stable edge ID; immutable revision; schema version. |
| Source and target | Version-pinned references and explicit target purpose. |
| Perspectives | Source and target perspective IDs and mapping when needed. |
| Selection | Asset references, mask or explicit full scope, required dependencies. |
| Transformation | Versioned operator, role mapping, preconditions and output references. |
| Applicability | Scope, required conditions, exclusions and evaluation state. |
| Assessment | Optional versioned scoring record; missing values remain unknown. |
| Evidence | Supporting and contradicting observations, dependency lineage and roots. |
| Qualification | Decision, scope, validation method and unresolved restrictions. |
| Permissions | Explicit independent grants; default deny for reuse, execution and recursive support. |
| Residuals | Open questions, conflicts and missing support. |
| Lifecycle | Current state, transition event and revision ancestry. |
| Integration | Reversible structural delta reference when integrated. |

A selected asset MUST resolve to a SPEC-001 asset revision. Dependency closure MUST be checked before qualified reuse. An unresolved mandatory dependency MUST block the affected permission. An implementation MUST NOT silently substitute the latest source revision for the pinned revision.

Applicability predicates use true, false and unknown. Unknown mandatory conditions block the corresponding use permission, but MAY allow authorized exploratory probes. A confirmed hard conflict excludes the proposal within its documented scope regardless of its local score.

## 6. Lifecycle states

| State | Meaning |
|---|---|
| Proposed | Candidate registered; no qualified use implied. |
| Excluded | Rejected within a recorded scope by an exclusion certificate. |
| Deferred | Retained without current resource allocation. |
| Selected | Chosen by MTE for a bounded evaluation. |
| Probing | Authorized qualification work is underway. |
| Qualified | Evidence supports an explicit scope and permission decision. |
| Integrated | Qualified intelligence has been committed to a learning structure. |
| Branched | Revision retained as ancestry for one or more alternative proposals. |
| Invalidated | Previously applicable qualification or use is no longer justified. |
| Archived | Removed from active scheduling while preserving history. |

These states describe operational lifecycle, not a total order of truth. Qualified does not automatically imply Integrated, Execute or Recursive Support. Branched is a historical disposition of a revision; a branch creates a separate proposal and does not automatically invalidate independently usable assets.

## 7. Transition contract

| From | To | Guard / required record |
|---|---|---|
| Proposed | Excluded | Scoped exclusion certificate and reason. |
| Proposed | Deferred | MTE or budget decision and reconsideration trigger. |
| Proposed, Deferred | Selected | Current MTE decision and reserved budget. |
| Selected | Probing | Authorized probe plan and safety/permission checks. |
| Selected, Probing | Deferred | Budget exhaustion, missing support or interruption. |
| Selected, Probing | Excluded | Confirmed scoped contradiction or incompatibility. |
| Probing | Qualified | Qualification decision with evidence, scope and permissions. |
| Qualified | Integrated | Authorized CDE commit with dependency and conflict checks. |
| Qualified, Integrated | Invalidated | Relevant counterexample, revoked permission or changed dependency. |
| Proposed, Deferred, Qualified, Integrated | Branched | Explicit alternative revision or context; preserve ancestry. |
| Excluded, Invalidated, Branched, Deferred | Archived | Retention policy; preserve audit history. |

Reactivation of excluded, invalidated or archived intelligence MUST create a new Proposed revision linked to the prior record, with a changed context, evidence, operator or other documented reason. It MUST NOT erase the earlier decision. An integrated revision that is branched MUST retain its integration history; its existing qualified use remains governed by its original scope unless separately invalidated.

Every transition MUST record actor, timestamp, previous revision, reason, evidence or decision references and idempotency key. Concurrent updates MUST use optimistic revision checks or equivalent transactional protection.

## 8. Qualification and independent permissions

The permission vocabulary follows SPEC-001: Discover, Propose Inheritance, Scoped Reuse, Execute and Recursive Support. Grants are independent and scoped, not an automatic promotion ladder.

Qualification MUST distinguish the validity of the source asset, the validity of the transformation and the applicability of the result in the target context. Two-Ways CCC SHOULD support complementary forward expectation and backward evidence or counterexample checks. Neither direction is automatically the logical inverse of the other.

A qualification record MUST identify the tested conditions, test method, observed outcomes, evidence dependencies, counterexamples, scope and unresolved residuals. A result qualified for simulated exploration MUST NOT be used as authority for physical execution. External authorization is required for execution regardless of internal qualification.

Recursive Support additionally requires path-level qualification, valid dependency closure and a support contract as proposed in NCII-013 and SPEC-010. A locally useful edge may be unsuitable as a foundation for further inference.

## 9. Evidence conservation and anti-jamming

An IIE MUST preserve the identities of original evidence observations through inheritance and transformation. For a derived edge e with parent edges p, its root evidence set is

\[
 Roots(e)=DirectRoots(e)\cup\bigcup_{p\in Parents(e)}Roots(p).
\]

Set union prevents duplicate identifiers from being counted repeatedly; it does not establish statistical independence between different identifiers. Shared instruments, datasets, prompts, observers or underlying events SHOULD be represented as dependency groups. Unknown dependence MUST remain explicit.

A cycle in the organizational or inheritance graph can be useful for retrieval. A cycle in evidence justification cannot create new independent support. Implementations MUST detect circular justification, quarantine unsupported cycles and require independently grounded observations before upgrading qualification. A derivation that adds no new evidence may still add a useful representation or method; its novelty and evidence contribution MUST be recorded separately.

Duplicate candidate detection SHOULD use a canonical signature over source revisions, target context, selection, transformation, perspective and purpose. Semantic equivalence remains a separate qualification question. Candidate queues MUST be bounded and governed by MTE; low score alone is not a universal exclusion certificate.

## 10. Versioning, invalidation and reversible integration

A source update triggers impact analysis, not automatic invalidation of every descendant. Changes to selected assets, mandatory dependencies, transformation operators, conditions or evidence may require requalification. Unrelated source changes need not revoke a valid scoped result.

An integration delta SHOULD record created assets, added or removed links, previous values, affected indexes and dependency references. Invalidation MUST suspend affected permissions and prevent stale cached use. A rollback MUST preserve independent contributions and avoid deleting shared assets still supported by other qualified edges.

Reversibility refers to internal structural changes. External actions may be irreversible and require separate authorization, compensation planning and audit records. An IIE's reversible flag cannot promise reversal of physical or external effects.

## 11. Candidate lifecycle algorithm

```text
register_candidate(request):
    validate_schema_and_references(request)
    canonicalize_selection_and_context(request)
    if exact_duplicate(request): return existing_reference
    edge = append_revision(request, Proposed)
    certificate = low_cost_exclusion(edge)
    if certificate.confirmed:
        return transition(edge, Excluded, certificate)
    return enqueue_bounded(edge)

process_candidate(edge, budget):
    decision = MTE.select(edge, budget)
    if not decision.selected:
        return transition(edge, Deferred, decision)
    edge = transition(edge, Selected, decision)
    plan = authorize_probe(edge, decision)
    if not plan.authorized:
        return transition(edge, Deferred, plan.reason)
    edge = transition(edge, Probing, plan)
    result = qualify_two_ways(edge, plan)
    record_evidence_dependencies(result)
    if result.hard_conflict:
        return transition(edge, Excluded, result.certificate)
    if not result.scope_qualified:
        return transition(edge, Deferred, result.residuals)
    edge = transition(edge, Qualified, result)
    if integration_authorized(edge):
        return atomic_commit_delta_and_transition(edge, Integrated)
    return edge
```

The MTE interface is deliberately abstract; this algorithm does not define or replace MTE selection rules. Probe execution must consume reserved resources and terminate under its budget. A failed probe can produce a separately qualified negative-intelligence asset, without qualifying the original inheritance proposal.

## 12. Service interfaces

| Operation | Inputs | Output |
|---|---|---|
| registerEdge | Candidate payload, idempotency key | Edge revision or duplicate reference |
| getEdge | Edge ID, revision | Immutable record |
| findEdges | Source/target, perspective, state, purpose | Paginated references |
| transitionEdge | Expected revision, target state, decision | New revision or conflict |
| recordAssessment | Edge revision, SPEC-002 assessment | New revision |
| recordQualification | Edge revision, evidence and scope | Decision and revision |
| checkPermission | Edge revision, operation, current context | Allow/deny with reasons |
| integrateEdge | Qualified revision, authorized delta | Commit and revision |
| impactAnalysis | Changed dependency revision | Affected edges and reasons |
| invalidateEdge | Expected revision, reason and evidence | Suspended permissions and revision |
| branchEdge | Parent revision, changed proposal | New edge reference |
| traceEvidence | Edge revision | Root and dependency graph |

Read access MUST respect source asset permissions. A derived edge must not disclose restricted payloads merely because its target is accessible. APIs SHOULD return structured errors for stale revision, unresolved reference, missing authorization, invalid transition, budget exceeded and unresolved mandatory condition.

## 13. SQL-friendly storage and indexes

A relational MVP MAY use tables `iie_revision(edge_id, version, state, target_id, target_version, purpose, payload_json)`, `iie_source`, `iie_asset_selection`, `iie_evidence_dependency`, `iie_transition`, `iie_permission`, `iie_residual` and `iie_integration_delta`. Each child record references the composite revision key. Transition and integration records are append-only.

Indexes SHOULD support source and target lookup, active state and scheduling priority, evidence root lookup, reverse dependency traversal and canonical candidate signature. A current-revision view MAY accelerate access, but historical queries must remain reproducible. Integration and its transition event MUST be committed atomically or reconciled using an explicit recovery protocol.

## 14. Differential trees, multi-plane organization and GIC

A qualified IIE may provide evidence for proposing a common parent CCC, a new branch or a structural-pattern relation. Membership requires its own organizational qualification; successful inheritance does not establish a universal taxonomy. Non-tree edges remain first-class assets.

Cross-plane calls MAY return candidate edges with different perspective mappings. Their scores cannot be compared directly unless profiles are compatible. MES-SI can discover responsive sources; NCII expresses candidate inheritance; MTE selects resource allocation; Two-Ways CCC qualifies; CDE integrates; DGML-IFL learns from the resulting methods and residuals.

A Growing Intelligence Cantilever segment MAY reference one or more IIE revisions. A segment becomes a recursive anchor only when the relevant edges and their joint path satisfy the support contract. A revoked edge triggers segment impact analysis. Alternative independently supported paths should be preserved.

## 15. Synthetic lifecycle walkthrough

A bicycle alignment case contains a method fragment: establish a stable reference line, compare deviations and repeat the measurement. A conveyor diagnostic simulation has a similar geometric residual but a different operating context.

The system registers a Partial, Conditional, Transformed IIE. The stable reference requirement is initially unknown. MTE selects a bounded simulation probe; a test fixture establishes reference stability and demonstrates repeatable deviation detection. The edge is qualified only for the specified simulation and integrated as a reusable diagnostic fragment. Physical execution and recursive support remain denied.

A later fixture change introduces reference drift. Impact analysis suspends scoped reuse for the affected fixture and records a residual. A branch proposes a reference-stability check before measurement. The original evidence remains traceable; the new branch does not inherit qualification automatically. If a new controlled test supports the branch, it may earn its own scoped reuse permission.

This is a designed example, not an executed experiment or a recommendation for operating industrial equipment.

## 16. MVP acceptance tests

| ID | Test | Expected result |
|---|---|---|
| AT-01 | Register valid candidate | Proposed revision; no execution or recursive permission. |
| AT-02 | Repeat identical registration | Same reference under idempotency contract. |
| AT-03 | Reverse an edge | Separate proposal; no inherited qualification. |
| AT-04 | Missing mandatory asset dependency | Scoped reuse blocked. |
| AT-05 | High score with hard conflict | Scoped exclusion certificate. |
| AT-06 | Unknown required condition | Use blocked; authorized exploration possible. |
| AT-07 | Proposed to Integrated directly | Invalid transition rejected. |
| AT-08 | Probe exceeds budget | Stop and defer; record residual. |
| AT-09 | Qualification for simulation | Physical execution denied. |
| AT-10 | Shared evidence through two parents | Root counted once; dependence retained. |
| AT-11 | Circular evidence justification | No qualification upgrade without independent support. |
| AT-12 | Source revision changes selected asset | Impact analysis and affected permission suspension. |
| AT-13 | Unrelated source revision change | No automatic global invalidation. |
| AT-14 | Concurrent revision update | Stale writer rejected or reconciled. |
| AT-15 | Branch qualified edge | New Proposed edge; original history retained. |
| AT-16 | Rollback shared contribution | Independent qualified support preserved. |
| AT-17 | Cross-plane mapping missing | Qualification blocked for affected use. |
| AT-18 | Qualified edge used as GIC anchor | Denied until recursive support contract is satisfied. |

Suggested MVP fixture: 30–60 assets, 40–100 edge proposals, deliberately duplicated evidence, conflicting conditions, version changes and at least one circular justification. These counts are provisional design choices. Tests have not been executed.

## 17. Open residuals and implementation dependencies

Open questions include semantic duplicate detection, scalable dependency tracing, calibrated confidence, cross-plane mapping compatibility, partial invalidation granularity and the economics of requalification. Distributed implementations also need access-control propagation, conflict resolution and retention policies. The MVP SHOULD prioritize a single transactional store and explicit deterministic transitions before introducing distributed scheduling.

Related planned specifications: SPEC-001 (assets), SPEC-002 (scoring), SPEC-004 (masks and transformations), SPEC-005–007 (organization and qualification), SPEC-008–009 (MTE and anti-jamming), SPEC-010–011 (cantilevers), SPEC-012 (hybrid API). These references identify repository design dependencies; they do not assert that the corresponding implementation exists.

## 18. Design principle

An inheritance edge is not simply a connection between two nodes. It is an inspectable record of what intelligence may cross that connection, how it changes, what supports its use, and what remains unknown.

**Intelligence may circulate freely as a proposal; qualified use and recursive growth must earn their own permissions.**
