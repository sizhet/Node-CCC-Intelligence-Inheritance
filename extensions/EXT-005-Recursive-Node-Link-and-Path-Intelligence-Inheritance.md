# EXT-005 — Recursive Node, Link and Path Intelligence Inheritance

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Research Extension | December 2026

## Abstract

Intelligence inheritance need not be confined to the contents of an individual Node CCC. Relations between nodes, transformations carried by links, and the organization of entire calling paths can themselves contain reusable intelligence. This extension proposes a recursive framework in which node, link and path intelligence become selectable, transformable and independently qualifiable inheritance assets. It connects NCII with Calling Path Intelligence, Trajectory Channel Intelligence (TCI), Flow Intelligence Unification (FIU), and Growing Intelligence Cantilever (GIC) engineering. Particular attention is given to path-level qualification, dependency preservation, cumulative distortion, evidence provenance, and MTE-governed resource allocation. A deterministic synthetic example and a proposed experimental program distinguish successful execution from durable method learning. The framework is a research proposal, not a report of validated autonomous intelligence growth.

![Cantilever distortion, active support and rollback](../figures/Fig-016-Cantilever-Distortion-Active-Support-and-Rollback.png)

*Figure 16. Proposed path-level support, distortion control and revision mechanisms. The figure is a conceptual architecture, not experimental evidence.*

## 1. Motivation: intelligence between the nodes

A person learning to repair a device may inherit a diagnostic observation from one experience, a comparison rule from another, and an order of operations from a third. The useful intelligence is not necessarily the sum of these fragments. It may lie in knowing which observation should precede which intervention, when to branch, and when to return to an earlier question.

Similarly, a student may know several mathematical operations without knowing how to organize them into a proof. A technician may know several tests without knowing which test most economically separates competing explanations. A software system may possess many callable tools without possessing a reliable calling strategy.

These examples motivate three distinct loci of intelligence: nodes, links and paths. The distinction is operational rather than ontological. A path may itself become a Node CCC when it is represented as a reusable method asset. Its internal structure must remain accessible whenever qualification or revision requires it.

## 2. Three inheritance objects and their boundaries

| Object | Candidate inheritable intelligence | Typical residual |
|---|---|---|
| Node | Features, constraints, observations, local operations | Missing preconditions |
| Link | Role correspondence, transformation, dependency, transition rule | Invalid mapping or interface |
| Path | Ordering, branching, stopping, recovery, coordination | Invalid composition or accumulated error |

A link is not automatically intelligent merely because it connects two nodes. Its intelligence is the explicit or discoverable capability associated with the relation. Likewise, a recorded execution trace is not automatically a reusable method. A trace describes what occurred; a method additionally specifies when and why a sequence or branching policy may be reused, what dependencies it requires, and how its success is assessed.

The proposed abstraction is perspective-dependent. A path in a process perspective can become a node in a method-library perspective. This re-expression does not confer new evidence or permissions.

## 3. Recursive representation

Let a versioned graph be G_P^v = (N, L, P, v), where P is the perspective and L is a set of typed directed links. A path asset may be represented as:

```
PathAsset = (id, version, nodes, links, control_policy,
             entry_contract, exit_contract, dependencies,
             evidence, residuals, permissions)
```

A path can be linear, branching or iterative. For a branching path, the control policy identifies the branch predicates and stopping conditions. For an iterative path, it also identifies a finite execution budget or another justified termination condition.

A higher-level node can reference a path asset rather than copying its internal graph. A higher-level link can reference a transformation between two such assets. Recursion therefore enables representation at several granularities without requiring all details to be expanded at every call.

Recursive references must be versioned. Conceptual graph cycles may be legitimate; circular evidential justification is not. Execution recursion requires explicit bounds. A path that invokes itself is not evidence of its own correctness.

## 4. Candidate inheritance operators

The following proposed operators supplement, rather than replace, the NCII inheritance primitive registry.

| ID | Operator | Intended effect |
|---|---|---|
| NLP-01 | Node Fragment Selection | Select local intelligence with dependencies |
| NLP-02 | Link Role Mapping | Map a relation between source and target roles |
| NLP-03 | Link Transformation Reuse | Adapt a transformation to a new interface |
| NLP-04 | Subpath Extraction | Extract a reusable sequence or policy fragment |
| NLP-05 | Path Reordering | Propose a different order subject to dependencies |
| NLP-06 | Branch Policy Inheritance | Transfer a conditional choice or stopping rule |
| NLP-07 | Path Composition | Join compatible fragments from one or more sources |
| NLP-08 | Negative Path Inheritance | Preserve a scoped failed sequence or transition |
| NLP-09 | Path Encapsulation | Represent a qualified path as a higher-level node |
| NLP-10 | Recursive Method Revision | Revise a nested path and localize affected dependents |

