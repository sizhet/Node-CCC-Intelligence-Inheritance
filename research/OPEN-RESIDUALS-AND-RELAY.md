# Open Residuals and Relay

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Research Governance | December 2026

## 1. Purpose and research status

NCII investigates how intelligence already associated with a node, relation, path, method or experience may become a source of new intelligence through selective inheritance. Its starting point is ordinary life: people borrow small ideas, imitate actions, adapt familiar methods, learn from failures and use analogies without first establishing strict logical equivalence. Its engineering destination is a governed system capable of discovering, qualifying and retaining such intelligence, including intelligence that can support further method growth.

This document records what remains unresolved. It is not a list of defects to conceal before publication. It is a research interface through which independent participants may challenge, extend or replace the proposed mechanisms. A useful contribution need not accept the entire Structural Intelligence (SI) framework.

![Integrated NCII research architecture](../figures/Fig-018-NCII-Integrated-Growing-Method-Intelligence.png)

*Figure 18. Proposed integration of inheritance, governance and growing method intelligence; not an experimentally established architecture.*

The v0.1.0 research design does not establish comparative performance, autonomous intelligence growth, biological mechanisms or the internal implementation of LLM inheritance. The examples provide synthetic reference fixtures and proposed tests, not a completed benchmark. See [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md) for the claim and hypothesis identifiers used below.

## 2. Residuals as research assets

A research residual is a scoped difference between what a research system currently expresses, predicts, explains or can execute and what is required or observed. It can concern a missing concept, a counterexample, an unavailable observation, an unresolved interface, a resource limitation or an uncertain boundary. An untested expectation is not automatically an observed discrepancy.

The proposed residual classes are:

| Class | Meaning | Typical deliverable |
|---|---|---|
| Expression | A phenomenon lacks adequate digital representation | Schema or annotated case |
| Relation | An alignment or inheritance relation is unknown | Mapping and counterexample |
| Method | An operation or procedure is absent or inadequate | Algorithm and executable test |
| Direction | The next useful investigation is uncertain | Probe or search policy |
| Organization | Existing structures do not organize the evidence adequately | Candidate tree, graph or perspective |
| Evidence | Support is absent, dependent, conflicting or stale | Independent observation or audit |

Resource, permission and safety constraints may affect every class. They should be represented explicitly rather than interpreted as evidence of impossibility. A residual may belong to several classes and may be split when different qualification methods are required.

## 3. Priority and lifecycle

The priorities below are proposed engineering sequencing, not measured importance or confidence:

- P0: foundational integrity or qualification dependency; resolve before relying on the affected capability.
- P1: high-leverage MVP research question; pursue under an explicit budget.
- P2: exploratory extension; retain for parallel or later Relay.

All registry entries initially have status Open. A contribution can move an entry to Scoped, Investigating, Partially Resolved, Resolved in Scope, Refuted Assumption, Deferred or Superseded. Resolution must cite a versioned deliverable and a qualification decision. A closed issue is not necessarily a resolved research question. A counterexample may resolve one uncertainty while opening another.

MTE governs selection according to task value, expected information gain, cost, risk and opportunity cost. Priority is not a substitute for MTE. Cheap exclusions precede expensive probing where applicable; uncertainty alone is not grounds for rejection.

## 4. Open residual registry: representation and inheritance

### OR-001 — Small-change intelligence discovery (P1; C01–C03, H01)

**Residual.** Everyday borrowing, convenience, imitation and adaptation are abundant candidate sources, but their useful granularity and digital representation are not established. An observer may describe a successful action without identifying the transferable component.

**Relay.** Collect consented or public cases with source context, target context, borrowed fragment, changed conditions, outcome and failure boundary. Include unsuccessful borrowing and ordinary examples, not only impressive discoveries. Ask independent annotators to identify the smallest useful fragment and compare their agreement and downstream reuse.

**Acceptance.** A versioned corpus with annotation guidance, disagreements and at least one held-out reuse test. A collection of anecdotes alone does not qualify the proposed primitive.

**Entry points.** NCII-002, SPEC-001, EX-001, EXT-001–004.

### OR-002 — Intelligence asset granularity and dependency closure (P0; C02, C04, C10, H01)

**Residual.** A feature, constraint, relation or method fragment may appear independently reusable while relying on omitted preconditions or state transitions. The optimal granularity may differ across target tasks.

**Relay.** Implement versioned assets and masks with Include, Exclude, Conditional and Undecided states. Compare whole-method transfer, fragment transfer and dependency-closed transfer on cases with hidden prerequisites. Measure coverage, false admission, closure cost and redundancy.

