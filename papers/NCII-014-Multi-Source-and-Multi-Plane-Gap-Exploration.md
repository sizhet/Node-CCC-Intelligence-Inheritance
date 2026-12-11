# NCII-014 — Multi-Source and Multi-Plane Gap Exploration

**Node CCC Intelligence Inheritance (NCII)**  
*From Distributed Intelligence Sources to Converging Growing Intelligence Cantilevers*  
Version: v0.1.0 | Research Relay Piece | December 2026

**Evidence status:** Proposed structural framework and engineering design. All examples are illustrative; no benchmark or implementation results are claimed.

## Abstract

When people encounter a difficult problem, they often consult several kinds of experience rather than expecting one source to provide a complete answer. A mechanic may borrow a diagnostic procedure from another machine, consult a maintenance record, and ask a colleague about an unfamiliar symptom. Each source supplies a different fragment of intelligence. The solution emerges through selection, transformation, comparison and qualification of those fragments.

This paper extends Growing Intelligence Cantilever (GIC) engineering from a single frontier to distributed intelligence sources and multiple organizational planes. It proposes an interface between Mountain-Echo Search (MES-SI), Node CCC Intelligence Inheritance (NCII), Residual and Directional Intelligence (RDI), MTE-governed selection, Two-Ways CCC qualification and reversible method growth. Multiple cantilevers may extend toward a common gap, acquire complementary support, expose conflicting assumptions or converge into a qualified composite method. Convergence is not established by proximity or agreement alone. The proposed architecture preserves evidence dependencies, applicability conditions, residuals and rollback boundaries. A bounded exploration algorithm and controlled experiments are specified to investigate whether distributed exploration improves qualified gap resolution at acceptable cost.

![Multi-source and multi-plane gap exploration](../figures/Fig-015-Multi-Source-and-Multi-Plane-Gap-Exploration.png)

*Figure 15. Proposed architecture: distributed sources respond through organizational planes; NCII selects inheritable fragments; MTE governs exploration; independently qualified cantilevers may meet, complement or challenge one another. The figure is a planned repository asset.*

## 1. A familiar way of solving unfamiliar problems

Imagine repairing a device whose failure has never been encountered before. Its symptoms resemble those of a familiar device, but its internal construction differs. A manual describes one subsystem; a historical incident suggests a test; a colleague remembers a misleading symptom; an instrument can provide a missing observation. None supplies the entire solution.

The useful intelligence is distributed. One source supplies a distinction, another a constraint, another a procedure, and another a warning about an invalid inference. The investigator must decide what to borrow, what to transform, what to reject and what to test next.

This is an everyday manifestation of the small-change hypothesis introduced in NCII-002. The value of a fragment is not necessarily proportional to its size or to the overall resemblance between its source and the target. A small but relevant constraint may make a previously unproductive exploration possible.

The present paper asks how such distributed intelligence can become an organized computational resource for exploring structural gaps. It does not assume that every gap is resolvable, that all sources are reliable, or that a sufficiently large collection of fragments necessarily forms a solution.

## 2. From one cantilever to a distributed exploration frontier

NCII-012 introduced a growing intelligence cantilever as a sequence or graph of candidate extensions originating from a qualified anchor. NCII-013 added scoped recursive support, path-level qualification and active support acquisition.

A single cantilever can stall because its source lacks a required distinction, because its perspective hides a relevant variable, or because further extension would amplify an unresolved assumption. Continuing the same path is not always the appropriate response.

Distributed exploration introduces three alternatives:

- Start another cantilever from a different qualified anchor.
- Re-express the gap in another organizational plane or Perspective.
- Acquire support that connects, qualifies or contradicts an existing extension.

These alternatives can coexist. A new cantilever may approach the same gap from the opposite direction, solve a complementary subproblem, or reveal that the original gap was incorrectly formulated. A failed branch can still yield negative intelligence, such as a scoped exclusion certificate.

The engineering objective is not maximum exploration breadth. It is useful, qualified progress under the MTE rules and the available resource budget.

## 3. Sources, perspectives and organizational planes

A **source** is an identifiable origin or provider of intelligence: a historical case, a Node CCC, a method repository, a human expert, a Brain Unit, an LLM response, a sensor observation or an experimental result. Source identity and evidence origin are distinct: two providers may repeat the same original observation.

A **Perspective** specifies the distinctions, roles, comparison dimensions and constraints relevant to a task. An **organizational plane** is a maintained arrangement or index of intelligence under a particular organizational logic. One plane may support several Perspectives; a Perspective may be applied across several planes. Neither is necessarily a geometric plane.

