# EX-005 — Subject–Behavior and Two-Ways Investigation Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

When a device behaves unexpectedly, an investigator may start with a known component and ask what behavior it could produce, or start with an observed behavior and ask which component or interaction could have produced it. These directions are complementary but are not logical inverses. This lab proposes a reproducible synthetic investigation environment for studying directed intelligence inheritance, role-sensitive Perspectives, competing explanations, active observation, and Two-Ways CCC qualification. It distinguishes a candidate explanation from an established cause and a reusable diagnostic fragment from a complete diagnostic method. The numerical examples are constructed fixtures, not measurements of real equipment. The comparative experiments remain unexecuted.

![Multi-Perspective SOS and Two-Ways Inheritance](../figures/Fig-009-Multi-Perspective-SOS-and-Two-Ways-Inheritance.png)

*Figure 9. Proposed complementary investigation directions and role-sensitive inheritance.*

## 1. Everyday motivation

A teacher may recognize a familiar mistake in a student's solution and investigate which prerequisite is missing. A technician may recognize a symptom and retrieve several possible failure mechanisms. Conversely, knowing that a particular prerequisite is absent or a component is degraded can help predict what should be observed next. Neither activity requires copying a complete historical case. A small fragment of diagnostic intelligence, such as a discriminating observation or a useful negative example, may be sufficient to advance the investigation.

The research question is whether these small fragments can be represented, inherited, qualified and reused more systematically than an unstructured collection of examples. The lab uses an artificial processing pipeline rather than people, so that the ground truth can be explicitly controlled and no inference about a real person's conduct is required.

## 2. Learning objectives and boundaries

Participants should be able to:

- Generate behavior candidates from subject and mechanism descriptions.
- Retrieve competing subject hypotheses from partial behavior observations.
- Distinguish similarity, directed inheritability, causal support and organizational membership.
- Select a discriminating observation using resource-aware governance.
- Preserve unresolved alternatives, negative intelligence and evidence dependencies.
- Reuse a diagnostic method fragment in a new target context without importing unsupported causal conclusions.

The terms subject and behavior are local roles in the investigation. They do not define a new canonical Subject-SOS role tree. An implementation should bind these roles to its existing Perspective registry. No real equipment intervention is authorized by this lab.

## 3. Synthetic system and ground truth

Consider a three-stage digital processing pipeline with a source, a worker and an output sink. The nominal arrival rate is 10 jobs per second. The worker and sink each have capacity 12 jobs per second. A monitoring channel reports completed jobs. Each trial lasts 10 seconds, begins with empty queues, and uses deterministic fluid accounting with no job loss. Monitoring errors do not change actual processing.

The fixture contains five mutually exclusive single-mechanism cases and one compound case. These cases define the benchmark universe, not an exhaustive list of real causes.

| Case | Subject or mechanism | Arrival | Worker capacity | Sink capacity | Monitor factor |
|---|---|---:|---:|---:|---:|
| H0 | Nominal system | 10 | 12 | 12 | 1 |
| H1 | Worker limitation | 10 | 6 | 12 | 1 |
| H2 | Sink limitation | 10 | 12 | 6 | 1 |
| H3 | Source limitation | 6 | 12 | 12 | 1 |
| H4 | Monitor undercount | 10 | 12 | 12 | 0.6 |
| H5 | Worker and sink limitation | 10 | 6 | 6 | 1 |

Let a be arrival rate, w worker capacity, s sink capacity, m monitor factor, and t duration. Define worker output x=min(a,w), actual output y=min(x,s), reported output r=my, upstream queue growth q1=t(a-x), and downstream queue growth q2=t(x-y). All rates are in jobs/second; queue growth is in jobs. These equations apply only to the stated fluid fixture, not to arbitrary asynchronous pipelines.

| Case | Reported rate r | Actual rate y | Upstream growth q1 | Downstream growth q2 |
|---|---:|---:|---:|---:|
| H0 | 10 | 10 | 0 | 0 |
| H1 | 6 | 6 | 40 | 0 |
| H2 | 6 | 6 | 0 | 40 |
| H3 | 6 | 6 | 0 | 0 |
| H4 | 6 | 10 | 0 | 0 |
| H5 | 6 | 6 | 40 | 0 |

H1 and H5 are observationally identical under all listed passive measurements. This deliberate ambiguity makes the experiment more useful than a simple classification exercise.

## 4. Intelligence asset inventory