**Acceptance.** Machine-checkable dependency fixtures, explicit unresolved dependencies and tests showing that a missing mandatory prerequisite blocks scoped reuse.

**Entry points.** SPEC-001, SPEC-004, EXT-005, EX-002.

### OR-003 — Similarity versus directional inheritability (P1; C05–C06, H02)

**Residual.** Similarity may locate candidates without predicting whether a specific asset can be transferred in a particular direction, perspective and context. The proposed scoring features and weights are illustrative, not calibrated probabilities.

**Relay.** Construct matched high-similarity/low-inheritability and low-similarity/high-inheritability cases. Compare similarity ranking against directional, constraint-aware ranking. Freeze rubrics and weights on development data; report ranking quality, valid coverage and false admission on held-out cases. Include reversed source-target pairs.

**Acceptance.** A reproducible dataset and analysis with uncertainty, cost and failure cases; no claim of universal superiority from a single domain.

**Entry points.** NCII-005, SPEC-002, EX-007.

### OR-004 — Transformation and composition semantics (P0; C04, C06, C10, H01)

**Residual.** Renaming, specialization, generalization, substitution and composition may alter the semantics of an inherited asset. Individually qualified fragments do not necessarily compose into a qualified method.

**Relay.** Define typed entry/exit contracts and test transformations against state, units, ordering, side effects and constraints. Construct cases where each local step succeeds but the composition fails.

**Acceptance.** Explicit transformation contracts, joint qualification tests and a rollback trace. Preserve the original source asset and transformation provenance.

**Entry points.** SPEC-004, SPEC-007, EXT-005.

### OR-005 — Relational, negative and path intelligence (P1; C10, H01, H12)

**Residual.** An observed path is not necessarily a reusable method; a failed path is not necessarily useless. It remains unclear how to extract branch policies, ordering intelligence and scoped negative knowledge without overgeneralizing.

**Relay.** Compare node-only retrieval, node/link retrieval and path-aware inheritance. Test cases where order matters, where failure is context-specific and where a negative result prevents repeated exploration.

**Acceptance.** Versioned path assets with contracts, scoped failure evidence and held-out tests distinguishing trace imitation from method reuse.

**Entry points.** NCII-009, EXT-005, EX-012.

## 5. Open residual registry: organization and perspectives

### OR-006 — Multi-directional differential tree operations (P1; C07, H03)

**Residual.** Upstream, downstream, sibling, cross-branch, cross-level and structural-pattern traversal may increase candidate coverage but also search cost. Traversal direction and intelligence transfer direction are distinct.

**Relay.** Implement the six SPEC-005 operations with identical task budgets and compare each direction against flat retrieval and strict ancestor-based transfer. Record the incremental valid discoveries and duplicate candidates.

**Acceptance.** Direction-specific ablation results and a policy that can stop or defer unproductive traversal.

### OR-007 — Inheritance without an existing tree (P1; C08–C09, H04)

**Residual.** Useful weak inheritance may precede any qualified hierarchical organization. Repeated success may suggest a common parent, but it may instead reflect a temporary context or a nonhierarchical relation.

**Relay.** Start with unorganized assets, build weak inheritance networks, propose parent structures and test membership boundaries with positive and negative cases. Compare against a fixed tree and a graph-only baseline. Preserve useful non-tree links.

**Acceptance.** A versioned organization trace with accepted and rejected parent proposals, held-out membership tests and maintenance costs. Do not force tree construction when a graph is adequate.

**Entry points.** NCII-008, SPEC-006, EX-006.

### OR-008 — Multi-perspective SOS and Two-Ways CCC (P1; C06, C10, H05)

**Residual.** Subject-to-behavior and behavior-to-subject investigations may offer complementary information, but neither is generally the logical inverse of the other. Multiple perspectives may share the same evidence root.

**Relay.** Build ambiguous diagnostic cases with observationally equivalent explanations. Introduce controlled interventions or independent observations. Compare one-way and two-way investigation with a common evidence budget.

**Acceptance.** Explicit perspective contracts, dependency-aware evidence accounting, and examples where the correct decision is Inconclusive or Conflicted.

**Entry points.** NCII-009, SPEC-007, EX-005.

## 6. Open residual registry: governance and effective growth

### OR-009 — Low-cost exclusion and MTE selection (P0; C13, H06)

**Residual.** Screening can reduce wasted probes but can also discard useful weak candidates. A cheap heuristic must not silently become a hard exclusion rule.

**Relay.** Implement scoped exclusion certificates for hard conflicts, interface mismatches, refuted scope, dependency infeasibility, duplicates, task scope and permissions. Compare full probing, similarity-first selection and governed selection under equal budgets. Audit a sample of excluded candidates for false exclusions.

