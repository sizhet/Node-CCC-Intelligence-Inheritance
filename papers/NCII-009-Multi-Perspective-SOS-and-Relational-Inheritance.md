# NCII-009 — Multi-Perspective SOS and Relational Inheritance

**Research series:** Node CCC Intelligence Inheritance (NCII)  
**Version:** v0.1.0  
**Status:** Research proposal and candidate engineering model; not experimentally validated

## Abstract

When we recognize a familiar action in an unfamiliar situation, we may inherit more than a description of an object. We may inherit a relationship between objects, a way of investigating an event, or a fragment of a method. A technician may reason from a machine to its possible failure behaviors, or from an observed behavior back to several possible machines or causes. A teacher may transfer a relationship between two familiar concepts to a new domain. These activities illustrate how intelligence can circulate through multiple perspectives without requiring complete equivalence between source and target.

This paper proposes a multi-perspective SOS framework for discovering and qualifying relational intelligence inheritance within Structural Intelligence (SI). Subject-oriented and Object-oriented differential-tree perspectives provide complementary retrieval directions. Node CCC alignment generates candidate correspondences, while typed relationships, constraints, transformations, provenance and path-level qualification determine what may legitimately be inherited. Two-Ways CCC supports complementary forward and reverse examination without treating the two directions as logical inverses. MTE governs candidate selection, low-cost exclusion and resource allocation. The proposed architecture extends partial intelligence inheritance from nodes to links, local structures and Calling Paths, and supplies candidate components for Growing Intelligence Cantilevers (GIC). Its benefits remain hypotheses to be tested against simpler retrieval and reasoning baselines.

**Keywords:** CCC, SOS, Perspective, differential tree, relational inheritance, Two-Ways CCC, weak evidence, Calling Path, MTE, method learning

![Multi-perspective SOS and Two-Ways Inheritance](../figures/Fig-009-Multi-Perspective-SOS-and-Two-Ways-Inheritance.png)

*Figure 9. Proposed complementary retrieval and qualification directions. Arrows represent candidate discovery or explicitly typed relationships, not automatic logical entailment.*

## 1. A familiar phenomenon: looking from both ends

Suppose a maintenance engineer encounters an intermittent vibration. One way to investigate is to start with the known machine, its components and operating conditions, and ask which behaviors could occur. Another way is to start with the observed vibration and ask which components, operating conditions or external disturbances could produce it.

The two investigations use much of the same historical experience, but they organize it differently. One begins with a subject and explores its possible behavior; the other begins with behavior and searches for possible subjects or causes. Neither is generally the inverse of the other. A component can produce many symptoms, and a symptom can have many causes.

The same phenomenon occurs in everyday learning. A child who has learned how a lever helps lift an object may recognize a similar relationship in a door handle. A programmer who has learned to isolate a failing subsystem may borrow the diagnostic procedure for a different system. A reader may understand a metaphor by recognizing a familiar relationship rather than a familiar object.

These examples motivate a central question: can a computational system discover, select, transform and qualify the intelligence contained in relationships, rather than only the intelligence attached to individual nodes?

## 2. Position within NCII

NCII-005 separates similarity from directed intelligence inheritability. NCII-006 introduces partial asset selection and transformation. NCII-007 extends inheritance across differential-tree directions, and NCII-008 considers the growth of organization from weak inheritance networks.

This paper adds two connected dimensions:

- **Multi-perspective discovery:** different SOS role perspectives expose different candidate intelligence and residuals.
- **Relational inheritance:** a relationship, local configuration or path may itself be an inheritable intelligence asset.

The objective is not to replace deductive reasoning, graph reasoning or established diagnostic methods. It is to organize their complementary contributions within a candidate-generation and growing-method-learning architecture.

## 3. SOS perspectives as complementary organizations

In the SI framework, SOS role distinctions provide ways to organize observations and intelligence. For this paper, S denotes the subject role and O the object role in a specified interaction or observation. These are contextual roles, not permanent ontological labels. An entity may occupy different roles in different observations.

A Subject-oriented Perspective may organize subjects according to their characteristics, capabilities and associated behaviors. An Object-oriented Perspective may organize objects or observed outcomes according to their characteristics and associated interactions. Behavior-oriented retrieval may be implemented as an index over relevant event or relationship assets; it is not proposed here as a replacement for the canonical SOS role-tree organization.

