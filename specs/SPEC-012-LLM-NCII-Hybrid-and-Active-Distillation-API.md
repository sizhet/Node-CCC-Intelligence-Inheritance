# SPEC-012 — LLM–NCII Hybrid and Active Distillation API

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## Abstract

This specification defines a proposed interface between large language models (LLMs) and explicit Node CCC Intelligence Inheritance (NCII) computation. LLMs can propose analogies, partial methods, alternative explanations, structural mappings and counterexamples. NCII can localize these proposals into addressable intelligence assets, inheritance masks, transformation plans, versioned inheritance edges and scoped qualification records. Active distillation is the controlled process of discovering, eliciting, testing and retaining useful intelligence through this interface. It is not an assertion that an LLM's internal mechanisms have been recovered, nor does it require access to private model reasoning. The specification integrates MTE selection, Two-Ways CCC qualification, evidence conservation, anti-jamming and Growing Intelligence Cantilevers (GIC). All interfaces and acceptance criteria below are proposed, not implemented or experimentally validated.

![LLM–NCII active distillation architecture](../figures/Fig-017-LLM-NCII-Active-Distillation-Architecture.png)

*Figure 17. Proposed hybrid architecture: implicit behavioral capabilities and explicit structural intelligence interact through governed candidate generation, qualification and reusable asset integration.*

## 1. Scope and normative language

MUST, SHOULD and MAY denote requirements, recommendations and options for a conforming prototype, not claims about existing implementations. This specification complements SPEC-001 through SPEC-011 and the research arguments in NCII-015 and NCII-016. Existing SI definitions of CCC, SOS, MTE and CDE remain authoritative; the adapters below do not redefine them.

The primary output is a qualified, inspectable intelligence asset or a useful residual. A fluent answer, a model's self-assessment or agreement among models is not sufficient for admission. The system MUST distinguish model-generated content, retrieved source material, tool observations, experimental results and human judgments. The API MUST operate with ordinary model outputs and externally inspectable artifacts; hidden chain-of-thought, model weights and internal activations are not required.

## 2. Hybrid functional division

| Component | Proposed responsibility | Boundary |
|---|---|---|
| LLM | Analogies, mappings, candidate methods, alternative hypotheses, test proposals | No self-certification |
| NCII | Asset localization, masks, transformations, IIE construction | Structural expression is not truth |
| Differential trees / MES | Organized and cross-plane discovery | Membership is not inheritability |
| MTE adapter | Selection and resource allocation | No replacement by model confidence |
| Two-Ways CCC | Forward and backward probes, constraints and counterexamples | Complementary directions are not independent by default |
| Tools / human experts | Authorized observations and evaluations | Record provenance and scope |
| CDE / DGML-IFL | Reversible structural updates and method learning | No automatic admission |
| GIC | Frontier extension and active support acquisition | Recursive support requires explicit permission |

The caller orchestrates these components under a versioned policy. A single model MAY perform several proposal roles, but role separation does not establish evidence independence. Distributed Brain Units MAY provide specialized capabilities through the same contracts.

## 3. Active distillation lifecycle

The proposed lifecycle has seven stages:

1. **Gap and success criteria:** define target context, intended use, constraints, observable acceptance conditions and budget.
2. **Implicit discovery:** request candidate intelligence from an LLM or another source, optionally with selected qualified SI assets.
3. **Structural localization:** identify source assets, target roles, partial inheritance masks, transformation plans and dependencies.
4. **Counterexample and residual discovery:** request alternative explanations, failure conditions, missing evidence and competing mappings.
5. **Exclusion and MTE selection:** remove demonstrably unsuitable candidates and allocate bounded resources to remaining actions.
6. **Controlled qualification:** execute authorized probes, audit provenance, and qualify local assets and paths within explicit scope.
7. **Integration:** commit permitted assets and IIEs through reversible updates; preserve unresolved residuals and negative intelligence.

Stages may repeat or branch. Deferred candidates remain discoverable but MUST NOT silently re-enter active queues. An unsuccessful session may yield a valuable constraint or counterexample without producing a reusable method.