For example, a maintenance knowledge base may organize the same records by equipment identity, observed behavior, temporal trajectory, or applicable diagnostic method. These are illustrative retrieval arrangements, not a replacement for the canonical Subject-SOS role organization. Native records retain their identity when projected into auxiliary planes.

Let the available sources be $\mathcal S$, organizational planes $\mathcal O$, and Perspectives $\mathcal P$. A query is routed to selected tuples $(s,o,p)$ rather than indiscriminately broadcasting to every possible combination. The route itself is a candidate method asset that may later be evaluated and improved.

A plane projection may omit distinctions or fold different native states into the same representation. Accordingly, a response from a plane must retain a link to its native evidence and the projection version. Cross-plane agreement is not automatically independent corroboration.

## 4. Representing a gap as a structured request

A gap is not simply an empty node. It is a discrepancy between current intelligence and a desired capability or question, expressed under a scope.

A proposed gap request is

$$G=(id,K_{ref},F,Y,C,R,B,V),$$

where $K_{ref}$ identifies the current knowledge snapshot, $F$ is the frontier, $Y$ is the desired outcome or capability, $C$ is the applicable constraint set, $R$ is the unresolved residual set, $B$ is the exploration budget, and $V$ is the version and provenance record.

A request should state what would count as progress and what would count as closure. Closure may mean an executable method, a verified relation, a sufficiently discriminating observation, or a justified reformulation of the problem. These are different outcome types.

RDI can propose residuals and directions, but a proposed direction is not yet an established solution. If a gap is decomposed into subgaps, the decomposition must retain dependencies and a joint acceptance condition. Independently closing every local subgap does not guarantee that the composite result works.

## 5. Mountain-Echo Search as source discovery

MES-SI provides a complementary organizational mechanism: calling into selected intelligence spaces, collecting echoes and grouping responses. The metaphor of calling toward a mountain is particularly useful when the relevant source is not yet known.

For GIC engineering, the call should contain the gap description, the current frontier, the requested asset granularity, known exclusions and the permitted resource budget. It may ask for a relation, an observation, a counterexample or a method fragment rather than a complete solution.

An echo is a response envelope, not an inheritance decision. It should identify its source, plane, Perspective, native reference, proposed relevance, candidate assets, limitations and cost. Responses may be grouped by shared mechanism, complementary coverage, conflict or common evidence origin.

MES-SI helps determine **where intelligence may be found**. NCII helps determine **what may be inherited and how**. GIC determines **how qualified fragments may extend a frontier**. MTE governs which calls, candidates and probes deserve resources. These responsibilities may be implemented in the same system without erasing their conceptual distinction.

## 6. From echoes to inheritable fragments

For a response $e$ and target frontier $f$, NCII proposes a selected asset set $M_e$, transformation $T_e$, and applicability conditions $C_e$:

$$k'_e=T_e(M_e(k_e);p,C_e).$$

The selection mask is an asset-selection operation, not necessarily numerical multiplication. Dependencies required by the selected assets must be included or explicitly marked unresolved.

An Intelligence Inheritance Edge (IIE) records the directed proposal from the source to the target. Similarity can help retrieve the source but does not establish inheritability. A low-similarity source may contribute a useful relational pattern; a high-similarity source may fail a critical constraint.

The proposed fragment remains a candidate until qualified for a specified use. It may be granted exploration permission without being granted recursive support permission. A composite proposal inherits the obligations of its constituent fragments, including unresolved residuals.

## 7. Five complementary exploration patterns

The following patterns are proposed as engineering primitives rather than an exhaustive taxonomy.

| Pattern | Operation | Principal qualification question |
|---|---|---|
| Parallel extension | Several anchors explore alternative paths toward the same gap | Which paths provide useful progress under the same acceptance criteria? |
| Opposing extension | One path proceeds from known conditions, another from a desired outcome | Are the forward and backward interfaces compatible? |
| Complementary extension | Different sources address different subgaps | Do the fragments compose without violating dependencies? |
| Cross-plane extension | Re-express a frontier under another organizational plane | Which distinctions survive the projection and transformation? |
| Cross-support extension | One branch supplies a test, constraint or evidence for another | Is the support relevant, qualified and genuinely independent where required? |

Opposing extension does not imply that every operation has an inverse. Backward exploration can propose necessary conditions or possible predecessors without establishing that those predecessors are sufficient.

Cross-support may also be negative: a branch can invalidate another branch's assumption. Such a result is useful progress even when it shortens the cantilever.