**Acceptance.** Report total costs, valid admissions, false exclusions, deferred work and sensitivity to selection policy. Distinguish deferred from refuted.

**Entry points.** NCII-010, SPEC-008, EX-008.

### OR-010 — Provenance and false evidence amplification (P0; C14, H07)

**Residual.** Multiple derivations or participants can repeat one original observation. Counting those repetitions as independent evidence creates artificial confidence. Conceptual graph cycles may be legitimate; circular version-level derivation is not independent support.

**Relay.** Implement immutable version references, root union, dependency groups and derivation-cycle checks. Test repeated citations, shared datasets, correlated model outputs, source revision and missing provenance.

**Acceptance.** Repetition does not increase independent evidence counts; invalidated sources trigger impact localization and requalification. Distinct roots are not presumed statistically independent.

**Entry points.** SPEC-003, SPEC-009, EX-008.

### OR-011 — Learning Jam and sustainable proliferation (P0; C13–C14, C18, H06–H07, H12)

**Residual.** Candidate generation can exceed qualification and maintenance capacity. Recursive learning can amplify duplicates, stale assets and unresolved dependencies.

**Relay.** Stress-test burst arrivals, finite queues, expensive probes, stale sources and recursive proposals. Compare backpressure, canonical matching and budgeted admission against unconstrained generation. Track candidate, qualification, structural pollution and recursive jams separately.

**Acceptance.** Bounded resource use, explicit deferred queues, no silent loss of evidence, and recovery tests. Report durable reuse as well as candidate counts.

**Entry points.** NCII-011, SPEC-009, EXT-008.

## 7. Open residual registry: Gaps and Growing Intelligence Cantilevers

![Weak-evidence inheritance and Gaps cantilever engineering](../figures/Fig-013-Weak-Evidence-and-Gaps-Cantilever-Engineering.png)

*Figure 13. A candidate engineering metaphor for extending intelligence from qualified anchors toward unresolved gaps. Mechanical load-bearing laws are not assumed to apply to intelligence.*

### OR-012 — Gap discovery and pursuit value (P1; C16, H08)

**Residual.** A gap may be a missing method, a faulty observation or an inappropriate objective. Not every gap warrants exploration, and solving a visible gap may reveal a more important one.

**Relay.** Compare reactive task solving with RDI-guided gap discovery and MES-assisted source exploration. Include infeasible targets, measurement bias and cases where deferral is preferable. Separate objective progress from intelligence progress.

**Acceptance.** A gap record with success criteria, evidence, alternatives, budget and a justified pursue/defer/relay decision.

**Entry points.** NCII-012, EXT-006, EX-009–010.

### OR-013 — Recursive support and qualified extension (P0; C16–C17, H08)

**Residual.** A segment qualified for local reuse may not be reliable enough to support another segment. The criteria for granting recursive-support permission remain a central engineering question.

**Relay.** Implement the six GIC objects (Gap, Anchor, Frontier, Segment, Support, Residual), explicit join contracts and separate Exploration, Scoped Reuse and Recursive Support permissions. Compare one-step transfer, conventional bounded planning and recursive GIC on multi-step fixtures.

**Acceptance.** No unqualified segment becomes a recursive anchor; report qualified depth, gap resolution, cost and failure paths. A successful final output does not retroactively qualify every intermediate step.

**Entry points.** SPEC-010–011, EX-009, NCII-013.

### OR-014 — Cumulative distortion and active support (P0; C17, H09)

**Residual.** Weak transformations may accumulate error. Numeric distortion bounds require justified local error models; semantic distortions may not admit a meaningful scalar bound.

**Relay.** Compare passive chaining against independent observation, controlled Delta experiments, counterexample search and other active-support operations. Where a recurrence such as d_i <= L_i d_(i-1) + epsilon_i is justified, test its assumptions and track the bound separately from measured error. Otherwise retain structured residuals.

**Acceptance.** Evidence of support independence, distortion monitoring, rollback and requalification. Exceeding an upper-bound threshold triggers review, not proof that actual error exceeds the threshold.

**Entry points.** NCII-013, SPEC-011, EXT-005–006.

### OR-015 — Multi-source and multi-plane convergence (P1; C16–C17, H10)

**Residual.** Complementary cantilevers may meet at a useful interface, but incompatible perspectives, shared evidence and composition errors can defeat the apparent benefit.

**Relay.** Compare single-source extension with parallel, opposing, complementary, cross-plane and cross-support extension. Include a conventional multi-source retrieval or planning baseline and adversarially incompatible joins.

**Acceptance.** Joint qualification with explicit interface contracts and evidence dependencies; report incremental resolution value net of coordination cost.