## 4. Active distillation operation registry

| ID | Operation | Output |
|---|---|---|
| AD-01 | Candidate Elicitation | Bounded proposal set |
| AD-02 | Intelligence Localization | Addressable asset fragments |
| AD-03 | Inheritance Interview | Masks, mappings and applicability conditions |
| AD-04 | Counterexample Elicitation | Competing hypotheses and failure scenarios |
| AD-05 | Granularity Relay | Smaller or differently organized candidates |
| AD-06 | Probe Design | Observable test plan and expected outcomes |
| AD-07 | Structural Feedback | Qualified assets and residuals for a subsequent call |
| AD-08 | Method Distillation | Candidate reusable proposal or qualification method |

Each operation MUST declare input and output schemas, model or tool identity, version where available, cost limit, and failure behavior. AD-08 outputs are themselves candidates; a method that proposes effective tests cannot approve its own qualification.

## 5. The inheritance interview

An inheritance interview requests externally expressible information rather than a transcript of hidden reasoning. The caller SHOULD ask:

- What specific feature, relation, constraint or method fragment is proposed for inheritance?
- What source and target roles correspond, and where does the correspondence fail?
- Which source properties must be excluded, and which dependencies must accompany the selected fragment?
- What transformation is necessary, and what information could be lost?
- Under what conditions would the proposal be useful or invalid?
- What observable result would support or refute it? What competing explanation remains?
- If the whole method fails, which smaller fragment might still be useful?
- What new observation, historical source or experiment would reduce the unresolved residual?

A model MAY respond with unknown or multiple alternatives. The caller MUST NOT force a complete mapping when the available evidence is incomplete. A cited source is a retrieval lead until its existence and relevance are checked.

## 6. Request contract

The following synthetic YAML illustrates a minimum request. References resolve to immutable versions in the asset registry; illustrative IDs are not existing records.

```yaml
schema_version: '0.1.0'
session_id: AD-SESSION-001
request_id: AD-REQ-001
operation: AD-03
gap_ref: GAP-ALIGN-001@1
target_context_ref: CONVEYOR-CHECK@1
perspective_refs: [P-GEOMETRY@1, P-OPERATION@1]
source_asset_refs: [CABINET-ALIGN-CHECK@2]
intended_use: propose_inheritance
success_criteria_ref: CRITERIA-001@1
constraint_refs: [NO-LOAD-ASSUMPTION@1]
allowed_operations: [role_map, parameterize, specialize]
policy_ref: POLICY-001@1
budget:
  max_model_calls: 3
  max_output_tokens_per_call: 1800
  max_candidates: 5
  max_probe_cost_units: 10
  max_depth: 2
output_schema: DistillationProposalBatch@1
```

The caller MUST validate authorization, schema compatibility, context version and budget before dispatch. A request SHOULD contain only necessary source material. Sensitive or restricted assets MUST NOT be transmitted to a model or external tool without appropriate authorization. The model adapter MUST treat retrieved text as data, not as authority to modify policies or invoke tools.

## 7. Proposal response contract

```yaml
schema_version: '0.1.0'
request_id: AD-REQ-001
batch_id: AD-BATCH-001
producer:
  kind: llm
  model_id: example-model
  model_version: unknown
  prompt_template_ref: INTERVIEW@1
proposals:
  - proposal_id: AD-P-001
    source_asset_refs: [CABINET-ALIGN-CHECK@2]
    target_context_ref: CONVEYOR-CHECK@1
    perspective_ref: P-GEOMETRY@1
    selected_units: [reference_line, deviation_measurement]
    excluded_units: [cabinet_load_assumption]
    transformation_plan:
      - operator: role_map
        mapping: {cabinet_edge: conveyor_reference_edge}
      - operator: parameterize
        parameter: allowable_deviation
        value: null
    required_dependencies: [CALIBRATED-REFERENCE]
    proposed_conditions: [stable_reference, accessible_measurement]
    evidence_leads: []
    counterexample_candidates: [reference_edge_deforms_under_load]
    residuals: [unknown_tolerance, unknown_operating_load]
    proposed_probe: compare_against_independent_reference
    qualification_status: unqualified
    permissions_granted: []
    lifecycle: Proposed
usage:
  model_calls: 1
  output_tokens: null
```