## 8. Cantilever convergence and the join contract

Two frontiers may appear to meet because they share a term, an embedding neighborhood or a candidate state. This is a discovery signal, not proof of convergence.

A proposed join contract records:

- Interface types, units, roles and granularity of both frontiers.
- Mapping between their representations and the applicable conditions.
- Required invariants, dependencies and unresolved residuals.
- Evidence origins and dependency overlap.
- Joint acceptance tests and rollback boundaries.

Let $f_a$ and $f_b$ be two frontiers and $J$ a proposed transformation or composition. A join is admissible for use $u$ only when the constituent support contracts authorize that use, interface constraints hold, and the joint qualification procedure succeeds:

$$\operatorname{AdmitJoin}(J,u)=Q_a(u)\land Q_b(u)\land C_J\land Q_J(u).$$

This Boolean expression is a gate over recorded decisions, not a proof that the qualification procedure is complete. Unknown conditions must not silently become true. A join may be deferred, rejected, or qualified only for exploration.

A successful join can create a new composite frontier or a qualified method. An unsuccessful join may reveal a new gap between the two frontiers. That residual should be retained rather than concealed by a forced merge.

## 9. Evidence conservation across sources and planes

Suppose a historical report is indexed in three planes and summarized by two AI systems. Five responses may appear, but all depend on one original report. Counting them as five independent confirmations would create artificial confidence.

For each evidence item $e$, maintain its root evidence identifiers $L(e)$ and a dependency graph. For a composite asset $k$,

$$L(k)=\bigcup_{e\in E(k)}L(e).$$

The union prevents duplicate identifiers from increasing the count of distinct origins. Distinct identifiers alone do not establish statistical independence: shared instruments, datasets, assumptions and selection procedures can still create dependence.

Evidence may support different claims within the same method. A new experiment can qualify an interface without independently validating the entire path. Provenance must therefore attach to claims and uses, not only to documents.

Two-Ways CCC qualification should examine both supporting alignments and disqualifying differences. Agreement across planes may improve localization, while independent observations or controlled experiments may improve evidential support. These are distinct benefits.

## 10. A proposed multi-frontier data model

The following illustrative YAML extends the GIC and IIE objects rather than replacing their specifications.

```yaml
exploration_id: GIC-MP-001
version: 0.1.0
gap_ref: GAP-001@1
knowledge_snapshot: K@12
budget:
  remaining_probe_units: 12
  max_active_frontiers: 3
frontiers:
  - id: F-A
    anchor_ref: A-01@2
    plane_ref: O-HISTORY@1
    perspective_ref: P-BEHAVIOR@1
    segment_refs: [SEG-A1@1]
    permission: scoped_reuse
    evidence_roots: [OBS-01]
    residuals: [R-INTERFACE]
  - id: F-B
    anchor_ref: A-02@1
    plane_ref: O-METHOD@1
    perspective_ref: P-CONSTRAINT@1
    segment_refs: [SEG-B1@1]
    permission: exploration
    evidence_roots: [OBS-01, TEST-02]
    residuals: [R-APPLICABILITY]
join_candidates:
  - id: JOIN-01
    frontier_refs: [F-A, F-B]
    status: Proposed
    interface_mapping: MAP-01@1
    shared_evidence_roots: [OBS-01]
    unresolved_conditions: [R-INTERFACE, R-APPLICABILITY]
    joint_test_ref: TEST-J01
    recursive_support_permission: false
```

The sample deliberately contains shared evidence and an exploration-only frontier. It must not be admitted as a recursive support merely because both branches have produced responses. A production schema should validate references, permissions and version consistency transactionally.

## 11. MTE-governed distributed exploration

Multiple planes and sources increase the candidate space. Without governance they can increase qualification backlog faster than they increase useful intelligence.

Low-cost exclusion should remove reliably incompatible options, scoped duplicates and already refuted proposals under unchanged conditions. Weak evidence alone is not a sufficient exclusion reason. A candidate with little current value may be deferred rather than permanently rejected.

MTE remains the governing selection mechanism for source calls, extension proposals, joins and active support acquisition. The present paper does not redefine MTE as a similarity score or a weighted ranking formula. An implementation may expose estimated cost, residual coverage, uncertainty, risk, novelty and expected reuse as inputs to the existing selection process.

Resource budgets should include retrieval, transformation, qualification, maintenance and rollback. Reserve some capacity for counterexample search and for checking the final composite method. Otherwise a system can exhaust its budget on promising fragments without qualifying their composition.

