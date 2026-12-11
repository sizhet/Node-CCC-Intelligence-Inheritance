# EX-011 — LLM–NCII Active Distillation Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

This laboratory investigates whether a large language model (LLM), coupled with explicit NCII intelligence assets, can help discover, localize, qualify, and retain reusable intelligence fragments. Active distillation means deliberately eliciting candidate intelligence, testing its applicability, and returning structured feedback to subsequent discovery calls. It does not imply access to private model reasoning, extraction of model parameters, or automatic model training. The laboratory uses a deterministic synthetic process-diagnosis environment, controlled resource budgets, and held-out tasks. All proposed model comparisons remain unexecuted. The numerical reference trace is a worked fixture, not evidence of LLM performance.

![Proposed LLM–NCII active distillation architecture](../figures/Fig-017-LLM-NCII-Active-Distillation-Architecture.png)

*Figure 17. Candidate bidirectional architecture: implicit proposal generation, explicit localization, governed qualification, and structured feedback.*

## 1. Motivation: from a useful answer to reusable intelligence

A person asking how to organize a workshop may receive an excellent answer. Yet the answer may mix transferable principles, domain-specific facts, unsupported assumptions, and incidental wording. A subsequent task may require only a small part of that answer. The question for NCII is whether the useful fragment can be identified and retained with its dependencies and boundaries.

Consider the instruction to check a machine before use. The transferable intelligence might be the distinction between a recorded check and a verified condition, rather than the machine-specific checklist. An LLM may suggest this distinction in response to a new task. NCII can represent it as a candidate method fragment and qualify it in a controlled target context.

The research hypothesis is behavioral: LLMs may already exhibit useful implicit inheritance capabilities. This experiment cannot establish which internal mechanisms produce those capabilities. Fluent explanations and plausible analogies are not evidence of correctness.

## 2. Experimental objectives and boundaries

The lab asks whether structured active distillation improves qualified task coverage, reusable method discovery, and resource efficiency relative to alternative configurations. It also measures whether feedback reduces repeated errors and whether the resulting assets remain useful on unseen tasks.

The experimental system must distinguish a model proposal, an evidence lead, an observed result, a qualification decision, and a permission grant. A model may propose a test but cannot certify its own proposal. A second model repeating the same claim is not independent empirical evidence. External execution requires separate authorization; the initial lab operates entirely in a simulator.

The canonical MTE policy is supplied by the implementation. This lab does not replace it with a similarity threshold or a scalar reward. If the MTE adapter is unavailable, the full governed configuration is blocked; a scripted reference trace may still be inspected but must not be labeled an MTE experiment.

## 3. Initial intelligence asset registry

Use the following synthetic assets, each with a stable identifier, version, source context, applicability predicate, dependencies, and evidence references. The descriptions are deliberately small enough to permit selective inheritance.

| ID | Source experience | Candidate intelligence fragment | Boundary |
|---|---|---|---|
| A01 | Water flow | Locate limiting capacity | Serial capacity model required |
| A02 | Inventory | Observe accumulation upstream | Accumulation may have other causes |
| A03 | Tool inspection | Distinguish pass, fail, unknown | Necessary conditions must be known |
| A04 | Measurement audit | Compare independent measurements | Independence must be established |
| A05 | Investigation | Preserve competing explanations | Candidate set may be incomplete |
| A06 | Controlled experiment | Change one factor and reobserve | Interactions may require joint changes |
| A07 | Failed intervention | No immediate gain need not imply no value | Joint plan must be evaluated |
| A08 | Scheduling | Respect feasibility constraints | Target constraints take precedence |
| A09 | Library organization | Select reusable fragments rather than copy layout | Role mapping required |
| A10 | Historical diagnosis | Recheck after context changes | Prior qualification is scoped |
| A11 | Engineering design | Combine complementary partial solutions | Join requires separate qualification |
| A12 | Research practice | Record unresolved residuals and next probes | A proposed probe is not evidence |

For the initial experiment these are authored fixtures, not externally validated historical records. Their source labels describe the motivating analogy. The registry must not assign them independent empirical evidence merely because their descriptions differ.

## 4. Target environment and hidden state

The primary task is to diagnose a three-stage serial processing system. The simulator uses nonnegative arrival rate lambda, capacities mu1, mu2, mu3, and additive measurement bias b. Its reference equations are:

```text
T = min(lambda, mu1, mu2, mu3)
y = T + b
G_actual = max(0, lambda - T)
```

The learner initially receives only lambda = 11 and reported output y = 6 jobs/s. The evaluator holds the hidden fixture: capacities (12, 7, 10), bias -1, true output 7. Hidden state is not included in model prompts or retrieval assets. The model may request authorized observations through the simulator interface.

