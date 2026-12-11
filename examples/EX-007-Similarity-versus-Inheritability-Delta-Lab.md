# EX-007 — Similarity versus Inheritability Delta Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

A familiar object may offer an unsuitable method, while an unfamiliar object may offer a remarkably useful fragment of intelligence. This lab separates metric similarity from directed, conditional intelligence inheritability through reproducible synthetic experiments. It examines partial inheritance, role mapping, hard constraints, evidence dependencies, transformation cost, MTE-governed selection, and target-domain qualification. The numerical fixtures are illustrative calculations, not empirical evidence for NCII. The objective is to establish a small engineering test bed in which the proposed distinction can be challenged rather than assumed.

![Similarity versus intelligence inheritability](../figures/Fig-005-Similarity-versus-Intelligence-Inheritability.png)

*Figure 5. Proposed separation of similarity-based discovery, directed inheritance assessment, and target-context qualification.*

## 1. Everyday motivation

A person organizing a toolbox may borrow a useful arrangement principle from a library rather than copy a visually similar toolbox. The borrowed principle might be to place frequently requested items in accessible positions. The dimensions of the shelves, the alphabetic ordering of books, and the library's lending rules need not travel with that principle.

Conversely, two toolboxes can look nearly identical while serving different tasks. One may contain items whose positions are mandatory. Copying the other arrangement can violate those requirements. High resemblance is useful for discovering a candidate source, but it is not sufficient for adopting its method.

This is a small-change intelligence example: the useful unit is often a selected fragment rather than the complete source object or method.

## 2. Research question and boundaries

Can separating similarity from inheritability improve the discovery and qualification of useful intelligence under a fixed resource budget?

The lab distinguishes four decisions:

1. Retrieve a possible source using metric, organizational, relational, or other evidence.
2. Assess a directed inheritance request involving selected assets and transformations.
3. Exclude clearly infeasible requests and submit remaining options to MTE.
4. Qualify selected requests in the target context and separately decide learning admission.

No score in this lab is a proof, calibrated probability, or substitute for MTE. Weak evidence is a proposal source, not a license to execute. The experiment concerns synthetic organization tasks, not operational safety certification.

## 3. Metric and inheritance models

For nonzero vectors, cosine similarity is

$$S_P(A,B)=\frac{x_A\cdot x_B}{\|x_A\|\|x_B\|}.$$

A possible weak retrieval band is $\theta_{min}<S_P<1$. For a distance metric the orientation is reversed: $0<D_P<\delta_{max}$. Exact metric matches are handled separately, not assumed equivalent. Zero vectors produce undefined cosine similarity. Negative cosine values are valid but require an explicit scoring policy. For unit vectors, squared Euclidean distance equals $2(1-S_P)$; this identity does not establish semantic equivalence.

An inheritance request is directed:

$$r=(A^v,B^w,P,K,M,T,C,U),$$

where the source and target versions, perspective, selected intelligence, mask, transformation, target constraints and intended use are explicit. Reversing the direction creates a new request. Changing the selected asset or intended use also creates a new assessment scope.

Following SPEC-002, use the illustrative ranking feature profile

$$Q=\operatorname{clip}_{[0,1]}(0.30S+0.40R+0.30E-0.50C-0.20D).$$

Here S is a normalized retrieval feature, R structural alignment, E supporting evidence, C soft constraint conflict, and D transformation cost/distortion under a declared rubric. Hard constraint failures are separate gates. The fixture uses nonnegative cosine values directly as S; a production profile must declare its normalization. Unknown values are not zero. Weights are candidate engineering choices and must be tested against alternatives.

## 4. Initial intelligence assets

| ID | Source | Selected intelligence | Dependency or limitation |
|---|---|---|---|
| A01 | Library | Estimate request frequency | Representative observations |
| A02 | Library | Assign frequent items to accessible slots | Movable items and comparable costs |
| A03 | Library | Alphabetic shelf ordering | Alphabetic retrieval objective |
| A04 | Toolbox | Copy exact slot arrangement | Identical slot geometry and permissions |
| A05 | Toolbox | Keep mandatory items in designated slots | Current reservation policy |
| A06 | Digital launcher | Rank shortcuts by measured demand | Stable usage window |
| A07 | Failed layout | Reject unauthorized relocation | Scope of the violated rule |
| A08 | Task queue | Estimate demand before scheduling | Demand alone cannot resolve precedence |

Use immutable asset versions. Record the original evidence roots and dependencies. An asset can be discovered without being granted reuse or execution permission.