A branch may stop because the gap is closed, because a hard constraint excludes it, because further exploration is not worthwhile, or because the budget is exhausted. The last two outcomes are not evidence of impossibility.

## 12. Bounded multi-plane exploration algorithm

```text
ExploreGap(G, K, budget):
    F = initialize_qualified_anchors(G, K)
    registry = initialize_versioned_exploration(G, F)
    while budget remains and G is not jointly qualified as closed:
        residuals = RDI(G, F, K)
        calls = propose_source_plane_calls(residuals, F)
        calls = low_cost_exclude(calls, registry)
        chosen_calls = MTE_select(calls, budget)
        echoes = MES_call_echo_group(chosen_calls, budget)
        candidates = NCII_propose_fragments(echoes, F)
        candidates += propose_joins(F, candidates)
        candidates += propose_active_support(residuals, F)
        candidates = exclude_and_deduplicate(candidates, registry)
        actions = MTE_select(candidates, remaining_budget)
        if no affordable action exists: break
        for action in actions:
            result = qualify_with_Two_Ways_CCC(action, budget)
            record_provenance_and_residuals(result, registry)
            if result.authorizes_requested_use:
                K, F = reversible_update(K, F, result)
            else:
                defer_exclude_or_branch(result, registry)
            recheck_affected_paths_and_joins(K, F, registry)
        G = recompute_gap_and_joint_acceptance(G, K, F)
    return K, F, G, registry, budget_report
```

Every operation must charge its actual resource use and respect the remaining budget. Calls and probes need bounded timeouts; repeated no-progress states should trigger termination or deferral. The pseudocode is an architectural proposal, not executable software.

CDE can provide reversible state updates; DGML-IFL can retain qualified method changes and failed-method residuals. Neither component is assumed to have already implemented this interface.

## 13. Illustrative laboratory: a sensor disagreement

Consider a simulated pump whose indicated pressure fluctuates while a separate flow measurement remains stable. The gap is to determine a useful next diagnostic action, not to assert a cause from the initial symptom.

A historical-case plane returns a similar pressure-sensor fault and proposes checking the measurement chain. A physical-constraint plane returns the observation that stable flow alone does not rule out pressure fluctuations under all operating conditions. A method plane proposes comparing a reference pressure measurement with the installed sensor. A fourth response merely summarizes the historical case and adds no independent evidence.

The first cantilever starts from the historical symptom pattern and proposes a sensor-check method. The second starts from the physical constraint and identifies missing operating conditions. The third supplies a controlled observation method. MTE selects the affordable reference measurement and rejects the duplicate response as additional independent evidence, while retaining its provenance.

Suppose, purely for illustration, that a simulated reference measurement is stable while the installed reading fluctuates. This supports investigating the measurement chain within the simulated conditions; it does not establish which component failed. The branches can join into a scoped diagnostic sequence: check measurement disagreement, then localize the measurement-chain residual. A competing physical explanation remains available if subsequent observations contradict the assumed conditions.

The example demonstrates complementary coverage, not a real diagnosis or measured performance gain. Real equipment interventions require appropriate domain procedures and authorization.

## 14. Learning the exploration method itself

The system can learn more than the solution to a particular gap. It may retain a qualified pattern of source selection, plane switching, support acquisition and join testing.

A reusable method fragment could state that when a historical symptom match is strong but a physical constraint is unresolved, a reference observation should be considered before admitting a causal explanation. Its scope, counterexamples and costs must accompany it.

Successful and unsuccessful calling paths can become method-learning assets. Repeated success may motivate a candidate organizational structure or a specialized Brain Unit. This is a hypothesis about endogenous method growth, not evidence that a system has acquired general autonomous research capability.

LLMs may propose alternative Perspectives, analogies and candidate joins. Their responses should be registered as proposals with traceable sources where available, not as independent experimental evidence. SI can provide explicit dependency, qualification and rollback structures for such proposals.

## 15. MVP validation design

Construct a synthetic collection of approximately 60–120 CCC assets, distributed across three or four retrieval planes, with known evidence dependencies and 20–30 gap tasks. These quantities are initial design choices, adjustable after pilot testing. Include tasks solvable by one source, tasks requiring complementary fragments, misleading cross-plane matches, incompatible joins, and deliberately unresolvable gaps.

Compare the following configurations under matched resource budgets and identical acceptance tests:

| Group | Configuration |
|---|---|
| B0 | Single-source similarity retrieval |
| B1 | Single-frontier NCII/GIC with qualification |
| B2 | Multi-source exploration in one plane |
| B3 | Multi-source, multi-plane exploration with join qualification |
| B4 | B3 plus active support acquisition and provenance-aware scheduling |

