# NCII-013 — Growing Cantilevers and Active Support Acquisition

**Node CCC Intelligence Inheritance (NCII)**  
*Recursive Support, Cumulative Distortion and Governed Intelligence Frontier Expansion*  
Research Relay Piece · v0.1.0 · December 2026

**Evidence status:** Proposed structural and computational framework. Algorithms, numerical examples and experimental protocols are illustrative and have not been empirically validated.

## Abstract

A person repairing an unfamiliar machine may recognize a small part of a familiar mechanism, borrow a diagnostic procedure, test its applicability, and then use the result to decide what to investigate next. The person does not need to possess a complete repair method at the beginning. Intelligence can grow along the investigation itself.

NCII-012 introduced the Growing Intelligence Cantilever (GIC) as a proposed engineering pattern for exploring structural intelligence gaps through weak-evidence inheritance. This paper addresses the next difficulty: how can an extension become a legitimate support for subsequent extensions, rather than merely a plausible story that grows longer? We propose scoped recursive support, path-level qualification, explicit distortion accounting, active acquisition of new support, and reversible integration under MTE governance. Active support acquisition includes retrieving independent historical evidence, requesting observations, changing Perspective, conducting controlled Delta experiments and obtaining complementary intelligence from other sources. The aim is not to maximize extension length, but to increase useful, qualified frontier expansion under bounded resources while retaining the ability to correct earlier decisions. A staged MVP and falsifiable hypotheses are proposed.

![Fig-014 — Growing Cantilever and Recursive Support](../figures/Fig-014-Growing-Cantilever-and-Recursive-Support.png)

*Figure 14. Proposed recursive growth: a qualified extension may become a new anchor only within its established scope. Candidate segments remain distinct from qualified support.*

## 1. From borrowing an idea to building a new support

Imagine a gardener who knows that a plant wilts when its roots cannot obtain sufficient water. A different plant wilts even though its soil is wet. The gardener inherits the idea of examining water delivery, but not the conclusion that more watering is necessary. A new observation may reveal damaged roots. This observation supports a revised diagnostic method, which can then guide investigation of another plant.

Three different intelligence events occur: borrowing a fragment of a method, qualifying its applicability, and obtaining a new basis for subsequent investigation. The third event is especially important. The gardener is no longer restricted to the intelligence available at the beginning.

A cantilever is a metaphor for this progressive extension beyond established intelligence. Unlike a physical beam, an intelligence cantilever can revise its own earlier segments, branch into alternative explanations, and acquire support from distant knowledge sources. The metaphor is not a claim that physical beam equations govern cognition.

## 2. The recursive support problem

NCII permits partial, conditional, transformed and composite inheritance. A weakly supported analogy can be useful for generating a candidate but cannot automatically establish the candidate as a reliable premise.

Consider a chain A → B → C → D. Each arrow represents a proposed Intelligence Inheritance Edge (IIE). If B is plausible but unqualified, C and D cannot become established merely because their local transitions look reasonable. Even if every transition has been qualified for a particular purpose, the composition may exceed the scope of those qualifications.

We therefore distinguish three permissions:

| Permission | Meaning |
|---|---|
| Exploration | May generate a hypothesis or a low-risk probe. |
| Scoped reuse | May be reused for a stated operation under stated conditions. |
| Recursive support | May serve as an anchor for specified subsequent operations after dependency and composition checks. |

These permissions are not universal confidence grades. A fragment may be adequate for diagnostic ordering but inadequate for physical intervention. A qualified result does not acquire unrestricted authority simply by being integrated.

## 3. Computational objects and support contracts

The six GIC objects established in NCII-012 are retained: Gap, Anchor, Frontier, Segment, Support and Residual. This paper adds a support contract as a proposed record associated with a Segment or Anchor, rather than a seventh mandatory object type.

Let a segment be represented by

$$s_i=(a_i,b_i,P_i,M_i,T_i,C_i,E_i,R_i,v_i),$$

where $a_i,b_i$ identify source and target, $P_i$ is the Perspective, $M_i$ selects intelligence assets, $T_i$ transforms them, $C_i$ records applicability conditions, $E_i$ references evidence, $R_i$ records unresolved residuals and $v_i$ identifies the version. An IIE records the inheritance relationship; a GIC segment records its use in a particular frontier exploration. Multiple segments may reference the same IIE without creating additional evidence.

