# NCII-004 — Intelligence Transmission, Circulation and Inheritance

*From Everyday Knowledge Exchange to Growing Structural and Method Intelligence*

**Research series:** Node CCC Intelligence Inheritance (NCII)  
**Version:** v0.1.0  
**Status:** Research proposal and candidate engineering framework; not experimentally validated.

## Abstract

A teacher demonstrates a technique, a colleague borrows a useful fragment of a procedure, and a researcher adapts an idea from an unfamiliar discipline. In each case, intelligence moves between contexts, but movement alone does not explain what becomes usable, what changes, or what survives. This paper proposes treating intelligence transmission, circulation, inheritance and evolution as complementary perspectives on a continuous process rather than mutually exclusive categories. It introduces explicit operational states for that process, distinguishes the movement of representations from the qualification of capabilities, and proposes a versioned inheritance-edge model for Node CCC intelligence. Weak evidence can initiate exploration without establishing correctness. Low-cost exclusion, MTE-governed selection, Two-Ways CCC qualification and provenance control regulate the resulting candidate growth. The paper connects these mechanisms to Growing Intelligence Cantilevers, human–AI research collaboration and collective learning, and outlines experiments that could establish when circulation produces durable intelligence rather than duplication or learning congestion.

![Conceptual overview of intelligence transmission, circulation and evolution](../figures/Fig-004-Intelligence-Transmission-Circulation-and-Evolution.png)

*Figure 004. Proposed continuum from intelligence transmission to local evolution. The figure is a conceptual architecture, not empirical evidence.*

## 1. Intelligence rarely begins from nothing

Imagine a person learning to repair a bicycle. A friend explains how to diagnose a loose connection. A video demonstrates how to hold a tool. A previous experience repairing furniture suggests how to avoid damaging a fastener. None of these sources supplies the entire solution. Together, they may help the learner develop a method that did not previously exist in any single source.

The same phenomenon appears in education, engineering, scientific research, artistic creation and everyday conversation. We receive information, borrow fragments, imitate actions, modify procedures and occasionally discover new methods. Some of what arrives is immediately useful; some remains dormant; some must be rejected.

The central question is therefore not merely how intelligence travels. It is how intelligence becomes available for another intelligence to use, transform, qualify and extend.

NCII-002 calls attention to the small-change character of much everyday intelligence. NCII-003 distinguishes weak-evidence proposal generation from strict reasoning. This paper connects those ideas to the lifecycle of intelligence moving among nodes, subjects and organizational planes.

## 2. Four perspectives on a continuous process

| Perspective | Principal question | Illustrative event |
|---|---|---|
| Transmission | What representation moves from source to recipient? | A teacher sends a worked example. |
| Circulation | Through which nodes, subjects and contexts does it move? | Several learners exchange variants of the example. |
| Inheritance | What intelligence becomes usable in a target context, under what conditions? | A learner adapts one operation to a new problem. |
| Evolution | What changes or grows through use, qualification and feedback? | The learner develops a more general procedure. |

These perspectives overlap. A single event can be described as transmission from the source, circulation within a community, inheritance from the recipient, and evolution when viewed over time. No universal partition is required.

The distinction is nevertheless useful for engineering. A message delivered successfully is not necessarily understood. A procedure understood is not necessarily applicable. An applicable procedure is not necessarily safe to integrate into persistent method intelligence.

**Design principle: soft conceptual boundaries, explicit operational states.**

The purpose is not to impose a rigid vocabulary on ordinary intelligence. It is to make consequential computational transitions observable and controllable.

## 3. Representation movement versus capability acquisition

A representation can be copied exactly while its operational meaning changes. Conversely, a recipient can acquire a useful capability without reproducing the source representation exactly.

Consider a recipe. A learner may copy every instruction but lack the equipment or sensory judgment needed to execute it. Another learner may inherit only the principle of controlling heat gradually and apply it successfully to a different dish.

The first case exhibits high transmission fidelity but uncertain capability acquisition. The second exhibits partial, transformed inheritance despite low literal fidelity.

For NCII, an intelligence asset may include a CCC feature, constraint, operation, relation, comparison dimension, failure record, preference, procedure fragment or Calling Path. An asset is not assumed to be a self-contained executable capability. Its dependencies and context matter.

A useful engineering distinction is between representation availability, candidate usability, demonstrated usability within a stated scope, and persistent integration. These are not interchangeable measurements.

## 4. The Node CCC as source and recipient

