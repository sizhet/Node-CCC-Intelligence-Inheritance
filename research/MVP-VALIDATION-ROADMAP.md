# MVP Validation Roadmap

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Research Roadmap | December 2026

## 1. Purpose and evidence boundary

This roadmap translates the NCII research propositions into a sequence of executable, bounded experiments. Its purpose is not to demonstrate a predetermined superiority of Structural Intelligence (SI), but to determine when selective inheritance of incomplete intelligence improves problem solving, organization, frontier exploration and durable method learning.

![Integrated growing method intelligence](../figures/Fig-018-NCII-Integrated-Growing-Method-Intelligence.png)

*Figure 18. Proposed integrated architecture; the roadmap tests its components before testing the complete loop.*

The initial release documents designs, analytical relations and synthetic reference fixtures. It does not report an implemented end-to-end system, comparative benchmark results or independent confirmation. All milestones below are planned. A milestone may pass its implementation gate while failing to support its associated research hypothesis. Negative results remain publishable research assets.

Read this document with [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), and the [implementation entry point](../implementation/README.md).

## 2. Engineering strategy: small executable loops

The first implementation should use an inspectable local simulator, versioned JSON records, deterministic transformations and a bounded candidate queue. Python and SQLite are suggested implementation choices, not architectural requirements. An LLM is unnecessary for the first four stages. A simple reference implementation is preferable to a distributed infrastructure that obscures the contribution of the inheritance mechanism.

Each increment follows the same controlled Delta protocol:

1. Freeze the task, source assets, evaluator, permissions, budget and baseline.
2. Introduce one mechanism or an explicitly declared bundle of mechanisms.
3. Execute the same task instances with matched resource limits.
4. Record candidate generation, exclusions, selections, probes, admission and residuals.
5. Compare task outcomes, costs and failure modes; preserve counterexamples.
6. Admit reusable intelligence only within its qualified scope; independently authorize recursive support.

An engineering invariant is not a statistical hypothesis. A forbidden execution, fabricated evidence root or unauthorized recursive support is a correctness failure even if average task performance improves.

## 3. Roadmap and dependencies

| Stage | Deliverable | Hypotheses | Open residuals | Dependency |
|---|---|---|---|---|
| MVP-0 | Versioned asset and evidence substrate | H07 infrastructure | OR-002, OR-004, OR-010 | None |
| MVP-1 | Selective inheritance and scoped qualification | H01–H02 | OR-001, OR-003, OR-005 | MVP-0 |
| MVP-2 | Multi-directional, no-tree and multi-perspective organization | H03–H05 | OR-006–008 | MVP-1 |
| MVP-3 | MTE selection and sustainable candidate governance | H06–H07 | OR-009–011 | MVP-1; MVP-2 for expanded candidate pool |
| MVP-4 | Recursive Growing Intelligence Cantilever (GIC) | H08–H10 | OR-012–015 | MVP-2 and MVP-3 |
| MVP-5 | Governed LLM hybrid and durable method learning | H11–H12 | OR-016–018 | MVP-4 |

The stage order is a dependency plan, not a calendar commitment. Independent contributors may work on later-stage simulators or counterexamples before earlier integration is complete. Integration gates still apply.

## 4. MVP-0 — Intelligence assets and evidence infrastructure

**Objective:** establish the minimum substrate on which inheritance can be inspected, reproduced and reversed.

**Inputs:** ten asset kinds from SPEC-001, versioned source and target nodes, Perspective identifiers, explicit dependency graphs, evidence roots, scope and permissions.

**Implementation:** define immutable asset versions, Intelligence Inheritance Edge (IIE) records, masks, transformation descriptors and lifecycle events. Implement dependency closure, canonical identity, evidence-root union and derivation-cycle detection. Separate conceptual graph cycles from version-level derivation cycles. Preserve evidence dependence groups; distinct identifiers do not imply independent observations.

**Minimum executable loop:** load a source asset, propose a masked inheritance edge, detect a missing dependency, reject or repair the proposal, append a scoped qualification record, and replay the state from the event log. No executable permission is implied by qualification.

