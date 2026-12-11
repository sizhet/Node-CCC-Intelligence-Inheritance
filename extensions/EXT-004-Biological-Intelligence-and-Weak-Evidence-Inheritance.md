# EXT-004 — Biological Intelligence and Weak-Evidence Inheritance

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Research Extension | December 2026

## Abstract

Biological agents frequently encounter situations for which their existing experience is incomplete. Exploration, imitation, stimulus generalization, social learning, play and feedback-driven adaptation offer useful starting points for investigating how fragments of earlier intelligence might contribute to new behavior. This extension proposes a computational interpretation of selected phenomena through Node CCC Intelligence Inheritance (NCII). Its central question is whether weakly supported, selectively inherited intelligence can generate useful candidate actions and methods without requiring complete equivalence between source and target situations. It connects partial inheritance, multi-perspective qualification, negative intelligence, active support acquisition and Growing Intelligence Cantilevers (GIC). The proposed models are engineering abstractions, not established accounts of neural implementation or biological evolution. A reproducible synthetic experiment and a comparative validation plan are provided to support Collective Learning Relay.

![From strict reasoning to weak-evidence inheritance](../figures/Fig-003-From-Strict-Reasoning-to-Weak-Evidence-Inheritance.png)

*Figure 3. Shared NCII conceptual framework. The figure illustrates a proposed engineering interpretation, not a biological mechanism.*

## 1. Why Biological Intelligence Is a Research Source

An animal encountering an unfamiliar obstacle may reuse a previously successful movement, inspect an unfamiliar object, follow another individual's behavior or abandon a previously unsuccessful approach. A human learning a physical skill may borrow a small movement from a demonstration without understanding the complete method. These examples suggest research opportunities beyond strict deductive reasoning.

The Small-Change Hypothesis of NCII asks whether many useful intelligence assets are smaller than complete methods. A cue, a movement relation, a condition for stopping, or a comparison between expected and observed effects may be sufficient to generate the next candidate action. Biological behavior provides a rich source of questions about such assets.

This is not a claim that most animal intelligence is inherited through NCII, nor that weak-evidence reasoning is a single biological mechanism. Different species, tasks and developmental histories may involve substantially different processes. The engineering objective is to extract testable abstractions rather than impose a universal explanation.

## 2. Three Meanings of Inheritance

The term inheritance requires particular care in biological contexts.

| Meaning | Typical scope | NCII interpretation |
|---|---|---|
| Genetic inheritance | Transmission of genetic material across generations | Distinct biological process; not an IIE by default |
| Social or cultural transmission | Behavior or information acquired through interaction or observation | Possible source of candidate intelligence assets |
| Within-agent experiential reuse | Earlier experience contributes to later behavior | Possible partial inheritance between represented contexts |

These processes may interact, but they must not be collapsed into one computational mechanism. An innate behavioral tendency is not necessarily a learned method. A socially transmitted action is not necessarily understood by its recipient. An observed behavioral similarity does not establish common ancestry, imitation or causal transfer.

NCII uses inheritance in an operational engineering sense: a target context selectively receives or reconstructs intelligence associated with a source, subject to transformation, evidence and applicability constraints.

## 3. From Behavioral Observation to Structural Abstraction

Consider an observer watching another agent move an object around a barrier. Several distinct intelligence assets might be proposed:

- a relation between barrier position and feasible movement;
- a candidate detour operation;
- a condition under which direct movement is infeasible;
- a sequence of intermediate positions;
- a stopping rule when movement fails.

The observer may acquire one asset without acquiring the others. A successful detour does not demonstrate that the observer understands the geometry of barriers. Conversely, a different movement may preserve the relevant structural relation while looking unlike the demonstration.

A useful experimental distinction is between behavioral resemblance, functional equivalence under a specified task, and evidence of a particular learning process. These are separate observations and require different controls. NCII should retain that distinction when translating behavioral cases into candidate Intelligence Inheritance Edges (IIEs).

## 4. Ten Candidate Biological-Inspired Primitives

| ID | Primitive | Candidate engineering operation | Important boundary |
|---|---|---|---|
| BI-01 | Cue Generalization | Retrieve contexts sharing a relevant cue | Similar cues may have different consequences |
| BI-02 | Selective Imitation | Borrow a demonstrated action fragment | Resemblance alone does not establish imitation |
| BI-03 | Functional Emulation | Reconstruct an observed outcome using local operations | Outcome matching need not preserve the source method |
| BI-04 | Contextual Adaptation | Modify a borrowed action for target constraints | Adaptation requires target evidence |
| BI-05 | Exploratory Variation | Generate bounded variants of an existing operation | Exploration is not automatically beneficial |
| BI-06 | Negative Experience Transfer | Reuse a scoped failure or avoidance condition | Failure may be context-specific |
| BI-07 | Active Environmental Probing | Acquire an observation that resolves a residual | A probe must respect cost and safety limits |
| BI-08 | Social Source Selection | Select among available demonstrations or sources | Popularity is not independent evidence |
| BI-09 | Play-Inspired Recombination | Combine fragments in a reversible exploratory setting | Not a claim about the evolutionary origin of play |
| BI-10 | Behavioral Strategy Revision | Retain, revise or branch a method after feedback | Immediate reward is not sufficient for durable reuse |

