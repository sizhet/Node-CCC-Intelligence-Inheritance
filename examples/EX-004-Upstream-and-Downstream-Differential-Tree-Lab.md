# EX-004 — Upstream and Downstream Differential Tree Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

A differential tree can organize what is already known and also provide directions for discovering what might be inherited. This lab explores upward localization of common intelligence, downward discovery of applications, sibling borrowing, cross-branch transfer, cross-level inheritance, and relational-pattern inheritance. A small synthetic equipment-inspection domain makes the distinction between organizational membership, candidate inheritance and qualified operational intelligence explicit. The lab includes a reproducible arithmetic fixture, negative cases, a bounded search procedure, comparison groups and a reader contribution template. It is a proposed experiment, not a report of completed system validation.

![Multi-directional differential tree inheritance](../figures/Fig-007-Multi-Directional-Differential-Tree-Inheritance.png)

*Figure 7. Proposed directions of intelligence discovery and inheritance. Traversal direction need not coincide with inheritance direction.*

## 1. Everyday motivation

A person who has learned to inspect a bicycle before riding may later encounter an unfamiliar cart. They may remember checking that wheels rotate freely, checking for loose components, and stopping when an abnormal condition appears. They need not copy the bicycle procedure in its entirety. The useful fragment may belong to a more general inspection method, while the specific brake mechanism belongs to a narrower branch.

The person may ask two different questions: where did this useful method come from, and where else might it be useful? The first encourages upstream exploration; the second encourages downstream exploration. A sibling branch may offer a missing operation. A distant branch may provide a useful relation even when its objects look very different.

NCII treats these activities as candidate computational operations. A tree helps localize intelligence, but it does not by itself establish that a proposed operation is safe, valid or executable.

## 2. Objectives and boundaries

The lab tests whether multi-directional organization improves discovery of useful method fragments under a fixed resource budget. It also tests whether explicit applicability constraints prevent misleading inheritance from nearby nodes.

The fixture uses simulated inspection tasks only. It is not an equipment maintenance manual. No physical equipment should be operated on the basis of this example. A successful synthetic check grants at most scoped reuse within the fixture. Real-world execution and recursive support require separate authorization and qualification.

Read NCII-007 and SPEC-005 for the conceptual and operational foundations, SPEC-003 for Intelligence Inheritance Edges (IIEs), SPEC-007 for qualification, and SPEC-008 and SPEC-009 for selection and anti-jamming.

## 3. Synthetic differential tree

Use the following versioned organization, in the perspective P-METHOD: inspection method applicability. The tree is an illustrative fixture, not a canonical Subject-SOS role tree.

```text
N0  Pre-use inspection
├── N1  Rolling-device inspection
│   ├── N3  Bicycle inspection
│   ├── N4  Manual cart inspection
│   └── N5  Powered cart inspection (candidate membership)
└── N2  Digital-service readiness inspection
    ├── N6  Batch-job readiness
    └── N7  Data-import readiness
```

N0 carries a common method fragment: identify required conditions, check their current status, and report unresolved conditions before declaring readiness. N1 adds rolling-device-specific checks. N2 adds digital readiness checks. N5 is intentionally incomplete: its membership is a candidate, and powered-device-specific requirements are unknown.

A second perspective, P-OBJECT, organizes physical and digital objects by their object characteristics. Its membership relations are separate from P-METHOD. A shared method does not establish shared object taxonomy. The two perspectives can complement one another without being merged.

## 4. Intelligence asset inventory

| Asset | Owner | Payload | Applicability or limitation |
|---|---|---|---|
| A01 | N0 | Enumerate required conditions | Requires a task-specific condition registry |
| A02 | N0 | Record pass, fail or unknown | Unknown is not pass |
| A03 | N0 | Stop readiness declaration on blocking residual | Does not authorize physical action |
| A04 | N1 | Check rolling-element freedom | Requires a relevant rolling element and approved test |
| A05 | N3 | Check bicycle brake condition | Bicycle-specific mechanism |
| A06 | N4 | Check load-retention condition | Applicable only where load retention is required |
| A07 | N2 | Check dependency availability | Digital dependencies must be identified |
| A08 | N6 | Check required input presence | Presence is not correctness |
| A09 | N7 | Validate input schema | Requires a versioned schema |
| A10 | N0 | Negative case: completed checklist with unknown condition | Refutes treating completion as readiness |

