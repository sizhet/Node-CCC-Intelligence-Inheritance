# NCII-012 — Weak-Evidence Inheritance and Gaps Cantilever Engineering

**Node CCC Intelligence Inheritance (NCII)**  
**Release:** v0.1.0 | **Document:** Core Research Paper 012  
**Status:** Research proposal; computational architecture and validation plan, not an experimentally validated algorithm.

## Abstract

When people encounter a problem for which no complete solution is available, they rarely begin from nothing. They borrow a fragment of a familiar method, imitate an operation, compare a neighboring case, or investigate a possible relationship. Such fragments may be insufficient to solve the original problem, yet sufficient to establish a new position from which further exploration becomes possible. This paper proposes Growing Intelligence Cantilever (GIC), an engineering paradigm for extending Structural Intelligence (SI) into identified knowledge and method gaps through weak-evidence Node CCC intelligence inheritance. The proposal combines partial intelligence selection, multi-directional localization, low-cost exclusion, MTE-governed resource allocation, Two-Ways CCC qualification, active support acquisition, and reversible structural growth. It distinguishes candidate extensions from qualified support and makes cumulative distortion, evidence dependence, and stopping conditions explicit. The central hypothesis is that useful intelligence frontiers can sometimes be expanded systematically without waiting for a complete solution to be discovered by chance. A controlled MVP is proposed to test this hypothesis against strict inheritance, similarity retrieval, and nonrecursive alternatives.

![Fig-013 — Weak-Evidence and Gaps Cantilever Engineering](../figures/Fig-013-Weak-Evidence-and-Gaps-Cantilever-Engineering.png)

*Figure 013. Proposed architecture: an established anchor supports candidate extensions; only appropriately qualified extensions may become support for further growth. The illustration is conceptual, not experimental evidence.*

**Keywords:** CCC, weak evidence, intelligence inheritance, structural residual, Gaps cantilever, MTE, method learning, active support, Structural Intelligence.

## 1. An everyday beginning

Imagine a technician facing an unfamiliar machine that stops intermittently. A complete diagnostic method is unavailable. Nevertheless, the technician remembers that a different machine once failed under load because a connection became unstable. The old explanation cannot simply be copied. Its useful fragment is the idea of comparing behavior under different loads while observing the relevant connection.

This fragment suggests a controlled observation. If the observation is informative, it may establish a new diagnostic foothold. The technician can then borrow another fragment, perhaps a method for distinguishing an electrical fault from a mechanical disturbance. A sequence of individually incomplete contributions can eventually yield a usable diagnostic method.

The important intelligence is not necessarily the original solution. It is the capacity to identify what can be borrowed, what must be changed, what must be tested, and what can legitimately support the next step.

NCII-002 calls such small, reusable contributions *small-change intelligence*. This paper asks whether their systematic circulation and qualification can provide an engineering mechanism for exploring gaps.

## 2. The historical difficulty of Gaps cantilever engineering

Within the SI research program, a Gaps cantilever describes the extension of established intelligence toward an incompletely understood region. The difficult question has been how to produce the next useful extension when the necessary method, classification, or relation is not already known.

Strict hierarchical transfer can be effective when an appropriate parent and its applicable inheritance conditions are available. However, a gap often exists precisely because these structures are incomplete. Similarity search can locate neighboring experience, but does not by itself determine which intelligence fragment is transferable or how it should be qualified.

Consequently, an investigator may wait for an insightful analogy, an unexpected observation, or an external contribution. Such events remain valuable, but relying on them alone gives little control over exploration cost, direction, or repeatability.

The proposed advance is to treat weak-evidence inheritance as a callable source of candidate cantilever segments. It is an architectural advance in the SI research program, not a claim that gap solving has already been automated or that the underlying ideas have no precedents.

## 3. What constitutes a Gap?

A Gap is a scoped structural residual relative to a task, a Perspective, and the intelligence currently available. It is not simply an empty database field or an assertion that something unknown exists.

| Gap type | Illustrative missing intelligence | Possible resolution criterion |
|---|---|---|
| Representation | A relevant observation has no suitable CCC expression | A usable, discriminative representation |
| Relation | Two observations are known but their relationship is unclear | A qualified relation with stated scope |
| Method | A desired transformation has no available procedure | A tested procedure satisfying task constraints |
| Direction | Several next steps are possible but their value is unclear | A justified next action or informative probe |
| Organization | Cases exist without an adequate organizing structure | A qualified organizing relation or candidate tree |
| Evidence | A plausible explanation lacks discriminating support | Independent observation or experiment |

