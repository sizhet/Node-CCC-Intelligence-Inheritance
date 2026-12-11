# NCII-008 — Weak Inheritance Networks and Growing Differential Trees

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Research Relay Piece | December 2026

## Abstract

People frequently discover useful relationships before they know how to classify the things involved. A mechanic may borrow a diagnostic distinction from another trade; a teacher may recognize a common learning difficulty across apparently unrelated subjects. Repeated, successful borrowing may eventually reveal a shared abstraction or a useful organizational distinction. This paper proposes a computational counterpart within Structural Intelligence (SI): a weak inheritance network can exist before a differential tree is available, and qualified intelligence inheritance can subsequently supply evidence for candidate organizational structures. The relationship is bidirectional. Differential trees facilitate inheritance discovery, while inheritance experience may support tree construction, revision, and branching. We distinguish retrieval similarity, directed intelligence inheritability, and organizational membership; introduce a four-stage organizational maturity model; and propose MTE-governed algorithms for discovering candidate parents, testing distinctions, preserving cross-tree links, and reversibly integrating organizational changes. The approach is connected to Growing Intelligence Cantilevers (GIC), multi-Perspective organization, and autonomous method learning. All algorithms and performance hypotheses are proposals, not validated results.

![Weak inheritance networks and growing differential trees](../figures/Fig-008-Weak-Inheritance-Network-to-Growing-Differential-Tree.png)

*Figure 8. Proposed progression from an initially unorganized CCC space through weak inheritance networks and candidate organization to qualified, evolving differential trees. Non-tree relations remain available throughout.*

## 1. Discovering a family before naming it

Imagine three people solving different practical problems. One repairs a bicycle whose wheel rubs against its frame. Another adjusts a cabinet door that does not close properly. A third investigates a conveyor belt that repeatedly moves sideways.

They may not initially classify these problems together. Nevertheless, one person may borrow the idea of inspecting alignment before replacing a component. Another may borrow the distinction between a persistent offset and an intermittent disturbance. Over time, repeated successful borrowing may suggest a common family of diagnostic methods.

The family was not necessarily known before the borrowing occurred. Its discovery may be a consequence of learning.

This observation motivates a central NCII question: can intelligence inheritance operate without an existing organizational hierarchy, and can its accumulated experience subsequently help construct that hierarchy?

The question matters particularly at the frontier of knowledge. A system that requires an established tree before it can learn from another node may be unable to explore precisely those Gaps for which its organization is incomplete.

## 2. Organization and inheritance are complementary processes

NCII-007 described multi-directional inheritance within differential trees. This paper considers the complementary situation: the tree is absent, incomplete, unsuitable for the current Perspective, or itself an object of learning.

Two processes are proposed:

- **Organization-assisted inheritance:** a tree, distinction, or typed relationship helps locate candidate intelligence assets.
- **Inheritance-assisted organization:** accumulated inheritance outcomes help propose shared abstractions, distinctions, and organizational relationships.

Neither process guarantees the other. Two nodes may share a useful method without belonging to the same object class. Conversely, two members of a class may require incompatible methods because their operating conditions differ.

A useful organizational structure must therefore declare what it organizes: object type, subject role, behavior, method applicability, constraint, or another Perspective. The same nodes may participate in several structures without contradiction.

## 3. The initially unorganized CCC space

Let an initial collection be

$$U^v=\{a_1,a_2,\ldots,a_n\},$$

where each node has a stable identity, a version, a set of addressable intelligence assets $K(a)$, and available observations and provenance. The superscript $v$ denotes a snapshot version.

Unorganized does not mean meaningless. Nodes may already have descriptions, embeddings, constraints, historical records, and local relationships. It means that no sufficiently qualified differential tree is available for the current organizational task.

For a Perspective $P$, a task context $C$, and a selected asset $k\in K(a)$, the system may ask whether $k$ can contribute to a target node $b$.

Retrieval may use metric distances, textual search, historical cases, existing typed links, or LLM-generated analogies. These mechanisms identify opportunities for investigation. They do not establish inheritance or membership.

## 4. Three distinct relations

