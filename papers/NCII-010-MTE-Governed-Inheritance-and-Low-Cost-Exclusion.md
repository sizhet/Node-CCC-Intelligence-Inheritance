# NCII-010 — MTE-Governed Inheritance and Low-Cost Exclusion

**Research series:** Node CCC Intelligence Inheritance (NCII)  
**Version:** v0.1.0  
**Status:** Research proposal and candidate engineering model; not experimentally validated

## Abstract

When people borrow an idea from experience, they do not usually examine every possible analogy with equal care. Some alternatives can be dismissed immediately; others deserve a small experiment; a few warrant sustained investigation. This selective use of intelligence is as important as the ability to generate alternatives. Weak-evidence Node CCC intelligence inheritance expands the space of possible solutions, but an uncontrolled expansion can overwhelm the very learning system it is intended to improve. This paper proposes a governance architecture in which inexpensive, justified exclusion precedes MTE-governed candidate selection, resource allocation, Two-Ways CCC qualification and explicit learning admission. It separates retrieval relevance, directed inheritability, decision priority and evidence status; introduces scoped exclusion certificates and deferred candidate records; and develops bounded, reversible processing for recursive intelligence inheritance and Growing Intelligence Cantilevers (GIC). The proposed architecture is intended to preserve valuable weak signals while reducing avoidable qualification costs, structural pollution and learning jam. These benefits are testable hypotheses rather than established performance results.

**Keywords:** CCC, MTE, low-cost exclusion, weak evidence, directed inheritability, Two-Ways CCC, learning admission, anti-jamming, method learning, Gaps cantilever.

![MTE-governed inheritance and low-cost exclusion](../figures/Fig-011-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.png)

*Figure 11. Proposed governance pipeline. Candidate discovery is open-ended in principle but bounded in execution; exclusion, MTE selection, qualification and integration are distinct operations. Deferred and invalidated candidates retain scoped provenance.*

## 1. The intelligence of not pursuing an option

Imagine repairing a bicycle with a collection of tools and experience from repairing other machines. A familiar adjustment procedure may be useful. A tool that physically cannot fit the fastener can be put aside without a lengthy experiment. A technique that worked on another bicycle may deserve a trial, provided its operating conditions are compatible. A promising but expensive modification can wait until simpler explanations have been examined.

The ability to make these distinctions is itself intelligence. It is not merely a reduction in the number of calculations. It determines which calculations are worth performing and which learning opportunities are worth preserving.

The same problem appears in scientific research. An analogy can suggest a new method, but not every analogy deserves a research project. A failed experiment can exclude a family of proposals under certain conditions, but it should not automatically exclude that family in every future context. A surprising weak correspondence may be the beginning of an important discovery.

NCII therefore requires two complementary capacities: generating possible inheritances from incomplete intelligence and governing their subsequent exploration. The first opens the search space; the second makes that opening computationally sustainable.

## 2. The central governance principle

The governing proposal is straightforward:

> Exclude what can be reliably excluded at low cost. Select the remaining alternatives according to MTE. Admit intelligence into reusable learning structures only after appropriate qualification.

This principle does not replace MTE with a new NCII-specific ranking formula. MTE remains the governing framework for selecting alternatives and allocating resources. NCII supplies candidate assets, transformations, evidence, residuals and cost information to that framework.

Nor does exclusion mean that a candidate must be proven globally impossible before it can be set aside. Operational exclusion can be scoped to a particular task, constraint set, asset version or budget. The distinction between a contradiction and a decision not to spend resources is essential: the former may justify rejection; the latter normally justifies deferral.

The architecture aims to be permissive at discovery, selective at exploration and disciplined at integration. These are different operational states, not inconsistent attitudes toward uncertainty.

## 3. Four questions that must not be conflated

For source node $a$, target node $b$, Perspective $P$, asset selection $K$ and context $C$, NCII distinguishes the following questions.

| Question | Computational object | Interpretation |
|---|---|---|
| Is the source worth retrieving? | Similarity or retrieval relevance $S_P(a,b)$ | Discovery signal |
| Could this asset be inherited? | Directed inheritability proposal $I_P(a\to b\mid K,C)$ | Conditional candidate assessment |
| Is this proposal worth pursuing now? | MTE decision under current resources and objectives | Selection and allocation |
| What has actually been established? | Qualification record and evidence status | Scope of legitimate reuse |

