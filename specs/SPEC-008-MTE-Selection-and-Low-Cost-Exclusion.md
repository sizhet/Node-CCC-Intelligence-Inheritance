# SPEC-008 — MTE Selection and Low-Cost Exclusion

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Candidate Engineering Specification | December 2026

## Abstract

Weak-evidence inheritance expands the space of intelligence that a Node CCC may borrow, transform, and reuse. This expansion is valuable only if the learning system can distinguish promising candidates from infeasible, redundant, or currently uneconomic alternatives. This specification proposes a bounded selection architecture: inexpensive exclusion precedes MTE-governed selection, controlled qualification, and explicit learning admission. It defines scoped exclusion certificates, selection requests, resource budgets, deferred-candidate handling, and auditable interfaces. It does not redefine MTE or claim that a local numerical ranking implements MTE. All contracts and acceptance tests are proposed, not experimentally validated.

![MTE-governed inheritance and low-cost exclusion](../figures/Fig-011-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.png)

*Figure 11. Proposed separation of candidate generation, exclusion, MTE selection, qualification, and admission.*

## 1. Scope and normative language

This specification governs candidates produced by SPEC-002 through SPEC-006 and submitted for qualification under SPEC-007. It applies to individual IIEs, composite inheritance plans, candidate organizational updates, and Growing Intelligence Cantilever (GIC) extensions.

MUST, SHOULD, and MAY describe requirements of this proposed NCII interface, not established requirements of every SI implementation. The authoritative MTE implementation and policy remain external dependencies. An adapter MUST expose their identity and version; it MUST NOT silently substitute a weighted score for an unavailable MTE policy.

## 2. Separation of computational responsibilities

| Stage | Responsibility | Output |
|---|---|---|
| Discovery | Find weak or strong inheritance opportunities | Candidate IIEs |
| Low-cost exclusion | Remove demonstrably unsuitable alternatives within a scope | Certificates and survivors |
| MTE selection | Choose worthwhile alternatives and allocate resources | Selection decisions and budgets |
| Qualification | Test claims, constraints, and counterexamples | Scoped qualification records |
| Admission | Decide whether and how to integrate qualified assets | Versioned update and permissions |

A surviving candidate is not a selected candidate. A selected candidate is not a qualified candidate. A qualified candidate is not automatically admitted or authorized to execute. Each boundary MUST remain independently inspectable.

## 3. Candidate request and decision scope

Let a selection request be represented by

`r = (e^v, G, P, C, U, B, H, pi)`

where `e^v` is a versioned candidate, `G` is the task or Gap, `P` is the Perspective, `C` is the constraint snapshot, `U` is intended use, `B` is the available resource budget, `H` is the relevant history, and `pi` identifies the selection policy.

The same candidate may be useful in one task and unsuitable in another. A decision MUST therefore bind the versions of the candidate, context, constraints, and policy. Exclusion from a particular request MUST NOT imply universal invalidity of the source intelligence.

Composite plans MUST identify mandatory components and optional components. Exclusion of a mandatory component blocks that plan version, but MAY trigger a smaller-granularity alternative under SPEC-004.

## 4. Low-cost exclusion registry

| ID | Check | Required condition for exclusion |
|---|---|---|
| LC-01 | Hard constraint conflict | A binding constraint is demonstrably violated |
| LC-02 | Type, role, or interface mismatch | A mandatory mapping is impossible under the permitted transformations |
| LC-03 | Scoped historical refutation | A valid counterexample applies to the unchanged claim and context |
| LC-04 | Dependency infeasibility | A mandatory dependency cannot be supplied under the permitted plan |
| LC-05 | Duplicate suppression | An equivalent candidate exists with no material new residual, evidence, or intended use |
| LC-06 | Task-scope exclusion | The candidate is demonstrably outside the current task's permitted scope |
| LC-07 | Permission conflict | A required action is prohibited under the applicable authorization policy |

These are proposed initial check families. Unknown compatibility, uncertain relevance, or low similarity alone MUST NOT be treated as a hard exclusion. Budget exhaustion normally produces deferral, not refutation. Duplicate suppression MUST retain provenance and link the suppressed candidate to its representative; it MUST NOT discard genuinely new evidence.

A failed whole-method inheritance SHOULD be examined for a potentially useful fragment before concluding that no relevant intelligence can be inherited. Such examination remains budgeted.

