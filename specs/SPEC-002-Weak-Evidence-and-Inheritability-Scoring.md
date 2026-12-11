# SPEC-002 — Weak Evidence and Inheritability Scoring

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## Abstract

This specification defines a proposed interface for discovering and ranking weak-evidence intelligence inheritance candidates between Node CCCs. It separates representational similarity, directional inheritability, resource allocation under MTE, and evidence-based qualification. It supports partial intelligence selection, multiple Perspectives, missing information, negative evidence, and provenance-aware scoring. Its purpose is to make incomplete intelligence computationally useful without allowing attractive similarities or fluent explanations to become unqualified learning assets. All numerical defaults are illustrative engineering choices, not empirically calibrated thresholds or established MTE rules.

![Similarity versus intelligence inheritability](../figures/Fig-005-Similarity-versus-Intelligence-Inheritability.png)

*Figure 5. Similarity is a discovery signal; inheritability is directional and scoped; qualification is a separate process.*

## 1. Scope and specification conventions

This specification operationalizes [NCII-005](../papers/NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md) and consumes the intelligence assets defined by [SPEC-001](SPEC-001-Node-CCC-Inheritable-Intelligence-Assets.md). Its output is a candidate assessment for the Intelligence Inheritance Edge (IIE) lifecycle in SPEC-003. Selection masks and transformation operators are elaborated in SPEC-004. MTE selection and exclusion are governed by SPEC-008; provenance and proliferation controls are elaborated in SPEC-009.

Within this proposed specification, MUST indicates a required property for a conforming implementation, SHOULD a recommended default, and MAY an optional capability. These words do not imply that the specification has been implemented or adopted elsewhere in SI.

The interface MUST NOT redefine CCC, SOS, UTN, or MTE. It MUST NOT treat a retrieval score as a proof, an execution authorization, or a learning admission decision.

## 2. Four distinct computational questions

| Question | Output | Responsible mechanism |
|---|---|---|
| How similar are two representations? | Similarity or distance with metric metadata | Metric / retrieval service |
| What intelligence might transfer, in which direction and under what conditions? | Scoped inheritability assessment | NCII |
| Which candidate deserves resources now? | Selection, deferral, probing or termination | MTE |
| What has actually earned a specified use? | Qualification record and scoped permissions | Qualification and admission services |

A high score in one column MUST NOT automatically imply a high score or permission in another. A low-similarity candidate MAY have high structural inheritability. A highly similar pair MAY be incompatible because of role, units, dependencies, or operating conditions.

## 3. Similarity and distance contracts

For a Perspective P, let x_P(A) and x_P(B) be compatible nonzero vector representations. Cosine similarity is

$$s_P(A,B)=\frac{x_P(A)\cdot x_P(B)}{\|x_P(A)\|\|x_P(B)\|}.$$

Its raw range is [-1,1]. A weak-evidence retrieval band may be defined as

$$\theta_{min,P}<s_P(A,B)<1.$$

For a nonnegative distance d_P, a corresponding candidate band may instead be

$$0<d_P(A,B)<\delta_{max,P}.$$

The two bands are not interchangeable unless a documented transformation establishes their relationship. For unit vectors, squared Euclidean distance equals 2(1-s). This identity does not establish semantic equivalence.

Exact representation matches MUST be handled by a separate retrieval route rather than discarded. Cosine similarity of one can arise from proportional vectors and does not establish equality of the represented objects, roles or methods. A zero vector produces an undefined cosine score, not zero similarity. Distances between incompatible representation versions MUST be rejected or computed through an explicitly qualified alignment.

Each metric record MUST carry metric identifier, representation version, Perspective, raw value, orientation (higher or lower is closer), validity, and normalization version if applicable. Missing or invalid measurements MUST remain distinguishable from valid low measurements.

Thresholds govern search breadth and resource consumption; they do not define truth. A candidate outside a retrieval band MAY enter through relational mapping, historical retrieval, MES-SI calling, LLM proposals, or a qualified structural link.

## 4. Directional inheritability request

The assessed object is not simply a node pair. Define a request

$$r=(A^v,B^w,P,K,M,T,C,U),$$

where A and B are versioned source and target nodes, P is the relevant Perspective, K is a set of source asset references, M is a selection mask, T is a proposed transformation, C is the target constraint context, and U is the intended use.

The assessment is written I(A → B | P,K,M,T,C,U). In general, reversing A and B changes the assessment. Changing the mask, target context, or intended use also changes it. Full inheritance is a special case relative to a declared asset scope, not a claim that all intelligence of a node has been transferred.