A perspective record should identify its role assignment, organization criteria, feature definitions, applicable context, version and evidence status. A perspective is not merely a different visual rendering of the same tree: it may change which distinctions are useful and which historical cases become accessible.

For example, a pump may be grouped with other pumps under a component perspective, with other vibration-producing devices under an observation perspective, or with other pressure-regulating systems under a functional perspective. These organizations support different retrieval tasks. Membership in one does not establish membership in another.

## 4. Subject-to-behavior and behavior-to-subject discovery

Let $s$ denote a subject CCC, $b$ a behavior or event CCC, $c$ the relevant context, and $P$ a perspective. A typed historical relation may be written as

$$R_P(s,b\mid c).$$

The relation type must be explicit: observed association, permitted action, causal hypothesis, verified causal relationship or another declared type. These types must not be silently substituted for one another.

Two candidate retrieval operations are proposed:

$$\mathcal B_P(s,c)=\{b: R_P(s,b\mid c)\text{ is supported or proposed}\},$$

$$\mathcal S_P(b,c)=\{s: R_P(s,b\mid c)\text{ is supported or proposed}\}.$$

The sets should retain evidence status and provenance for each result. A proposed relation is not equivalent to an observed relation.

Where probabilistic data are available, $p(b\mid s,c)$ and $p(s\mid b,c)$ express distinct quantities. Bayes' rule connects them only under an appropriate probabilistic model and with the required priors and nonzero denominator. A similarity score is not a substitute for either probability.

The forward direction may be useful for prediction, simulation and planning. The reverse direction may be useful for diagnosis, localization and hypothesis generation. Both can reveal missing observations and alternative explanations.

## 5. Two-Ways CCC as complementary qualification

Two-Ways CCC is used here as a structural qualification framework. The forward examination asks whether the proposed source intelligence can support the target relationship under the declared conditions. The reverse examination asks what the target observation, residual or counterexample implies about the proposed correspondence and its alternatives.

For a candidate relation $r$, define a qualification record

$$Q(r)=(E_f,E_r,E_-,C,U),$$

where $E_f$ and $E_r$ are forward and reverse evidence records, $E_-$ contains counterevidence, $C$ contains applicability constraints, and $U$ contains unresolved residuals. This tuple is not a probability or a proof rule.

A reverse search may find a competing source that explains the same observation more economically. A forward check may show that the proposed source would predict an additional observation that is absent. Such findings can reduce confidence, trigger a new observation or invalidate the candidate.

Evidence returned by both directions may originate from the same historical case. It must not be counted twice as independent support. Agreement between perspectives is valuable only to the extent that their evidence and assumptions justify it.

## 6. From node correspondence to relational inheritance

Consider source nodes $a_1,a_2$ connected by a typed relation $r_A$, and target nodes $b_1,b_2$. Candidate alignments are written $a_1\sim_P b_1$ and $a_2\sim_P b_2$. The proposed inheritance operation is

$$ (a_1\xrightarrow{r_A}a_2,\;a_1\sim_P b_1,\;a_2\sim_P b_2)
\rightsquigarrow (b_1\xrightarrow{r_B?}b_2).$$

The symbol $\rightsquigarrow$ denotes candidate generation, not entailment. The target relation may require a transformation of units, role assignments, direction, conditions or implementation.

For example, a thermal system and an electrical circuit may share a useful mathematical relationship under specified lumped-model assumptions. This does not imply that all physical properties or safety constraints transfer between them.

A candidate relational asset therefore includes the source relation type, endpoint roles, selected invariant, transformation, target conditions and residuals. Qualification must examine the relationship itself, not merely the similarity of its endpoints.

## 7. Partial inheritance of relational intelligence

A relationship can contain multiple inheritable assets: a directional dependency, a constraint, a local operation, a temporal ordering, a diagnostic question, a quantitative law or a negative example. Full inheritance is relative to the selected asset scope; it does not imply copying the entire source relationship.

Let $K_r$ be the addressable assets of relation $r$, $M$ a selection mask and $T$ a transformation operator. The candidate target asset is

$$K'_r=T(M(K_r);P_s,P_t,c_t).$$