## 5. Synthetic retrieval fixture

Use target B = constrained classroom supply organization, with unit representation vector (1,0). For each source with desired cosine s, construct a unit vector (s, sqrt(1-s^2)). These vectors are intentionally artificial: they isolate the metric feature and do not claim to represent real embeddings.

| Request | Source and selected asset | S | R | E | C | D | Hard gate |
|---|---|---:|---:|---:|---:|---:|---|
| R1 | Similar toolbox, A04 | .95 | .20 | .30 | .60 | .40 | Fail: mandatory slot moved |
| R2 | Library, A01+A02+A05 | .45 | .90 | .65 | .05 | .15 | Pass |
| R3 | Digital launcher, A06 | .25 | .80 | unknown | .10 | .20 | Pass |
| R4 | Similar toolbox, A05 | .95 | .85 | .70 | .00 | .05 | Pass |
| R5 | Task queue, A08 | .20 | .60 | .40 | .10 | .25 | Pass |

R2 is a composite request: A05 originates from the toolbox and is joined with library assets. Its S feature refers only to the primary library discovery route; the additional source is recorded separately. The experiment does not average unrelated source similarities. All R, E, C and D values are injected fixture inputs, not measured assessments. R3's evidence feature is missing. A gate Pass means only that the stated inexpensive hard checks pass.

The retrieval threshold is initially .30. R3 and R5 must remain discoverable through an alternative structural or relational route. Record that route rather than pretending the metric threshold was satisfied.

## 6. Delta experiment A — Similarity and ranking

Compute the illustrative scores before hard exclusion for audit purposes:

| Request | Raw score | Interpretation |
|---|---:|---|
| R1 | .075 | Excluded regardless of score |
| R2 | .635 | Candidate for MTE consideration |
| R3 | [.305, .605] | Evidence uncertainty; no point estimate |
| R4 | .825 | Candidate for MTE consideration |
| R5 | .320 | Candidate for MTE consideration |

R3 uses E in [0,1], holding other features fixed. Its lower bound is .075+.320-.050-.040=.305. R4 demonstrates that high similarity can indeed coexist with high inheritability; the research claim is not that similarity is useless.

Change R2's S from .45 to .95 while holding all other features fixed. Its score changes from .635 to .785. The target method and its qualification evidence remain unchanged. This intervention isolates sensitivity of the ranking profile, not a causal effect of real-world semantic similarity.

Repeat with retrieval thresholds .10, .30 and .80. Report metric-route recall and total recall separately. A high threshold can miss useful cross-domain candidates; lowering it can increase candidate load. MTE must decide whether additional exploration is worth the cost.

## 7. Delta experiment B — Same similarity, different mask

R1 and R4 share the same primary source and similarity. R1 selects an exact layout; R4 selects the reservation-preservation rule. The different masks yield different structural alignment, conflict and transformation requirements.

For a clean one-factor test, hold the source, target, metric and scoring profile constant. Change only the mask, then recompute dependent features and hard checks using a fixed rubric. Record which features changed as consequences of the mask. Do not describe this as an independent intervention on every feature.

Expected fixture outcome: R1 is excluded for relocating a mandatory item; R4 remains eligible for a limited qualification probe. The latter does not by itself supply a complete arrangement method.

## 8. Delta experiment C — Target-domain qualification

Use four items with request frequencies (8,5,3,2), four positions with costs (1,2,3,4), and a mandatory position 4 for item 1. Let a layout vector specify each item's position. The objective is

$$J(\pi)=\sum_i f_i c_{\pi(i)}.$$

| Layout | Positions for items 1–4 | Cost | Mandatory position |
|---|---|---:|---|
| Baseline | (4,3,2,1) | 55 | Pass |
| Unrestricted copying | (1,2,3,4) | 35 | Fail |
| Constraint-aware transformation | (4,1,2,3) | 49 | Pass |

The feasible transformed layout improves cost by 6/55, approximately 10.91%. The unrestricted layout is cheaper but inadmissible. Under this toy objective, the transformed layout is optimal among the six permutations of the three movable items: ordering larger frequencies at lower costs minimizes the sum by pairwise exchange.

Qualification criteria fixed before testing: preserve the reservation, use each slot once, and reduce cost relative to the baseline. The transformed layout passes these criteria only for the specified fixture. It receives no real-world execution permission.

Now change frequencies to (8,2,3,5). The baseline cost is 49 and the previously transformed layout costs 55. The old layout fails the improvement criterion, while the abstract constrained assignment method can recompute a feasible layout (4,3,2,1). This equals the baseline, so strict improvement is not established. Distinguish the stale layout from the reusable method and from the task-specific improvement claim.

