# EX-001 — Everyday Borrowing and Small-Change Intelligence Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

When people encounter unfamiliar problems, they often borrow only a small part of a familiar solution: a comparison, a constraint, an ordering rule, a diagnostic question, or a lesson from failure. This lab turns that observation into an inspectable experiment. Participants identify small intelligence assets, propose directed inheritance, select fragments with masks, transform them into a target context, and qualify their use. The lab compares strict transfer, similarity retrieval, and partial inheritance under controlled resource budgets. It is intended both as an accessible introduction and as a reproducible starting point for engineering research. All cases and numerical examples below are synthetic; no empirical result is claimed.

![Everyday intelligence and the small-change hypothesis](../figures/Fig-002-Everyday-Intelligence-and-Small-Change-Hypothesis.png)

*Figure 2. Proposed abstraction of everyday borrowing into small, reusable intelligence assets. The illustration is conceptual rather than empirical.*

## 1. A familiar starting point

Imagine arranging a crowded desk. You remember how a kitchen drawer was organized: frequently used objects were placed near the front. You do not need to copy the drawer, its dimensions, or its contents. You borrow a small rule: reduce access effort for frequently used objects, subject to storage and safety constraints.

Later, you remember that a previous labeling system failed because labels were hidden by the objects themselves. That failure supplies a second asset: labels should remain visible at the point of retrieval. These two fragments can be combined without copying either original system in full.

The small-change metaphor refers to the granularity and circulation of intelligence, not its monetary value or a claim that all intelligence is divisible without loss. A small constraint may be more valuable than a complete but incompatible method.

## 2. Research questions and scope

- Can partial inheritance discover useful candidates missed by whole-method transfer?
- Can directed inheritability distinguish useful borrowing from superficial resemblance?
- Can negative intelligence prevent repeated mistakes?
- Can explicit dependencies, low-cost exclusion and qualification keep the additional candidate workload manageable?
- Can qualified fragments be reused in a later task without silently extending their permissions?

This lab addresses candidate generation and scoped reuse. It does not establish general human cognitive mechanisms, universal analogical reasoning, or autonomous learning performance.

## 3. Materials and reproducible setup

Use paper cards, a spreadsheet, or a small local program. No LLM or specialized hardware is required for the core experiment. An optional LLM arm may be added later with model and prompt versions recorded.

Create a frozen source inventory, target cards, a qualification rubric, and a separate held-out test sheet. Use the same inventory, target order, time budget and permitted operations for each baseline. If humans participate, counterbalance arm order or use separate participants to reduce learning carryover. Obtain consent before collecting identifiable observations; anonymous task records are sufficient.

Suggested pilot: 24 source assets, 12 target tasks, two reviewers, and a fixed 10-minute exploration budget per task per arm. These are design defaults, not optimized settings. A smaller hand-worked pilot may use the eight assets and four tasks below. Do not mix pilot tuning results with held-out evaluation.

## 4. Starter intelligence inventory

| Asset ID | Source experience | Addressable intelligence | Kind | Required condition or limitation |
|---|---|---|---|---|
| A01 | Kitchen drawer | Frequently used items should be easier to reach | MethodFragment | Usage frequency known; safe access |
| A02 | Kitchen drawer | Copy the drawer divider dimensions | Operation | Matching geometry and units |
| A03 | Failed storage labels | Labels must remain visible during retrieval | NegativeIntelligence | Visual labels are the chosen interface |
| A04 | Library shelf | Stable category labels aid retrieval | MethodFragment | Categories meaningful to users |
| A05 | Bicycle checklist | Verify prerequisites before use | MethodFragment | Target-specific prerequisites defined |
| A06 | Failed checklist | A checked box is not proof of successful execution | NegativeIntelligence | Verification evidence required |
| A07 | Recipe preparation | Group prerequisite materials before starting | MethodFragment | Materials may safely be staged |
| A08 | Color-coded folders | Distinguish categories using color | Operation | Accessible alternative if color is insufficient |

Each asset has a stable ID, version, source node, Perspective, provenance, dependencies, and permissions. In this synthetic fixture, source experiences are stipulated descriptions, not observed historical evidence. Source applicability is not target qualification.

## 5. Target tasks and predeclared success criteria

