# NCII-006 — Partial, Full and Conditional Intelligence Inheritance

**Node CCC Intelligence Inheritance (NCII)**  
**Research Relay Piece · v0.1.0 · December 2026**  
**Status:** Proposed structural model and engineering design; empirical validation pending.

## Abstract

When a person learns from another person, the acquired intelligence is rarely an exact copy of everything the source knows. A carpenter borrows a clamping technique without adopting an entire workshop procedure. A student learns a proof strategy without inheriting the assumptions of every theorem to which it has previously been applied. An engineer borrows a feedback mechanism from another domain while changing its units, timing and safety constraints. Even an unsuccessful experiment can contribute intelligence by revealing what should not be repeated.

This paper develops a fine-grained model of intelligence inheritance between Node CCCs. It distinguishes full, partial, conditional, transformed, composite and negative inheritance as overlapping operational descriptions rather than mutually exclusive natural kinds. It proposes explicit intelligence assets, selection masks, transformation operators, applicability contracts and Intelligence Inheritance Edges (IIEs). Weak evidence may initiate a candidate, but qualification, MTE-governed selection and controlled integration determine whether that candidate becomes reusable intelligence. The model provides a potential engineering foundation for Growing Intelligence Cantilevers, autonomous method learning and Human–AI Collective Learning. All algorithms and examples are proposals, not reports of validated performance.

![Fig-006 — Partial, Full and Transformed Intelligence Inheritance](../figures/Fig-006-Partial-Full-and-Transformed-Intelligence-Inheritance.png)

*Figure 6. Different portions of source intelligence may be selected, transformed and qualified for a target context. The figure represents a proposed architecture.*

## 1. From everyday borrowing to a computational problem

Consider learning to cook from a friend. One may inherit the order in which ingredients are added, a way of recognizing readiness, or a warning against excessive heat. The original recipe may be unsuitable because the available ingredients differ. Nevertheless, a small part of its intelligence remains useful.

This everyday observation motivates the Small-Change Hypothesis developed in NCII-002: small, incomplete intelligence assets may be particularly important resources for adaptation and growth. Their value is not proportional to their size. A single constraint can prevent an expensive failure; a short procedure fragment can unlock a previously inaccessible solution path.

The computational problem is therefore not simply whether node A resembles node B. It is which intelligence of A may be useful to B, in what form, under which conditions, and with what evidence. NCII-005 separates similarity from directed inheritability. The present paper makes the object of that inheritance explicit.

## 2. A Node CCC as an addressable intelligence container

For the purposes of this proposal, let a Node CCC expose a versioned collection of intelligence assets:

$$
N_A^{(v)}=(id_A,v,\mathcal K_A,\mathcal R_A,\mathcal P_A).
$$

Here, $\mathcal K_A$ is an addressable asset collection, $\mathcal R_A$ records relations and dependencies, and $\mathcal P_A$ identifies supported Perspectives. This is an interface abstraction, not a requirement that every implementation store all intelligence in a single node. Assets may be references to external observations, procedures, executable functions or other nodes.

| Asset kind | Illustrative content | Possible inheritance |
|---|---|---|
| Feature | Shape, behavior or measured attribute | Comparison dimension |
| Constraint | Preconditions, limits, incompatibilities | Guard or exclusion rule |
| Relation | Dependency, ordering, correspondence | Structural mapping |
| Rule | Conditional implication | Context-qualified rule |
| Operation | A local computational action | Adapted operation |
| Method fragment | A portion of a Calling Path | Reusable procedure segment |
| Evidence | Observation or experiment reference | Evidence access, not a new independent observation |
| Failure knowledge | Counterexample or failed configuration | Negative inheritance |
| Preference | Style or subjective criterion | Optional target-specific preference |
| Organizational asset | Perspective or grouping criterion | Candidate organization method |

Each asset should have an identity, version, type, provenance, applicability boundary, dependencies and evidence status. An executable asset additionally needs an interface and side-effect contract. The same asset may be referenced by multiple nodes without being copied physically.

An asset is not necessarily indivisible. A method fragment can itself contain smaller assets. Granularity is a decision made relative to a task, not a fixed property of intelligence.

## 3. Six overlapping inheritance descriptions

| Description | Operational meaning | Everyday example |
|---|---|---|
| Full | All assets in a declared scope are inherited | Reusing an entire tested checklist in an equivalent setting |
| Partial | A proper subset or projection is inherited | Borrowing only a clamping technique |
| Conditional | Use is restricted by explicit predicates | Applying a recipe only within a temperature range |
| Transformed | Selected intelligence is adapted to the target | Changing units and interfaces |
| Composite | Intelligence from several sources is assembled | Combining a scheduling rule with a safety guard |
| Negative | A failure or exclusion lesson is inherited | Avoiding a previously unsuccessful configuration |