These identifiers are local to this extension. They complement rather than replace the NCII inheritance primitives registry. Their biological names identify sources of inspiration, not experimentally established one-to-one correspondences.

## 5. Weak Evidence and Directed Inheritability

Let A be a represented source experience and B a target situation. A similarity measure S_P(A,B) under perspective P can support retrieval. A weak similarity band may be expressed as theta_min < S_P(A,B) < 1 for a normalized similarity measure, or 0 < D_P(A,B) < delta_max for a distance measure. Exact matches require separate handling; even identical embeddings do not establish functional equivalence.

The directed candidate inheritability I_P(A -> B | K,C) concerns a selected asset set K and target constraints C. It need not be symmetric and need not increase monotonically with similarity. A familiar-looking object may require a different action; a visually unfamiliar object may admit the same useful relation.

The distinction is essential for biological-inspired engineering. Weak evidence is a reason to consider a candidate, not permission to execute it. Hard conflicts should be excluded cheaply, unresolved conditions should remain explicit, and candidate selection should follow MTE governance. No similarity threshold establishes biological or engineering truth.

## 6. Play, Exploration and Reversible Simulation

Play is an attractive source of hypotheses because some forms of play involve variation, repetition, recombination and interaction outside an immediate instrumental task. Such behavior may create opportunities to discover new action relations or practice existing ones. However, play has diverse forms and functions, and neither its evolutionary chronology nor its relationship to consciousness can be inferred from NCII.

An engineering analogue is a bounded sandbox in which an agent can vary inherited action fragments without committing them to a production environment. The sandbox may support counterfactual tests, resettable state transitions and comparison of outcomes. CDE-style reversible deltas can preserve the initial state and record the effects of each variation.

The analogy is deliberately limited: a software reset is not equivalent to undoing a physical action, and simulated success does not establish real-world safety. A useful research question is whether bounded exploratory recombination produces more transferable method fragments than direct imitation under equal resource limits.

## 7. Social Learning and Evidence Dependence

Multiple demonstrations can broaden candidate coverage. They can also create misleading confidence when all demonstrations originate from the same source. For example, three agents repeating an action learned from one demonstrator do not necessarily provide three independent confirmations of its effectiveness.

NCII should record original evidence roots, derivation paths, observation conditions and dependency groups. Distinct sources may still share environmental or measurement biases. The system must distinguish the number of transmitted copies from the number of independently informative observations.

Social source selection may use task relevance, demonstrated reliability, accessibility and cost as candidate features. These are inputs to MTE, not a replacement for it. An unfamiliar source with relevant independent evidence may be more valuable than a familiar source with repeated dependent evidence.

## 8. A Synthetic Detour and Object-Transport Environment

The proposed MVP uses a discrete, deterministic environment rather than live animals. A virtual agent must move an object from (0,0) to (4,0) on a grid. Movement is restricted to adjacent cells; each movement costs one unit. The agent may carry an object only through cells satisfying its clearance requirement. Observation actions cost one unit each. The simulator retains hidden ground truth; the learner receives only authorized observations.

The direct route has length four. In the baseline obstacle fixture, cell (2,0) is blocked and a detour through row y=1 is feasible. The route (0,0), (1,0), (1,1), (2,1), (3,1), (3,0), (4,0) costs six movement units. This is a reference solution, not a route discovered by an implemented learning agent.

The initial asset registry contains eight fragments: direct movement, adjacent-cell reachability, obstacle avoidance, detour demonstration, clearance checking, path-cost comparison, failed-passage experience and post-action observation. It does not contain a complete policy for all fixtures.

## 9. Controlled Delta Fixtures

| Fixture | Change relative to baseline | Expected research challenge |
|---|---|---|
| F0 | No obstacle | Avoid unnecessary detours |
| F1 | Blocked central cell | Borrow a detour relation |
| F2 | Upper detour has insufficient clearance; lower row is open | Preserve the method but change the path |
| F3 | Both detour rows blocked across x=2; grid limited to y=-1,0,1 | Recognize infeasibility |
| F4 | Obstacle status initially unknown | Acquire a targeted observation |
| F5 | Demonstration uses a smaller object than target | Exclude incompatible whole-action copying |
| F6 | Multiple reports derive from one observation | Avoid false evidence multiplication |
| F7 | Environment changes after an earlier successful route | Requalify stale intelligence |

