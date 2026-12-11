# NCII-001 — Node CCC Intelligence Inheritance: Overview

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*

**Version:** v0.1.0 · **Date:** 2026-12-11  
**Document type:** Core research paper · Research Relay Piece  
**Evidence status:** Conceptual framework, proposed computational models, and testable hypotheses; not an experimentally validated system.

## Abstract

When we encounter a new problem, we rarely begin with nothing. We borrow a small idea from an earlier experience, imitate a successful action, adapt a familiar method, or learn from someone else's failure. Much of everyday intelligence appears to circulate in incomplete, conditional, and transformed fragments rather than in complete, formally proven solutions.

Node CCC Intelligence Inheritance (NCII) proposes a structural and computational framework for making such fragments discoverable, transferable, qualifiable, and reusable. It extends the candidate-generation capabilities of relatively strict hierarchical transfer and syllogistic reasoning to weak-evidence relationships within and beyond differential trees. It separates similarity from directed intelligence inheritability, introduces partial inheritance and typed inheritance edges, and places candidate selection under MTE governance. Low-cost exclusion, provenance, reversible integration, and independent evidence acquisition are central to preventing learning pollution and jamming.

A principal engineering contribution is the proposed Growing Intelligence Cantilever (GIC): a recursive mechanism for extending existing intelligence toward unresolved gaps through small, selectively inherited components. Qualified extensions can become new supports, while residuals, counterexamples, and active observations guide further growth. NCII also considers large language models (LLMs) as behavioral pioneers of implicit inheritance intelligence and proposes a hybrid route toward explicit, inspectable method learning.

This paper presents a research architecture and an invitation to collective learning, not a claim that autonomous intelligence growth has already been achieved.

**Keywords:** Structural Intelligence, CCC, partial intelligence inheritance, weak evidence, differential trees, MTE, method learning, intelligence proliferation, Gaps Cantilever, LLM, collective learning.

## 1. Introduction: the small change of intelligence

A child learns to open a different container after watching an adult open a familiar one. A technician borrows a diagnostic step from an unrelated machine. A teacher explains an unfamiliar concept through an analogy. An investigator uses a known behavior to generate hypotheses about an unknown subject, or known subject characteristics to anticipate possible behaviors. An artist borrows a compositional technique without reproducing an entire work.

None of these activities requires the wholesale inheritance of a complete solution. What is inherited may be a feature, a relationship, an ordering constraint, a local operation, a comparison perspective, a failure warning, or a style preference.

We call this the **Small-Change Hypothesis**: a substantial and practically important portion of everyday intelligence may be carried by small, reusable fragments. The metaphor contrasts large silver ingots with small change. Large, mature methods matter, but small pieces may circulate more readily and combine into new methods. Their prevalence and relative contribution remain empirical questions.

NCII asks whether this familiar phenomenon can be organized into controllable digital engineering.

<!-- Planned figure: insert the following reference when the figure asset is available. -->
![Fig-001 — NCII research architecture](../figures/Fig-001-Node-CCC-Intelligence-Inheritance-Overview.png)

*Figure 1. Proposed architecture: everyday intelligence, inheritable CCC assets, weak-evidence discovery, MTE governance, qualification, and recursive frontier growth. The diagram is conceptual, not evidence of implementation.*

## 2. Research scope and foundations

In this research series, CCC is used as a generalized structural expression and organizational unit. A Node CCC may represent a concept, object, subject, behavior, method, or another qualified structural entity. Its intelligence need not be limited to its encoded position or hierarchical membership: it may also include associated relations, constraints, operations, evidence, and reusable paths.

Existing SI research supplies several foundations:

| Foundation | Role in NCII |
|---|---|
| CCC and differential trees | Structural expression, localization, hierarchical and lateral organization |
| Two-Ways CCC | Forward and reverse comparison, counterexample discovery, qualification |
| IBMT | Imitation and method transfer |
| GRMI | Growing rules and methods |
| DGML-IFL | Iterative localization and growing method learning |
| MSCWEA and CICWE | Metric encoding, distortion, and node/link/caller intelligence |
| LMSI | Language-mediated intelligence expression and transfer |
| MES-SI | Discovery of responsive intelligence sources across organizational planes |
| RDI | Residual identification and directional guidance |
| CDE | Reversible structural updates and branching |
| MTE | Selection, resource allocation, and control of candidate exploration |

NCII focuses on a complementary question: **what intelligence associated with one node can become a useful component of another node's intelligence, under what conditions, and through what transformation?**

This question is broader than hierarchical attribute inheritance and narrower than an unrestricted theory of all intelligence. The framework is intended to connect existing mechanisms rather than replace them.

