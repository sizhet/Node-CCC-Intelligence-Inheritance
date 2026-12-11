# SPEC-001 — Node CCC Inheritable Intelligence Assets

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed Engineering Specification | December 2026

## 1. Purpose and scope

This specification defines the minimum explicit representation of intelligence assets associated with a Node CCC. Its purpose is to make intelligence discoverable, selectively inheritable, transformable, qualified, reusable and revisable without requiring the entire source node to be copied.

A familiar example is learning a useful alignment operation from a bicycle repair experience and adapting it to a cabinet assembly task. The equipment, dimensions and materials differ, but a local operation, an ordering constraint or a diagnostic observation may be useful. The system must be able to represent that fragment independently of the entire experience.

The specification supports NCII-005 through NCII-009 and provides the asset substrate for MTE governance, Growing Intelligence Cantilevers (GIC), and autonomous growing method intelligence in NCII-010 through NCII-016.

![Partial, full and transformed intelligence inheritance](../figures/Fig-006-Partial-Full-and-Transformed-Intelligence-Inheritance.png)

*Figure 6. Conceptual inheritance modes; the figure is explanatory rather than a validated implementation.*

### 1.1 Status and normative language

This is a proposed v0.1.0 interface, not a claim of an implemented or validated system. MUST and MUST NOT denote requirements for a conforming implementation of this proposal; SHOULD denotes a recommended default; MAY denotes an optional capability. All examples are synthetic. Field names and enumerations are proposed interoperability conventions, not replacements for canonical CCC, SOS, UTN or MTE definitions.

### 1.2 Non-goals

This specification does not define a universal intelligence metric, a complete SOS role taxonomy, a new MTE selection rule, a proof calculus, or the internal mechanism of a language model. It does not authorize actions merely because an asset has been retrieved. SPEC-002 defines candidate scoring; SPEC-003 defines inheritance edges and their lifecycle; SPEC-004 defines masks and transformations.

## 2. Conceptual model

A Node CCC may reference a collection of intelligence assets:

```text
NodeCCC(version) -> AssetRef[]
AssetRef         -> IntelligenceAsset(version)
IntelligenceAsset -> Dependencies + Conditions + Evidence + Permissions
```

For a node N at version v, write its associated asset collection as A(N,v). An inheritance request selects a subset K of A(N,v), possibly including assets reachable through explicit dependencies. The target candidate is expressed abstractly as:

$$
K'_B = T_{A\rightarrow B,P}(\operatorname{Select}(K,M))
$$

Here P denotes a Perspective, M a selection mask, and T a proposed transformation. Select is a structural operation, not necessarily numerical multiplication. The expression generates a candidate; it does not establish validity.

The asset collection is not required to be physically embedded in the node. Shared assets may be referenced by multiple nodes. Ownership, association, provenance and inheritance are distinct relations. A node's association with an asset does not establish that it created, validated or owns that asset.

## 3. Asset granularity and kinds

An asset is a versioned, identifiable unit of potentially reusable intelligence. Granularity is determined by the intended use, not solely by byte size or number of CCCs. A small constraint may be more valuable than a complete historical procedure.

| Kind | Illustrative payload | Important boundary |
|---|---|---|
| Feature | Observed attribute or descriptor | Observation is not universal fact |
| Constraint | Required clearance or ordering | Scope and units matter |
| Relation | Typed link between roles | Mapping endpoints alone is insufficient |
| Comparison | Alignment dimension or discriminator | Similarity is not equivalence |
| Operation | Local transformation or action | Preconditions and effects required |
| MethodFragment | Reusable procedure fragment | Dependencies and completion criteria required |
| CallingPath | Ordered or branching calls | Path-level qualification required |
| HistoricalCase | Context, action, outcome | Case is not a general rule |
| NegativeIntelligence | Failure, counterexample, exclusion | Preserve the scope of the negative result |
| Preference | Style or subjective choice | Subject and context must be explicit |