The service MUST preserve the request identity and source/target versions. It SHOULD resolve dependencies through SPEC-001 and SPEC-004 before assessing feasibility. A dependency that is unknown MUST NOT be silently treated as satisfied.

## 5. Assessment dimensions

The initial scoring profile uses five dimensions. Each is normalized to [0,1] only under a declared scoring rubric.

| Symbol | Dimension | Meaning |
|---|---|---|
| S | Representational similarity | Compatibility of selected representations under P |
| R | Structural alignment | Preservation of relevant roles, relations, invariants and dependencies |
| E | Supporting evidence | Strength of relevant support under a declared evidence rubric |
| C | Constraint conflict | Severity of known soft conflicts or unresolved compatibility concerns |
| D | Transformation burden | Estimated distortion or cost of adapting the selected intelligence |

Hard conflicts are separate gates, not merely penalties. Examples include a demonstrably incompatible type, an explicitly forbidden operation, or a refuted proposal under unchanged relevant conditions. An uncertain conflict SHOULD be recorded as a residual or a reason to probe, rather than falsely asserted as a hard exclusion.

Transformation burden SHOULD retain separate raw cost and distortion estimates where available. Combining them into D is a ranking convenience only; MTE must receive the underlying resource and risk information. Evidence E is not the number of supporting documents or repeated model responses. It MUST account for scope, provenance, counterexamples, and known dependency among evidence sources.

## 6. Illustrative scoring profile

For complete, valid feature values, an initial local ranking profile is

$$Q=\operatorname{clip}_{[0,1]}(w_s S+w_r R+w_e E-w_c C-w_d D).$$

Illustrative weights are w_s=0.30, w_r=0.40, w_e=0.30, w_c=0.50 and w_d=0.20. These are not learned coefficients, universal constants, probability estimates, or MTE weights. The unclipped score SHOULD also be retained to expose saturation and ties.

A profile MUST specify its identifier, version, feature rubrics, normalization, missing-value policy, weights, and intended task family. Ranking comparisons across profiles MUST NOT be assumed meaningful without calibration.

For missing dimensions, the MVP SHOULD return an interval rather than silently impute a point. Given independent admissible feature bounds [l_i,u_i], the linear score has conservative bounds obtained by using lower bounds for positive terms and upper bounds for negative terms to compute the minimum, and reversing those choices for the maximum. Clip both endpoints. This interval is a range under the declared rubric, not a statistical confidence interval. Dependencies between features may make it loose.

A missing structural alignment assessment, for example, may be represented by [0,1]. A narrower interval requires documented evidence. The result MAY be ranked provisionally by a declared policy, but MUST retain the missing dimensions and MUST NOT imply qualification.

## 7. Evidence accounting and negative intelligence

Evidence references MUST resolve to versioned records with origin identifiers, acquisition method, applicability, and dependency links. Distinct files, Perspectives, or LLM responses do not necessarily constitute independent evidence. The same original observation can support several derived assets without becoming several independent observations.

The assessment MUST preserve counterexamples and conflicting observations. A negative asset may be inherited as a useful exclusion condition, even when the positive method cannot be inherited. A counterexample MUST be scoped to its actual conditions; failure in one context does not establish universal invalidity.

For MVP scoring, group evidence by known common origin or dependency. Unknown independence MUST be marked unknown. The evidence rubric MAY assign conservative ordinal levels (none, indirect, direct scoped, replicated scoped), but MUST NOT interpret these as probabilities. Independent replication requires a defensible acquisition design, not merely a different agent or representation.

## 8. Multi-Perspective and Two-Ways CCC assessment

A candidate may be assessed under several SOS role Perspectives or organizational planes. Each assessment MUST preserve its Perspective and mapping assumptions. An implementation MUST NOT invent canonical SOS role trees from the scoring dimensions.

Forward assessment asks what target observations, relations or operations would be expected if the proposed inheritance were applicable. Backward assessment asks which alternative sources, conditions or explanations could account for the observed target behavior, and which observations could refute the candidate. These directions are complementary, not logical inverses and not necessarily independent evidence.

The MVP SHOULD return a vector of per-Perspective assessments and a conflict register. Any aggregate score MUST identify its aggregation rule and evidence dependencies. A high score in one Perspective MUST NOT cancel a hard conflict in another Perspective relevant to the intended use. Where Perspectives disagree, MTE may choose a discriminating probe, a narrower mask, a new Perspective, or deferral.