## 9. Delta experiment D — Direction and intended use

Consider library-to-classroom inheritance of demand-aware placement and classroom-to-library inheritance of a mandatory-slot rule. Similarity is symmetric for the chosen cosine metric. The inheritance requests are not: the selected assets, constraints, transformations and intended permissions differ.

Test the reverse request under two contexts: a library with reserved reference shelves and a library without reservations. The first may support a scoped reservation rule; the second may have no relevant reservation requirement. A missing requirement is not evidence that the source rule is false. It can justify deferral or task-scope exclusion.

Also distinguish permission to propose a layout, permission to reuse a method in simulation, and permission to physically relocate objects. The latter requires independent authorization.

## 10. Delta experiment E — Evidence and distortion

For R2, hold S, R, C and D fixed. Change E from .65 to .25: Q falls from .635 to .515. Increase D from .15 to .55 in a separate intervention: Q falls to .555. These are arithmetic sensitivities of the candidate profile, not measured changes in probability.

Construct two evidence records derived from the same synthetic observation. Their root union has one member. Copying a record through another node must not create a second independent observation. Add a genuinely new target observation and retain its dependency group; distinct roots alone do not prove independence.

For R3, request a small usage observation rather than silently imputing E. If the budget is exhausted, preserve the interval and mark the candidate Deferred or Inconclusive as appropriate. A missing measurement is not a refutation.

## 11. Intelligence Inheritance Edge example

```yaml
schema_version: '0.1.0'
edge_id: EX007-R2
version: 1
source_nodes: [library-v1, toolbox-v1]
target_node: classroom-v1
perspectives: [P-METHOD]
selected_assets: [A01-v1, A02-v1, A05-v1]
excluded_assets: [A03-v1, A04-v1]
transformation: constrained-demand-aware-assignment
context_ref: classroom-reservation-v1
intended_use: scoped-simulation-reuse
assessment_ref: EX007-R2-assessment-v1
evidence_refs: [synthetic-frequency-fixture-v1]
residuals: [real-world-retrieval-cost-unmeasured]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
```

This is an illustrative projection of the IIE schema, not a replacement for SPEC-003. Qualification creates a new version with explicit evidence and scoped decisions. It does not rewrite the historical proposal.

## 12. Two-Ways CCC and low-cost exclusion

Forward: predict the layout, constraint satisfaction and cost change from the proposed inherited method. Backward: inspect observed cost and constraint outcomes to identify compatible explanations, missing conditions or counterexamples. These checks are complementary, not independent confirmations when they use the same fixture.

Apply inexpensive hard checks first: slot reservation, type/interface compatibility, missing mandatory dependencies, scoped historical refutations, and duplicate requests. Record exclusion certificates with version and context. Unknown dependencies should trigger a residual or deferral unless policy explicitly requires exclusion. Reopen a scoped exclusion only when its relevant context changes.

The score is one input to MTE, alongside expected value, resources, risk, novelty and applicable policy. Do not introduce a new MTE decision rule in this lab.

## 13. Bounded experimental algorithm

```text
for target in frozen_targets:
    candidates = discover(target, metric_routes, structural_routes)
    candidates = canonicalize(candidates)
    for request in candidates within discovery_budget:
        gate = low_cost_exclusion(request)
        if gate == FAIL:
            record_scoped_exclusion(request)
            continue
        assess(request, frozen_profile, preserve_unknowns=True)
    selected = MTE.select(eligible_requests, policy, remaining_budget)
    for request in selected within qualification_budget:
        evidence = run_authorized_target_probe(request)
        result = two_ways_qualify(request, evidence, frozen_criteria)
        audit_provenance(result)
        review_scoped_admission(result)
        retain_residuals_and_costs(result)
```

All groups use the same final qualification criteria. Stop on budget exhaustion or no progress. A failed probe or unavailable tool is not automatically a refuted hypothesis. Preserve reversible CDE changes to research records; do not assume external actions are reversible.

## 14. Experimental groups and protocol

| Group | Configuration |
|---|---|
| E0 | Similarity-only ranking and retrieval |
| E1 | Similarity plus directed structural alignment |
| E2 | E1 plus partial masks and transformations |
| E3 | E2 plus low-cost exclusion, MTE and provenance |
| E4 | E3 plus alternative discovery routes and active support |

