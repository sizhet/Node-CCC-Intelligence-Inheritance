# SPEC-006 — Weak Inheritance Network and Tree Growth

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed Engineering Specification | December 2026

## Abstract

This specification defines a proposed computational interface for discovering organizational intelligence from weak-evidence inheritance among Node CCCs. Whereas SPEC-005 uses existing differential trees to guide inheritance, SPEC-006 addresses the complementary problem: how to discover useful organization when no suitable tree exists. It introduces a versioned weak inheritance network, candidate parent discovery, differential descriptions, membership qualification, reversible organizational updates, and bounded recursive growth. Repeated successful inheritance may motivate an organizational hypothesis but does not establish membership by itself. Non-tree relations remain first-class assets. The specification is a candidate MVP contract, not a validated implementation or replacement for existing SI differential-tree semantics.

![Weak inheritance networks and growing differential trees](../figures/Fig-008-Weak-Inheritance-Network-to-Growing-Differential-Tree.png)

*Figure 8. Proposed feedback between inheritance discovery and organizational growth.*

## 1. Scope and normative conventions

MUST, SHOULD and MAY describe requirements of this proposed NCII implementation profile. They do not claim that an existing SI implementation already conforms. The specification consumes the asset, scoring, IIE, mask and traversal contracts of SPEC-001 through SPEC-005. It supplies candidate organizational updates to the existing differential-tree infrastructure and CDE. MTE remains responsible for selection and resource allocation.

The implementation MUST distinguish discovering a source, qualifying an inheritance, proposing a common parent, and qualifying organizational membership. Each operation has different evidence requirements. An organizational update MUST NOT silently grant execution or recursive-support permission.

## 2. Computational objects and invariants

Let U^v be a versioned collection of Node CCCs, some of which may already be organized under one or more Perspectives. Define a weak inheritance network for Perspective P:

$$W_P^v=(V,E_I^v,P,v).$$

E_I is a directed multiset of versioned Intelligence Inheritance Edge (IIE) references. Parallel edges may represent different selected assets, transformations, contexts or evidence. A weak network can contain qualified as well as unqualified inheritance edges; the adjective weak describes its discovery origin, not a permanent qualification ceiling.

Three relations MUST remain separately queryable:

| Relation | Meaning | Does not imply |
|---|---|---|
| S_P(a,b) | Representational similarity | Inheritance or membership |
| I_P(a→b;K,C) | Directed inheritance of selected intelligence K under C | Reverse inheritance or membership |
| M_P(a,p) | Qualified membership under parent p | Unrestricted inheritance |

A tree snapshot follows SPEC-005: T_P^v=(V,E_P,r,Delta_P,v). A network edge MUST NOT be cast directly into E_P. Organizational membership is a separate record with its own qualification and version. A network may remain cyclic; a tree projection must satisfy the applicable tree invariants. Neither requires every intelligence relation to be represented as a tree edge.

## 3. Organizational maturity

| Stage | Meaning | Permitted output |
|---|---|---|
| G0 | Unorganized or insufficiently organized CCC space | Retrieval candidates |
| G1 | Weak inheritance network | Versioned candidate and qualified IIEs |
| G2 | Candidate organization | Parent, membership and differential hypotheses |
| G3 | Qualified differential-tree organization | Scoped, versioned tree update |

These stages describe organizational maturity, not IIE lifecycle states or experiment groups. Different regions and Perspectives may occupy different stages simultaneously. G3 can regress after counterevidence; G1 need not progress to G2. A useful relational network may never justify a tree.

## 4. Weak network construction

The network builder MUST support at least three discovery routes: metric retrieval under SPEC-002, existing organizational navigation under SPEC-005, and explicit structural or method proposals supplied by a caller or LLM. Low similarity MUST NOT be a universal veto against structural analogy. Missing evidence is not negative evidence.

For each candidate, resolve selected intelligence and required dependencies using SPEC-004, create or reuse a versioned IIE under SPEC-003, and attach the retrieval route. Multiple discovery routes can support one candidate without becoming independent evidence. A canonical candidate key SHOULD include source versions, target context, Perspective, selected asset identifiers, transformation semantics and applicability scope. Hashing is an indexing aid; semantic equivalence may require additional checks.

A network query MUST filter by permission and lifecycle state. Excluded, deferred and invalidated edges remain inspectable where authorized but cannot be returned as qualified reusable intelligence.

## 5. Candidate organizational discovery primitives