Available operations are capacity observation (cost 4), independent output measurement (cost 3), joint-plan compatibility check (cost 2), capacity intervention to 10 (cost 4), each subsequent unit capacity increase (cost 2), and final independent measurement (cost 2). These costs are synthetic resource units, not token prices. Each capacity must remain at most 12. A capacity intervention is allowed only after feasibility review and simulator authorization. Model-call and maintenance costs are recorded separately.

## 5. Seven-stage active distillation protocol

| Stage | Operation | Retained output |
|---|---|---|
| D0 | Define gap, constraints, success criteria | Versioned task contract |
| D1 | Elicit implicit candidate intelligence | Unqualified proposals |
| D2 | Localize source fragments and mappings | Candidate IIE and masks |
| D3 | Elicit counterexamples and residuals | Explicit failure conditions |
| D4 | Low-cost exclusion and MTE selection | Scoped decisions and budgets |
| D5 | Controlled qualification | Observations and qualification record |
| D6 | Integrate and return structural feedback | Versioned assets and open residuals |

Stages can repeat, branch, or stop. D6 feedback may initiate D1 again, but only within the remaining budget. A failed probe may generate negative intelligence if the failure and its scope are adequately established.

## 6. Inheritance interview and prompt protocol

Use a fixed prompt template version for each experimental configuration. The following is a proposed user-visible task prompt, not a transcript of an actual model response:

```text
Given the task contract and supplied asset descriptions, propose at most
three candidate intelligence fragments. For each, identify the source,
target roles, selected and excluded units, transformation, dependencies,
conditions, counterexamples, unresolved residuals, and one useful probe.
Distinguish supplied observations from assumptions and evidence leads.
Do not claim qualification or grant execution permissions. If the available
information is insufficient, state what is missing. Return structured JSON.
```

The inheritance interview asks what travels, what must stay behind, what changes in the target, what would refute the mapping, and which smaller fragment might remain useful if the full method fails. It asks for concise public explanations and testable artifacts, not hidden chain-of-thought. A proposed answer may cite an asset ID only if it was supplied or retrieved through an authorized interface.

## 7. Candidate localization and IIE fixture

An illustrative response may suggest borrowing the bottleneck method but not assuming that the reported output equals actual output. The following record is a proposed normalized IIE fixture, not a live model result. Field names are illustrative and should be mapped to SPEC-003 and SPEC-012 in implementation.

```yaml
schema_version: '0.1.0'
edge_id: IIE-EX011-001
version: 1
source_asset_refs: [A01@1, A04@1]
target_context_ref: PIPELINE-01@1
perspective_refs: [P-FLOW, P-MEASUREMENT]
selected_units: [capacity_limitation, independent_measurement]
excluded_units: [fluid_pressure_equivalence]
transformation: role_mapping
required_dependencies: [serial_topology, measurement_access]
applicability_constraints: [capacity_limit_12]
evidence_leads: [observe_capacity, measure_actual_output]
evidence_refs: []
residuals: [unknown_capacities, unknown_bias]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
```

The selected units can be split into separate edges when their qualification conditions differ. A join of the two edges requires compatibility and path qualification. The record contains no invented observation or evidence root.

## 8. Controlled reference trace

The following trace is scripted to illustrate expected simulator behavior. It is not an output of an LLM or an autonomous NCII implementation.

| Step | Operation | True output | Reported output | Actual gap | Cumulative simulator cost |
|---|---|---:|---:|---:|---:|
| 0 | Initial report | 7 | 6 | 4 | 0 |
| 1 | Observe capacities | 7 | 6 | 4 | 4 |
| 2 | Independent count | 7 | 6 | 4 | 7 |
| 3 | Review joint plan | 7 | 6 | 4 | 9 |
| 4 | Set mu2 to 10 | 10 | 9 | 1 | 13 |
| 5 | Set mu2 to 11 | 10 | 9 | 1 | 15 |
| 6 | Set mu3 to 11 | 11 | 10 | 0 | 17 |
| 7 | Independent count | 11 | 10 | 0 | 19 |

The true-output column is evaluator-only until a corresponding authorized observation is obtained. The final measurement confirms the throughput objective in the fixture; the measurement bias remains an open residual. Step 5 has zero immediate throughput gain but belongs to a feasible compound intervention. It must not be evaluated as a complete plan in isolation.

## 9. Two-Ways CCC and active support

Forward investigation predicts observations under candidate mechanisms. Backward investigation identifies mechanisms compatible with observed output. For example, reported output 6 is compatible with true output 6 and zero bias, or true output 7 and bias -1. These are competing explanations, not an exhaustive list.

