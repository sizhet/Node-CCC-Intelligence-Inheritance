# SPEC-007 — Multi-Perspective and Two-Ways CCC Qualification

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## Abstract

A candidate intelligence inheritance may appear useful from one perspective and fail under another. A historical method may explain an observation without being the only possible explanation; a successful forward prediction may not justify reversing the relation. NCII therefore requires a qualification interface that preserves the complementary roles of perspectives, forward and backward CCC operations, counterexamples, evidence dependencies, and scoped permissions. This specification proposes such an interface for inherited assets, Intelligence Inheritance Edges (IIEs), organizational hypotheses, and Growing Intelligence Cantilever (GIC) segments. It defines records, operations, decision gates, bounded algorithms, and acceptance tests. It is a candidate specification, not a replacement for existing SI definitions of CCC, SOS, UTN, Two-Ways CCC, or MTE.

![Multi-Perspective SOS and Two-Ways Inheritance](../figures/Fig-009-Multi-Perspective-SOS-and-Two-Ways-Inheritance.png)

*Figure 9. Proposed complementary discovery and qualification directions. Agreement between directions does not establish independent evidence or logical equivalence.*

## 1. Scope and normative conventions

This specification consumes the assets of SPEC-001, assessments of SPEC-002, edges of SPEC-003, transformation plans of SPEC-004, and organizational snapshots of SPEC-005 and SPEC-006. It produces qualification records and permission recommendations. MTE remains responsible for selection and resource allocation; integration remains a separate authorized operation.

Within this proposed contract, MUST indicates a required invariant for a conforming implementation, SHOULD indicates a recommended default, and MAY indicates an optional capability. These terms describe the proposed interface, not demonstrated implementation maturity.

A qualification result MUST name the exact claim, version, context, intended use, evidence, and unresolved limitations. It MUST NOT silently qualify an entire node because one asset has passed a test.

## 2. Qualification target and scope

Define a request as

$$
q=(e^v,K,T,C,P,U,B,E_0),
$$

where $e^v$ is the versioned candidate edge, $K$ the selected intelligence, $T$ the transformation plan, $C$ the target context and constraints, $P$ the perspective set, $U$ the intended permission, $B$ the authorized budget, and $E_0$ the available evidence snapshot.

The qualification target MAY instead be a candidate membership relation, a relational mapping, a method fragment, a Calling Path, or a GIC segment. The target type MUST be explicit. A qualification of membership does not qualify a method transfer; a qualification of a method fragment does not qualify a complete Calling Path.

Every request MUST define a success criterion, failure criterion, and an applicability boundary before the corresponding probe is interpreted. Exploratory observations MAY motivate new criteria, but the revised criteria require a new record and, where feasible, fresh evidence.

## 3. Perspective contract

A Perspective is used here as an explicit organizational and assessment context. The interface references existing SI Perspective identifiers rather than defining new canonical SOS role trees. Subject-oriented and object-oriented SOS perspectives can provide complementary localization and comparison. Behavior-oriented retrieval is an auxiliary query direction, not a newly asserted SOS role tree.

Each perspective reference MUST identify its version, role bindings, comparison dimensions, relevant constraints, and available operators. Cross-perspective mappings MUST record which roles and relations are preserved, transformed, or unresolved. A change in perspective MUST NOT silently change the claim under test.

```yaml
PerspectiveBinding:
  perspective_ref: perspective:subject@1
  organization_snapshot_ref: tree:subject@4
  role_bindings:
    source_subject: node:A@2
    target_subject: node:B@3
  comparison_dimensions: [operating_context, observed_behavior]
  mapping_ref: mapping:AB@1
  unresolved_roles: []
  constraints_ref: constraints:target@2
```

Identifiers are illustrative. An adapter MUST resolve them against the actual SI registry. Multiple perspectives can share the same underlying observation; their results must retain that dependency.

## 4. Two-Ways CCC qualification contract

The forward direction starts with a proposed inherited asset and asks what observations, consequences, or constraints should follow in the target context. The backward direction starts with observations, failures, or residuals and asks which candidate assets, conditions, or alternative explanations are compatible with them.

$$
F_P(h,C)\rightarrow \widehat{O},\qquad
B_P(O,C)\rightarrow \{h_1,h_2,\ldots\}.
$$

These are interface-level descriptions of complementary operations, not a claim that the two operators are mathematical inverses. A forward result may be deterministic, probabilistic, or qualitative. A backward result is generally a set of hypotheses, not a unique cause.

For a diagnostic hypothesis, observing an expected behavior does not prove the hypothesis. If probabilities are available and justified, backward inference must account for base rates and alternative likelihoods. If not, retain a structured set of competing explanations and discriminating tests. Do not manufacture probabilities.

