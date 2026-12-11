# SPEC-010 — Growing Intelligence Cantilever Data Model

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## Abstract

This specification defines a versioned data model for Growing Intelligence Cantilevers (GIC): bounded, evidence-governed structures that extend existing intelligence toward identified gaps through partial inheritance, transformation, qualification and recursive support acquisition. A cantilever is not a proof chain, a physical beam model or an unrestricted reasoning path. It is an inspectable engineering organization of candidate and qualified intelligence, including the residuals that prevent further extension. The proposed model separates six core objects: Gap, Anchor, Frontier, Segment, Support and Residual. It connects NCII inheritance edges, MTE selection, Two-Ways CCC qualification, provenance conservation and reversible structural updates. This is a proposed contract for implementation and experimental validation, not a demonstrated autonomous learning capability.

![Weak evidence and Gaps cantilever engineering](../figures/Fig-013-Weak-Evidence-and-Gaps-Cantilever-Engineering.png)

*Figure 13. Proposed architecture: weak evidence generates possible extensions; qualified segments may become new supports only after explicit authorization.*

## 1. Scope and normative conventions

The model supports expression, relation, method, direction, organization and evidence gaps. These categories may overlap. It accommodates a single extension, a branching family of extensions, and convergence of several cantilevers. It does not require the target intelligence to be fully specified at the beginning.

MUST, SHOULD and MAY express requirements of this candidate specification, not claims about existing SI implementations. SPEC-001 through SPEC-009 provide the upstream asset, assessment, IIE, mask, organization, qualification and governance contracts. SPEC-011 will specify extension and active-support algorithms. Existing MTE rules remain authoritative; this specification defines an adapter boundary rather than a replacement selection rule.

## 2. Structural model

A cantilever snapshot is represented by

`GIC^v = (id, v, G, A, F, S, H, R, P, B, L)`

where G is a gap reference, A the anchor set, F the active frontier set, S the segment set, H the support records, R the residual register, P the perspective references, B the resource envelope and L the lifecycle record. Every reference to mutable intelligence MUST resolve to an immutable version. The snapshot is an aggregate over records, not a duplicate store of their payloads.

The segment dependency structure MUST be acyclic at the version level. The underlying Node CCC network may contain cycles. Branches share immutable ancestors; a join explicitly identifies every contributing segment and its dependencies. A tree is therefore a useful special case, not the only valid cantilever topology.

A gap may have multiple cantilevers, and one cantilever may discover a different gap. Such discovery creates an explicit linked gap record rather than silently changing the original objective.

## 3. Six core object contracts

| Object | Responsibility | Minimum information |
|---|---|---|
| Gap | Specify missing intelligence and success criteria | Context, gap type, desired capability, tests, scope |
| Anchor | Establish an initial usable intelligence base | Asset versions, permissions, scope, qualification |
| Frontier | Identify the current extension opportunity | Parent references, unresolved residuals, permitted operations |
| Segment | Record a proposed or qualified extension | Inputs, IIE references, transformation, outputs, state |
| Support | Record what warrants a specified use | Evidence roots, dependencies, scope, qualification, permission |
| Residual | Preserve missing conditions and contradictions | Origin, severity, affected objects, resolution criteria |

Each object MUST have a stable identifier, version, creation provenance and status. References MUST specify their expected type. Missing references are explicit residuals, not implicitly satisfied dependencies.

## 4. Gap and Anchor

A Gap records the difference between current capability and desired capability under a specified perspective. It SHOULD include a baseline observation, measurable success criteria where feasible, failure criteria, and an explicit distinction between known requirements and unknown target structure. A gap may be deferred, reformulated or abandoned under MTE governance. Reformulation creates a new version and triggers review of affected segments.

An Anchor references one or more existing intelligence assets and their qualification records. An anchor MUST be qualified for the intended support use, not merely similar to the target. An unqualified analogy may seed exploration but MUST NOT be represented as a qualified anchor. An anchor may be local, retrieved from another Brain Unit, or acquired from an external observation. Access and execution authorization remain separate.

An anchor set may contain complementary assets. The compatibility of the set is a separate question from the validity of each asset. The system MUST check joint applicability and record any missing interface or conflicting constraint.

## 5. Frontier and Segment

A Frontier identifies an open extension opportunity relative to a particular snapshot and gap. It records the available parent segments or anchors, open residuals, candidate directions, depth, allowed operation classes and remaining resource budget. Multiple frontiers can coexist; a frontier is not necessarily the most recently created node.

A Segment is the minimum auditable unit of cantilever extension. It references selected source assets, IIE versions, inheritance masks, transformation plans, input assumptions, output candidate assets, qualification records and supporting evidence. It records both the intended local contribution and its expected contribution to the gap.