## 3. Beyond relatively strict reasoning

Hierarchical membership can support relatively strict transfer and syllogistic candidate generation. For example, if a target belongs to a class associated with an operation, the operation may be proposed for the target. The validity of that proposal still depends on the actual premises, exceptions, and applicability constraints. A formally valid deduction with true premises should not be confused with a heuristic proposal based on uncertain membership.

NCII extends the proposal space to cases where the target is only partially aligned with a source, where no qualified common parent exists, or where the useful component is a relation rather than an attribute.

| Reasoning mode | Candidate basis | Qualification requirement |
|---|---|---|
| Strict deduction | Valid rule and established premises | Verify premises and rule applicability |
| Hierarchical transfer | Membership and associated intelligence | Check exceptions and context |
| Partial inheritance | Selected source components | Check component-level compatibility |
| Weak-evidence inheritance | Similarity, analogy, historical clues, or structural correspondence | Acquire and evaluate supporting and opposing evidence |
| Composite inheritance | Components from multiple sources | Check individual and joint compatibility |

Weak evidence is permission to investigate, not permission to assert truth. NCII complements decision-making under uncertainty by concentrating on how potentially useful candidates are generated before selection and validation.

## 4. Inheritable intelligence assets

Let a source node A expose an inventory of intelligence assets:

$$\mathcal K_A=\{k_1,k_2,\ldots,k_n\}.$$

An asset may be an attribute, constraint, rule fragment, local operation, relation, method step, calling-path fragment, historical observation, counterexample, or preference. Each asset should carry a type, provenance, version, and applicability information when available.

For a target B, perspective P, and context C, a candidate inheritance operation is:

$$\widehat{\mathcal K}_B=T_{A\rightarrow B,P,C}(\operatorname{Select}(\mathcal K_A,M)).$$

Here M is a selection mask or structural selector, and T is a proposed transformation. Selection need not be numerical multiplication. The result is a candidate, not an automatic update to B.

Inheritance can be full relative to a declared asset scope, partial, conditional, transformed, composite, or negative (learning what to avoid). These categories can overlap. Full inheritance does not imply universal equivalence between nodes.

For example, a maintenance procedure for a pump may provide a useful sequence of diagnostic comparisons for a fan, while its pressure thresholds and fluid-specific operations must be excluded. The inherited asset is the diagnostic structure, not the complete pump procedure.

## 5. Weak evidence and directed inheritability

For a normalized similarity S under perspective P, a possible weak-evidence retrieval band is:

$$\theta_{\min}<S_P(A,B)<1.$$

For a nonnegative distance D, the corresponding illustrative band is:

$$0<D_P(A,B)<\delta_{\max}.$$

These are optional retrieval policies, not universal definitions of weak evidence. Similarity and distance have different orientations; cosine similarity can be negative unless transformed or restricted. Even a cosine similarity of one does not establish semantic or operational equivalence. Conversely, low global similarity may conceal a useful local structural correspondence.

NCII therefore separates similarity from directed inheritability:

$$I_P(A\rightarrow B\mid K,C).$$

I concerns a specified asset K and context C. It need not be symmetric. A candidate may be easy to inherit in one direction and unsafe or meaningless in the other.

An illustrative ranking function is:

$$Q=\operatorname{clip}_{[0,1]}(w_s S+w_r R+w_e E-w_c F-w_d L),$$

where R is structural alignment, E supporting evidence, F constraint conflict, and L transformation cost or distortion. Inputs are normalized for this illustrative formulation. Weights require calibration; Q is not a probability or a substitute for MTE selection. Hard exclusions precede ranking, and unknown evidence must not be silently treated as confirmed evidence.

## 6. Multi-directional inheritance and growing organization

Differential trees provide useful routes for intelligence discovery:

| Route | Candidate purpose |
|---|---|
| Upstream | Discover origins, abstractions, shared constraints, or parent intelligence |
| Downstream | Explore specializations, applications, consequences, and new branches |
| Sibling | Borrow compatible components from neighboring nodes |
| Cross-branch | Discover less obvious transferable structures |
| Cross-level | Transfer intelligence across different granularities |
| Structural-pattern | Inherit relations, configurations, or path fragments |

A relational inheritance proposal may map a source relation A1 → A2 onto a target pair B1 → B2 using partial alignments between the corresponding nodes. The target relation must be qualified independently; aligned endpoints alone do not establish it.

NCII also permits weak inheritance links where no differential tree exists. Repeated successful inheritance may suggest a common parent, a new comparison dimension, or a candidate organizational branch. The proposed progression is unorganized CCC space → weak inheritance network → candidate organization → qualified differential tree. It is not mandatory: some useful relations are better preserved as graph edges rather than forced into a tree.