An implementation SHOULD permit backward queries over Boolean combinations of CCC conditions, including conjunctions, disjunctions, and explicit negation where supported. It MUST distinguish an unknown condition from a false one. The expression language, semantics, and version MUST be recorded; unsupported operators return a residual rather than an invented result.

## 5. Qualification operation registry

| ID | Operation | Output |
|---|---|---|
| Q-01 | Perspective Alignment | Role mapping, preserved relations, mapping residuals |
| Q-02 | Forward Consequence Probe | Predicted and observed consequences, discrepancies |
| Q-03 | Backward Candidate Probe | Compatible alternatives, missing conditions |
| Q-04 | Constraint and Counterexample Check | Scoped conflicts and exclusion certificates |
| Q-05 | Controlled Delta Probe | Intervention or simulation record, comparison outcome |
| Q-06 | Evidence Dependency Audit | Root evidence set, dependency groups, unknown dependencies |
| Q-07 | Cross-Perspective Reconciliation | Agreements, conflicts, non-comparable results |
| Q-08 | Scoped Qualification Decision | Outcome, limitations, permission recommendation |

These identifiers form a proposed extensible registry. Operations MAY be executed by different Brain Units, tools, or authorized human reviewers. Their outputs MUST conform to the same evidence and scope contracts. An LLM may propose a test or interpretation; its proposal alone is not an executed test.

## 6. Evidence and result semantics

Each check returns one of `Pass`, `Fail`, `Unknown`, or `NotApplicable`. NotApplicable requires a reason; it is not a pass. Unknown indicates insufficient evidence, unavailable tools, unresolved mappings, or ambiguous outcomes. A check MUST retain its criterion, observation, provenance, and scope.

Evidence records distinguish direct observations, historical records, controlled experiments, simulations, derived interpretations, and model-generated proposals. Simulated results MUST NOT be represented as real-world observations. Negative evidence is retained with the conditions under which it applies.

For a derived result $r$:

$$
Roots(r)=DirectRoots(r)\cup\bigcup_{p\in Parents(r)}Roots(p).
$$

Set union prevents repeated identifiers from inflating the number of original evidence items. It does not establish statistical independence. Dependency groups record shared datasets, instruments, events, model families, or other common causes. Unknown dependence MUST remain unknown. A circular chain of derived claims cannot establish a new root.

Independent evidence, when required, must be acquired rather than inferred from repeated agreement. Multiple model responses using the same source material are not automatically independent.

## 7. Qualification decision and permission gates

The qualification outcome is distinct from the IIE lifecycle state. Use the following proposed outcomes:

| Outcome | Meaning |
|---|---|
| Supported | Required checks pass for the specified use and scope |
| Refuted | A decisive scoped contradiction or hard constraint violation exists |
| Inconclusive | Required checks remain unknown or insufficient |
| Conflicted | Material supporting and opposing findings remain unresolved |
| NotApplicable | The request is outside the declared qualification domain |

A hard constraint conflict MUST block the affected use even if the local inheritability score is high. A conflict between perspectives SHOULD be localized before any reconciliation; it may reveal distinct applicability contexts rather than a single erroneous perspective.

Permissions follow SPEC-001: Discover, Propose Inheritance, Scoped Reuse, Execute, and Recursive Support. They are independent grants, not a numeric ladder. Supported qualification may recommend Scoped Reuse within its declared boundary. Execute additionally requires external authorization, operational checks, and relevant safety controls. Recursive Support additionally requires dependency and path-level qualification. Neither permission is granted by a score or by agreement alone.

A Supported outcome does not automatically integrate an IIE. The authorized integration operation must check current versions, permission scope, and CDE update preconditions. Inconclusive candidates may be deferred or selected for further probing by MTE. Refuted candidates may yield negative intelligence but cannot be reused as positive support in the refuted scope.

## 8. Minimum data contract