| Target | Task | Success criterion | Hard constraints |
|---|---|---|---|
| T01 | Organize a shared desk | Reduce mean retrieval steps for a fixed request list without increasing errors | Heavy objects remain in safe positions |
| T02 | Organize digital project files | Reduce navigation actions and wrong-folder selections | Preserve access controls and existing files |
| T03 | Prepare a workshop demonstration | All required simulated materials available before start | No unsafe staging or unapproved execution |
| T04 | Improve a simulated handover checklist | Detect all seeded missing prerequisites | A tick alone cannot count as verification |

Freeze task fixtures and thresholds before comparison. For example, T01 can require at least a 15% reduction in retrieval steps and no increase in wrong selections. The threshold is illustrative; revise it only during pilot calibration and record the revision.

## 6. From everyday observation to NCII representation

Use four distinct questions:

1. What is the source experience?
2. What exact fragment of intelligence is proposed for inheritance?
3. What transformation and dependencies make it relevant to the target?
4. What observation would support or refute its intended use?

A Node CCC may contain multiple assets. The mask addresses those assets, not merely coordinates in an embedding. A whole-source match is neither necessary nor sufficient for a useful partial inheritance.

For T01, A01 may be inherited while A02 is excluded because the desk geometry differs. A03 may complement A01 by preserving label visibility. A08 remains conditional until accessibility and category semantics are checked.

## 7. Worked candidate: drawer to desk

Source node: `N-DRAWER@1`. Target node: `N-DESK@1`. Perspective: retrieval effort under safe placement constraints.

Select A01; exclude A02; retain A08 as conditional if it is considered through a separate source. Transform the abstract role of a frequently used drawer item into a frequently requested desk item. Replace physical drawer-front position with an ordered set of safe desk locations ranked by access effort.

The candidate is not the assertion that all desk items should be close. It is a scoped placement rule. Its dependencies include a representative request distribution, a feasible location set, and a safety constraint check. A changed request distribution may require requalification.

```yaml
schema_version: '0.1.0'
edge_id: IIE-EX001-01
version: 1
source_node: {id: N-DRAWER, version: 1}
target_node: {id: N-DESK, version: 1}
perspective: retrieval-effort
asset_refs: [A01@1]
mask:
  include: [A01@1]
  exclude: [A02@1]
transformation:
  operators: [RoleMap, Parameterize]
  role_map: {drawer_item: desk_item, drawer_position: safe_desk_location}
applicability:
  intended_use: simulated-desk-layout
  required: [representative_request_list, safe_location_set]
provenance:
  source_fixture: EX001-synthetic-v1
  evidence_roots: []
qualification_status: unqualified
permissions: [Discover, ProposeInheritance]
lifecycle: Proposed
residuals: [request_distribution_unverified]
```

This abbreviated lab record illustrates SPEC-003 and SPEC-004 concepts; production serialization must be checked against their full contracts. No Execute or Recursive Support permission is implied.

## 8. A hand-computable controlled Delta experiment

Use four simulated objects and four safe locations with access costs 1, 2, 3 and 4 steps. Each object occupies one location. The fixed request counts are 8, 4, 2 and 1. Assume access costs are additive and that all four objects fit all four locations safely in this toy fixture.

| Object | Requests | Baseline location cost | Candidate location cost |
|---|---:|---:|---:|
| Pen | 8 | 4 | 1 |
| Notebook | 4 | 3 | 2 |
| Stapler | 2 | 2 | 3 |
| Spare clip box | 1 | 1 | 4 |

Baseline weighted cost = 8×4 + 4×3 + 2×2 + 1×1 = 49 steps.

Candidate weighted cost = 8×1 + 4×2 + 2×3 + 1×4 = 26 steps.

The calculated reduction is (49 − 26)/49 = 46.94%. Mean steps per request change from 49/15 to 26/15. This is a deterministic calculation on a constructed fixture, not an empirical finding. The candidate meets the illustrative cost threshold, but the error and safety gates still require their own checks. Under these assumptions the sorted assignment minimizes weighted cost by the rearrangement inequality; the example does not establish that this rule solves general layout optimization.