Multiple SOS perspectives may offer complementary discovery directions. Subject-to-behavior and behavior-to-subject retrieval, for example, are not logically inverse operations. Their priors, constraints, and error costs differ. Two-Ways CCC can help expose inconsistencies without treating correlated evidence as independent confirmation.

## 7. Intelligence inheritance primitives

The following initial registry is a set of proposed computational abstractions inspired by everyday intelligence. It is open to revision and extension.

| ID | Primitive | Candidate operation |
|---|---|---|
| P01 | Comparison | CCC alignment |
| P02 | Borrowing | Partial asset selection |
| P03 | Imitation | Structural or process mapping |
| P04 | Generalization | Candidate common-parent discovery |
| P05 | Extension | Candidate branch generation |
| P06 | Origin exploration | Upstream localization |
| P07 | Consequence exploration | Downstream localization |
| P08 | Subject-to-behavior | Forward hypothesis retrieval |
| P09 | Behavior-to-subject | Reverse hypothesis retrieval |
| P10 | Metaphor | Cross-perspective mapping |
| P11 | Personification | Selective attribute projection |
| P12 | Negative inheritance | Failure and counterexample transfer |
| P13 | Composition | Multi-source asset assembly |
| P14 | Preference and style | Context-dependent pattern mapping |

A primitive should eventually specify its input types, transformation, constraints, exclusion rules, failure modes, qualification procedure, and evidence status. Language, art, teaching, and ordinary practical experience are valuable sources of new primitives, not merely illustrations of existing ones.

## 8. Intelligence transmission, circulation, and inheritance

These concepts may be treated as complementary perspectives on a continuous process. Transmission emphasizes movement from a source; circulation emphasizes movement among multiple nodes or subjects; inheritance emphasizes what a recipient selects, transforms, and uses; evolution emphasizes subsequent local change.

Rigid conceptual boundaries are not necessary. Operational boundaries are.

An asset that has arrived but remains unused is different from a temporary borrowing, a proposed inheritance, a qualified reusable asset, or an integrated and locally evolved asset. Explicit states allow audit, requalification, and rollback without forcing an artificial taxonomy onto ordinary intelligence phenomena.

### 8.1 Intelligence Inheritance Edge (IIE)

An IIE is a proposed typed, directed, versioned relationship recording an inheritance operation. A minimal conceptual record is:

```yaml
edge_id: IIE-example-001
source_node: A
target_node: B
source_version: 1
perspective: diagnostic-sequence
inheritance_type: [partial, transformed]
selected_assets: [comparison-order]
transformation: adapt-to-target-interface
constraints: [target-interface-compatible]
evidence_refs: []
counterexample_refs: []
unresolved_residuals: [target-specific-thresholds]
confidence: null
status: Proposed
version: 1
reversible: true
```

The record is illustrative, not an implemented schema. Candidate edges must remain distinguishable from qualified structural membership. Source changes, new counterexamples, or context changes can trigger requalification.

## 9. MTE governance and anti-jamming

Open candidate generation does not imply open admission to the learning system. Easily excluded options should be excluded as early and cheaply as possible. Examples include proven hard-constraint conflicts, incompatible interfaces, duplicates without new residuals, and previously refuted proposals under unchanged conditions. Missing information alone is not a hard contradiction.

The proposed pipeline is:

```text
Weak-evidence discovery
  -> Candidate inheritance
  -> Low-cost exclusion and deduplication
  -> MTE selection and resource allocation
  -> Qualification / controlled probing
  -> Qualified integration, revision, or branching
  -> Reuse and monitoring
```

Excluded, deferred, and invalidated candidates retain appropriate provenance. MTE governs the trade-offs among expected value, uncertainty, resource cost, and exploration priorities; the local score in Section 5 is only one possible input.

Four risks deserve explicit controls: candidate explosion, qualification backlog, structural pollution, and recursive evidence inflation. A chain A → B → C → A must not manufacture independent evidence merely by repeating the same original observation. Evidence lineage and dependency tracking are essential.

Intelligence may proliferate; original evidence must not be falsely multiplied through inheritance.

### 9.1 Controlled proliferation

For a defined evaluation window and deduplicated asset identities, let N_s be the number of source assets called, N_g the number of new candidates, and N_q the number of newly qualified assets. For N_s > 0:

$$R_g=N_g/N_s,\qquad R_q=N_q/N_s.$$

