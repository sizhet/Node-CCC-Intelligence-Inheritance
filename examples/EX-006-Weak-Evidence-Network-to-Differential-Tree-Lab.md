# EX-006 — Weak-Evidence Network to Differential Tree Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## 1. Purpose and evidence status

A person who has learned to organize a kitchen drawer may discover that part of the same method helps organize a workshop, a digital workspace, or a classroom. These objects need not already belong to a common classification tree. Repeated discoveries may eventually reveal a common method, its conditions, and its differentials.

This lab explores whether a computational system can reproduce that organizational progression. The central hypothesis is that qualified partial inheritance can provide evidence for proposing a common parent CCC, while counterexamples help define its boundaries. A tree can facilitate inheritance, and inheritance can in turn facilitate tree growth.

This is a proposed experiment, not a report of a completed implementation. All fixtures and worked calculations are synthetic. The tree-growth mechanism must be compared with alternative organizational methods before any superiority claim is made.

![Weak inheritance network and growing differential tree](../figures/Fig-008-Weak-Inheritance-Network-to-Growing-Differential-Tree.png)

*Figure 8. Proposed progression from weak inheritance relations to qualified organizational structure. Non-tree relations may remain useful throughout the progression.*

## 2. Research questions

1. Can useful inheritance be discovered before a differential tree exists?
2. Can independently qualified applications reveal a reusable common method rather than merely a cluster of similar objects?
3. Can negative intelligence localize the conditions under which a proposed parent fails?
4. Does a growing tree reduce subsequent localization and qualification cost?
5. Can MTE governance prevent organizational proliferation from becoming a learning burden?

Read NCII-008 and SPEC-006 for the proposed organizational model, SPEC-003 for inheritance edges, SPEC-007 for qualification, and SPEC-008–009 for governance.

## 3. Organizational maturity stages

| Stage | Representation | Permitted interpretation |
|---|---|---|
| G0 | Unorganized CCC collection | Assets can be retrieved; no common parent is assumed. |
| G1 | Weak inheritance network | Directed candidate or qualified transfers are recorded. |
| G2 | Candidate organization | Common parent predicates and differentials are proposed. |
| G3 | Qualified differential tree | Membership is supported within a declared Perspective and scope. |

These are organizational maturity labels, not experimental treatment groups. Progress is not necessarily linear. A G3 branch may be invalidated, split, or returned to G2. Some useful networks should remain networks rather than be forced into trees.

## 4. Synthetic node collection

Begin without a tree. Each node has a versioned task description, local assets, and a target objective. The following identifiers are local fixtures, not canonical SOS roles.

| Node | Task | Objective | Distinguishing condition |
|---|---|---|---|
| A | Kitchen drawer | Reduce retrieval effort | Movable objects |
| B | Workshop toolbox | Reduce retrieval effort | Movable objects |
| C | Digital shortcuts | Reduce navigation effort | Movable shortcuts |
| D | Classroom supplies | Reduce retrieval effort | One fixed item |
| E | Art display | Preserve aesthetic arrangement | Visual composition dominates |
| F | Emergency supplies | Maintain access and availability | Reserved location required |
| G | Archive folders | Reduce retrieval effort | Demand estimates uncertain |
| H | Task queue | Reduce completion delay | Precedence and processing time matter |

Use two local Perspectives: P-METHOD (method applicability) and P-OBJECT (object or medium characteristics). Their organizational results need not coincide. A physical drawer and digital shortcuts may share a method without belonging to the same object category.

## 5. Initial intelligence assets

| Asset | Source | Payload |
|---|---|---|
| K01 | A | Estimate demand frequency |
| K02 | A | Estimate retrieval cost per location |
| K03 | A | Assign frequent items to lower-cost locations |
| K04 | A | Re-evaluate when demand changes |
| K05 | B | Preserve tool compatibility and placement constraints |
| K06 | C | Map physical retrieval steps to navigation effort |
| K07 | D | Optimize only movable items |
| K08 | E | Negative intelligence: efficiency need not be the primary objective |
| K09 | F | Negative intelligence: reserved positions override convenience |
| K10 | G | Record uncertain demand rather than treating it as zero |
| K11 | H | Respect precedence and service duration |
| K12 | A | Compare baseline and candidate under the same demand snapshot |

Each asset has its own version, dependencies, applicability conditions, evidence references, and permissions. A source observation and a method derived from it are not two independent evidence roots. For the MVP, source assets may be seeded with scoped synthetic permissions; target permissions must be earned through the lab's qualification process.