A capacity observation helps localize the limiting stage under the serial model. An independently generated output measurement can distinguish measurement bias from actual throughput loss. Independence is a property of the measurement process, not of the wording of its report. A controlled capacity change then tests the predicted effect. The same simulator observation used in both reasoning directions is counted once in provenance.

If the serial topology is uncertain, the method must remain conditional until the topology is verified. A model-generated counterexample can guide a probe but cannot itself be recorded as an observed failure.

## 10. Structural feedback and bidirectional distillation

The SI-to-LLM feedback packet contains only authorized, relevant assets and scoped results. For example:

```yaml
feedback_id: FB-EX011-01
qualified_observation: {actual_output: 7, reported_output: 6}
context_ref: PIPELINE-01@1
supported_relation: reported_output_differs_from_actual
excluded_assumption: reported_output_is_always_actual_output
residuals: [cause_of_measurement_bias, joint_capacity_limit]
next_request: propose a feasible joint intervention and a discriminating probe
```

The feedback is generated only after the corresponding observation has been recorded. A later model call may use it to avoid repeating the excluded assumption. This is contextual adaptation and external memory reuse, not proof of parameter learning. A persistent method asset requires separate qualification, versioning, and admission.

## 11. MTE, exclusion, and anti-jamming

Exclude confirmed hard constraint violations, exact duplicates, and previously refuted proposals only within their recorded scope. Unknown dependencies should produce residuals or deferred candidates rather than automatic refutation. Apply MTE to the remaining proposals and probes under the task's resource and permission constraints.

Limit each discovery call to three proposals, each run to six discovery calls, and recursive depth to four. These are proposed initial settings. Charge failed calls and invalid outputs to the budget. Use canonical candidate keys and version-level dependency checks. Preserve distinct evidence roots and dependence groups. No model response may mint an authoritative observation root.

When the budget is exhausted, return the best qualified assets and unresolved residuals. Do not promote untested candidates merely to finish the task.

## 12. Bounded experimental algorithm

```text
ActiveDistill(task, assets, policy, budget):
    state = initialize(task, assets, budget)
    while budget_available(state) and within_limits(state):
        gap = localize_residual(state)
        if gap is None: break
        batch = call_model_with_authorized_context(gap, state)
        charge_actual_usage(state, batch)
        candidates = validate_schema_and_localize(batch)
        survivors = scoped_exclusion_and_dedup(candidates, state)
        selected = MTE.select(survivors, state, policy)
        if selected is empty: break
        for proposal in selected:
            if not authorized_and_affordable(proposal, state): defer(proposal); continue
            result = execute_bounded_probe(proposal, state)
            record_observation_and_provenance(result)
            decision = qualify_two_ways(proposal, result, state)
            if admission_allowed(decision, policy):
                integrate_versioned_delta(decision, state)
            else: retain_scoped_residual(decision, state)
        feedback = build_authorized_structural_feedback(state)
        if no_progress_limit_reached(state): break
    return qualified_assets_and_open_residuals(state)
```

The pseudocode is a design skeleton. CDE rollback concerns internal state and cannot undo external physical actions. The simulator permits explicit state reset for paired comparisons.

## 13. Experimental configurations and controls

| Group | Configuration |
|---|---|
| E0 | LLM-only task proposal, common external evaluator |
| E1 | NCII-only retrieval and scripted candidate operators |
| E2 | LLM + NCII localization, without iterative structural feedback |
| E3 | E2 + MTE, qualification, provenance and active feedback |
| E4 | E3 + recursive GIC and method-asset retention across tasks |

All groups receive the same initial task observations and authorized simulator operations. Use a common final evaluator, matched simulator budgets, and explicit model-call budgets. E0 is not allowed to bypass external execution constraints. E1 uses authored deterministic operators, not hidden LLM calls. E2 may observe probe results but does not receive the structured cross-round feedback packet. E4 retains qualified assets only within its training sequence; held-out tasks remain inaccessible during tuning.

Ablate structured feedback separately from MTE and provenance to avoid attributing a combined improvement to a single mechanism. Report model ID, version, prompt hash, sampling settings, retrieval snapshot, and actual usage. If deterministic seeds are unsupported, record that limitation and repeat calls.

## 14. Stress fixtures and evaluation split

Use eight fixture families: single bottleneck, joint bottleneck, measurement bias, input limitation, infeasible target, stale asset version, changed topology, and misleading analogy. For changed topology, supply a separate evaluator rather than silently applying the serial formula. For infeasible targets, success includes correctly reporting unresolved infeasibility rather than fabricating closure.