These ten kinds are an initial registry. An implementation MAY extend the registry using namespaced identifiers and a documented payload contract. A causal hypothesis, for example, may be represented as a relation with hypothesis status or as a registered extension kind. An asset may have secondary tags without acquiring incompatible semantics.

### 3.1 Granularity rules

An asset SHOULD be separable when it has a meaningful identity, explicit applicability conditions and a useful qualification target. A fragment MUST NOT silently lose mandatory dependencies when extracted. A composite asset MAY reference several smaller assets, including alternatives. A shared dependency MUST NOT be counted as independent evidence merely because multiple composites reference it.

Full inheritance always means full inheritance of the declared asset or selected scope, not unrestricted inheritance of the source node's intelligence. Partial, conditional, transformed, composite and negative inheritance are non-exclusive descriptions of an inheritance operation, not mutually exclusive asset kinds.

## 4. Minimum data contract

| Field | Type | Requirement |
|---|---|---|
| schema_version | string | Required; interface version |
| asset_id | string | Required; stable logical identity |
| version | string | Required; immutable revision identifier |
| kind | registered identifier | Required |
| title | string | Required; human-readable label |
| source_nodes | NodeRef[] | Required; nonempty association list |
| perspectives | PerspectiveRef[] | Required; nonempty, versioned references |
| payload | object | Required; kind-specific contract |
| granularity | object | Required; declared unit and boundaries |
| dependencies | DependencyRef[] | Required; empty allowed |
| applicability | object | Required; conditions and exclusions |
| provenance | object | Required; origin and derivation references |
| evidence_refs | EvidenceRef[] | Required; empty allowed for proposals |
| qualification | object | Required; scoped qualification records |
| permissions | object | Required; explicit permitted uses |
| residuals | ResidualRef[] | Required; empty allowed |
| lifecycle | enum | Required; asset-level availability state |
| supersedes | AssetRef or null | Optional; prior revision |

An AssetRef contains asset_id and version. A NodeRef contains node_id and version. PerspectiveRef identifies an externally defined Perspective and its version. Resolvers MUST distinguish missing references from explicitly empty collections. A reference to a current or latest revision MAY be used for discovery but MUST be resolved to an immutable revision before qualification or execution.

### 4.1 Illustrative YAML

```yaml
schema_version: '0.1.0'
asset_id: asset:alignment:temporary-reference
version: '1'
kind: MethodFragment
title: Establish a temporary alignment reference
source_nodes:
  - node_id: node:bicycle-adjustment-case
    version: '3'
perspectives:
  - perspective_id: perspective:assembly-method
    version: '1'
payload:
  inputs: [movable_component, stable_reference]
  outputs: [alignment_observation]
  steps:
    - establish_reference
    - compare_component_to_reference
    - record_deviation
  completion_criterion: deviation_recorded
  side_effects: []
granularity:
  unit: method_fragment
  boundary: observation_before_adjustment
  excluded_steps: [apply_force, final_fastening]
dependencies:
  - asset_id: asset:reference-stability-check
    version: '1'
    relation: requires
applicability:
  required_conditions: [reference_is_stable, comparison_is_observable]
  exclusions: [reference_moves_with_component]
  unknown_policy: defer_or_probe
provenance:
  origin_type: synthetic_case
  origin_refs: [case:synthetic-bicycle-001]
  derived_from: []
evidence_refs: []
qualification:
  records: []
permissions:
  discover: true
  propose_inheritance: true
  scoped_reuse: false
  execute: false
  recursive_support: false
residuals: [residual:reference-stability-in-target]
lifecycle: Proposed
supersedes: null
```

This record is discoverable and may be used to propose inheritance. It is not qualified for reuse or execution. Identifiers are illustrative and are not claims about an existing registry.

## 5. Kind-specific payload contracts

Every kind MUST define the semantics of its payload and a validation procedure. The following are minimum proposed fields; additional fields MAY be supplied by a registered extension.