A support contract specifies permitted operations, prohibited uses, required conditions, qualification tests, evidence dependencies and requalification triggers. A new anchor is created only when the proposed next use satisfies the contract. Unknown mandatory conditions block consequential reuse, although they may motivate further observation.

```yaml
segment_id: GIC-S02
source_anchor: GIC-A01@1
inheritance_edges: [IIE-021@2]
status: Qualified
support_contract:
  permitted_uses: [rank_diagnostic_tests]
  prohibited_uses: [authorize_component_replacement]
  conditions:
    - sensor_calibration_current
    - operating_regime_within_tested_range
  evidence_roots: [OBS-17, EXP-04]
  dependency_versions: [GIC-A01@1, IIE-021@2]
  qualification_test: QT-09
  unresolved_residuals: [unknown_high_load_behavior]
  requalify_on: [sensor_change, regime_change, upstream_invalidation]
anchor_eligibility: conditional
```

This illustrative schema is not a finalized API. SPEC-010 and SPEC-011 are intended to refine the data model and algorithms.

## 4. Recursive growth is a state transition, not a chain of assertions

Let $K_t$ be the current versioned intelligence structure, $F_t$ its active frontier, and $G_t$ the set of relevant gaps. The candidate generation process is

$$C_t=\operatorname{NCII}(F_t,G_t,\mathcal P_t,K_t).$$

After low-cost exclusion and MTE selection, qualification produces a proposed update $\Delta K_t$. The update may contain qualified assets, negative intelligence, revised conditions, invalidations or new residuals.

$$K_{t+1}=\operatorname{Update}(K_t,\Delta K_t).$$

A frontier recomputation determines which segments are eligible to support another step. The state transition is not necessarily monotonic: a counterexample may reduce the qualified frontier while improving the reliability of the intelligence structure.

An important design principle is that the system can continue exploratory branching without admitting every branch to the reusable knowledge structure. Candidate branches occupy a bounded workspace; qualified intelligence occupies a separately governed registry. This separation supports CDE-style reversible updates and the method-learning process described in DGML-IFL.

## 5. Path-level qualification

Local qualification asks whether a particular inheritance operation works under its specified conditions. Path-level qualification asks whether a sequence of such operations supports the intended downstream use.

For a path $\pi=(s_1,\ldots,s_n)$, let $C_i$ be the conditions required by segment $i$. If transformations change the representation or state, these conditions must be evaluated at the appropriate intermediate state, not simply intersected as strings. A candidate path is admissible only if its interfaces compose, required conditions hold, evidence remains applicable, and the resulting operation satisfies the downstream acceptance test.

The system should check at least:

- Type, unit, role and interface compatibility between consecutive segments.
- Preservation of assumptions and invariants under transformation.
- Compatibility of local qualification scopes with the final intended use.
- Provenance dependencies, shared evidence roots and unresolved contradictions.
- End-to-end behavior under representative conditions and counterexamples.

Two-Ways CCC provides a proposed forward construction and reverse challenge mechanism: construct the inherited path, then ask what would invalidate its intended conclusion or operation. This is a qualification procedure, not a guarantee of logical proof. Reverse retrieval does not automatically invert a forward causal relation.

## 6. Cumulative distortion

![Fig-016 — Cantilever Distortion, Active Support and Rollback](../figures/Fig-016-Cantilever-Distortion-Active-Support-and-Rollback.png)

*Figure 16. Proposed monitoring of cumulative transformation distortion, acquisition of new support and rollback of affected branches.*

A representation may lose information when transformed. A method may inherit a useful local operation while losing the constraints that made the operation reliable. Repeated inheritance can amplify these losses.

For a restricted quantitative case, suppose each transformation $T_i$ has a verified Lipschitz bound $L_i$ over the relevant domain and a local approximation error bounded by $\epsilon_i$ in compatible metrics. Then an error envelope can be propagated as

$$d_i\le L_i d_{i-1}+\epsilon_i,$$

and consequently

$$d_n\le d_0\prod_{i=1}^{n}L_i+\sum_{j=1}^{n}\epsilon_j\prod_{k=j+1}^{n}L_k.$$