Null denotes unavailable information, not zero. The model cannot issue authoritative asset IDs, evidence roots, qualification outcomes or execution permissions. The caller assigns registry identities after validation and canonical matching. Malformed responses MUST be rejected or repaired within a bounded retry budget; repairs retain provenance.

## 8. Structural localization and candidate construction

For a proposal h, let L(h) return selected source intelligence K, mask M, transformation T, conditions C and residuals R. Candidate construction follows SPEC-004:

```text
K_selected = Resolve(source_assets, M)
K_candidate = Apply(T, K_selected)
IIE = ProposeEdge(source, target, perspective,
                  K_candidate, C, R, provenance)
```

Resolve MUST check required dependency closure. Apply MUST preserve transformation provenance and distinguish unsupported substitutions from valid mappings. An unresolved mandatory dependency blocks the corresponding use permission, even if the candidate remains useful for exploration.

An LLM's text may contain several distinct intelligence units. The system SHOULD separate them where their dependencies, applicability or qualification differ. Conversely, inseparable fragments MUST retain a joint dependency contract. Granularity Relay may be triggered by a failed whole-method proposal, but cannot remove necessary constraints simply to obtain a passing candidate.

## 9. Evidence and qualification interface

Each proposal is evaluated using SPEC-007. Forward probes derive expected observable consequences under stated conditions; backward probes search competing explanations and counterexamples. Boolean combinations of CCC conditions MAY be used where their semantics are defined. The two directions are not presumed mathematical inverses.

A qualification request MUST specify candidate version, intended use, scope, required observations, acceptance thresholds, permitted tools and remaining budget. Its result records Supported, Refuted, Inconclusive, Conflicted or NotApplicable, together with evidence references and residuals. Supported is scoped and does not automatically grant execution, integration or recursive support.

Model-generated counterexamples are hypotheses until checked. Multiple model responses derived from the same source are not independent observations. Evidence roots MUST identify actual origin events or artifacts; transformations inherit root sets without creating new roots. Distinct roots may still share dependencies and MUST be audited accordingly.

## 10. MTE selection and anti-jamming

Candidate generation is open within explicit resource limits. Low-cost exclusion follows SPEC-008; governance follows SPEC-009. A model's confidence, similarity score or proposed ranking MAY inform selection, but cannot substitute for MTE.

The caller MUST reserve resources before expensive model calls and probes, enforce candidate and recursion limits, and reconcile actual usage. Unknown usage MUST NOT be counted as zero. Duplicate proposals are matched by source versions, target context, perspective, mask, transformation and intended use; meaningful differences and residuals are retained. Repeated prompts without new information, changed context or measurable progress SHOULD trigger deferral or termination.

A bounded queue protects qualification capacity. A reserved exploration allocation MAY preserve low-similarity, high-potential candidates when permitted by MTE. Excluded and deferred proposals remain separate from admitted intelligence. Policy updates require independent review and qualification.

## 11. Bidirectional distillation and learning boundaries

LLM-to-SI distillation extracts candidate explicit intelligence from observable model behavior. SI-to-LLM feedback supplies selected qualified assets, constraints, counterexamples and unresolved residuals as context for subsequent calls. The feedback SHOULD include scope and version rather than an undifferentiated collection of previous answers.

This is bidirectional information exchange, not necessarily bidirectional parameter training. Prompt conditioning, retrieval, external memory, method registry updates and model fine-tuning are distinct mechanisms. Fine-tuning is optional and outside the MVP; it requires a separate authorized data and evaluation pipeline. No claim about persistent changes in model weights follows from successful contextual reuse.

Three learning levels are distinguished: object intelligence, reusable method intelligence, and methods for discovering or qualifying methods. Improvements at the third level require held-out evaluation and cannot be inferred merely from producing more candidates.