Let a Node CCC A expose a versioned set of intelligence assets K_A. Let B denote a target Node CCC, P a Perspective and C the target constraints. A candidate inheritance operation may be written as

$$
K'_{B}=T_{A\to B,P}(\operatorname{Select}(K_A,M),C).
$$

Here M is a selection mask or structured selector, and T is a transformation that may preserve, adapt, compose or reinterpret the selected assets. The mask need not be a numerical vector. The result is a candidate, not a theorem or an automatically admitted asset.

A recipient may inherit an entire bounded asset, a fragment, a conditional rule, a transformed relation, or a negative lesson. Full inheritance is always relative to an explicitly defined asset boundary; it does not mean inheriting everything known by a source.

The target's existing intelligence is also part of the operation. Two recipients can receive the same source material and produce different useful results because their constraints, prior assets and objectives differ.

## 5. Weak evidence and directional inheritability

Similarity may suggest a source worth investigating. For a normalized similarity measure S_P, a candidate trigger may use

$$\theta_{min}<S_P(A,B)<1.$$

For a distance measure D_P, an analogous non-identical-neighbor trigger is

$$0<D_P(A,B)<\delta_{max}.$$

These are illustrative trigger conditions, not necessary conditions for every inheritance. Exact matches may also require qualification; distant analogies may be useful when structural evidence exists. Thresholds depend on the metric and task. Cosine similarity of one does not establish semantic or functional equivalence.

Define directed candidate inheritability as I_P(A→B | K,C), referring to selected intelligence K and constraints C. In general I_P(A→B | K,C) need not equal the reverse quantity. A successful operation for a large machine may be adaptable to a small machine, while the reverse transfer fails under load requirements.

Similarity is a retrieval signal. Inheritability is a context-dependent assessment of a proposed transfer. Neither alone establishes validity. NCII-005 and SPEC-002 develop this distinction further.

## 6. Operational lifecycle

A practical implementation should distinguish the following states even when ordinary language describes them all as learning or inheritance.

| State | Meaning |
|---|---|
| Received | Representation is available; no inheritance claim is implied. |
| Proposed | A specific source asset, target and mapping have been identified. |
| Excluded | A documented hard conflict or applicable rejection rule prevents this proposal. |
| Deferred | The proposal remains potentially relevant but is not selected now. |
| Selected | MTE has allocated a bounded qualification budget. |
| Probing | A controlled check, observation or experiment is underway. |
| Qualified | Evidence supports the stated use within explicit conditions. |
| Integrated | A versioned asset is admitted to the target's reusable intelligence. |
| Branched | A variant is retained separately rather than silently replacing the original. |
| Invalidated | New evidence defeats a previously recorded qualification. |
| Archived | The record is retained for provenance or future review without active use. |

Received is a transport-layer event; the remaining states describe the candidate inheritance lifecycle. A system need not instantiate an inheritance edge for every received message. Temporary borrowing may remain a scoped working operation without persistent integration.

A typical route is Received → Proposed → Selected → Probing → Qualified → Integrated. Exclusion and deferral can occur before expensive probing. A qualified result can be invalidated after deployment. Branching preserves alternatives when different conditions justify different methods.

The state of an asset must remain separate from its confidence score and from the scope of its evidence. A high score does not by itself authorize integration.

## 7. Intelligence Inheritance Edge (IIE)

An IIE is a proposed typed, directed and versioned relation between source and target intelligence. It may exist within a differential tree, across branches or between nodes not yet organized into a tree.

The following illustrative record is not a normative API schema; SPEC-003 will define the detailed contract.

```yaml
edge_id: IIE-demo-004
source_node: thermal-control-method@1
source_assets: [gradual-adjustment, feedback-check]
target_node: irrigation-control-method@0
perspective: feedback-control
inheritance_type: transformed-partial
transformation: adapt-control-variable-and-response-interval
applicability_constraints:
  - measurable-response
  - bounded-actuation
supporting_evidence: []
counterexamples: []
evidence_dependencies: [thermal-control-method@1]
unresolved_residuals: [response-delay, actuator-limits]
confidence: null
status: Proposed
version: 1
reversible: true
```

The record preserves what was borrowed, from where, why it was considered relevant, and what remains unknown. It does not claim that a thermal-control method has already been validated for irrigation.

If the source asset changes or is invalidated, dependent edges should be marked for impact analysis and, where necessary, requalification. Reversibility means that the integration can be withdrawn or superseded in the knowledge system; it does not imply that physical actions already taken can be undone.