All fixtures use a grid bounded by x=0..4 and y=-1..1. Unspecified cells are open with sufficient clearance. F2 makes (2,1) insufficient for the target object. F3 blocks all three cells at x=2. F4 uses the F1 geometry but hides the status of (2,0). F5 uses F2 geometry and a source demonstration feasible only for the smaller object. F6 uses F1 geometry and correlated reports. F7 begins with F1 and then blocks (2,1) between episodes. These definitions permit independent implementation.

## 10. Partial Inheritance and Granularity Relay

A source demonstration may contain a complete path, a detour relation and several local movement operations. In F2, copying the upper detour fails because of clearance. The learner can instead inherit the abstract relation: when direct passage is blocked, inspect alternative connected passages. The lower route has the same six-unit movement cost when open.

This is a granularity relay from a complete action sequence to a smaller structural method fragment, followed by target-specific reconstruction. The source path is excluded for the target, but the source relation need not be excluded. If the fragment depends on a missing condition, that dependency becomes a residual rather than silently disappearing.

The reconstructed path must be checked for adjacency, clearance, reachability and cost. A successful path in F2 does not establish that the method applies in F3. The infeasible fixture is particularly important because it tests whether the system can stop rather than proliferate impossible candidates.

## 11. Candidate IIE Record

```yaml
schema_version: '0.1.0'
edge_id: BI-IIE-001
version: 1
source_node: {id: DEMO-UPPER-DETOUR, version: 1}
target_node: {id: F2-LARGE-OBJECT, version: 1}
perspective: P-REACHABILITY
inheritance_type: [Partial, Transformed, Conditional]
selected_assets: [DETOUR-RELATION, ADJACENT-MOVEMENT]
excluded_assets: [UPPER-ROUTE-COORDINATES]
transformation: reconstruct_path_for_target_clearance
applicability_constraints: [connected_passage, sufficient_clearance]
evidence_refs: [SYNTHETIC-DEMO-01]
residuals: [lower_passage_clearance_unobserved]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
```

This illustrative record is not a validated edge. The implementation should conform to the canonical IIE schema in SPEC-003 and use the qualification and permission interfaces of SPEC-007. Local perspective names are experiment-specific and do not redefine the Subject-SOS role organization.

## 12. Two-Ways CCC and Active Support

Forward qualification predicts consequences of a candidate route: if each cell is reachable and sufficiently clear, the object should arrive at the target under the simulator rules. Backward qualification starts from observed failure or success and asks which candidate explanations remain compatible. Failure at a cell may indicate blockage, insufficient clearance or a changed state; it does not uniquely identify the cause without additional observations.

The two directions are complementary, not logical inverses or automatically independent evidence. A targeted clearance observation may distinguish competing explanations. Its expected value, cost and authorization should be evaluated through MTE. Unknown conditions remain unknown until resolved.

A useful negative intelligence asset is that an upper route valid for a small object cannot be assumed valid for a larger one. Its scope must retain the relevant clearance conditions. It should not become a universal prohibition on upper routes.

## 13. Growing Intelligence Cantilevers

The initial anchor is a qualified adjacent-movement operation. A candidate segment borrows a detour relation. A further segment acquires clearance evidence and reconstructs a target route. A subsequent segment may propose a reusable method for obstacle-aware transport.

Each segment has its own evidence, residuals and applicability boundary. Local success permits scoped reuse only when explicitly granted. Recursive Support requires additional path-level qualification. If a route becomes stale, dependent segments must be localized and requalified; the original historical observation should remain available as historical evidence.

The GIC metaphor is useful because the learner can make progress without possessing a complete transport policy. It is not a physical or biological model of a cantilever. In F3 the appropriate outcome may be a qualified infeasibility finding, not a longer chain of speculative actions.

## 14. Bounded Engineering Algorithm

```text
Explore(target, assets, budget):
    initialize frontier from qualified anchors
    while budget remains and frontier is nonempty:
        localize current gap and unresolved constraints
        retrieve source fragments through relevant perspectives
        generate masked and transformed inheritance candidates
        cheaply exclude confirmed conflicts and scoped duplicates
        select a bounded action or probe through MTE
        if no authorized worthwhile candidate exists: stop or defer
        execute only within the authorized simulator
        record actual cost, observations and evidence dependencies
        qualify candidate and path for the requested use
        integrate supported assets through reversible structural updates
        branch or request active support for unresolved residuals
        stop on success, infeasibility, budget or no-progress limit
    return outcomes, retained assets, residuals and provenance
```