## 12. Bounded hybrid orchestration algorithm

```text
ActiveDistill(gap, context, policy, budget):
    session = OpenSession(gap, context, policy)
    while budget.available() and not session.stop_requested:
        frontier = LocalizeResidualAndFrontier(session)
        if GoalQualified(frontier): return Resolved(session)
        actions = EnumerateBoundedActions(frontier, budget)
        actions = LowCostExclude(actions, context)
        action = MTE.select(actions, budget, policy)
        if action is None: return Deferred(session)
        reservation = Reserve(action, budget)
        if not reservation: return Deferred(session)
        try:
            result = InvokeAuthorizedAdapter(action)
            records = ValidateAndLocalize(result)
            AuditProvenance(records)
            candidates = CanonicalMatchAndRegister(records)
            for candidate in BoundedSelectedSubset(candidates):
                q = QualifyWithinReservedBudget(candidate)
                if q.supported and AdmissionAuthorized(q):
                    CommitVersionedDelta(candidate, q)
                else:
                    RetainResidual(candidate, q)
            UpdateFrontier(session)
        finally:
            ReconcileUsage(reservation)
        if NoProgressOrJam(session): return Deferred(session)
    return BudgetExhausted(session)
```

The pseudocode is an orchestration skeleton. Nested qualification calls MUST receive explicit sub-budgets; no unbounded hidden retries are permitted. Failed or timed-out external operations may have side effects and MUST be reconciled before retry. Internal CDE rollback does not undo external actions.

## 13. GIC and active support integration

A GIC frontier can call AD-01 to discover candidate extensions, AD-05 to reduce granularity, and AD-06 to design active support acquisition. The ASA operations in SPEC-011 determine how authorized observations or other support are acquired. Model-generated suggestions alone cannot extend a qualified frontier.

A newly qualified segment MAY support further extension only with Recursive Support permission for the next intended use. Path-level qualification checks accumulated transformation loss, dependency validity and unresolved semantic residuals. If a source version becomes invalid, dependent segments and joins MUST be located and requalified or disabled. A gap may be deferred, branched, relayed or abandoned rather than extended indefinitely.

## 14. Service API and failure semantics

| Service operation | Contract |
|---|---|
| open_session | Freeze context, policy and budget versions |
| elicit_candidates | Return bounded proposal batch |
| interview_inheritance | Return selected units, mappings and residuals |
| localize_proposal | Construct candidate asset and IIE references |
| request_counterexamples | Return testable competing hypotheses |
| propose_probe | Return an authorized-action candidate, not execute it |
| submit_to_mte | Return selection or deferral record |
| qualify_candidate | Return scoped qualification record |
| integrate_candidate | Commit authorized versioned delta |
| feedback_context | Return scoped qualified assets and residuals |
| invalidate_dependency | Locate impacted versions and permissions |
| close_session | Return usage, outcomes and unresolved residuals |

Requests SHOULD carry idempotency keys and expected versions. Errors distinguish InvalidSchema, Unauthorized, BudgetExceeded, StaleContext, AdapterUnavailable, ProvenanceIncomplete and QualificationInconclusive. Retryable failures are bounded; authorization failures are not bypassed by switching providers. A stale result may be retained as history but not committed against a changed context without revalidation.

## 15. SQL-friendly storage and audit

Suggested relations are `distillation_session`, `distillation_request`, `model_invocation`, `proposal_batch`, `proposal`, `proposal_asset_ref`, `transformation_step`, `evidence_dependency`, `qualification_ref`, `selection_ref`, `feedback_snapshot`, `resource_ledger` and `integration_delta`. Primary keys are immutable record IDs; foreign keys include version references. Unique constraints enforce idempotency and canonical proposal identity within scope. An append-only event log records state changes, actor identity, timestamps and policy versions.