## 9. Minimum data contract

The following is a synthetic candidate record, not an experimental result.

```yaml
InheritabilityAssessment:
  schema_version: '0.1.0'
  assessment_id: IA-0001
  request:
    source_node: {id: N-CABINET, version: 1}
    target_node: {id: N-CONVEYOR, version: 2}
    perspective_id: alignment-method-v1
    asset_refs: [{id: A-ALIGN-CHECK, version: 1}]
    mask_ref: MASK-01
    transformation_ref: TRANS-01
    context_ref: CTX-02
    intended_use: candidate_diagnostic_method
  retrieval:
    route: structural_mapping
    metric_id: cosine-v1
    representation_version: embedding-v1
    raw_value: 0.45
    orientation: higher_is_closer
    validity: valid
  profile: {id: local-linear, version: 1}
  features:
    S: {value: 0.45, rubric: similarity-v1}
    R: {value: 0.90, rubric: alignment-v1}
    E: {value: 0.65, rubric: support-v1}
    C: {value: 0.05, rubric: conflict-v1}
    D: {value: 0.15, rubric: burden-v1}
  score:
    raw: 0.635
    clipped: 0.635
    interpretation: local_ranking_only
  hard_gate: pass
  evidence_refs: [EV-001]
  counterexample_refs: []
  independence_status: unknown
  residuals: [target_load_conditions_unverified]
  recommended_probe: verify_alignment_under_target_load
  qualification_status: unqualified
  permissions_granted: []
  lifecycle: Proposed
```

The record MUST NOT grant reuse, execution, or recursive support permissions. `hard_gate: pass` means no configured hard exclusion was established by the checks performed, not that the candidate is safe or valid. Empty counterexample lists mean none recorded, not none exist. Assessment updates MUST create versioned records or auditable deltas; earlier decisions remain traceable.

## 10. Candidate scoring algorithm

```text
Assess(request, profile, budget):
    validate request identity and asset versions
    resolve mask and required dependencies
    check authority to access referenced assets
    evaluate low-cost hard exclusion rules
    if a scoped exclusion is established:
        return exclusion certificate and residuals
    retrieve or compute compatible metric observations
    estimate structural alignment for selected assets
    collect scoped support, conflicts and provenance
    estimate transformation cost and distortion
    represent unknown features as intervals
    calculate score or conservative score interval
    record per-Perspective conflicts and evidence dependencies
    propose discriminating probes if useful
    return versioned assessment without new permissions
```

Each expensive step SHOULD respect the supplied budget and return a partial assessment if interrupted. Missing data MUST be explicit. Repeated calls with the same immutable inputs and deterministic profile SHOULD produce the same result; stochastic components MUST record model/configuration and relevant run identifiers. The algorithm is a proposed interface, not an implemented scoring engine.

## 11. Service interfaces and storage

| Operation | Required behavior |
|---|---|
| `retrieve_candidates(query, metric_profile, budget)` | Return bounded candidate references and retrieval metadata |
| `assess(request, scoring_profile, budget)` | Return scoped assessment or exclusion certificate |
| `compare(assessment_ids, policy)` | Compare compatible assessments; disclose incompatible profiles |
| `propose_probe(assessment_id, budget)` | Return candidate discriminating tests, not execute them |
| `reassess(assessment_id, delta_refs)` | Create a new assessment with traceable changed inputs |
| `submit_to_mte(assessment_ids, task_context)` | Pass scores, costs, residuals and constraints to MTE |

A SQL-friendly implementation MAY use tables `inheritance_request`, `metric_observation`, `assessment`, `assessment_feature`, `evidence_dependency`, `assessment_residual`, and `scoring_profile`. Index source and target version, Perspective, intended use, profile version, and lifecycle. Store raw observations separately from normalized features so recalibration does not overwrite historical evidence. Cache keys MUST include all inputs that affect the assessment, including profile and relevant context versions. Invalidation of a source asset SHOULD trigger reassessment of dependent records.

## 12. Worked synthetic ranking example

Consider a target conveyor alignment problem. Candidate A is a visually similar device whose method assumes an incompatible mounting geometry. Candidate B is a cabinet alignment method with a transferable measurement-and-adjustment fragment. Candidate C is a remote-domain structural analogy with missing support.

| Candidate | S | R | E | C | D | Raw Q |
|---|---:|---:|---:|---:|---:|---:|
| A | .95 | .20 | .30 | .60 | .40 | .075 |
| B | .45 | .90 | .65 | .05 | .15 | .635 |
| C | .25 | .80 | unknown | .10 | .20 | [.305,.605] |