Each asset has an immutable version, source reference, perspective, dependencies, applicability scope and evidence status. For this lab, the evidence is synthetic fixture evidence. Do not represent it as field observation.

## 5. Six discovery operations

| Operation | Traversal example | Candidate intelligence flow |
|---|---|---|
| DT-01 Upstream | N3 → N1 → N0 | N0 → N3, common readiness fragment |
| DT-02 Downstream | N0 → N1 → N4 | N0 → N4, specialized readiness method |
| DT-03 Sibling | N3 → N1 → N4 | N4 → N3, load-retention fragment if applicable |
| DT-04 Cross-Branch | N4 → N0 → N2 → N7 | N7 → N4, abstract completeness-check pattern |
| DT-05 Cross-Level | N0 → N6 | N6 → N0, candidate refinement of common method |
| DT-06 Structural-Pattern | compare N3 and N7 relations | map required-condition/check/result relation |

The arrows in the traversal column describe search paths. The arrows in the flow column describe proposed inheritance. They must be recorded independently. Upstream search does not necessarily imply upward inheritance; a parent discovered upstream may supply intelligence downward. Conversely, a child's successful local method may propose an upward generalization, but cannot silently change the parent.

## 6. Upstream experiment: discover the reusable fragment

Start at N3 with the task of explaining why a checklist is used. Traverse N1 and N0 within a depth limit of two. Retrieve A01–A03 and A10. Compare the source procedure with the target requirement and select the common condition-checking fragment rather than bicycle-specific A05.

The proposed inherited method is: enumerate relevant required conditions; record each outcome; declare readiness only when all blocking conditions pass. This is a candidate abstraction, not a universal rule about every inspection task. Its qualification depends on the condition registry and the target's readiness definition.

Record the original traversal, selected assets, rejected fragments and unresolved dependencies. If the registry is incomplete, the method can be used to formulate questions but cannot establish readiness.

## 7. Downstream experiment: discover applications

Start at N0 and enumerate descendants under P-METHOD. Generate candidate specializations for N3, N4, N6 and N7. For N5, generate an exploratory proposal only: the powered-device requirements are unknown.

Downstream specialization must preserve the common blocking-condition rule while allowing each target to supply its own conditions. A candidate target is not automatically a qualified child, and qualified membership is not automatically permission to execute inherited operations.

The following fixture is sufficient for a hand-checkable first experiment:

| Target | Required conditions | Fixture outcomes | Expected readiness |
|---|---|---|---|
| N3 | wheel, brake | pass, pass | ready |
| N4 | wheel, retention | pass, fail | not ready |
| N5 | wheel, powered-specific registry | pass, unknown | unresolved |
| N6 | dependency, input presence | pass, pass | ready |
| N7 | dependency, schema | pass, unknown | unresolved |

Here the condition names are simulated symbols, not operational instructions. The expected result follows from the fixture's declared three-valued readiness rule: any blocking fail yields not ready; otherwise any unknown yields unresolved; otherwise all required conditions pass yields ready. An empty or incomplete required-condition registry is unresolved, not vacuously ready.

## 8. Sibling and cross-branch borrowing

For N4, borrowing A05 from N3 merely because both are rolling devices is inappropriate unless the cart has a compatible mechanism and an approved check. The initial fixture declares the mechanism absent, so the proposed direct transfer is excluded for that scope.

A more useful cross-branch candidate comes from N7: validate that every required field is present in a versioned schema. Map this to checking that every required inspection condition has a recorded outcome. The transferable relation is completeness against a registry, not digital schema syntax. A09 is transformed into a candidate registry-completeness check. This does not establish the truth of any recorded outcome.

This example demonstrates why structural alignment can be more informative than object similarity. It does not assert that cross-branch candidates are generally better than sibling candidates.

## 9. Controlled Delta fixture

Use four synthetic cases with three required condition slots. Compare a baseline method B that declares readiness whenever every slot has a recorded value, against method C that also distinguishes pass, fail and unknown. Both receive the same input records.

| Case | Recorded outcomes | Reference | B | C |
|---|---|---|---|---|
| D1 | pass, pass, pass | ready | ready | ready |
| D2 | pass, fail, pass | not ready | ready | not ready |
| D3 | pass, unknown, pass | unresolved | ready | unresolved |
| D4 | pass, pass, missing | unresolved | unresolved | unresolved |

