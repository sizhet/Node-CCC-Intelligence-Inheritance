# NCII-003 — Beyond Strict Transfer and Syllogistic Reasoning

**Node CCC Intelligence Inheritance (NCII)**  
**Version:** v0.1.0 · December 2026  
**Status:** Research proposal and candidate engineering model

## Abstract

A child learns to open an unfamiliar container by borrowing a movement used on a familiar one. An engineer adapts a scheduling technique from a different industry. A detective uses a behavioral clue to propose a possible explanation. None of these activities requires a complete deductive proof before a useful candidate can be generated. Yet none guarantees that the borrowed intelligence will work.

This paper extends the relatively strict hierarchical transfer and syllogistic candidate-generation mechanisms of Structural Intelligence (SI) toward a broader framework of Node CCC Intelligence Inheritance (NCII). It distinguishes deductive entailment from structural proposal generation, and separates similarity from directed, conditional inheritability. It proposes a family of inheritance operations within and beyond differential trees, governed by low-cost exclusion, MTE selection, Two-Ways CCC qualification and reversible learning admission. The objective is not to weaken logic, but to enlarge the space of useful proposals while preserving the discipline required to test them. The resulting framework provides candidate engineering primitives for growing methods and exploring intelligence gaps. Its effectiveness remains to be established experimentally.

![From strict reasoning to weak-evidence inheritance](../figures/Fig-003-From-Strict-Reasoning-to-Weak-Evidence-Inheritance.png)

*Figure 003. Proposed relationship between strict reasoning, weak-evidence candidate generation and governed qualification. The figure is a conceptual architecture, not an experimental result.*

## 1. Introduction: reasoning before certainty

When we encounter an unfamiliar problem, we rarely start with a complete theory. We remember something similar, borrow a fragment of a previous solution, try a familiar action under changed conditions, or ask whether a known relationship might also hold here.

A teacher demonstrates one example and invites students to solve another. A mechanic recognizes a symptom that resembles an earlier failure. A designer borrows the arrangement of a natural structure without reproducing its material or biological function. These activities are not necessarily defective versions of deduction. They serve a different purpose: generating possibilities worth examining.

The distinction matters for AI engineering. A system that admits only already-proven relationships may be reliable within its established domain but poorly equipped to explore gaps. A system that treats every resemblance as knowledge may explore widely but contaminate its learning assets. NCII proposes a middle path: permissive but bounded proposal generation, followed by selective and explicit qualification.

## 2. What relatively strict transfer means

In SI, a differential tree organizes CCC nodes according to a declared Perspective and meaningful differences. A membership or subsumption relationship may provide a relatively strong structural basis for proposing that an intelligence asset associated with one node is applicable to another.

The adjective *strict* must be interpreted carefully. It describes the structural basis of the candidate, not necessarily the truth of the transferred proposition. Membership alone does not establish that every property, method or historical observation attached to a parent applies to every child.

For example, a parent category of pumps may contain an inspection procedure. A particular pump belongs to that category. The procedure is a reasonable candidate for inheritance, but its applicability still depends on pump design, operating state, safety requirements and the scope of the procedure.

We therefore distinguish:

- **Logical inheritance:** a conclusion entailed by explicitly stated premises under a valid inference rule.
- **Structural transfer:** a candidate supported by a declared organizational relationship.
- **Operational inheritance:** an asset selected, transformed and qualified for a target context.

The first is a matter of entailment. The second is a proposal mechanism. The third is an engineering lifecycle. They can cooperate without being conflated.

## 3. Syllogistic reasoning and its boundary

A classical categorical syllogism can be expressed as:

$$
\forall x\,[A(x)\Rightarrow B(x)],\qquad
\forall x\,[B(x)\Rightarrow C(x)]
$$

Therefore:

$$
\forall x\,[A(x)\Rightarrow C(x)].
$$

This is valid when the predicates, quantifiers and premises retain their meanings. It does not establish the truth of the premises themselves.

A structural chain may resemble this pattern without satisfying it. Suppose A belongs to B under one Perspective, and B resembles C under another. Neither resemblance nor a change of Perspective supplies the missing universal implication. The chain may still generate a useful candidate, but it cannot be reported as a deductive conclusion.

Consider three statements:

1. All objects satisfying a formally specified interface support operation O.
2. Object X satisfies that interface.
3. X supports O.

The conclusion follows if the premises are true and the interface specification is sufficient. In contrast, if X merely resembles an object supporting O, the conclusion becomes a proposal requiring qualification.

NCII preserves this distinction throughout its data model. An evidence label must identify whether a relationship is entailed, observed, structurally proposed, analogically proposed or unresolved.

## 4. Everyday reasoning beyond strict chains

| Everyday activity | Candidate computational interpretation | Principal limitation |
|---|---|---|
| Borrowing a familiar trick | Select a local intelligence asset | Context may differ |
| Learning by imitation | Map an action or process fragment | Hidden prerequisites may be absent |
| Generalizing from one example | Propose a shared parent or rule | One case does not establish universality |
| Investigating a symptom | Retrieve candidate causes or subjects | Multiple explanations may fit |
| Using a metaphor | Project selected relational structure | Literal properties need not transfer |
| Learning from failure | Transfer a constraint or exclusion rule | Failure conditions may have changed |
| Combining several examples | Compose complementary assets | Interactions may invalidate components |

These are candidate families, not an exhaustive taxonomy of human cognition. Their value is that ordinary readers can recognize them, contribute counterexamples and help refine computational abstractions.

## 5. From binary membership to weak evidence

Let A and B be Node CCCs and P a declared Perspective. A normalized similarity score may trigger exploration when

$$
\theta_{\min,P}<S_P(A,B)<1.
$$

For a distance measure, the analogous illustrative trigger is

$$
0<D_P(A,B)<\delta_{\max,P}.
$$

These intervals describe one weak-evidence search region, not universal admission criteria. Exact matches may also require qualification; remote candidates may be discovered through relational or cross-Perspective search. Cosine similarity of one is not proof of semantic equivalence, and cosine distance conventions must be declared. Thresholds depend on representation, task and calibration.

The more important quantity is directed inheritability:

$$
I_P(A\rightarrow B\mid K,C),
$$

where K identifies the intelligence asset under consideration and C denotes target conditions and constraints. This quantity is a proposed assessment interface, not an established probability.

Similarity can be symmetric while inheritability is asymmetric. Two machines may share a diagnostic procedure in one direction but not the other because only one has the required sensors. Conversely, two superficially different domains may share a useful scheduling invariant.

## 6. Partial, conditional and transformed inheritance

Represent a source node's available assets as a collection

$$
\mathcal K_A=\{k_1,\ldots,k_n\}.
$$

A candidate transfer selects a subset M and applies a transformation T:

$$
\widehat K_B=T_{A\rightarrow B,P}(\operatorname{Select}(\mathcal K_A,M)).
$$

The hat marks a candidate, not an admitted asset. Selection may operate on features, constraints, methods, relational patterns, historical failures or calling-path fragments. Transformation may rename roles, change units, adapt parameters or replace an operation with a target-compatible counterpart.

Full inheritance is always relative to a declared asset scope. It does not mean copying everything known about a source node. Partial inheritance may be preferable when only a small fragment is relevant. Conditional inheritance preserves prerequisites; transformed inheritance records what changed; composite inheritance combines several sources; negative inheritance borrows a failure or exclusion condition rather than a successful action.

An inherited asset must retain its source version, target context, transformation, evidence and unresolved residuals. Otherwise subsequent reuse cannot distinguish the original intelligence from later adaptations.

## 7. Multi-directional inheritance within differential trees

A differential tree is not merely a downward inheritance mechanism. It can support several distinct candidate operations:

| Direction | Candidate purpose |
|---|---|
| Upstream | Discover an abstraction, origin or reusable common structure |
| Downstream | Explore specialization, application or a new outlet |
| Sibling | Borrow a local asset from a neighboring node |
| Cross-branch | Discover a remote but structurally compatible fragment |
| Cross-level | Transfer a pattern across different granularities |
| Relational | Borrow a relationship or organization pattern rather than a node property |

Upstream exploration does not prove a common parent. Downstream exploration does not prove that a proposed child exists or is useful. Sibling membership does not guarantee compatibility. Each operation generates a typed candidate with its own conditions.

A Perspective defines which differences are meaningful. A tree organized by physical construction may support different transfers from a tree organized by operational behavior. The system should preserve the Perspective of every relationship rather than silently combining incompatible classifications.