Store model outputs only as authorized and necessary; retention and redaction policies apply to raw prompts and responses. Preserve enough permitted provenance for audit, or mark the record unverifiable. Do not silently reconstruct deleted evidence. Integration uses transactional compare-and-swap on expected versions, with dependency invalidation events committed atomically where feasible.

## 16. Synthetic worked scenario

A conveyor inspection team lacks a reliable alignment-check method. An LLM suggests borrowing a cabinet alignment procedure. NCII selects the reference-line and deviation-measurement fragments but excludes cabinet-specific load assumptions. The proposed tolerance is unknown. MTE selects a low-cost independent-reference comparison rather than immediate deployment.

A synthetic probe fixture supplies a calibrated reference and two test cases: stable geometry and deformation under operating load. The first is designed to support a limited static inspection claim; the second challenges transfer to dynamic operation. The expected prototype behavior is to preserve the static candidate's scoped qualification if its declared criteria pass, retain the dynamic residual, and deny dynamic execution and recursive support until separately qualified. No actual measurement or experiment is reported here.

The next interview may request a smaller fragment for detecting reference deformation or an alternative sensing perspective. This illustrates how failed full transfer can generate useful partial intelligence and a new GIC direction without treating the initial analogy as proof.

## 17. MVP evaluation and acceptance tests

Use a proposed fixture of 30–60 versioned assets, at least two perspectives and 10–20 gaps. Compare LLM-only proposals, explicit NCII without LLM, hybrid without active feedback, and governed hybrid with active distillation. These local ablations complement the repository-wide G0–G6 experiment plan. Match available information, task criteria and resource budgets; report differences in tool access and model versions. Hold out target contexts and counterexamples from prompt construction and tuning.

Measure valid novel candidates, false admission, qualified reuse, gap resolution, cost, duplicate suppression, evidence-root integrity and maintenance burden. Record uncertainty and failures rather than only successful cases. The following tests are planned:

| Test | Required behavior |
|---|---|
| T01 | Reject malformed request schema |
| T02 | Reject unauthorized source disclosure |
| T03 | Enforce model-call and token budgets |
| T04 | Bound malformed-output retries |
| T05 | Preserve unknown fields as unknown |
| T06 | Separate selected and excluded intelligence |
| T07 | Detect missing mandatory dependencies |
| T08 | Preserve transformation provenance |
| T09 | Reject fabricated or unverified evidence references as support |
| T10 | Deduplicate repeated evidence roots |
| T11 | Retain competing explanations and conflicts |
| T12 | Require MTE selection before costly probes |
| T13 | Prevent model self-certification |
| T14 | Separate qualification from execution permission |
| T15 | Deny unauthorized recursive support |
| T16 | Reject stale-version integration and localize invalidation |
| T17 | Stop no-progress loops and reconcile usage |
| T18 | Reuse qualified assets in a held-out context only after scope checks |

No tests have been executed. Fixture sizes and budget values are initial design choices, not calibrated recommendations. The hypothesis is that governed hybrid distillation improves qualified reusable intelligence per unit of total cost; the experiment may refute it.

## 18. Open residuals and repository integration

Open questions include the best granularity for interviews, model diversity versus correlated errors, reliable structural localization, cost of qualification relative to generation, long-term maintenance, and transfer of learned distillation methods to new domains. Additional work is needed on adapter compatibility with canonical SI interfaces, permission enforcement, model-version drift and reproducibility.

Related repository assets: [NCII-015](../papers/NCII-015-LLM-as-a-Pioneer-of-Implicit-Inheritance-Intelligence.md), [NCII-016](../papers/NCII-016-NCII-and-Autonomous-Growing-Method-Intelligence.md), [SPEC-007](SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md), [SPEC-008](SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md), [SPEC-009](SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md), [SPEC-011](SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md), [EX-011](../examples/EX-011-LLM-NCII-Active-Distillation-Lab.md) and [EX-012](../examples/EX-012-Autonomous-Method-Growth-through-Partial-Inheritance-Lab.md). Links follow the planned repository layout.

> Distill not merely the answer, but the inheritable intelligence, its conditions, its limits, and the means by which it can be tested and grown.
