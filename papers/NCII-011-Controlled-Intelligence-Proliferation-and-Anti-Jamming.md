# NCII-011 — Controlled Intelligence Proliferation and Anti-Jamming

**Node CCC Intelligence Inheritance (NCII)**  
**Release:** v0.1.0 | **Date:** 2026-12-11  
**Status:** Research proposal and candidate engineering architecture; not experimentally validated.

## Abstract

A small piece of intelligence can become useful in many situations. A teacher's explanation, a mechanic's diagnostic shortcut, a failed experiment, or a constraint discovered in one engineering project may support new solutions elsewhere. Node CCC Intelligence Inheritance (NCII) proposes to make such partial intelligence addressable, transferable, transformable and reusable. Yet the same mechanisms that enable intelligence proliferation can overwhelm a learning system with candidates, redundant structures, unsupported conclusions and recursively amplified errors. This paper develops a controlled proliferation architecture in which weak evidence opens exploration, inexpensive exclusion removes reliably inadmissible options, MTE governs selection and resource allocation, and Two-Ways CCC qualification controls learning admission. It separates candidate proliferation from qualified growth, introduces provenance-aware evidence accounting, and proposes bounded recursive scheduling, dependency-aware invalidation and anti-jamming diagnostics. The architecture also supports Growing Intelligence Cantilevers (GICs), in which qualified fragments become conditional supports for subsequent frontier exploration. An MVP evaluation plan is provided to test whether controlled proliferation improves useful intelligence growth per unit of resource without unacceptable loss of discovery coverage.

![Fig-012 — Controlled Proliferation and Anti-Jamming](../figures/Fig-012-Controlled-Proliferation-and-Anti-Jamming.png)

*Figure 12. Proposed architecture. The illustration is a planned release asset, not evidence of an implemented system.*

## 1. From a useful trick to a growing intelligence system

Imagine a technician who discovers that checking a cheap connector before replacing an expensive component saves time. Another technician borrows the ordering principle, rather than the exact repair procedure, to diagnose a different machine. A software engineer adapts the same principle to test inexpensive interface assumptions before running a costly integration test.

The original intelligence has not simply been copied. It has been selected at a useful granularity, transformed, placed under new conditions and reused. The new applications may themselves provide further intelligence: which checks are reliable, which conditions invalidate the shortcut, and when an expensive test must nevertheless be performed first.

This is the small-change view introduced in NCII-002. Many valuable intelligence assets are neither complete theories nor complete methods. They are fragments that can participate in the construction of other intelligence.

But imagine a system that automatically applies every discovered shortcut to every remotely similar task. Its candidate queue expands, its records become repetitive, and unsupported recommendations begin to reinforce each other. What began as a mechanism for learning becomes a mechanism for congestion.

The engineering question is therefore not merely how to proliferate intelligence. It is how to make proliferation productive, selective and correctable.

## 2. What proliferates?

Let a versioned Node CCC contain a set of addressable intelligence assets:

$$K(n,v)=\{k_1,k_2,\ldots,k_m\}.$$

An asset may represent a feature, constraint, operation, relationship, failure condition, method fragment, preference, or Calling Path fragment. The set is a conceptual inventory; its members need not be numerical vectors or mutually independent.

For a source node $a$, target node $b$, Perspective $P$, selection mask $M$, and transformation $T$, a proposed inherited asset is

$$\hat{k}_b=T_{a\to b,P}(\operatorname{Select}(K(a,v),M)).$$

The hat denotes a candidate, not an established capability. The candidate carries source versions, dependency closure, applicability conditions, transformation history and unresolved residuals. Multiple sources may contribute to a composite candidate.

Proliferation can occur through reuse in multiple targets, finer-grained decomposition, transformation into another domain, composition of fragments, discovery of negative intelligence, or formation of new organizational and method structures. Merely duplicating a record or rephrasing an existing claim does not constitute new intelligence.

Novelty is relative to a declared registry, Perspective, granularity and task context. A known method newly qualified for a materially different context may count as a new applicability asset, but should not be counted as a newly invented method.

## 3. Candidate proliferation versus qualified growth

For an evaluation window $W$, define:

- $S_W$: number of distinct versioned source assets actually called;
- $C_W$: number of distinct candidate assets generated under a declared equivalence policy;
- $Q_W$: number of distinct newly qualified and admitted assets, including explicitly typed new applicability assets;
- $U_W$: number of those admitted assets still useful and valid at a later audit horizon.

For $S_W>0$, define

$$R_g=C_W/S_W,\qquad R_v=Q_W/S_W,\qquad R_u=U_W/S_W.$$

