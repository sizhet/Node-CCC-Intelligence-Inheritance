# SPEC-005 — Differential Tree Inheritance Operations

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## 1. Purpose and status

This specification defines a proposed interface for discovering and constructing intelligence inheritance candidates using differential-tree organization. It operationalizes the six directions introduced in NCII-007 and connects the asset, scoring, edge, and transformation contracts of SPEC-001 through SPEC-004.

A differential tree is not merely a retrieval index. Its distinctions, shared organizational context, and local differences can help a caller discover what intelligence might be inherited, what should be excluded, where an idea may have originated, and where it may be extended. These operations generate candidates rather than proofs.

The keywords MUST, SHOULD, and MAY describe requirements for a conforming prototype of this proposed specification, not claims about an existing implementation. This document does not redefine CCC, SOS, UTN, differential-tree semantics, or MTE. Adapters to existing SI implementations must preserve their native semantics.

![Multi-directional differential-tree inheritance](../figures/Fig-007-Multi-Directional-Differential-Tree-Inheritance.png)

*Figure 7. Proposed inheritance operations across hierarchical, sibling, cross-branch, cross-level and structural-pattern relationships. Organizational links are discovery routes, not automatic qualification certificates.*

## 2. Scope and prerequisites

The operation layer consumes a versioned organizational snapshot, a target context, a requested intelligence kind or residual, and an authorized resource envelope. It produces candidate Intelligence Inheritance Edges (IIEs), evidence references, exclusion records and unresolved residuals.

The layer MUST NOT silently modify a tree, execute inherited operations, or grant reuse or recursive-support permission. Tree growth is addressed by SPEC-006; MTE selection by SPEC-008; qualification by SPEC-007. A caller may use this interface for an exploratory query without requesting any learning update.

Dependencies:

- [SPEC-001 — Intelligence assets](SPEC-001-Node-CCC-Inheritable-Intelligence-Assets.md)
- [SPEC-002 — Scoring](SPEC-002-Weak-Evidence-and-Inheritability-Scoring.md)
- [SPEC-003 — IIE lifecycle](SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md)
- [SPEC-004 — Masks and operators](SPEC-004-Partial-Inheritance-Masks-and-Transformation-Operators.md)
- [NCII-007 — Multi-directional inheritance](../papers/NCII-007-Multi-Directional-Inheritance-in-Differential-Trees.md)

## 3. Organizational snapshot contract

For a Perspective P, represent a tree snapshot by

$$T_P^v=(V,E_P,r,\Delta_P,v).$$

V is the set of versioned Node CCC references; E_P is the native parent-child relation under P; r is the root; Delta_P records available distinctions or differential descriptors; v identifies the snapshot. An implementation supporting forests may use multiple roots or an explicitly virtual root that carries no inherited intelligence.

Each native edge MUST preserve its role, direction and distinction semantics. An adapter MUST NOT infer logical implication from an arbitrary organizational link. Where the native relation explicitly denotes predicate refinement, a child predicate may be expressed as a parent predicate conjoined with an additional distinction. This is a special case, not a universal tree axiom.

A snapshot MUST expose stable node references, parent and child traversal, asset references, Perspective identifiers and version information. Missing distinctions are represented as unknown, not as empty or universally satisfied constraints.

## 4. Separate organizational and inheritance relations

Three relations are kept distinct:

| Relation | Meaning | Permitted use |
|---|---|---|
| Organizational membership | Native tree relation under a Perspective | Navigation and contextual alignment |
| Candidate IIE | Proposed directed transfer of selected intelligence | Exploration and authorized probing |
| Qualified IIE | Inheritance supported for a specified use and scope | Reuse only within granted permissions |

A parent may contain an abstract method that a child cannot execute. A sibling may possess a compatible fragment despite different local constraints. A remote node may supply a better method than a nearby node. None of these cases is resolved by membership alone.

Tree distance is a retrieval feature, not a semantic distance, proof, or calibrated probability of successful inheritance.

## 5. Six inheritance operation families

The identifiers below are local operation identifiers, not replacements for the NCII inheritance primitives registry.