These operators generate candidates. None is a general-purpose correctness theorem. Their applicability depends on the selected assets, the target context, the transformation and the intended use.

## 5. Relational inheritance and two-step reasoning

Suppose a source relation R connects A1 to A2. Weak evidence suggests correspondences between A1 and B1, and between A2 and B2. NCII may propose a target relation R' connecting B1 to B2.

This proposal requires more than two similarity scores. The roles, direction, domain, range, preconditions and transformation of R must be examined. For example, the relation 'precedes' does not imply 'causes'; a functional dependency does not necessarily imply temporal precedence. A mapping that reverses roles can invalidate the relation even when the individual nodes are highly similar.

Two-Ways CCC can generate forward predictions and backward candidate explanations. Neither direction is automatically the logical inverse of the other. The evidence used in both directions must be audited for common roots.

## 6. Partial inheritance of paths

A path mask may select nodes, links, branch predicates or subpaths. Selection is not simply deletion from a list. Removing an observation may invalidate a later decision that depends on it; removing a recovery branch may make the resulting method unsafe under an otherwise supported condition.

A candidate mask should therefore be closed over mandatory dependencies, or explicitly retain unresolved dependencies as residuals. If a dependency cannot be inherited, the system can propose a replacement, acquire active support, or defer the candidate.

Full inheritance is relative to a specified asset boundary. Even an unchanged path requires target-context qualification. Partial inheritance can preserve a useful control policy while replacing its domain-specific operations. Conversely, a path may preserve operations while replacing their ordering policy.

## 7. Path qualification is not the sum of node qualification

Consider two individually supported transformations f: A -> B and g: B -> C. Their composition g(f(A)) is a candidate path. Qualification requires that the output contract of f satisfies the input contract of g in the actual target context. Shared state, units, timing, resource consumption and side effects can invalidate the composition.

A proposed path qualification contract includes:

- Entry conditions and required evidence.
- Compatibility of adjacent interfaces and shared state.
- Branch predicate coverage, including unknown observations.
- Termination and resource limits.
- Target success criteria and prohibited effects.
- Path-level counterexamples and provenance.
- Separate permissions for scoped reuse, execution and recursive support.

Local support is necessary for many compositions but is not generally sufficient. A path-level test must evaluate interactions that individual tests do not cover.

## 8. Synthetic example: inheriting a diagnostic calling path

Consider a serial processing system with demand 11 jobs/s, capacities (12, 7, 10) jobs/s, and an additive monitor bias of -1 jobs/s. The deterministic reference model is:

```
T = min(demand, capacity_1, capacity_2, capacity_3)
y = T + bias
```

The actual throughput is 7 and the displayed throughput is 6. The learning agent initially sees only demand and displayed throughput. Simulator truth is reserved for evaluation and authorized probes.

Three source paths are available as fragments:

| Source | Fragment | Limitation |
|---|---|---|
| A: flow diagnosis | Observe capacities -> locate minimum | Assumes the observed output is reliable |
| B: measurement audit | Compare independent count -> estimate discrepancy | Does not identify capacity interventions |
| C: constrained planning | Check feasibility -> combine compatible actions -> reobserve | Requires a supported diagnosis |

A candidate target path selects measurement comparison from B, capacity localization from A, and constrained intervention plus reobservation from C. It does not inherit the assumption that the monitor is reliable. It does not assume that every discrepancy is caused by a monitor fault.

A possible reference sequence is independent counting, capacity observation, feasible intervention, and independent reobservation. Increasing the second capacity to 10 gives T=10 and y=9. Increasing only the second capacity again to 11 leaves T=10. Increasing the third capacity to 11 then gives T=11 and y=10. The throughput gap is resolved in this model, while the measurement residual remains open.

The path-level intelligence includes the order of observations, the conditional decision to inspect joint bottlenecks, and the distinction between actual and reported gaps. These are candidate method assets, not merely a list of successful actions.

## 9. Controlled delta: order and branch intelligence

A second synthetic fixture tests diagnostic ordering. Four equally weighted hidden cases are defined by a binary monitor fault M and binary capacity fault C. An independent measurement probe reveals M at cost 2; a capacity probe reveals C at cost 3. A capacity intervention costs 4 and is useful only when C is present. Both probes are exact in this simplified fixture.

