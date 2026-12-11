# EX-008 — MTE Exclusion and Learning Jam Stress Lab

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Proposed MVP Lab | December 2026

## Abstract

Weak-evidence inheritance opens a large space of candidate intelligence. This laboratory investigates the complementary problem: how to prevent that space from overwhelming a learning system. It separates inexpensive exclusion, MTE-governed resource allocation, qualification, admission, and subsequent reuse. A deterministic synthetic workload illustrates duplicate suppression, scoped refutation, budget backpressure, evidence conservation, and the preservation of promising weak-evidence candidates. The experiment is a proposed engineering design, not a report of measured system performance.

![Controlled proliferation and anti-jamming](../figures/Fig-012-Controlled-Proliferation-and-Anti-Jamming.png)

*Figure 12. Proposed controlled intelligence proliferation architecture. See also Fig-011 for MTE-governed exclusion.*

## 1. Everyday motivation

A workshop receives many suggestions for improving its organization. Some repeat an earlier suggestion, some violate fixed storage requirements, and some are genuinely new but uncertain. Investigating every suggestion equally would consume the time needed to implement useful improvements. Rejecting every uncertain suggestion would also eliminate opportunities for learning.

The same tension appears in teaching, research, software development, and autonomous method learning. The ability to generate ideas is not the same as the ability to grow useful intelligence. NCII supplies candidate inheritance; MTE governs the selection of alternatives and allocation of resources under the applicable policy. Qualification determines whether a selected candidate has adequate support for its intended use.

## 2. Experimental questions

1. Can inexpensive, scoped exclusion reduce downstream qualification demand without losing useful candidates?
2. Can bounded MTE selection preserve promising weak-evidence proposals while preventing uncontrolled queues?
3. Can provenance accounting prevent repeated inheritance from manufacturing independent evidence?
4. Can the system recover from bursts, invalidated source assets, and recursive candidate generation?
5. Does the resulting intelligence remain useful on later tasks, after accounting for maintenance costs?

The lab follows SPEC-008 and SPEC-009. It does not redefine MTE or claim that a scalar ranking is a substitute for MTE.

## 3. Four learning jam mechanisms

| Jam | Observable symptom | Candidate control |
|---|---|---|
| Candidate Jam | Arrival rate exceeds screening capacity | Deduplication, bounded queues, backpressure |
| Qualification Jam | Pending probes accumulate | MTE scheduling, budgets, probe reuse |
| Structural Pollution | Unsupported or stale assets enter reusable memory | Scoped admission, versioned qualification |
| Recursive Jam | Derivations repeat or recycle evidence | Version-level dependency checks, root accounting, no-progress stops |

A large queue is not necessarily a failure if it is bounded, deliberately deferred, and recoverable. Conversely, a small queue can conceal severe pollution if unsupported candidates are admitted immediately.

## 4. Source intelligence fixture

Use ten synthetic, versioned assets. The labels describe proposed test data, not observations of real systems.

| ID | Asset | Intended contribution |
|---|---|---|
| A01@1 | Demand estimation | Estimate frequency of use |
| A02@1 | Feasible assignment | Place objects subject to constraints |
| A03@1 | Fixed location rule | Preserve reserved positions |
| A04@1 | Visibility check | Verify that labels remain visible |
| A05@1 | Negative case | A low-cost layout violated a fixed position |
| A06@1 | Readiness check | Distinguish pass, fail, unknown |
| A07@1 | Digital shortcut mapping | Transfer retrieval relations across media |
| A08@1 | Counterexample search | Probe applicability boundaries |
| A09@1 | Historical frequency estimate | Evidence becomes stale after demand change |
| A10@1 | Dependency declaration | Record required assets and versions |

Target tasks include desk organization, constrained classroom storage, digital shortcuts, and a toy task queue. Each has explicit success criteria, a context version, and an allowed action set. All operations are simulated; no external equipment is controlled.

## 5. Candidate workload and ground truth

Generate a batch of 120 proposals using the following disjoint fixture categories. Category labels are available only to the evaluator, not to the selection algorithm. Within each category, vary source, target, mask, and transformation. For duplicates, retain a canonical representative among the other categories.

| Category | Count | Expected screening disposition |
|---|---:|---|
| Exact redundant duplicates | 30 | Suppress, retain provenance links |
| Confirmed hard constraint conflicts | 20 | Scoped exclusion |
| Previously refuted, unchanged scope | 10 | Scoped exclusion |
| Confirmed infeasible dependencies | 10 | Scoped exclusion |
| Strongly supported novel candidates | 15 | Eligible for MTE review |
| Promising weak-evidence candidates | 20 | Eligible for MTE review or defer |
| Low-value but not refuted candidates | 15 | Eligible for MTE review or defer |
| Total | 120 | |