| ID | Operation | Discovery route | Typical candidate |
|---|---|---|---|
| DT-01 | Upstream | Node to ancestor | Common abstraction, origin, upstream constraint |
| DT-02 | Downstream | Node to descendant | Specialization, application, outlet, branch |
| DT-03 | Sibling | Shared immediate parent | Alternative local operation or distinction |
| DT-04 | Cross-Branch | Different branches | Remote complementary fragment |
| DT-05 | Cross-Level | Different organizational granularities | Method fragment, abstraction or refinement |
| DT-06 | Structural-Pattern | Corresponding substructures | Relation or Calling Path mapping |

Families may overlap. Cross-level inheritance, for example, can also be upstream or cross-branch. The operation record MUST retain all relevant descriptors without counting the same candidate repeatedly.

The direction of traversal is distinct from the direction of intelligence transfer. Searching ancestors of a target may produce a source-to-target IIE pointing downward. Searching descendants may produce an abstraction candidate pointing upward. Every result MUST explicitly identify both directions.

## 6. Upstream and downstream operations

Upstream exploration locates possible origins, shared constraints, abstractions and historical method sources. An implementation SHOULD enumerate ancestors within a bounded depth, inspect relevant assets and record distinctions crossed. It MUST distinguish an actual documented origin from a merely plausible organizational ancestor.

Downstream exploration locates potential applications, specializations and alternative outlets. It SHOULD identify child distinctions that change the applicability of a source asset. Descendant membership does not authorize execution of the source method.

For either operation, a constraint that becomes unknown after crossing a distinction MUST remain unresolved. A verified hard conflict may support scoped exclusion. A missing constraint alone is not proof of incompatibility.

Example: an abstract alignment method may be discovered at an ancestor of a machine-specific procedure. Its comparison step may transfer to a new machine while its actuator command cannot. The candidate must preserve the comparison dependencies and exclude or replace the incompatible command.

## 7. Sibling and cross-branch operations

Sibling exploration uses a shared parent as a localization aid. It compares the differential descriptors of source and target and proposes a mask selecting compatible intelligence. Shared parenthood does not establish equal operating conditions.

Cross-branch exploration may use a lowest common ancestor when defined, but MUST NOT require a nearby common ancestor for useful transfer. Candidate sources may also be located through metric retrieval or MES-SI calling, subject to the same resource envelope.

A branch traversal record SHOULD include the common ancestor if available, source and target paths, distinctions crossed, and unresolved mapping conditions. A cross-branch candidate must identify why the selected asset is relevant independently of the path length.

## 8. Cross-level and structural-pattern operations

Cross-level operations change the granularity of the inherited intelligence. They may extract a local comparison from a full method, abstract a common relation from several examples, or specialize a generic operation. Granularity changes MUST use the masks and transformation contracts of SPEC-004.

Structural-pattern inheritance maps a source subgraph or Calling Path into a target context. Given a source relation a1 --r--> a2 and proposed role mappings a1 to b1 and a2 to b2, the operation may generate b1 --r'--> b2 as a candidate. It MUST NOT assert that r' is true merely because the endpoint mappings are plausible.

Pattern mappings MUST identify required roles, relation direction, cardinality, ordering and relevant constraints. Non-injective mappings require explicit justification where distinct roles would otherwise collapse. Calling Path candidates require path-level qualification, including intermediate dependencies and side effects.

## 9. Request and response contracts

The following YAML is illustrative. Field names are proposed adapter fields; canonical IIE and asset fields remain governed by their respective specifications.

```yaml
TreeInheritanceRequest:
  schema_version: '0.1.0'
  request_id: req-005-001
  snapshot_ref: tree-alignment@3
  perspective_ref: alignment-method@1
  target_node_ref: cabinet-alignment@2
  target_context_ref: task-17@1
  gap_ref: gap-repeatability@1
  requested_asset_kinds: [Comparison, MethodFragment]
  operations: [DT-01, DT-03, DT-04, DT-05]
  limits:
    max_depth: 4
    max_visited_nodes: 80
    max_candidates: 12
    max_compute_units: 100
  authorization_ref: sandbox-read-only@1
  scoring_profile_ref: illustrative-profile@1
```