## 8. Inheritance without an existing tree

Many valuable analogies appear before a useful hierarchy exists. NCII therefore proposes weak inheritance networks as an additional organizational substrate.

A node pair may be linked by a candidate Intelligence Inheritance Edge (IIE), even when neither is assigned to a common parent. Repeated successful transfers can motivate a candidate abstraction. Counterexamples may instead reveal a necessary distinction or a different Perspective.

A possible organizational progression is:

Unorganized CCC space → weak inheritance network → candidate organization → qualified differential tree.

This is not a mandatory sequence. Some relationships are better retained as typed graph edges. A tree should be created only when its organizational benefits justify its maintenance cost and its membership conditions can be adequately specified.

The important reversal is that organization enables inheritance, while qualified inheritance experience may also enable organization. This is a research hypothesis, not a demonstrated tree-discovery algorithm.

## 9. Relational and path intelligence

Suppose a source contains a relationship R between A1 and A2. Target nodes B1 and B2 have candidate alignments with the respective source nodes. We may propose

$$
R(A_1,A_2),\quad A_1\sim_P B_1,\quad A_2\sim_P B_2
\quad\leadsto\quad \widehat R'(B_1,B_2).
$$

The symbol $\leadsto$ means candidate generation, not implication. Qualification must examine role correspondence, direction, preconditions, temporal ordering and relevant invariants.

For example, a software dependency graph and a manufacturing workflow may share a precedence pattern. The pattern may transfer while execution times, resource constraints and failure semantics do not.

A path can likewise contain inheritable intelligence: the order of observations, the choice of a diagnostic test, or the decision to abandon an unproductive branch. This connects NCII to method learning, where a useful asset may be a sequence of calls rather than a single conclusion.

## 10. Two-Ways CCC and investigation

Investigation illustrates why forward and reverse exploration should cooperate without being treated as logical inverses.

A subject's known characteristics may suggest possible behaviors. An observed behavior may suggest possible subjects or causes. The latter is generally abductive candidate generation, not deductive inversion. If a condition can produce a symptom, observing the symptom does not establish that condition.

Two-Ways CCC can organize complementary retrieval and qualification: forward projection tests expected consequences; reverse exploration identifies alternatives and missing prerequisites. A candidate that survives both directions may deserve further testing, but correlated evidence must not be counted twice.

Different SOS role Perspectives may reveal different residuals. A subject-oriented organization can expose capability and constraint information, while an object- or behavior-oriented organization can expose observable effects. Their complementarity is an engineering opportunity, not a guarantee of independent evidence.

## 11. MTE-governed selection and low-cost exclusion

An expanded proposal space is useful only if it remains manageable. NCII does not replace MTE with a similarity threshold or a local ranking score. MTE governs which candidates deserve resources under the current objectives and constraints.

The proposed pipeline is:

```text
Strict and weak-evidence candidate generation
    -> low-cost exclusion and duplicate detection
    -> MTE selection / deferment / resource allocation
    -> controlled qualification and probing
    -> admission, revision, branching or rejection
    -> versioned learning assets and residuals
```

Hard constraint violations, incompatible interfaces and previously refuted candidates under unchanged conditions should be removed early. A candidate lacking sufficient evidence should normally be deferred rather than falsely declared impossible. A low-similarity candidate with potentially high value may warrant a cheap probe; a high-similarity candidate with no incremental value may not warrant further computation.

A local score may combine structural alignment, evidence, conflict and transformation cost, but its weights require calibration and its output is not automatically a probability or a final MTE decision.

## 12. Anti-jamming and evidence discipline

Weak-evidence inheritance introduces risks of candidate explosion, qualification backlog, structural pollution and recursive evidence inflation. Consider A borrowing from B, B borrowing from C, and C later borrowing from A. The cycle may circulate a useful asset, but it cannot create three independent observations from one original observation.

An IIE should therefore retain source and target identifiers, asset scope, Perspective, transformation, evidence dependency identifiers, constraints, status, version and rollback information. Candidate states must remain distinguishable from qualified and integrated states.

A qualification record should also specify its scope. A method tested in one context is not thereby validated for all descendants or neighboring nodes. Source revisions should trigger targeted requalification when dependencies are affected.

