# EX-002 — Learning by Imitation and One-to-Many Generalization Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

People often learn by watching a successful action, borrowing a small part of it, and adapting it to another situation. A learner who has seen one example may subsequently discover several applications of the underlying method. This lab translates that familiar phenomenon into a controlled NCII experiment. It distinguishes copying a visible action from inheriting a structural relation, an operation fragment, or a reusable method. One-to-many generalization is treated as candidate intelligence proliferation rather than deductive proof. The lab combines partial inheritance masks, role mappings, differential-tree exploration, MTE-governed selection, Two-Ways CCC qualification, and explicit learning admission. All fixtures are synthetic; no empirical performance is claimed.

![From strict reasoning to weak-evidence inheritance](../figures/Fig-003-From-Strict-Reasoning-to-Weak-Evidence-Inheritance.png)

*Figure 3. Proposed transition from strict reasoning to weak-evidence inheritance. The figure is a conceptual reference, not experimental evidence.*

## 1. Everyday motivation

A child watches someone arrange books so that the desired book can be found quickly. Later the child organizes pencils, photographs, and game pieces. The child need not reproduce the original shelf or its exact labels. What travels may be a relation between categories and locations, a retrieval operation, or a method for checking whether an arrangement works.

The Chinese expressions *zhao hulu hua piao* (drawing a ladle by following a gourd), *zhao mao hua hu* (drawing a tiger by following a cat), and *ju yi fan san* (inferring further applications from one example) suggest different degrees of transformation. They are useful motivations, not a validated taxonomy of human cognition.

The engineering question is whether a system can discover the transferable fragment, preserve its dependencies, generate several useful target proposals, and learn from both successful and unsuccessful applications.

## 2. Research questions and boundaries

- Does partial imitation cover more target tasks than copying a complete source procedure?
- Does explicit role mapping reduce false transfers relative to surface similarity alone?
- Can several independently qualified applications justify a candidate common method CCC?
- Can MTE-governed exploration improve useful proliferation under a fixed budget?

A single source demonstration does not establish a universal rule. A generated target proposal is not an observation. Repeated paraphrases of the same demonstration are not independent evidence. The lab investigates computational behavior, not the internal cognitive mechanism of humans or LLMs.

## 3. Four operational levels of imitation

| Level | Inherited content | Example | Qualification requirement |
|---|---|---|---|
| I0 Surface copying | Visible arrangement or action | Copy shelf labels exactly | Target interface compatibility |
| I1 Structural imitation | Role or relation | Map category to storage location | Relation and constraint checks |
| I2 Method inheritance | Parameterized operation sequence | Measure demand, arrange, test, revise | Target-specific controlled probe |
| I3 One-to-many generalization | Candidate reusable method across contexts | Apply to tools, files and queues | Each application plus common-method boundary |

These are proposed operational descriptions, not a mandatory developmental sequence. A target can inherit an I2 fragment without reproducing I0. Generalization may require specialization, substitution or rejection of part of the source method.

## 4. Synthetic source demonstration

Use a small library retrieval task. Four categories have observed request counts of 8, 4, 2 and 1 during a fixed observation window. Four accessible positions have retrieval costs of 1, 2, 3 and 4 units. Assume one category per position, fixed costs, no precedence constraint, and no relocation cost for the initial comparison.

The initial assignment places the most requested category at the highest-cost position. The demonstrated method measures request frequency and assigns higher-frequency categories to lower-cost positions. It then checks retrieval correctness and cost.

The demonstration is deliberately simple. It makes the difference between copying a layout and inheriting a method visible without requiring a complex domain simulator.

## 5. Source intelligence inventory

| Asset ID | Kind | Payload | Required dependency |
|---|---|---|---|
| A01 | HistoricalCase | Source demonstration | Source fixture version |
| A02 | Feature | Request frequency per category | Defined observation window |
| A03 | Relation | Category-to-position assignment | Compatible positions |
| A04 | Constraint | One category per position | Capacity model |
| A05 | MethodFragment | Sort demand descending and cost ascending | A02, A03, A04; separable objective |
| A06 | Operation | Verify retrieval correctness | Target identity mapping |
| A07 | NegativeIntelligence | Old demand may become stale | Changed observation window |
| A08 | CallingPath | Observe → assign → test → revise | A02–A07 as applicable |