This bound follows by repeated substitution. It is applicable only when the reference mappings, metrics, domains and error bounds are established. It is not a general formula for semantic intelligence reliability. If the required bounds are unknown, the system must record that uncertainty rather than invent a numerical confidence.

For semantic or procedural inheritance, use a structured distortion record: missing constraints, role mismatches, unresolved causal assumptions, granularity changes, out-of-distribution conditions and failed tests. Some residuals are categorical blockers and cannot be compensated by a favorable scalar score.

## 7. Why additional support is needed

A system that merely calls its own previous outputs may produce an impressive chain of mutually consistent statements without obtaining any new evidence. Repetition is not confirmation.

Active Support Acquisition (ASA) is the proposed mechanism for identifying the missing support required by a candidate and selecting an action that can obtain it. Its purpose is to change the evidence or capability state, not simply to generate another explanation.

| Acquisition primitive | Typical result |
|---|---|
| Historical retrieval | A relevant, traceable observation or prior case |
| Active observation | A new measurement of a missing variable |
| Perspective change | A new representation or testable distinction |
| Controlled Delta experiment | Evidence about the effect of a selected change |
| Counterexample search | A boundary, failure case or competing explanation |
| Cross-source alignment | Complementary intelligence with explicit dependencies |
| Expert or tool Relay | A result from a specialized capability |

A Perspective change can reveal a new test but does not itself establish independent evidence. A second model paraphrasing the same source does not create a second evidence root. Independence must be assessed relative to the claim, measurement process and potential shared failure modes.

## 8. Residual-directed acquisition and MTE

RDI supplies a useful organizing question: what is missing, and what should be done next? In GIC, a residual should be connected to the operation whose qualification it blocks. For example, a missing operating-temperature range is more actionable than a generic low-confidence label.

An acquisition request can specify the target claim, missing condition, competing hypotheses, acceptable test, resource budget and expected effect on the frontier. MTE governs whether to retrieve, observe, probe, defer, terminate or Relay the request. Easy exclusions should precede expensive acquisition when their evidence and scope are sufficient.

For MVP instrumentation, a local acquisition priority may be estimated from expected reduction of decision-relevant uncertainty and expected downstream reuse, divided by acquisition and qualification cost. This is a proposed heuristic, not a replacement for MTE. Estimates must be marked as such; hard safety or applicability constraints cannot be traded away by a favorable score. A cheap test that distinguishes competing hypotheses may be more valuable than a costly test that merely confirms what is already known.

## 9. Support provenance and evidence conservation

For each support item, maintain a set of original evidence identifiers and a dependency graph. If two segments derive from the same observation, the union of their root identifiers still contains that observation once. Counting distinct identifiers is necessary but not sufficient for independence: two sensors may share a calibration error, and two reports may derive from the same undocumented source.

Record acquisition method, time, source version, scope, known dependencies and contradictory observations. Keep unknown dependencies explicit. A new interpretation can be novel intelligence without being new empirical evidence.

Cycles in the intelligence graph are not inherently forbidden; feedback and reciprocal learning can be useful. Cycles in the justification of a claim must not be treated as self-supporting proof. A support dependency graph for a particular qualification should resolve to externally grounded or explicitly assumed roots. Unresolved circular justification blocks recursive-support permission.

## 10. Worked example: an unfamiliar diagnostic process

Consider a synthetic cooling-system diagnostic task. A controller reports rising temperature. The historical asset is a method for detecting a restricted fluid path in a different system. The goal is to identify a useful next diagnostic action, not to authorize a repair.

| Step | Inherited intelligence | Residual and support action | Outcome |
|---|---|---|---|
| 1 | Compare upstream and downstream measurements | Sensor calibration unknown; request calibration check | Candidate test ordering |
| 2 | Compare pressure difference at matched flow | Operating regime differs; collect matched-flow observation | Scoped diagnostic support |
| 3 | Explore restriction versus pump degradation | Existing observation cannot distinguish them; request controlled bench test | Competing branches retained |
| 4 | Use bench-test response to select next inspection | Verify transfer to target regime | New anchor if acceptance test passes |

All observations and outcomes here are hypothetical. No physical experiment has been performed. In a real system, authorized personnel and applicable operating limits govern any intervention. The example illustrates that the inherited method supplies a direction, while new support determines whether that direction can be used reliably.

