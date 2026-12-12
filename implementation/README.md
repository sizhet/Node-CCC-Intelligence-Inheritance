# NCII — Implementation Guide

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | December 2026

**Status:** Proposed implementation architecture and bottom-up validation plan. This document does not certify an existing executable implementation or benchmark result.

## 1. Purpose

The implementation program translates NCII research propositions into inspectable computational operations. Begin with small, versioned intelligence assets, inherit selected fragments under explicit conditions, and qualify the resulting candidates before admitting them into reusable intelligence structures. Only then investigate whether qualified intelligence can support further growth across gaps.

The first implementation should be deterministic, inexpensive to reproduce, and independent of an LLM. Language models may subsequently provide candidate discovery, transformation proposals and active distillation, without becoming the sole authority for qualification.

See the [research overview](../papers/NCII-001-Node-CCC-Intelligence-Inheritance-Overview.md), [repository contents](../CONTENTS.md), and [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

![NCII integrated architecture](../figures/Fig-018-NCII-Integrated-Growing-Method-Intelligence.png)

*Figure 18. Proposed integrated architecture; not an implementation or performance certificate. The specifications govern operational semantics.*

## 2. Engineering principles

- Open generation, controlled admission: a weak-evidence candidate is not a qualified result.
- Similarity and directional inheritability are separate computations.
- Preserve source versions, applicability, dependencies, evidence roots and residuals.
- Apply inexpensive, scoped exclusions before expensive probes; retain uncertain candidates as deferred rather than refuted.
- Use MTE selection to allocate bounded investigation resources; do not equate a heuristic score with a probability of correctness.
- Keep qualification outcomes, lifecycle states and permissions separate.
- Permit scoped reuse without automatically granting execution or recursive-support authority.
- Support revision, branching, invalidation and rollback through versioned updates compatible with CDE.
- Measure retained, useful intelligence rather than raw candidate counts.

## 3. Proposed implementation layout

The following is a target layout, not an inventory of existing source files.

```text
implementation/
  README.md
  schemas/              # Versioned asset, edge, evidence and GIC contracts
  core/
    assets/             # Asset registry and dependency closure
    inheritance/        # Masks, transformations, candidate generation
    organization/       # Differential trees and weak networks
    qualification/      # Two-Ways CCC, probes and scoped decisions
    governance/         # Exclusion, MTE, budgets, anti-jamming
    cantilever/         # Gap, frontier, segment and support management
    learning/           # Method retention and revision
    adapters/           # Optional LLM and external tools
  fixtures/             # Synthetic, versioned reference tasks
  evaluators/           # Isolated oracle and scoring logic
  experiments/          # Baselines, ablations and experiment manifests
  tests/                # Unit, invariant, integration and regression tests
  runs/                 # Reproducible run manifests and results
```

A practical initial stack is Python, JSON/JSON Schema and SQLite. These are recommendations rather than required dependencies. A graph database, vector index or distributed execution layer should be introduced only when a measured workload justifies it. Keep storage interfaces independent of the inheritance algorithms.

## 4. Minimum data contracts

Use the detailed specifications as the normative design reference. The following table summarizes responsibilities, not replacement schemas.

| Object | Required responsibilities | Reference |
|---|---|---|
| IntelligenceAsset | Identity/version, payload, source nodes, perspective, dependencies, applicability, evidence, permissions and residuals | [SPEC-001](../specs/SPEC-001-Node-CCC-Inheritable-Intelligence-Assets.md) |
| Inheritance request | Source and target versions, selected assets, mask, transform, perspective, context and intended use | [SPEC-002](../specs/SPEC-002-Weak-Evidence-and-Inheritability-Scoring.md) |
| Intelligence Inheritance Edge (IIE) | Directed candidate relation, provenance, constraints, qualification and lifecycle | [SPEC-003](../specs/SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md) |
| Mask and transformation | Include, Exclude, Conditional and Undecided selections; dependency closure and transformation contracts | [SPEC-004](../specs/SPEC-004-Partial-Inheritance-Masks-and-Transformation-Operators.md) |
| Evidence record | Root identity, acquisition context, dependencies, scope and uncertainty | [SPEC-009](../specs/SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md) |
| Growing Intelligence Cantilever (GIC) | Gap, Anchor, Frontier, Segment, Support, Residual, version and budget | [SPEC-010](../specs/SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md) |

The IIE lifecycle includes Proposed, Excluded, Deferred, Selected, Probing, Qualified, Integrated, Branched, Invalidated and Archived. Transitions must follow the relevant contract; this list is not a mandatory linear sequence. Qualification outcomes include Supported, Refuted, Inconclusive, Conflicted and NotApplicable. A Supported outcome is scoped to the tested use and does not by itself authorize recursive support.

## 5. Core computational loop

```text
inherit_and_qualify(request, budget):
    validate_contracts_and_versions(request)
    candidates = generate_bounded_candidates(request)
    candidates = resolve_masks_and_dependencies(candidates)
    survivors, excluded, deferred = low_cost_screen(candidates)
    survivors = deduplicate_and_audit_provenance(survivors)
    selected = select_with_MTE(survivors, budget)
    for candidate in selected:
        evidence = execute_authorized_probes(candidate, remaining_budget)
        decision = qualify(candidate, evidence, intended_use)
        record_decision_and_residuals(candidate, decision)
        if decision.supports_scoped_admission:
            integrate_versioned_asset(candidate, decision)
    return admitted_assets, exclusions, deferred_candidates, residuals
```

This is conceptual pseudocode, not an executable API. Every stage must account for its cost, and generation itself must be bounded. Unknown conditions remain unknown. The probe runner must enforce permissions and resource limits before any external action.

A candidate score may use the illustrative rubric in SPEC-002: Q = clip(0.30 S + 0.40 R + 0.30 E - 0.50 C - 0.20 D, 0, 1), where S is similarity, R structural alignment, E historical evidence, C conflict and D transformation cost or distortion. These weights are illustrative, not calibrated. Hard constraints are separate gates; missing features require explicit uncertainty handling. MTE selection and qualification are not replaced by this score.

## 6. Bottom-up MVP stages

| Stage | Deliverable | Minimum acceptance condition |
|---|---|---|
| MVP-0 | Asset, version, evidence and permission registry | Round-trip serialization, dependency checks and root-preserving provenance pass deterministic tests |
| MVP-1 | Partial and directional inheritance | Masks, transformations and scoped qualification distinguish similarity from inheritability on reference fixtures |
| MVP-2 | Multi-directional organization | Six differential-tree directions and weak-network operations are supported without forcing every relation into a tree |
| MVP-3 | MTE and anti-jamming | Scoped exclusions, deduplication, budget enforcement, backpressure and evidence-cycle checks are reproducible |
| MVP-4 | GIC extension and active support | Qualified segments can extend a frontier only with explicit support permission; rollback and support loss are handled |
| MVP-5 | Hybrid method and method-learning intelligence | Frozen retained methods are evaluated on unseen tasks under matched budgets; LLM proposals remain externally qualified |

These are engineering acceptance gates, not claims that the research hypotheses have been confirmed. A stage may be implemented in parallel where its dependencies are available.

### MVP-0 to MVP-1: the first runnable slice

Start with a small set of synthetic assets containing reusable features, constraints, method fragments and negative intelligence. Implement one identity transform and one parameterized transform, dependency closure, a scoped exclusion rule and a deterministic evaluator. Record candidate generation, rejection, admission and reuse separately. Use [EX-007](../examples/EX-007-Similarity-versus-Inheritability-Delta-Lab.md) to test the separation of similarity and inheritability.

### MVP-2 to MVP-3: organization and governance

Implement upstream, downstream, sibling, cross-branch, cross-level and structural-pattern retrieval. Distinguish traversal direction from inheritance direction. A weak inheritance network may propose a parent or organizational revision, but membership requires separate qualification. Retain valid non-tree relations.

Use [SPEC-005](../specs/SPEC-005-Differential-Tree-Inheritance-Operations.md), [SPEC-006](../specs/SPEC-006-Weak-Inheritance-Network-and-Tree-Growth.md), [SPEC-007](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md), [SPEC-008](../specs/SPEC-008-MTE-Selection-and-Low-Cost-Exclusion.md) and SPEC-009. Forward and backward investigations are complementary; they are not automatically logical inverses or independent evidence sources.

For a version-level derivation graph, reject circular derivation and compute each derived record's roots as the union of direct roots and parent roots. Conceptual graph cycles may be legitimate. Distinct roots are not necessarily statistically independent.

### MVP-4: growing intelligence cantilevers

![Growing intelligence cantilever](../figures/Fig-013-Weak-Evidence-and-Gaps-Cantilever-Engineering.png)

*Figure 13. Conceptual gap-extension model; recursive support is conditional.*

Use [SPEC-011](../specs/SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md) to implement frontier localization, candidate extension, active support acquisition and rollback. Track objective progress, intelligence progress and recursive-support progress separately. An observation may improve knowledge without immediately improving the objective. A locally successful segment may still be unsuitable as a new anchor.

```text
grow_frontier(gic, budget):
    while budget.remaining and gic.has_pursuable_gap:
        frontier = localize_frontier(gic)
        proposals = propose_bounded_extensions(frontier)
        selected = screen_and_select(proposals, budget)
        if not selected: break
        support = acquire_authorized_support(selected, budget)
        decision = qualify_join_and_extension(selected, support)
        update_residuals(gic, decision)
        if decision.grants_recursive_support:
            commit_versioned_extension(gic, decision)
        else:
            retain_scoped_result_or_defer(gic, decision)
        if stopping_rule_met(gic, budget): break
    return gic
```

Stopping rules include exhausted budgets, no viable candidates, unresolved hard constraints, excessive uncertainty, insufficient support, or low expected pursuit value. A gap may be deferred, bypassed or relayed. Use numerical distortion propagation only when a justified metric and local error bounds exist; otherwise retain explicit semantic residuals.

### MVP-5: hybrid learning

Implement [SPEC-012](../specs/SPEC-012-LLM-NCII-Hybrid-and-Active-Distillation-API.md) behind an optional adapter. Require structured proposals, explicit assumptions, source references, transformation descriptions and probe suggestions. Treat model outputs as untrusted candidates, not evidence certificates. Prevent prompt injection, unauthorized execution and disclosure of sensitive data. No hidden chain-of-thought access or model parameter updates are required.

Retain qualified methods and, separately, qualified strategies for discovering or testing methods. Evaluate each on unseen task families. External memory growth must not be reported as model-weight learning.

## 7. First reference experiments

| Lab | Engineering focus |
|---|---|
| [EX-007](../examples/EX-007-Similarity-versus-Inheritability-Delta-Lab.md) | Directional inheritability versus similarity |
| [EX-008](../examples/EX-008-MTE-Exclusion-and-Learning-Jam-Stress-Lab.md) | Screening cost, queue pressure and evidence cycles |
| [EX-009](../examples/EX-009-Growing-Intelligence-Cantilever-Lab.md) | Sequential gap extension |
| [EX-010](../examples/EX-010-Multi-Source-Cantilever-and-Active-Support-Lab.md) | Independent observation and complementary support |
| [EX-011](../examples/EX-011-LLM-NCII-Active-Distillation-Lab.md) | Governed LLM proposal generation |
| [EX-012](../examples/EX-012-Autonomous-Method-Growth-through-Partial-Inheritance-Lab.md) | Retention and held-out method learning |

For EX-009, the synthetic throughput model is T = min(demand, c1, c2, c3). With demand 11 and capacities [12, 7, 10], throughput is 7. Observing the bottleneck does not change throughput. Raising stage 2 to 10 produces throughput 10; raising it again to 11 alone leaves throughput 10; raising stage 3 to 11 then produces throughput 11. The reference trace illustrates shifting bottlenecks and different forms of progress. It is not a measured NCII advantage.

## 8. Comparative validation and metrics

Follow the [hypothesis registry](../research/TESTABLE-HYPOTHESES.md) and [baseline design](../research/BASELINES-AND-RELATED-WORK.md).

| Group | Proposed comparison |
|---|---|
| G0 | Strict reasoning / whole-method reuse |
| G1 | Similarity-based retrieval and reuse |
| G2 | Partial and multi-directional inheritance |
| G3 | G2 with MTE and anti-jamming |
| G4 | G3 with GIC and active support |
| G5 | LLM-only baseline with matched permitted tools and budgets |
| G6 | Governed LLM–NCII hybrid |

Include strong domain planning, structural analogy and adaptive case-based baselines where relevant. Use ablations to isolate contributions. Freeze evaluator rules and held-out task families before testing. Match information access, cost budgets and task constraints; record random seeds and model versions where applicable.

Measure qualified coverage, false admission, false exclusion, generation and qualification cost, queue pressure, duplicate rate, provenance violations, gap resolution, qualified extension depth, support acquisition cost, rollback frequency and held-out reuse. Report uncertainty and failure cases, not only averages.

For a window W, let S_W be distinct eligible source asset versions, C_W deduplicated candidates, Q_W newly admitted qualified assets and U_W the subset reused in a defined follow-up window. Candidate, qualified and durable proliferation ratios are C_W/S_W, Q_W/S_W and U_W/S_W respectively. Report undefined ratios when the denominator is zero. Track total generation, qualification and maintenance cost alongside retained value. Raw proliferation is not effective intelligence growth.

## 9. Reproducibility and safety gates

Each run should record a manifest containing fixture version, code revision, baseline, configuration, seed, resource limits, evidence roots, candidate and decision logs, metric definitions and result paths. Separate evaluator-only data from the candidate generator. Never preload holdout answers into retained methods or prompts.

Minimum invariant tests:

- An excluded hard-constraint candidate cannot be admitted by a high heuristic score.
- A deferred candidate is not recorded as refuted.
- Dependency closure cannot silently include an explicitly forbidden asset.
- Repeated transmission of one evidence root does not create independent evidence.
- Source invalidation identifies affected downstream assets for requalification.
- A scoped reuse permission does not imply execution or recursive-support permission.
- A failed extension preserves the previous valid state and its provenance.
- Budgets include unsuccessful probes, candidate generation and maintenance.
- External tools cannot be invoked without explicit authorization.

A reproducible failure of any required invariant blocks the relevant engineering acceptance gate, even if average benchmark performance is favorable.

## 10. Implementation relay

Contributors need not implement the entire architecture. Useful first contributions include a schema validator, a deterministic transformation operator, a provenance-cycle test, a small differential-tree fixture, a bounded selection policy, a cantilever rollback test or an independent baseline.

Document each contribution with its scope, assumptions, inputs, outputs, evidence, limitations and reproduction instructions. Preserve negative results and counterexamples. Consult the [primitive registry](../research/INHERITANCE-PRIMITIVES-REGISTRY.md), [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) and [relay invitation](../RELAY-INVITATION.md).

No installation or execution command is advertised until the corresponding code, dependencies and tests actually exist. Future implementation releases should add verified setup instructions and runnable commands here.

## 11. Closing principle

The first useful NCII implementation need not be a large intelligence system. It needs a small, trustworthy inheritance loop whose decisions can be inspected, challenged, reproduced and revised. A qualified loop can itself become an intelligence asset for subsequent method learning.

**Build a small inheritance operation. Qualify it. Preserve its residuals. Discover whether it can support the next extension.**