| Kind | Minimum payload |
|---|---|
| Feature | subject role, attribute, value or observation, unit where applicable |
| Constraint | predicate or check reference, bound variables, scope |
| Relation | typed endpoints, relation identifier, direction, conditions |
| Comparison | operands or roles, comparison dimension, procedure, output semantics |
| Operation | inputs, outputs, preconditions, effects, completion check |
| MethodFragment | inputs, outputs, steps or graph reference, completion criterion |
| CallingPath | call graph, entry/exit conditions, dependency and failure handling |
| HistoricalCase | context, observations, actions, outcomes, evidence references |
| NegativeIntelligence | rejected claim or operation, counterexample, scope, reopening conditions |
| Preference | subject reference, preference description, context, observation basis |

A natural-language description MAY accompany any payload. It MUST NOT be treated as an executable procedure unless a separately qualified interpreter or implementation is referenced. Operations with side effects MUST declare them and require external authorization appropriate to the target environment.

## 6. Dependencies and partial selection

Dependencies are typed, versioned references. The minimum dependency vocabulary is `requires`, `alternative`, `conflicts_with`, `derived_from`, and `supports`. Alternative dependencies SHOULD carry an explicit group identifier and satisfaction rule. A support relation does not by itself establish independent evidence.

For a selected asset set S, define its mandatory dependency closure D(S) as the least set containing S and all recursively required assets. A selection is structurally complete only if each required dependency is present, replaced by a qualified compatible dependency, or explicitly marked unresolved. An unresolved mandatory dependency blocks the affected qualified use; it need not block exploratory candidate generation.

A dependency traversal MUST detect cycles and terminate under a configured budget. Cycles in executable prerequisites require a separately defined execution semantics; they MUST NOT be silently interpreted as satisfied. Cyclic derivations MUST NOT create new independent evidence.

## 7. Applicability and Perspective

Applicability conditions are evaluated against a target context using three outcomes: satisfied, violated, or unknown. Unknown MUST NOT be silently converted to satisfied. A violated hard constraint blocks the affected use. Unknown conditions MAY trigger low-risk probing, deferral or a request for additional support, subject to MTE and authorization.

A Perspective reference provides the interpretation under which an asset is expressed, organized or assessed. A change of Perspective MAY expose new inheritance opportunities, but does not automatically preserve meaning or qualification. Cross-Perspective inheritance MUST record the mapping, unmapped roles and residuals. This specification deliberately leaves canonical Subject-SOS role definitions to their owning specifications.

## 8. Provenance and evidence accounting

Provenance records SHOULD identify the originating observation, historical case, experiment, expert contribution, tool output or model proposal, together with derivation references and available timestamps. An LLM-generated proposal is an origin record, not independent empirical confirmation of its own content.

Evidence records MUST be independently identifiable and SHOULD include acquisition context, source, method, limitations and dependency information. Multiple asset references to the same observation MUST preserve the same evidence identity. Distinct observations may still be correlated; independence MUST NOT be inferred solely from distinct identifiers.

A qualification record references the evidence actually used and the tested claim, target scope, method, outcome and residuals. Missing evidence is represented explicitly, not replaced by a default confidence value. Confidence, when supplied, MUST state its semantics and calibration status; it is not interchangeable with evidence status.

## 9. Qualification and permissions

Asset availability and qualification are separate dimensions. Proposed asset lifecycle states are `Proposed`, `Active`, `Suspended`, `Superseded`, `Invalidated`, and `Archived`. These describe registry availability, not the IIE lifecycle defined in SPEC-003.

A qualification record SHOULD contain:

```yaml
qualification_id: qual:example:001
asset_ref: {asset_id: asset:alignment:temporary-reference, version: '1'}
claim: useful_for_observation_before_adjustment
scope: context:synthetic-cabinet-assembly
perspective_ref: {perspective_id: perspective:assembly-method, version: '1'}
method_ref: method:controlled-comparison
outcome: not_tested
supporting_evidence: []
counterevidence: []
residuals: [residual:reference-stability-in-target]
review_trigger: source_or_target_condition_change
```