These are descriptive proliferation ratios, not probabilities. They may exceed one. When the denominator is zero, report the ratio as undefined. Report total calls separately, because repeated calls to one asset consume resources even when the distinct-source denominator remains unchanged.

The qualification yield $Q_W/C_W$ is meaningful only when the admitted cohort is traced to the candidate cohort and $C_W>0$. Pending candidates must not silently be treated as failures; report their status and use fixed follow-up windows or cohort-based analysis.

A high $R_g$ may indicate creativity, duplication or a poorly controlled generator. A high $R_v$ may indicate effective learning, or an overly permissive admission policy. A high $R_u$ under independent evaluation is stronger evidence of durable usefulness. None alone establishes system quality.

A complementary resource metric is

$$\eta_W=\frac{\sum_{k\in U_W} V(k)}{C_{gen}+C_{exclude}+C_{qual}+C_{maint}},$$

where costs are measured in a declared common unit and $V$ is a predeclared task-specific value function. If costs cannot be meaningfully converted, report a vector of costs rather than a misleading scalar. This metric is for evaluation; it does not replace MTE.

## 4. The intelligence-neutron analogy and its limits

A small inherited fragment can trigger several new candidate fragments, which in turn may trigger further exploration. The metaphor of an intelligence neutron captures this recursive generative potential.

Unlike physical neutron multiplication, however, intelligence proliferation depends on context, interpretation, resources, qualification and value. There is no established physical reproduction constant for intelligence. A branching model is useful only as a scheduling abstraction.

For example, if each active candidate produces three further candidates before qualification, a single root could generate 3, 9, 27 and 81 candidates across four successive generations. This is a synthetic arithmetic illustration, not an empirical growth law. If only independently qualified, useful segments may initiate unrestricted further calls, and speculative calls are separately bounded, the realized branching process can be very different.

The desired behavior is not maximal multiplication. It is selective production of new, reusable intelligence, including the intelligence that tells the system where not to continue.

## 5. Four forms of learning jam

| Jam type | Mechanism | Observable symptom | Candidate response |
|---|---|---|---|
| Candidate Jam | Generation outruns triage | Queue growth, duplicates, stale proposals | Deduplication, budgets, backpressure |
| Qualification Jam | Testing demand outruns available evidence or resources | Long waiting times, unresolved probes | MTE scheduling, defer, acquire support |
| Structural Pollution | Unsupported or mis-scoped assets enter reusable structures | Contradictions, failed reuse, rollback cascades | Admission gates, scoped qualification, audits |
| Recursive Jam | Cycles repeatedly regenerate claims or count dependent evidence as independent | Repeated paths, inflated confidence, no new observations | Provenance closure, cycle checks, novelty tests |

These are overlapping failure mechanisms rather than mutually exclusive classes. A candidate jam can create pressure to relax qualification, which can then produce structural pollution. Structural pollution may subsequently feed recursive jam.

A jam is not defined merely by a large queue. A large queue may be useful if it is well organized, economically searchable and deliberately deferred. A small queue can be harmful if its few members contaminate foundational knowledge.

## 6. Low-cost exclusion before expensive pursuit

NCII-010 proposes inexpensive, scoped exclusion before MTE-governed pursuit. Examples include incompatible types or interfaces, demonstrable hard-constraint violations, exact duplicates with no new residual, and previously refuted proposals under unchanged relevant conditions.

An exclusion certificate should identify the candidate, reason, scope, evidence, source versions and reactivation condition. A failed similarity threshold is normally a retrieval or budget decision, not a proof of impossibility. A low-value candidate may be deferred rather than rejected. Unknown applicability is not equivalent to false applicability.

Exclusion itself has a cost and can remove valuable discoveries if applied too aggressively. Its performance must therefore be evaluated against both resource savings and missed useful candidates. Cross-domain and long-tail discoveries deserve a bounded exploration channel when MTE permits it.

## 7. MTE as the governance layer

The architecture separates five computational questions:

1. What possible intelligence can be discovered?
2. What can be reliably excluded at low cost?
3. Which remaining opportunities deserve resources under MTE?
4. What does qualification actually establish?
5. What should be admitted, retained, revised or retired?

Similarity and directed inheritability scores can inform these decisions but cannot replace them. MTE remains the governing selection and resource-allocation mechanism. This paper does not redefine MTE or assume that a single scalar ranking implements it.

A practical adapter can expose candidate value, expected probe cost, uncertainty, dependency risk, novelty, urgency, available budget and competing opportunities to an existing MTE policy. Its output may select a probe, defer a candidate, request additional evidence, redirect the search, or stop a branch.