Now change the request counts to 1, 2, 4 and 8 without changing the candidate layout. Its cost becomes 49 steps, while the original layout costs 26. The earlier qualification cannot be silently reused under the changed distribution. Record the counterexample and the condition requiring distribution-sensitive requalification.

## 9. Similarity versus inheritability

A drawer divider and a desk tray may have high visual similarity while the divider dimensions are unusable. A library classification rule may have lower physical similarity to digital folders while providing a useful organizational fragment.

Record similarity and inheritability separately. A candidate may be retrieved through similarity, a role mapping, a differential-tree route, or a human suggestion. Do not invent a cosine score for a case without embeddings. If a score is used, record the metric, representation version and Perspective according to SPEC-002. Scores rank proposals; they do not qualify them.

## 10. Low-cost exclusion and MTE selection

Check obvious incompatibilities before expensive probing. For example, exclude A02 for T01 when the fixture explicitly has incompatible dimensions; suppress exact duplicate proposals; defer a candidate when a required measurement is temporarily unavailable. Preserve the scope and reason for each decision.

Apply the existing MTE policy through the SPEC-008 adapter to select the remaining candidates and allocate resources. Do not substitute similarity ranking or a locally invented utility score for MTE. If the canonical adapter is unavailable, use a documented fixed-budget experimental scheduler and label the arm as a surrogate rather than MTE-compliant.

## 11. Two-Ways CCC qualification

Forward probe: given the proposed placement rule and request distribution, predict retrieval effort and check safe placement. Backward probe: given high retrieval effort or failed retrieval, examine competing explanations such as poor labels, inaccessible locations, changing request frequency, or ambiguous categories.

A backward explanation is not the logical inverse of a forward prediction. Multiple explanations may remain compatible with the same observation. Use controlled changes to distinguish them where possible. Reusing the same request log in both directions does not create two independent evidence roots.

Record Supported, Refuted, Inconclusive, Conflicted or NotApplicable for the specified intended use. Grant scoped reuse only after the relevant qualification and admission checks. Record negative intelligence separately from an unsuccessful positive proposal.

## 12. Experimental arms

| Arm | Available candidate mechanism | Common controls |
|---|---|---|
| E0 | Strict whole-method transfer using declared compatibility rules | Same inventory, tasks, budget and qualification rubric |
| E1 | Similarity-based retrieval followed by whole-asset proposals | Same controls; freeze retrieval metric |
| E2 | Partial masks, role mappings and transformations | Same controls; log added candidate cost |
| E3 | E2 plus low-cost exclusion, MTE adapter and provenance checks | Same controls; label any scheduler surrogate |

All arms undergo the same final independent target qualification. E3 adds early governance rather than receiving a more lenient final rubric. An optional E4 may use LLM-assisted proposals with the same evidence and budget accounting. Local E0–E4 labels are not the repository-wide G0–G6 experiment groups.

## 13. Execution procedure

```text
freeze inventory, targets, rubric, budgets and arm configuration
for each target and experimental arm:
    generate candidates within the declared mechanism and budget
    log source versions, masks, transformations and provenance
    apply the arm's allowed exclusion and selection operations
    run the same scoped qualification rubric on selected candidates
    record all outcomes, costs, duplicates and unresolved residuals
    admit only qualified assets with explicit permissions
    evaluate admitted assets on held-out target variants
compare paired task outcomes and preserve failed cases
```

Stop when the budget expires, the candidate cap is reached, or the declared success condition is satisfied. Record unfinished proposals as deferred, not refuted. Never execute a real-world action solely because a candidate has been generated.

## 14. Measurements and result sheet

Use a row per candidate with fields: run ID, arm, target ID, source version, mask, transform, intended use, exclusion reason, selected flag, qualification outcome, evidence roots, generation cost, qualification cost, permissions, held-out outcome and residuals.

Report:

- Task coverage: tasks with at least one qualified candidate / all tasks.
- Qualified yield: unique qualified candidates / unique evaluated candidates.
- False admission: admitted candidates failing a relevant held-out criterion / admitted candidates tested.
- Candidate burden: unique generated candidates, duplicates and unresolved backlog.
- Resource cost: elapsed time, human review time and tool calls, reported separately unless a conversion is declared.
- Durable reuse: admitted assets successfully reused within their permissions on a later target / admitted assets eligible and tested for reuse.

