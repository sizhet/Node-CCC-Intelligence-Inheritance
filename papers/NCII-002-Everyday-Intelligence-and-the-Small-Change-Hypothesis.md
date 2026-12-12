# NCII-002 — Everyday Intelligence and the Small-Change Hypothesis

**Node CCC Intelligence Inheritance (NCII)**  
**Version:** v0.1.0  
**Document type:** Conceptual research paper and Relay Piece  
**Evidence status:** Observational motivation, proposed structural models, and testable hypotheses; no experimental results are claimed.

## Abstract

When people encounter unfamiliar problems, they rarely begin with nothing. They borrow a detail from a previous experience, imitate part of another person's action, adapt a familiar expression, or remember a mistake that should not be repeated. Much of this intelligence is neither a complete method nor a logically sufficient inference. It is partial, conditional, context-sensitive, and often inexpensive to mobilize. We call such potentially reusable fragments *small-change intelligence*, in contrast to the large ingots represented by complete theories, established methods, and qualified procedures. The Small-Change Hypothesis proposes that the availability, selective inheritability, and circulation of fine-grained intelligence assets can materially contribute to the growth of structural and method intelligence. This paper develops the hypothesis from everyday observations, introduces a Node CCC representation, distinguishes similarity from directed inheritability, and outlines an MTE-governed engineering approach to controlled proliferation. It connects these mechanisms to Growing Intelligence Cantilevers (GIC), human–AI collective learning, and a program of falsifiable experiments. The metaphor is an invitation to investigate, not a claim about the measured composition of human or animal intelligence.

![Fig-002 — Everyday intelligence and the Small-Change Hypothesis](../figures/Fig-002-Everyday-Intelligence-and-Small-Change-Hypothesis.png)

*Figure 2. Proposed conceptual illustration: small intelligence assets circulate, undergo selective inheritance and qualification, and may contribute to larger methods. Figure planned for this release.*

## 1. Start with something familiar

Imagine a person who has never repaired a loose cabinet handle. They remember that a bicycle handlebar once became loose because a fastener had worked itself free. They do not inherit the entire bicycle repair procedure. They inherit a small diagnostic idea: inspect the connection before replacing the object.

A child learns to draw a bird by watching someone draw a fish. The child borrows the idea of beginning with a simple outline, not the shape of the fish. A cook discovers that a preparation technique used for one vegetable can be adapted to another, while changing the cooking time. A programmer borrows a rollback mechanism from a database system when designing an experimental workflow.

These are ordinary events. Yet each contains a potentially important computational question: what exactly was inherited, from where, under which conditions, and with what modification?

The source and target need not be identical. Nor must the inherited fragment be a complete solution. A small contribution can change the next action, the direction of search, or the set of alternatives worth considering.

This is the starting point of NCII. We invite readers to examine their own everyday experience before accepting any formal model. The purpose is not to rename familiar behavior, but to discover which parts can be made explicit, computationally useful, and open to correction.

## 2. Large ingots and small change

A complete, validated engineering procedure resembles a large ingot of silver. It contains substantial organized value, but it may be expensive to obtain, difficult to adapt, and unnecessary for a small task. A diagnostic clue, a comparison dimension, a local operation, or a remembered exception resembles small change. It may be less valuable in isolation but easier to exchange and recombine.

| Large-ingot intelligence | Small-change intelligence |
|---|---|
| Complete qualified method | Local operation or method fragment |
| Established theorem | Candidate analogy or useful distinction |
| Full diagnostic procedure | One diagnostic clue or exclusion rule |
| Complete workflow | Reusable transition or rollback pattern |
| Comprehensive domain model | One relevant structural relation |

These categories are relative to the task and Perspective. A complete sorting algorithm may be a small component of a larger data-processing system. A single safety constraint may be more valuable than an elaborate candidate workflow. Granularity is not a measure of importance, truth, or certainty.

Small change is also not synonymous with weak evidence. A small asset may be strongly validated; a complete proposed method may be weakly supported. NCII separates asset granularity, evidence strength, and target-specific usefulness.

## 3. The Small-Change Hypothesis

**Working hypothesis (SCH):** In suitable task environments, access to fine-grained, selectively inheritable intelligence assets, together with effective selection and qualification, improves the ability of an intelligence system to generate useful candidates, adapt methods, and extend its knowledge frontier relative to systems restricted to complete-method reuse or strict inference alone.

The hypothesis has four separable components:

1. **Availability:** useful intelligence may exist below the granularity of complete methods.
2. **Mobility:** such assets may be easier to retrieve, adapt, and circulate under some conditions.
3. **Composition:** compatible fragments may contribute to new structures or methods.
4. **Growth:** qualified contributions may become reusable assets for later learning.

None of these propositions implies that more fragments always produce better intelligence. Retrieval, adaptation, coordination, and validation costs can outweigh the benefit. The hypothesis is conditional on the task distribution, representation, governance, and quality of the available evidence.

The stronger conjecture that everyday intelligence relies predominantly on small-change inheritance remains open. Establishing prevalence would require operational definitions, representative observations, and careful comparison with competing explanations.

## 4. An everyday inheritance inventory

The following observations motivate candidate computational primitives. They are illustrative scenarios, not experimental findings.

| Everyday activity | Potential inherited asset | Candidate structural operation |
|---|---|---|
| Comparing two experiences | Relevant comparison dimension | CCC alignment |
| Borrowing a useful idea | Selected feature or operation | Partial asset selection |
| Following an example | Action sequence or relation | Imitation and mapping |
| Learning one case and applying it to others | Shared structural pattern | Candidate generalization |
| Asking where something came from | Origin clue | Upstream localization |
| Asking what else it could become | Possible consequence | Downstream exploration |
| Investigating behavior from subject characteristics | Conditional association | Subject-to-behavior retrieval |
| Investigating a subject from observed behavior | Diagnostic clue | Behavior-to-subject retrieval |
| Using metaphor | Selected relational correspondence | Cross-Perspective mapping |
| Personifying an object | Selected human attribute | Selective projection |
| Learning from failure | Counterexample or exclusion condition | Negative inheritance |
| Combining several examples | Complementary fragments | Multi-source composition |
| Borrowing a style | Preference or expression pattern | Style mapping |

The full proposed primitive registry is maintained in `../research/INHERITANCE-PRIMITIVES-REGISTRY.md`. These categories overlap and may be refined through Relay. They are not asserted to be exhaustive or independent.

### 4.1 Imitation is not necessarily copying

A learner who watches a successful action may inherit its sequence, timing, goal decomposition, or feedback mechanism. Which component matters depends on the target context. Copying surface behavior can fail when the underlying constraints differ.

### 4.2 One example can suggest many candidates

The familiar educational practice of learning from one example and applying the idea to several others illustrates candidate generalization. One successful example is not sufficient evidence for a universal rule. It may nevertheless be a useful starting point for generating and testing candidate rules.

### 4.3 Language and art make partial inheritance visible

A metaphor such as a bottleneck transfers a relation involving constrained throughput without requiring the target system to contain a literal bottle. Artistic styles, fictional scenarios, and personification similarly demonstrate selective projection. Aesthetic or expressive suitability must not be confused with factual correctness. These domains offer rich material for investigating the granularity and flexibility of inheritance.

## 5. From observation to Node CCC assets

In NCII, a Node CCC is treated as a structured carrier of potentially inheritable intelligence. The following is a proposed interface-level abstraction, not a claim about the physical implementation of cognition:

$$
N_A=(id_A,\mathcal K_A,\mathcal R_A,\mathcal P_A,\mathcal E_A,v_A).
$$

Here the components represent identity, intelligence assets, relations, applicable Perspectives, evidence records, and version. An asset can be a feature, constraint, operation, rule fragment, path segment, failure record, or preference. Assets may themselves reference other CCCs.

For example, a historical repair case could contain:

```yaml
node_id: repair_case_017
version: 1
assets:
  - id: inspect_connection
    type: diagnostic_operation
    content: Inspect the connection before replacing the assembly.
    conditions: [connection_is_accessible, inspection_is_safe]
    evidence_status: historical_observation
  - id: avoid_excess_torque
    type: constraint
    content: Do not assume greater tightening force is beneficial.
    evidence_status: candidate_generalization
```

The two assets have different evidence states and different potential destinations. The record does not automatically authorize either asset in a new context. In particular, a mechanical analogy must not override equipment-specific safety requirements.

## 6. Partial inheritance as an explicit operation

Let a source node A contain assets K_A and let B denote a target context. A candidate inheritance operation can be expressed as

$$
K'_B=T_{A\rightarrow B,P}(M(K_A);C_B),
$$

where M selects a subset or structured fragment, T adapts it under Perspective P, and C_B represents target constraints. The result is a candidate contribution, not an automatic update to the target's qualified knowledge.

A selection mask need not be numerical. It may select a relation, omit an incompatible assumption, or retain a procedure while replacing its parameters. The transformation should preserve provenance and identify any new assumptions introduced during adaptation.