The mask is a selection operation rather than necessarily a numerical multiplication. Required dependencies must be included or recorded as unresolved. The transformation must preserve the claimed invariant within an explicitly stated tolerance where applicable.

A failed transfer can also be valuable. If a source relationship fails because a target system lacks a necessary feedback channel, that missing channel may become a reusable exclusion condition. Negative inheritance preserves the lesson without preserving the failed conclusion.

## 8. Cross-perspective alignment and residuals

A mapping between perspectives should not assume that their partitions, metrics or role assignments are equivalent. A source perspective may emphasize component identity, while a target perspective emphasizes function. An alignment record can specify which attributes are shared, which require transformation and which are unavailable.

Three useful residual categories are proposed: missing correspondence, conflicting correspondence and unrepresented relationship. A missing correspondence may motivate a search in another organizational plane. A conflict may require branching rather than merging. An unrepresented relationship may motivate a new typed edge or a candidate perspective.

Perspective creation is itself a research operation. A new perspective should be retained only if it offers useful discrimination, retrieval or qualification benefits relative to its construction and maintenance costs. Candidate perspectives remain distinct from qualified operational perspectives.

## 9. Node, link and Calling Path intelligence

Relational inheritance extends naturally to a local graph fragment. Let a source method fragment contain nodes, typed links, conditions and an execution order. A target mapping may preserve only a subset of that fragment.

For instance, a diagnostic method may follow the sequence: observe a symptom, isolate a subsystem, perform a controlled perturbation, compare the response and update the hypothesis. The method can be borrowed across domains even when the physical entities differ. Its safety conditions, permissible perturbations and interpretation rules must be re-established in the target domain.

Path-level qualification is necessary because individually plausible links may compose into an invalid sequence. Preconditions of later operations must be established by earlier operations or independent support. Temporal ordering, side effects, cumulative error and shared assumptions must be examined. A successful node alignment does not establish a successful Calling Path.

This provides a candidate interface to DGML-IFL and the broader SI method-learning research program: a qualified relational or path fragment may become a reusable method asset, while failed compositions produce residuals for further learning.

## 10. Candidate Intelligence Inheritance Edge record

The following illustrative YAML extends the IIE model of NCII-006. It is a proposed record, not an implemented schema.

```yaml
id: IIE-rel-009-example
version: 1
status: Proposed
source_node: source_relation_asset_01
target_node: target_relation_asset_01
perspective: target_functional_perspective
source_perspective: source_component_perspective
inheritance_type: [Partial, Transformed, Conditional]
source_relation:
  endpoints: [a1, a2]
  type: observed_association
  version: 1
target_relation:
  endpoints: [b1, b2]
  type: candidate_association
inherited_intelligence: [diagnostic_question, directional_dependency]
transformation:
  role_mapping: {a1: b1, a2: b2}
  invariant: directional_dependency
applicability_constraints: [comparable_operating_context]
evidence:
  similarity: null
  structural_alignment: null
  forward: []
  reverse: []
  supporting_cases: []
  counterexamples: []
  dependency_roots: []
unresolved_residuals: [target_dependency_unverified]
confidence: null
provenance: [source_relation_asset_01_v1]
reversible: true
```

The relation assets are addressable CCC assets in this illustration. The record must not be interpreted as evidence that the target dependency exists. Source versions, perspective versions and transformation versions should be resolved in an implementation. Changes in these dependencies trigger requalification of affected downstream assets.

## 11. MTE governance and low-cost exclusion

Multiple perspectives can generate a large number of candidate alignments. Open candidate generation does not imply unrestricted qualification or learning admission. Cheap exclusions should occur as early as possible: incompatible types or roles, known hard constraint violations, already refuted candidates under unchanged conditions, and duplicate candidates without new residuals or evidence.

Unknown conditions should not automatically be treated as false. A candidate may be deferred when its expected value does not justify immediate probing. MTE governs the choice of remaining candidates and the allocation of investigation resources. Local ranking scores can inform that choice but do not replace MTE.

The learning system must preserve provenance across perspective changes. Re-expressing the same observation in several trees does not create several independent observations. Cyclic inheritance may be useful for retrieval but cannot manufacture evidential support.