For a separate numerical illustration, take $d_0=0.02$, $L_1=1.2$, $\epsilon_1=0.03$, $L_2=1.5$, and $\epsilon_2=0.04$. The propagated envelopes are $d_1\le0.054$ and $d_2\le0.121$. If the downstream tolerance is 0.10, the path cannot be admitted on this envelope alone. A new direct measurement could establish a tighter bound for the relevant state, but only if its own uncertainty and scope are verified. Merely assigning a higher confidence to the second segment cannot reset the error envelope.

## 11. Branching, rollback and requalification

When a segment fails, the system should identify the affected descendants using dependency versions. Invalidation of an upstream asset does not necessarily invalidate every descendant: a descendant may have acquired independent support sufficient for its own qualification. Such independence must be demonstrated, not presumed.

A proposed rollback procedure is to freeze affected uses, mark dependent contracts for review, retain the failed candidate and its counterexample, restore the last compatible qualified state where necessary, and recompute the frontier. Requalification can preserve independently supported branches. The system should retain historical provenance even when operational use is revoked.

Failure may produce negative intelligence: a condition under which a transfer is inappropriate, a test that does not discriminate, or a boundary between two differential-tree branches. Such knowledge is valuable if itself qualified and scoped.

## 12. Bounded recursive algorithm

```text
GrowWithSupport(K, gaps, budget, max_depth):
    frontier = eligible_anchors(K, gaps)
    while frontier not empty and budget permits:
        candidates = bounded_NCII(frontier, gaps, K)
        candidates = deduplicate_and_exclude(candidates)
        action = MTE_select(candidates, residuals(K), budget)
        if action is none or action is STOP: break
        if action is DEFER or RELAY:
            record_disposition(action); retire_current_work_item(action)
            continue
        reserve_cost(action, budget)
        if action requires support:
            result = acquire_support(action)
            register_provenance(result)
            update_residuals(result)
        else:
            result = qualify_local_and_path(action, K)
            if result passes for intended use:
                commit_reversible_update(K, result)
            else:
                record_failure_or_unresolved(result)
        reconcile_dependencies_and_requalify(K)
        frontier = recompute_eligible_anchors(K, gaps, max_depth)
        charge_actual_cost_and_release_reservation(budget)
    return K, unresolved_gaps(K), audit_log
```

The pseudocode is a scheduling skeleton. An implementation must ensure that every iteration consumes bounded resources or retires a work item, that repeated identical requests are suppressed, and that external calls have timeouts and quotas. Budget includes generation, acquisition, qualification and maintenance. Termination does not imply that the gap has been resolved.

## 13. Integration with the SI architecture

| Component | Proposed responsibility |
|---|---|
| RDI | Locate residuals and formulate next-direction requests |
| MES-SI | Discover responsive intelligence sources across organizational planes |
| NCII | Generate partial and transformed inheritance candidates |
| MTE | Govern selection, resource allocation and stopping |
| Two-Ways CCC | Construct and challenge candidate applicability |
| CDE | Represent reversible state changes and branches |
| DGML-IFL | Retain qualified method intelligence and failure-derived refinements |
| GIC/ASA | Coordinate frontier growth and acquisition of missing support |

LLMs may assist with source discovery, candidate transformations, test proposals and counterexamples. Their fluent explanations remain candidate intelligence unless supported by appropriate evidence. Explicit support contracts allow an SI system to retain what has been qualified without treating every generated explanation as established knowledge.

## 14. MVP protocol

Use a synthetic collection of 60–120 CCC assets with known dependencies, partial transfer opportunities, misleading similarities and deliberately missing conditions. This scale is a provisional engineering choice. Construct held-out tasks with known acceptance tests, including cases that require new observations and cases that cannot be resolved within budget. Keep ground truth hidden from candidate generation.

Compare matched-budget configurations:

| Group | Configuration |
|---|---|
| A | Strict hierarchy and direct transfer |
| B | Similarity retrieval with local qualification |
| C | NCII recursive inheritance with local qualification |
| D | C plus path-level qualification and provenance |
| E | D plus active support acquisition and reversible growth |