The operation can support full, partial, conditional, transformed, composite, and negative inheritance. Full inheritance is relative to a declared asset scope; it does not imply that the entire source node or all its intelligence has been copied.

For the cabinet example, the selected asset is a diagnostic operation. The bicycle-specific fastener geometry and torque are excluded. The target operation is inspection of the cabinet connection, subject to its own constraints. Success would support this particular adaptation, not every mechanical analogy.

## 7. Similarity is a source of candidates, not a warrant

Two CCCs may be similar in a selected representation while differing in the property that matters for the task. Conversely, two objects that appear very different may share an inheritable control structure.

For a normalized similarity measure, one possible weak-evidence retrieval band is

$$
\theta_{min}<S_P(A,B)<1.
$$

For a distance measure, an analogous band might be

$$
0<D_P(A,B)<\delta_{max}.
$$

These are illustrative retrieval policies, not universal eligibility rules. A similarity of one does not establish semantic or functional equivalence; a zero distance may reflect representational collapse. Low-similarity sources should not be excluded when other evidence supports structural correspondence.

NCII therefore distinguishes similarity from directed inheritability:

$$
I_P(A\rightarrow B\mid K,C_B).
$$

The latter asks whether a particular asset K can usefully be inherited under the target conditions. It need not equal the reverse-direction value. A source can contribute a useful diagnostic clue to a target without the target contributing an equally useful clue to the source.

Weak evidence may justify a low-cost probe. It does not justify declaring a conclusion true or integrating an unqualified asset into a trusted method.

## 8. Circulation, inheritance, and learning

The distinction between intelligence transmission, circulation, and inheritance need not be rigid. A teacher transmits an example; the example circulates among learners; a learner selects and adapts a fragment; the adapted fragment becomes part of a new method. These descriptions emphasize different Perspectives on a continuous process.

Engineering, however, requires explicit states. An asset may be received, borrowed temporarily, proposed for inheritance, qualified for a particular use, integrated, revised, or invalidated. These states prevent the mere arrival of information from being confused with learning.

An Intelligence Inheritance Edge (IIE) records the source and target, selected asset, transformation, Perspective, constraints, evidence, residuals, provenance, and lifecycle state. It can exist within a differential tree, across branches, or before any tree has been established. Repeated qualified inheritance may suggest a candidate common parent or a new organizational structure; it does not force every network into a hierarchy.

## 9. MTE governance: small change must not become clutter

An abundance of small assets creates a selection problem. A system that calls every remotely related fragment may spend more effort evaluating candidates than solving the original problem. It may also accumulate contradictory or redundant intelligence.

NCII proposes a governed pipeline:

```text
Available assets and weak-evidence sources
    -> Candidate inheritance proposals
    -> Low-cost exclusion and deduplication
    -> MTE selection and resource allocation
    -> Qualification or controlled probing
    -> Integration, deferral, branching, or rejection
    -> Updated assets and residuals
```

Cheap, decisive exclusions should be applied early: hard constraint conflicts, incompatible types or interfaces, unchanged previously refuted proposals, and duplicates with no new residual or evidence. Context-dependent uncertainties should be deferred or probed rather than treated as decisive exclusions.

MTE governs which remaining candidates deserve resources. A local similarity or inheritability score is only an input to that decision. Evidence quality, expected contribution, validation cost, risk, and opportunity cost also matter.

Provenance is essential. If A passes an idea to B and B passes it to C, the three records do not constitute three independent confirmations. A system may proliferate intelligence candidates without proliferating the underlying evidence. Dependency tracking, versioning, bounded recursion, and rollback are necessary anti-jamming controls.

## 10. From small change to Growing Intelligence Cantilevers

A difficult Gap often lies beyond the boundary of established methods. Waiting for a complete solution to appear can leave the frontier stationary. Small-change intelligence suggests an alternative: extend the frontier using a selected fragment, qualify the extension, and use the qualified segment as a possible new support.

Consider a team investigating intermittent failures in an unfamiliar data-processing workflow. No complete diagnostic method is available. It borrows a boundary-checking operation from one historical case, a controlled-replay idea from another, and a rollback constraint from a third. Each contribution addresses a different residual. A controlled experiment can test whether these fragments jointly localize the failure.

This is a conceptual Growing Intelligence Cantilever (GIC):

1. Identify a Gap and its current anchor.
2. Retrieve potentially inheritable fragments from relevant or remote sources.
3. Exclude unsuitable candidates and allocate resources through MTE.
4. Qualify an extension through observation, reasoning, or controlled experiment.
5. Establish a new support only where the evidence warrants it.
6. Reassess the remaining Gap and repeat, branch, or stop.