## 12. Proposed multi-perspective inheritance algorithm

```text
INPUT: target task, target CCCs, perspective registry, budget
OUTPUT: qualified assets, deferred candidates, residuals

retrieve candidate source relations in relevant perspectives
align endpoint roles and select inheritable relation assets
propose transformations and target relation candidates
exclude cheap contradictions and redundant candidates
record evidence roots and deduplicate equivalent proposals
while budget remains and useful candidates exist:
    choose candidate under MTE governance
    examine forward implications and reverse alternatives
    test applicability and dependency closure
    if necessary, acquire independent observations or run safe probes
    qualify, defer, branch, or invalidate the candidate
    if qualified and admitted:
        integrate versioned asset with rollback information
    update residuals and remaining budget
return assets and unresolved residuals
```

Termination requires explicit resource limits and stopping conditions. The algorithm does not assume that every candidate can be resolved or that every gap deserves further exploration. Qualification thresholds must depend on the intended use and consequences of error.

## 13. Illustrative diagnostic example

Consider a synthetic maintenance dataset containing three candidate causes of vibration: imbalance, loose mounting and an external periodic disturbance. A subject-oriented tree retrieves historical behaviors associated with each cause. An observation-oriented index retrieves causes associated with the observed frequency and operating conditions.

Suppose imbalance and external disturbance both match the observed frequency. A high similarity score cannot distinguish them. A safe, controlled observation of whether the vibration changes with rotational speed may provide discriminating evidence, if such a test is permissible. A historical loose-mounting case may supply a useful inspection method even if its cause is ultimately excluded.

The inherited asset may therefore be a diagnostic question rather than a diagnosis. The target system can retain the qualified question or inspection procedure while rejecting the proposed cause. This illustrates why asset-level learning admission is preferable to accepting or rejecting an entire source case as a package.

The example is deliberately synthetic. Real machinery diagnosis requires appropriate domain expertise, safety procedures and independently verified observations.

## 14. Growing Intelligence Cantilevers

A Gap may arise because a current method lacks a necessary relationship, transition or diagnostic operation. Multi-perspective retrieval can expose candidate extensions that are invisible in the current organization. Relational inheritance can supply a small segment rather than an entire solution.

A GIC segment should identify its anchor, proposed extension, required support, unresolved residuals and dependency roots. Once qualified and admitted, the segment may support the next extension within its applicability boundary. The frontier is then recomputed.

Independent support acquisition is essential when a chain of transformed relationships accumulates uncertainty. A new observation, controlled experiment or genuinely independent source can strengthen or refute a segment. Merely translating an inherited claim into another perspective cannot provide independent support.

Multi-source cantilevers may converge on a gap from different directions. Their convergence is a candidate signal, not proof; shared evidence and incompatible assumptions must be examined before integration.

## 15. LLM–SI hybrid discovery

LLMs can propose analogies, alternative role assignments, relationship mappings and diagnostic questions in natural language. Their observed ability to do so motivates their use as candidate generators, not an assertion that their internal computation implements NCII.

An SI layer can request explicit source and target roles, selected invariants, conditions, counterexamples and missing evidence. It can then represent proposals as versioned IIE records and route them through MTE and qualification. Active distillation should ask not only what transfers, but also what does not transfer and what evidence would distinguish competing mappings.

The hybrid system should compare its results against LLM-only and non-LLM retrieval baselines. Fluent explanations are not independent evidence, and generated source references must be checked before use.

## 16. MVP validation design

Construct a small synthetic benchmark with labeled nodes, typed relations, two or more role perspectives, known transferable fragments and deliberately misleading endpoint similarities. Include many-to-many diagnostic relationships, incompatible conditions, duplicated evidence roots and path composition failures. Hold out target contexts and relation families to test generalization rather than memorization.

| Group | Candidate mechanism |
|---|---|
| B0 | Single-perspective node similarity retrieval |
| B1 | Multi-perspective node retrieval |
| B2 | Typed relational inheritance with partial masks |
| B3 | B2 plus Two-Ways CCC qualification and MTE governance |
| B4 | B3 plus LLM candidate generation and active support acquisition |