A highly similar source can be unusable because of an incompatible constraint. A weakly similar source can provide a valuable structural analogy. A well-supported candidate may be deferred because its marginal value is small. An uncertain candidate may be selected because a cheap experiment could resolve a significant residual.

None of these decisions should silently overwrite the others. In particular, a high candidate score is not a proof, and selection is not learning admission. The separation also makes later debugging possible: a missed opportunity can originate in retrieval, exclusion, MTE selection or qualification rather than in a single undifferentiated confidence score.

## 4. A candidate inheritance record

An inheritance proposal is represented as

$$h=(a,b,P,K,T,C,E,R,v),$$

where $T$ is a proposed transformation, $E$ is structured evidence, $R$ is a set of unresolved residuals, and $v$ identifies the relevant versions. $K$ is an explicitly selected asset set rather than the entire source node. The proposal can refer to a node, a typed relation or a Calling Path fragment.

The record should also expose estimated generation, screening, probing and maintenance costs; potential benefit; evidence dependencies; and possible downstream effects. These are estimates with uncertainty, not necessarily calibrated probabilities or commensurable numerical quantities.

A candidate may be useful even if its original source representation cannot be inherited directly. For example, a diagnostic sequence from a mechanical system might require replacing its sensors, units and stopping conditions before it can be used in a software system. Exclusion should address the proposed asset and transformation, not indiscriminately reject the source node.

## 5. Low-cost exclusion primitives

The following are candidate engineering primitives. Each must have a declared applicability scope and a known failure policy.

| Primitive | Example | Appropriate disposition |
|---|---|---|
| Hard constraint contradiction | A required operating limit is violated by the proposed action | Exclude within the verified constraint scope |
| Type or interface incompatibility | A required input cannot be supplied and no allowed adapter exists | Exclude this transformation |
| Known counterexample | The same method failed under equivalent relevant conditions | Exclude if equivalence and failure relevance are established |
| Exact semantic duplicate | Same asset, transformation, conditions and evidence roots | Coalesce records; retain provenance |
| Missing prerequisite | Required observation or dependency is absent | Defer or request support unless impossibility is established |
| No current marginal utility | Candidate does not address the current objective | Defer or archive under current task |
| Policy or permission conflict | Proposed action is outside authorized execution scope | Block execution; preserve appropriate audit record |

Approximate similarity is not sufficient to establish duplication. Likewise, a missing prerequisite is not proof that a prerequisite cannot be acquired. A cheap rule must not become a cheap source of false negatives.

The order of checks can be adapted to the domain. Deterministic schema checks may precede expensive semantic examination; a safety-critical constraint may be evaluated first even if its check is not the cheapest. Where the evidence needed for reliable exclusion is costly, the decision belongs to MTE rather than to an unbounded screening routine.

## 6. Three-valued screening and scoped certificates

A useful screening interface returns `PASS`, `EXCLUDE` or `UNKNOWN`. `PASS` means only that the check found no applicable exclusion. `UNKNOWN` is not a failure and must not be converted into a contradiction. A candidate with unknown prerequisites may be routed to a bounded probe, deferred, or retained as a research residual.

An exclusion certificate is a proposed extension to the Intelligence Inheritance Edge (IIE) audit record:

```yaml
candidate_id: H-017
screening:
  result: EXCLUDE
  rule_id: HARD-CONSTRAINT-004
  rule_version: '0.1'
  scope:
    target_context: C-02
    perspective: P-operation
    source_asset_version: '3'
    target_version: '5'
    transformation_id: T-direct
  reason: required_input_outside_verified_interface
  evidence_roots: [E-interface-12]
  reopen_if:
    - target_interface_changes
    - alternative_adapter_is_proposed
    - evidence_root_is_invalidated
```

This is an illustrative schema, not a finalized API. The certificate supports audit, selective reopening and reuse of negative intelligence. It must not be interpreted as a universal statement that the source asset is useless. A transformed candidate with a different interface can be a new proposal rather than a violation of the exclusion.

## 7. The economics of a cheap check

A check is low-cost relative to the work it avoids, not simply because its execution time is small. Let $c_j$ be the cost of a check, $p_j$ the estimated fraction of candidates it correctly excludes, $d_j$ the average downstream cost avoided for those candidates, and $l_j$ the expected loss from incorrect exclusion per screened candidate. A local diagnostic is

$$B_j=p_jd_j-c_j-l_j.$$

All terms must use a common cost or utility unit for this diagnostic to be meaningful. Estimates should be obtained from historical measurements or bounded assumptions. The formula is not MTE, and it does not override hard constraints or mandatory safety checks. It merely helps assess whether an optional screening operation is worth invoking.