A segment may produce a useful local method without resolving the overall gap. Local qualification MUST NOT be interpreted as end-to-end gap resolution. A segment may also contribute negative intelligence by identifying a constraint, a failed mapping or a direction that should be excluded.

Segment outputs remain candidate assets until the relevant admission decision is committed. A qualified segment can serve as a recursive support only when the corresponding permission has been granted for the next intended use.

## 6. Support and Residual

Support is a scoped relationship between evidence or qualified intelligence and a proposed use. It is not simply a confidence number. A support record MUST identify its subject, supported claim or operation, applicable context, qualification outcome, evidence roots, dependency groups, validity conditions and permissions.

Three support-use classes are proposed:

- Exploration: may guide candidate discovery; does not establish correctness.
- Scoped Reuse: may be reused within an explicitly qualified context.
- Recursive Support: may act as a support for a subsequent extension within a specified scope.

These classes do not automatically grant external execution permission. A support record may be suspended or invalidated when its source, assumptions or evidence changes.

Residuals include missing observations, unresolved mappings, dependency gaps, contradictory evidence, distortion, unknown constraints and resource limitations. Each residual SHOULD identify a possible resolution test or support-acquisition action. Unknown is not false. Closing a residual requires evidence or an explicit scoped decision that it is immaterial; deletion is not resolution.

## 7. Minimum serialized contract

The following YAML is a synthetic example. Identifiers are illustrative references to records that an implementation would persist separately. It is not an executed experiment.

```yaml
schema_version: '0.1.0'
cantilever_id: GIC-001
version: 1
perspective_refs: [P-ALIGNMENT@1]
gap:
  id: GAP-001
  version: 1
  type: [method, evidence]
  context_ref: CTX-CONVEYOR@1
  desired_capability: Detect alignment error before operation
  success_criteria_ref: TEST-ALIGN@1
  status: Open
anchors:
  - id: ANC-001
    version: 1
    asset_refs: [ASSET-REFERENCE-LINE@1]
    qualification_ref: QUAL-ANCHOR@1
    scope_ref: SCOPE-GEOMETRY@1
    permission: RecursiveSupport
segments:
  - id: SEG-001
    version: 1
    parent_refs: [ANC-001@1]
    inheritance_edge_refs: [IIE-001@1]
    mask_ref: MASK-001@1
    transformation_ref: TRANS-001@1
    output_asset_refs: [ASSET-CHECK-CANDIDATE@1]
    contribution: Adapt reference-line comparison
    qualification_ref: null
    support_refs: [SUP-001@1]
    residual_refs: [RES-001@1]
    state: Proposed
supports:
  - id: SUP-001
    version: 1
    subject_ref: SEG-001@1
    source_refs: [ASSET-REFERENCE-LINE@1]
    evidence_root_refs: [OBS-001@1]
    dependency_group_refs: [DG-001]
    use_class: Exploration
    qualification_ref: null
    scope_ref: SCOPE-GEOMETRY@1
    status: Active
frontiers:
  - id: FRT-001
    version: 1
    parent_refs: [ANC-001@1]
    candidate_segment_refs: [SEG-001@1]
    residual_refs: [RES-001@1]
    depth: 0
    status: Open
residuals:
  - id: RES-001
    version: 1
    origin_ref: SEG-001@1
    type: missing_observation
    description: Alignment tolerance under target load is unknown
    blocking_uses: [RecursiveSupport, Execute]
    resolution_test_ref: PROBE-LOAD@1
    status: Open
budget:
  unit: synthetic_compute_credit
  limit: 100
  consumed: 0
  reserved: 0
  max_depth: 4
  max_active_frontiers: 3
mte_selection_ref: null
lifecycle: Exploring
supersedes: null
```

The sample limits are illustrative. Production resource envelopes MUST declare units, measurement policy and authority. A real deployment MUST resolve every reference and validate schemas before committing the snapshot.

## 8. Lifecycle and permission separation

Cantilever lifecycle states are proposed as Open, Exploring, Paused, Resolved, Stalled, Invalidated and Archived. Resolved requires a gap-level success test, not merely a qualified segment. Stalled means no admissible extension is currently available under the current context and budget. It is not proof that the gap is impossible.

Segments reuse the SPEC-003 lifecycle vocabulary: Proposed, Excluded, Deferred, Selected, Probing, Qualified, Integrated, Branched, Invalidated and Archived. Branching creates a new candidate record and does not automatically revoke the parent. A changed assumption or new evidence creates a new version or requalification event. Historical decisions remain inspectable.

Frontiers may be Open, Reserved, Expanded, Deferred, Closed or Invalidated. Reserving a frontier prevents conflicting concurrent updates, not independent research in another branch. Every transition MUST record the actor, policy version, reason, expected prior version and timestamp.