These descriptions are not six disjoint classes. An inheritance may simultaneously be partial, conditional, transformed and composite. Negative inheritance may itself be full with respect to a narrowly defined failure record.

A useful implementation separates scope, applicability, transformation, source cardinality and polarity into distinct fields. A human-readable label can then be derived from these fields without forcing a candidate into a single category.

## 4. Full inheritance is scope-relative

Let $U_A(P,g)$ denote a declared source asset scope under Perspective $P$ and granularity $g$. Let $J$ denote the selected assets. Full selection means $J=U_A(P,g)$; partial selection means $J$ is a nonempty proper subset of that scope.

Full selection does not imply full successful inheritance. If a required dependency cannot be mapped or a target constraint fails, the complete scope has not been qualified. An implementation should distinguish full selection, full candidate construction and full qualified inheritance.

Even full qualified inheritance does not establish global equivalence between nodes. A target may inherit every asset of a specified inspection procedure without inheriting the source's physical characteristics, historical evidence or unrelated methods. Completeness is always relative to the declared contract.

A strict hierarchical relation can supply a powerful candidate-generation rule. For instance, a verified universal property of a class may apply to a verified member under the relevant logical assumptions. But operational methods, exceptions and defeasible properties need additional qualification. Membership alone does not guarantee that every source asset is inheritable.

## 5. Partial inheritance and selection masks

A selection mask identifies the intelligence proposed for inheritance. For an ordered asset inventory, a simple binary mask is $m_i\in\{0,1\}$. More generally, a mask is a typed selector over asset identifiers, subfields, relations and procedure fragments.

$$
J=\operatorname{Select}(\mathcal K_A,M,P,g).
$$

The notation $M\odot\mathcal K_A$ may be used informally for selection, but it is not necessarily numerical multiplication. A real implementation should support explicit identifiers and dependency-aware projections.

A continuous selection weight may prioritize inspection of an asset. It must not silently weaken a hard safety constraint or be interpreted as a calibrated probability of correctness.

### 5.1 Dependency closure

An attractive fragment may depend on a less visible prerequisite. A feedback controller, for example, may depend on a sampling interval and a sensor calibration. Selecting the controller without those dependencies can create a misleading appearance of reuse.

Define $D(J)$ as the transitive required dependency closure. The candidate builder must either map every required dependency, provide a qualified substitute, or mark the candidate blocked. Optional dependencies can remain residuals if the declared contract permits them.

A dependency cycle should be represented as a jointly qualified component or resolved explicitly; it must not cause unlimited recursive retrieval.

### 5.2 Granularity refinement

If a selected method fails in the target, the system need not reject all of its intelligence. It may refine the mask, isolate the conflicting step and propose a smaller fragment. Conversely, repeated successful use of several fragments may justify a candidate composite asset. Both operations require fresh qualification for the changed scope.

This gives partial inheritance a direct connection to differential-tree refinement and Dynamic Growing Method Learning.

## 6. Transformation operators

The selected intelligence often needs adaptation before it can be evaluated in the target.

$$
K'_B=T_{A\rightarrow B,P}(J;C_B,\mu).
$$

Here $C_B$ is the target context and $\mu$ is an explicit mapping between source and target roles, variables, units or interfaces. $K'_B$ is a candidate, not an established target capability.

| Operator | Purpose | Example failure mode |
|---|---|---|
| Identity | Preserve an asset unchanged | Hidden context mismatch |
| Rename / role map | Align corresponding roles | Reversed causal direction |
| Projection | Retain selected fields or steps | Lost dependency |
| Unit / scale conversion | Adapt quantitative expression | Incompatible dimensions |
| Parameter adaptation | Change a permitted parameter | Operation outside valid range |
| Structural mapping | Preserve a relation pattern | Superficial analogy |
| Procedure adaptation | Replace or reorder compatible steps | Broken precondition |
| Composition | Combine multiple candidate fragments | Conflicting assumptions |
| Guard insertion | Restrict applicability | Guard not observable |

Each operator should declare its domain, output type, required conditions, expected invariants, known losses and validation obligations. A lossy transformation is not necessarily invalid, but the lost information must not be represented as preserved.

Operator composition is not generally commutative. Converting units before applying a threshold may produce a different result from applying an unconverted threshold first. Store the ordered transformation trace and qualify the composed result, not merely its individual operations.

## 7. Conditional inheritance and three-valued applicability