**Fixtures:** duplicate asset versions; missing dependencies; source revision; an attempted A@1 → B@1 → C@1 → A@2 evidence amplification; a forbidden derivation cycle; a valid conceptual cycle; a rollback with downstream dependents.

**Gate:** deterministic replay yields identical semantic state; missing dependencies block admission; repeated evidence does not increase independent support; source revision marks affected qualifications stale; rollback preserves audit history. All mandatory invariant tests must pass.

**Assets:** SPEC-001, SPEC-003, SPEC-004, SPEC-009; EX-008. H07 remains untested as a comparative claim until MVP-3.

## 5. MVP-1 — Partial inheritance and directional inheritability

**Objective:** test whether useful fragments can be recovered when whole-method transfer fails.

Implement Include, Exclude, Conditional and Undecided masks, dependency closure and a small subset of deterministic transformations (identity, role mapping, parameterization, specialization and composition). Preserve source and target scopes. Candidate generation must not grant qualification.

Use the fourteen proposed NCII primitives as a registry, initially implementing comparison, borrowing, imitation, generalization and negative transfer. Extend only when the existing cases reveal a meaningful residual.

Separate similarity S from directional inheritability I. The illustrative SPEC-002 scoring model is a candidate-ranking heuristic, not a probability of correctness. Missing evidence remains unknown; hard constraints are evaluated outside the score. Compare similarity-only ranking with a scoped inheritability ranker on the same candidate pool.

**Fixtures:** everyday borrowing, selective imitation, incompatible high-similarity sources, low-similarity but structurally useful sources, asymmetric transfer and a negative example with a narrow refutation scope.

**Comparisons:** G0 strict whole-method transfer; G1 similarity retrieval; partial inheritance with the same retrieval budget. Add an oracle fragment-selection condition only as an explicitly labeled diagnostic upper bound, never as a deployable baseline.

**Gate:** at least one reproducible partial-transfer case and one counterexample to naive similarity ranking; no dependency or scope violations. Report H01 coverage and H02 false-inheritance rate with paired task outcomes and costs. A lack of improvement does not block publication of the reference implementation.

**Assets:** SPEC-001–004; EX-001–003, EX-007; OR-001, OR-003, OR-005.

## 6. MVP-2 — Multi-directional and growing organization

**Objective:** determine whether organization increases access to inheritable intelligence and whether repeated qualified inheritance can propose useful new organization.

Implement six differential-tree operations: upstream, downstream, sibling, cross-branch, cross-level and structural-pattern inheritance. Distinguish traversal direction from inheritance direction. Include a no-tree weak inheritance network with candidate parent synthesis and reversible organization revision. Do not force every useful relation into a tree.

Introduce explicit Perspective contracts and Two-Ways CCC qualification. Forward and backward investigations may yield complementary candidate sets; neither is automatically the logical inverse of the other. Reconcile conflicts without counting correlated evidence twice.

**Fixtures:** EX-004 directional retrieval; EX-005 subject–behavior ambiguity; EX-006 weak network to candidate parent; adversarial cases where shared features conceal incompatible constraints or where a tree would erase useful cross-links.

**Comparisons:** fixed-tree versus multi-directional retrieval; fixed graph versus candidate organization; single-Perspective versus multi-Perspective investigation. Match candidate and probe budgets. Measure H03 retrieval coverage, H04 held-out organizational utility and H05 ambiguity reduction, with false admission and organization-maintenance costs as guardrails.

**Gate:** all six traversal operations have executable reference tests; candidate parents are not promoted solely by similarity; conflicting perspectives remain inspectable; organizational changes can be reversed without losing original relations.

**Assets:** SPEC-005–007; EX-004–006; OR-006–008.

## 7. MVP-3 — MTE governance and Anti-Jamming

**Objective:** determine whether controlled selection improves useful intelligence growth under finite resources.

Implement low-cost exclusions before expensive qualification: hard constraint conflict, type/role/interface mismatch, scoped historical refutation, dependency infeasibility, duplicate suppression, task-scope exclusion and permission conflict. Record the reason and scope of each exclusion. Deferral is not refutation. Unknown applicability is not a hard conflict.