A05 is not a universal optimization method. It applies to the stated separable assignment problem. For unequal capacities, interaction costs or precedence constraints, it may be useful only as a proposal generator.

## 6. Target task fixtures

| Target | Context | Demand vector | Position costs | Additional condition |
|---|---|---|---|---|
| T1 | Workshop bins | 9, 5, 3, 1 | 1, 2, 3, 4 | All items compatible |
| T2 | Digital shortcuts | 7, 6, 2, 1 | 1, 2, 3, 4 | All shortcuts editable |
| T3 | Classroom materials | 6, 4, 3, 2 | 1, 2, 3, 4 | Item 1 must occupy position 4 |
| T4 | Task queue | 8, 4, 2, 1 | Not fixed | Precedence and waiting costs |
| T5 | Changed workshop demand | 1, 3, 5, 9 | 1, 2, 3, 4 | T1 layout already installed |
| T6 | Unrelated decorative display | Unknown | Unknown | Aesthetic objective, not retrieval cost |

For T1–T3 the baseline is reverse assignment: item i occupies position 5-i. T5 starts from the qualified T1 assignment. T4 and T6 deliberately lack the assumptions needed for the numerical assignment method. Do not silently impute missing costs or demand.

## 7. Partial inheritance and role mapping

For T1, map book category to tool category, shelf position to bin position, request count to tool-use count, and retrieval cost to access cost. Include A02–A06 and the relevant portions of A08. Exclude literal shelf labels and dimensions. Include A07 as a requalification trigger.

For T3, retain the demand measurement and evaluation operations, but mark A05 Conditional: the fixed-position constraint requires a constrained assignment. For T4, retain the observe-and-test fragments only; the sorting rule is not authorized as a scheduling method. For T6, defer the retrieval method because the objective is not aligned.

An inheritance mask MUST record Include, Exclude, Conditional or Undecided for each considered fragment. Required dependencies must be resolved before granting scoped reuse. Transformation plans must identify role substitutions and assumptions rather than merely rewriting source words.

## 8. Hand-computable controlled delta

Define retrieval cost for a feasible assignment pi by

`J(pi) = sum_i f_i * c_(pi(i))`.

For nonnegative demand and independent fixed position costs, pairing larger demand with smaller cost minimizes this objective: swapping two inverted pairs changes cost by the product of their demand and cost differences. This mathematical result applies only under the fixture assumptions.

| Fixture | Baseline cost | Candidate cost | Interpretation |
|---|---:|---:|---|
| Source | 49 | 26 | Improvement 23 units |
| T1 | 58 | 32 | Improvement 26 units |
| T2 | 51 | 29 | Improvement 22 units |
| T3 | 44 | 40 | Feasible constrained candidate |
| T5 | 58 | 32 | Improvement 26 units before relocation cost |

For T3, item 1 remains at position 4; assign items 2, 3 and 4 to positions 1, 2 and 3 respectively. Unconstrained sorting would cost 31 but violate the fixed-position constraint, so it is excluded regardless of its lower cost.

For T5, the previous T1 layout costs 58 under changed demand. Reassignment costs 32 per equivalent observation window. If one-time relocation cost is 30, the first-window net benefit is -4, while two identical windows would yield 22. Future demand stability is an assumption, not an observed fact. MTE should receive the cost horizon and uncertainty rather than automatically select relocation.

These numbers are deterministic fixture calculations, not measured experimental results. Retrieval correctness and other applicable constraints remain separate qualification criteria.

## 9. Candidate IIE record

```yaml
schema_version: '0.1.0'
edge_id: IIE-EX002-T1
version: 1
source_node: {id: library-retrieval, version: 1}
target_node: {id: workshop-bins, version: 1}
perspective: retrieval-efficiency
inheritance_type: [partial, transformed, conditional]
inherited_intelligence: [A02, A03, A04, A05, A06, A07, A08]
transformation:
  role_map: {category: tool-category, position: bin-position}
  excluded: [literal-shelf-labels, shelf-dimensions]
applicability_constraints:
  - fixed-separable-access-cost
  - one-category-per-compatible-position
  - current-demand-observation
provenance:
  source_evidence_roots: [E-source-fixture-v1]
  target_probe_refs: []
unresolved_residuals: [target-correctness-not-yet-tested]
confidence: null
status: Candidate
permissions_granted: []
reversible: true
```