A zero denominator yields undefined, not zero. Report counts alongside ratios. Distinguish untested candidates from failed candidates. For a small pilot, report paired differences and individual failures rather than claiming statistical significance. Use independent reviewers where feasible, record disagreements, and adjudicate without changing the frozen rubric.

| Arm | Tasks covered | Qualified / evaluated | False admissions / tested | Review time | Durable reuse |
|---|---|---|---|---|---|
| E0 | TBD | TBD | TBD | TBD | TBD |
| E1 | TBD | TBD | TBD | TBD | TBD |
| E2 | TBD | TBD | TBD | TBD | TBD |
| E3 | TBD | TBD | TBD | TBD | TBD |

## 15. Hypotheses and falsification

H-EX001-1: Partial inheritance increases qualified task coverage relative to strict transfer. Refuting observation: no improvement on held-out tasks under comparable budgets.

H-EX001-2: Separating similarity from directed inheritability reduces misleading proposals. Refuting observation: the separation adds cost without improving qualified yield or false-admission rate.

H-EX001-3: Early governance reduces review burden without materially reducing qualified coverage. Define the acceptable coverage loss before evaluation; report any loss rather than hiding it.

H-EX001-4: Explicit negative intelligence and dependencies improve reuse under changed contexts. Refuting observation: comparable or worse held-out failures than the baseline.

These are local operational hypotheses supporting the broader small-change hypothesis, not proof of its prevalence in everyday human intelligence.

## 16. Acceptance checks

1. Source and target versions are recorded.
2. The selected fragment is distinguishable from the full source method.
3. Excluded assets cannot silently reappear through dependency closure.
4. Unknown required conditions produce residuals.
5. Transformation roles and units are explicit.
6. Similarity is not treated as qualification.
7. Forward and backward probes are separately recorded.
8. Shared evidence roots are deduplicated.
9. MTE selection or its explicitly labeled surrogate is auditable.
10. Candidate, qualification and admission states remain distinct.
11. Changed target conditions trigger scoped requalification.
12. Negative intelligence survives rejection of a positive proposal.
13. Budget exhaustion produces deferral rather than false refutation.
14. Held-out results and failed cases are retained.
15. The toy arithmetic is reproducible from the published fixture.
16. No empirical claim is emitted from the synthetic calculation alone.

## 17. Collective Learning Relay invitation

Readers need not be AI specialists. Bring an example from cooking, teaching, repair, art, office work, sport, or daily organization. Describe what was borrowed, what was left behind, and what changed. A failed borrowing is equally welcome.

```yaml
relay_id: participant-assigned
source_experience: ''
target_problem: ''
borrowed_fragment: ''
excluded_fragment: ''
transformation: ''
required_conditions: []
observed_outcome: ''
counterexample_or_failure: ''
evidence_status: anecdotal-or-measured
open_residual: ''
```

Avoid personal identifiers and confidential material. Distinguish remembered experience from measured evidence. A collection of such cases could inform the inheritance-primitives registry and future benchmark design; it should not be treated as a representative population sample without a sampling protocol.

## 18. Connections and next steps

Read [NCII-002](../papers/NCII-002-Everyday-Intelligence-and-the-Small-Change-Hypothesis.md) for the motivating hypothesis, [SPEC-001](../specs/SPEC-001-Node-CCC-Inheritable-Intelligence-Assets.md) for asset representation, [SPEC-004](../specs/SPEC-004-Partial-Inheritance-Masks-and-Transformation-Operators.md) for selection and transformation, and [SPEC-007](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md) and [SPEC-008](../specs/SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md) for qualification and governance. Later labs extend the same procedure to imitation, differential trees, weak networks and growing cantilevers.

Next: [EX-002 — Learning by Imitation and One-to-Many Generalization Lab](EX-002-Learning-by-Imitation-and-One-to-Many-Generalization-Lab.md).

**Evidence status:** proposed lab protocol and synthetic worked calculation; implementation, participant studies and comparative experiments remain open. Repository-relative links follow the planned v0.1.0 structure and require verification at release.

> A small piece of intelligence may travel farther than the complete method from which it came, but its conditions and limits must travel with it.