```yaml
TreeInheritanceResult:
  request_id: req-005-001
  snapshot_ref: tree-alignment@3
  status: Partial
  candidates:
    - iie_ref: iie-005-001@1
      source_node_ref: bicycle-alignment@1
      target_node_ref: cabinet-alignment@2
      operations: [DT-04, DT-05]
      traversal_direction: cross-branch
      transfer_direction: source-to-target
      route_refs: [route-17@1]
      mask_ref: mask-17@1
      transformation_plan_ref: transform-17@1
      assessment_ref: score-17@1
      lifecycle: Proposed
      residual_refs: [residual-reference-plane@1]
  exclusions: []
  visited_nodes: 24
  compute_units_used: 36
  termination_reason: CandidateLimit
  continuation_ref: continuation-17@1
```

A response MUST distinguish Complete, Partial, Deferred and Failed requests. Complete means the requested bounded computation finished, not that every possible inheritance has been discovered. Continuation tokens MUST bind the snapshot, request and remaining budget; a changed snapshot requires revalidation or a fresh request.

## 10. Candidate construction and qualification boundary

For a discovered source A and target B, construct a candidate using

$$K_c=T_{A\rightarrow B,P}(\operatorname{Resolve}(A^v,M)).$$

M is the inheritance mask; Resolve includes dependency checks; T is the transformation plan. The candidate IIE MUST retain source versions, mapping, applicable constraints, evidence roots, residuals and discovery route.

The local score of SPEC-002 MAY rank candidates for consideration. It MUST NOT grant qualification. Unknown evidence remains unknown. MTE governs pursuit and resource allocation, while Two-Ways CCC and controlled probes provide scoped qualification. Forward and backward checks are complementary and need not be statistically independent.

## 11. Bounded operation algorithm

```text
DiscoverTreeInheritance(request):
    validate authorization, snapshot and limits
    initialize frontier, visited, candidates, exclusions
    for operation in requested_operations:
        seed bounded frontier using operation and target
        while frontier is nonempty and budget remains:
            state = next permitted traversal state
            if state already visited for this operation/context: continue
            mark state visited; charge traversal cost
            inspect relevant source assets within remaining budget
            for asset in bounded asset enumeration:
                check remaining budget and candidate limit
                if reliable scoped exclusion applies:
                    record exclusion certificate; continue
                construct mask and resolve dependencies
                if unresolved dependency blocks construction:
                    record residual; continue or defer
                propose transformation and directed IIE
                assess candidate without granting qualification
                deduplicate by semantic candidate key
                retain distinct route provenance and residuals
            expand frontier within depth and visit limits
    return candidates, exclusions, residuals, accounting, continuation
```

The scheduler MUST charge asset inspection, mapping, scoring and expansion, not just visited nodes. The pseudocode is conceptual: implementations must check budgets before each costly action and return a partial result rather than overshoot. MTE selection occurs at the caller or an explicitly authorized orchestration layer.

## 12. Anti-jamming and evidence accounting

Candidate identity SHOULD include source asset versions, target context, mask, transformation, Perspective and applicability scope. Different routes to the same candidate SHOULD be consolidated while retaining provenance. Different semantic candidates MUST NOT be merged solely because their embeddings are close.

Maintain a visited key containing snapshot, operation, node and relevant mapping context. Limit depth, breadth, asset enumeration and pattern mapping attempts. A structural-pattern search may be combinatorial; no polynomial complexity claim is made for unrestricted matching.

Evidence roots MUST be unioned by identity rather than counted per traversal route. Dependency groups MUST be retained because distinct roots can still be correlated. Revisiting an ancestor through an IIE does not create independent evidence. A failed candidate may produce scoped negative intelligence but must not be globally blacklisted without justification.

## 13. Service interfaces and storage

| Interface | Responsibility |
|---|---|
| getSnapshot | Read an authorized versioned tree |
| traverse | Bounded native navigation |
| discoverUpstream | DT-01 candidate discovery |
| discoverDownstream | DT-02 candidate discovery |
| discoverSiblings | DT-03 candidate discovery |
| discoverCrossBranch | DT-04 candidate discovery |
| discoverCrossLevel | DT-05 candidate discovery |
| discoverPatterns | DT-06 candidate discovery |
| buildCandidate | Mask, dependency and transformation construction |
| resumeDiscovery | Resume a valid bounded request |
| submitForSelection | Hand candidates to MTE without granting permission |

A SQL-friendly implementation may use tree_snapshot, tree_node_ref, tree_edge, asset_ref, discovery_request, discovery_route, route_step, candidate_route, exclusion_ref and budget_event tables. Index snapshot and parent/child references, asset kind, request ID and candidate key. Recursive SQL queries MUST include cycle and depth guards. Materialized paths or closure tables MAY accelerate navigation but must be versioned and invalidated on structural changes.

