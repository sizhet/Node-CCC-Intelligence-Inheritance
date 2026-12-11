# EX-003 — Metaphor and Cross-Domain Structural Inheritance Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed Example and MVP Lab | December 2026

## Abstract

People routinely borrow intelligence from domains that appear unrelated. A bottleneck in a production process, a branching family of methods, a bridge between disciplines, and a cantilever extending into an unexplored intellectual space are familiar examples. These expressions may do more than communicate: they may help generate candidate relations, constraints, operations and methods. This lab proposes a controlled way to distinguish expressive resemblance from operationally useful structural inheritance. It combines partial CCC inheritance, role mapping, weak-evidence retrieval, Two-Ways CCC qualification, low-cost exclusion, MTE selection and reversible integration. The worked calculations are synthetic; the comparative experiments remain unexecuted.

![From strict reasoning to weak-evidence inheritance](../figures/Fig-003-From-Strict-Reasoning-to-Weak-Evidence-Inheritance.png)

*Figure 3. Weak-evidence reasoning provides a discovery route rather than a proof of target-domain validity.*

## 1. Everyday entry point

A teacher describes a difficult concept as a bridge from familiar knowledge to unfamiliar knowledge. An engineer describes a slow processing stage as a bottleneck. A researcher describes the extension of qualified intelligence into a Gap as a cantilever. These descriptions differ in purpose. Some merely help a listener imagine a situation; others suggest an intervention that can be tested.

Ask three questions whenever an analogy seems useful: What exactly is being borrowed? What must remain behind in the source domain? What observation could show that the borrowing is inappropriate?

This approach invites contributions from ordinary readers, educators, artists, scientists and engineers without requiring them to claim that every metaphor is an algorithm.

## 2. Research objective and scope

The primary objective is to test whether explicit role and relation mapping can improve the usefulness of cross-domain candidate generation relative to surface resemblance alone. A secondary objective is to investigate whether successful local mappings can yield reusable method fragments and candidate organizational structures.

The lab does not claim that all metaphors are reducible to CCC inheritance, that all aesthetic value is measurable, or that an analogy establishes logical entailment. A metaphor may remain valuable as expression even when it fails an operational test. Qualification must be scoped to the intended use.

## 3. Three levels of metaphorical inheritance

| Level | Description | Example | Qualification target |
|---|---|---|---|
| M0 | Expressive metaphor | A sea of ideas | Communication or reader interpretation |
| M1 | Structural metaphor | A processing bottleneck | Correspondence of roles and relations |
| M2 | Method-generative metaphor | Improve the limiting stage | Target-domain intervention and outcome |

These are nonexclusive descriptions, not mandatory stages of human cognition. M0 need not progress to M2. M1 can be useful even when no intervention is available. M2 requires target-domain evidence, not merely an attractive narrative.

Personification is a related selective projection. Calling a scheduler a gatekeeper may suggest an admission-control role, but does not establish that it has intentions, emotions or human judgment.

## 4. Source intelligence inventory

The initial fixture uses a simplified steady-flow water system as a source of candidate intelligence for a digital processing pipeline. The source is an idealized model, not a claim about every hydraulic network.

| Asset | Kind | Candidate intelligence |
|---|---|---|
| A01 | Relation | Serial stages constrain end-to-end flow |
| A02 | Feature | Each stage has a service capacity |
| A03 | MethodFragment | Locate the limiting stage |
| A04 | Operation | Increase capacity at a selected stage |
| A05 | Constraint | Preserve compatible units and flow assumptions |
| A06 | NegativeIntelligence | Improving a nonlimiting stage may not improve throughput |
| A07 | Relation | Excess arrival may accumulate upstream |
| A08 | MethodFragment | Reobserve the system after intervention |

Each asset is versioned, linked to its source context and assigned explicit permissions under SPEC-001. The synthetic source fixture is not independent empirical evidence for any target application.

## 5. Role mapping and partial inheritance

| Source role | Target role | Mapping status |
|---|---|---|
| Water inflow | Incoming jobs per second | Candidate functional correspondence |
| Pipe section | Processing stage | Candidate structural correspondence |
| Flow capacity | Service capacity | Requires compatible throughput units |
| Water accumulation | Queue growth | Conditional correspondence |
| Pipe enlargement | Service-capacity intervention | Requires a feasible target operation |
| Fluid pressure | Job priority | Excluded from this mapping |