A chain of weak analogies does not become strong merely by growing longer. Active support acquisition seeks independent observations, alternative Perspectives, or controlled experiments. Path-level distortion and cumulative assumptions must be tracked. A failed extension can itself become negative intelligence for future attempts.

This is a proposed engineering mechanism for Gap exploration, not a guarantee that every Gap is bridgeable. See NCII-012 and NCII-013 for the planned detailed treatment.

## 11. LLMs and the everyday intelligence opportunity

LLMs can often produce analogies, alternative explanations, examples, and adaptations in response to natural-language requests. This observable behavior makes them useful candidate sources for NCII research. It does not establish that their internal mechanisms implement CCC inheritance or the proposed primitive registry.

A hybrid system could ask an LLM to identify the smallest useful fragment of a historical method, explain which assumptions must be changed, and generate a counterexample. SI structures could then record the candidate, check constraints, organize provenance, and support controlled qualification.

An active distillation protocol should compare the extracted asset against the original task behavior and test it in new contexts. Fluency is not evidence of successful inheritance. The goal is to obtain reusable, independently testable assets rather than merely attractive explanations.

## 12. A small worked example: inheriting a rollback idea

Suppose a researcher is designing a reversible experimental workflow. Three historical sources are available:

| Source | Candidate fragment | Initial decision |
|---|---|---|
| Database transaction | Record a change and support rollback | Probe adaptation |
| Image editing history | Preserve intermediate states | Probe storage trade-off |
| Permanent deletion procedure | Remove all earlier states immediately | Exclude if reversibility is mandatory |

The first source contributes a reversible transition, not a complete database engine. The second contributes state retention, not an image-processing pipeline. The third conflicts with a declared hard constraint in this example.

A candidate composite method is to record each experimental delta, retain a checkpoint, and test restoration after an injected failure. Qualification would require demonstrating restoration of the relevant state, identifying external effects that cannot be rolled back, and measuring storage and execution costs. No such test has been performed for this paper.

If qualified, the rollback fragment could become an asset available to subsequent workflows. If restoration fails for external effects, that failure defines a new constraint or residual. Both outcomes can contribute to learning.

## 13. Measuring the value of small-change intelligence

Counting fragments alone rewards clutter. Counting only successful final methods hides the cost of exploration. A useful evaluation should track both benefits and costs.

Let n_s be the number of distinct source assets called in an episode, n_c the number of distinct new candidate assets generated, and n_q the number of distinct new assets qualified within a declared scope. For n_s greater than zero, define illustrative proliferation ratios:

$$
R_g=n_c/n_s,\qquad R_v=n_q/n_s.
$$

These are descriptive ratios, not proof of net value. Qualification must use a fixed criterion, and duplicate or merely renamed assets should not inflate counts. Report the ratios alongside error rate, candidate novelty, coverage, validation cost, reuse frequency, and maintenance cost.

An illustrative efficiency measure is

$$
\eta=\frac{\sum_{k\in Q}V(k)}{C_{generation}+C_{qualification}+C_{maintenance}},
$$

for positive total cost and a declared value function V. This is an evaluation proposal, not a replacement for MTE. Value and cost units must be specified; comparisons across domains may be inappropriate.

## 14. Falsifiable hypotheses and MVP design

| Hypothesis | Test | Evidence against the hypothesis |
|---|---|---|
| SCH-1: partial inheritance improves useful candidate coverage | Compare complete-method reuse with fragment reuse under equal budgets | No coverage gain, or gain offset by unacceptable errors |
| SCH-2: directed inheritability improves selection | Compare similarity-only ranking with target-aware ranking | No improvement on held-out misleading analogies |
| SCH-3: compatible fragments support method growth | Test single-source versus multi-source composition | Composition fails to improve task success or cost |
| SCH-4: governance prevents fragment overload | Stress-test increasing candidate volume with and without MTE controls | Controls fail to reduce waste or suppress valuable candidates excessively |
| SCH-5: qualified fragments support later frontier extension | Run sequential tasks with and without reusable qualified assets | No improvement in later Gap resolution under matched resources |

These local identifiers are paper-specific; the repository-wide hypothesis registry will maintain the consolidated mapping.

A minimal experiment can use a small collection of historical cases with annotated assets, constraints, and outcomes. Hold out target tasks and misleading analogies. Compare strict inference or complete-method retrieval, similarity-only retrieval, partial inheritance, governed partial inheritance, and governed recursive extension. A later phase can add LLM-only and LLM–NCII hybrid baselines.