Qualification outcomes, lifecycle states and permissions MUST be stored separately. No transition automatically authorizes physical execution, financial transactions or other external actions.

## 9. Recursive support contract

Let K_t be current qualified intelligence, G_t the open gaps and F_t the frontier. A candidate extension is generated as `c = NCII(F_t, G_t, P)`. Low-cost exclusion and MTE selection precede qualification. A selected extension may produce a qualified delta `ΔK_t`.

The update is `K_(t+1) = Update(K_t, ΔK_t)`, where Update may add, revise, branch or invalidate intelligence. It is not necessarily a monotonic union.

A new frontier may depend on a segment only if the segment's output version is available, its qualification covers the intended use, Recursive Support permission is active, required dependencies are satisfied and blocking residuals are resolved. The next extension still requires its own qualification. Recursive support is therefore an operational permission, not transitive truth.

## 10. Provenance and evidence conservation

For each segment d, define its original evidence set as the union of direct evidence roots and the roots of its parent derivations. A transformation, paraphrase or repeated LLM response MUST NOT create a new original evidence root merely because it has a new representation. Distinct root identifiers do not guarantee statistical independence; dependency groups and common acquisition conditions MUST remain available.

The version-level derivation graph MUST reject cycles. A return to a previously visited Node CCC is permissible if it creates a new version with an explicit acyclic derivation and meaningful progress. Repeated traversal without new information or useful transformation SHOULD be suppressed under SPEC-009.

## 11. Branching, joining and path qualification

Branches represent alternative extension hypotheses, not mutually exclusive truths by default. A join record MUST name contributing segment versions, role mappings, interface constraints, shared evidence roots, conflict checks and a qualification plan for the combined output.

Individually qualified segments may be jointly incompatible. The system MUST qualify the combined Calling Path and its applicability boundary before granting recursive support to a joined result. Shared evidence is counted once for root accounting. Failed joins preserve useful branch-local intelligence and generate residuals.

The model SHOULD support opposing, complementary, parallel and cross-plane exploration. A join is optional; maintaining several qualified perspectives may be more valuable than forcing a single representation.

## 12. Distortion and active support acquisition

Each segment SHOULD record transformation loss, uncertainty and assumptions. Where a justified metric and local error bounds exist, a path may carry a bound such as `d_i <= L_i d_(i-1) + epsilon_i`. The constants require independent justification; this is not a universal semantic error formula. Without a valid metric, the system MUST retain explicit qualitative residuals rather than invent numerical precision.

Active support acquisition may include historical retrieval, new observations, perspective changes, controlled Delta experiments, counterexample search, cross-source alignment or expert/tool Relay. An acquisition record identifies its target residual, planned cost, actual result and evidence provenance. It may strengthen, narrow or refute an existing segment. A new support does not retroactively validate an entire path without review.

## 13. Resource governance and anti-jamming

The aggregate MUST enforce bounded depth, active frontiers, candidate generation, qualification expenditure and maintenance expenditure according to the resource policy. MTE selects among extension, branching, support acquisition, deferral and stopping. Local inheritability scores are inputs, not substitutes for MTE.

Budget reservations MUST be atomic and released or reconciled when work completes or is cancelled. Actual costs SHOULD be recorded even for failed probes. A resource limit produces a deferred or stalled outcome, not a factual refutation. Duplicate segments SHOULD be matched by normalized source versions, transformation, target context and intended contribution, while retaining distinct provenance and meaningful residuals.

## 14. Transaction and invalidation contract

Structural updates SHOULD use CDE-compatible reversible deltas. A commit MUST validate expected versions, permissions, resource reservations, dependency closure and provenance before making a new snapshot visible. An idempotency key prevents duplicate commits on retry.

If a support is invalidated, traverse reverse dependency references to identify affected segments, frontiers and gap-level claims. Suspend affected permissions pending scoped requalification. Unaffected branches remain available. Rollback restores an internal structural state through a recorded compensating delta; it does not undo external actions or erase evidence of failure.

## 15. Service interfaces and SQL-friendly storage

| Proposed operation | Result |
|---|---|
| create_gap(context, criteria) | Versioned gap |
| establish_anchor(gap, assets, scope) | Qualified anchor or residual |
| open_frontier(parents, gap, budget) | Frontier record |
| propose_segment(frontier, inheritance_plan) | Candidate segment |
| attach_support(segment, support) | Updated support relation |
| record_residual(subject, issue) | Residual record |
| submit_to_mte(frontier, alternatives) | Selection reference |
| qualify_segment(segment, evidence) | Qualification reference |
| commit_extension(segment, expected_version) | New snapshot or conflict |
| join_segments(segments, join_contract) | Candidate join |
| invalidate_support(support, reason) | Impact and suspension records |
| evaluate_gap(gap, snapshot) | Gap-level outcome |