Use an explicit MTE selection interface accepting expected task value, uncertainty, cost, risk, dependencies and remaining budget. A transparent weighted policy may serve as an initial implementation; it is not a replacement for the broader MTE research framework. Freeze the policy before holdout evaluation.

Add bounded queues, backpressure, canonical matching, root resolution, staleness localization and recovery. Track Candidate Jam, Qualification Jam, Structural Pollution and Recursive Jam separately.

**Reference arithmetic (EX-008):** 120 candidates, 70 cheaply excluded, 50 surviving. At screening cost 1 and probe cost 10, probing all costs 1,200 units; screening all and probing survivors costs 620 units, a 48.33% reduction. Screening and probing only 20 costs 320 units but defers 30 survivors. This is a constructed cost example, not an empirical performance result. False exclusion and lost opportunity must be measured in real tests.

**Comparisons:** G2 versus G3; remove exclusion, provenance and backpressure individually. Stress with duplicate bursts, correlated evidence and delayed qualification. Report H06 useful admissions per cost, H07 false evidence amplification, valid candidates lost, backlog and recovery time.

**Gate:** budgets and queue limits are enforced; prohibited candidates never execute; repeated evidence cannot manufacture independent support; deferred candidates remain recoverable; overload does not silently discard qualification history.

**Assets:** SPEC-008–009; EX-008; OR-009–011.

## 8. MVP-4 — Growing Intelligence Cantilever engineering

**Objective:** test whether weak-evidence inheritance can generate useful, qualified extensions toward a Gap rather than relying on accidental discovery.

![Weak-evidence inheritance and Gaps cantilever engineering](../figures/Fig-013-Weak-Evidence-and-Gaps-Cantilever-Engineering.png)

*Figure 13. Proposed frontier extension mechanism. A qualified local segment is not automatically qualified as recursive support.*

Implement the six GIC objects: Gap, Anchor, Frontier, Segment, Support and Residual. Define explicit join contracts and separate Exploration, Scoped Reuse and Recursive Support permissions. Use a bounded extension loop: localize gap, generate candidates, exclude, select, probe, qualify, integrate or branch, and reassess. Preserve a stop/defer/relay option.

Active Support Acquisition should include historical retrieval, independent observation, Perspective change, controlled Delta experiments, counterexample search, cross-source alignment and expert/tool relay. Start with simulator observations and deterministic probes. Do not allow the previous weak segment to serve as its own independent confirmation.

**Reference fixture (EX-009):** a serial pipeline with demand 11 and capacities [12,7,10] has throughput 7. An observation-only step may reveal a bottleneck without improving throughput. Raising the second capacity to 10 gives throughput 10; raising it to 11 alone leaves throughput 10; raising the third capacity to 11 then reaches throughput 11. The fixture separates objective progress from intelligence progress. EX-010 introduces biased monitoring and independent counts to expose a second Gap.

**Distortion control:** where a justified local bound exists, propagate d_i ≤ L_i d_(i−1) + ε_i. An upper bound exceeding a threshold triggers requalification or support acquisition; it does not prove actual distortion exceeded the threshold. For semantic or nonmetric inheritance, use explicit residuals and scope checks rather than inventing numerical distances.

**Comparisons:** one-step inheritance, bounded graph search or planning, G3, G4, G4 without active support, and G4 restricted to one source. Use equal action/probe budgets and identical simulator access. H08 measures gap resolution and qualified depth; H09 measures unsupported extensions and distortion; H10 measures complementary-source benefit and composition failures.

**Gate:** recursive extension requires explicit permission; every accepted join has a qualification record; rollback invalidates affected descendants; failed exploration terminates within budget; independent observations can overturn inherited assumptions. Multi-source agreement without independent roots is not confirmation.

**Assets:** SPEC-010–011; EX-009–010; EXT-005–006; OR-012–015.

## 9. MVP-5 — Governed LLM hybrid and durable method learning

**Objective:** test whether LLM-mediated candidate discovery plus structured NCII qualification improves durable method reuse and learning strategy revision.