B has two false readiness declarations among four cases; C has zero. Exact agreement is 2/4 for B and 4/4 for C. These are deterministic arithmetic results of the declared toy rules, not measured generalization performance. The reference rule is deliberately explicit; this fixture tests implementation semantics, not whether NCII discovers the rule independently.

For a genuine discovery experiment, hide the reference labels from candidate generators and evaluate on held-out cases. Add nonblocking conditions, conflicting observations and incomplete registries to test whether the learned method overgeneralizes.

## 10. Candidate IIE record

The following abbreviated YAML illustrates the semantic contract. Field names must be mapped to the final SPEC-003 implementation schema.

```yaml
edge_id: IIE-EX004-01
version: 1
source_nodes: [{id: N7, version: 1}]
target_node: {id: N4, version: 1}
perspective_refs: [P-METHOD@1]
inheritance_type: [partial, transformed, cross-branch]
traversal_path: [N4, N1, N0, N2, N7]
selected_assets: [A09@1]
transformation:
  operator: role_mapping
  mapping:
    schema_field: required_condition
    field_presence: outcome_record_presence
  excluded: [digital_schema_syntax]
applicability_constraints:
  - versioned_complete_condition_registry
  - distinguish_presence_from_truth
evidence_refs: [FIXTURE-EX004@1]
residuals: [target_registry_completeness_unverified]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
```

The candidate edge is not a membership edge. Its source version, target version and transformation are auditable. If the registry changes, the affected edge must be reviewed rather than silently reused.

## 11. Two-Ways CCC qualification

Forward checks ask what outcomes the inherited method predicts under the target conditions. Backward checks ask which missing condition, mapping error or alternative explanation could account for an observed failure. They are complementary checks, not necessarily mathematical inverses.

For D3, forward application predicts unresolved. Backward analysis identifies the unknown condition as a blocking residual; it does not infer that the physical condition is actually failed. For D4, backward analysis localizes the missing record. A new observation may resolve the residual, but its acquisition must be authorized and its provenance retained.

Both checks may rely on the same fixture. Their agreement does not create two independent evidence roots. Use Supported, Refuted, Inconclusive or Conflicted as scoped outcomes; maintain separate lifecycle and permission records.

## 12. MTE-governed bounded exploration

```text
Explore(seed, target, perspective, budget):
    snapshot = load_versioned_tree(perspective)
    queue = initialize(seed)
    while queue not empty and budget permits:
        state = pop(queue)
        if visited_same_context_and_version(state): continue
        charge_traversal_cost(state)
        proposals = generate_bounded_DT_operations(state, target)
        proposals = canonicalize_and_resolve_provenance(proposals)
        eligible = low_cost_exclusion(proposals, target)
        selected = MTE.select(eligible, remaining_budget, policy_ref)
        for candidate in selected:
            reserve_budget_and_check_authorization(candidate)
            result = qualify_with_two_ways_CCC(candidate)
            record_result_and_actual_cost(result)
            if approved_for_integration(result):
                commit_reversible_delta(result)
            else:
                retain_scoped_residual_or_refutation(result)
        enqueue_bounded_neighbors(queue, state, snapshot)
    return qualified_assets, residuals, accounting
```

All loops, candidate batches and probe costs must be bounded. MTE is an adapter to the existing SI selection policy, not a new scoring formula. A missing policy or insufficient budget produces deferral. Repeated discovery of the same candidate is deduplicated without losing genuinely new evidence or constraints. Candidate parent synthesis requires a separate organizational qualification step.

## 13. From tree discovery to Gaps cantilever growth

Consider the unresolved N5 target. Its initial anchor is A01–A03 within the synthetic readiness scope. The frontier is the missing powered-specific condition registry. A candidate extension is the registry-completeness method borrowed from N7. This may help identify what must be supplied, but cannot invent the missing requirements.

The next active-support request is to obtain a trusted target-specific registry from an authorized source. If that support is unavailable, retain the Gap and defer. If a new registry is supplied, qualify the mapping, update the frontier and explicitly assess recursive-support permission. This demonstrates a cantilever segment that advances the expression of a Gap without falsely claiming to resolve it.

A successful local specialization may later propose a refinement of N0. The refinement is a new candidate version; the old parent remains available until a reversible organizational update is approved.

## 14. Comparison protocol