| Asset | Kind | Inheritable fragment | Boundary |
|---|---|---|---|
| A01 | Feature | Compare reported and nominal output | Symptom only |
| A02 | Relation | Capacity can limit output | Serial fluid fixture |
| A03 | MethodFragment | Localize accumulation upstream of a limiting stage | No loss; known flow topology |
| A04 | MethodFragment | Compare reported output with independent output count | Independent measurement channel required |
| A05 | Constraint | Do not identify a unique cause from a shared symptom | Applies to ambiguous observations |
| A06 | NegativeIntelligence | No downstream accumulation does not rule out a downstream limit | Upstream starvation possible |
| A07 | Operation | Change one simulated capacity while holding other parameters fixed | Sandbox only |
| A08 | CallingPath | Observe, enumerate, discriminate, re-evaluate | Requires task-specific criteria |
| A09 | HistoricalCase | Compound limitations may mask each other | Fixture-specific example |
| A10 | Constraint | Unknown observation is not a negative observation | Missingness must be explicit |

Each asset should have a version, source reference, applicability predicate, dependencies, evidence references and permissions following SPEC-001. A04 is a candidate reusable method fragment; its existence does not establish that a particular monitoring channel is independent.

## 5. Two complementary Perspectives

P-SUBJECT organizes mechanisms and their predicted consequences. P-BEHAVIOR organizes observable patterns and candidate mechanisms. These are illustrative local Perspective bindings, not a prescribed SOS taxonomy.

For a hypothesis h and context C, the forward operation F(h,C) produces predicted observations. The backward operation B(o,C) returns hypotheses compatible with observation o. In this finite fixture:

```
B(o,C) = { h in H : F(h,C) agrees with all known observations in o }
```

Unknown observations impose no equality constraint. Conflicting measurements should be recorded as conflicts, not silently averaged. In noisy extensions, compatibility may be defined by preregistered intervals or likelihoods; the deterministic equality rule is sufficient for this initial lab.

A forward prediction may support a backward investigation, but the same prediction and its re-expression are not independent evidence. A hypothesis that predicts the observation is compatible, not necessarily causal or unique.

## 6. Worked investigation: from behavior to subject

Start with reported output r=6. Backward retrieval returns H1, H2, H3, H4 and H5. The initial observation excludes H0 only under the fixture assumptions. It does not distinguish the five remaining cases.

Acquire an upstream queue observation q1=40. The candidate set becomes {H1,H5}. Acquire q2=0 and actual output y=6. Neither further observation separates these two cases. The investigator should preserve both alternatives and explicitly record the unresolved downstream-capacity question.

A naive symptom-to-subject lookup might return H1 and stop. The NCII proposal instead inherits A03 for localization, A05 for ambiguity control, and A06 for the possibility of masked downstream limitations. This combination creates a more precise residual: is the sink capable of processing more than six jobs per second when supplied with sufficient input?

## 7. Worked investigation: from subject to behavior

Starting from H2, the forward model predicts output 6, upstream growth 0 and downstream growth 40. These predictions define a candidate observation plan. If downstream growth is measured as 0 while arrival and worker output remain 10, the deterministic H2 prediction fails. Before excluding H2 in a real extension, check measurement quality, duration, queue loss and topology.

Starting from H5, the forward model predicts upstream growth 40 and downstream growth 0. A downstream limitation can be present without a downstream queue growing because the upstream worker already restricts the supply. This is the negative intelligence represented by A06.

The two directions cooperate: backward retrieval identifies hypotheses worth considering; forward prediction identifies observations that could distinguish them. Neither direction grants automatic learning admission.

## 8. Active observation and controlled Delta

For the remaining H1/H5 ambiguity, propose a simulated worker-capacity intervention from 6 to 9, leaving all other parameters unchanged and resetting queues. The predicted results are:

| Hypothesis | Actual output after Delta | Upstream growth | Downstream growth |
|---|---:|---:|---:|
| H1 | 9 | 10 | 0 |
| H5 | 6 | 10 | 30 |

An observed output of 6 with downstream growth 30 supports H5 within the closed fixture. An output of 9 with downstream growth 0 supports H1. A different outcome is a residual indicating model mismatch, measurement error or an unrepresented mechanism. The experiment should not force every observation into one of the available hypotheses.

The Delta illustrates Active Support Acquisition (ASA-04). The intervention is a new observation opportunity; its results must be recorded separately from predictions. In a real system, authorization, safety and intervention cost would be separate prerequisites.

## 9. Low-cost exclusion and MTE selection

For a candidate set of size n, a probe partitions the set into groups according to predicted outcomes. A simple local discriminability feature is D(p)=n-max(group sizes), the worst-case reduction in candidate count. It is not a probability or the MTE objective.