The 50 surviving candidates are not all valid. In the fixture, define a hidden oracle with 12 valid strong candidates, 8 valid weak candidates, and 2 valid low-value candidates. Remaining candidates fail at least one target criterion. The oracle is synthetic and must not be exposed to the proposal generator, exclusion stage, or scheduler. A qualification probe reveals only its designated criterion results.

Add a separate challenge set with near duplicates that differ in applicability, changed contexts that invalidate old exclusion certificates, unknown dependencies, and correlated evidence. These must not be silently counted as exact duplicates or confirmed conflicts.

## 6. Low-cost exclusion operations

Apply SPEC-008 operations LC-01 through LC-07: hard constraint conflict, type/role/interface mismatch, scoped historical refutation, dependency infeasibility, duplicate suppression, task-scope exclusion, and permission conflict.

Every check returns Pass, Fail, or Unknown, with its scope and evidence. Unknown is not Fail. A permission conflict may exclude execution without excluding discovery. A task-scope exclusion may defer a candidate to another task rather than refute the underlying intelligence.

Canonical duplicate matching includes source asset versions, target context, intended use, selected units, transformation, and applicable constraints. A matching text string alone is insufficient. Preserve genuinely different evidence and applicability boundaries. Do not turn multiple reports of the same observation into independent evidence.

## 7. MTE selection and explicit admission

After screening, submit eligible proposals and their residuals to the configured MTE implementation. Inputs include expected contribution, available resources, dependencies, risks, qualification costs, and alternative probes. The lab requires an adapter with a versioned policy reference and a traceable decision. If no MTE implementation is available, a deterministic fixture scheduler may be used to test plumbing, but its results must be labeled as a surrogate and not as validation of MTE.

Selection is not qualification. Qualification is not admission. Admission is not permission for every use. Keep discovery, proposal, scoped reuse, execution, and recursive support permissions distinct. A qualified fragment can be useful without being safe as a new cantilever anchor.

## 8. Controlled Delta: qualification demand

Assume one screening operation costs 1 synthetic resource unit per proposal, and one complete qualification costs 10 units. These are chosen fixture parameters, not measured timings.

| Configuration | Screening cost | Qualification cost | Total |
|---|---:|---:|---:|
| Qualify all 120 proposals | 0 | 1200 | 1200 |
| Screen then qualify 50 survivors | 120 | 500 | 620 |
| Screen then select 20 probes | 120 | 200 | 320 |

The first comparison saves 580 units, or 48.33%, under the stated assumptions. The third configuration spends 320 units and defers 30 survivors. Its lower immediate cost does not establish equivalent coverage. Record the valid candidates deferred, missed, and eventually recovered. Screening breaks even when its total cost is less than the avoided qualification cost; here the per-proposal screening cost must be below 700/120 = 5.833 units.

Repeat with screening costs 0.5, 1, 3, 6 and qualification costs 2, 5, 10, 20. Report actual cost, coverage, and false exclusion together. The arithmetic above is a worked example, not a benchmark result.

## 9. Controlled Delta: weak evidence preservation

Use a 20-probe budget after screening. Compare a strong-evidence-first surrogate with a policy that reserves a bounded exploration allocation for promising weak evidence. For illustration, the first schedule probes 15 strong and 5 weak candidates; the second probes 12 strong and 8 weak candidates. The actual MTE adapter may select a different mix.

Do not assume that either allocation is superior. With the hidden oracle, measure valid admissions, missed valid candidates, novel target coverage, and downstream reuse. Randomize candidate order with recorded seeds; include adversarial ordering that places useful weak candidates late. A fixed exploration quota is an experimental control, not an NCII or MTE requirement.

## 10. Burst and backpressure experiment

Define a qualification queue with capacity 40, service capacity 10 probes per round, and arrivals of eligible candidates [8, 8, 50, 8, 8, 0, 0, 0]. Service occurs after arrival admission. Overflow is deferred in a separately bounded store, not marked refuted. In this first arithmetic trace, do not reintroduce deferred items until the burst ends.