| Relation | Question | Typical evidence | What it does not establish |
|---|---|---|---|
| Similarity $S_P(a,b)$ | How alike are these representations under P? | Embedding, feature overlap, metric distance | Applicability of a particular method |
| Directed inheritability $I_P(a\to b\mid k,C)$ | Can this selected asset contribute to the target under C? | Mapping, constraints, trials, counterexamples | Common organizational membership |
| Membership $M_P(a,p)$ | Does node a satisfy the declared distinction of parent p? | Explicit predicate and supporting observations | Applicability of every parent asset |

Similarity can be symmetric while inheritance is directional. A detailed procedure may supply a useful abstraction to another node, while the abstraction cannot supply all details of the original procedure in return.

Membership can also remain unknown even when a particular inheritance operation is qualified. The three relations should be stored and updated independently.

For normalized similarity, a weak retrieval band may be written as $\theta_{min}<S_P(a,b)<1$. For a nonnegative distance, an analogous nonzero band is $0<D_P(a,b)<\delta_{max}$. These are optional resource-control bands, not definitions of all weak evidence. Exact representation matches may still conceal differences, and remote analogies may be valuable outside a chosen band.

## 5. Weak inheritance networks

Define a directed, typed multigraph:

$$W_P^v=(V,E_I^v),$$

where each edge in $E_I^v$ is an Intelligence Inheritance Edge (IIE). Multiple edges may connect the same pair of nodes because different assets, transformations, conditions, or evidence sources are involved.

An edge can be proposed without any existing tree relationship. Its record identifies source and target versions, selected intelligence, transformation, context, evidence, counterexamples, residuals, and operational state. The term *weak inheritance network* refers to a network capable of retaining weakly supported proposals alongside qualified relations; it does not imply that every edge remains weak.

Candidate, excluded, deferred, probing, qualified, integrated, invalidated, and archived records must be distinguishable. A query for reusable intelligence must not silently treat all network edges as qualified.

The graph may contain cycles, but evidence dependencies must be tracked separately. A cycle of borrowing is not a cycle of independent confirmation.

## 6. Four stages of organizational maturity

| Stage | Organizational state | Principal operation | Exit criterion |
|---|---|---|---|
| G0 | Unorganized CCC space for the selected Perspective | Retrieve and compare | Addressable candidate relations exist |
| G1 | Weak inheritance network | Propose, exclude, probe, qualify IIEs | Repeated patterns warrant organizational investigation |
| G2 | Candidate organization | Propose parents, distinctions, and memberships | Explicit organizational claims survive appropriate tests |
| G3 | Qualified differential tree or forest | Use, monitor, revise, branch | Continued qualification within declared scope |

These are organizational maturity labels, not the experimental group labels used elsewhere in NCII. They are not compulsory sequential states for every node. A region may remain a network indefinitely; another may already possess a useful tree. Different Perspectives may occupy different stages simultaneously.

A G3 tree is qualified relative to a declared purpose and evidence version. It is not an assertion that the organization is final or universally correct.

## 7. From repeated inheritance to candidate parents

Suppose several nodes have independently supported inheritance outcomes involving an asset pattern $q$. The system may propose a parent CCC representing the shared conditions under which $q$ is applicable.

A candidate parent can be represented as

$$p=(P,\phi_p,K_p,B_p,R_p),$$

where $\phi_p$ is a proposed membership predicate, $K_p$ the proposed common assets, $B_p$ the applicability boundary, and $R_p$ unresolved residuals.

The parent is a hypothesis about organization, not merely the centroid of an embedding cluster. A centroid may be a useful retrieval aid, but does not by itself specify a meaningful distinction.

A candidate parent proposal should identify:

- What is common and what is deliberately excluded.
- Which source observations and qualified IIEs motivated the proposal.
- Whether the commonality concerns object identity, behavior, method, or another role.
- Which near-neighbor counterexamples would challenge the proposed distinction.
- What additional observations are needed to qualify membership.

Repeated inheritance may reveal a shared method family without revealing a shared object family. The parent must be placed in the appropriate organizational Perspective rather than forcing these two conclusions to coincide.

## 8. Differential distinctions and qualification

A differential tree requires more than a collection of parent labels. Each child relation must express a meaningful distinction from its parent or siblings.

For a proposed parent $p$ and child $a$, let $\Delta_P(p,a)$ denote the declared differentiating conditions. A simple conjunctive membership model, where appropriate, is