These values are deliberately constructed to illustrate ranking behavior. They are not measured results. If A's incompatibility is established as a hard constraint, A is excluded regardless of its score. B is a promising candidate, not an approved method. C remains a candidate for targeted evidence acquisition. MTE may select C rather than B if the potential value of information or task context warrants it. No physical adjustment is authorized by this example.

## 13. MTE handoff, GIC and anti-jamming

The handoff MUST include the intended use, feature values and missingness, raw and normalized scores, exclusion certificates, estimated resource needs, evidence dependencies, novelty or duplication signals, and proposed probes. MTE retains responsibility for choosing, deferring, terminating, or allocating resources to candidates. A local Q threshold MUST NOT replace MTE.

For Growing Intelligence Cantilevers (GIC), a score can help locate candidate extensions from a frontier. It cannot make a candidate segment into a new anchor. Recursive support requires its own scoped qualification, dependency checks and path-level assessment. A high local score along every edge does not guarantee a valid composed path. Scores MUST NOT be multiplied or summed as probabilities of path correctness.

Anti-jamming controls SHOULD include bounded retrieval, deduplication by scoped candidate identity, limits on recursive expansion, and provenance-aware detection of repeated evidence. A repeated proposal may be reopened if new context or evidence materially changes its residuals. Repetition alone does not increase evidence strength.

## 14. Calibration and evaluation plan

The initial MVP may use 60–120 synthetic or curated assets and a held-out set of 20–30 inheritance tasks. These sizes are proposed starting points, not statistical power calculations. Separate task families and source lineages between development and evaluation to reduce leakage. Use independently reviewed labels for scoped inheritability and hard exclusion, with disagreements retained for adjudication.

Compare similarity-only ranking, structural-only ranking, the combined profile, and the combined profile with missingness and provenance controls. Evaluate ranking recall at a fixed candidate budget, qualified yield, false exclusion rate, qualification cost, duplicate rate, and downstream reuse. Report uncertainty and per-task-family results. If probabilistic calibration is later attempted, define the event, use held-out outcomes, and assess calibration separately; do not relabel Q as a probability.

## 15. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Zero-vector cosine | Undefined metric recorded |
| T02 | Cosine equals one | Exact-match route; no automatic equivalence |
| T03 | Incompatible representation versions | Reject or require qualified alignment |
| T04 | Reverse source and target | Separate directional assessment |
| T05 | Change mask or intended use | Separate request identity |
| T06 | High similarity, hard conflict | Scoped exclusion regardless of Q |
| T07 | Low similarity, valid structural mapping | Candidate remains discoverable |
| T08 | Unknown feature | Interval and missingness retained |
| T09 | Shared evidence origin | No independent-evidence inflation |
| T10 | Scoped counterexample | Conflict retained; no universal rejection |
| T11 | Conflicting Perspectives | Conflict register and possible probe |
| T12 | Profile version changes | Historical score retained; new assessment |
| T13 | High score submitted to MTE | No automatic selection or admission |
| T14 | Source asset invalidated | Dependent assessment flagged for review |
| T15 | Recursive path with high local scores | No automatic recursive support permission |
| T16 | Budget exhausted | Partial result with explicit residuals |

Acceptance requires observable test records and reproducible fixtures. No tests have been executed as part of this specification.

## 16. Open residuals and Relay invitation

Important unresolved questions include the design of structural alignment rubrics across SOS Perspectives, calibration of weak-evidence retrieval bands, reliable estimation of transformation distortion, and the relative value of ordinal versus numerical evidence assessment. It is also unclear how much of the scoring process should be inherited by Node CCCs, links, or callers, and how scoring profiles themselves should evolve under controlled method learning.

Readers are invited to contribute small counterexamples: highly similar objects with incompatible methods, dissimilar objects with transferable method fragments, and cases in which apparently independent evidence shares a hidden origin. A useful contribution should specify source, target, Perspective, selected intelligence, conditions, expected outcome, and an observation that could refute the proposed inheritance.

## 17. Specification status

This document is a v0.1.0 candidate specification. The scoring profile, numerical examples, schema, API and acceptance tests are proposed engineering artifacts. They have not been empirically calibrated, implemented or validated here. The figure reference is reserved for the planned repository figure. The next specification defines the IIE lifecycle that consumes these assessments.

**Design principle:** Similarity opens a door; directional inheritability identifies what might pass through it; qualification determines what may be retained and used.