## 8. Circulation across organizational structures

Differential trees provide useful routes for locating potential intelligence: upstream abstraction and origin exploration, downstream specialization and branching, sibling comparison, cross-branch borrowing, cross-level mapping and relational inheritance.

Yet circulation need not follow an existing tree. Weak-evidence networks can connect nodes before a common parent or organizational plane is known. Repeated qualified inheritance may suggest a new abstraction, but a new parent CCC requires its own qualification. Successful pairwise borrowing does not establish transitive membership or a valid hierarchy.

Different SOS Perspectives may expose different sources and destinations. Subject-to-behavior investigation and behavior-to-subject investigation can complement one another without being logical inverses. Two-Ways CCC can organize forward proposals and reverse checks while preserving the distinction between evidence and proof.

MES-SI offers a complementary source-discovery mechanism: a call can be directed toward multiple organizational planes, and their responses can be grouped before NCII selects candidate fragments. Circulation is therefore not restricted to a single predetermined route.

## 9. Circulation efficiency and the small-change hypothesis

A large, tightly coupled method may be expensive to transfer. A smaller fragment may be easier to locate, understand, adapt and qualify. However, decomposition can also remove essential context. A small fragment is not automatically cheaper or more valuable if it requires reconstructing hidden dependencies.

For an experimental window W, one possible efficiency measure is

$$
\eta_W=\frac{\sum_{j\in Q_W}V_j}{C_{retrieval}+C_{mapping}+C_{qualification}+C_{maintenance}}.
$$

Q_W is the set of distinct qualified assets within the window, V_j is a task-specific value measured on a declared common scale, and costs must be measured in compatible units or converted using a declared weighting scheme. The ratio is undefined when total cost is zero. Duplicate assets should not inflate the numerator. Delayed maintenance and invalidation costs should be tracked separately if they fall outside W.

This is an evaluation proposal, not a replacement for MTE. Different tasks may require a multi-objective evaluation rather than a single scalar. Relevant dimensions include latency, reuse, coverage, error severity, transformation effort and long-term maintenance.

The small-change hypothesis predicts that suitable partial assets can improve this efficiency under some conditions. It does not predict that smaller is always better.

## 10. MTE governance and low-cost exclusion

Open circulation creates opportunities, but unrestricted candidate admission can jam a learning system. NCII therefore distinguishes a permissive discovery boundary from a controlled learning boundary.

A proposed pipeline is:

```text
Receive / discover sources
  → generate scoped inheritance candidates
  → apply inexpensive exclusion and deduplication
  → select and allocate resources under MTE
  → qualify through bounded checks or experiments
  → integrate, branch, defer, invalidate or archive
  → monitor reuse and downstream consequences
```

Low-cost exclusion should remove clearly incompatible types, hard constraint violations, duplicates with no new residual, and previously refuted mappings under unchanged relevant conditions. A weak signal alone is not a hard conflict. A cheap exclusion rule should be auditable and subject to revision when its assumptions change.

MTE governs selection and resource allocation; a local similarity or inheritability score is only one input. The system should account for potential value, uncertainty, cost, risk, available alternatives and opportunity cost. This paper does not prescribe a universal numerical MTE formula.

Node and Link intelligence may perform local filtering where appropriate, while the Caller manages task-level trade-offs and escalation. High-consequence uses require domain-specific validation and authorization beyond the proposed generic lifecycle.

## 11. Provenance and the danger of false reinforcement

Suppose A transmits an unverified rule to B, B adapts it for C, and C returns a similar rule to A. The returning representation may look like independent confirmation. In fact, all three records may descend from one original assertion.

Intelligence can proliferate; original evidence must not be falsely multiplied by circulation.

An implementation should preserve source identifiers, versions, transformation history and evidence dependency groups. When two supporting records share an origin, they must not automatically be counted as independent observations. Unknown dependency should be represented as uncertainty rather than silently treated as independence.

A cycle in a circulation graph is not necessarily undesirable. Iterative teaching, correction and feedback can be productive. The problem is a cycle that generates false confidence, repeated work or uncontrolled admission. A bounded scheduler, deduplication, dependency-aware qualification and explicit residual tracking can help distinguish useful recurrence from recursive jam.

## 12. From circulation to Growing Intelligence Cantilevers

A research gap often lacks a complete source method. Waiting for a perfect transfer may prevent exploration altogether. NCII proposes that small inherited fragments can provide candidate extensions from an existing intelligence frontier.