**Entry points.** NCII-014, EX-010, EXT-006–007.

## 8. Open residual registry: LLMs and autonomous method learning

### OR-016 — LLM as a potential pioneer of implicit inheritance (P1; C15, H11)

**Residual.** LLM outputs can exhibit analogy, adaptation and method proposals. Behavioral success does not establish the internal mechanism, and plausible explanations are not independent evidence.

**Relay.** Compare direct LLM answers, structured inheritance interviews, non-LLM NCII and governed hybrid systems. Record model version, prompts, tools, costs and evaluation conditions. Use counterexamples and held-out tasks; do not require hidden chain-of-thought.

**Acceptance.** Reproducible behavioral evaluation, explicit uncertainty and externally qualified outputs. No model-generated assertion is promoted to an authoritative evidence root merely because it is fluent.

**Entry points.** NCII-015, SPEC-012, EX-011.

### OR-017 — Durable method and method-learning intelligence (P1; C18, H12)

**Residual.** A method learned on one task may overfit its fixture. A strategy for learning methods may improve short-term performance while increasing long-term maintenance cost.

**Relay.** Separate object, method and method-learning assets. Freeze development and held-out tasks; compare retention enabled versus disabled, with identical starting assets and budgets. Evaluate across successive task families and source revisions. Prevent evaluator-only information from entering the learner.

**Acceptance.** Versioned retained methods, held-out reuse traces, total lifecycle cost, failure cases and a clear distinction between external asset growth and parameter learning.

**Entry points.** NCII-016, EX-012, EXT-008.

### OR-018 — Collective intelligence circulation and AI-mediated Relay (P2; C11–C12, C15, C18; exploratory extension of H11–H12)

**Residual.** AI-mediated explanation may improve access to local intelligence, but it may distort the source, omit limitations or add verification cost. Growing Human–AI comparative advantage is a hypothesis, not a measured consequence of document production.

**Relay.** Compare static documents, search, AI explanation and structured portable Relay packages on matched recipient tasks. Evaluate comprehension, valid reuse, correction of misunderstandings, independent challenge and total human-plus-machine cost. Test portability across AI systems.

**Acceptance.** Consented, attributable contributions with source fidelity and qualification records. Separate expression maturity from evidence maturity; retain independent negative findings.

**Entry points.** EXT-007–008, NCII-004.

## 9. Cross-cutting exploratory Relay opportunities

Beyond the engineering registry, language, art, culture, biological behavior and subjective preferences offer valuable sources of candidate primitives. These are open research directions rather than claims that one computational mechanism explains all such phenomena.

A metaphor may transfer a relational pattern without transferring physical properties. A preference may be inherited as a contextual hypothesis without becoming a universal utility function. An animal behavior may motivate a computational model without establishing a biological implementation. Contributors should distinguish observed behavior, functional abstraction, proposed algorithm and evidence for mechanism.

A useful small contribution might document how a familiar cooking technique was adapted to a different ingredient, how a teacher borrowed a diagram from another discipline, or how a failed troubleshooting sequence changed a later decision. Preserve the source, changed conditions and what did not transfer. Avoid collecting identifiable private behavior without permission.

## 10. Dependency-aware Relay map

| MVP stage | Primary residuals | Hypotheses | Minimum handoff |
|---|---|---|---|
| MVP-0 | OR-002, 004, 010 | H07 | Asset schema, provenance and contract tests |
| MVP-1 | OR-001, 003, 005 | H01–H02 | Partial inheritance fixtures and scoring comparison |
| MVP-2 | OR-006–008 | H03–H05 | Directional, organizational and perspective tests |
| MVP-3 | OR-009–011 | H06–H07 | Exclusion, queue and provenance stress tests |
| MVP-4 | OR-012–015 | H08–H10 | Bounded GIC, independent support and join tests |
| MVP-5 | OR-016–018 | H11–H12 | Hybrid and longitudinal reuse evaluation |

The map is a suggested integration order, not a requirement that independent contributors wait for earlier stages. Parallel work is welcome when interfaces and assumptions are explicit. OR-018 remains exploratory; its human-participant evaluation requires an appropriate consent and ethics process.

## 11. Residual record and contribution contract

The following illustrative YAML is a proposed research record, not an implemented API. Identifiers remain stable across revisions; status and evidence are versioned.