The illustrative record above is not a successful qualification. Implementations MUST distinguish not tested, supported within scope, refuted within scope, and inconclusive outcomes.

| Permission | Meaning |
|---|---|
| discover | Return asset metadata during retrieval |
| propose_inheritance | Generate a candidate inheritance operation |
| scoped_reuse | Use the asset within a qualified scope |
| execute | Invoke an authorized executable realization |
| recursive_support | Use as a support for further GIC growth within a qualified support contract |

Permissions are upper bounds, not grants of external authority. Effective permission is the intersection of asset permission, qualification scope, caller authorization, target policy and current validity. Recursive support requires path-level and dependency checks described in NCII-013 and SPEC-010/011. Execution and recursive support are not interchangeable.

## 10. Proposed service interface

The following language-neutral interface defines semantic operations, not a required transport protocol.

```text
register_asset(draft, actor) -> AssetRef | ValidationError
get_asset(ref, actor) -> AssetSnapshot | NotFound | AccessDenied
discover_assets(query, perspective, budget, actor) -> CandidatePage
resolve_dependencies(refs, context, budget) -> DependencyReport
check_applicability(ref, context, perspective) -> ConditionReport
propose_selection(refs, mask, target, perspective) -> CandidateSelection
record_qualification(ref, record, actor) -> QualificationRef
revise_asset(ref, delta, actor) -> NewAssetRef
invalidate_asset(ref, reason, actor) -> ImpactReport
```

Discovery MUST return candidate assets, not implicit approvals. CandidatePage SHOULD expose truncation and continuation information. ConditionReport MUST distinguish unknown conditions from violated conditions. CandidateSelection MUST preserve source versions, unresolved dependencies and proposed transformations; creation of an IIE is governed by SPEC-003. Qualification writes MUST be authorized and auditable. Revision MUST preserve the old immutable snapshot.

## 11. Reference selection algorithm

```text
function prepare_inheritance(request, budget):
    candidates = discover_assets(request.query, request.perspective, budget)
    for asset in bounded(candidates, budget):
        if not permitted(asset, 'propose_inheritance', request.actor):
            continue
        selection = select_fragments(asset, request.mask)
        deps = resolve_dependencies(selection, request.context, budget)
        conditions = check_applicability(selection, request.context)
        if reliable_hard_exclusion(conditions, deps):
            record_scoped_exclusion(selection, conditions, deps)
            continue
        emit_candidate(selection, deps, conditions, provenance=asset.provenance)
    return candidates_and_residuals()
```

The algorithm is intentionally incomplete: scoring belongs to SPEC-002, transformation to SPEC-004, MTE selection to SPEC-008, and qualification to SPEC-007. A budget exhaustion result MUST preserve unresolved work rather than falsely reporting that no inheritance opportunity exists.

## 12. Revision, invalidation and CDE integration

An asset revision creates a new immutable version. It SHOULD record a reversible structural delta, the reason for change and affected dependencies. Existing IIEs and qualification records MUST retain their original version references. A change affecting an assumption, required dependency, evidence source or applicability boundary triggers impact analysis and, where necessary, suspension or requalification of dependent uses.

Rollback restores a prior structural state or creates a compensating revision. It cannot undo physical actions or erase historical evidence. Independently supported assets SHOULD remain available even when a related inheritance path is invalidated. An implementation MUST preserve audit records subject to applicable data governance requirements.

## 13. Storage and indexing

An MVP MAY use a relational database or versioned JSON/YAML registry. Suggested logical tables are `asset_revision`, `node_asset`, `asset_dependency`, `asset_perspective`, `evidence`, `asset_evidence`, `qualification`, `permission`, and `residual`. Primary keys SHOULD include logical identity and revision where appropriate. Foreign keys or equivalent integrity checks SHOULD prevent silent dangling references.