These ratios distinguish candidate generation from qualified growth. They must be interpreted with error rates, validation cost, novelty, retained usefulness, and maintenance cost. A large candidate ratio is not necessarily desirable. The engineering objective is effective growth under resource and quality constraints, not unrestricted multiplication.

## 10. Growing Intelligence Cantilevers: an engineering route toward gaps

A difficult research or engineering gap often lies precisely where established methods and qualified structural relations are missing. Waiting for a complete solution to appear makes exploration dependent on chance discovery. Weak-evidence inheritance offers a systematic candidate-generation route using incomplete intelligence.

The **Growing Intelligence Cantilever (GIC)** is a proposed recursive engineering pattern:

1. Identify a gap, an existing anchor, and an actionable frontier.
2. Discover candidate source intelligence and select potentially useful fragments.
3. Exclude easy failures, apply MTE selection, and qualify proposed extensions.
4. Integrate a qualified segment as a context-bounded new support.
5. Recompute residuals and frontier; continue, branch, defer, or roll back.

The cantilever is a metaphor for extending intelligence beyond its currently established support. It is not a claim that intellectual evidence obeys physical beam mechanics.

Let K_t be the current intelligence state, G_t the identified gaps, and F_t the frontier. A proposed iteration is:

$$C_t=\operatorname{NCII}(F_t,G_t,P_t),$$
$$A_t=\operatorname{Select}_{MTE}(\operatorname{Exclude}(C_t)),$$
$$\Delta K_t^+=\operatorname{Qualify}(A_t),$$
$$K_{t+1}=\operatorname{Update}(K_t,\Delta K_t^+).$$

Update may revise, negate, or branch existing structures rather than simply append new ones. Unqualified candidates do not become established support. The process terminates or defers when the gap is resolved, resources are exhausted, constraints fail, or expected exploration value becomes insufficient.

### 10.1 Active support acquisition

A sequence of plausible local extensions can accumulate distortion. Local qualification is therefore insufficient for a long inheritance path. GIC should actively seek independent historical evidence, new observations, alternative perspectives, controlled experiments, and cross-support from other cantilevers. Path-level qualification must examine dependencies and accumulated error.

For example, when adapting a diagnostic method to an unfamiliar device, a borrowed comparison sequence may first suggest a new measurement. That measurement can provide independent support for a subsequent diagnostic step. If it contradicts the borrowed assumption, the extension is revised or rolled back. The system learns from the failed extension without treating it as a successful support.

### 10.2 Integration with SI mechanisms

| Stage | Proposed contributing mechanism |
|---|---|
| Gap and frontier identification | RDI |
| Source discovery | Metric localization, differential trees, MES-SI |
| Partial extension generation | NCII |
| Exclusion and selection | Node/link checks, MTE |
| Qualification | Two-Ways CCC, controlled delta experiments |
| Reversible integration | CDE, DGML-IFL |
| Recursive frontier growth | GIC, RDI, NCII |

The research opportunity is to turn a formerly opportunistic gap-filling activity into a reusable exploration architecture. Whether it improves gap resolution or reduces cost is an open experimental question.

## 11. LLMs and explicit inheritance intelligence

LLMs exhibit behavior consistent with analogy, imitation, metaphor, partial adaptation, and cross-domain synthesis. This makes them useful candidate generators and potential behavioral pioneers of implicit inheritance intelligence. Such behavior does not establish that their internal representations implement NCII, CCC trees, or any particular inheritance algorithm.

A hybrid architecture may use an LLM to propose source assets, mappings, constraints, and counterexamples, while SI structures the proposals, records evidence, selects probes, and manages qualification and reuse.

Active distillation should ask not only for an answer but also what was borrowed, what was excluded, how the source was transformed, which assumptions remain uncertain, and what observation could falsify the proposal. Generated explanations are hypotheses about useful structure, not privileged access to internal model reasoning.

## 12. Autonomous method growth and collective learning

A method can be treated as a structured collection of reusable operations, constraints, decisions, and calling paths. NCII may enable a system to inherit a method fragment, adapt it to a target, qualify the adaptation, and retain it for future problems. Repeated cycles may create new methods rather than merely retrieve existing ones.

The development of this SI research series itself offers a motivating observation: earlier research assets are repeatedly reused, recombined, criticized, and extended in later research. Human–AI collaboration can accumulate shared language, external knowledge, research procedures, and complementary capabilities. This is a possible example of learning at the object, method, and organizational levels. It is not evidence that the LLM's parameters changed or that the proposed NCII algorithms have been validated.

Research output can become research input. This recursive accumulation may produce growing comparative advantages, provided errors and maintenance burdens are controlled. Open Relay allows other researchers to contribute independent evidence and challenge shared assumptions.