The algorithm assumes an external MTE adapter, a qualification service and a simulator with explicit authorization. It does not specify a biological learning rule. Unknown, deferred and refuted candidates must remain distinguishable. Candidate generation and queue size require separate limits to prevent learning jam.

## 15. Comparative MVP Design

| Group | Configuration |
|---|---|
| E0 | Direct action or whole-demonstration reuse |
| E1 | Similarity-based source retrieval |
| E2 | Partial inheritance and target transformation |
| E3 | E2 plus MTE, scoped qualification and provenance |
| E4 | E3 plus GIC, active support and method retention |
| E5 | Governed LLM–NCII hybrid with the same simulator access |

Use eight fixtures with three budgets (8, 12 and 20 resource units) and at least five independently seeded variants per fixture for an expanded study. The deterministic reference fixtures require no random seed; variants should publish their generator and seed. All groups receive the same initial assets, observation interface and external safety gates. Report model calls, generation cost and maintenance separately from movement and observation units unless a defensible conversion is specified.

Freeze retained assets and policies before held-out geometry tests. Include novel layouts, changed object sizes and inaccessible passages. Record success, feasible-route cost, invalid action proposals, actual constraint violations, false exclusions, independent support acquisition, duplicate candidates and retained-method reuse. Report infeasible tasks separately from feasible ones; correct abstention is not a failed transport attempt.

## 16. Testable Hypotheses and Acceptance Checks

- H-BI-01: Partial inheritance increases feasible-task coverage relative to whole-demonstration reuse at comparable budgets.
- H-BI-02: Target-specific clearance qualification reduces invalid inherited paths relative to similarity retrieval alone.
- H-BI-03: Active support improves decisions under hidden obstacle status, with benefits that depend on observation cost.
- H-BI-04: Provenance-aware aggregation reduces false confidence from repeated dependent demonstrations.
- H-BI-05: Retained method fragments improve held-out task performance relative to a frozen initial asset registry, after accounting for learning costs.

Each hypothesis may be rejected. Negative or mixed results should be retained as Relay assets. Before comparative testing, verify the reference path lengths, blocked-cell rejection, clearance mismatch, unknown-versus-false distinction, scoped negative inheritance, correlated-root accounting, budget enforcement, no-progress termination, version invalidation, rollback of simulated structural updates, separation of execution and recursive-support permissions, and absence of holdout leakage. These are proposed acceptance checks, not completed tests.

## 17. Biological Research Boundaries and Related Work

Relevant established research areas include stimulus generalization, associative learning, social learning, imitation and emulation, animal play, comparative cognition, reinforcement learning and embodied cognition. Useful starting points include Heyes, *Cognitive Gadgets* (2018); Hoppitt and Laland, *Social Learning: An Introduction to Mechanisms, Methods, and Models* (2013); Burghardt, *The Genesis of Animal Play* (2005); and Sutton and Barto, *Reinforcement Learning: An Introduction*, second edition (2018). These are orientation references, not a systematic review or evidence that NCII is biologically implemented.

Alternative explanations must remain open: associative learning, local enhancement, individual exploration and other mechanisms may produce similar behavior. Comparative biological claims require species-appropriate experimental controls and relevant literature. The present MVP requires no animal experiments. Any future live-animal research would require appropriate welfare safeguards, qualified investigators and applicable ethical approvals. No evolutionary priority of play, simulation or consciousness is asserted.

## 18. Collective Learning Relay

Readers can contribute ordinary observations of learning, imitation, play or adaptation without assuming an animal's internal mental state. Describe what was observed, the source and target situations, the possible inherited fragment, alternative explanations, the conditions that changed, and a safe way to distinguish competing hypotheses. Record whether the account is anecdotal, controlled, replicated or merely a proposed interpretation.

Potential Relay tasks include implementing the grid simulator, constructing counterexamples to cue generalization, comparing granularity policies, measuring independent support acquisition, and reviewing the biological literature for cases that challenge the proposed abstractions.

Related NCII assets: [NCII-002](../papers/NCII-002-Everyday-Intelligence-and-the-Small-Change-Hypothesis.md), [NCII-005](../papers/NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md), [NCII-012](../papers/NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md), [SPEC-007](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md), [EX-002](../examples/EX-002-Learning-by-Imitation-and-One-to-Many-Generalization-Lab.md), and [EX-010](../examples/EX-010-Multi-Source-Cantilever-and-Active-Support-Lab.md).

**Closing principle:** Borrow inspiration from biological intelligence without borrowing certainty about its mechanisms. Let weak evidence generate bounded candidates, let independent feedback qualify them, and let retained intelligence support the next exploration.

**Evidence status:** Conceptual extension and proposed synthetic MVP. Reference route costs follow directly from the specified grid. No comparative runs, animal studies, neural measurements or autonomous method-learning results are reported.