For example, in a synthetic batch of 100 candidates, a check costing one unit per candidate correctly excludes 30 candidates that would each consume ten units of downstream work. Gross avoided work is 300 units and screening costs 100 units. The net saving before false-exclusion loss is 200 units. If the check also discards a rare high-value candidate, that saving may be outweighed by lost opportunity. The example is arithmetic, not experimental evidence.

A screening pipeline should measure its own cost, false-exclusion rate and downstream savings. Checks that do not pay for themselves can be revised, moved later or removed, subject to mandatory constraints.

## 8. MTE as the governing selection interface

After screening, candidates compete for finite resources. NCII provides MTE with a decision packet containing task relevance, expected usefulness, residual reduction, uncertainty, probing cost, opportunity cost, dependencies and risk. The governing MTE implementation determines how these factors are compared and how alternatives are selected.

This paper deliberately does not prescribe a universal MTE objective or redefine its established rules. A simple local priority score may be used in an MVP as an explicitly labeled baseline, but must not be presented as the full MTE mechanism.

| Evidence and potential value | Possible MTE disposition |
|---|---|
| Strong evidence, high value | Prioritize qualification or integration review |
| Weak evidence, high potential value | Consider a bounded informative probe |
| Strong evidence, low marginal value | Defer when resources have better uses |
| Weak evidence, low apparent value | Archive or sample selectively |
| Verified hard contradiction | Exclude before ordinary selection |

The table is illustrative, not a deterministic decision policy. A weak-evidence candidate may be especially valuable near a research frontier. An expensive candidate may be worth pursuing if its resolution unlocks many subsequent methods. A cheap candidate may be a poor choice if it merely repeats existing intelligence.

MTE should govern both the initial selection and the decision to continue, stop, branch or acquire support after new evidence arrives.

## 9. Qualification and learning admission

Two-Ways CCC provides complementary examinations of an inheritance proposal. Forward examination asks what the proposed asset predicts, enables or constrains in the target. Reverse examination asks whether target observations support the proposed correspondence, whether competing explanations remain, and whether counterexamples reveal a missing condition. These are not generally logical inverses.

Qualification may use executable tests, controlled Delta experiments, independent observations, formal reasoning where applicable, or domain review. The qualification record states what was tested, under which conditions, what failed and what remains unknown. A successful local test does not establish unrestricted generalization.

Learning admission is a separate decision. A qualified asset may be integrated as a conditional method, retained as a negative example, linked as a local exception or deferred because maintenance costs exceed its current value. Integration must preserve the original evidence roots and applicable scope. A candidate that has not passed qualification can remain searchable in a proposal layer but must not be returned as established knowledge.

## 10. Distributed exclusion: Node, Link and Caller

The CICWE research direction suggests a division of intelligence across nodes, links and calling subjects. NCII can investigate a corresponding division of governance work.

A Node CCC may expose local type, version, constraint and prerequisite checks. An IIE or typed link may check the proposed mapping, evidence dependencies and transformation compatibility. The Caller maintains the task objective, resource budget, competing alternatives and MTE decision context. Qualification services may be specialized by domain or Perspective.

Local exclusion can reduce unnecessary calls and data movement, but it must remain scoped. A node should not reject a candidate merely because it is unfamiliar with a global objective. A caller should not bypass a verified local safety constraint because a candidate appears attractive. Conflicts between local and global assessments require explicit resolution or deferral.

This distribution is a candidate architecture, not a claim that every node must execute code. An MVP can implement the same interfaces centrally before testing distributed deployment.

## 11. A bounded processing algorithm

```text
INPUT: target, gap, perspectives, budget, MTE_policy
queue = bounded_discover(target, gap, perspectives, budget)
while queue is not empty and budget permits:
    batch = bounded_screen(queue, budget)
    record scoped exclusions and coalesce exact duplicates
    retain unknown prerequisites as residuals
    decision = MTE_policy.select(batch, budget, task_context)
    if decision is STOP or no feasible action remains:
        defer remaining candidates with reasons
        break
    reserve budget for the selected action
    if decision requests support:
        acquire bounded evidence and update candidate
    else:
        result = qualify_two_ways(decision.candidate, budget)
        record result, scope, costs and evidence roots
        if result supports admission and admission_policy permits:
            commit reversible structural delta
        elif result contradicts the proposal:
            record negative intelligence with scope
        else:
            defer or propose a bounded revision
    reconcile actual cost and update residuals
    enqueue new candidates only within remaining quotas
OUTPUT: qualified assets, negative records, deferred proposals,
        residuals, resource ledger, reversible deltas
```