## 6. Constructing a weak inheritance network

The retrieval fixture below uses illustrative similarity scores, not measured embeddings. Similarity is symmetric in this fixture, while inheritability is directional and scoped.

| Source → target | Similarity | Proposed inherited fragment | Initial status |
|---|---:|---|---|
| A → B | 0.85 | K01–K04, K12 | Proposed |
| A → C | 0.42 | K01–K04, K12 with role mapping | Proposed |
| A → D | 0.78 | K01–K03 with fixed-item mask | Proposed |
| A → E | 0.88 | K03 | Proposed; objective conflict |
| A → F | 0.80 | K03 | Proposed; reserved-position conflict |
| B → G | 0.53 | K01, K02, K12 | Proposed; uncertain demand |
| C → H | 0.37 | K01 and cost comparison | Proposed; method gap |
| D → B | 0.73 | K07 | Proposed; conditional reuse |

A retrieval threshold of 0.35 may be used for this fixture only. Other routes, including relational retrieval and cross-plane calls, can propose candidates outside that threshold. A high similarity score does not override a target constraint. A low score is not sufficient reason to reject a structurally meaningful mapping.

Maintain three distinct relations: similarity observations S, directed inheritance edges I, and Perspective-specific membership M. Neither S nor I automatically creates M.

## 7. Worked controlled-delta calculation

For four items with demand frequencies f and position costs c = (1,2,3,4), define retrieval effort J(pi) = sum_i f_i c_{pi(i)}. The objective applies only where costs are additive, demands fixed during the comparison, and placement constraints satisfied.

Use baseline placement (4,3,2,1) and candidate placement (1,2,3,4), expressed as the position assigned to each item. For D, item 1 must remain at position 4; the feasible candidate is (4,1,2,3).

| Node | Demand f | Baseline J | Candidate J | Interpretation |
|---|---|---:|---:|---|
| A | 8,4,2,1 | 49 | 26 | Source illustration |
| B | 9,5,2,1 | 56 | 29 | Improvement of 27 |
| C | 7,4,3,1 | 47 | 28 | Improvement of 19 after role mapping |
| D | 6,5,3,2 | 47 | 41 | Improvement of 6 with fixed item |
| E | 8,4,2,1 | 49 | 26 | Retrieval improves, but aesthetic objective is not tested |
| F | 8,4,2,1 | 49 | 26 | Candidate violates reserved position for item 1 |
| G | unknown,4,2,1 | unknown | unknown | Insufficient demand evidence |
| H | 8,4,2,1 | N/A | N/A | Retrieval objective does not establish queue performance |

For D, the unconstrained candidate has cost 33 but violates the fixed-position requirement. The constrained candidate costs 24+5+6+6=41. For F, the low numerical cost cannot compensate for a hard constraint violation.

The simple unconstrained assignment rule follows from a pairwise exchange: if f_i >= f_j and c_a <= c_b, assigning i to a and j to b cannot increase the additive objective, because the difference between the reversed and ordered assignments is (f_i-f_j)(c_b-c_a) >= 0. This is a mathematical result under the stated model, not a proof that real-world tasks satisfy that model.

## 8. From qualified inheritance to a candidate parent

After checking B and C against their declared synthetic objectives, propose a parent method CCC P0: Demand-Aware Assignment. Do not treat two successful transfers as sufficient proof of unrestricted generalization.

Candidate predicate: the target has assignable items, comparable demand estimates, additive location costs, and a retrieval-effort objective. The method minimizes the stated objective over feasible assignments. The sorting rule is a specialization for unrestricted assignment; constrained assignment may require a different solver.

Propose children P1 (unrestricted assignment) and P2 (fixed-position assignment). P1 adds the differential that all positions are interchangeable subject to the one-to-one assignment. P2 adds fixed-position constraints and optimizes the remaining feasible positions. D provides a fixture for P2; B and C provide fixtures for P1.

E is not admitted merely because its retrieval score improves. F may become a P2 candidate after its reservation is respected and its availability objective is separately checked. G is deferred until demand uncertainty is handled. H remains a non-tree partial-inheritance candidate: queue precedence and processing time require additional intelligence.

## 9. Candidate organization record