```yaml
schema_version: '0.1.0'
residual_id: OR-013
version: 1
status: Open
priority: P0
classes: [Method, Evidence]
claim_refs: [C16, C17]
hypothesis_refs: [H08]
question: What qualifies a segment for recursive support?
scope: bounded synthetic GIC tasks
current_evidence_classes: [D, S]
evidence_refs: []
qualification: Inconclusive
permissions: []
dependencies: [OR-002, OR-004, OR-010]
proposed_probe: compare local reuse and recursive support gates
acceptance: no unauthorized recursive anchor in test fixtures
budget: null
owner: null
contributions: []
remaining_residuals: []
supersedes: null
```

An empty evidence reference list means that no specific evidence record has yet been attached to this illustrative entry. It does not authorize a qualification decision. Budget and ownership are intentionally unassigned.

A Relay submission should contain:

1. Residual ID, source release or commit, and contribution type.
2. Observation or question, target context, assumptions and relevant perspective.
3. Proposed intelligence fragment, transformation, algorithm, counterexample or correction.
4. Source attribution, evidence roots, dependencies and reuse permissions.
5. Reproduction instructions, environment, input fixtures and expected versus observed output where applicable.
6. Costs, limitations, failed attempts, qualification recommendation and remaining residuals.
7. Contributor attribution and licensing preferences consistent with applicable rights.

A minimal observation may omit implementation details if it clearly states its limitations. An experimental performance claim requires stronger documentation and appropriate comparison. The [ACM SIGIR artifact evaluation guidance](https://sigir.org/general-information/acm-sigir-artifact-badging/) provides a useful external reference for distinguishing accessible research artifacts from independently checked results. NCII does not claim ACM review or certification.

## 12. Relay workflow and anti-jamming

```text
receive contribution
  -> preserve original and assign versioned identifier
  -> check permission, scope, provenance and duplicates
  -> localize relevant residuals and dependencies
  -> select review or probe under MTE budget
  -> qualify, refute, defer or request clarification
  -> integrate through reversible versioned update if justified
  -> re-evaluate affected claims and downstream support
  -> publish remaining residuals and next Relay opportunities
```

Duplicate reports can help locate interest but do not create independent evidence. Conflicting reports should remain visible with their scopes. A contribution may be rejected for an interface mismatch without rejecting its underlying observation. A source revision may reopen a previously resolved residual. A contributor may propose an alternative architecture rather than implement the current one.

Keep review queues bounded and make deferred work visible. Do not equate contribution volume with research progress. Avoid public disclosure of private data, confidential source material or credentials. AI-generated contributions require the same provenance and qualification rules as human contributions; untrusted submitted text must not grant execution permissions.

## 13. How different participants can contribute

| Participant | Useful first Relay |
|---|---|
| Everyday observer | A small borrowing or adaptation case, including what failed |
| Educator or artist | A contextual analogy or style-transfer boundary |
| Domain specialist | A hidden prerequisite, counterexample or useful local method |
| Algorithm researcher | A formalization, competing baseline or impossibility result |
| Software engineer | A small executable fixture, schema validator or rollback test |
| AI researcher | A controlled LLM inheritance or distillation comparison |
| Independent evaluator | A reproduction attempt, leakage audit or negative result |
| Human–AI team | A portable research package with independently checked evidence |

Use the repository's contribution channel when available, or preserve a self-contained Relay package referencing the release. The [Relay invitation](../RELAY-INVITATION.md) and [relay directory](../relay/README.md) provide intended repository entry points. Do not assume that a submission has been reviewed or accepted until an explicit decision is recorded.

## 14. What counts as progress?

A useful Relay may resolve a gap, narrow a claim, reveal an invalid assumption, lower the cost of qualification, identify a better competing algorithm or show that a proposed extension is not worth pursuing. Each is potentially valuable intelligence when its scope and evidence are retained.

Track the number of residuals resolved in scope, reopened, deferred and newly discovered; report review cost, time to qualification, independent support acquisition and later reuse. Counts alone are not success measures: splitting a residual into many smaller records must not manufacture progress. Compare outcomes against the original task and research objectives.

The strongest prospective contribution of NCII is not that every weak inheritance will work, but that weak inheritance may provide a systematic way to propose the next step when strict transfer is unavailable. Whether that mechanism produces reliable, economical and durable intelligence growth is precisely what this Relay program invites the community to test.

> A research residual is not merely what intelligence has failed to explain. It is also a possible interface through which other intelligence can enter, challenge, support and extend the frontier.

## 15. Related research assets

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md)
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md)
- [Inheritance Primitives Registry](INHERITANCE-PRIMITIVES-REGISTRY.md)
- [Future Directions](../FUTURE-DIRECTIONS.md)

The roadmap, registry and repository-level navigation documents are intended companion assets. Their existence and all relative links should be checked in the assembled release. This document records proposed work; no experimental outcome or independent validation is implied by inclusion in the registry.