If the goal is to identify both faults, either probe order costs 5. There is no intrinsic advantage to one ordering. If the goal is instead to determine whether a capacity intervention is necessary, the capacity probe alone costs 3 and suffices. If the goal is to identify whether either fault exists, a policy that stops after the first positive probe has expected cost 2 + 0.5*3 = 3.5 for measurement-first and 3 + 0.5*2 = 4 for capacity-first.

These arithmetic examples show why path intelligence must be qualified relative to a task objective and distribution. A path that is optimal for one objective need not be optimal for another. The equal weights are illustrative assumptions, not measured frequencies. Probe costs are local features for MTE, not a substitute for its selection rules.

## 10. Cumulative distortion and active support

When a numerical path consists of transformations with justified Lipschitz bounds L_i and local approximation errors epsilon_i, an error bound may propagate as:

```
d_i <= L_i * d_(i-1) + epsilon_i
```

For d_0=0.02, L_i=1.2 and epsilon_i=0.01, the first three propagated bounds are 0.034, 0.0508 and 0.07096. If the permitted bound is 0.06, the third extension cannot receive recursive-support permission on the basis of this bound alone. This does not prove the actual error exceeds 0.06.

Active support can include independent measurement, historical retrieval, a controlled delta experiment, a new perspective, or expert relay. A new observation may establish a tighter bound at a particular interface, but it does not automatically erase earlier errors or certify unrelated portions of the path.

For semantic mappings without justified numerical error models, maintain explicit residuals, counterexamples and compatibility checks rather than inventing a scalar distortion formula.

## 11. Growing Intelligence Cantilevers and path joins

A GIC segment can be a node fragment, a relation or a path fragment. A qualified segment can support the next extension only within its granted recursive-support scope. Multiple cantilevers may converge through a candidate join contract.

The join contract must identify the interface mapping, common assumptions, incompatible claims, shared evidence roots and joint success criteria. Two paths that separately succeed may fail when combined. A useful negative result is therefore a qualified learning asset when its failure conditions are preserved.

A path that reaches a dead end can branch, request active support, shrink its inheritance granularity, or stop under MTE governance. The goal is effective frontier expansion, not maximum path length.

## 12. MTE, provenance and anti-jamming

Low-cost exclusion should remove exact duplicates, known scoped contradictions, hard interface mismatches and confirmed infeasible dependencies before expensive path qualification. Unknown conditions are residuals, not automatic contradictions.

MTE governs selection among extension, composition, probing, deferral and termination alternatives. The NCII operator registry and local scores supply inputs to this decision; they do not redefine MTE.

Each derived path records its original evidence roots and derivation dependencies. If paths P1 and P2 both descend from evidence E1, their combination does not create two independent observations. Distinct roots can also be correlated. Provenance must therefore record dependence as well as identity.

Bound the number of candidate paths, branch depth, recursion depth, qualification calls and pending residuals. Retain useful deferred candidates without allowing them to jam the active learning queue.

## 13. Proposed versioned record

```yaml
schema_version: '0.1.0'
path_id: PATH-DIAG-001
version: 1
perspective_id: P-DIAGNOSTIC-METHOD
source_assets: [A-FLOW, B-MEASURE, C-PLAN]
selected_fragments: [independent_count, capacity_check, feasible_plan, reobserve]
excluded_assumptions: [monitor_always_reliable]
control_policy:
  entry: demand_and_reported_output_available
  branches:
    - when: measurement_discrepancy_detected
      propose: separate_measurement_residual
    - when: single_intervention_has_no_effect
      propose: inspect_joint_constraints
  stop: objective_met_or_budget_exhausted
  max_iterations: 5
qualification:
  status: unqualified
  evidence_refs: []
  unresolved_residuals: [probe_reliability, intervention_feasibility]
permissions_granted: []
lifecycle: Proposed
reversible_representation: true
```

The identifiers are illustrative. Actual evidence references must be resolved against the evidence registry. Reversibility refers to the representation and its versioned deltas, not to guaranteed reversal of external interventions.

## 14. Bounded recursive inheritance algorithm

```text
GrowPath(gap, sources, context, budget):
    frontier = initialize_from_qualified_support(gap)
    while budget.available() and not frontier.stopped():
        candidates = propose_node_link_subpath_extensions(frontier, sources)
        candidates = dependency_closure_or_residual(candidates)
        candidates = scoped_exclusion_and_dedup(candidates)
        choice = MTE.select(candidates, support_requests, stop_option, budget)
        if choice is stop or defer: break
        if choice is support_request:
            acquire_authorized_support(choice, budget)
            continue
        result = qualify_local_and_path_contract(choice, context, budget)
        record_provenance_and_residuals(result)
        if result.supported_for_requested_use():
            delta = propose_versioned_update(result)
            commit_if_admission_authorized(delta)
            frontier = refresh_qualified_frontier(delta)
        else:
            revise_branch_or_archive(result)
    return frontier, residuals, qualified_assets
```