```yaml
schema_version: '0.1.0'
organization_id: ORG-DEMAND-001
version: 1
perspective_ref: P-METHOD@1
status: Proposed
parent:
  node_ref: P0@1
  predicate_ref: demand-aware-assignment-scope@1
  common_asset_refs: [K01@1, K02@1, K12@1]
  method_ref: feasible-assignment-optimization@1
children:
  - node_ref: P1@1
    differential: unrestricted-one-to-one-assignment
    candidate_members: [A@1, B@1, C@1]
  - node_ref: P2@1
    differential: fixed-position-constraints
    candidate_members: [D@1]
inheritance_edge_refs: [IIE-AB@1, IIE-AC@1, IIE-AD@1]
evidence_refs: [SYN-A@1, SYN-B@1, SYN-C@1, SYN-D@1]
residuals:
  - id: R-UNCERTAINTY
    description: uncertain demand model not qualified
  - id: R-OBJECTIVE
    description: competing objectives not covered
non_tree_links: [IIE-BG@1, IIE-CH@1]
qualification_ref: null
permissions_granted: []
supersedes: null
```

This is an illustrative serialization compatible in intent with SPEC-006, not a finalized schema binding. Membership decisions require their own qualification records. Synthetic evidence identifiers do not imply real observations or statistical independence.

## 10. Two-Ways CCC qualification

Forward checks: given the proposed parent predicate and a child differential, predict feasible assignment behavior and objective improvement or non-increase relative to a feasible baseline. Check role mapping, constraints, and dependencies.

Backward checks: given successful and failed applications, retrieve competing parent explanations. Could the observed improvement be explained by a different method, a change in demand, or a different baseline? Search for cases where the parent predicate holds but the predicted result fails.

Use a held-out fixture set rather than only the examples that generated the parent. A counterexample may refute a particular predicate or expose an omitted condition. Unknown is not false. Forward and backward checks based on the same synthetic fixture do not constitute independent evidence.

## 11. Organizational revision and non-tree preservation

If D fails the unrestricted method, do not discard the useful common objective. Localize the fixed-position differential and propose a constrained branch. If E requires an aesthetic objective, preserve its negative intelligence without forcing it into P0. If H borrows a demand-estimation fragment, retain its IIE even when membership is not justified.

A second Perspective can organize A, B, D, E, and F as physical objects and C and G as digital or information objects where appropriate. This is a separate proposed organization; do not import P-METHOD membership automatically. Cross-plane links retain their own scope and provenance.

A revision is a versioned delta: add, narrow, split, merge, invalidate, or remove membership. Preserve historical versions and affected dependency references. CDE rollback restores computational state where supported; it cannot undo external actions.

## 12. Bounded growth algorithm

```text
GrowOrganization(nodes, perspective, budget):
    snapshot = pin_versions(nodes, perspective)
    network = retrieve_and_propose(snapshot, budget)
    network = low_cost_exclude_and_deduplicate(network)
    while budget.remaining() and has_unprocessed_work(network):
        action = MTE.select(eligible_actions(network), budget)
        if action is None: break
        reserve_budget(action)
        result = qualify_or_acquire_support(action)
        account_actual_cost(action, result)
        record_provenance_and_residuals(result)
        if result.supports_scoped_inheritance:
            integrate_if_authorized(result)
            parents = propose_common_parents(result, network)
            enqueue_bounded(parents)
        if result.supports_membership:
            commit_versioned_membership_if_authorized(result)
        if result.refutes_or_conflicts:
            propose_narrowing_or_branch(result)
        if no_new_information_or_progress():
            defer_repeated_work()
    return organization_snapshot(), non_tree_links(), residuals()
```

Candidate parent generation is bounded by depth, neighborhood size, candidate count, and budget. MTE is an adapter to the existing selection policy, not a newly defined objective. A qualification result cannot authorize itself. Evidence roots are resolved as sets, and version-level derivation cycles are prohibited.

## 13. Gaps cantilever connection

The absence of a parent method is an organizational Gap. A qualified partial inheritance from A to C may provide a scoped Anchor for exploring a common method. A candidate parent predicate is a Segment proposal, not yet a new support. Held-out tests and counterexamples provide active support acquisition. A qualified parent may become a new Frontier support only when recursive use is explicitly authorized.

The constrained branch for D illustrates how a failed whole-method transfer can generate a more precise residual and a new extension direction. G and H remain open gaps rather than artificial successes. RDI can localize missing conditions, MES can discover other responsive spaces, NCII can propose inheritable fragments, and MTE can decide whether further exploration is worth the cost.

## 14. Comparative MVP design