## 13. MVP and validation strategy

Begin with a small, versioned collection of tens to hundreds of CCC nodes, including partially organized assets, known exceptions, and held-out target tasks. Use synthetic cases for debugging and separately curated real cases for external validity. Record all proposals, exclusions, costs, outcomes, and evidence dependencies.

| Group | Experimental configuration |
|---|---|
| G0 | Strict hierarchy and rule-based candidate generation |
| G1 | Similarity retrieval baseline |
| G2 | Partial and multi-directional inheritance |
| G3 | G2 with MTE and anti-jamming controls |
| G4 | G3 with recursive GIC and active support |
| G5 | LLM-only candidate generation and task solving |
| G6 | Hybrid LLM–NCII–MTE–GIC system |

Use matched tasks and resource budgets, consistent qualification criteria, and independent outcome assessment where feasible. Ablate individual components to isolate their contributions. Report uncertainty and failure cases, not only successful demonstrations.

Key metrics include candidate coverage, qualified and false inheritance rates, generation and qualification costs, duplicate rate, queue backlog, qualified proliferation, gap resolution, qualified extension depth, cumulative distortion, independent support acquisition, and held-out reuse value.

Initial hypotheses are that partial inheritance improves useful candidate coverage; separating similarity from inheritability reduces misleading transfer; repeated qualified links can support organizational discovery; MTE improves effective growth under resource limits; active support reduces path distortion; and hybrid systems may improve useful method growth over matched baselines. Each hypothesis can fail independently.

## 14. Related research and boundaries

NCII intersects established research in analogical reasoning, case-based reasoning, abductive reasoning, default reasoning, transfer learning, knowledge graph reasoning, and meta-learning. For example, Gentner's structure-mapping theory (1983) emphasizes relational correspondence, while Aamodt and Plaza's case-based reasoning framework (1994) emphasizes retrieval, reuse, revision, and retention. Pan and Yang's survey of transfer learning (2010) provides a useful reference for source–target differences and transfer conditions.

NCII's proposed contribution is their structural integration around explicitly inheritable CCC assets, growing organization, MTE-governed admission, and recursive gap extension. This is a research positioning statement, not an established novelty or superiority claim. A systematic related-work review and matched baselines remain necessary.

The following boundaries are fundamental: similarity is not equivalence; inheritance is not proof; inheritance is not necessarily copying; weak evidence is not necessarily low value; and proliferation is not necessarily effective learning. Preferences and aesthetic judgments also require context-sensitive qualification rather than universal truth labels.

## 15. Reader pathways and Relay invitation

Readers may enter the project through familiar everyday phenomena (NCII-002–004), computational foundations (NCII-005–009), governance (NCII-010–011), gap engineering (NCII-012–014), or LLM and method learning (NCII-015–016). The accompanying specifications, example labs, and research registries are planned to make the proposals inspectable and testable.

A useful Relay need not be a complete theory or implementation. A teacher's example of failed analogy, an engineer's transferable diagnostic step, an artist's account of selective borrowing, or a counterexample to an inheritance rule may provide an important missing fragment. Contributors are invited to identify the source, target, inherited component, transformation, constraints, evidence, and unresolved residual.

The most valuable contribution may be a failure that reveals a boundary we have not yet recognized.

## 16. Conclusion

NCII proposes that intelligence associated with a node can become a source of further intelligence through selective, conditional, and transformed inheritance. Weak evidence opens the candidate space; low-cost exclusion and MTE regulate exploration; qualification establishes context-bounded reusable assets; and growing cantilevers provide a proposed mechanism for extending intelligence toward unresolved gaps.

The framework's promise lies not in unrestricted generation but in controllable, evidence-aware growth. Its practical effectiveness, scalability, and novelty remain to be established through implementation, comparison, and independent Relay.

> The value of intelligence lies not only in what it knows, but also in what other intelligence can inherit from it, and what new intelligence can grow from that inheritance.

## Selected references and research context

- Gentner, D. (1983). Structure-mapping: A theoretical framework for analogy. *Cognitive Science*, 7(2), 155–170.
- Aamodt, A., & Plaza, E. (1994). Case-based reasoning: Foundational issues, methodological variations, and system approaches. *AI Communications*, 7(1), 39–59.
- Pan, S. J., & Yang, Q. (2010). A survey on transfer learning. *IEEE Transactions on Knowledge and Data Engineering*, 22(10), 1345–1359.
- SI research context: [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence), [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence), and [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding).

*References are introductory research pointers, not a systematic literature review. Repository companion documents and figures are planned assets for v0.1.0.*
