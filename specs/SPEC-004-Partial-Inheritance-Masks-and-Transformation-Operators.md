# SPEC-004 — Partial Inheritance Masks and Transformation Operators

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## 1. Purpose and scope

A familiar method may be unsuitable as a whole while containing a useful comparison, constraint, operation, or diagnostic question. NCII must therefore support inheritance at a granularity smaller than a complete Node CCC or method. This specification defines a selection mask, dependency resolution, transformation operators, and a controlled candidate construction interface.

It implements the design direction of [NCII-006](../papers/NCII-006-Partial-Full-and-Conditional-Intelligence-Inheritance.md), builds on SPEC-001 through SPEC-003, and supplies primitives for differential-tree inheritance and Growing Intelligence Cantilevers (GIC). It does not redefine CCC, SOS, UTN, MTE, or their existing contracts. All interfaces are proposed for MVP implementation; no experimental acceptance is claimed.

![Partial, full and transformed intelligence inheritance](../figures/Fig-006-Partial-Full-and-Transformed-Intelligence-Inheritance.png)

*Figure 6. Conceptual selection and transformation of intelligence assets. A transformed candidate requires qualification before reuse.*

## 2. Computational separation

The implementation MUST distinguish discovery, selection, transformation, qualification, and integration. A source asset may be discoverable without being executable. A selected fragment may be structurally coherent without being applicable. A successful transformation may preserve syntax while losing meaning. None of these events grants learning admission.

Let `A@v` denote a pinned source asset version, `B` the target context, `P` the source and target Perspective mapping, `M` a mask, and `T` a transformation plan. Define:

$$K_s=\operatorname{Resolve}(A^v,M),\qquad K_c=T_{A\to B,P}(K_s).$$

Here `Resolve` includes dependency checking; `K_c` is a candidate, not a qualified result. The familiar shorthand $T(M\odot K_A)$ denotes selection, not necessarily numerical multiplication. A mask can operate on typed graph fragments, symbolic expressions, structured records, or ordered operations.

Full inheritance means selection of the entire declared asset scope, not all knowledge associated with a node. Partial, full, conditional, transformed, composite, and negative inheritance are descriptive dimensions; several may apply simultaneously. Full selection does not imply full target applicability.

## 3. Addressable intelligence units

A mask MUST address stable, version-specific units rather than arbitrary text offsets when a structured representation exists. Units may be features, constraints, relations, comparison dimensions, operations, method steps, Calling Path fragments, historical observations, negative intelligence, or preferences. These align with the asset registry in SPEC-001.

Each unit has an identifier, kind, payload reference, dependency references, and applicable scope. Nested units may be selected individually only if their parent contract permits independent interpretation. For text-derived units, retain the original span, document version, extraction method, and uncertainty. A language model's segmentation is a proposal, not an authoritative decomposition.

A path fragment MUST retain its entry and exit interfaces, ordering constraints, required state, and side-effect declarations. Selecting the middle of a procedure without these interfaces produces a residual rather than a runnable method.

## 4. Mask semantics

The initial mask vocabulary is:

| Decision | Meaning |
|---|---|
| Include | Explicitly request a unit for inheritance |
| Exclude | Explicitly prohibit a unit from the candidate payload |
| Conditional | Include only under a declared condition |
| Undecided | Preserve as an unresolved selection question |

Unmentioned units default to Undecided unless the request explicitly declares a closed selection scope. Exclude takes precedence over automatic dependency inclusion; a conflict MUST be reported rather than silently overridden. A mask MUST NOT remove provenance, evidence references, mandatory safety constraints, or qualification boundaries merely because they are inconvenient. Metadata necessary to interpret a selected unit is retained even if its associated operational payload is excluded.

A condition evaluates to True, False, or Unknown in a pinned target context. False excludes the conditional unit for that context. Unknown retains a residual and blocks any use requiring the unit until resolved. Unknown is not False and must not be treated as satisfied.

Masks are immutable versioned records. Editing a mask creates a new version or branch. The system records the selection rationale and the excluded material where permitted by access policy. Exclusion does not destroy the source asset.

## 5. Dependency closure

Let `Req(u)` be the mandatory dependencies of unit `u`. For initial included units `S0`, the required closure is the least fixed point:

$$S_{i+1}=S_i\cup\bigcup_{u\in S_i}\operatorname{Req}(u).$$

For a finite pinned graph this terminates using a visited set. The result is a proposed closure, not permission to read or use restricted dependencies. Missing, excluded, inaccessible, or invalidated dependencies are reported as blocking residuals. Optional dependencies are recorded separately and may be proposed by MTE for further exploration.