Let K_t denote the current versioned intelligence structure, G_t its identified gaps, and F_t the frontier selected for exploration. A conceptual iteration is

$$
C_t=\operatorname{NCII}(F_t,G_t,P_t),\qquad
A_t=\operatorname{Select}_{MTE}(\operatorname{Exclude}(C_t)),
$$

$$
\Delta K_t^+=\operatorname{Qualify}(A_t),\qquad
K_{t+1}=\operatorname{Update}(K_t,\Delta K_t^+).
$$

Update may integrate, revise, branch or invalidate assets rather than simply append them. The frontier and gaps are recomputed after the update.

A qualified segment can serve as a new support for the next extension, within its established scope. Active support acquisition seeks additional observations, independent evidence, alternative perspectives or controlled experiments. A chain of weakly supported transformations must not become accepted merely because each step appears locally plausible.

This is the proposed Growing Intelligence Cantilever (GIC) mechanism. NCII-012 through NCII-014 develop its engineering structure, including cumulative distortion, path-level qualification and multi-source support. No performance advantage has yet been demonstrated.

## 13. LLM-mediated circulation and explicit SI learning

Language models can propose analogies, explain unfamiliar concepts, translate between representations and suggest fragments of procedures. These observable capabilities make LLMs useful candidates for mediating intelligence circulation. They do not establish that a model internally implements NCII or that its parameters change during a conversation.

A hybrid workflow could ask an LLM to identify the source fragment, explain the mapping, state what cannot be inherited, propose counterexamples and suggest a bounded test. SI components could then record the IIE, check constraints, allocate qualification resources and retain the resulting asset or failure record.

The LLM output is a candidate source, not independent confirmation of itself. Multiple generated answers may share training information or prompt dependencies. External observations and independently checkable tests remain important.

This division of labor may support active distillation of useful method fragments from implicit behavior into explicit, versioned structures. Its benefits and costs must be compared with LLM-only and SI-only baselines.

## 14. Human–AI collective learning and growing comparative advantage

The NCII research series itself offers a motivating observational case. Earlier SI work on CCC organization, differential trees, imitation, method learning, residual discovery and multi-plane search provides reusable assets for later investigations. A new question can activate and recombine these assets rather than requiring every concept to be reconstructed from scratch.

The collaboration may accumulate intelligence at three levels: object knowledge, reusable research methods, and methods for organizing future learning. The accumulated assets can include shared terminology, documents, counterexamples, repository conventions and research Calling Paths.

A useful hypothesis is that complementary human and AI capabilities, together with persistent external assets, can produce a growing comparative advantage in exploratory research. Here comparative advantage refers to task-relative complementary capabilities and opportunity costs, not a measured economic trade model.

This is not evidence that every generated research proposal is original or correct. Nor is it evidence of online model-parameter learning. Expression maturity can advance faster than evidence maturity. A growing research archive can also accumulate errors and maintenance burdens.

A DOI Relay Piece should therefore be viewed as both a research output and a potential input to future collective learning. External criticism, replication, alternative explanations and implementation experience are essential to the latter role.

## 15. A worked everyday example: borrowing a diagnostic method

Consider a learner who has used a divide-and-check procedure to locate a faulty connection in a simple electronic circuit. Later, the learner faces a software pipeline that produces an incorrect output.

The source intelligence is not the electrical procedure in full. The selected fragment is the idea of checking an intermediate boundary to narrow the location of a fault. The target mapping replaces physical measurement points with observable software interfaces.

A low-cost check asks whether the software pipeline has observable intermediate states. If not, direct inheritance is excluded or deferred pending instrumentation. If it does, a bounded experiment compares intermediate outputs against expected values. A successful result may qualify the fragment for pipelines with sufficiently observable and reproducible stages.

A counterexample is a distributed system whose failure depends on timing and interactions across stages. A simple divide-and-check strategy may miss the cause. This residual can motivate a branch that adds temporal tracing and cross-stage observations.

The example illustrates transmission of a principle, circulation across domains, partial inheritance and local method evolution. It is a hypothetical scenario, not a reported experiment.

## 16. Candidate experiments and testable hypotheses

A small MVP can use a curated collection of versioned source assets, target tasks, known incompatibilities, independent test cases and deliberately duplicated evidence records. Keep the task set, evaluation budget and access to source material comparable across groups.