Every operation, including discovery and screening, consumes budget. A scheduler must enforce finite queue capacity, per-iteration work limits, recursion depth or another explicit stopping rule. Candidate generation cannot be allowed to evade the budget by repeatedly calling a new Perspective. The algorithm leaves MTE and domain qualification as explicit interfaces rather than pretending that generic pseudocode solves those problems.

## 12. Anti-jamming and provenance

Four failure modes motivate the governance design: candidate jam (too many proposals), qualification jam (too many expensive tests), structural pollution (unqualified intelligence entering reusable structures), and recursive jam (repeated inheritance creating redundant or falsely reinforced evidence).

Suppose A supplies a method to B, B transforms it for C, and C suggests it back to A. Three inheritance records do not constitute three independent observations. If all derive from one original experiment, the provenance graph must preserve that shared root. New transformations may produce genuinely new intelligence, but new evidence requires new evidential support.

A practical implementation can track root identifiers, dependency edges, versioned transformations, queue quotas and deduplication keys. Cycles in an inheritance network need not be prohibited outright: a return path may contain a useful revision. Cycles in evidential justification must not be treated as independent support. The detailed proliferation and anti-jamming model is developed in NCII-011.

## 13. Growing Intelligence Cantilevers

Near a Gap, complete solutions and strict membership relationships may be unavailable. Weak-evidence inheritance provides candidate fragments from which a Growing Intelligence Cantilever can be extended. Let $K_t$ denote the current qualified intelligence structure, $G_t$ the identified gaps, and $\partial K_t$ the active frontier. A candidate processing skeleton is