A dependency cycle is not automatically an error: mutually defined graph entities may be legitimate. However, an executable prerequisite cycle without an initialization contract is blocking, and a cycle of evidence derivations cannot create independent evidence. The resolver MUST distinguish these cases. It MUST enforce depth, unit-count, and time budgets; exhaustion returns an incomplete result, never a falsely complete closure.

## 6. Minimum mask contract

```yaml
InheritanceMask:
  schema_version: '0.1.0'
  mask_id: mask-alignment-001
  version: 1
  source_assets:
    - asset_id: method-alignment
      version: 3
  target_context_ref: fixture-diagnostic@2
  perspective_mapping_ref: map-role-001@1
  selection_scope: closed
  decisions:
    - unit_ref: method-alignment@3/measure-offset
      decision: Include
      rationale: reusable comparison operation
    - unit_ref: method-alignment@3/adjust-actuator
      decision: Exclude
      rationale: target actuator interface differs
    - unit_ref: method-alignment@3/repeat-measurement
      decision: Conditional
      condition_ref: sensor-repeatable@1
  dependency_policy: propose_required_closure
  limits:
    max_units: 30
    max_depth: 5
  provenance:
    proposal_source: synthetic-lab
    parent_mask_refs: []
  residual_refs: []
```

The example identifiers are local synthetic identifiers, not registered UTNs. Production adapters should map them to the applicable identity convention. The contract requires pinned source versions, a target context, explicit selection scope, and auditable decisions. It does not require that all conditions be known at proposal time.

## 7. Transformation operator registry

The following nine operator families are an extensible initial vocabulary. Operators are typed, versioned, and declared with preconditions and postconditions. The registry is not a claim that all transformations can be automated reliably.

| Operator | Purpose | Typical qualification obligation |
|---|---|---|
| Identity | Preserve selected content | Confirm target applicability |
| Rename / Role Map | Align source and target roles | Preserve role meaning and direction |
| Parameterize | Replace constants with parameters | Establish valid domains and units |
| Specialize | Add target-specific constraints | Check consistency and coverage |
| Generalize | Relax or abstract source conditions | Test counterexamples beyond source scope |
| Substitute | Replace a component or operation | Verify interface and behavioral compatibility |
| Compose | Combine multiple selected fragments | Verify joint constraints and dependencies |
| Reorder | Change operation sequence | Check causal, state and side-effect ordering |
| Re-express | Change representation or Perspective | Check information loss and semantic alignment |

Negative intelligence may be selected and transformed by these operators, but a source failure does not establish target failure without a relevant mapping. Likewise a preference may be inherited only as a scoped preference, not converted into an objective constraint without authorization.

## 8. Operator contract and composition

```yaml
TransformationOperator:
  operator_id: role-map
  version: 1
  input_kinds: [Relation, MethodFragment]
  output_kinds: [Relation, MethodFragment]
  parameters_schema_ref: role-map-parameters@1
  preconditions: [roles_resolved, direction_declared]
  postconditions: [mapping_trace_retained]
  loss_model: structural_residual
  side_effect_policy: pure
  inverse_available: false
  qualification_obligations:
    - check_role_compatibility
    - check_relation_direction
    - test_target_counterexample
```

For a plan $T=T_n\circ\cdots\circ T_1$, each intermediate output must satisfy the next operator's input contract. Order is significant; generalizing before specialization can produce a different result from the reverse order. Each step records its input and output references, parameter values, checks, and residuals. A failed step stops the plan or produces an explicitly branched alternative. It MUST NOT silently skip a mandatory check.

Transformation operators construct representations by default. Execution of a physical action, database mutation, or external tool call requires a separate authorized execution interface. A reversible representation delta does not guarantee reversibility of external effects.

## 9. Transformation plan example

```yaml
TransformationPlan:
  plan_id: plan-alignment-001
  version: 1
  mask_ref: mask-alignment-001@1
  steps:
    - operator_ref: role-map@1
      parameters:
        source_reference: cabinet-edge
        target_reference: fixture-datum
    - operator_ref: parameterize@1
      parameters:
        quantity: offset
        unit: mm
        valid_range_ref: fixture-tolerance@2
    - operator_ref: specialize@1
      parameters:
        condition_ref: fixture-isolated@1
  execution_mode: representation_only
  expected_output_kind: MethodFragment
  qualification_obligations:
    - verify_datum_mapping
    - verify_measurement_uncertainty
    - test_repeatability
```