| Group | Discovery configuration |
|---|---|
| E0 | Strict inheritance from qualified immediate parent only |
| E1 | Similarity retrieval without tree traversal |
| E2 | Upstream and downstream traversal with partial inheritance |
| E3 | E2 plus sibling, cross-branch, cross-level and relational operations |
| E4 | E3 plus low-cost exclusion, MTE and anti-jamming |

Use identical source assets, target tasks, final qualification rules and resource ceilings. Report both the number of candidates discovered and the number admitted. If a baseline cannot produce a candidate, record abstention rather than a fabricated failure. Keep held-out labels inaccessible to candidate generation. Record random seeds where applicable and report actual costs, including maintenance and failed probes.

Suggested extension: 30–60 versioned assets, two perspectives, 18 held-out target tasks, and several intentionally misleading sibling relationships. These are proposed starting sizes, not statistically justified sample sizes. An optional LLM-assisted arm should use a fixed model configuration and separately account for token costs.

## 15. Metrics and falsifiable hypotheses

Measure qualified target coverage, false admission rate, abstention rate, candidate duplication, discovery and qualification cost, unique qualified assets per called source asset, and later scoped reuse. Report results by traversal operation and perspective. Count distinct evidence roots separately from derived artifacts.

- H04-1: Upstream localization improves discovery of reusable fragments relative to immediate-parent-only retrieval at equal budget.
- H04-2: Downstream exploration increases qualified application coverage without an unacceptable increase in false admission.
- H04-3: Cross-branch structural mapping finds some qualified candidates missed by object-similarity retrieval.
- H04-4: Explicit scope checks reduce erroneous sibling inheritance.
- H04-5: MTE and anti-jamming improve qualified yield per resource unit compared with unrestricted multi-directional generation.

Pre-register the acceptable error margin and cost accounting before running the experiment. Negative or inconclusive results are valid outcomes. All comparative results remain TBD.

## 16. MVP acceptance checks

| ID | Required behavior |
|---|---|
| T01 | Load versioned perspective-specific tree |
| T02 | Discover upstream assets within depth bound |
| T03 | Generate downstream specializations |
| T04 | Distinguish traversal and inheritance directions |
| T05 | Keep membership and IIE separate |
| T06 | Exclude incompatible sibling operation |
| T07 | Retain valid cross-branch mapping candidate |
| T08 | Preserve unknown and missing outcomes |
| T09 | Reproduce D1–D4 arithmetic fixture |
| T10 | Do not declare readiness with incomplete registry |
| T11 | Deduplicate candidates without losing new evidence |
| T12 | Prevent circular evidence inflation |
| T13 | Enforce budget and MTE policy dependency |
| T14 | Requalify after source or context version change |
| T15 | Require explicit recursive-support permission |
| T16 | Preserve rollback and unresolved residual records |

These checks are proposed acceptance criteria. No software implementation or automated test suite has been executed for this document.

## 17. Collective Learning Relay

Readers can contribute an everyday example of looking upward for a common principle, downward for a new use, or sideways for a useful fragment. A failed analogy is especially valuable when it identifies a missing condition.

```yaml
relay_id: participant-assigned
source_experience: ''
target_problem: ''
perspective: ''
upstream_common_intelligence: ''
downstream_application: ''
sibling_or_cross_branch_fragment: ''
excluded_fragment: ''
required_conditions: []
observed_outcome: ''
evidence_status: anecdotal-or-measured
counterexample: ''
open_residual: ''
```

Avoid confidential or identifying information. Clearly distinguish observations from proposed explanations. Contributors need not know the SI formalism; the research relay can translate their cases into candidate assets and qualification tasks.

## 18. Conclusion and next step

A differential tree can serve as a map of both established organization and possible intelligence movement. Upstream exploration can reveal common support; downstream exploration can reveal new uses; lateral and cross-level exploration can reveal fragments that were not available along a single inheritance path. The value of these directions depends on qualification, not on their existence in a tree.

The proposed lab connects NCII with growing differential trees, MTE-governed learning and Growing Intelligence Cantilevers. It leaves open whether the additional discovery operations produce durable benefits under realistic resource constraints.

> Search upward for support, downward for opportunity, and sideways for complementary intelligence; qualify every proposed inheritance in its target context.

Next: [EX-005 — Subject Behavior and Two-Ways Investigation Lab](EX-005-Subject-Behavior-and-Two-Ways-Investigation-Lab.md).