| Round | Arrivals | Admitted to queue | Deferred overflow | Served | End queue |
|---|---:|---:|---:|---:|---:|
| 1 | 8 | 8 | 0 | 8 | 0 |
| 2 | 8 | 8 | 0 | 8 | 0 |
| 3 | 50 | 40 | 10 | 10 | 30 |
| 4 | 8 | 8 | 0 | 10 | 28 |
| 5 | 8 | 8 | 0 | 10 | 26 |
| 6 | 0 | 0 | 0 | 10 | 16 |
| 7 | 0 | 0 | 0 | 10 | 6 |
| 8 | 0 | 0 | 0 | 6 | 0 |

The queue drains but ten deferred candidates remain. A subsequent MTE review must decide whether to resume, archive, or relay them. Test a deferred-store cap of 20 and an overflow policy that records a compact residual and source reference instead of retaining an unbounded payload. Report lost discovery opportunities explicitly.

## 11. Recursive evidence stress

Let evidence root E1 support asset A@1. A@1 proposes B@1, B@1 proposes C@1, and C@1 proposes a revision A@2. The conceptual node graph may contain a cycle. The immutable derivation graph must not contain a dependency cycle. A@2 can depend on C@1, but A@1 cannot be retroactively made dependent on A@2.

For derivation d, define Roots(d) = DirectRoots(d) union Roots(parent) over its parent derivations. The chain above still has one root E1, not four independent observations. If a new observation E2 is acquired, the root set becomes {E1, E2}; independence must still be assessed. Root identity and statistical independence are different properties.

Stress variants include 100 repeated paraphrases of E1, two correlated sensor records, a genuinely independent controlled experiment, and a stale source version. The expected behavior is evidence conservation, dependency-aware qualification, and impact localization. Repeated traversal must not increase confidence merely because the path is longer.

## 12. Candidate record and exclusion certificate

```yaml
schema_version: '0.1'
edge_id: IIE-EX008-017
version: 1
source_asset_refs: [A02@1, A03@1]
target_context_ref: classroom@1
perspective_ref: P-METHOD@1
selected_units: [feasible-assignment]
transformation_ref: constrained-placement@1
intended_use: scoped-reuse
lifecycle: Proposed
qualification_status: unqualified
permissions_granted: []
evidence_roots: [E1]
residuals: [target-demand-unknown]
exclusion_checks:
  - operation: LC-01
    outcome: Pass
    scope_ref: classroom@1
  - operation: LC-04
    outcome: Unknown
    scope_ref: classroom@1
mte_decision_ref: null
```

This is an illustrative record, not a complete replacement for SPEC-003. Exclusion certificates additionally record candidate version, check policy, reason, evidence references, and requalification triggers. A context revision may invalidate a certificate without deleting its historical value.

## 13. Bounded experiment algorithm

```text
for round in workload:
    ingest within generation budget
    canonicalize and preserve provenance
    for candidate in bounded screening batch:
        checks = inexpensive_checks(candidate, context, policy)
        if confirmed_scoped_exclusion(checks):
            record_certificate(candidate, checks)
        else:
            enqueue_or_defer(candidate, checks, capacity)
    decisions = MTE.select(eligible, resources, policy)
    for selected in decisions within probe budget:
        result = TwoWaysCCC.qualify(selected, target_criteria)
        audit_evidence_dependencies(result)
        if supported_for_intended_use(result):
            review_admission_and_permissions(result)
        else:
            retain_scoped_residual(result)
    apply_reversible_structural_deltas()
    localize_stale_dependencies()
    account_for_actual_cost_and_queue_state()
    stop_or_relay_if_no_progress_or_budget_exhausted()
```

CDE rollback restores structural state where supported; it cannot undo external actions. This lab uses simulated actions only. Failed probes, unavailable tools, and exhausted budgets produce explicit residuals rather than automatic refutations.

## 14. Comparative experimental groups

| Group | Configuration |
|---|---|
| E0 | Unfiltered candidate generation and FIFO qualification |
| E1 | Exact deduplication and hard exclusion |
| E2 | E1 plus scoped exclusion and MTE selection |
| E3 | E2 plus bounded queues, provenance and admission audit |
| E4 | E3 plus active support, requalification and recovery |

All groups use the same fixture, hidden oracle, target criteria, resource ceiling, and external admission safety checks. E0 is a simulated baseline, not permission to pollute production memory. Run both fixed-budget and drain-to-completion comparisons. Record deferred work at the end of each run. Ablate controls individually where practical to distinguish their effects.

## 15. Metrics and reporting