This illustrative record must be adapted to the canonical SPEC-003 schema during implementation. The source fixture root is shared by all proposals derived from it. Target probes may introduce distinct observations, but their independence must be assessed.

## 10. One-to-many candidate generation

Starting from A05 or A08, retrieve possible target contexts using similarity, role relations, differential-tree membership, sibling borrowing, or cross-branch search. A high similarity score is not sufficient; a low score does not rule out a valid role mapping.

For each target, construct a distinct IIE with its own mask, transformation, context and intended use. Deduplicate equivalent proposals while retaining their provenance. A common source can produce multiple useful target assets without creating multiple independent source observations.

After several qualified applications, propose a parent method CCC: demand-aware assignment under separable costs and compatibility constraints. Store the child differentials, such as fixed positions or relocation cost. This is a candidate organizational structure, not a proof that all retrieval tasks belong to it. Preserve non-tree relations for partially compatible cases.

## 11. MTE selection and low-cost exclusion

Check hard constraints, interface compatibility, already-refuted proposals and duplicate signatures before expensive probes. Unknown demand is not a refutation. Defer proposals that lack resources or a relevant objective; record a residual and reopening condition.

Pass surviving candidates to the existing MTE policy with estimated benefit, novelty, uncertainty, probe cost, maintenance cost and available budget. These are inputs, not a replacement definition of MTE. Reserve a bounded exploration allocation for weak-evidence but potentially valuable mappings if the configured policy permits it.

Do not grant learning admission merely because a candidate was selected. A constrained T3 variant must be a separate proposal, not an undocumented modification of an excluded candidate.

## 12. Two-Ways CCC qualification

Forward checks ask whether the mapped method predicts a feasible assignment and reduced retrieval cost. Backward checks ask whether observed improvements are consistent with the proposed mechanism and whether alternative explanations remain. For example, a shorter retrieval time could result from changed demand rather than the arrangement itself.

Use the same demand window and cost model for paired comparisons. Check all required constraints and correctness criteria. Record Supported, Refuted, Inconclusive or Conflicted with scope. A favorable numerical cost alone does not authorize execution or recursive support.

For physical tasks, use harmless tabletop simulations or obtain appropriate authorization before changing real layouts. For digital tasks, use a sandbox and reversible configuration changes.

## 13. Bounded lab algorithm

```text
run_lab(source, targets, budget, policy):
    assets = localize_source_fragments(source)
    proposals = []
    for target in bounded(targets, budget.discovery_limit):
        for mapping in bounded(discover_mappings(assets, target), budget.mapping_limit):
            p = build_IIE(assets, mapping, target)
            result = low_cost_exclusion(p)
            record(result)
            if result.permits_consideration:
                proposals.append(p)
    proposals = deduplicate_with_provenance(proposals)
    for p in policy.MTE_select(proposals, budget):
        if not reserve_probe_budget(p):
            defer(p, reason='budget')
            continue
        q = qualify_two_ways(p, controlled_probe(p))
        record(q)
        if q.supported and admission_authorized(p, q):
            integrate_reversible_delta(p, q)
        else:
            retain_residual(p, q)
    parent = propose_common_method(qualified_applications())
    if parent:
        submit_for_separate_qualification(parent)
    return audit_report()
```

Every probe consumes actual budget; stop on exhaustion, lack of progress or configured depth limits. Tool failure is recorded as inconclusive, not as refutation. The pseudocode is a proposed integration skeleton, not an executable implementation.

## 14. Experimental groups and protocol

| Group | Configuration |
|---|---|
| E0 | Whole-procedure imitation with compatibility gate |
| E1 | Similarity retrieval and direct adaptation |
| E2 | Explicit partial inheritance and role mapping |
| E3 | E2 plus multi-directional generalization and MTE governance |
| E4 | E3 plus LLM-assisted candidate elicitation and counterexamples |