A relational implementation may use `gic_snapshot`, `gap_version`, `anchor_version`, `frontier_version`, `segment_version`, `segment_dependency`, `support_version`, `support_evidence_root`, `residual_version`, `qualification_ref`, `permission_grant`, `resource_ledger` and `transition_event`. Composite keys `(id, version)` and foreign keys preserve immutable references. Recursive queries or indexed closure tables support impact localization. Acyclicity requires transaction-level validation beyond ordinary foreign keys. Payloads may use typed JSON where appropriate; searchable status, scope and dependency fields SHOULD remain indexed relational columns.

## 16. Synthetic worked example

A team knows how to compare cabinet alignment against a reference line but lacks a method for checking a conveyor under operating load. The reference-line method supplies an anchor only for geometric comparison. NCII selects its comparison fragment, excludes cabinet-specific fixtures and proposes a role mapping to the conveyor. The first segment remains exploratory because load-dependent tolerance is unknown.

MTE may choose a bounded observation or simulation rather than immediate extension. Suppose a controlled synthetic probe establishes a tolerance for a specified load range. A new evidence record is attached, and the segment is requalified for that range. If recursive support is explicitly granted, a second segment may propose a repeatable inspection procedure. A separate path-level test is required to establish that the procedure satisfies the original gap criteria. If the load changes beyond the tested range, the relevant permission is suspended and a new residual is opened.

This scenario illustrates intended record transitions only. No physical equipment was tested and no numerical performance is asserted.

## 17. MVP acceptance tests

The proposed initial dataset contains 30–60 synthetic assets and 10–20 gaps, with a mixture of known solutions, unresolved gaps and misleading analogies. These counts are design choices, not calibrated requirements.

| ID | Test | Expected result |
|---|---|---|
| T01 | Missing gap criteria | Explicit residual; no resolved state |
| T02 | Unqualified anchor | Exploration only |
| T03 | Stale asset version | Requalification required |
| T04 | Missing segment dependency | Commit rejected |
| T05 | Candidate output reused as qualified | Permission denied |
| T06 | Qualified segment without recursive permission | Next support use denied |
| T07 | Valid recursive support | New frontier permitted within scope |
| T08 | Local success but failed gap test | Gap remains open |
| T09 | Shared evidence across branches | Root counted once |
| T10 | Version-level derivation cycle | Commit rejected |
| T11 | Node-level revisit with new version | Allowed subject to progress checks |
| T12 | Individually valid but conflicting join | Join remains unqualified |
| T13 | Budget exhausted | Deferred or stalled, not refuted |
| T14 | Duplicate commit retry | No duplicate extension |
| T15 | Concurrent stale snapshot update | Version conflict returned |
| T16 | Support invalidation | Affected permissions suspended |
| T17 | Rollback of internal update | Prior structure restored; audit retained |
| T18 | New independent support acquisition | New evidence root recorded; independence audited |

Measure qualified extension depth, gap resolution rate, false admission rate, resource cost, support acquisition cost, cumulative distortion where measurable, and durable reuse. Compare strict transfer, similarity retrieval, partial inheritance, MTE-governed inheritance and recursive GIC under matched resource envelopes. Report unresolved gaps and failed runs, not only successful extensions. These tests have not been executed.

## 18. Open residuals and Relay

The optimal granularity of a segment, the conditions under which local qualification composes, the cost of maintaining provenance, and the relative value of alternative frontier policies remain open research questions. The proposed data model also requires compatibility checks against existing SI, CDE, MTE and Two-Ways CCC implementations. SPEC-011 will develop bounded extension and active-support algorithms against this contract.

The engineering objective is not to maximize the length of a cantilever. It is to establish useful, qualified intelligence across a worthwhile gap at an acceptable total cost, while preserving the ability to stop, revise or relay the problem.

> A qualified extension may become a new support, but only within the limits of what has actually been qualified.

### Related repository documents

- [NCII-012 — Weak-Evidence Inheritance and Gaps Cantilever Engineering](../papers/NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md)
- [NCII-013 — Growing Cantilevers and Active Support Acquisition](../papers/NCII-013-Growing-Cantilevers-and-Active-Support-Acquisition.md)
- [SPEC-003 — Intelligence Inheritance Edge and Lifecycle](SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md)
- [SPEC-009 — Anti-Jamming, Provenance and Proliferation Control](SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md)
- [SPEC-011 — Cantilever Extension and Active Support Algorithms](SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md)
- [EX-009 — Growing Intelligence Cantilever Lab](../examples/EX-009-Growing-Intelligence-Cantilever-Lab.md)

*Repository-relative references follow the planned v0.1.0 structure; linked assets may be pending generation.*