## 5. Three-valued exclusion semantics

Each check returns `Pass`, `Fail`, or `Unknown`. Pass means only that this check found no blocking condition. Fail requires an auditable reason and scope. Unknown creates a residual or a request for a later probe.

For mandatory checks, a justified Fail blocks the current plan. Unknown on a safety-critical or otherwise mandatory execution constraint blocks execution permission, but does not necessarily block safe offline exploration. Noncritical unknowns may be carried into MTE selection as explicit uncertainty.

The exclusion engine MUST distinguish logical incompatibility, policy prohibition, and duplicate suppression. They have different consequences for future reuse and reactivation.

## 6. Exclusion certificate contract

```yaml
schema_version: '0.1.0'
certificate_id: XC-001
candidate_ref: {id: IIE-042, version: 3}
request_id: SR-017
check_id: LC-03
result: Fail
reason_code: ApplicableCounterexample
scope:
  perspective_ref: P-ALIGN-v1
  context_ref: CTX-12-v2
  constraint_ref: CON-8-v1
  intended_use: ScopedReuse
  claim_ref: CLAIM-42-v3
evidence_refs: [EV-109]
policy_ref: EXCLUSION-POLICY-v1
cost: {unit: compute_ms, value: 4}
reactivation_conditions:
  - Material change in claim, transformation, or applicability context
  - Counterexample invalidation supported by new evidence
representative_candidate_ref: null
```

Values are illustrative. Certificates MUST be immutable audit records. A changed scope creates a new assessment rather than overwriting the old reason. A certificate MAY be superseded or invalidated with explicit provenance. The original evidence and negative intelligence remain discoverable.

## 7. Cost-aware check ordering

Cheap deterministic checks SHOULD precede expensive model calls and experiments. For check `j`, an optional scheduling heuristic is

`priority_j = estimated_avoidable_cost_j / max(check_cost_j, epsilon)`.

Avoidable cost may incorporate the estimated probability of a justified exclusion and downstream work saved. Estimates MUST be calibrated against observed workloads if used operationally. Mandatory authorization and hard-constraint checks take precedence over this heuristic. The heuristic is neither a truth score nor an MTE decision rule.

The engine SHOULD record actual cost, exclusion yield, false-exclusion findings, and the cost of missed opportunities. A cheap but unreliable filter can be more harmful than an expensive accurate one. Unknown results MUST NOT be coerced into Fail merely to improve throughput.

## 8. MTE adapter contract

The MTE adapter receives surviving alternatives and their decision context. It SHOULD expose the following inputs without presupposing a canonical MTE formula:

- Task value, Gap relevance, intended use, and urgency.
- Inheritability assessment, uncertainty, counterexamples, and unresolved residuals.
- Estimated generation, qualification, integration, maintenance, and rollback costs.
- Potential reuse, novelty, and alternative opportunity costs.
- Available budget, risk constraints, and current policy version.

The adapter returns a decision, rationale or policy trace, allocated budget, and review conditions. It MAY select a portfolio of complementary probes rather than a single highest-ranked candidate. A high SPEC-002 score is an input, not a sufficient reason for selection. A weak-evidence candidate with high potential value and a cheap discriminating probe may be selected ahead of a stronger but irrelevant candidate.

If no compatible MTE implementation is available, the system MUST report `PolicyUnavailable` and defer governed admission. A separately labeled experimental baseline may run in a sandbox; it MUST NOT be represented as canonical MTE.

## 9. Selection record and resource accounting

```yaml
schema_version: '0.1.0'
selection_id: SEL-017
request_id: SR-017
candidate_ref: {id: IIE-043, version: 1}
policy_ref: MTE-ADAPTER-EXAMPLE-v1
policy_mode: illustrative_fixture
assessment_ref: IA-043-v1
exclusion_certificate_refs: [XC-002, XC-003]
decision: Selected
reason: Low-cost discriminating probe for a relevant unresolved Gap
budget:
  compute_ms: 500
  model_calls: 2
  probe_count: 1
  max_recursion_depth: 2
  external_spend: 0
residual_refs: [RES-43]
review_trigger: ProbeCompletedOrBudgetExhausted
qualification_ref: null
permissions_granted: []
```