All groups use the same source inventory, target fixtures, final qualification criteria and comparable total resource budgets. Record generation and qualification costs separately. E0 and E1 must not be allowed unsafe or unqualified execution merely to create a weaker baseline.

First run the six deterministic fixtures. Then expand to a proposed 24 source fragments and 18 target tasks, including held-out domains, changed contexts and adversarial near-matches. Freeze the test fixtures before tuning thresholds. For stochastic components, use a preregistered set of seeds and record model versions, prompts, tool calls and failures. Report paired differences and uncertainty across tasks; avoid population-level claims from a small synthetic dataset.

## 15. Metrics and falsifiable hypotheses

Record task coverage, qualified applications, false admissions, duplicate proposals, probe costs, maintenance costs, and later scoped reuse. Let S be the number of distinct called source asset versions, C the number of deduplicated candidates, Q the number of newly admitted qualified assets, and U the number subsequently reused within a fixed observation window. Report C/S, Q/S and U/S when S is nonzero. Also report target-level success to avoid inflating counts by splitting assets.

| Hypothesis | Proposed test | Evidence against |
|---|---|---|
| H02-1 | E2 covers more tasks than E0 at matched budget | No coverage gain or unacceptable false admissions |
| H02-2 | Role mapping reduces false transfer versus E1 | Equal or higher false admission rate |
| H02-3 | E3 improves qualified yield per resource unit versus E2 | Lower yield or excessive maintenance |
| H02-4 | Candidate common methods improve held-out reuse | No improvement or increased boundary violations |
| H02-5 | E4 improves useful candidate discovery versus E3 | No gain after accounting for model and probe cost |

Set acceptable error margins and minimum meaningful gains before running the expanded experiment. All empirical result cells remain TBD.

## 16. MVP acceptance checks

1. Reproduce the source cost calculation.
2. Reproduce T1 and T2 feasible cost comparisons.
3. Reject the unconstrained T3 assignment.
4. Generate a feasible constrained T3 alternative.
5. Do not treat T4 as a separable assignment.
6. Defer T6 without inventing demand.
7. Detect changed demand in T5.
8. Account for relocation cost and horizon.
9. Preserve included and excluded fragments.
10. Resolve mandatory dependencies before reuse.
11. Keep source evidence roots deduplicated.
12. Separate candidate generation from admission.
13. Enforce probe budget and stop conditions.
14. Retain failed proposals as scoped negative intelligence.
15. Qualify candidate parent methods separately.
16. Reproduce the audit report from versioned inputs.

These are proposed acceptance tests, not completed tests.

## 17. From imitation to growing intelligence cantilevers

A qualified method fragment may become an Anchor for a new Gap. For example, the assignment method cannot solve T4 because precedence and waiting costs are missing from its model. Instead of forcing the original method onto the queue, inherit only the observation and evaluation fragments, localize the missing scheduling intelligence, and request new support from scheduling examples or a controlled simulator.

A newly qualified scheduling fragment may extend the Frontier only after its recursive-support permission is checked. This illustrates how a failed whole-method transfer can become a productive partial-inheritance direction. It connects EX-002 to SPEC-010, SPEC-011 and EX-009 without assuming that the gap has already been resolved.

## 18. Collective learning relay and next steps

Readers can contribute a familiar imitation experience using the following template:

```yaml
source_demonstration: ''
what_was_copied: ''
what_was_changed: ''
inherited_method_fragment: ''
new_applications: []
failed_applications: []
conditions_and_dependencies: []
observations_or_measurements: []
open_residual: ''
evidence_status: anecdotal-or-measured
```

Educators may contribute examples of teaching by demonstration; engineers may contribute method transfers across equipment; artists may contribute transformations that preserve a style without copying a complete work. Remove personal or proprietary information before sharing. Failures are especially useful for identifying inheritance boundaries.

Related repository texts: NCII-002, NCII-003, NCII-006, NCII-008, SPEC-004 through SPEC-009, and EX-001. The next lab, EX-003, explores metaphor and cross-domain structural inheritance.

**Closing principle:** Imitate selectively, generalize provisionally, qualify each application, and let successful and failed applications teach the boundaries of the inherited method.