Use comparable task sets and resource budgets. Report both fixed-budget quality and cost to reach a specified quality target. Ablate individual components of B3 and B4 to distinguish their contributions. Separate synthetic ground truth from human judgments on open-ended analogies.

Measure candidate recall, qualified precision, false inheritance rate, unique valid candidates contributed by each perspective, path composition failures, evidence duplication, qualification cost, and reusable asset value on held-out tasks. Track unresolved cases rather than silently counting them as successes or failures. No experimental results are claimed here.

## 17. Testable hypotheses

- **H1:** Complementary SOS perspectives improve valid candidate recall at a matched retrieval budget relative to a single perspective. Reject or revise if gains disappear after deduplication or cost matching.
- **H2:** Typed relation qualification reduces false inheritance compared with endpoint similarity alone, at an acceptable loss of valid candidates.
- **H3:** Forward and reverse examination identifies additional counterexamples beyond either direction alone, after controlling for evidence dependence and compute.
- **H4:** Path-level qualification reduces invalid method compositions relative to independent link qualification.
- **H5:** Multi-perspective relational inheritance with independent support acquisition improves qualified GIC extension depth or gap resolution at matched cost, without increasing cumulative error beyond a declared tolerance.

Acceptance criteria and tolerances should be fixed before evaluation. These hypotheses are local proposals to be reconciled with the repository-wide hypothesis registry.

## 18. Research boundaries and related work

Analogical reasoning, structure mapping, case-based reasoning, abductive diagnosis, relational learning and knowledge graph reasoning provide important neighboring research traditions. In particular, structure mapping emphasizes relational correspondence rather than superficial object resemblance; diagnostic reasoning emphasizes competing explanations; graph learning offers tools for representing and predicting typed relations.

NCII proposes an integration perspective: partial and conditional inheritance of addressable intelligence assets, multi-perspective discovery, explicit qualification and provenance, MTE-governed admission and recursive method growth. Whether this integration offers advantages over established methods is an empirical question. The terminology does not establish novelty by itself.

Useful starting points for a later systematic review include Dedre Gentner's *Structure-Mapping: A Theoretical Framework for Analogy* (1983), Janet Kolodner's *Case-Based Reasoning* (1993), and Judea Pearl's *Causality* (2000). These are orientation references, not a completed literature or priority review.

## 19. Relay invitation and conclusion

Ordinary readers can contribute by recording a familiar relationship that helped them understand an unfamiliar situation. What was inherited? Which roles corresponded? Which conditions differed? Did the analogy fail, and what did the failure teach? Engineers can contribute typed relation datasets, controlled diagnostic experiments, counterexamples and implementations of the proposed qualification operations.

A useful Relay record includes source and target contexts, perspective, selected relational asset, transformation, observed outcome, evidence roots and unresolved residuals. Both successful and failed inheritance are valuable when their boundaries are recorded.

The central proposition of this paper is that intelligence may travel not only through nodes but through the relationships and methods connecting them. Multiple perspectives can reveal different fragments of that intelligence. The task of NCII is to make these fragments discoverable and reusable without confusing discovery with proof, or circulation with qualified learning.

> A familiar relationship may illuminate an unfamiliar world. Its usefulness begins with discovery; its reliability begins with qualification.

### Repository connections

- [NCII-007 — Multi-Directional Inheritance in Differential Trees](NCII-007-Multi-Directional-Inheritance-in-Differential-Trees.md)
- [NCII-008 — Weak Inheritance Networks and Growing Differential Trees](NCII-008-Weak-Inheritance-Networks-and-Growing-Differential-Trees.md)
- [NCII-010 — MTE-Governed Inheritance and Low-Cost Exclusion](NCII-010-MTE-Governed-Inheritance-and-Low-Cost-Exclusion.md)
- [SPEC-007 — Multi-Perspective and Two-Ways CCC Qualification](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md)
- [EX-005 — Subject-Behavior and Two-Ways Investigation Lab](../examples/EX-005-Subject-Behavior-and-Two-Ways-Investigation-Lab.md)
- [EXT-005 — Recursive Node, Link and Path Intelligence Inheritance](../extensions/EXT-005-Recursive-Node-Link-and-Path-Intelligence-Inheritance.md)

*Repository links and Figure 9 refer to planned v0.1.0 assets and may remain unresolved until the release is assembled.*