Use the same source corpus, acquisition oracle, cost schedule and downstream evaluation where applicable. The oracle returns only requested observations; its cost is charged. Run repeated task splits and report uncertainty, failures and sensitivity to thresholds. Additional ablations should isolate MTE selection, independent support checks and rollback rather than attributing every difference to ASA.

Measure qualified extension depth (longest valid dependency path, not number of generated statements), gap resolution rate under held-out acceptance tests, false admission rate, acquisition and qualification cost, invalidation propagation, independent support acquisition rate, and durable reuse. Report unresolved gaps and cost per qualified result. Avoid rewarding unnecessary path length when a shorter solution works.

## 15. Testable hypotheses

- **H13-1:** Scoped recursive support reduces downstream false admission relative to local-only qualification at comparable task coverage.
- **H13-2:** Residual-directed acquisition improves gap resolution per unit of total cost relative to undirected additional retrieval.
- **H13-3:** Path-level distortion monitoring reduces failures on tasks with compositional transformations, even when individual steps appear acceptable.
- **H13-4:** Dependency-aware rollback preserves independently supported assets while reducing reuse of invalidated intelligence compared with indiscriminate retention.
- **H13-5:** Under matched budgets, ASA improves durable qualified frontier expansion on tasks with obtainable missing evidence; the benefit may disappear when acquisition is costly or uninformative.

These hypotheses are falsifiable. For example, H13-2 is not supported if targeted acquisition costs more without improving held-out resolution. Negative results should be retained as Relay assets, not hidden by changing the evaluation metric after observing outcomes.

## 16. Boundaries and open residuals

Not every gap is worth exploring. Not every useful analogy can be quantified. Not every domain offers independent observations or safe experiments. A system may have to defer a gap, route around it, or transfer it to a more capable subject. The goal is governed exploration, not compulsory completion.

Open research questions include automatic support-contract synthesis, semantic distortion metrics, evidence dependence estimation, dynamic acquisition budgets, cross-Perspective support composition and the qualification of inherited acquisition methods themselves. Another question is whether repeated successful support acquisition can become a reusable Method SOS, rather than remaining a sequence of one-off actions.

## 17. Collective Learning and Relay invitation

Readers need not begin with a formal CCC implementation. Recall a situation where a familiar idea helped you investigate an unfamiliar problem. What exactly did you borrow? What did you have to discover anew? Which observation changed your direction? Which earlier assumption turned out to be wrong? Could the newly learned fragment help someone else?

Such cases can supply candidate inheritance primitives, support contracts, counterexamples and acquisition methods. The same questions apply to human–AI research: a new paper may inherit earlier research assets, but polished expression is not independent validation. A research program grows more reliably when its new supports can be challenged by external evidence and later investigators.

## 18. Conclusion

Weak-evidence inheritance makes it possible to begin exploring a gap without possessing a complete solution. Recursive support makes it possible to continue beyond the initial intelligence frontier. Active support acquisition makes it possible to seek the evidence and capabilities that the next step actually requires.

The proposed GIC architecture combines these mechanisms with MTE governance, path-level qualification, provenance and reversible integration. Its engineering promise remains to be tested. The important shift is from waiting for a complete bridge of intelligence to organizing a disciplined process that can discover, qualify and extend its own supports.

> A growing intelligence cantilever should not merely reach farther. It should learn what makes its next step supportable, and acquire that support when doing so is worthwhile.

## Repository navigation

- Previous: [NCII-012 — Weak-Evidence Inheritance and Gaps Cantilever Engineering](NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md)
- Next: [NCII-014 — Multi-Source and Multi-Plane Gap Exploration](NCII-014-Multi-Source-and-Multi-Plane-Gap-Exploration.md)
- Planned specifications: [SPEC-010](../specs/SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md), [SPEC-011](../specs/SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md)
- Planned labs: [EX-009](../examples/EX-009-Growing-Intelligence-Cantilever-Lab.md), [EX-010](../examples/EX-010-Multi-Source-Cantilever-and-Active-Support-Lab.md)
- Research: [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

## Related research orientation

Relevant established research areas include active learning, experimental design, value of information, truth maintenance systems, provenance tracking, compositional verification and case-based reasoning. These are comparison directions, not claims of novelty or equivalence. A systematic literature review and empirical comparison remain open work for the Relay.