An applicability contract is a set of predicates on the target context:

$$
\Gamma_B(x)=\bigwedge_{j=1}^{r}c_j(x).
$$

For engineering use, predicates should support true, false and unknown. A false hard predicate excludes the candidate for the current context. An unknown predicate creates a verification obligation; it does not count as true. Soft preferences may influence MTE selection but must be distinguished from hard predicates.

Qualification of a conditional asset establishes support for a claim within its tested or logically justified domain. It does not establish that every future invocation satisfies the contract. Runtime guards should be checked again where relevant, especially after changes in the environment or asset version.

A conditional asset can remain useful even when its guard is false today. It may be deferred or indexed for another context rather than deleted globally.

## 8. Composite and negative intelligence

Composite inheritance permits a target to obtain different fragments from different sources. One source may provide a procedure, another a boundary condition, and a third a failure lesson. The assembled candidate must be checked for type compatibility, shared assumptions, ordering constraints and joint behavior.

Individual qualification does not imply composite qualification. Two safe operations may be unsafe when executed together. Two individually plausible explanations may rely on the same observation and therefore fail to supply independent support.

Negative inheritance transfers a scoped lesson from a failure. For example, an observed failure under a particular load and temperature may justify a warning or a targeted test. It does not automatically prove that the same method fails under every load and temperature.

Negative intelligence can contribute to low-cost exclusion, but its strength depends on the relevance of the failure context and the quality of the evidence. A previously refuted candidate may be reconsidered when its material assumptions change. The earlier failure record should remain available.

## 9. Intelligence Inheritance Edge (IIE)

![Fig-010 — Intelligence Inheritance Edge and Lifecycle](../figures/Fig-010-Intelligence-Inheritance-Edge-and-Lifecycle.png)

*Figure 10. A proposed versioned relationship connecting selected source intelligence to a target, with evidence, conditions and lifecycle management.*

The IIE is an explicit record of a directed inheritance proposal or qualified relationship. It may connect nodes within a differential tree, across branches or outside any existing tree. The following illustrative YAML is a conceptual record, not a normative schema; SPEC-003 and SPEC-004 will refine it.

```yaml
id: IIE-example-006
sources:
  - node: source-controller
    version: 3
    scope: local-feedback-method
    selected_assets: [error-rule, sample-period, saturation-guard]
target:
  node: target-controller
  version: 1
perspective: feedback-control
scope_mode: partial
conditional: true
polarity: constructive
transformations:
  - operator: role-map
    mapping: {source_error: target_error}
  - operator: parameter-adaptation
    parameter: gain
    proposed_value: 0.2
applicability:
  - target_units_verified
  - sampling_interval_compatible
  - actuator_limits_verified
evidence:
  similarity: null
  structural_alignment: candidate
  supporting_observation_ids: []
  counterexample_ids: []
  dependency_ids: []
confidence: null
status: Proposed
unresolved_residuals:
  - target_dynamics_not_yet_tested
provenance:
  origin: illustrative-design
version: 1
reversible: true
```

The numeric gain is illustrative, not a recommendation for a physical controller. Confidence remains null until an appropriate estimation or qualification process supplies it. The record preserves source identity and version so that later changes can trigger requalification.

## 10. Operational lifecycle and local integration

Conceptual boundaries between transmission, circulation and inheritance can remain soft, as discussed in NCII-004. Operational states must be explicit.

A proposed lifecycle is:

`Proposed → Selected → Probing → Qualified → Integrated`

Alternative transitions include `Excluded`, `Deferred`, `Branched`, `Invalidated` and `Archived`. A selected candidate may be deferred when resources become unavailable. A qualified candidate may remain unintegrated when its expected value is insufficient. A previously integrated asset may be invalidated or branched when new evidence appears.

Qualification records what is supported, by which evidence, and within what scope. Integration is a separate local decision to make the asset available for reuse. Integration may take the form of a reference, a guarded local copy, an adapted executable method or a new local asset with inherited provenance.

Rollback should restore a consistent local state and mark dependent assets for review. For irreversible external actions, rollback of the intelligence record does not undo physical consequences; such actions require separate safeguards and authorization.

## 11. Weak evidence, Two-Ways CCC and MTE governance

Similarity can locate candidate sources, but inheritability is directed and asset-specific. A source may provide a useful constraint to a target even when the two nodes have low overall similarity. Conversely, high similarity can hide an incompatible dependency.

The proposed processing order is:

1. Retrieve potential sources using metric, differential-tree or multi-plane organization.
2. Construct a scoped mask and transformation proposal.
3. Apply cheap, reliable exclusions: type incompatibility, false hard guards, duplicates without new residuals and relevant established refutations.
4. Submit remaining candidates to MTE-governed selection and resource allocation.
5. Apply Two-Ways CCC qualification and controlled probes as appropriate.
6. Integrate, defer, branch or reject according to evidence and local value.

Two-Ways CCC here means complementary forward and reverse examinations of a candidate mapping. Forward examination asks what source intelligence predicts or enables in the target. Reverse examination asks what target requirements, observations or counterexamples constrain the proposed inheritance. Agreement is evidence, not automatically a logical proof; both examinations may share assumptions.

MTE is the governing selection mechanism in this research program. A local inheritance score may inform it but must not replace it. Cheap exclusions should themselves be auditable, especially when approximate filters risk excluding useful low-similarity candidates.

## 12. A minimal candidate-processing algorithm

```text
PROPOSE_INHERITANCE(source, target, perspective, task, budget):
    scope = declare_scope(source, perspective, task)
    masks = propose_masks(scope, target, budget.generation)
    for mask in bounded(masks):
        selected = dependency_closure(select(scope, mask))
        proposal = propose_mapping_and_transform(selected, target)
        edge = record_candidate(proposal, source.version, target.version)
        if reliable_low_cost_exclusion(edge):
            record_exclusion(edge, reason, context)
            continue
        enqueue_for_MTE(edge)
    for edge in MTE_select(queue, budget.qualification):
        result = qualify_with_two_ways_CCC_and_probes(edge)
        record_evidence_and_residuals(edge, result)
        if result.supports_declared_contract:
            mark_qualified(edge)
            if local_admission_policy(edge):
                integrate_versioned_asset(edge)
        else:
            defer_branch_or_exclude(edge, result)
    return recorded_edges_and_residuals
```

The pseudocode deliberately leaves MTE and domain qualification as interfaces. A generic implementation cannot infer a valid safety contract merely from a similarity score. Generation, qualification and maintenance budgets should be independently tracked.

## 13. Worked example: inheriting a feedback method

Consider a synthetic software simulation in which a source method adjusts an input using an error signal. Its assets are an error calculation, a proportional update, a sampling interval, a saturation guard and a historical performance observation. A target simulation has different dynamics and limits.

A full-copy candidate would transfer all five assets as though the source conditions were unchanged. A partial candidate instead selects the error calculation and update structure, maps the variables, retains the guard requirement and proposes a new target-specific parameter. The source performance observation is retained as provenance, not treated as a target performance measurement.

A simple illustrative target model is $y_{t+1}=y_t+u_t$ with $u_t=k(r-y_t)$, before saturation. The error evolves as $e_{t+1}=(1-k)e_t$. Under this idealized model, convergence for nonzero initial error requires $0<k<2$. If the target instead has gain $a$, the corresponding condition becomes $0<ak<2$. Delays, noise and saturation can change the analysis further.

The example demonstrates why a structural method may be inheritable while its original parameter is not. It also illustrates the distinction between an analytically supported result under a toy model and evidence for a real implementation. No physical experiment is claimed.

## 14. Gaps cantilevers and recursive support

At an intelligence frontier, a complete solution may not exist in any accessible source. Partial inheritance allows the system to propose a small extension rather than wait for a complete method.

A Growing Intelligence Cantilever (GIC) segment should identify its gap, anchor, selected assets, transformations, qualification evidence, new support and unresolved residuals. A qualified segment may become a support for a subsequent extension, provided its scope covers the new use.

Repeated inheritance can accumulate distortion. A chain of locally plausible transformations is not necessarily globally valid. Path-level qualification, independent observations, active support acquisition and rollback are therefore essential. A copied evidence identifier must not become a new independent observation simply because it has passed through another node.

MTE should also decide whether a gap deserves further investment. Some gaps can be deferred, bypassed or relayed to another Brain Unit. The objective is useful frontier expansion, not maximum chain length.

## 15. LLM–SI collaboration and growing method intelligence

An LLM may propose source analogies, candidate masks, role mappings, missing guards and counterexamples. These are useful hypothesis-generation capabilities, not evidence that the model internally implements the NCII architecture.

An SI component can make proposals explicit, check typed contracts, retain provenance, schedule controlled experiments and preserve qualified method fragments. Active distillation can ask which parts of a proposed method are essential, which can change, what assumptions are hidden and what counterexample would invalidate the mapping.

The resulting intelligence may grow in external assets and shared research methods without any update to the LLM's parameters. This is also relevant to Human–AI Collective Learning: a research group can inherit a useful experimental design from a prior project without inheriting its conclusions. Repeated qualified reuse may contribute to growing comparative advantage, a hypothesis rather than an established productivity law.