```yaml
QualificationRecord:
  schema_version: '0.1.0'
  qualification_id: qual:AB:001
  version: 1
  target_ref: iie:AB@1
  target_kind: IntelligenceInheritanceEdge
  claim: 'A residual comparison method is reusable in context B.'
  selected_assets: [asset:residual_compare@2]
  transformation_plan_ref: transform:AB@1
  context_ref: context:B@3
  intended_permission: ScopedReuse
  perspective_refs: [perspective:subject@1, perspective:object@1]
  success_criteria_ref: criteria:AB@1
  budget_ref: budget:AB@1
  evidence_snapshot_ref: evidence:snapshot:7
  checks:
    - check_id: check:forward:1
      operation: Q-02
      perspective_ref: perspective:subject@1
      criterion_ref: criterion:residual_prediction@1
      outcome: Pass
      evidence_refs: [evidence:sim:17]
      limitations: ['Synthetic test only']
    - check_id: check:backward:1
      operation: Q-03
      perspective_ref: perspective:object@1
      criterion_ref: criterion:alternative_discrimination@1
      outcome: Unknown
      evidence_refs: [evidence:sim:17]
      limitations: ['Alternative cause not discriminated']
  evidence_roots: [evidence:sim:17]
  dependency_groups: [group:simulation_run_17]
  conflicts: []
  residuals: [residual:alternative_cause]
  outcome: Inconclusive
  recommended_permissions: []
  reviewer_ref: reviewer:authorized_demo
  policy_version: qualification-policy@1
  requalification_triggers: [source_version_change, new_counterexample]
  supersedes: null
```

This is a synthetic record, not a reported experiment. Required references MUST resolve to immutable versions or explicitly identified snapshots. The outcome MUST be consistent with the required checks and policy. A record MUST NOT recommend permissions when its intended use remains inconclusive.

## 9. Relational inheritance qualification

Given a source relation $a_1\xrightarrow{r_A}a_2$ and candidate mappings $a_1\sim b_1$, $a_2\sim b_2$, NCII may propose $b_1\xrightarrow{r_B}b_2$. Qualification MUST separately check endpoint roles, relation semantics, direction, required conditions, and target observations. Similar endpoints do not establish the relation.

For a Calling Path, the implementation MUST also examine ordering, intermediate state compatibility, side effects, and cumulative transformation residuals. Locally qualified links may form an invalid path. Where numerical error bounds are justified, use the propagation contract described in NCII-013; otherwise retain explicit structural residuals.

## 10. Synthetic diagnostic example

Consider a simulated conveyor whose speed decreases under load. A historical pump example suggests comparing input demand with measured output. The inherited asset is the comparison method, not the pump-specific diagnosis.

A forward probe predicts a measurable residual when demand exceeds delivered output. A backward probe identifies several compatible explanations: actuator limitation, sensor bias, or increased mechanical resistance. A subject-oriented view helps locate relevant equipment behavior; an object-oriented view helps inspect the measured entities and their relations. Neither view independently proves the cause.

A controlled simulation changes sensor bias while holding other parameters fixed. If this discriminates one explanation, record the simulated evidence and its limits. If the residual comparison is useful across the tested contexts, it may receive scoped reuse qualification for the simulator. The cause remains inconclusive until appropriate discriminating evidence is acquired. Real equipment execution is outside this synthetic example's authorization.

## 11. Bounded qualification algorithm

```text
Qualify(request, policy):
    validate_versions_scope_permissions(request)
    plan = build_required_checks(request, policy)
    record = initialize_record(request)
    while plan.has_pending() and budget_available(request):
        eligible = low_cost_exclude(plan.pending(), record)
        action = MTE.select(eligible, record, remaining_budget)
        if action is None: break
        if not authorized(action):
            record.add_unknown(action, 'authorization missing')
            plan.mark_blocked(action)
            continue
        result = execute_or_request_review(action)
        record.append(result)
        audit_evidence_dependencies(record)
        localize_conflicts_and_residuals(record)
        if decisive_scoped_refutation(record): break
        plan = bounded_replan(plan, record)
    mark_unfinished_required_checks_unknown(record)
    record.outcome = apply_versioned_qualification_policy(record)
    record.recommended_permissions = scoped_permission_review(record)
    persist_immutable_record(record)
    return record
```

The loop MUST charge actual resource usage, bound replanning and retries, and prevent repeated identical probes without a changed condition or explicit rationale. The MTE call is an adapter to the existing selection mechanism, not a proposed replacement formula. Tool failure or budget exhaustion is not negative evidence against the underlying claim.

## 12. Active support acquisition and GIC

Unresolved checks can generate support requests: missing observation, alternative-discriminating test, independent historical evidence, perspective mapping, or expert review. Each request MUST name the residual it addresses and the decision it could change. MTE decides whether acquisition is worthwhile.

For GIC, a qualification record must distinguish permission to explore a candidate segment from permission to use it as recursive support. A segment may support a later segment only within its qualified scope. Cross-cantilever convergence requires a separate joint qualification of the interface and combined path. A shared evidence root must not be counted twice at the join.

## 13. Requalification and reversible updates

Source revisions, transformation changes, context drift, new counterexamples, evidence withdrawal, or policy changes can trigger requalification. A dependency index SHOULD identify affected records and downstream permissions. Suspend affected uses pending review when the previous qualification no longer supports them; preserve unrelated qualified uses.