The final row illustrates a tempting but unsupported mapping. Priority and pressure need not share a valid operational relation. Physical material, pipe geometry and hydraulic equations are excluded from the target payload unless separately justified.

Let a source relation be R(a,b). A role map phi proposes R'(phi(a),phi(b)). This is a candidate construction, not an inference rule guaranteeing R'. The inheritance mask selects A01–A08 where their dependencies are satisfied; each selected asset may have a different transformation and qualification outcome. A whole-source copy is not required.

## 6. Worked synthetic throughput experiment

Consider three serial processing stages with service capacities of 12, 7 and 10 jobs per second. Assume a sustained arrival rate of 11 jobs per second, no loss, sufficient intermediate buffering, no blocking, independent fixed capacities and one unit of work at every stage per job. Under this deliberately simplified fluid-rate model, sustainable throughput is

$$T=\min(\lambda,\mu_1,\mu_2,\mu_3).$$

The baseline is min(11,12,7,10) = 7 jobs/s. Compare two interventions with equal hypothetical cost of three resource units each.

| Configuration | Capacities (jobs/s) | Throughput (jobs/s) | Gain |
|---|---|---:|---:|
| Baseline | 12, 7, 10 | 7 | 0 |
| Improve stage 1 by 3 | 15, 7, 10 | 7 | 0 |
| Improve stage 2 by 3 | 12, 10, 10 | 10 | 3 |
| Improve stage 2 by 5 | 12, 12, 10 | 10 | 3 |

The last intervention has a different, unspecified cost and is included only to show saturation. Improving stage 2 by three produces a 42.86% throughput gain relative to baseline. It does not resolve all demand: the residual is 11 - 10 = 1 job/s. Stages 2 and 3 now jointly limit throughput.

Under the same idealization, aggregate backlog grows at 4 jobs/s before the intervention and 1 job/s afterward. This is not a latency prediction or a stable queueing model. A real system would require measurements of arrival variation, service distributions, blocking, shared resources and operating costs.

## 7. Counterexamples and transformation boundaries

Change the arrival rate to 5 jobs/s. All three configurations in the first three rows now yield throughput 5. The inherited intervention has no throughput benefit in this context. It might still affect latency, but that is a separate claim requiring a separate model.

Change the topology to parallel workers with a shared downstream stage. The minimum of all individual worker capacities is no longer the appropriate throughput formula. Under suitable independence assumptions, parallel capacities can add, subject to the shared downstream limit. The serial topology assumption must therefore travel with the inherited method.

Introduce a shared CPU budget: increasing one stage's nominal capacity may reduce another's effective capacity. The simple intervention model is then insufficient. Record a resource-coupling residual and acquire new observations before recommending execution.

These counterexamples qualify the boundaries of the method rather than invalidate every possible use of the metaphor.

## 8. Six target-domain challenges

| Target | Candidate metaphor | Intended inheritance | Deliberate challenge |
|---|---|---|---|
| T1 | Water flow to processing pipeline | Limiting-stage localization | Serial versus parallel topology |
| T2 | Water flow to workshop | Capacity and backlog reasoning | Setup time and shared labor |
| T3 | Bridge to curriculum | Prerequisite connectivity | Learners have different prior knowledge |
| T4 | Tree to method organization | Shared parent and differentials | Multiple membership and non-tree links |
| T5 | Gatekeeper to scheduler | Admission and exclusion | No human intention may be inferred |
| T6 | Cantilever to research frontier | Recursive support and extension | No literal mechanical load law transfers |

T1 is the worked fixture. T2–T6 are proposed additional tasks. Their outcomes must not be filled in as measured results. For T3, a possible probe compares a prerequisite-aware lesson with a matched baseline using a predeclared learning criterion. For T4, test candidate membership against positive and negative cases. For T5, inspect explicit authorization and policy constraints. For T6, use the GIC support contract rather than importing beam equations.

## 9. Similarity versus inheritability