| ID | Primitive | Proposed result |
|---|---|---|
| WG-01 | Neighborhood discovery | Bounded set of relevant IIEs and nodes |
| WG-02 | Shared intelligence localization | Common or transformably aligned asset fragments |
| WG-03 | Candidate parent synthesis | Explicit common predicate and scope |
| WG-04 | Differential localization | Child-specific differences and residuals |
| WG-05 | Boundary probing | Positive, negative and ambiguous membership cases |
| WG-06 | Organizational revision | Candidate split, merge, reparent or retirement |
| WG-07 | Cross-plane relay | Alternative Perspective or organization proposal |

These identifiers are local to this specification. They do not replace the NCII inheritance primitive registry. Implementations SHOULD record the calling path and the cost of each operation so that organizational discovery methods can themselves become learning candidates.

## 6. Candidate parent model

A proposed parent p is represented by (P, phi_p, K_p, B_p, R_p), where phi_p is a membership predicate or explicit membership criterion, K_p is the proposed common intelligence, B_p is the applicability boundary, and R_p is the unresolved residual set.

A shared method may justify a method-oriented organization but not an object taxonomy. The parent criterion MUST specify which kind of commonality is being asserted. A cluster of high similarity scores is not a sufficient criterion. Repeated qualified inheritance may supply a discovery signal; independent membership tests remain necessary.

For predicate-based organization, a child criterion may take the form:

$$\phi_a(x)=\phi_p(x)\land\Delta_a(x).$$

This representation is applicable only when the Perspective supports such refinement. Other SI organizational semantics MUST use their own explicit membership and differential contracts. The system MUST NOT force every relation into a Boolean taxonomy.

```yaml
CandidateOrganization:
  schema_version: '0.1.0'
  proposal_id: org-proposal-017
  version: 1
  perspective_ref: method-alignment@1
  base_tree_ref: null
  network_snapshot_ref: network-03@4
  parent:
    candidate_node_id: parent-alignment-check
    criterion: 'Uses reference comparison before corrective adjustment'
    criterion_kind: method_applicability
    common_asset_refs: [reference-comparison@1]
    scope: reversible alignment tasks
  members:
    - node_ref: fixture-adjustment@2
      membership_status: proposed
      differential: rigid fixture reference
    - node_ref: belt-tracking@1
      membership_status: proposed
      differential: moving belt reference
  supporting_iie_refs: [iie-21@1, iie-24@2]
  evidence_root_refs: [observation-12, observation-18]
  dependency_group_refs: [test-series-a, test-series-b]
  counterexample_refs: []
  residuals: [membership-boundary-not-yet-tested]
  qualification_ref: null
  lifecycle: Proposed
  permissions: []
  proposed_delta_ref: null
```

The example is synthetic. Identifiers refer to proposed local records, not existing UTN assignments. An implementation MUST resolve versioned references and validate the criterion, scope, provenance and dependencies before committing any organizational update.

## 7. Membership and differential qualification

Two-Ways CCC qualification SHOULD be applied as complementary directions of investigation. Forward probing asks whether a proposed member satisfies the parent criterion and whether the common intelligence behaves as expected in the declared scope. Backward probing asks which observed differences, failures or alternative organizations challenge that membership or the proposed commonality. These are not automatically logical inverses or independent experiments.

For each proposed membership, record Pass, Fail or Unknown, the tested scope, observation references, dependency groups and residuals. Unknown MUST NOT become Pass through default conversion. A failed member need not invalidate all other memberships. A counterexample to the parent criterion, however, may require parent revision or withdrawal.

Qualification MUST also examine whether the proposed differential is meaningful for the selected Perspective, whether it distinguishes the child from relevant alternatives, and whether it preserves required parent conditions. Overlapping sibling criteria are allowed only when the organizational semantics permit them; disjointness MUST NOT be assumed universally.

## 8. Organizational update and rollback

The proposed update is a CDE-compatible delta against an explicit base snapshot. Supported proposal kinds include create parent, attach member, revise differential, split, merge, reparent and retire. A split or merge MUST preserve provenance and distinguish semantic revision from identity replacement.

Before commit, validate current versions, membership qualifications, applicable tree invariants, access permissions, dependent assets and rollback information. A stale base version MUST cause a conflict or explicit rebase, not silent overwrite. Commit MUST be atomic within the local organizational store. External actions cannot be undone merely by rolling back a database record.

An invalidated membership MUST trigger impact analysis of dependent tree paths, retrieval indices, IIEs and GIC supports. Independent qualified intelligence SHOULD remain available if its scope and evidence remain valid. Historical snapshots and failed hypotheses SHOULD be retained subject to retention and access policies.

## 9. MTE and anti-jamming