| Group | Candidate mechanism |
|---|---|
| A | Direct whole-asset transfer with strict applicability checks |
| B | Similarity retrieval followed by whole-asset proposals |
| C | Partial and transformed inheritance with explicit qualification |
| D | Group C plus low-cost exclusion, MTE and provenance control |
| E | Group D plus recursive GIC extension and active support acquisition |

These are local experimental labels, not replacements for the repository-wide MVP group definitions. Separate development tasks from held-out evaluation tasks. Where possible, use independent reviewers and blinded outcome assessment. Record failures and abstentions as well as successes.

Candidate hypotheses:

- H04-A: Partial inheritance increases qualified task coverage at a matched error tolerance relative to whole-asset transfer.
- H04-B: Explicit lifecycle states reduce unqualified persistent integration relative to a system that admits retrieved assets directly.
- H04-C: Dependency-aware provenance reduces false reinforcement in cyclic circulation tests.
- H04-D: Low-cost exclusion and MTE improve qualified value per unit of total cost under a fixed resource budget.
- H04-E: Active support acquisition improves qualified frontier extension relative to recursive inheritance without new support, after accounting for additional cost.

Report coverage, false admission, false exclusion, qualification cost, duplicate rate, independent support, qualified extension depth, reuse and invalidation frequency. Specify uncertainty intervals and failure severity where the sample permits. Negative results may identify useful boundaries rather than invalidate every aspect of NCII.

## 17. Boundaries and related research

The proposed framework intersects with established research on analogical reasoning, case-based reasoning, transfer learning, knowledge representation, provenance, distributed cognition and organizational learning. It does not claim that intelligence transmission, partial transfer or collective learning are newly discovered phenomena.

Its proposed contribution is an SI-oriented integration: a Node CCC asset model, directional inheritance relations, explicit lifecycle states, differential-tree and non-tree circulation, MTE governance and recursive gap exploration.

Useful starting points for a subsequent literature review include Gentner's structure-mapping theory (1983), Aamodt and Plaza's case-based reasoning survey (1994), Pan and Yang's transfer learning survey (2010), Hutchins's *Cognition in the Wild* (1995), and the W3C PROV data model (2013). These are orientation references, not a systematic review or an originality determination.

Open residuals include the appropriate granularity of transferable intelligence, the measurement of circulation value, cross-perspective qualification, dependency tracking under incomplete provenance, and the long-term stability of recursive inheritance. Privacy, consent, licensing and access control also constrain what intelligence assets may legitimately circulate; technical inheritability does not imply permission to reuse.

## 18. Relay invitation and conclusion

Readers need not be AI specialists to contribute. Recall a time when an idea from one context helped you in another. What exactly was borrowed? What had to change? What failed? How did you know the adapted idea worked? Could another person reuse your experience without repeating your mistake?

A useful Relay record contains a source context, target context, selected fragment, transformation, constraints, observed outcome, counterexample and remaining question. Even a failed inheritance attempt can become valuable negative intelligence when its scope is documented.

Intelligence transmission, circulation, inheritance and evolution are complementary views of a growing process. Their conceptual boundaries may remain flexible while their computational states remain explicit. The engineering challenge is to preserve the freedom of exploration without confusing movement with learning, resemblance with validity, or proliferation with progress.

The value of circulating intelligence lies not only in how far it travels, but in what recipients can legitimately build from it — and what new intelligence can then become available to others.

## Repository connections

- [NCII-001 — Overview](NCII-001-Node-CCC-Intelligence-Inheritance-Overview.md)
- [NCII-002 — Small-Change Hypothesis](NCII-002-Everyday-Intelligence-and-the-Small-Change-Hypothesis.md)
- [NCII-003 — Beyond Strict Transfer](NCII-003-Beyond-Strict-Transfer-and-Syllogistic-Reasoning.md)
- [NCII-005 — Weak Evidence and Inheritability](NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md)
- [NCII-010 — MTE Governance](NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md)
- [NCII-012 — Gaps Cantilever Engineering](NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md)
- [SPEC-003 — Intelligence Inheritance Edge](../specs/SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md)
- [EXT-001 — Circulation Efficiency and Granularity](../extensions/EXT-001-Intelligence-Circulation-Efficiency-and-Granularity.md)
- [EXT-007 — Collective Intelligence Circulation](../extensions/EXT-007-Collective-Intelligence-Circulation-and-AI-Mediated-Relay.md)
- [Research hypotheses](../research/TESTABLE-HYPOTHESES.md)

*Forward references and Figure 004 are planned repository assets. This release-stage manuscript specifies candidate mechanisms and experiments, not completed implementations or validated findings.*