A pipe and a software stage may have low lexical similarity while sharing a useful functional relation. Two visually similar pipes may have incompatible operating regimes. Therefore retrieval similarity S and directed inheritability I must remain separate.

Use SPEC-002 to record metric identity, representation version, structural alignment, historical evidence, conflicts and transformation cost. A missing feature is unknown, not zero. The lab does not assign invented confidence probabilities. Cross-domain candidates may be retrieved through relation signatures, role descriptions, LLM proposals or Mountain-Echo Search; all routes enter the same qualification process.

## 10. Example inheritance edge

```yaml
schema_version: '0.1.0'
edge_id: EX003-IIE-001
version: 1
source_nodes: [ideal-serial-flow@1]
target_node: serial-job-pipeline@1
perspective_refs: [throughput-role-mapping@1]
selected_assets: [A01, A02, A03, A05, A06, A08]
transformation: role-map-and-parameterize
excluded_payload: [fluid-pressure, pipe-material, hydraulic-equations]
applicability_constraints:
  - serial-topology
  - fixed-independent-capacities
  - compatible-work-units
  - no-blocking-or-loss
provenance_refs: [EX003-synthetic-source@1]
evidence_refs: [EX003-arithmetic-fixture@1]
residuals: [real-service-variability, shared-resource-coupling]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
```

This is an illustrative fixture to be mapped to the canonical SPEC-003 schema during implementation. The arithmetic fixture can support a claim about the stated model, but does not authorize a real-world intervention. No recursive-support permission is implied.

## 11. Two-Ways CCC qualification

Forward probing asks whether the mapped method predicts target observations: increasing a limiting stage should increase throughput until another constraint becomes active. Backward probing starts with observed throughput and proposes competing explanations, including insufficient arrival, shared resources, blocking or an actual limiting stage.

The two directions are complementary, not logical inverses. A measured throughput of seven alone cannot identify a unique cause. The same synthetic calculation used in both directions is one evidence root, not two independent confirmations. Use SPEC-007 to record Pass, Fail, Unknown or NotApplicable checks and a scoped qualification outcome. Unknown real-system conditions block operational admission but need not block exploration.

## 12. MTE selection and anti-jamming

Exclude candidates that violate known hard constraints, have incompatible roles or repeat a scoped refutation without changed conditions. Merge duplicates while preserving provenance. Defer low-value or expensive candidates rather than falsely refuting them. Pass surviving candidates and their resource requirements to the existing MTE policy; this lab does not redefine MTE.

Bound candidate count, transformation depth, probe count and wall-clock cost. An LLM may generate many fluent metaphors that share one underlying mapping. Count canonical mappings, not paraphrases. Track source versions and evidence roots according to SPEC-009. Admission is a separate decision after qualification.

## 13. Bounded experimental procedure

```text
for task in frozen_target_tasks:
    candidates = generate(group, source_assets, task, budget)
    candidates = canonicalize_and_preserve_provenance(candidates)
    survivors = low_cost_exclude(candidates, task.constraints)
    selected = MTE.select(survivors, remaining_budget)
    for candidate in selected within budget:
        mapping = record_mask_roles_transform(candidate)
        checks = run_common_qualification(mapping, task)
        record_outcome_and_residuals(checks)
        if scoped_admission_authorized(checks):
            integrate_reversible_delta(mapping)
    record_actual_costs_and_unresolved_tasks()
```

For baselines without MTE, use a predeclared fixed ordering and the same resource ceiling. All groups receive the same final qualification and authorization gates. Stop when the budget is exhausted, no new canonical candidate is available, or the task criterion is satisfied. Budget exhaustion is not refutation.

## 14. Comparative MVP design

| Group | Candidate-generation configuration |
|---|---|
| E0 | Surface metaphor or whole-source copying |
| E1 | Similarity retrieval |
| E2 | Partial inheritance with explicit role mapping |
| E3 | E2 plus MTE and anti-jamming |
| E4 | E3 plus LLM-assisted active distillation |

Begin with eight source assets and six target challenges. A proposed expanded fixture has 24 source assets and 18 target tasks, including deliberately misleading analogies and held-out domains. Freeze task definitions, budgets, evaluation criteria and model versions before comparison. Use matched tasks across groups, randomize presentation order where applicable, and repeat stochastic runs with recorded seeds or request identifiers. Blind reviewers to generation group when practical. Report uncertainty and individual failures rather than only aggregate means.