A qualified candidate may still not merit integration if maintenance costs exceed its expected usefulness. Conversely, a weakly supported candidate may deserve a cheap probe because its potential value is high. Selection for exploration is not admission as knowledge.

## 8. Evidence must not proliferate by circulation alone

Consider a claim $A$ supported by observation $e_1$. A second node inherits a transformed version $B$, and a third node derives $C$ from $B$. If $C$ returns to support $A$, the system has not obtained three independent observations.

Let $L(c)$ be the set of primitive evidence identifiers reachable through the derivation graph of claim $c$. For a derived claim with parents $p_i$ and newly acquired observations $E_{new}$,

$$L(c)=E_{new}\cup\bigcup_i L(p_i).$$

Set union prevents exact repeated identifiers from increasing the count. It does not establish statistical independence: distinct observations may share an instrument, dataset, subject, model or experimental condition. Record dependency groups and known correlations separately. Where independence is unknown, do not apply an independence-based confidence combination rule.

A derivation graph should preserve immutable versioned events. Semantic inheritance relationships may be cyclic, but a new derivation event must refer to already existing evidence or events. Circular justification without an external foundation is flagged as unsupported. Repeated LLM responses, paraphrases and model-generated explanations are not automatically independent evidence.

**Intelligence may proliferate through inheritance; original evidence must not be artificially multiplied through recursive circulation.**

New evidence can legitimately enter through observations, independent tests, independently sourced records, or appropriately controlled experiments. A new Perspective can produce a new hypothesis without necessarily producing new empirical evidence.

## 9. Intelligence Inheritance Edge and provenance

The following illustrative extension of the IIE record complements NCII-006 and the planned SPEC-003 and SPEC-009. It is not a finalized serialization contract.

```yaml
edge_id: IIE-011-demo-001
source_assets:
  - id: cheap-check-ordering
    version: 2
target_node: software-interface-diagnosis
perspective: diagnostic-cost
inheritance_types: [Partial, Transformed, Conditional]
transformation: adapt-check-order
applicability_constraints:
  - cheap-check-is-relevant
  - delay-does-not-violate-safety-constraints
evidence:
  primitive_ids: [obs-001]
  dependency_groups: [maintenance-case-01]
  new_independent_support: []
  counterexamples: []
provenance:
  parent_events: [event-001]
  generator_version: demo-v1
  depth: 1
status: Proposed
confidence: null
residuals: [target-domain-effect-unknown]
reversible: true
version: 1
```

The source observation supports the original context. It does not automatically qualify the target-domain adaptation. A target experiment can later establish a limited applicability claim. The record should distinguish source support, mapping support and target support rather than collapsing them into an unexplained confidence number.

## 10. Operational states and admission gates

A candidate may move through Proposed, Selected, Probing, Qualified and Integrated. Excluded, Deferred, Branched, Invalidated and Archived provide additional outcomes. These are operational states, not a mandatory linear sequence.

Qualification specifies what was tested, under which conditions, against which baseline, with which residuals. Integration specifies where the result may be reused and which dependencies it inherits. Unknown conditions must remain visible. A failed candidate can generate a separately qualified negative asset, such as a documented incompatibility, without becoming a positive method.

Changes to a source asset, target context, evidence status or transformation can trigger requalification. A dependency index identifies downstream affected assets. Invalidation should suspend affected reuse while preserving the historical record; unaffected assets with independently sufficient support may remain active after review.

## 11. Bounded recursive scheduling

The following candidate algorithm separates speculative exploration from admitted reusable intelligence. Budget accounting includes generation, exclusion, qualification and maintenance reservations.

```text
while budget remains and an eligible frontier exists:
    frontier = MTE.select_frontier(active, deferred, residuals)
    if frontier is STOP: break
    proposals = NCII.generate(frontier, bounded_quota)
    for p in proposals:
        record provenance and source versions
        if equivalent_to_existing(p) and no_new_residual(p):
            link_duplicate(p); continue
        if reliable_low_cost_exclusion(p):
            store_scoped_certificate(p); continue
        enqueue(p)
    apply_queue_limits_and_backpressure()
    action = MTE.select_action(queue, support_requests, budget)
    if action is DEFER or STOP:
        record_decision(action); continue_or_stop(action)
    if action requests support:
        acquire_support_within_budget(action); continue
    result = qualify_two_ways_CCC(action.candidate)
    if result supports scoped admission and MTE permits integration:
        integrate_versioned_asset(result)
        update_frontier_and_residuals(result)
    else:
        defer_exclude_or_branch(result)
    audit_dependencies_and_resource_usage()
```