Intelligence may proliferate through inheritance. Original evidence must not be artificially multiplied through circulation.

## 13. A worked example: borrowing a diagnostic method

Consider a hypothetical laboratory with two devices: a liquid pump and a cooling fan. A historical pump diagnostic method contains four assets: check supply, compare command with response, inspect fluid pressure, and isolate mechanical obstruction.

The target fan shares a command-response relationship but lacks a fluid pressure interface. Its failure may also involve a different mechanical design.

| Source asset | Candidate target use | Initial disposition |
|---|---|---|
| Check supply | Check compatible electrical supply | Select for qualification |
| Compare command with response | Compare commanded speed with measured speed | Select for qualification |
| Inspect fluid pressure | Directly apply pump pressure procedure | Exclude: interface absent |
| Isolate obstruction | Inspect target-specific obstruction conditions | Transform and qualify |

The resulting candidate method is neither a complete copy nor a syllogistic conclusion. It is a partial, conditional and transformed inheritance. A controlled lab test could establish whether the candidate improves diagnostic localization relative to a baseline. No test is claimed to have been performed here.

The example also illustrates a new residual: if the fan has no speed sensor, the command-response method requires another observation channel. That gap can trigger active support acquisition rather than unsupported inference.

## 14. From inheritance to growing intelligence cantilevers

A gap often exists precisely because no complete method or established structural path is available. Waiting for a fully qualified solution may prevent exploration from beginning.

NCII proposes that small inherited assets can serve as candidate cantilever segments extending from an established intelligence frontier. After exclusion, MTE selection and qualification, a useful segment may become a new local support for further exploration.

Let $K_t$ denote the current intelligence state and $G_t$ the identified gaps. A proposed recursive process is

$$
C_t=\operatorname{NCII}(\partial K_t,G_t,P),
$$

$$
A_t=\operatorname{Select}_{MTE}(\operatorname{Exclude}(C_t)),
$$

$$
K_{t+1}=\operatorname{Update}(K_t,\operatorname{Qualify}(A_t)).
$$

Update may integrate, revise, branch or invalidate assets. It is not unconditional accumulation. Each new segment must be qualified for its own use, and the path must be checked for cumulative distortion. Independent observations, controlled experiments and cross-Perspective support can prevent a chain of weak proposals from becoming a self-supporting fiction.

This is a candidate engineering skeleton for Gaps cantilever exploration, developed further in NCII-012 and NCII-013.

## 15. LLMs as potential pioneers

LLMs frequently produce analogies, examples, alternative explanations and adaptations of familiar methods. These observable behaviors make them useful candidate generators for NCII. They do not establish that an LLM internally implements CCCs, differential trees or the proposed inheritance operators.

A hybrid system could ask an LLM to identify the source asset, target correspondence, transferable fragment, excluded properties, prerequisites and counterexamples. SI could then organize these proposals as explicit, versioned objects and qualify them against available evidence.

Active distillation should preserve uncertainty and provenance rather than merely converting fluent explanations into accepted rules. The value of the hybrid architecture must be measured against both LLM-only and non-LLM baselines.

## 16. Relationship to established research

NCII overlaps with established traditions in analogical reasoning, case-based reasoning, abductive inference, default reasoning, transfer learning and knowledge representation. The proposed contribution is not the invention of analogy or non-deductive reasoning. It is an attempt to organize diverse inheritance activities around Node CCC assets, typed relations, Perspective-dependent organization, governed qualification and recursive method growth.

Useful starting points include Gentner's structure-mapping theory (1983), Aamodt and Plaza's case-based reasoning framework (1994), Reiter's logic for default reasoning (1980), and Pan and Yang's survey of transfer learning (2010). These are orientation references rather than a systematic novelty assessment. A broader comparison belongs in the repository's baselines and related-work document.

## 17. Testable hypotheses and MVP

Construct a small synthetic corpus of nodes, methods, constraints and historical cases. Include known transferable fragments, misleading similarities, remote structural matches, incompatible interfaces and deliberately duplicated evidence. Reserve target tasks and counterexamples for evaluation rather than tuning.

Compare the following configurations under matched resource budgets:

| Group | Configuration |
|---|---|
| B0 | Strict hierarchy and valid rule-based inference |
| B1 | Similarity retrieval with the same qualification budget |
| B2 | Partial and multi-directional NCII proposal generation |
| B3 | B2 plus low-cost exclusion and MTE governance |
| B4 | B3 plus recursive cantilever extension and active support |

Measure candidate recall against independently labeled transferable assets, qualified transfer precision, false admission rate, unresolved backlog, validation cost, and target-task improvement. Report candidate generation and qualification separately. Count evidence by independent origin rather than edge count. For recursive experiments, additionally measure qualified extension depth and cumulative distortion.

Proposed hypotheses:

- Partial inheritance increases useful candidate coverage over strict-only generation at a controlled false-admission rate.
- Directed inheritability assessment reduces misleading similarity-based transfers.
- Multi-directional and relational operations recover useful candidates unavailable through downward membership alone.
- Low-cost exclusion and MTE improve qualified value per unit of computation under a fixed budget.
- Active support acquisition reduces cumulative distortion in recursive extensions.

Predefine qualification criteria, resource limits and acceptable error rates. Report negative results, ablations and sensitivity to thresholds. These hypotheses may fail; no performance claims are made in this release.

## 18. Open residuals and invitation to Relay

Several questions remain open. How should asset granularity be chosen? When is a weak relationship worth retaining? How can inheritability be calibrated across Perspectives? When should repeated transfers create a new organizational node rather than a graph edge? How can a system recognize that its inherited assumptions have drifted? How much independent support is needed before extending a cantilever?

Readers need not be AI specialists to contribute. Describe an occasion when you borrowed a small idea, adapted a familiar procedure, or learned from an analogy that failed. Identify what was borrowed, what changed, what could not be transferred, and what observation established success or failure. Such cases can help refine the proposed inheritance primitives and expose missing constraints.

Researchers and engineers are invited to implement small controlled experiments, challenge the proposed distinctions and compare NCII against established methods. Counterexamples are particularly valuable because they reveal where a plausible structural relationship ceases to support operational inheritance.

## 19. Conclusion

Strict deduction remains indispensable wherever its premises and rules are available. Relatively strict structural transfer remains valuable wherever organizational relationships provide a strong candidate basis. But everyday intelligence also operates through incomplete evidence, local borrowing, analogy, imitation, investigation and recombination.

NCII proposes to make these activities explicit and governable without confusing them with proof. The central engineering principle is to broaden candidate generation while preserving qualification discipline. Incomplete intelligence can become a useful starting point for growth, provided that selection, evidence, constraints and rollback remain explicit.

We need not wait for a complete intelligence asset before beginning to explore a gap. We do need to establish what each inherited fragment can legitimately support before building further upon it.

## References and repository connections

- Gentner, D. (1983). Structure-mapping: A theoretical framework for analogy. *Cognitive Science*, 7(2), 155–170.
- Aamodt, A., & Plaza, E. (1994). Case-based reasoning: Foundational issues, methodological variations, and system approaches. *AI Communications*, 7(1), 39–59.
- Reiter, R. (1980). A logic for default reasoning. *Artificial Intelligence*, 13(1–2), 81–132.
- Pan, S. J., & Yang, Q. (2010). A survey on transfer learning. *IEEE Transactions on Knowledge and Data Engineering*, 22(10), 1345–1359.

**Companion assets (planned for v0.1.0):**

- [NCII-001 — Overview](NCII-001-Node-CCC-Intelligence-Inheritance-Overview.md)
- [NCII-002 — Everyday Intelligence and the Small-Change Hypothesis](NCII-002-Everyday-Intelligence-and-the-Small-Change-Hypothesis.md)
- [NCII-005 — Weak Evidence and Intelligence Inheritability](NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md)
- [NCII-010 — MTE-Governed Inheritance and Low-Cost Exclusion](NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md)
- [NCII-012 — Weak-Evidence Inheritance and Gaps Cantilever Engineering](NCII-012-Weak-Evidence-Inheritance-and-Gaps-Cantilever-Engineering.md)
- [SPEC-007 — Multi-Perspective and Two-Ways CCC Qualification](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md)
- [EX-002 — Learning by Imitation and One-to-Many Generalization Lab](../examples/EX-002-Learning-by-Imitation-and-One-to-Many-Generalization-Lab.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)

*Research Relay Piece — proposed models, open residuals and invitations to independent validation.*