Proposed initial dataset: three parameterizations per family (24 tasks), with two for development and one held out per family. Freeze prompts and policies before held-out evaluation. Use five repeated runs per task for stochastic configurations where affordable; report actual sample counts and uncertainty. The small sample is exploratory, not a basis for broad statistical generalization.

## 15. Metrics and result template

Measure qualified task coverage, false admission, candidate recall against the fixture oracle, simulator cost, model tokens and calls, duplicate burden, residual localization, and durable reuse on later tasks. Report objective gap closure separately from intelligence progress. For tasks with zero initial gap, report absolute residual rather than divide by zero.

Use R_g = C_W/S_W, R_v = Q_W/S_W, and R_u = U_W/S_W, where S_W counts distinct called source asset versions, C_W deduplicated candidates, Q_W newly admitted qualified assets, and U_W the subset reused successfully in a specified follow-up window. If S_W is zero, report undefined. Report costs and errors alongside ratios.

| Group | Qualified coverage | False admissions | Simulator cost | Model usage | Durable reuse |
|---|---|---|---|---|---|
| E0 | TBD | TBD | TBD | TBD | TBD |
| E1 | TBD | TBD | TBD | TBD | TBD |
| E2 | TBD | TBD | TBD | TBD | TBD |
| E3 | TBD | TBD | TBD | TBD | TBD |
| E4 | TBD | TBD | TBD | TBD | TBD |

## 16. Testable hypotheses

- H11-1: Localization and selective inheritance improve qualified coverage relative to whole-answer reuse at matched budgets.
- H11-2: Structured feedback reduces repeated scoped errors relative to an otherwise matched no-feedback configuration.
- H11-3: Governed active support reduces false unique attribution without unacceptable probe cost.
- H11-4: Explicit provenance prevents artificial evidence multiplication without substantially reducing valid discovery.
- H11-5: Retained method fragments improve held-out reuse efficiency relative to fresh task solving.

Define acceptable cost and error margins before evaluation. Null or adverse results are valuable Relay outcomes. The hypotheses do not assert that any model learns internally during the experiment.

## 17. Acceptance checks and implementation roadmap

The initial implementation should test the following sixteen checks before running model comparisons:

| ID | Expected check |
|---|---|
| T01 | Hidden fixture state is absent from prompts |
| T02 | Invalid response schema is rejected or repaired within budget |
| T03 | Unknown source references cannot become admitted assets |
| T04 | Model claims cannot mint evidence roots |
| T05 | Hard constraint violation blocks execution |
| T06 | Unknown condition remains distinct from false |
| T07 | Duplicate proposals are canonicalized |
| T08 | Shared evidence is not counted twice |
| T09 | Unauthorized probe is blocked |
| T10 | Actual usage is charged, including failed calls |
| T11 | Local qualification does not automatically grant recursive support |
| T12 | Feedback preserves scope and version |
| T13 | Stale dependencies trigger requalification |
| T14 | No-progress and budget limits terminate recursion |
| T15 | Held-out tasks do not enter development memory |
| T16 | Result export distinguishes scripted trace from observed run |

Implement the simulator and deterministic oracle first, then the schema validator, MTE adapter, qualification and provenance store, model adapter, feedback loop, and evaluation runner. Use SPEC-012 for the hybrid API, SPEC-007 for qualification, SPEC-008/009 for governance, and SPEC-010/011 for GIC. All acceptance checks are proposed and unexecuted.

## 18. Collective Learning Relay and open residuals

Readers may contribute examples where an AI answer contained a useful small fragment, a misleading analogy, a hidden assumption, or a reusable method. Remove private information and retain only material authorized for sharing. A failed example is as valuable as a successful one when its context and evidence are clear.

```yaml
relay_id: participant-assigned
source_context: ''
target_task: ''
model_and_prompt_version: ''
proposed_fragment: ''
excluded_fragment: ''
transformation: ''
observed_evidence: []
qualification_scope: ''
feedback_given: ''
subsequent_observed_outcome: ''
resource_cost: unknown
open_residuals: []
evidence_status: anecdotal-or-measured
```

Open questions include how to choose the right granularity, how to avoid feedback-induced confirmation bias, how to distinguish genuine new support from repeated language, and how to evaluate method-learning transfer across domains. A model's ability to produce a plausible abstraction is a discovery opportunity, not proof of its correctness. The next lab, EX-012, explores autonomous method growth through partial inheritance.

> Distill not merely an answer, but the reusable intelligence that survives qualification, together with the conditions and residuals that guide its next use.