Implement the SPEC-012 active-distillation interface: candidate elicitation, localization, inheritance interview, counterexample elicitation, granularity relay, probe design, structural feedback and method distillation. Record model/version, prompt template, retrieved context, output, tool calls and costs. No private chain-of-thought is required. Treat model output as a proposal, not authoritative evidence. External actions require separate authorization.

Use EX-011 for active distillation and EX-012 for sequential learning. Separate object intelligence, method intelligence and method-learning intelligence. A successful trace is not automatically a reusable method. A retained method requires entry/exit contracts, dependencies, scope, counterexamples and qualified reuse permission. A learning strategy revision requires separate evaluation on later tasks.

**Comparisons:** G5 LLM-only with comparable source access, tools and budgets; G6 governed hybrid; G6 without structural feedback; G6 without retained methods; G6 without learning-strategy revision. Include a frozen retrieval-only baseline. Do not give the hybrid privileged evaluator information.

**Gate:** model-generated claims cannot self-certify; holdout labels remain inaccessible; persistent assets are versioned; stale methods can be revoked; follow-up tasks measure actual reuse rather than repeated text generation. H11 and H12 require comparative results, not merely successful demonstrations.

**Assets:** SPEC-012; EX-011–012; EXT-007–008; OR-016–018.

## 10. Shared experimental design

| Group | Configuration |
|---|---|
| G0 | Strict whole-method transfer |
| G1 | Similarity retrieval |
| G2 | Partial and multi-directional inheritance |
| G3 | G2 + MTE + Anti-Jamming |
| G4 | G3 + recursive GIC + active support |
| G5 | LLM-only baseline |
| G6 | Governed LLM–NCII hybrid + qualified method retention |

Use component ablations in addition to these cumulative groups. The groups alone cannot isolate every mechanism. Include established search/planning baselines where the task admits them. Match information access, task limits and resource budgets; report unavoidable differences rather than hiding them.

A proposed pilot contains 60–120 source assets, at least 30 development tasks and 30 held-out tasks, spanning everyday borrowing, structural retrieval, diagnosis, constrained planning and method transfer. These are engineering pilot sizes, not statistically powered sample sizes. EX-012's ten fixtures are a smaller smoke-test suite (six development and four holdout), not the entire benchmark. Freeze source versions, split by task family where feasible, and avoid near-duplicate leakage. Use repeated seeds for stochastic systems and paired comparisons on identical tasks. Predeclare primary endpoints and practical effect thresholds before evaluating holdout tasks. Report uncertainty intervals, raw counts and failed runs; expand sample size after a separate pilot-based power assessment if confirmatory inference is intended.

## 11. Metrics and acceptance discipline

| Metric | Operational definition |
|---|---|
| Task success | Tasks meeting frozen evaluator criteria / attempted tasks |
| Inheritance coverage | Tasks with at least one qualified useful inherited asset / eligible tasks |
| False admission | Invalid admitted assets / evaluated admitted assets |
| False exclusion | Valid excluded candidates / audited valid candidates |
| Gap resolution | Resolved predefined gaps / pursued gaps; report deferred gaps separately |
| Qualified frontier depth | Longest supported extension path, excluding unqualified links |
| Support error | Invalid recursive support grants / audited grants |
| Cost | Generation, retrieval, probing, human review, integration and maintenance, reported separately |
| Queue pressure | Peak backlog, overflow, age and recovery time |
| Durable reuse | Newly admitted assets successfully reused in a later evaluation window |

For window W, define R_g = C_W/S_W, R_v = Q_W/S_W and R_u = U_W/S_W. S_W counts distinct source asset versions actually used; C_W counts deduplicated candidates; Q_W counts newly admitted qualified assets from that cohort; U_W counts the subset reused successfully in a declared follow-up window. Report undefined ratios when S_W is zero. Freeze canonicalization and granularity rules, and report counts alongside ratios. These metrics do not substitute for task outcomes or MTE selection.

For efficiency, report qualified or durable value divided by total attributable cost, with the value rubric fixed before testing. Do not aggregate unlike cost units without a declared conversion. Report human time, token usage, latency and simulator actions separately when conversion is unjustified.

## 12. Reference execution and artifact contract

Suggested layout for future implementation (not a claim that these files exist):