Freeze source assets, target tasks, budgets, outcome rubric and evaluation seeds. All groups obey hard execution restrictions and the same final admission gate; E3 moves inexpensive exclusion earlier rather than permitting unsafe behavior in baselines. Run an additional ablation holding the candidate pool fixed to separate ranking effects from retrieval coverage. Log actual cost of discovery, assessment, probing and maintenance.

Start with the five requests and six delta families above. Expand to 24 source assets and 18 target tasks with held-out domain combinations. Include high-similarity successes, high-similarity failures, low-similarity successes and low-similarity failures. Do not tune weights on held-out tasks. Report uncertainty and paired per-task differences; avoid significance claims from the tiny fixture.

## 15. Metrics and testable hypotheses

Measure candidate recall against a separately adjudicated set of useful inheritance requests, qualified coverage, false admission rate, hard-exclusion cost savings, unresolved rate, qualification cost, and durable reuse on held-out tasks. Report denominators and missing outcomes. Use distinct versioned candidates and admitted assets for proliferation accounting. A zero denominator yields undefined, not zero.

| Hypothesis | Proposed test and falsifier |
|---|---|
| H07-1 | Directed assessment improves qualified coverage over similarity-only ranking at equal budget; no improvement challenges the claim. |
| H07-2 | Partial masks recover useful fragments missed by whole-source transfer; no additional qualified fragments challenges the claim. |
| H07-3 | Early exclusion reduces wasted qualification cost without losing feasible candidates; loss of useful candidates or no savings challenges it. |
| H07-4 | Alternative discovery routes recover low-similarity useful candidates at acceptable cost; no net benefit challenges it. |
| H07-5 | Provenance and active support improve durable reuse or reduce false admission; no improvement under matched budget challenges it. |

Pre-register acceptable cost and error margins before expanded testing. No empirical results are supplied; all group result cells remain TBD.

## 16. MVP acceptance checks

| ID | Expected behavior |
|---|---|
| T01 | Cosine fixture reproduces specified similarities within numerical tolerance. |
| T02 | Zero-vector cosine is undefined. |
| T03 | Exact similarity does not grant inheritance permission. |
| T04 | R1 raw score equals .075 and hard gate excludes it. |
| T05 | R2 score equals .635. |
| T06 | R3 interval equals [.305,.605]. |
| T07 | R4 score equals .825. |
| T08 | R5 score equals .320. |
| T09 | Reverse request has a separate identity. |
| T10 | Mask change preserves source metric but triggers reassessment. |
| T11 | Layout costs reproduce 55, 35 and 49. |
| T12 | Lower-cost infeasible layout is rejected. |
| T13 | Frequency change triggers scoped requalification. |
| T14 | Repeated evidence root is counted once. |
| T15 | Budget exhaustion preserves unresolved status. |
| T16 | Score alone cannot grant admission or execution permission. |

These are proposed implementation tests. Arithmetic verification is distinct from executing the complete acceptance suite.

## 17. Gaps cantilevers and collective learning relay

A weak metric connection can expose a useful fragment at the frontier of an unresolved problem. A qualified fragment can become a new support only after its scope, dependencies and recursive-support permission have been checked. A failed inheritance may reveal a missing condition and sharpen the Gap. Active support acquisition then seeks independent observations, counterexamples or another perspective rather than repeatedly recycling the same evidence.

Readers can contribute examples of misleading resemblance and surprising useful borrowing:

```yaml
relay_id: participant-assigned
source_experience: ''
target_problem: ''
apparent_similarity: ''
selected_intelligence: ''
excluded_intelligence: ''
required_transformation: ''
conditions_and_constraints: []
observed_outcome: ''
evidence_roots: []
counterexample: ''
open_residual: ''
```

A qualitative observation is welcome, but should be labeled anecdotal unless independently measured. Do not include private information or unauthorized operational data. Negative cases are as valuable as successful analogies for discovering boundaries.

## 18. Conclusion and related NCII assets

Similarity opens a discovery route. Directed inheritability assessment identifies a candidate fragment and its conditions. MTE governs selection, and target evidence determines qualification. Keeping these decisions separate may allow useful intelligence to travel across distant domains without flooding the learning system with attractive but unsuitable analogies.

Related assets: NCII-005, NCII-006, NCII-010, NCII-011; SPEC-002, SPEC-003, SPEC-004, SPEC-007, SPEC-008 and SPEC-009; EX-003, EX-006 and EX-008. These references denote planned repository assets and do not imply that their implementations have been validated.

> Similarity may tell us where to look; inheritability asks what can travel, and qualification determines what deserves to stay.