Implementation must reserve resources before each action, enforce finite iteration and retry limits, and terminate if no eligible action can make progress. The pseudocode is a design skeleton, not executable software.

Speculative candidates may support bounded hypothesis construction, but must not silently become qualified anchors. Depth limits, per-source quotas, queue capacity, expiry policies and per-Perspective budgets are configurable safeguards, not universal constants.

## 12. Distributed anti-jamming intelligence

Node, Link and Caller intelligence can share the control burden, following the functional division explored in CICWE.

| Location | Proposed responsibility |
|---|---|
| Node CCC | Local type checks, asset versions, applicability and known failures |
| IIE / Link | Mapping constraints, transformation provenance, dependency tracking |
| Caller | Task context, global budget, MTE selection, cross-node coordination |
| Learning registry | Admission, audit, invalidation, version history and rollback |

Local exclusion can reduce expensive global calls. But local nodes may not know the wider task value of a weak candidate. Therefore local decisions should distinguish hard scoped incompatibility from soft priority advice. The Caller may revisit the latter under a new Perspective or budget.

## 13. Growing Intelligence Cantilevers

The GIC architecture developed in NCII-012 and NCII-013 extends existing intelligence toward a Gap through successive segments. Each segment is a candidate inheritance or composition with a defined support scope.

A qualified segment can become a new support, but only for the conditions actually established. A chain of individually plausible mappings may still fail as a whole because of accumulated distortion, incompatible conditions or shared evidence dependencies. Path-level qualification is therefore necessary.

Active support acquisition seeks new observations, controlled probes, alternative Perspectives and independent supporting structures. When support is insufficient, the system can suspend, branch, roll back or relay the Gap to another research unit. It need not force completion.

Anti-jamming makes this frontier expansion economically feasible in principle: it protects resources from unproductive branches while preserving promising weak-evidence opportunities. Whether it does so in practice is an empirical question.

## 14. Worked synthetic example

Suppose ten distinct source assets are called in a fixed task window. A generator emits 100 raw proposals. Canonicalization identifies 30 redundant records, leaving 70 distinct candidates. Reliable scoped checks exclude 20. MTE selects 15 of the remaining 50 for probes and defers 35. Of the 15 probed candidates, six qualify and are admitted, five fail, and four remain unresolved. At a later audit, five of the six admitted assets remain valid and useful.

| Measure | Illustrative result |
|---|---:|
| Raw proposals | 100 |
| Distinct candidates | 70 |
| Excluded | 20 |
| Deferred before probing | 35 |
| Probed | 15 |
| Admitted | 6 |
| Failed probes | 5 |
| Unresolved probes | 4 |
| Durable useful assets | 5 |
| Candidate proliferation $R_g$ | 7.0 |
| Qualified proliferation $R_v$ | 0.6 |
| Durable proliferation $R_u$ | 0.5 |

The observed admission yield among selected probes is 6/15, or 40%, with four unresolved. It is not an estimate of the validity of all 70 candidates because MTE selected a nonrandom subset. The cohort-wide observed admission fraction is 6/70, approximately 8.6%, at the stated cutoff, not a final success probability.

These numbers are invented solely to demonstrate accounting. They do not show that MTE improves performance. To establish that, compare against alternative policies under equal resource constraints and audit excluded or deferred candidates for missed value.

## 15. MVP experimental design

Construct a versioned corpus of approximately 80–150 addressable assets, with deliberately introduced duplicates, misleading similarities, incompatible constraints, dependent evidence chains and useful cross-domain fragments. This size is a provisional engineering choice. Include a held-out set of target tasks and known counterexamples. Ground truth should be established independently of the candidate generator where possible.

| Group | Configuration |
|---|---|
| A | Similarity retrieval and fixed-budget qualification |
| B | NCII partial inheritance without specialized anti-jamming controls, but with a common safety/admission gate |
| C | B plus low-cost exclusion and deduplication |
| D | C plus MTE selection and resource scheduling |
| E | D plus provenance-aware evidence accounting and dependency invalidation |
| F | E plus bounded recursive GIC extension and active support acquisition |

Use equal total resource budgets, comparable task sets, fixed qualification standards and repeated runs. Record model versions, prompts, seeds where applicable, and wall-clock and compute costs. The deliberately weakened controls in baseline groups should be evaluated in an isolated sandbox, not admitted to a production knowledge registry.

Measure distinct candidate coverage, qualified useful assets, false admission, missed useful candidates, duplicate rate, queue age, unresolved probe count, evidence inflation, invalidation latency, retained value, qualified frontier depth and resource cost. Audit a stratified sample of excluded and deferred candidates using an independent qualification process to estimate selection losses. Report uncertainty and task-level results, not only averages.