## 16. MVP design and testable hypotheses

Construct a small versioned asset inventory with deliberately varied target contexts, known dependencies and independently defined qualification criteria. Include cases where full reuse is valid, where only a subset is valid, where a transformation is required and where no useful inheritance exists. Keep test targets separate from the cases used to tune retrieval and ranking.

| Group | Candidate strategy |
|---|---|
| B0 | Strict hierarchy and declared full reuse |
| B1 | Similarity retrieval with whole-asset copying |
| B2 | Partial masks and dependency closure |
| B3 | B2 plus transformations and conditional guards |
| B4 | B3 plus multi-source and negative inheritance |
| B5 | B4 plus MTE governance and path-level support |

All groups should use the same final evaluation criteria and comparable resource budgets. Unsafe or invalid candidates should be evaluated in a sandbox rather than executed in consequential environments. Ablations should separate the effect of masks, guards, transformations and selection policy.

Proposed hypotheses:

- H006-1: Dependency-aware partial inheritance increases qualified target coverage relative to whole-asset copying under matched budgets.
- H006-2: Explicit guards reduce out-of-scope reuse errors relative to unguarded reuse.
- H006-3: Typed transformations improve qualified cross-context reuse compared with identity-only transfer.
- H006-4: Composite and negative inheritance improve gap resolution in selected tasks without unacceptable qualification cost.
- H006-5: Provenance-aware path qualification reduces unsupported recursive inheritance compared with local-only checks.

Measure qualified coverage, false admission, false exclusion, dependency violations, generation and qualification cost, independent evidence count, rollback frequency, retained reuse value and gap resolution. Report denominators and uncertainty; do not count multiple copies of one qualified asset as independent discoveries. Null or negative results should remain part of the research record.

## 17. Open residuals and Relay invitation

Several issues remain open: how to choose asset granularity automatically; how to discover hidden dependencies; how to qualify lossy transformations; how to compare conditional contracts across Perspectives; how to represent subjective preferences without turning them into universal rules; and how to allocate resources between further refinement and abandonment.

Readers need not be specialists to contribute. Describe a situation in which you borrowed only part of someone else's method. Identify the source, the target, what you retained, what you changed, what you deliberately excluded and how you learned whether it worked. Failed borrowings are particularly valuable because they expose missing conditions and misleading similarities.

For engineers, a useful Relay is a small reproducible example with explicit source assets, masks, transformations, guards and a counterexample. For researchers, a useful Relay is a competing model or a test that could falsify one of the hypotheses above.

## 18. Research positioning and conclusion

Analogical reasoning, case-based reasoning, transfer learning, software component reuse and defeasible reasoning offer relevant precedents. The proposed contribution of NCII is not the invention of borrowing or adaptation, but their organization around addressable CCC intelligence assets, directed inheritance, explicit lifecycle, MTE governance and recursive frontier growth. A systematic literature and novelty review remains necessary.

Full intelligence inheritance is useful where the declared scope and conditions genuinely support it. Partial intelligence inheritance expands the space of possible learning. Conditional and transformed inheritance make that space operationally meaningful. Composite and negative inheritance add sources of constructive and corrective growth.

The central principle is that intelligence need not travel as an indivisible package. It can travel in fragments, change form, acquire new support and become a resource for subsequent intelligence — provided the receiving system knows what it has inherited, what remains uncertain and what it is entitled to build upon.

## Repository connections

- [NCII-001 — Overview](NCII-001-Node-CCC-Intelligence-Inheritance-Overview.md)
- [NCII-005 — Weak Evidence and Intelligence Inheritability](NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md)
- [NCII-007 — Multi-Directional Inheritance in Differential Trees](NCII-007-Multi-Directional-Inheritance-in-Differential-Trees.md)
- [SPEC-001 — Node CCC Inheritable Intelligence Assets](../specs/SPEC-001-Node-CCC-Inheritable-Intelligence-Assets.md)
- [SPEC-003 — Intelligence Inheritance Edge and Lifecycle](../specs/SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md)
- [SPEC-004 — Partial Inheritance Masks and Transformation Operators](../specs/SPEC-004-Partial-Inheritance-Masks-and-Transformation-Operators.md)
- [EX-007 — Similarity versus Inheritability Delta Lab](../examples/EX-007-Similarity-versus-Inheritability-Delta-Lab.md)
- [Research validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Repository links and figure references follow the planned v0.1.0 structure; some destinations may not yet exist. This paper contains proposed models, illustrative calculations and experiment designs, not empirical results.*