$$\phi_a(x)=\phi_p(x)\land\Delta_P(p,a)(x).$$

This expression is a candidate design for predicate-based hierarchies, not a universal definition of differential trees. Other organizational semantics may require different rules. Unknown observations must remain unknown rather than being converted into negative evidence.

Two-Ways CCC qualification can be operationalized here through complementary inquiries: from the proposed common structure toward expected observations and applicability, and from observed cases and failures back toward the proposed structure. The two directions provide different tests; they are not automatically logical inverses or independent evidence.

Qualification should include positive cases, near-miss cases, counterexamples, and held-out cases where available. A distinction that simply memorizes its motivating examples should not be treated as a generalizable organizational result.

## 9. MTE-governed organization selection

The number of possible clusters, parent predicates, and tree structures can grow rapidly. An unrestricted search for organization risks consuming the resources that the organization was intended to save.

NCII therefore proposes early exclusion of clearly incompatible or redundant proposals, followed by MTE-governed selection of organizational experiments. Examples of low-cost exclusion include incompatible role semantics, violated hard constraints, duplicate proposals without new residuals, and previously refuted predicates under unchanged conditions.

A local organizational utility estimate might be

$$J(p)=w_r R(p)+w_u U(p)-w_e E(p)-w_m M(p),$$

where $R$ estimates future retrieval savings, $U$ expected reuse benefit, $E$ qualification cost, and $M$ maintenance cost, all normalized to comparable scales. Weights are illustrative and require calibration. This is a possible input to MTE, not a replacement for MTE or a probability of correctness. Hard constraints and evidence requirements remain separate.

A proposal with low immediate utility may be deferred rather than permanently rejected. A rare distinction can become valuable when a new task or residual appears.

## 10. A reversible tree-growth algorithm

```text
GrowOrganization(nodes, network, perspective, budget):
    patterns = find_repeated_asset_and_mapping_patterns(network)
    proposals = propose_parents_and_distinctions(patterns, perspective)
    proposals = exclude_hard_conflicts_and_duplicates(proposals)
    selected = MTE_select(proposals, budget)

    for proposal in selected:
        evidence = collect_membership_and_boundary_evidence(proposal)
        evidence = deduplicate_by_provenance(evidence)
        result = qualify_two_ways(proposal, evidence)

        if result.supported_within_scope:
            delta = construct_reversible_organizational_delta(proposal)
            if structural_invariants_hold(delta):
                integrate_versioned(delta)
                schedule_affected_edge_requalification(delta)
            else:
                retain_as_network_or_alternative_perspective(proposal)
        else:
            retain_residuals_and_failure_evidence(proposal, result)

    return updated_organization_and_network
```

The algorithm is intentionally modular. Pattern discovery, MTE selection, and qualification are interfaces requiring concrete implementations. The integration operation should preserve stable node identities, declared edge semantics, acyclicity of each tree, and provenance links. It should not delete valid non-tree IIEs merely because a new tree has been introduced.

For a first MVP, candidate predicates can be human-authored from a small feature vocabulary. Automated predicate synthesis and LLM proposal generation can be introduced after the basic lifecycle is testable.

## 11. A synthetic diagnostic example

Consider five hypothetical CCC nodes. These are designed examples, not measured equipment records.

| Node | Context | Observation | Candidate method asset |
|---|---|---|---|
| A | Bicycle wheel | Persistent lateral offset | Inspect alignment before replacement |
| B | Cabinet door | Persistent geometric offset | Inspect alignment before replacement |
| C | Conveyor belt | Persistent lateral drift | Inspect alignment and load conditions |
| D | Bicycle wheel | Intermittent rubbing only under load | Inspect load-dependent deformation |
| E | Conveyor belt | Sensor reports offset despite normal physical position | Verify measurement channel |

Suppose controlled synthetic trials support the usefulness of the alignment-first distinction for A, B, and C, but not as a sufficient diagnostic for D or E. A candidate parent might be *persistent physical alignment deviation under verified observation*.

This parent belongs to a diagnostic applicability Perspective, not an equipment taxonomy. A and D may remain siblings in an equipment tree while occupying different branches in a diagnostic tree. C and E may similarly share equipment type but differ in diagnostic direction.