| Group | Configuration |
|---|---|
| E0 | Similarity retrieval without organizational growth |
| E1 | Static expert-designed differential tree |
| E2 | Weak inheritance network with qualified edges |
| E3 | E2 plus candidate parent and differential discovery |
| E4 | E3 plus MTE, multi-Perspective revision and provenance governance |

Use identical source fixtures, held-out targets, qualification criteria, and resource ceilings. E1 receives a frozen tree built only from training fixtures. E0–E4 use the same final evaluator; E4 may allocate its budget differently. Log tree construction and maintenance cost, including expert effort, rather than treating the static tree as free. For a first implementation, expand to 60–120 nodes, two Perspectives, and at least 24 held-out tasks. Freeze the split and random seeds before comparison. Add adversarial near-duplicates, misleading high similarity, uncertain evidence, and changing constraints.

## 15. Metrics and hypotheses

Measure qualified task coverage, false membership rate, false inheritance admission rate, parent discovery precision and recall against a declared synthetic reference, candidate count, localization calls, qualification cost, maintenance cost, and held-out reuse. Report unresolved cases separately from failures. Use repeated runs and report variability where stochastic components are present.

- H1: E2 improves qualified coverage over E0 at matched budget without increasing false admission beyond a preregistered tolerance.
- H2: E3 discovers useful parent predicates not supplied in the initial collection.
- H3: E3 reduces held-out localization cost relative to E2 after including organizational maintenance cost.
- H4: E4 reduces duplicate work and false membership relative to E3 under misleading similarity and changing constraints.
- H5: Retaining qualified non-tree links improves held-out coverage relative to forcing every useful relation into a tree.

H5 requires an additional matched ablation of E4. Predeclare tolerances and minimum meaningful effects before testing. Failure to meet a criterion is informative; do not tune the evaluator after seeing held-out results.

| Result | E0 | E1 | E2 | E3 | E4 |
|---|---|---|---|---|---|
| Qualified coverage | TBD | TBD | TBD | TBD | TBD |
| False membership | N/A | TBD | N/A | TBD | TBD |
| Total resource cost | TBD | TBD | TBD | TBD | TBD |
| Held-out reuse | TBD | TBD | TBD | TBD | TBD |

## 16. MVP acceptance checks

1. Load the initial nodes without requiring a tree.
2. Store similarity separately from inheritance and membership.
3. Retrieve the low-similarity A→C candidate through a permitted route.
4. Do not admit A→E on similarity alone.
5. Reproduce the worked additive-cost calculations.
6. Reject the unconstrained D placement.
7. Retain D's feasible constrained alternative.
8. Reject F's reserved-position violation.
9. Preserve G's unknown demand as a residual.
10. Retain H's partial non-tree link without asserting membership.
11. Propose a versioned common parent with explicit predicates.
12. Require held-out qualification before membership admission.
13. Keep P-METHOD and P-OBJECT memberships separate.
14. Prevent duplicate evidence roots from inflating support.
15. Stop or defer when the resource budget is exhausted.
16. Invalidate affected memberships after a predicate change and preserve the historical snapshot.

These are proposed acceptance tests; none is claimed to have been executed against an implementation.

## 17. Reader relay invitation

Readers can contribute examples of objects or activities that look different but share a useful method, or look similar but require different methods. A failure to find a common parent is as valuable as a successful example.

```yaml
relay_id: participant-assigned
source_activity: ''
target_activity: ''
borrowed_intelligence: ''
common_method_candidate: ''
source_specific_differential: ''
target_specific_differential: ''
applicability_conditions: []
counterexample: ''
observed_outcome: ''
evidence_status: anecdotal-or-measured
alternative_perspective: ''
open_residual: ''
```

Do not include private information or proprietary data without permission. A submitted anecdote is a discovery source, not a qualified generalization. Contributors may also propose alternative clustering, formal concept analysis, or case-based reasoning baselines for later experiments.

## 18. Conclusion

A differential tree need not be the starting point of intelligence inheritance. Weak inheritance relations can reveal local commonalities, and qualified applications can motivate a more useful organization. Counterexamples help locate differentials; MTE governs whether additional organization is worth its cost. The proposed architecture preserves valuable relations that do not fit a tree and treats organization as a revisable intelligence asset.

The central research opportunity is a reciprocal growth process: organization supports inheritance, and inheritance supports organization. Its empirical value remains an open question for the proposed MVP and collective learning relay.

> Let useful inheritance suggest organization, let evidence qualify it, and let residuals keep the organization open to growth.