## 16. Testable hypotheses

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| H-011-1 | Low-cost exclusion reduces qualification cost at comparable useful discovery coverage. | Cost savings vanish or missed useful candidates exceed a predeclared tolerance. |
| H-011-2 | MTE scheduling improves durable useful growth per resource relative to fixed priority. | No improvement under matched budgets, or unacceptable coverage loss. |
| H-011-3 | Provenance-aware accounting reduces false confidence from recursive evidence. | Dependent-evidence inflation persists or valid independent support is systematically suppressed. |
| H-011-4 | Bounded recursion and backpressure reduce jam without eliminating valuable long-tail discovery. | Queue improvements come mainly from losing high-value weak candidates. |
| H-011-5 | Active support and path-level qualification improve durable GIC extension. | Qualified depth or gap resolution does not improve after accounting for support costs and errors. |

Predeclare tolerances, value measures and evaluation horizons before running experiments. These local hypothesis identifiers should be mapped to the repository-wide registry rather than treated as replacement global identifiers.

## 17. Research intelligence as an observation case

The NCII research program itself illustrates why proliferation deserves both enthusiasm and discipline. Earlier Relay Pieces supply concepts, methods, examples and organizational patterns that can be inherited into later work. Human–AI collaboration can lower the cost of generating and expressing new research proposals. A successful research activity may therefore produce both an immediate artifact and reusable intelligence for subsequent research.

This suggests a growing comparative advantage of a research unit: its accumulated assets and learned methods can change the initial conditions of later work. Learning may occur in external artifacts, shared vocabulary and collaborative procedures without implying that the underlying LLM parameters have changed.

However, rapid production of polished documents and figures is not evidence that the proposed algorithms are correct. Repeated agreement between a human and an AI is not independent empirical validation. Research anti-jamming requires explicit claims and evidence registries, counterexamples, release checks, selective MVP investment and external Relay. The research process is an observation source, not a proof of NCII.

## 18. Open residuals and Relay invitation

Important unresolved questions include how to recognize semantic duplicates without suppressing meaningful contextual variation; how to estimate opportunity cost under weak evidence; how to represent partial evidence dependence; how to calibrate local exclusion across domains; how to manage invalidation in large recursive graphs; and how to compare long-term intelligence value with maintenance cost.

Readers need not build an entire NCII system to participate. A useful Relay can be a small example of a borrowed method that failed, a duplicated claim mistaken for independent evidence, a queue overwhelmed by plausible proposals, or an inexpensive test that prevented wasted effort. Record the source, target, inherited fragment, conditions, outcome and remaining uncertainty. Such examples can help refine the proposed primitives and expose their limitations.

## 19. Related research and repository interfaces

The proposal intersects with established work on truth maintenance, resource-bounded reasoning, provenance and case-based reasoning. These connections are starting points for comparison, not claims of priority or equivalence.

- Doyle, J. (1979). A truth maintenance system. *Artificial Intelligence*, 12(3), 231–272.
- Aamodt, A., & Plaza, E. (1994). Case-based reasoning: Foundational issues, methodological variations, and system approaches. *AI Communications*, 7(1), 39–59.
- Moreau, L., & Missier, P. (eds.) (2013). *PROV-DM: The PROV Data Model*. W3C Recommendation.
- Russell, S. J., & Wefald, E. (1991). *Do the Right Thing: Studies in Limited Rationality*. MIT Press.

These bibliographic pointers have not been independently checked for this draft; a systematic related-work and novelty review remains open.

Repository interfaces (planned where not yet generated):

- [NCII-010 — MTE governance](NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md)
- [NCII-012 — Gaps cantilever engineering](NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md)
- [SPEC-008 — MTE selection](../specs/SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md)
- [SPEC-009 — Anti-jamming and provenance](../specs/SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md)
- [EX-008 — Learning jam stress lab](../examples/EX-008-MTE-Exclusion-and-Learning-Jam-Stress-Lab.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 20. Conclusion

NCII proposes that small fragments of intelligence can become productive resources for further intelligence growth. The challenge is to preserve the openness of this process while governing its computational and epistemic consequences. Low-cost exclusion, MTE selection, Two-Ways CCC qualification, provenance-aware accounting, bounded recursion and reversible integration form a candidate architecture for doing so.

A learning system should not be judged by how many possibilities it generates alone, but by how much useful, qualified and reusable intelligence it can sustain, at what cost, and with what capacity to correct itself.

The architecture remains a research proposal. Its value must be established through controlled experiments, independent evidence and continued Collective Learning.