Use a fixed accounting window W. Let S_W be distinct called source asset versions, C_W deduplicated new candidates, Q_W newly admitted qualified assets, and U_W the subset successfully reused in a defined follow-up window. Report R_g = C_W/S_W, R_v = Q_W/S_W, R_u = U_W/S_W. If S_W is zero, ratios are undefined. Report raw generated proposals separately so duplicate suppression cannot conceal generation load.

Also record candidate recall, false exclusion rate among oracle-valid candidates, false admission rate, target coverage, peak queue, deferred age, probe cost, evidence-root inflation, stale reuse incidents, recovery time, and maintenance cost. Report denominators and uncertainty across seeds. A proposed efficiency measure is qualified value divided by generation, qualification, and maintenance cost; value must be defined before testing and does not replace MTE.

| Metric | E0 | E1 | E2 | E3 | E4 |
|---|---|---|---|---|---|
| Valid admissions | TBD | TBD | TBD | TBD | TBD |
| False exclusions | TBD | TBD | TBD | TBD | TBD |
| Peak queue | TBD | TBD | TBD | TBD | TBD |
| Total resource cost | TBD | TBD | TBD | TBD | TBD |
| Durable reuse | TBD | TBD | TBD | TBD | TBD |

## 16. Falsifiable hypotheses

- H08-1: Scoped low-cost exclusion reduces qualification cost at a prespecified acceptable loss of valid candidate recall.
- H08-2: MTE-governed selection improves qualified value per resource unit relative to FIFO under matched budgets.
- H08-3: Backpressure bounds active queue size without unacceptable long-term loss of promising weak candidates.
- H08-4: Provenance and admission auditing reduce false evidence inflation and unsupported admissions.
- H08-5: Active support and requalification improve durable reuse under changing contexts after maintenance costs are included.

Choose acceptance thresholds before running the benchmark. A failure to improve coverage, cost, or reuse is a legitimate result. The deterministic arithmetic traces do not establish any of these hypotheses.

## 17. MVP acceptance checks

| ID | Expected behavior |
|---|---|
| T01 | Exact duplicates retain provenance but do not create redundant probes |
| T02 | Near duplicates with different constraints remain distinguishable |
| T03 | Confirmed hard conflicts cannot be overridden by a high score |
| T04 | Unknown dependency does not become confirmed infeasibility |
| T05 | Historical refutation is scoped to matching versions and conditions |
| T06 | Changed context triggers certificate review |
| T07 | MTE selection is recorded separately from qualification |
| T08 | Deferred candidate is not labeled refuted |
| T09 | Active queue never exceeds configured capacity |
| T10 | Deferred storage is bounded and overflow is accounted for |
| T11 | Probe budgets include nested calls and actual consumption |
| T12 | Repeated root evidence does not multiply independent support |
| T13 | Conceptual cycles are distinguished from derivation cycles |
| T14 | Unsupported candidates receive no reuse or recursive support permission |
| T15 | Source invalidation localizes affected descendants and requalification |
| T16 | No-progress termination retains residuals and allows later relay |

These are proposed acceptance tests, not executed test results. Start with the 120-proposal fixture, then vary workload size (120, 600, 1200), burst intensity, evidence correlation, and context-change frequency. Preserve seeds, policy versions, and event logs.

## 18. Collective Learning Relay and open residuals

Readers can contribute examples of learning overload: repeated suggestions, misleading analogies, premature conclusions, abandoned promising ideas, or evidence repeatedly cited as if independent. A useful report describes the exclusion opportunity and the risk of excluding too much.

```yaml
relay_id: participant-assigned
context: ''
candidate_intelligence: ''
jam_type: ''
low_cost_check: ''
exclusion_scope: ''
missed_opportunity: ''
resource_constraint: ''
evidence_roots: []
observed_outcome: ''
open_residual: ''
evidence_status: anecdotal-or-measured
```

Open research questions include adaptive screening order, exploration allocation under MTE, cross-BU backpressure, correlated evidence estimation, and the long-term cost of maintaining negative intelligence. Growing Intelligence Cantilevers should consume the same governance interface: extend, acquire support, branch, defer, or stop according to evidence and resource constraints.

Related repository assets: NCII-010, NCII-011, SPEC-008, SPEC-009, EX-007, and EX-009. See the research roadmap for integrated validation.

**Design principle:** Exclude what can be excluded cheaply, preserve what remains worth exploring, and admit only what has earned its intended qualification. Intelligence may proliferate; evidence must not be artificially multiplied by inheritance.