```text
implementation/
  README.md
  schemas/
  core/
  fixtures/
  evaluators/
  experiments/
  tests/
  runs/
```

```python
# Illustrative orchestration, not an implemented API.
for task in frozen_tasks:
    state = initialize(task, source_snapshot, budget)
    while state.has_budget() and not state.stop_requested():
        gap = localize_gap(state)
        candidates = propose_inheritance(state, gap)
        eligible, excluded = low_cost_exclusion(candidates, state)
        selected = select_mte(eligible, state.remaining_budget)
        if not selected:
            record_defer_or_stop(state, gap)
            break
        for candidate in selected:
            if not reserve_probe_budget(state, candidate):
                record_deferred(candidate)
                continue
            result = qualify_with_bounded_probes(candidate, state)
            append_audit_event(result)
            if result.scoped_admission_allowed:
                integrate_versioned_asset(state, result)
            if result.recursive_support_allowed:
                register_recursive_support(state, result)
        revise_frontier_and_residuals(state)
        if no_progress_or_limit_reached(state):
            break
    evaluate_and_export(state, task.evaluator_id)
```

Each run should export a manifest, immutable input references, event log, candidate and exclusion records, probe outputs, qualification decisions, cost ledger, metrics, counterexamples and residuals. Keep evaluator-only data outside the learner's accessible context.

```yaml
run_id: NCII-MVP4-PILOT-001
status: planned
stage: MVP-4
hypotheses: [H08, H09, H10]
source_snapshot: null
fixture_manifest: null
split: development
configuration: G4
seed: 42
budget: null
primary_endpoint: gap_resolution
qualification_policy_version: null
results: null
evidence_status: not_executed
residual_refs: [OR-013, OR-014, OR-015]
```

Null fields must be completed before execution. The example is a planned record, not a run result.

## 13. Release gates and failure handling

The v0.1.0 documentation gate requires consistent identifiers, resolvable repository links, explicit evidence labels, coherent fixtures and a clear implementation entry point. The executable MVP gate requires a reproducible environment, automated invariant tests and replayable reference runs. The comparative validation gate additionally requires frozen evaluation protocols, complete outcomes and cost accounting. Independent evaluation requires an external party to reproduce or challenge the results; it is not inferred from public availability.

A failed invariant blocks integration of the affected mechanism. A failed hypothesis triggers claim revision, scoped negative intelligence or a new residual, not retrospective changes to the holdout endpoint. A failed budget or queue test triggers backpressure or reduced scope. A missing evidence root triggers requalification. A newly discovered Gap is recorded and prioritized rather than automatically pursued.

No stage grants unrestricted autonomy. Goal changes, external execution, permissions and resource limits remain governed. Self-modification of qualification policy must not bypass the frozen evaluator or admission controls.

## 14. Collective Learning Relay

A contributor may implement a single primitive, reproduce a synthetic fixture, propose a stronger baseline, supply an everyday inheritance observation, challenge a scoring assumption, or independently test a recursive support failure. Whole-system adoption is unnecessary.

A useful Relay submission includes the stage and residual IDs, exact asset versions, a minimal reproducible case, expected and observed outcomes, costs, provenance, applicable scope, counterexamples and remaining residuals. Where possible, submit a test that fails before the proposed correction and passes afterward without weakening unrelated invariants. Preserve attribution and obtain permission for nonpublic source material.

The immediate priority is the MVP-0/MVP-1 executable loop, followed by the MVP-3 governance substrate needed to safely expand candidate generation. MVP-4 is the central frontier-expansion experiment; MVP-5 tests whether its qualified results can accumulate into durable method-learning intelligence. This ordering is a proposed engineering decision and may be revised as evidence arrives.

## 15. Closing principle

> Grow intelligence in executable increments. Let each increment earn its qualification, expose its residuals, and become a reliable source for the next increment only when its support conditions have been established.

The success of this roadmap is not measured by the number of mechanisms implemented or the number of hypotheses confirmed. It is measured by how clearly the experiments distinguish useful inherited intelligence from unsupported transfer, and how reliably the resulting intelligence can support further learning.