Candidate organization generation can produce combinatorial growth. The caller MUST supply limits on retrieved nodes, examined edges, parent hypotheses, probe cost, recursion depth and wall-clock time. Low-cost exclusion SHOULD eliminate known incompatible roles, confirmed hard constraint conflicts, unchanged refuted hypotheses and duplicate proposals. A lack of current budget is a deferral, not a refutation.

MTE determines which remaining organizational proposals deserve investigation. Potential reuse, retrieval savings, coverage, maintenance cost, risk and evidence acquisition cost may be supplied as decision inputs. No local score in this specification substitutes for MTE.

Original evidence roots are conserved across network edges, parent proposals and tree updates. Root union prevents exact duplication but does not establish statistical independence. Dependency groups MUST be preserved. Circular inheritance cannot manufacture new observations. A newly proposed parent cannot serve as independent evidence for its own membership.

## 10. Bounded growth algorithm

```text
GrowOrganization(network_snapshot, tree_snapshot, request, budget):
    assert authorized(request)
    candidates = bounded_neighborhood(network_snapshot, request, budget)
    groups = discover_shared_fragments(candidates, request.perspective)
    proposals = bounded_parent_and_revision_proposals(groups, budget)
    proposals = deduplicate_and_check_provenance(proposals)
    viable, excluded, deferred = low_cost_exclusion(proposals, request)
    selected = MTE.select(viable, budget.remaining())
    for proposal in selected:
        if budget.exhausted():
            defer_remaining()
            break
        result = qualify_memberships_and_differentials(proposal, budget)
        if result.requires_support:
            record_residual_and_request_support(result)
        if result.supports_scoped_update:
            delta = build_versioned_delta(tree_snapshot, result)
            if validate_delta(delta) and authorized_commit(delta):
                commit_atomically(delta)
                refresh_affected_indices()
            else:
                record_conflict(delta)
        preserve_network_edges_and_evidence(result)
    return updates, excluded, deferred, residuals, cost_ledger
```

Every nested operation MUST consume the shared budget. A successful update may schedule a later bounded invocation; it MUST NOT automatically start unlimited recursive growth. Partial qualification may justify a narrower revised proposal, not admission of the original broader proposal.

## 11. Service interfaces

| Interface | Contract |
|---|---|
| buildNetwork(request) | Return a versioned network snapshot and retrieval ledger |
| queryNeighborhood(snapshot, filters, budget) | Return bounded, permission-filtered edges |
| proposeOrganization(snapshot, perspective, budget) | Return candidate parent or revision records |
| localizeDifferentials(proposal) | Return proposed differences and residuals |
| qualifyMembership(proposal, probePlan) | Return scoped qualification records |
| planTreeDelta(proposal, baseVersion) | Return an inspectable reversible delta |
| commitTreeDelta(delta, authorization) | Return new version or conflict |
| invalidateMembership(ref, evidence) | Return affected dependencies and requalification tasks |
| rollbackTreeDelta(ref, authorization) | Return compensating update or conflict |
| relayPerspective(proposal, targetPerspective) | Return new candidate mapping, not inherited qualification |

All write interfaces SHOULD support idempotency keys, audit records and explicit error codes. Suggested errors include STALE_VERSION, BUDGET_EXHAUSTED, MISSING_DEPENDENCY, UNQUALIFIED_MEMBERSHIP, TREE_INVARIANT_VIOLATION and UNAUTHORIZED. Read access does not imply permission to propose or commit changes.

## 12. SQL-friendly storage profile

Suggested relations: network_snapshot, network_edge_ref, organization_proposal, candidate_member, membership_qualification, organizational_delta, tree_snapshot, tree_membership, evidence_root_ref and dependency_group_ref. Primary keys SHOULD include identity and version where appropriate. Foreign keys SHOULD resolve immutable references. Index network edges by source, target, Perspective and lifecycle; index memberships by parent, child, Perspective and snapshot. Recursive CTEs may support bounded traversal with cycle detection. Metric indexing is optional and cannot replace qualification.

The store MUST support consistent snapshot reads. An implementation may use a graph database or another substrate if the same invariants are maintained. This is a logical storage profile rather than executable database DDL.

## 13. Multi-plane and GIC integration

A node may participate in different organizations under different Perspectives. A method-oriented parent may coexist with a subject-oriented or another SOS-compatible organization without forcing their merger. Cross-plane mapping MUST record role correspondences and unresolved differences. MES-SI may discover alternative organizational planes; NCII identifies inheritable fragments; MTE governs pursuit.