At the initial five-hypothesis stage, q1 partitions the candidates into groups of sizes 2 and 3, giving D=2. An independent actual-output observation partitions them into sizes 4 and 1, giving D=1. At the H1/H5 stage, passive q2 gives D=0 while the simulated worker Delta gives D=1. Probe costs and risks differ; the actual MTE policy must decide which feasible probe to select.

Use scoped exclusion certificates for contradictions with known observations. Duplicate predictions should share evidence references. A costly probe may be deferred even when informative. An unavailable observation is Unknown, not a refutation. Reserve resources before running a probe and record actual cost afterward.

## 10. Candidate Intelligence Inheritance Edge

```yaml
schema_version: '0.1.0'
edge_id: EX005-IIE-01
version: 1
source_nodes: [PIPELINE-CASE-H5@1]
target_node: TARGET-AMBIGUOUS-PIPELINE@1
perspectives: [P-SUBJECT@1, P-BEHAVIOR@1]
inheritance_type: [Partial, Conditional, Transformed]
asset_refs: [A05@1, A06@1, A08@1]
transformation: map-stage-roles
applicability_constraints:
  - known serial topology
  - observations distinguish actual and reported output
  - compound mechanisms remain admissible
provenance:
  source_fixture: EX005-v1
  evidence_refs: [FIXTURE-H5]
  dependency_groups: [SYNTHETIC-MODEL-1]
qualification_status: unqualified
permissions_granted: []
unresolved_residuals: [sink-capacity-not-yet-discriminated]
lifecycle: Proposed
reversible: true
```

This is an illustrative serialization, to be mapped to the canonical SPEC-003 schema during implementation. The edge transfers investigation intelligence, not the assertion that H5 is the cause in the target. A separate qualification record must identify the actual claim, evidence, context and intended permission.

## 11. Bounded investigation algorithm

```text
Investigate(observations, context, budget):
    H = retrieve_candidate_mechanisms(observations, context)
    H = add_competing_and_compound_candidates(H, budget)
    while budget.remaining() and not termination_condition():
        H = scoped_exclude(H, known_observations)
        if H is empty:
            record_residual('model mismatch or conflicting evidence')
            break
        probes = generate_forward_discriminating_probes(H, context)
        probes = low_cost_exclude(probes, permissions, dependencies)
        selected = MTE.select(probes, budget, context)
        if selected is None: break
        reserve_budget(selected)
        result = run_authorized_synthetic_probe(selected)
        record_observation_and_provenance(result)
        settle_actual_cost(selected)
        if no_new_information(result): record_stall()
        update_known_observations(result)
    outcome = qualify_scoped_claims(H, observations, context)
    review_permissions_separately(outcome)
    return outcome, alternatives, residuals, provenance
```

Bound candidate count, probe count, recursion depth and total cost. Cache equivalent probes against the same context and evidence snapshot. A unique compatible hypothesis in the fixture is not proof of uniqueness outside the fixture. A budget stop must preserve unresolved alternatives.

## 12. Relational inheritance and a growing cantilever

The transferable relation is not merely worker-to-output. It is the structural pattern that a limiting upstream stage can conceal a downstream limitation. Map the source roles to a new serial task system, then propose a discriminating observation. A successful local qualification may establish a new segment of a Growing Intelligence Cantilever.

The initial Gap is ambiguous low output. The first segment localizes a candidate stage; the second segment identifies the possibility of masked limitations; the third proposes a controlled Delta. Each segment has its own support and residual. A failed probe may still improve the Gap description. Recursive Support permission must be assessed separately before a segment is used to extend another investigation.

## 13. Reproducible MVP protocol

Implement the fixture equations as a pure function. Store hidden case IDs separately from the candidate-generation input. Generate observation masks, including missing and conflicting observations, and use fixed seeds for any noisy extension. Give all groups the same fixture universe, probe permissions, cost schedule, and final adjudication criteria. Freeze the source assets before evaluation. Use held-out parameter combinations and a held-out topology variant to test transfer rather than memorization.

| Group | Configuration |
|---|---|
| E0 | Single-direction symptom lookup |
| E1 | Similarity retrieval with top-k candidates |
| E2 | Two-Ways candidate generation and passive qualification |
| E3 | E2 plus MTE-governed active support and provenance |
| E4 | E3 plus LLM-assisted active distillation |

Suggested initial scale: six fixture cases, four observation masks per case, and two probe budgets, yielding 48 trial configurations per group before held-out extensions. This is a design choice, not a sample-size justification. For E4, log model/version, prompts, outputs and tool costs; do not treat model assertions as independent observations. Use repeated runs for stochastic groups.