This plan borrows the comparison method of measuring an offset relative to a reference, not the source's adjustment procedure. It deliberately avoids inheriting an actuator operation. The target tolerance must be established from the target context, not copied from the cabinet example.

## 10. Candidate construction and residuals

```text
BuildCandidate(request, budget):
    pin source, target, mask and operator versions
    check discovery and proposal permissions
    validate mask syntax and target conditions
    closure = resolve_dependencies(mask, budget)
    if closure has blocking residuals:
        return incomplete_candidate(closure.residuals)
    candidate = materialize_selected_units(closure)
    for step in transformation_plan:
        if budget exhausted: return deferred(candidate)
        check typed inputs and preconditions
        candidate, trace, residuals = apply_pure(step, candidate)
        record trace and qualification obligations
        if blocking residuals: return incomplete_candidate(residuals)
    preserve evidence roots and dependency groups
    construct Proposed IIE with candidate and trace
    run low-cost exclusion checks
    submit surviving candidate to MTE selection
    return candidate and disposition
```

This is a candidate-construction algorithm, not a replacement for MTE or the IIE lifecycle. A candidate may be useful even when incomplete, provided it is not represented as executable or qualified. Residual types include missing dependency, unknown condition, role mismatch, unit mismatch, unsupported generalization, information loss, interface conflict, and missing evidence.

## 11. Distortion and qualification

Where a numerical transformation has a verified Lipschitz bound $L_i$ and approximation error bound $\epsilon_i$, a path-level error bound may be propagated as $d_i\le L_i d_{i-1}+\epsilon_i$. This requires compatible metrics and justified bounds. Semantic, relational, and method transformations generally require structured residuals rather than invented numerical error estimates.

Two-Ways CCC qualification examines expected target consequences and reverse localization of observations, failures, and competing explanations. These directions are complementary, not automatically independent evidence. A transformed candidate must be checked against target constraints, counterexamples, and controlled Delta experiments as appropriate. Generalization beyond the source's qualified domain creates a new obligation; source qualification cannot simply be copied.

The qualification record distinguishes exploration, scoped reuse, execution, and recursive support permissions. External execution authority remains separate. Recursive support requires path-level checks as described in NCII-013.

## 12. Multi-source composition and evidence conservation

Composition accepts several pinned masks and plans. It MUST preserve the identity and lineage of each fragment, reconcile shared dependencies, and check joint constraints. Two fragments that are individually qualified may be incompatible when combined. A Join Contract is required when composing GIC segments across different support scopes.

The original evidence roots of a composite are the union of its inputs' roots plus genuinely new observations. Repeated transformations or paraphrases do not create new roots. Distinct roots may still be statistically dependent; preserve dependency groups. The output must retain negative evidence and unresolved conflicts rather than averaging them away.

## 13. Integration with IIE, MTE and GIC

The IIE defined in SPEC-003 references the mask, transformation plan, trace, evidence, residuals, and qualification obligations. Its initial state is Proposed, unless a scoped exclusion or deferral is recorded. Changes to source versions, conditions, operator versions, or target context trigger impact analysis and, where required, requalification.

MTE governs whether to invest in closure expansion, alternate masks, transformation plans, or active support acquisition. A local inheritability score from SPEC-002 is only an input. The system should avoid enumerating every subset of a large asset. Start with task-relevant units, use low-cost exclusions, and bound alternative masks and plans. Preserve promising unresolved alternatives without forcing immediate qualification.

For GIC, a small qualified fragment can become a new support only under an explicit support contract. A failed full inheritance can produce a smaller candidate mask, a useful counterexample, or a new gap. This is Granularity Relay: failure at one granularity may guide exploration at another, without implying that smaller fragments are automatically valid.

## 14. Service interfaces and storage

Proposed implementation-neutral interfaces:

| Operation | Result |
|---|---|
| register_mask(mask) | immutable mask reference |
| validate_mask(ref, context) | diagnostics and condition states |
| resolve_closure(ref, budget) | closure, residuals, completeness |
| register_operator(contract) | versioned operator reference |
| validate_plan(plan) | type and precondition diagnostics |
| build_candidate(request, budget) | proposed IIE and trace |
| compare_masks(a, b) | structural selection delta |
| impact_analysis(changed_ref) | affected candidates and supports |
| branch_mask(ref, delta) | new version or branch |
| get_trace(candidate_ref) | authorized transformation lineage |