The inherited asset is the order of inspection, not a claim that the same mechanical adjustment works across all three devices. C retains its load-specific constraints. E supplies negative intelligence: apparent offset is insufficient when the measurement channel is unreliable.

If future cases show that persistent offset alone is not enough, the parent predicate can be revised to include the missing distinction. Existing qualified local inheritance remains valid only within its independently established scope.

## 12. Residual-driven merge, split, and rollback

A qualified organization is a working asset subject to revision. Residuals can reveal that a distinction is too broad, too narrow, unstable, or inappropriate for a new task.

| Residual | Candidate response | Required safeguard |
|---|---|---|
| Two branches repeatedly support the same assets | Propose shared parent or merge | Preserve differences and counterexamples |
| One branch contains incompatible outcomes | Propose split or conditional distinction | Test on held-out cases |
| A node has useful relations across branches | Add typed non-tree link | Do not force common membership |
| A parent fails under a changed context | Narrow applicability or invalidate | Requalify dependent assets |
| A new Perspective explains outcomes better | Create alternative organization | Preserve prior valid Perspective |

CDE-style reversible deltas provide a possible engineering basis for these changes. A rollback must restore the prior organizational snapshot and mark dependent conclusions for review; it cannot erase external actions that have already occurred. For this reason, experimental organizational changes should first be evaluated in a sandbox or shadow index.

## 13. Multi-plane organization and non-tree intelligence

A single tree cannot generally express all useful relationships. A method may connect nodes in different equipment families, a constraint may connect otherwise unrelated methods, and a historical failure may supply a warning across several domains.

The architecture therefore maintains both organizational planes and an inheritance network. MES-SI-style Calling–Echoing–Grouping may help discover responsive regions across planes. NCII then asks what specific intelligence can be inherited from those regions.

A new organizational plane should be created only when it offers a meaningful distinction and sufficient expected value to justify its cost. The goal is not maximum tree count or maximum graph density, but useful localization and qualified reuse.

## 14. Evidence independence and anti-jamming

Consider A lending an asset to B, B adapting it for C, and C lending a version back to A. This may be a productive circulation path. It is not three independent observations of the original asset's correctness.

Every IIE and organizational proposal should reference original evidence identifiers and derivation dependencies. A simple MVP can count unique evidence roots, while recording shared datasets, observers, or experimental conditions that may create dependence even between distinct identifiers.

Candidate quotas, bounded search depth, duplicate detection, deferred queues, and requalification triggers can limit Candidate Jam, Qualification Jam, Structural Pollution, and Recursive Jam. These controls should be evaluated for missed opportunities as well as computational savings.

Intelligence may proliferate through transformation and reuse; original evidence must not falsely proliferate through circulation.

## 15. Growing Intelligence Cantilevers

A Gap may occur where no suitable parent, method family, or organizational direction is known. The weak inheritance network offers a way to start exploring without waiting for a complete tree.

A frontier node can borrow a small distinction from a remote node, qualify its limited usefulness, and use that result as a new local support. Repeated exploration may reveal a candidate method family, which can subsequently improve localization for later extensions.

This creates a proposed recursive relationship:

```text
Gap -> weak inheritance discovery -> MTE selection -> qualification
    -> supported local extension -> candidate organization
    -> improved localization -> next frontier exploration
```

Organizational qualification and cantilever qualification remain separate. A new parent is not automatically a valid support for an engineering action. Path-level distortion, independent observations, and active support acquisition must still be evaluated. NCII-012 and NCII-013 develop these requirements further.

## 16. MVP design and evaluation

Construct a small versioned corpus of 60–120 CCC nodes with several overlapping method and object Perspectives. Include known distinctions, deliberately ambiguous cases, misleading similarity pairs, and a held-out set. Hide the organizational labels from discovery algorithms while retaining them for evaluation where meaningful.

| Group | Discovery and organization strategy |
|---|---|
| W0 | Similarity retrieval without organization growth |
| W1 | Static expert-authored differential tree |
| W2 | Weak inheritance network without tree growth |
| W3 | Network plus candidate parent and distinction discovery |
| W4 | W3 plus MTE, provenance, reversible updates, and multi-Perspective organization |