## 14. Metrics and result template

Measure true-hypothesis candidate recall, unique correct resolution rate, false unique attribution rate, unresolved rate, mean probe cost, qualification cost, evidence-root duplication, and durable reuse of diagnostic fragments on held-out tasks. For compound cases, score the full mechanism set rather than crediting only one component. Report denominators and separate ambiguous from identifiable cases. A correct abstention is not a wrong attribution.

| Group | Recall | Correct resolution | False attribution | Unresolved | Mean cost | Reuse |
|---|---|---|---|---|---|---|
| E0 | TBD | TBD | TBD | TBD | TBD | TBD |
| E1 | TBD | TBD | TBD | TBD | TBD | TBD |
| E2 | TBD | TBD | TBD | TBD | TBD | TBD |
| E3 | TBD | TBD | TBD | TBD | TBD | TBD |
| E4 | TBD | TBD | TBD | TBD | TBD | TBD |

Compare paired trial outcomes and report uncertainty when sample size permits. The worked calculations above are deterministic fixture expectations, not results of these comparisons.

## 15. Testable hypotheses

- H05-1: Two-Ways investigation increases true-hypothesis recall relative to single-direction lookup under matched budgets.
- H05-2: Explicit compound hypotheses reduce false unique attribution on masked-limitation cases.
- H05-3: Active support acquisition resolves more identifiable ambiguities per resource budget than passive retrieval alone.
- H05-4: Provenance auditing reduces duplicate evidence credit without suppressing useful cross-Perspective candidates.
- H05-5: LLM-assisted active distillation improves held-out diagnostic fragment reuse relative to E3, without increasing false admission beyond a preregistered tolerance.

Each hypothesis may fail. Predefine the effect size of interest, budget, tolerance and evaluation procedure before collecting comparative results.

## 16. MVP acceptance checks

| ID | Expected behavior |
|---|---|
| T01 | H0 yields nominal output 10 |
| T02 | Reported output 6 retains H1–H5 |
| T03 | q1=40 narrows that set to H1/H5 |
| T04 | q2=0 does not exclude H5 |
| T05 | Independent output 10 distinguishes H4 from H1–H3/H5 |
| T06 | Worker Delta predicts H1 output 9 |
| T07 | Worker Delta predicts H5 output 6 and q2=30 |
| T08 | Unknown observation does not exclude candidates |
| T09 | Contradictory observation produces a conflict or model residual |
| T10 | Duplicate evidence references are not counted twice |
| T11 | Forward and backward calls preserve Perspective bindings |
| T12 | Budget exhaustion produces unresolved status, not refutation |
| T13 | Unauthorized probe is excluded before execution |
| T14 | Candidate IIE cannot automatically enter qualified storage |
| T15 | Changed topology triggers applicability review |
| T16 | Recursive support requires explicit permission |

These are proposed acceptance checks. No implementation test execution is claimed.

## 17. Collective Learning Relay invitation

Readers can contribute examples from teaching, debugging, maintenance, science or everyday troubleshooting. Describe the observation, multiple possible explanations, and a discriminating check. Avoid identifying real individuals or sharing confidential records. A failed explanation can be as useful as a successful one.

```yaml
relay_id: participant-assigned
context: ''
observed_behavior: ''
candidate_subjects_or_mechanisms: []
forward_predictions: []
discriminating_observation: ''
observed_result: ''
reusable_intelligence_fragment: ''
excluded_or_unresolved_alternatives: []
evidence_status: anecdotal-or-measured
applicability_limits: []
```

The invitation is to contribute intelligence fragments and counterexamples, not merely final answers. Particularly valuable are cases where the most familiar explanation was wrong, two causes produced the same behavior, or a new Perspective revealed a low-cost observation.

## 18. Conclusion and related repository assets

Search from subject to behavior to discover consequences; search from behavior to subject to discover competing explanations. Let the two directions cooperate without treating them as inverses. Use active support to discriminate when passive evidence is insufficient, and retain uncertainty when the available evidence cannot resolve it.

This lab connects [NCII-009](../papers/NCII-009-Multi-Perspective-SOS-and-Relational-Inheritance.md), [SPEC-007](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md), [SPEC-008](../specs/SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md), [SPEC-009](../specs/SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md), and [SPEC-011](../specs/SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md). All proposed interfaces require integration against the existing SI policies. The synthetic model is intentionally limited; the value of the proposed method beyond this fixture remains a research question.