CDE integration SHOULD retain an update delta and inverse where feasible. Rollback of an internal structure does not undo external actions already executed. Such actions require their own compensation or recovery procedures.

## 14. Service interface

| Operation | Request | Response |
|---|---|---|
| createQualification | target, context, intended use | request reference |
| alignPerspectives | versioned mappings | alignment result |
| planChecks | request, policy | bounded check plan |
| submitCheckResult | check, evidence | immutable result reference |
| auditEvidence | record reference | roots and dependency report |
| reconcilePerspectives | results, mappings | conflict and residual report |
| decideQualification | record, policy | scoped outcome |
| requestSupport | residual, budget | acquisition candidate |
| reviewPermissions | outcome, authorization | permission recommendation |
| requalify | prior record, changed references | new record version |

Mutating operations SHOULD support idempotency keys and optimistic version checks. Read access and execution authority MUST be separately enforced. Failed calls return typed errors and do not silently modify qualification status.

## 15. SQL-friendly storage

Suggested tables are `qualification_request`, `qualification_record`, `qualification_check`, `qualification_perspective`, `qualification_evidence`, `evidence_dependency`, `qualification_residual`, and `permission_recommendation`. Use composite versioned keys for referenced assets and edges, foreign keys for immutable evidence records, and indexes on target, context, outcome, and dependency roots. A transaction should commit the record and its evidence links atomically. Keep raw evidence separate from interpretations; store large artifacts by verified reference.

A recursive query may trace evidence dependencies, but it MUST use cycle detection and a bounded traversal policy. Cached root sets require invalidation when upstream references change. SQL storage is a proposed implementation option, not a requirement that all SI computation occur in a database.

## 16. MVP acceptance tests

| ID | Test | Expected result |
|---|---|---|
| AT-01 | Missing target version | Reject malformed request |
| AT-02 | Forward pass, backward unknown | Inconclusive if both required |
| AT-03 | High score, hard conflict | Block affected use |
| AT-04 | Two views share observation | One root, shared dependency |
| AT-05 | Distinct roots with shared instrument | Preserve dependency group |
| AT-06 | Circular derived evidence | No new evidence root |
| AT-07 | Missing role mapping | Mapping residual |
| AT-08 | Boolean condition unknown | Do not convert to false |
| AT-09 | Opposing perspective findings | Conflict localized |
| AT-10 | Locally valid links, invalid path | Path qualification fails |
| AT-11 | Simulated evidence only | No real-world execution grant |
| AT-12 | Budget exhausted | Unfinished checks unknown |
| AT-13 | Tool failure | No fabricated observation |
| AT-14 | Scoped reuse supported | No automatic Execute grant |
| AT-15 | Recursive support lacks path check | No Recursive Support grant |
| AT-16 | Source version changes | Affected records flagged |
| AT-17 | Repeated identical submission | Idempotent result |
| AT-18 | Failed integration transaction | No partial internal update |

The proposed fixture set contains 30–60 synthetic assets, at least two registered perspectives, shared and independent evidence examples, and intentionally invalid paths. Record false admissions, false exclusions, unresolved conflicts, qualification cost, and requalification latency. No acceptance tests have yet been executed.

## 17. Integration and open residuals

SPEC-008 consumes qualification residuals and cost estimates for MTE-governed selection. SPEC-009 extends evidence accounting and anti-jamming controls. SPEC-010 and SPEC-011 use scoped qualification for GIC segments and support acquisition. SPEC-012 exposes the same contract to LLM–NCII hybrid calls. These links describe planned interfaces; compatibility with the final repository and existing SI implementations requires review.

Open research questions include the appropriate granularity of qualification, efficient cross-perspective conflict localization, calibration of evidence requirements by use, and when active support acquisition outperforms deferral. The registry and decision policy should evolve through controlled experiments, not self-certification.

## 18. Design principle and relay invitation

A perspective is a way to discover and test intelligence, not a license to declare it true. Two complementary directions can reveal more than either direction alone, but their agreement is meaningful only when the underlying conditions and evidence are understood.

Contributors are invited to supply small examples in which a forward inference succeeds while a backward inference fails, or two perspectives agree for the wrong reason. Such examples are valuable negative intelligence and may improve the qualification method itself.

Related NCII papers: [NCII-009](../papers/NCII-009-Multi-Perspective-SOS-and-Relational-Inheritance.md), [NCII-010](../papers/NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md), and [NCII-013](../papers/NCII-013-Growing-Cantilevers-and-Active-Support-Acquisition.md). Planned next specification: [SPEC-008](SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md).

**Evidence status:** Candidate engineering design. No empirical performance or implementation conformance is claimed. The canonical SI interfaces must be checked during integration.