Use comparable task sets and resource budgets, report the cost of expert input, and repeat experiments across different data orders. An expert tree is a useful baseline, not necessarily the only correct organization. Evaluate both structural quality and downstream task utility.

Metrics include qualified inheritance precision and coverage, held-out membership accuracy, retrieval cost, qualification cost, organizational maintenance cost, duplicate proposals, false evidence amplification, and recovery after injected counterexamples. Report the fraction of useful non-tree relations retained and the cost of rollback. For gap exploration, record qualified extension depth and independent support acquisition rather than raw path length alone.

No experiment has been run for this paper. Corpus size and group definitions are initial design choices.

## 17. Testable hypotheses

| ID | Hypothesis | Potential falsification |
|---|---|---|
| H08-1 | Repeated qualified inheritance helps discover useful organizational distinctions. | No improvement over similarity-only clustering on held-out tasks at matched cost. |
| H08-2 | Separating membership from inheritability reduces false method transfer. | False transfer remains unchanged or increases under comparable coverage. |
| H08-3 | Retaining non-tree links improves qualified cross-domain reuse. | Links add maintenance cost without measurable reuse benefit. |
| H08-4 | MTE and provenance controls improve effective organizational growth per resource unit. | Controls suppress useful discoveries more than they reduce waste and error. |
| H08-5 | Reversible residual-driven revision improves recovery after organizational failures. | Recovery is no better than rebuilding a static index at comparable cost. |

These local hypotheses elaborate the repository-wide hypotheses concerning tree discovery, multi-Perspective complementarity, and governed proliferation. Negative results should be retained as research assets.

## 18. Research boundaries and related directions

Conceptual neighbors include hierarchical clustering, formal concept analysis, ontology learning, case-based reasoning, graph learning, and continual learning. Formal concept analysis, for example, offers established methods for relating objects and attributes; case-based reasoning provides a framework for retrieving and adapting previous cases. NCII does not claim to replace these approaches or to have established novelty over them. Its proposed focus is the feedback between qualified, fine-grained intelligence inheritance and the evolving organization used for subsequent inheritance.

Useful starting references are B. Ganter and R. Wille, *Formal Concept Analysis: Mathematical Foundations* (1999), and A. Aamodt and E. Plaza, “Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches” (1994). These are orientation references, not a systematic literature review.

Open questions include how to choose organizational granularity, distinguish genuine shared abstractions from correlated outcomes, maintain competing Perspectives, and determine when a network should remain a network. The engineering benefits of the proposed feedback loop are unverified.

## 19. Collective Learning invitation and conclusion

Readers need not be specialists in graph algorithms to contribute. Consider a method that you borrowed from an apparently unrelated activity. What part was useful? What part failed? Did repeated borrowing reveal a common family that you had not previously recognized? Would that family describe the objects themselves, the methods, or the conditions under which the methods work?

A useful Relay contribution records the source and target, the inherited fragment, the observed outcome, the proposed common distinction, and at least one boundary or counterexample. Failed classifications are as welcome as successful ones.

The central proposition of this paper is that organization need not always precede intelligence inheritance. It may also grow from inheritance experience. Differential trees and weak inheritance networks can thus become complementary, evolving resources rather than competing representations.

> We need not already know the family before learning from its possible members. But we must qualify the family before relying on its membership.

### Repository connections

- [NCII-005 — Weak Evidence and Intelligence Inheritability](NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md)
- [NCII-007 — Multi-Directional Inheritance in Differential Trees](NCII-007-Multi-Directional-Inheritance-in-Differential-Trees.md)
- [NCII-009 — Multi-Perspective SOS and Relational Inheritance](NCII-009-Multi-Perspective-SOS-and-Relational-Inheritance.md)
- [SPEC-006 — Weak Inheritance Network and Tree Growth](../specs/SPEC-006-Weak-Inheritance-Network-and-Tree-Growth.md)
- [EX-006 — Weak Evidence Network to Differential Tree Lab](../examples/EX-006-Weak-Evidence-Network-to-Differential-Tree-Lab.md)
- [Research — Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

*Release status: conceptual research and proposed engineering design. Forward references and the figure are planned repository assets; their presence in this document does not imply implementation or validation.*