SQL-friendly tables may include `mask_versions`, `mask_decisions`, `asset_unit_dependencies`, `operator_versions`, `plan_steps`, `transformation_runs`, `transformation_trace`, and `candidate_obligations`. Use composite version keys and foreign keys; index source unit, target context, dependency reference, and IIE reference. A transaction commits a candidate and its lineage together. Idempotency keys should include pinned inputs and plan parameters. Access controls apply to source payloads and trace retrieval. CDE integration records reversible structural deltas; historical records remain auditable.

## 15. Synthetic worked example

A source method for aligning a cabinet contains: U1 select a reference edge; U2 measure offset; U3 compare against tolerance; U4 adjust a hinge; U5 repeat measurement. A fixture diagnostic task has a different actuator and tolerance. Select U1–U3, exclude U4, and conditionally select U5. The dependency resolver finds that U2 requires a calibrated measuring instrument and U3 requires a target tolerance. Neither is automatically inherited from the source.

Role mapping replaces the cabinet edge with a fixture datum. Parameterization makes tolerance a target parameter. If the datum or calibration is unknown, the candidate remains incomplete and MTE may select a low-cost observation. Once the target checks pass, the comparison fragment may receive scoped diagnostic reuse permission. No adjustment action is authorized. If later observations contradict the datum assumption, invalidate the affected qualification and re-evaluate dependent IIEs. The example is illustrative and has not been executed.

## 16. MVP acceptance tests

Use an initial synthetic corpus of 30–60 assets, with typed units, deliberately missing dependencies, alternative role mappings, and known counterexamples. The following tests are proposed, not passed results.

| ID | Test | Required behavior |
|---|---|---|
| T01 | Full mask | Select declared scope only |
| T02 | Partial mask | Preserve selected unit identities |
| T03 | Excluded required dependency | Report blocking conflict |
| T04 | Unknown condition | Preserve residual; deny dependent use |
| T05 | False condition | Exclude conditional unit in context |
| T06 | Missing dependency | Return incomplete closure |
| T07 | Cyclic prerequisites | Detect and classify cycle |
| T08 | Closure budget | Terminate without claiming completeness |
| T09 | Role direction mismatch | Reject or flag incompatible mapping |
| T10 | Unit conversion | Preserve dimensions and record conversion |
| T11 | Invalid reorder | Detect ordering violation |
| T12 | Unsupported generalization | Create qualification obligation |
| T13 | Composite conflict | Detect joint incompatibility |
| T14 | Shared evidence | Deduplicate roots, retain dependencies |
| T15 | Version change | Identify affected candidates |
| T16 | Execution attempt | Require independent authorization |
| T17 | Failed full inheritance | Permit a scoped partial branch |
| T18 | Rollback | Revert structural integration, retain audit history |

Measure closure completeness, false exclusion, invalid candidate admission, candidate duplication, transformation cost, trace completeness, and qualified fragment reuse. Compare full-only transfer, partial selection without closure, and partial selection with closure and typed transformation under matched budgets. Use held-out target contexts to assess generalization. These comparisons do not establish performance until implemented and evaluated.

## 17. Open residuals and Relay invitation

How should granularity be learned rather than fixed? Which transformations can be qualified compositionally, and which require whole-path experiments? Can a system learn better masks from failed inheritance without overfitting to a narrow task family? How can SQL-native implementations preserve fine-grained lineage economically? How should cross-plane role mappings be represented in the existing SOS organization without introducing incompatible taxonomies?

Readers are invited to contribute small examples of a method that fails as a whole but succeeds in part, including the excluded material, missing conditions, transformation, and a counterexample. Such examples can become test fixtures and help evolve the operator registry.

## 18. Related NCII assets and status

- [NCII-006 — Partial, Full and Conditional Intelligence Inheritance](../papers/NCII-006-Partial-Full-and-Conditional-Intelligence-Inheritance.md)
- [SPEC-001 — Node CCC Inheritable Intelligence Assets](SPEC-001-Node-CCC-Inheritable-Intelligence-Assets.md)
- [SPEC-002 — Weak Evidence and Inheritability Scoring](SPEC-002-Weak-Evidence-and-Inheritability-Scoring.md)
- [SPEC-003 — Intelligence Inheritance Edge and Lifecycle](SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md)
- [SPEC-005 — Differential Tree Inheritance Operations](SPEC-005-Differential-Tree-Inheritance-Operations.md)
- [SPEC-010 — Growing Intelligence Cantilever Data Model](SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md)

The registry, schemas, algorithms and acceptance tests are candidate v0.1.0 designs. Later repository assets are planned references; implementation, interoperability checks and empirical validation remain open.

> When a whole method cannot cross a gap, a carefully selected fragment may still become the beginning of a new method — provided its dependencies, transformations and limits travel with it.