This example is a fixture, not a claim about a deployed MTE implementation. Budgets MUST use explicit units and distinguish reserved, consumed, and released resources. A composite plan MUST account for shared costs without double counting. Concurrent workers MUST reserve budget atomically. A timeout or exhausted budget produces a traceable incomplete result.

## 10. Selection outcomes and deferred candidates

Proposed adapter outcomes are `Selected`, `Deferred`, `NotSelected`, and `PolicyUnavailable`. These are decision outcomes, not additional IIE lifecycle states. `NotSelected` may map to Deferred or Archived under the applicable lifecycle policy; it is not equivalent to Excluded.

Deferred records SHOULD include a reason, review trigger, expiration or retention policy, and dependencies. Triggers may include a new observation, a changed constraint, a new Perspective, a reduced probe cost, or newly available resources. Repeated review without material change SHOULD be suppressed. A candidate may be archived without erasing its historical contribution.

## 11. Distributed exclusion and caller governance

Node CCCs MAY perform local asset and dependency checks. Links MAY check mapping compatibility, transformation scope, and duplicate identity. Calling Paths MAY check accumulated constraints, recursion depth, and path-level dependencies. The caller coordinates task-level MTE selection and global budget accounting.

Local agents MUST expose the scope and evidence of their exclusions. They MUST NOT silently grant learning admission or external execution authority. A locally acceptable edge can still form an unacceptable path; a globally rejected plan may contain reusable local intelligence.

## 12. Bounded selection algorithm

```text
SelectInheritance(request, candidate_stream, budget):
    require versioned context and policy reference
    survivors = []
    for candidate in bounded(candidate_stream, budget):
        normalize identity and preserve provenance
        run mandatory authorization and constraint checks
        run affordable additional exclusion checks
        if justified blocking failure:
            persist scoped certificate; record exclusion
        else:
            attach unknown checks as residuals
            survivors.append(candidate)
    if MTE adapter unavailable:
        defer survivors with PolicyUnavailable
        return audit records
    decisions = MTE.select(survivors, request, remaining_budget)
    for decision in decisions:
        persist decision and rationale
        if selected and atomic_reservation_succeeds:
            submit bounded probe to SPEC-007
        else:
            defer or archive according to policy
    for completed probe:
        persist qualification and actual costs
        request separate admission decision if supported
        release unused reservation
    return decisions, qualification_refs, residuals, cost_ledger
```

The algorithm MUST cap candidate count, probe count, recursion, and wall time. It SHOULD support streaming batches so that the candidate generator cannot overwhelm the qualification queue. Retrying the same request MUST be idempotent with respect to committed decisions and reservations.

## 13. Anti-jamming and evidence conservation

Four risks motivate this architecture: Candidate Jam, Qualification Jam, Structural Pollution, and Recursive Jam. Queue backpressure, bounded fan-out, duplicate suppression, and explicit admission gates address different parts of the problem. SPEC-009 extends these controls.

Evidence inherited through several edges MUST retain original root identifiers and dependency groups. Repeated paths to the same observation do not create independent evidence. A cycle in the intelligence graph is permitted where meaningful; a circular justification cannot qualify itself. Candidate generation counts MUST remain distinct from qualified and durably reused intelligence counts.

## 14. Gaps cantilever and active support integration

A GIC frontier may generate many weak-evidence extensions. Low-cost exclusion removes infeasible segments, while MTE chooses whether to extend, branch, acquire support, defer, or abandon the current direction. A segment may become recursive support only after the required path-level qualification and permission checks.

When a full extension is blocked, a bounded Granularity Relay MAY propose a smaller fragment. When evidence is insufficient, active support acquisition MAY seek a new observation or controlled Delta experiment. Both are new budgeted alternatives, not automatic retries. Not every Gap warrants continued investment.

## 15. Synthetic worked example

A conveyor-alignment task has four candidate inheritance plans. All numbers and outcomes below are fictional fixtures.

| Candidate | Initial evidence | Low-cost result | Proposed next action |
|---|---|---|---|
| A: copy cabinet fastening method | High similarity | Mandatory load constraint conflict | Exclude current plan; retain negative intelligence |
| B: borrow reference-axis check | Weak similarity | No known blocking conflict | Submit cheap alignment probe to MTE |
| C: repeat B under another label | Same evidence | Duplicate, no new residual | Link to B; suppress redundant probe |
| D: borrow precision calibration routine | Strong evidence | No known blocking conflict | Defer if cost exceeds current allocation |