A Gap record should identify the task, current state, desired capability, known constraints, unresolved questions, resolution criteria, and resource limits. A gap may be deferred, narrowed, reformulated, or routed around rather than filled directly. RDI supplies a complementary framework for residual localization and directional guidance.

## 4. From weak evidence to candidate extension

Let $A$ be a source Node CCC, $B$ a target CCC or partially represented frontier state, $P$ a Perspective, and $C$ the target constraints. For normalized similarity $S_P$, an illustrative weak retrieval band is

$$\theta_{min}<S_P(A,B)<1.$$

For a nonnegative distance $D_P$, an analogous retrieval band may be written as

$$0<D_P(A,B)<\delta_{max}.$$

These bands are retrieval policies, not necessary conditions for inheritance. Exact matches may also supply candidates; low-similarity sources may be discovered through relational alignment, language, or other organizational planes. Cosine similarity of one does not establish semantic equivalence. Thresholds are Perspective-dependent resource controls.

Given a selected source asset subset $M(K_A)$ and a transformation $T$, a candidate extension is

$$k'=T_{A\rightarrow B,P}(M(K_A)).$$

Its directed inheritability depends on the selected asset, transformation, target context, dependencies, and constraints. It is not identical to similarity and is not necessarily symmetric. The output is a candidate, not a proof or an automatically admitted method.

## 5. The cantilever metaphor and its limits

A physical cantilever extends from an established support. An intelligence cantilever similarly begins with intelligence that is sufficiently qualified for a particular use and attempts to reach a region where useful intelligence is missing.

The analogy is deliberately limited. Intelligence has no universal mechanical load law; support is contextual and may be revised. A candidate can be explored in a sandbox without being treated as reliable support. Multiple branches can coexist, converge, or fail. A qualified segment may support one operation but not another.

The metaphor is valuable because it directs attention to the difference between reaching farther and establishing a reliable basis for further extension.

## 6. GIC computational objects

| Object | Meaning |
|---|---|
| Gap | Scoped unresolved task or structural residual |
| Anchor | Existing intelligence qualified for a declared use |
| Frontier | Current boundary between established capability and unresolved exploration |
| Segment | Proposed or qualified extension, with transformation and dependencies |
| Support | Evidence or capability that justifies a specified use of a segment |
| Residual | Remaining mismatch, uncertainty, conflict, or missing capability |

A segment can reference one or more Intelligence Inheritance Edges (IIEs). An IIE describes a directed, versioned inheritance relation; a segment describes its role in a particular gap exploration. The same IIE may be reused in several cantilevers under different applicability conditions.

Illustrative record (the detailed contract is reserved for SPEC-010):

```yaml
segment_id: SEG-012-01
gap_id: GAP-012-01
anchor_refs: [ANCHOR-01]
frontier_ref: FRONTIER-01
inheritance_edge_refs: [IIE-01]
perspective: diagnostic-method
selected_assets: [controlled-comparison]
transformation: adapt-observation-variable
applicability_constraints: [safe-test-range, observable-response]
support_refs: []
residuals: [mechanism-not-established]
status: Proposed
qualified_use: null
version: 1
reversible: true
```

An empty support list must not be interpreted as evidence of validity. Source versions, evidence dependencies, and the exact qualified use should be recorded before integration.

## 7. Candidate extension primitives

NCII provides several complementary ways to produce the next candidate segment.

| Primitive family | Contribution to a cantilever |
|---|---|
| Upstream exploration | Discover an abstraction, origin, or missing prerequisite |
| Downstream exploration | Discover a specialization, consequence, or possible outlet |
| Sibling borrowing | Reuse a local operation from a neighboring case |
| Cross-branch transfer | Locate a useful fragment in a distant organizational branch |
| Cross-granularity transfer | Decompose a method or assemble smaller assets |
| Relational inheritance | Transfer a candidate relation or constraint pattern |
| Negative inheritance | Avoid a known failure or propose a discriminating test |
| Multi-source composition | Combine complementary fragments under compatibility constraints |

These families overlap and can be implemented through the primitive registry rather than treated as mutually exclusive classes. A useful extension may involve no pre-existing differential tree. Conversely, repeated qualified inheritance may suggest a new organizing relation, as discussed in NCII-008.

## 8. A five-stage growth cycle

**G0 — Identify Gap and Anchor.** Establish what is missing, what is already qualified, and what would count as progress.

**G1 — Generate Weak-Evidence Extensions.** Retrieve, select, transform, and combine small intelligence assets. Preserve source references and applicability assumptions.