Indexes MAY include asset kind, Node CCC association, Perspective, typed dependency, lexical descriptors and metric encoding. Metric similarity is a discovery signal only. A retrieval index MUST NOT overwrite the authoritative payload, qualification or provenance. Access controls MUST apply to indexed representations as well as source records.

## 14. Synthetic example: partial inheritance across equipment

A bicycle adjustment case contains three assets: establishing a stable reference, measuring deviation, and tightening a fastener to a specified torque. A cabinet assembly task may inherit the first two as candidate method fragments. The torque value is excluded because its material and fastener assumptions do not match. The target still needs evidence that the cabinet reference is stable and that the measurement procedure is suitable.

If a controlled comparison supports the observation method in the target scope, scoped reuse may be granted. The torque operation remains excluded for that scope. If later observations reveal movement of the reference, the qualification is suspended or revised. The original bicycle case is not thereby invalidated.

This example demonstrates why asset granularity, applicability, evidence and permissions must be represented separately. It is a design illustration, not an executed experiment.

## 15. Conformance and MVP acceptance tests

| Test | Input or condition | Expected result |
|---|---|---|
| T01 | Missing required asset identity | Registration rejected |
| T02 | Valid proposal without evidence | Discoverable; no qualified use |
| T03 | Partial selection missing mandatory dependency | Residual emitted; qualified use blocked |
| T04 | Hard condition violated | Scoped exclusion recorded |
| T05 | Condition unknown | Probe/defer candidate; no silent approval |
| T06 | Same evidence referenced through two assets | Shared origin preserved |
| T07 | Cyclic dependency | Bounded traversal; explicit cycle report |
| T08 | Source revision changes | Existing references preserved; impact report |
| T09 | Cross-Perspective mapping incomplete | Unmapped roles and residuals recorded |
| T10 | Unauthorized execution request | Denied regardless of similarity or qualification |
| T11 | Candidate retrieval budget exhausted | Partial result with truncation status |
| T12 | Recursive support requested without support contract | Denied or deferred |
| T13 | Invalidation of one dependent branch | Independently supported assets retained |
| T14 | Natural-language method without executable realization | Candidate only; no automatic execution |

The MVP-0 acceptance target is reproducible passing of these deterministic contract tests. MVP-1 adds partial selection and target qualification experiments. Suggested initial fixture size is 30–60 synthetic assets with mixed kinds, shared dependencies, conflicting conditions and multiple versions. This is a proposed test fixture size, not a measured requirement. Report failures, resource costs and unresolved cases alongside passing tests.

## 16. Interfaces with the remaining specifications

- SPEC-002: weak-evidence retrieval and directed inheritability scoring.
- SPEC-003: IIE records and inheritance lifecycle.
- SPEC-004: masks, transformations and dependency-preserving partial inheritance.
- SPEC-005/006: differential-tree operations and weak inheritance network growth.
- SPEC-007: multi-Perspective and Two-Ways CCC qualification.
- SPEC-008/009: MTE selection, low-cost exclusion, provenance and anti-jamming.
- SPEC-010/011: GIC data model, recursive support and active support acquisition.
- SPEC-012: LLM–NCII hybrid interface and active distillation.

## 17. Open residuals and Relay invitation

The proposed contract leaves several important questions open: how to choose useful asset granularity automatically; how to discover implicit dependencies; how to qualify semantic transformations across domains; how to represent subjective intelligence without unjustified generalization; how to calibrate confidence; and how to balance registry maintenance costs against reuse benefits.

Contributors are invited to supply small historical cases, reusable fragments, counterexamples, alternative schemas and executable contract tests. A useful Relay should state the source context, target context, selected intelligence, omitted intelligence, required conditions, evidence and remaining residuals. Failed inheritance cases are especially valuable because they expose boundaries that a successful example may conceal.

The specification is successful only if it helps an implementation distinguish what intelligence is available, what may be inherited, what has earned a particular use, and what remains to be learned.