Every call must consume or explicitly account for resources; repeated no-progress states trigger a stopping or replanning decision. Qualification is not admission, and admission is not execution authorization. The pseudocode is an architectural skeleton, not an implemented runtime.

## 15. From paths to methods and methods of learning

A qualified path may be encapsulated as a method node with an explicit entry and exit contract. Its internal path remains available for localization and revision. Repeatedly successful paths may suggest a more general method, but generalization requires held-out tests and boundary probes.

At the next level, a path for discovering and qualifying methods may itself become a candidate method-learning asset. For example, the policy 'when an inherited path fails, inspect its interface before replacing the whole method' can be evaluated against alternative learning strategies.

This connects NCII with DGML-IFL and RP-004: a calling path can be both a vehicle for intelligence and an object of learning. It also connects with TCI and FIU, while preserving distinctions between observed trajectories, executable control policies and qualified methods. No equivalence between these frameworks is assumed.

## 16. Proposed MVP and falsifiable hypotheses

Use 30–60 initial assets, 12 source paths and at least 24 development and 24 held-out tasks. Include changed interfaces, missing observations, reordered dependencies, correlated evidence, joint bottlenecks and infeasible targets. Freeze assets and policies before held-out evaluation. Use common safety gates and comparable resource budgets.

| Group | Configuration |
|---|---|
| E0 | Whole-path reuse |
| E1 | Node-only partial inheritance |
| E2 | Node and link inheritance |
| E3 | Node, link and path inheritance with MTE and path qualification |
| E4 | E3 plus recursive encapsulation and active support |
| E5 | E4 plus governed LLM candidate generation and structural feedback |

Measure valid task coverage, invalid composition admission, dependency violations, probe cost, cumulative distortion where measurable, qualified path reuse and maintenance cost. Record candidate generation separately from durable qualified growth. Report uncertainty across task families and repeated runs.

H1: Link-aware inheritance improves valid coverage over node-only inheritance on relational tasks at matched budgets.

H2: Path-level qualification reduces invalid composition admission relative to local qualification alone.

H3: Partial path inheritance improves coverage over whole-path reuse on changed-interface tasks without unacceptable error increases.

H4: Active support improves qualified extension depth or reduces distortion under fixed resource limits.

H5: Recursive encapsulation and method-learning policies improve held-out reuse efficiency after accounting for qualification and maintenance costs.

Any null or adverse result should be retained. Ablations should isolate path qualification, active support, encapsulation and LLM contributions rather than attributing all differences to NCII. The proposed comparisons have not been executed.

## 17. Open residuals and collective learning relay

Open questions include how to discover useful path boundaries, how to preserve nonlocal dependencies during extraction, how to learn branch predicates, how to compare paths with different side effects, and how to localize revision impact across nested methods. A further question is whether path intelligence can be discovered from observed behavior without mistaking correlation for causal control.

Readers can contribute a simple example from teaching, cooking, repair, programming or everyday planning. Record the source path, the target task, the inherited nodes and links, the changed order or branch policy, the excluded assumptions, the observed outcome, and a counterexample. Identify what would justify reuse and what would require further support. A failed transfer with a clear boundary can be as valuable as a successful one.

Relevant repository entry points: [NCII-009](../papers/NCII-009-Multi-Perspective-SOS-and-Relational-Inheritance.md), [NCII-013](../papers/NCII-013-Growing-Cantilevers-and-Active-Support-Acquisition.md), [SPEC-003](../specs/SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md), [SPEC-011](../specs/SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md), [EX-010](../examples/EX-010-Multi-Source-Cantilever-and-Active-Support-Lab.md), and [EX-012](../examples/EX-012-Autonomous-Method-Growth-through-Partial-Inheritance-Lab.md).

## 18. Conclusion

Node intelligence supplies reusable local capabilities. Link intelligence supplies relations and transformations. Path intelligence supplies coordination, ordering, conditional decisions and recovery. Their recursive representation opens a candidate route from partial intelligence inheritance to growing method intelligence and method-learning intelligence.

The engineering challenge is not merely to make paths travel. It is to preserve dependencies, qualify compositions, govern resource expenditure, acquire new support when needed, and retain only appropriately scoped intelligence for future reuse.

> Inherit not only what the nodes know, but also how intelligence travels between them; qualify the whole path before allowing it to support the next growth.

This extension proposes a computational research direction. Its synthetic arithmetic is reproducible under stated assumptions, but its broader claims require implementation, comparative experiments and independent validation.