**G2 — Exclude, Select and Qualify.** Apply inexpensive reliable exclusions, use MTE to choose worthwhile candidates and probes, and qualify selected extensions through appropriate tests.

**G3 — Establish New Support.** Integrate a qualified segment only for its demonstrated scope. Update the frontier and residuals. An informative failed probe can also produce qualified negative intelligence without establishing the proposed positive segment.

**G4 — Recursive Growth and Branching.** Reuse qualified support, obtain new independent support, revise earlier assumptions, branch, defer, or terminate.

These are process stages, not organizational maturity levels or mandatory sequential states. A probe may send the system back to G0; an unresolved segment may remain deferred while another branch proceeds.

## 9. Formal computational skeleton

Let $K_t$ denote the versioned intelligence state, $G_t$ the current gap set, and $F_t$ the scoped frontier. For a set of Perspectives $\mathcal P_t$:

$$C_t=\operatorname{NCII}(F_t,G_t,\mathcal P_t,K_t).$$

$$C'_t=\operatorname{Exclude}(C_t;K_t,\text{constraints}).$$

$$A_t=\operatorname{Select}_{MTE}(C'_t;G_t,\text{budget}).$$

$$\Delta K_t^+=\operatorname{Qualify}(A_t;K_t,\text{observations}).$$

$$K_{t+1}=\operatorname{Update}(K_t,\Delta K_t^+).$$

Update may add, revise, invalidate, or branch intelligence. It is not necessarily monotonic set union. Candidate and failed-probe records are maintained separately from admitted positive intelligence. Recompute the frontier and gap set after every relevant update.

This notation specifies functional responsibilities rather than executable implementations. MTE retains its governing role; no local inheritance score substitutes for its selection rules.

## 10. MTE governance and low-cost exclusion

Open candidate generation is compatible with selective learning. Candidates that violate a known hard constraint, have an incompatible interface, duplicate an existing proposal without additional residual value, or reproduce a refuted proposal under unchanged conditions should be screened early when the exclusion is reliable and inexpensive.

Low similarity alone is not a sufficient exclusion certificate. Nor is missing evidence necessarily a contradiction. Record uncertain candidates as deferred or eligible for a probe rather than falsely refuted.

MTE governs the choice among remaining extensions, including whether to explore a new source, acquire evidence, refine granularity, revisit an earlier segment, or stop. A weakly supported but potentially valuable extension may justify a small controlled experiment. A strongly supported but irrelevant extension may not justify further resources.

This distinction is essential to avoid Candidate Jam, Qualification Jam, Structural Pollution, and Recursive Jam (NCII-011).

## 11. Two-Ways CCC and qualification

A forward comparison asks which source intelligence could contribute to the target gap. A reverse comparison asks which target requirements, observations, and counterexamples support or contradict the proposed contribution. These operations need not be logical inverses.

Qualification may involve dependency checks, comparison with competing explanations, controlled Delta experiments, simulation, formal reasoning, or domain-specific observation. The appropriate test depends on the asset and intended use.

For example, a borrowed diagnostic test may be qualified as a useful discriminator without qualifying the causal explanation that originally motivated it. This limited qualification is sufficient for certain next steps and insufficient for others.

## 12. Path-level qualification and active support

A chain of individually plausible extensions does not necessarily constitute a reliable method. Transformations may discard assumptions, introduce errors, or change the meaning of inherited assets. Dependencies may be shared across apparently independent segments.

For a path $\pi=(s_1,\ldots,s_n)$, define a qualification predicate relative to use $u$:

$$Q(\pi,u)=\operatorname{Check}(\text{scope},\text{compatibility},\text{dependencies},\text{evidence},\text{end-to-end behavior}).$$

This is not a probability formula. Even if every segment passes a local check, the path may fail because their scopes do not compose. Path-level tests are therefore required before relying on the combined method.

Active Support Acquisition seeks new observations, independent historical cases, alternative Perspectives, controlled experiments, or cross-support from another qualified branch. Repeated citation of the same observation does not create independent evidence. When a source changes or a contradiction appears, dependent segments must be marked for requalification and, where necessary, rolled back.

NCII-013 develops these mechanisms in greater depth.

## 13. A worked conceptual example

Consider a simulated conveyor whose stopping behavior varies with operating load. The goal is to develop a diagnostic procedure that separates two candidate causes: a load-sensitive sensor disturbance and a controller timeout. No complete diagnostic procedure is initially available.

| Step | Borrowed intelligence | Qualification or outcome |
|---|---|---|
| Anchor | Existing ability to record synchronized sensor and controller events | Assumed available in the simulation |
| Segment 1 | Controlled load comparison borrowed from another diagnostic method | Test whether the observations are repeatable within a safe simulated range |
| Segment 2 | Event-order comparison borrowed from a timing-analysis method | Test whether sensor changes precede timeout events; order alone does not prove causality |
| Segment 3 | Intervention-based discrimination borrowed from experimental design | Vary simulated sensor disturbance and timeout independently |
| New support | A reproducible discriminating observation | Qualify only the diagnostic distinction demonstrated by the intervention |
| Residual | Unknown behavior under combined disturbances | Defer or open a new branch with a defined budget |

Suppose a candidate proposes increasing the operating load beyond the allowed range. It is excluded by a hard constraint. Suppose another candidate repeats the same event log analysis under a new name. It adds no independent evidence and is merged or deferred. A third candidate proposes a controlled simulated intervention; MTE may prioritize it because it could distinguish the competing explanations.

The example illustrates how partial intelligence can produce a sequence of useful footholds without copying an entire historical method. No simulation has been run and no diagnostic accuracy is claimed.

## 14. Bounded algorithm

```text
explore_gap(gap, intelligence, budget):
    frontier = locate_frontier(gap, intelligence)
    while budget.remaining() and not resolved(gap):
        candidates = generate_bounded_NCII(frontier, gap, intelligence)
        eligible = reliable_low_cost_exclusion(candidates)
        action = MTE_select(eligible, support_options, budget)
        if action is STOP or DEFER:
            break
        result = execute_bounded_probe_or_qualification(action)
        budget.record_actual_cost(result)
        record_provenance_and_residuals(result)
        if result.supports_declared_use and path_compatible(result):
            intelligence = reversible_integrate(intelligence, result)
        else:
            preserve_failure_or_defer(result)
        requalify_affected_dependencies(intelligence)
        frontier, gap = recompute_frontier_and_gap(intelligence, gap)
    return intelligence, gap, exploration_trace
```

Generation, probing, and requalification must each have enforceable limits. An implementation should terminate when no eligible action remains, when progress stalls under a defined policy, or when the remaining budget cannot support the next operation. Candidate exploration may occur in a sandbox; unqualified segments cannot silently become production anchors.

## 15. Multi-plane exploration and system integration

| SI component | Proposed responsibility |
|---|---|
| RDI | Identify residuals and possible directions |
| Differential trees and metric encoding | Locate relevant intelligence at useful granularities |
| MES-SI | Discover responsive sources across organizational planes |
| NCII | Select and transform inheritable intelligence fragments |
| MTE | Govern selection, resource allocation, and stopping |
| Two-Ways CCC | Support contextual qualification and counterexample discovery |
| CDE / DGML-IFL | Manage reversible updates and growing method intelligence |
| GIC | Coordinate frontier extension and recursive support establishment |

These are proposed integration responsibilities, not evidence that a unified implementation exists. LLMs can propose analogies, transformations, missing prerequisites, and competing explanations; explicit SI structures can retain provenance, scope, tests, and versioned results. LLM fluency is not itself qualification.

Multi-source and multi-plane convergence is developed in NCII-014. It may allow two cantilevers to meet at a shared qualified relation, but convergence must not be inferred from similarity alone.

## 16. MVP design and baselines

Construct a small synthetic benchmark of partially specified diagnostic, planning, and data-transformation tasks. Provide a versioned inventory of CCC assets, some organized and some unorganized. Hide selected method components to create gaps with known reference resolutions; include ambiguous and deliberately unresolvable gaps.

Compare the following local experimental arms under matched total budgets and identical task access:

| Arm | Capability |
|---|---|
| B0 | Strict hierarchy and rule transfer |
| B1 | Similarity retrieval with the common qualification protocol |
| B2 | Partial and transformed NCII inheritance, one-step exploration |
| B3 | Recursive NCII with MTE governance and path qualification |
| B4 | B3 plus active support acquisition |

These local arms are distinct from the repository-wide G0–G6 experimental groups. Use held-out task families, fixed random seeds where applicable, and the same acceptance criteria. Record generation, qualification, maintenance, and evidence acquisition costs. Include ablations of low-cost exclusion, provenance checks, and path qualification. Independent evaluation should assess whether admitted intelligence actually satisfies its declared use.

## 17. Evaluation and falsifiable hypotheses

Measure gap resolution rate, qualified extension depth, useful frontier coverage, false admission rate, cost per resolved gap, independent support acquisition, rollback frequency, and subsequent reuse. Depth counts qualified transitions under a fixed granularity policy; splitting one step into many does not demonstrate greater progress. Report unresolved gaps and failed branches, not only successful paths.

| Hypothesis | Test and potential falsification |
|---|---|
| H12-A | Partial inheritance increases qualified gap coverage over strict transfer at matched cost; no improvement or excessive false admission counts against it. |
| H12-B | Recursive qualified extension resolves some gaps beyond one-step inheritance; equal or worse resolution under matched budgets counts against it. |
| H12-C | Active support reduces end-to-end errors relative to recursion without new support; no reduction or disproportionate cost counts against it. |
| H12-D | MTE-governed exclusion improves useful growth per resource unit without unacceptable loss of valid candidates; high false exclusion or no efficiency gain counts against it. |
| H12-E | Path-level qualification detects composition failures missed by local checks; failure to detect such cases or excessive overhead weakens the proposal. |

The hypotheses are local to this paper and should be mapped to the repository-wide hypothesis registry. No numerical performance target is asserted before pilot calibration.

## 18. Related research and limitations

Analogical reasoning, case-based reasoning, abductive reasoning, heuristic search, active learning, and automated planning all provide relevant conceptual precedents. Useful starting points include Gentner's structure-mapping theory (1983), Aamodt and Plaza's case-based reasoning framework (1994), and classical work on heuristic problem solving. These are orientation references, not a systematic novelty assessment.

The proposed contribution is the integration of partial CCC inheritance, multi-directional discovery, MTE governance, scoped qualification, and reversible frontier growth in a common SI engineering framework. Its comparative advantage remains to be tested.

Open limitations include the cost of discovering useful granularity, the reliability of weak-evidence retrieval, qualification in domains without observable ground truth, correlated evidence, cumulative distortion, and the risk of premature commitment to an attractive but incorrect branch. Some gaps may be intrinsically unresolvable with available observations or resources. The architecture must permit honest non-resolution.

## 19. Collective Learning invitation

Readers need not be AI researchers to contribute. Recall a situation where a small borrowed idea helped you take a useful step toward a problem you could not initially solve. What was the gap? What fragment did you borrow? What did you change? What observation justified the next step? What failed, and what remained unresolved?

Such cases can help discover candidate inheritance primitives, counterexamples, and support acquisition strategies. Contributions that expose a failed analogy or an unjustified extension are as valuable as successful examples.

The SI research program itself offers an illustrative human–AI case: earlier research assets become resources for subsequent research, while new residuals motivate further exploration. This is an observation about a collaborative workflow, not independent validation of the proposed GIC algorithm or evidence of model parameter updates.

## 20. Conclusion

Weak-evidence inheritance offers a possible engineering route from isolated insight to organized frontier exploration. Its value lies not in treating weak evidence as truth, but in using it to generate useful, testable extensions. MTE governance limits pursuit; qualification establishes scoped support; active observation strengthens or revises the path; reversible updates preserve the capacity to correct mistakes.

> We need not wait for complete intelligence before exploring a gap. We can use incomplete intelligence to grow the intelligence needed to address it — provided that every new support earns its role.

A successful GIC implementation would turn at least some previously opportunistic discoveries into repeatable, controllable research and engineering operations. Whether it does so efficiently and reliably is the central experimental question.

## Companion documents

- [NCII-005 — Weak Evidence and Intelligence Inheritability](NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md)
- [NCII-010 — MTE-Governed Inheritance and Low-Cost Exclusion](NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md)
- [NCII-011 — Controlled Intelligence Proliferation and Anti-Jamming](NCII-011-Controlled-Intelligence-Proliferation-and-Anti-Jamming.md)
- [NCII-013 — Growing Cantilevers and Active Support Acquisition](NCII-013-Growing-Cantilevers-and-Active-Support-Acquisition.md)
- [NCII-014 — Multi-Source and Multi-Plane Gap Exploration](NCII-014-Multi-Source-and-Multi-Plane-Gap-Exploration.md)
- [SPEC-010 — Growing Intelligence Cantilever Data Model](../specs/SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md)
- [SPEC-011 — Cantilever Extension and Active Support Algorithms](../specs/SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md)
- [EX-009 — Growing Intelligence Cantilever Lab](../examples/EX-009-Growing-Intelligence-Cantilever-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Release note: Companion assets and figure references follow the planned v0.1.0 repository structure and may not yet exist during staged generation.*