Use matched task information and resource budgets. Predefine qualification criteria, record rejected candidates, and separate development from evaluation cases. Include independent review where feasible. Report uncertainty and negative results. The experiment should test whether the added structural machinery provides value beyond established retrieval and adaptation techniques.

## 15. Related perspectives and boundaries

Analogical reasoning, case-based reasoning, transfer learning, compositional generalization, cognitive apprenticeship, and knowledge graph reasoning all offer relevant foundations. NCII does not claim to have invented borrowing, imitation, or analogy. Its proposed contribution is an engineering organization of fine-grained inheritance assets, directed qualification, lifecycle governance, and recursive frontier growth within SI.

Useful starting points for a later literature review include Gentner's structure-mapping theory (1983), Kolodner's *Case-Based Reasoning* (1993), and Pan and Yang's survey of transfer learning (2010). These are orientation references, not a comprehensive review or evidence for the NCII hypothesis.

Biological observations require additional caution. Animal imitation and flexible behavior may motivate computational models, but similar outward behavior can arise through different mechanisms. No neural or evolutionary equivalence is asserted here.

## 16. Research intelligence as an everyday inheritance case

Human–AI research collaboration provides another possible observation setting. A research team may reuse a prior definition, an experimental pattern, a repository organization method, or a previously discovered counterexample. Each new research artifact can become a source of small-change intelligence for the next investigation.

The resulting comparative advantage may grow through accumulated assets and improved collaboration methods. This need not imply online updating of an LLM's parameters. Learning can occur in the external research structure, human practice, shared language, and reusable methods.

The NCII research process itself motivates this conjecture, but it cannot independently validate it. A longitudinal study would need to measure actual reuse, error propagation, validation effort, and research outcomes rather than publication counts or presentation quality alone.

## 17. Open residuals and Relay invitation

Several questions remain deliberately open. What is the appropriate asset granularity for different tasks? How can a system detect an implicit fragment that a learner used but cannot articulate? When does decomposition destroy useful context? How can a system recognize incompatible fragments before costly composition? How should subjective preferences be inherited without treating them as objective truths? When does a growing network deserve a new differential-tree organization?

Readers need not be specialists to contribute. An everyday example of borrowing a small idea, a failed analogy, or a successful adaptation can be a useful Relay Piece. A minimal contribution can record:

```yaml
situation: "What problem was encountered?"
source: "What earlier experience or example was recalled?"
borrowed_fragment: "What exactly was reused?"
not_inherited: "What was deliberately left behind?"
transformation: "What changed for the new context?"
constraints: "What conditions mattered?"
outcome: "What happened, including failures?"
evidence_status: "Observation, hypothesis, or independently checked result"
open_residual: "What remains unexplained?"
```

A counterexample is as welcome as a success. The aim is to build a collection of cases that can help refine or reject the proposed primitives, not merely accumulate favorable anecdotes.

## 18. Conclusion

Intelligence is not only expressed in complete solutions. It can also be expressed in the ability to notice, select, adapt, and combine small contributions from existing experience. The Small-Change Hypothesis asks whether these contributions can be organized into a computational resource for growing structural and method intelligence.

The proposed NCII architecture treats weak evidence as a source of candidates, not a substitute for proof. It couples selective inheritance with MTE governance, explicit provenance, qualification, and recursive support acquisition. Its promise and limits must be established through experiments.

The central invitation is simple: look again at the small things we learn from one another. Some may be the building blocks of much larger intelligence. Others may be misleading or too expensive to reuse. Understanding the difference is the research task.

---

### Repository navigation

- [NCII-001 — Overview](NCII-001-Node-CCC-Intelligence-Inheritance-Overview.md)
- [NCII-003 — Beyond Strict Transfer and Syllogistic Reasoning](NCII-003-Beyond-Strict-Transfer-and-Syllogistic-Reasoning.md)
- [NCII-005 — Weak Evidence and Intelligence Inheritability](NCII-005-Weak-Evidence-and-Intelligence-Inheritability.md)
- [EX-001 — Everyday Borrowing Lab](../examples/EX-001-Everyday-Borrowing-and-Small-Change-Intelligence-Lab.md)
- [SPEC-001 — Inheritable Intelligence Assets](../specs/SPEC-001-Node-CCC-Inheritable-Intelligence-Assets.md)
- [Inheritance Primitives Registry](../research/INHERITANCE-PRIMITIVES-REGISTRY.md)

Links to companion assets are planned repository-relative references and may not resolve until those assets are generated.