A newly qualified organization can improve GIC source discovery, reveal upstream anchors and suggest downstream directions. It does not itself qualify a cantilever segment. GIC may in turn expose repeated successful inheritance patterns that motivate new organization proposals. Active support acquisition can resolve missing membership evidence. Support permission remains independently governed under SPEC-001 and the GIC specifications.

## 14. Synthetic worked example

Consider three tasks: adjusting a cabinet door, aligning a bicycle wheel, and tracking a conveyor belt. Each may use a reference comparison before correction. Their objects and physical constraints differ. A fourth task, replacing a broken component without alignment, provides a negative case. A fifth task uses a reference comparison only after correction and is ambiguous under the proposed criterion.

A network initially records partial inheritance of reference comparison from cabinet adjustment to wheel alignment, and from wheel alignment to belt tracking. It retains the differing correction operations as excluded or conditional mask entries. If the shared method fragment is independently qualified, the system proposes a method-oriented parent: reference-guided corrective alignment. Membership tests examine the timing and role of comparison, not equipment similarity. The fourth task fails; the fifth remains Unknown until the criterion or evidence is clarified. The parent may be committed for the three qualified members only if the revised scope and differentials are validated. All original cross-domain IIEs remain available independently of the tree.

This example illustrates the contract; no empirical performance or membership result has been measured.

## 15. MVP acceptance tests

Use a synthetic fixture of 60–120 nodes, at least two Perspectives, positive and negative memberships, duplicate evidence roots and version conflicts. The following tests are proposed, not executed.

| ID | Test | Required outcome |
|---|---|---|
| AT-01 | No existing tree | Network can be created without membership |
| AT-02 | High similarity only | No automatic parent admission |
| AT-03 | Low similarity structural match | Candidate route remains available |
| AT-04 | Directed inheritance | Reverse edge not inferred |
| AT-05 | Parallel IIEs | Distinct masks and scopes preserved |
| AT-06 | Duplicate retrieval | One canonical candidate, multiple route records |
| AT-07 | Shared evidence roots | No duplicate root count |
| AT-08 | Correlated roots | Dependency groups preserved |
| AT-09 | Missing membership evidence | Unknown remains Unknown |
| AT-10 | Counterexample | Scope revision or rejection recorded |
| AT-11 | Perspective mismatch | No implicit cross-plane membership |
| AT-12 | Tree cycle proposal | Commit rejected |
| AT-13 | Stale snapshot | Conflict or explicit rebase |
| AT-14 | Budget exhaustion | Remaining proposals deferred |
| AT-15 | Invalidation | Dependent paths flagged for review |
| AT-16 | Rollback | Prior semantics restored via versioned update |
| AT-17 | Non-tree edge | Preserved after tree commit |
| AT-18 | GIC integration | No automatic recursive-support permission |

Compare static tree retrieval, similarity-only discovery, weak network discovery, candidate organization growth, and governed reversible multi-perspective growth under matched budgets. Measure qualified membership precision and coverage against fixture labels, valid inheritance yield, retrieval cost, false exclusions, maintenance cost, evidence duplication and rollback correctness. Include held-out tasks to assess reuse rather than memorization of the fixture.

## 16. Open residuals and Relay

Open questions include how to discover useful parent criteria without excessive search, when overlapping organization is preferable to tree projection, how to measure organizational utility across changing tasks, and how to learn discovery strategies without weakening qualification. A further question is whether repeated partial inheritance can produce organizational structures that outperform manually designed structures under comparable cost and risk. These are research hypotheses, not established results.

## 17. Related NCII assets

- [NCII-008 — Weak Inheritance Networks and Growing Differential Trees](../papers/NCII-008-Weak-Inheritance-Networks-and-Growing-Differential-Trees.md)
- [SPEC-003 — Intelligence Inheritance Edge and Lifecycle](SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md)
- [SPEC-005 — Differential Tree Inheritance Operations](SPEC-005-Differential-Tree-Inheritance-Operations.md)
- [SPEC-007 — Multi-Perspective and Two-Ways CCC Qualification](SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md)
- [EX-006 — Weak Evidence Network to Differential Tree Lab](../examples/EX-006-Weak-Evidence-Network-to-Differential-Tree-Lab.md)

## 18. Design principle

> Inheritance can suggest how intelligence should be organized; qualified organization can help intelligence discover what to inherit next. Neither direction should be allowed to certify itself.

The proposed architecture preserves this feedback while keeping discovery, qualification and structural commitment separate. All interfaces, identifiers and acceptance criteria in this document remain subject to implementation, validation and collective learning Relay.