$$C_t=\operatorname{NCII}(\partial K_t,G_t,P_t),$$
$$C'_t=\operatorname{Exclude}_{scoped}(C_t),$$
$$A_t=\operatorname{Select}_{MTE}(C'_t,B_t),$$
$$\Delta K_t^+=\operatorname{Qualify}(A_t),$$
$$K_{t+1}=\operatorname{Update}(K_t,\Delta K_t^+).$$

Here $B_t$ is the remaining resource budget. Qualification and update include admission checks; update may branch, revise or invalidate existing structures rather than merely append new assets. An empty qualified delta is a legitimate outcome.

A qualified segment may support a subsequent segment only within its established scope. Path-level distortion, inherited assumptions and dependency on a single weak source must be examined. MTE can select active support acquisition, an alternative cantilever, a route around the gap, or termination. The objective is not maximum extension length but useful, supported progress. NCII-012 through NCII-014 develop this engineering direction further.

## 14. Illustrative decision case

Consider a software service with intermittent latency. Historical assets include a mechanical diagnostic method that isolates subsystems, a software retry procedure, a measurement method requiring unavailable instrumentation, and an exact duplicate of an existing tracing procedure.

The mechanical method is weakly similar at the object level but offers a transferable diagnostic sequence. The retry procedure conflicts with a verified requirement not to repeat non-idempotent operations in this context. The instrumentation method lacks a prerequisite but may become useful if a new observation is acquired. The duplicate tracing record adds no new evidence.

A scoped screen blocks the proposed retry, coalesces the duplicate, and records the missing instrumentation as unknown. MTE can then compare a low-cost tracing probe, a transformed subsystem-isolation method, and the cost of acquiring instrumentation. A controlled test may establish that the isolation method identifies a bottleneck under specified load conditions. It does not prove that every latency incident has that cause.

This fictional case illustrates why exclusion, deferral and qualification should be separate. It also shows how a cross-domain fragment can survive a screen that would have discarded it on similarity alone.

## 15. MVP validation design

Use a reproducible corpus of approximately 80–150 versioned CCC assets, including deliberately incompatible candidates, exact and near duplicates, missing prerequisites, misleading similarities and valuable cross-domain analogies. The size is a planning choice, adjustable after pilot testing. Construct tasks with known constraints and independent qualification criteria. Hold out source families and target tasks to reduce leakage.

Compare local experimental configurations (not repository-wide MVP identifiers):

| Configuration | Mechanism |
|---|---|
| B0 | Similarity retrieval with fixed qualification budget |
| B1 | Directed asset-level inheritance ranking |
| B2 | B1 plus scoped low-cost exclusion |
| B3 | B2 plus MTE-governed selection and resource allocation |
| B4 | B3 plus provenance, deferred reopening and recursive support |

For a screening ablation, freeze the candidate pool and qualification protocol. For end-to-end comparisons, equalize total compute or cost budgets, including screening overhead. Report the MTE implementation and any simplified baseline explicitly. Use independent reviewers or executable tests to assess applicability and record disagreements. Randomly audit a sample of excluded and deferred proposals to estimate missed opportunities; do not assume unexamined candidates are invalid.

Measure qualified yield per unit cost, valid-candidate recall, false exclusion, duplicate work, time to first qualified result, queue growth, unresolved residuals, downstream reuse and maintenance cost. Report absolute counts and uncertainty intervals where feasible. Evaluate rare high-value candidates separately so that average throughput does not conceal their loss.

## 16. Testable hypotheses

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| H010-1 | Scoped screening reduces total qualification cost at comparable valid recall | Screening overhead or missed valid candidates offsets savings |
| H010-2 | MTE selection improves useful qualified yield under equal budgets | A simpler fixed ranking matches or exceeds yield across held-out tasks |
| H010-3 | Deferral and selective reopening preserve valuable weak signals | Reopening rarely produces useful assets or maintenance cost dominates |
| H010-4 | Provenance-aware coalescing reduces repeated work without suppressing independent evidence | Distinct support is lost or repeated work remains unchanged |
| H010-5 | Bounded governance improves supported cantilever progress | Recursive exploration stalls more often or produces no improvement in qualified gap resolution |

Predefine acceptable recall loss, resource budgets and outcome measures before comparing configurations. These local hypotheses should be reconciled with the repository-wide hypothesis registry rather than treated as independently validated claims.

## 17. Research boundaries and related directions

The proposal is related to constraint propagation, branch-and-bound, heuristic search, value-of-information analysis, defeasible reasoning and resource-bounded decision making. These are established research areas; NCII does not claim to originate their underlying principles. Its proposed contribution is to investigate their integration with directed, partial CCC intelligence inheritance, MTE governance, reversible structural growth and recursive frontier exploration.

Important unresolved questions include how to learn reliable exclusion rules without reinforcing selection bias; how to compare heterogeneous costs and benefits; how to preserve long-tail intelligence under storage limits; and how to allocate resources among competing Perspectives. An LLM can suggest exclusion rules and counterexamples, but its unsupported judgment should not become a hard exclusion certificate. Independent evidence and domain constraints remain necessary.

No systematic literature review, calibrated MTE implementation or empirical performance comparison has been completed for this paper. The examples, schemas and equations are design proposals intended to make the research testable.

## 18. Collective Learning invitation and conclusion

Readers can contribute a familiar case in which an apparently promising analogy was cheaply ruled out, or in which a weak and initially overlooked analogy became useful. Record the source, target, proposed asset, applicable conditions, reason for exclusion or deferral, and what later evidence changed the decision. Failed exclusion rules are particularly valuable: they reveal where a learning system may be losing intelligence before it has an opportunity to examine it.

Weak-evidence inheritance opens a large space of possible intelligence. Low-cost exclusion removes demonstrably unsuitable alternatives; MTE directs limited resources; qualification establishes legitimate scope; and reversible integration preserves the ability to learn from later correction. Together these mechanisms offer a candidate path from open discovery to controlled intelligence growth.

> A learning system should be generous in discovering possibilities, economical in pursuing them, and disciplined in deciding what it has actually learned.

## Repository navigation

- [NCII-005 — Weak Evidence and Intelligence Inheritability](NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md)
- [NCII-006 — Partial, Full and Conditional Intelligence Inheritance](NCII-006-Partial-Full-and-Conditional-Intelligence-Inheritance.md)
- [NCII-011 — Controlled Intelligence Proliferation and Anti-Jamming](NCII-011-Controlled-Intelligence-Proliferation-and-Anti-Jamming.md)
- [NCII-012 — Weak Evidence Inheritance and Gaps Cantilever Engineering](NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md)
- [SPEC-008 — MTE Selection and Low-Cost Exclusion](../specs/SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md)
- [SPEC-009 — Anti-Jamming, Provenance and Proliferation Control](../specs/SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md)
- [EX-008 — MTE Exclusion and Learning Jam Stress Lab](../examples/EX-008-MTE-Exclusion-and-Learning-Jam-Stress-Lab.md)

*Forward links refer to planned v0.1.0 repository assets.*