| Metric | Operational definition |
|---|---|
| Qualified coverage | Tasks with at least one scoped qualified mapping / eligible tasks |
| False admission | Incorrect admitted mappings / audited admitted mappings |
| Mapping novelty | Distinct role-relation mappings after canonicalization |
| Qualification cost | Actual probe, review and compute resources |
| Qualified proliferation | New admitted assets / distinct called source asset versions |
| Durable reuse | New assets reused successfully on held-out tasks within a fixed window |

Zero denominators are reported as undefined. Report candidate and admission counts alongside ratios. The outcome table for E0–E4 is TBD; no comparative experiment has been run.

## 15. Testable hypotheses

H-EX003-1: explicit partial role mapping improves qualified coverage over surface copying at a matched budget. Reject or revise if no improvement appears across the frozen tasks.

H-EX003-2: separating similarity from inheritability reduces false admission relative to similarity-only retrieval under common qualification. If both groups have zero false admissions, compare rejected candidate burden rather than claiming a reduction.

H-EX003-3: MTE and canonicalization reduce qualification cost per qualified mapping without unacceptable coverage loss. Predeclare the acceptable loss before running the experiment.

H-EX003-4: active distillation discovers additional useful cross-domain mappings at a matched total cost. Include LLM calls and human review in cost accounting.

H-EX003-5: qualified mappings across several domains can support a reusable candidate parent method. Test the proposed parent on held-out domains and counterexamples; repeated success alone does not prove universal applicability.

## 16. MVP acceptance checks

The following are proposed tests, not completed results.

1. Preserve source and target versions.
2. Separate expressive and operational claims.
3. Record selected and excluded source payload.
4. Reject an incompatible role mapping.
5. Reproduce baseline throughput of seven.
6. Reproduce improved throughput of ten.
7. Detect the unchanged nonlimiting intervention.
8. Detect the low-arrival counterexample.
9. Reject use of the serial formula on the parallel fixture.
10. Preserve unknown shared-resource conditions.
11. Avoid double-counting forward and backward evidence.
12. Merge paraphrased duplicate candidates.
13. Respect MTE selection and budget limits.
14. Prevent unqualified operational admission.
15. Invalidate dependent mappings after a relevant source change.
16. Preserve failed mappings as scoped negative intelligence.

## 17. Collective Learning Relay

Readers may contribute a metaphor from teaching, art, work or everyday life. Describe its expressive value separately from any proposed operational value. An unsuccessful metaphor is welcome, particularly when it exposes a hidden difference between domains.

```yaml
relay_id: participant-assigned
source_domain: ''
target_domain: ''
metaphor: ''
intended_use: expressive-or-structural-or-operational
role_mapping: []
borrowed_intelligence: []
excluded_intelligence: []
conditions: []
proposed_probe: ''
observed_outcome: ''
evidence_status: anecdotal-or-measured-or-unexecuted
counterexample: ''
open_residual: ''
```

Do not include private personal data or proprietary source material without permission. A contribution may remain an observation, become a candidate inheritance primitive, or motivate a new experiment. These are different evidence states.

## 18. From metaphor to growing intelligence cantilevers

A metaphor may provide the first small extension into a Gap when no complete method is available. The limiting-stage example suggests a next action, but its residual also reveals the need for another stage of investigation. In GIC terms, a scoped qualified method fragment can become a support only after its intended recursive use is separately authorized. Active support acquisition may bring new measurements, alternative perspectives or counterexamples. The path must remain reversible and bounded.

The proposed connection to autonomous method learning is a research hypothesis: systems may learn not only useful mappings but also better methods for discovering and qualifying mappings. This requires independent evaluation of the learned discovery methods and does not establish that LLM internal mechanisms have been recovered.

**Related repository assets:** NCII-003, NCII-005, NCII-009, NCII-012–015; SPEC-002–004, SPEC-007–012; EXT-002 and EXT-003; EX-002 and EX-009.

> Borrow the structure that helps, leave behind what does not transfer, and let the target domain determine whether the borrowed intelligence deserves to grow.