## 14. Worked synthetic example

Consider a method-oriented tree containing alignment methods for bicycle wheels, cabinets and conveyor guides. A target cabinet task has a repeatability gap. An upstream search discovers a generic reference-comparison method. A cross-branch search discovers repeated measurements from wheel alignment. A cross-level operation extracts the comparison fragment rather than inheriting the entire adjustment procedure.

The candidate mask includes reference selection and repeated comparison, excludes wheel-specific adjustment, and marks reference-plane stability conditional. A transformation maps measurement roles and units. A missing stable reference produces a residual. MTE may select a controlled repeatability probe. Only a successful scoped qualification can grant reuse; recursive support requires a separate permission check.

This is a synthetic design example, not a report of experimental performance. The method-oriented tree does not imply that cabinets and bicycles share an equipment taxonomy.

## 15. Multi-perspective, tree growth and GIC integration

A Node CCC may participate in several organizational Perspectives. Each traversal MUST identify its own snapshot and Perspective. Cross-plane navigation requires an explicit mapping; it must not silently treat two parent relations as interchangeable.

Repeated qualified inheritance may motivate a candidate parent or revised distinction under SPEC-006. Such organizational growth is a separate proposal with its own qualification and reversible update. Non-tree IIEs remain valid representation options.

For a Growing Intelligence Cantilever, the target context may be a frontier segment rather than an ordinary task node. The operation layer can supply upstream support, downstream directions, sibling alternatives, remote fragments or structural mappings. A qualified fragment becomes a new support only when the relevant support contract and path-level qualification permit it. See SPEC-010 and SPEC-011.

## 16. MVP acceptance tests

The initial proposed fixture contains 30–60 synthetic assets distributed across two or more versioned Perspectives. The following tests are requirements, not completed results.

| Test | Expected behavior |
|---|---|
| AT-01 | Upstream traversal returns only authorized ancestors within depth |
| AT-02 | Downstream traversal respects depth and visit limits |
| AT-03 | Sibling discovery excludes the target itself unless explicitly requested |
| AT-04 | Cross-branch discovery records route and distinctions |
| AT-05 | Cross-level extraction retains required dependencies |
| AT-06 | Pattern mapping preserves required role distinctions |
| AT-07 | Membership alone never grants reuse permission |
| AT-08 | Traversal and transfer directions are recorded separately |
| AT-09 | Hard conflicts produce scoped exclusion records |
| AT-10 | Unknown conditions remain residuals |
| AT-11 | Duplicate routes consolidate without losing provenance |
| AT-12 | Shared evidence roots are not counted twice |
| AT-13 | Cycle or malformed snapshot fails safely |
| AT-14 | Budget exhaustion returns a bounded partial result |
| AT-15 | Changed snapshot invalidates stale continuation |
| AT-16 | Cross-Perspective mapping is explicit |
| AT-17 | Discovery does not mutate the tree or execute a method |
| AT-18 | Recursive support requires independent permission |

Evaluate candidate coverage, qualified reuse, false inheritance, exclusion errors, traversal cost, qualification cost and duplicate rate. Compare similarity-only retrieval, strict hierarchical transfer and multi-directional discovery under matched budgets. Report failures and deferred candidates, not just successful cases.

## 17. Open residuals and Relay invitation

Open questions include how to choose the most useful traversal direction under MTE, how to learn branch-specific exclusion rules without suppressing novelty, how to calibrate structural-pattern matching, and when successful cross-branch inheritance warrants organizational change. A further question is whether traversal policies themselves can become qualified method assets and improve through controlled learning.

Contributors are invited to supply small trees, counterexamples, alternative Perspectives, reproducible task fixtures and comparisons against graph or similarity retrieval. A useful contribution need not solve the entire problem: a single well-characterized distinction or failure can become a valuable intelligence asset.

## 18. Design principle and status

> A differential tree should guide the search for inheritable intelligence without deciding in advance what intelligence is entitled to cross its branches.

The six operation families, adapter contracts, algorithm and acceptance tests are proposed for v0.1.0. No implementation or experiment has been executed for this specification. Figure and subsequent specification references follow the planned repository layout and require integration checks before release.