B is not qualified merely because it survives. A controlled probe must establish whether the reference-axis check is useful within the conveyor context. A may still supply a smaller constraint-checking fragment. D may become worthwhile when a higher-precision task arises. The example illustrates decision separation, not an experimentally established ranking or canonical MTE outcome.

## 16. Service interfaces and SQL-friendly storage

| Interface | Responsibility |
|---|---|
| `evaluate_exclusion(request, candidate)` | Return scoped check results |
| `find_duplicate(candidate, scope)` | Return representative and equivalence basis |
| `submit_to_mte(request, survivors)` | Invoke versioned MTE adapter |
| `reserve_budget(selection, allocation)` | Atomically reserve resources |
| `dispatch_probe(selection)` | Submit authorized bounded qualification |
| `record_actual_cost(selection, usage)` | Reconcile resource ledger |
| `defer_candidate(candidate, reason, trigger)` | Persist deferred work |
| `reassess_on_change(candidate, event)` | Create new scoped assessment |
| `request_admission(qualification)` | Request independent integration decision |
| `audit_selection(request_id)` | Return complete decision and evidence trace |

Suggested relational tables: `selection_request`, `exclusion_certificate`, `certificate_evidence`, `candidate_equivalence`, `selection_decision`, `budget_reservation`, `resource_usage`, `deferred_candidate`, `policy_version`, and `admission_request`. Use versioned foreign keys, immutable decision events, and unique idempotency keys. Index deferred review triggers and active queue state. Internal updates MAY use CDE deltas; rollback of a record does not undo external actions or consumed resources.

## 17. MVP acceptance tests and evaluation

Start with 30–60 synthetic assets and 60–120 candidate plans across two Perspectives. Include deliberately misleading high-similarity pairs, useful low-similarity pairs, duplicates, changed contexts, and correlated evidence. Compare an unfiltered bounded baseline, a low-cost exclusion baseline, and an MTE-adapter variant with equal resource ceilings. A fixture adapter must be labeled as such until a compatible implementation is available.

| Test | Expected behavior |
|---|---|
| AT-01 | Hard conflict produces scoped certificate |
| AT-02 | Low similarity alone does not exclude |
| AT-03 | Unknown remains explicit |
| AT-04 | Changed context triggers reassessment |
| AT-05 | Duplicate preserves evidence provenance |
| AT-06 | New evidence prevents blind suppression |
| AT-07 | Missing mandatory dependency blocks plan |
| AT-08 | Permission conflict blocks prohibited action |
| AT-09 | Budget exhaustion defers rather than refutes |
| AT-10 | High score does not bypass MTE |
| AT-11 | Missing adapter blocks governed admission |
| AT-12 | Concurrent reservations respect budget |
| AT-13 | Repeated request does not double reserve |
| AT-14 | Queue and recursion limits terminate work |
| AT-15 | Selection grants no execution permission |
| AT-16 | Shared evidence is not counted independently |
| AT-17 | Qualified segment requires recursive-support permission |
| AT-18 | Negative intelligence survives exclusion and archival |

Measure false exclusions against a labeled oracle or adjudicated sample, candidate and probe counts, qualification cost, valid discoveries per resource unit, queue latency, missed valuable candidates, and durable reuse. Report uncertainty and workload composition. A proposed efficiency metric is qualified task value divided by total generation, qualification, and maintenance cost; it is an evaluation measure, not a replacement for MTE. None of these tests has yet been executed.

## 18. Open residuals and related specifications

Open issues include canonical MTE adapter compatibility, calibration of exclusion ordering, context equivalence, distributed budget coordination, and the long-term cost of retaining deferred candidates. A further research question is whether exclusion and selection methods themselves can grow through independently qualified method learning without weakening the admission gates.

Related documents: [NCII-010](../papers/NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md), [SPEC-002](SPEC-002-Weak-Evidence-and-Inheritability-Scoring.md), [SPEC-003](SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md), [SPEC-007](SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md), [SPEC-009](SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md), and [EX-008](../examples/EX-008-MTE-Exclusion-and-Learning-Jam-Stress-Lab.md). References to later assets are planned repository links.

> Open the space of intelligence discovery, but govern the expenditure of learning resources and the admission of new intelligence.