Use ablations of join qualification and evidence dependency accounting only in an isolated simulation; do not admit unqualified outputs into a production learning registry. Include held-out gap families and repeat trials with recorded random seeds. Report failures and unresolved gaps as well as successful resolutions.

Measure qualified gap resolution rate, false closure rate, valid composite joins, distinct qualified fragment reuse, cost per qualified resolution, qualification backlog, duplicate evidence inflation, and rollback cost. Report results separately for gap types. A qualified extension count alone is not a reliable measure of progress: a long path can be redundant or lead away from the desired capability.

## 16. Testable hypotheses

- **H14-1 — Complementary coverage:** Multi-source exploration increases qualified resolution on gaps deliberately requiring complementary assets, compared with single-source exploration under matched budgets.
- **H14-2 — Organizational diversity:** Multiple planes improve retrieval of useful fragments beyond a single plane, after controlling for asset availability and query cost.
- **H14-3 — Qualified convergence:** Explicit join contracts reduce false closure relative to similarity-based joining, with qualification cost reported separately.
- **H14-4 — Evidence conservation:** Provenance-aware grouping reduces artificial corroboration in tasks containing duplicated or dependent evidence.
- **H14-5 — Active support:** Residual-directed support acquisition improves qualified resolution or reduces false closure relative to passive distributed exploration at comparable cost.

These hypotheses can fail. Additional planes may add noise, joins may be too expensive, and active support may consume resources without improving outcomes. Negative results should guide narrower applicability conditions and revised scheduling methods. Local identifiers above are paper-specific and should be mapped to the repository-wide hypothesis registry rather than treated as replacements for it.

## 17. Open residuals and Relay invitation

Several questions remain open: how to estimate the marginal value of a new plane; how to discover useful join interfaces without combinatorial explosion; how to qualify evidence dependence when provenance is incomplete; how to compare progress across incompatible representations; and how to retain useful negative intelligence without overwhelming the registry.

Related research areas include distributed problem solving, blackboard architectures, case-based reasoning, analogical reasoning, multi-view learning and active learning. The proposed NCII/GIC integration should be compared with these traditions; no claim of historical priority or superiority is made here. A systematic literature review remains a Relay task.

Readers need not be specialists to contribute. Describe a problem for which several incomplete sources together helped you find a solution. Which source supplied the missing distinction? Which apparent agreement turned out to be repetition? What test made the combination trustworthy? Which attempted combination failed? Such accounts can help discover computational primitives and counterexamples, provided their evidence status is preserved.

## 18. Conclusion

A gap need not be approached from only one side. Distributed intelligence sources and multiple organizational planes can provide alternative directions, complementary fragments and new opportunities for support. Weak-evidence inheritance makes these fragments available as candidates; MTE governs their pursuit; Two-Ways CCC and controlled experiments qualify their use; reversible growth retains what has actually been learned.

The central proposal is not to make every cantilever longer. It is to make the exploration frontier more capable of finding, acquiring and combining the support it needs, while preserving the ability to recognize a mistaken direction and retreat.

> A gap may be approached from many directions. A meeting of intelligence becomes a bridge only when its connections and supports have earned their roles.

## Repository connections

- [NCII-008 — Weak Inheritance Networks and Growing Differential Trees](NCII-008-Weak-Inheritance-Networks-and-Growing-Differential-Trees.md)
- [NCII-009 — Multi-Perspective SOS and Relational Inheritance](NCII-009-Multi-Perspective-SOS-and-Relational-Inheritance.md)
- [NCII-010 — MTE-Governed Inheritance and Low-Cost Exclusion](NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md)
- [NCII-012 — Weak-Evidence Inheritance and Gaps Cantilever Engineering](NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md)
- [NCII-013 — Growing Cantilevers and Active Support Acquisition](NCII-013-Growing-Cantilevers-and-Active-Support-Acquisition.md)
- [SPEC-010 — GIC Data Model](../specs/SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md) (planned)
- [SPEC-011 — Cantilever Extension and Active Support Algorithms](../specs/SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md) (planned)
- [EX-010 — Multi-Source Cantilever and Active Support Lab](../examples/EX-010-Multi-Source-Cantilever-and-Active-Support-Lab.md) (planned)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md) (planned)

External SI research context: [Mountain-Echo Search and Structural Intelligence](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence); [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence); [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization). These links identify related project repositories; their current contents and release status have not been independently checked for this paper.
