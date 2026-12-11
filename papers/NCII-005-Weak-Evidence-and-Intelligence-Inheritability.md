# NCII-005 — Weak Evidence and Intelligence Inheritability

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
**Version:** v0.1.0 · Research Relay Piece · December 2026

## Abstract

A familiar object, an earlier mistake, or a partially analogous process can suggest a useful way forward without establishing that the suggested solution is correct. Much everyday intelligence appears to operate through such incomplete correspondences. This paper proposes a structural and computational account of weak-evidence intelligence inheritance: the discovery, selection, transformation, qualification, and possible integration of intelligence assets from one Node CCC into another context. Its central distinction is between similarity, evidence supporting an inheritance proposal, and directed, conditional intelligence inheritability. We develop candidate scoring models, typed inheritance records, low-cost exclusion, MTE-governed resource selection, and Two-Ways CCC qualification. We further examine how these mechanisms could support growing differential trees and Gaps cantilever engineering. The proposed models are research designs, not experimentally established algorithms or calibrated probabilities.

**Keywords:** CCC, weak evidence, partial inheritance, similarity, directed inheritability, Perspective, MTE, Two-Ways CCC, structural residual, method learning.

![Similarity versus intelligence inheritability](../figures/Fig-005-Similarity-versus-Intelligence-Inheritability.png)

*Figure 005 (planned). Similarity provides a possible calling signal; asset selection, context, transformation and qualification determine whether a particular inheritance is useful.*

## 1. An everyday starting point

A gardener notices that a support used for climbing plants might help organize loose cables. A programmer remembers a failed scheduling strategy when designing a different allocation system. A teacher uses the balance of a seesaw to introduce an equation. None of these activities requires the two situations to belong to the same strict category.

What moves between situations is not necessarily an entire method. It may be a small structural relation, a constraint, an ordering principle, or a warning. In NCII-002 we call these fragments small-change intelligence. Their usefulness depends on what the recipient needs and what the source can legitimately support.

The engineering question is therefore not simply whether two things resemble one another. It is whether some intelligence associated with one thing can contribute to the other, under a specified Perspective and set of conditions.

## 2. From strict membership to weak evidence

Strict hierarchical reasoning remains valuable. If a membership relation and a universally applicable rule are established, a valid deductive conclusion may follow. But a hierarchical label alone does not establish that every operational property of the parent applies to the child.

NCII extends the candidate-generation mechanism beyond established membership. A weak correspondence may arise from shared attributes, similar relations, comparable process fragments, historical outcomes, or complementary constraints. Such a correspondence licenses investigation, not deduction.

We distinguish three questions:

1. Is there a correspondence worth investigating?
2. Which source intelligence asset might be inherited, and how?
3. What evidence establishes that the resulting asset is applicable in the target context?

The first question can be answered provisionally. The third cannot be bypassed by a persuasive answer to the first two.

## 3. Similarity and distance are calling signals

Let $A$ and $B$ denote Node CCCs, and let $P$ identify a Perspective, including the representation, selected dimensions, metric and relevant granularity. For nonzero vectors in a common encoding space, cosine similarity is

$$S_P(A,B)=\frac{a_P\cdot b_P}{\|a_P\|\|b_P\|}.$$

A possible weak-evidence retrieval band is

$$\theta_{\min,P}<S_P(A,B)<1.$$

For a distance function, the corresponding illustrative band is instead

$$0<D_P(A,B)<\delta_{\max,P}.$$

These are alternative retrieval conventions, not interchangeable inequalities. Cosine similarity can be negative, and cosine distance defined as $1-S$ is not generally a metric satisfying the triangle inequality. Euclidean distance depends on scaling and representation. Thresholds must be chosen for the particular retrieval task.

Neither endpoint is a semantic guarantee. Cosine similarity of one means positive collinearity of nonzero vectors, not identity of their original objects. Zero distance in a lossy representation need not establish operational equivalence. Conversely, a distant source may contain a valuable relational fragment. Exact matches should have their own retrieval route rather than being accidentally discarded by a weak-evidence band.

The threshold is a resource-control parameter, not a truth boundary. A system may use differential trees, metric indexes, MES-SI multi-plane calling, or explicit historical links to generate additional candidates outside this band.

## 4. Directed intelligence inheritability

Represent the intelligence associated with a source node as a collection $K_A$ of identifiable assets. These may include attributes, constraints, rules, methods, relations, path fragments, negative experiences and preferences. Let $k\subseteq K_A$ denote a selected asset or subset, $C$ the target constraints, and $T$ a proposed transformation.

Define an inheritance proposal as

$$h=(A,B,P,k,T,C).$$

Its directed inheritability assessment is written

$$I_P(A\rightarrow B\mid k,T,C).$$

This notation denotes an assessment of the particular proposal, not an intrinsic scalar property of the pair of nodes. The assessment may be a structured record rather than a number. It includes evidence, applicability conditions, unresolved residuals and qualification status.

Generally, $I_P(A\rightarrow B\mid k,T,C)$ need not equal the reverse assessment. A laboratory technique may be adaptable to field work while the reverse adaptation loses required precision. A failure observation may be inherited as a warning without inheriting the failed procedure.

For full inheritance, all assets in a declared scope must be assessed; full inheritance never means that everything about a source object is transferable. Partial inheritance selects only relevant fragments. Conditional inheritance preserves prerequisites. Transformed inheritance records the mapping and its losses.

## 5. A four-case diagnostic

| Similarity | Potential inheritability | Illustrative situation |
|---|---|---|
| High | High | Two compatible scheduling tasks share a resource-allocation constraint. |
| High | Low | Two visually similar connectors have incompatible electrical ratings. |
| Low | High | A queueing principle from a clinic suggests a software request scheduler. |
| Low | Low | A retrieved object offers no relevant asset under the current task. |

The table is conceptual. Inheritability labels require a declared asset, context and assessment procedure. A single pair may occupy different cells under different Perspectives. The connector example may permit inheritance of a mounting idea but not an electrical specification.

This distinction motivates a central NCII hypothesis: retrieval based only on similarity can be improved by explicitly assessing asset-level, directed inheritability.

## 6. Evidence is structured, not merely accumulated

An inheritance proposal can receive support from several sources: metric correspondence, structural alignment, historical transfer cases, known mechanisms, independent observations, or controlled experiments. It can also receive opposition from counterexamples, incompatibilities, transformation losses and unresolved prerequisites.

A practical evidence record should distinguish:

- the observation or source artifact and its version;
- the claim or asset that it supports or challenges;
- the Perspective and context in which it applies;
- whether it is direct evidence, an analogy, a derived claim or an experimental result;
- dependencies on other evidence records;
- unresolved residuals and known limits.

Several descriptions of the same observation do not constitute several independent observations. An LLM paraphrase, a derived CCC and a diagram generated from one historical case may all trace back to the same evidence root. Their representational diversity may aid discovery, but must not inflate evidential support.

Weak evidence is not necessarily unreliable evidence. A highly reliable observation may only weakly support a particular inference because its relevance is limited. Conversely, a strong-looking analogy may rest on an unreliable source. Relevance and source reliability should remain distinguishable.

## 7. A candidate ranking model

For a bounded MVP, define normalized features in $[0,1]$: $s$ for similarity, $r$ for structural alignment, $e$ for supporting evidence, $c$ for soft constraint conflict, and $d$ for transformation cost or distortion. An illustrative ranking score is

$$Q(h)=\operatorname{clip}_{[0,1]}(w_s s+w_r r+w_e e-w_c c-w_d d).$$

With illustrative weights $(0.3,0.4,0.3,0.5,0.2)$, consider two proposals:

| Proposal | s | r | e | c | d | Q |
|---|---:|---:|---:|---:|---:|---:|
| A: close resemblance, poor compatibility | .90 | .30 | .20 | .60 | .20 | .11 |
| B: distant resemblance, useful relation | .35 | .85 | .60 | .10 | .15 | .545 |

The example demonstrates how a distant candidate can outrank a close one. The values are synthetic and the weights are not fitted. This score is neither a probability nor a proof of applicability. Clipping can create ties, additive terms can double-count correlated evidence, and compensatory scoring is inappropriate for mandatory constraints. Unknown features must be represented explicitly, not silently treated as zero. Alternative rankers and uncertainty-aware assessments should be compared experimentally.

Most importantly, $Q$ is only a possible input to MTE selection. It is not a replacement for MTE, and a high score does not authorize learning admission.

## 8. Low-cost exclusion before expensive qualification

An open candidate space does not imply an open admission policy. Cheap checks should remove proposals that violate established mandatory constraints, have incompatible types or interfaces, duplicate an existing proposal without adding a residual, or repeat an already refuted proposal under unchanged conditions.

A distinction is necessary between exclusion and deferral. A known contradiction can justify exclusion within its scope. Missing evidence usually justifies deferral or probing, not a claim of impossibility. A candidate irrelevant to the current task may remain useful elsewhere.

Exclusion records should retain reason, context and source version. If those conditions change, reconsideration may be appropriate. Local Node CCC or Link intelligence can perform some checks before calling expensive external services. This distributes computation without delegating final qualification to a similarity threshold.

## 9. MTE-governed selection

After exclusion, the remaining candidates compete for limited exploration and validation resources under MTE. The relevant considerations include expected usefulness, uncertainty, residual reduction, probing cost, opportunity cost and risk. This paper does not redefine the existing MTE framework or prescribe a universal objective function.

A weakly supported candidate with high potential value and a cheap discriminating test may deserve attention. A strongly supported but redundant candidate may not. A candidate with unacceptable consequences if wrong may require substantially stronger evidence before deployment.

Candidate selection, evidence acquisition and learning admission are distinct decisions. A proposal can be selected for a test precisely because it is uncertain. It must not be admitted as established intelligence merely because it was selected.

## 10. Two-Ways CCC qualification

Forward examination asks what the selected source asset predicts or enables in the target context. Reverse examination asks whether the target's observations, constraints and residuals support the proposed correspondence or reveal an alternative explanation.

For example, a source method predicts that a particular bottleneck causes delay. A target process exhibits delay. Reverse examination must consider other causes rather than treating the observed delay as proof of the proposed bottleneck. A controlled change to the suspected bottleneck may provide more discriminating evidence.

The two directions are complementary and need not be logical inverses. Their agreement can strengthen an assessment only to the extent that the underlying evidence and assumptions warrant it. Qualification should state the accepted scope, remaining uncertainty, failure conditions and revalidation triggers.

## 11. Intelligence Inheritance Edge

A candidate IIE provides an explicit engineering record. The following YAML is illustrative, not a normative schema; SPEC-003 will define the lifecycle contract.

```yaml
id: IIE-demo-005
source_node: clinic-queue-v1
target_node: request-scheduler-v2
perspective: bounded-resource-allocation
inheritance_type: Partial
assets: [priority-with-aging]
transformation: map-wait-time-to-request-age
constraints:
  - preserve-service-deadlines
  - bound-starvation
supporting_evidence: [historical-case-01]
contrary_evidence: []
evidence_roots: [historical-case-01]
residuals: [unknown-tail-latency, unknown-overload-behavior]
ranking_score: null
confidence: null
status: Proposed
version: 1
reversible: true
```

The proposed edge can exist before a differential tree is established. Its lifecycle may include Proposed, Excluded, Deferred, Selected, Probing, Qualified, Integrated, Branched, Invalidated and Archived. A qualified edge is not necessarily integrated; integration also depends on governance and target needs. Source or target revisions can trigger requalification. Reversal means that the integration can be withdrawn or superseded where the implementation permits it; it does not promise reversal of external actions.

## 12. Weak inheritance networks and multiple Perspectives

A differential tree offers efficient upstream, downstream and sibling calling. Cross-branch and cross-level links provide additional sources. Where no tree exists, weak inheritance edges can form a candidate network. Repeated successful mappings may suggest a shared parent, a new organization dimension or a reusable relation. These are hypotheses for structural growth, not automatic consequences of edge frequency.

A Subject-oriented SOS Perspective and a behavior-oriented Perspective can expose different directions of investigation. A known subject may suggest possible behaviors; an observed behavior may suggest candidate subjects. Neither direction proves the other. Role-specific priors, constraints and counterexamples matter.

Multiple Perspectives can provide genuinely complementary evidence or simply re-express the same source. Provenance and dependency tracking distinguish the two. A network should preserve useful non-tree links rather than force every relationship into a hierarchy.

## 13. Gaps cantilever engineering

At a research frontier, the complete method may not yet exist. A weakly supported fragment can suggest a small extension from an established anchor. If the extension is qualified for its intended scope, it may become a new support for subsequent exploration.

Let $K_t$ be current intelligence, $G_t$ the identified gaps, and $\partial K_t$ the relevant frontier. A candidate cycle is

$$C_t=\operatorname{NCII}(\partial K_t,G_t,P),$$
$$A_t=\operatorname{Select}_{MTE}(\operatorname{Exclude}(C_t)),$$
$$\Delta K_t^+=\operatorname{Qualify}(A_t),$$
$$K_{t+1}=\operatorname{Update}(K_t,\Delta K_t^+).$$

Update may integrate, revise, branch or invalidate intelligence. It is not necessarily monotonic addition. A provisional segment may guide a sandbox experiment but must not be presented as an established support. Active support acquisition seeks new observations, experiments or independently grounded sources. Path-level qualification checks accumulated distortion and dependency, rather than trusting a chain of locally plausible links.

This is a proposed engineering mechanism for exploring gaps that previously depended heavily on chance discovery. Its ability to extend a frontier effectively remains to be tested in NCII-012–014 and the associated labs.

## 14. LLM and SI collaboration

LLMs exhibit useful behavioral capabilities in analogy generation, partial mapping, counterexample proposal and linguistic reformulation. NCII treats them as potential pioneers of implicit inheritance intelligence, without claiming that a particular internal mechanism has been established.

A hybrid system may ask an LLM to propose source assets, explain what should not be transferred, identify necessary transformations, and suggest discriminating tests. SI can organize these proposals into explicit CCC assets, typed edges, evidence records and versioned qualification paths. An LLM-generated explanation is a proposal, not independent evidence of its own correctness.

Active distillation should preserve both successful mappings and failed mappings, including the conditions under which each was assessed. This creates a potential bridge from transient dialogue to reusable method intelligence.

## 15. MVP algorithm skeleton

```text
INPUT target, task, perspectives, source_index, budget
frontier = identify_residuals(target, task)
candidates = retrieve_sources(frontier, perspectives, source_index)
proposals = propose_asset_mappings(candidates, target, task)
for h in proposals:
    attach_provenance(h)
    if established_hard_conflict(h):
        record_exclusion(h)
    elif duplicate_without_new_residual(h):
        link_duplicate(h)
    else:
        assess_features_and_unknowns(h)
        enqueue_for_MTE(h)
while budget_available() and queue_nonempty():
    h = select_under_MTE(queue, budget)
    if h is None: break
    result = probe_and_qualify_two_ways(h, budget)
    record_result_and_cost(h, result)
    if qualified_for_scope(result) and admission_authorized(h):
        integrate_versioned(h, result)
    else:
        defer_branch_or_exclude(h, result)
return qualified_assets, rejected_or_deferred_proposals, residuals
```

This pseudocode deliberately leaves domain-specific qualification and MTE policies as interfaces. A bounded budget, termination condition, provenance checks and rollback policy are essential. Recursive calling should be added only after the single-step mechanism is evaluated.

## 16. Controlled experiment design

Construct a small benchmark of source and target contexts with known transferable and nontransferable assets, including high-similarity traps, low-similarity relational matches, missing prerequisites, duplicated evidence and changed source versions. Include both organized and unorganized nodes. Freeze the dataset, Perspective definitions and test budgets before comparing systems.

Compare four local configurations: B0 strict membership retrieval; B1 similarity-only ranking; B2 directed asset-level ranking; B3 B2 with low-cost exclusion, MTE selection and Two-Ways CCC qualification. These local labels are not the repository-wide MVP group identifiers. Hold candidate pools and qualification budgets constant in a ranking ablation; separately compare end-to-end systems under equal resource budgets. Use held-out domains or source families to reduce leakage. Have independent reviewers or executable domain tests assess applicability within a declared scope. Record disagreements and ambiguous cases.

Measure candidate recall, qualified inheritance precision, false admission rate, qualification cost, useful residual reduction, duplicate load and coverage of low-similarity valid transfers. Report denominators and uncertainty; distinguish untested candidates from failures. If confidence is eventually interpreted probabilistically, evaluate calibration on held-out cases. Compare results across thresholds and weights rather than selecting only favorable settings.

## 17. Testable hypotheses and failure modes

| Local hypothesis | Test | Possible falsifier |
|---|---|---|
| H005-A: directed assessment improves ranking | Compare B1 and B2 on asset-level relevance | No improvement or worse held-out ranking |
| H005-B: low-cost exclusion reduces waste | Compare qualification cost and valid coverage with and without exclusion | Lost valid candidates outweigh savings |
| H005-C: complementary Perspectives improve discovery | Compare single and multi-Perspective retrieval under equal budgets | Additional candidates are redundant or mostly invalid |
| H005-D: dependency tracking limits false support | Inject duplicated and cyclic evidence | False admissions remain unchanged or increase |
| H005-E: qualified partial inheritance supports frontier growth | Compare recursive extension with and without independent support | No gain in qualified extension or unacceptable accumulated error |

Important failure modes include representation folding, metric sensitivity, unjustified thresholds, selection bias, circular support, excessive candidate generation, negative transfer, and overconfident explanations. A system may also over-exclude unfamiliar but valuable candidates. Negative results should be retained as research assets, not removed from the record.

## 18. Research positioning and Relay invitation

NCII overlaps with analogical reasoning, case-based reasoning, transfer learning, abductive reasoning and defeasible inference. Relevant starting points include Dedre Gentner's *Structure-Mapping: A Theoretical Framework for Analogy* (1983), Aamodt and Plaza's *Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches* (1994), and Pan and Yang's *A Survey on Transfer Learning* (2010). These are orientation references, not a systematic review or a claim of priority. The proposed contribution is their investigation through explicit CCC assets, directed inheritance edges, MTE governance and recursive structural growth.

Readers need not be AI specialists to contribute. Describe a situation in which something superficially similar was misleading, or something apparently unrelated provided a useful idea. Identify the borrowed fragment, the transformation, the conditions, and what eventually confirmed or refuted the borrowing. Engineers can turn such cases into executable tests. Researchers can challenge the scoring assumptions or propose alternative qualification models.

The central research invitation is to make weak evidence productive without making it authoritative. We need not wait for complete intelligence before exploring a gap, but we must establish what each inherited fragment can legitimately support before building further upon it.

## Related repository assets

- [NCII-002 — Everyday Intelligence and the Small-Change Hypothesis](NCII-002-Everyday-Intelligence-and-the-Small-Change-Hypothesis.md)
- [NCII-003 — Beyond Strict Transfer and Syllogistic Reasoning](NCII-003-Beyond-Strict-Transfer-and-Syllogistic-Reasoning.md)
- [NCII-006 — Partial, Full and Conditional Intelligence Inheritance](NCII-006-Partial-Full-and-Conditional-Intelligence-Inheritance.md)
- [SPEC-002 — Weak Evidence and Inheritability Scoring](../specs/SPEC-002-Weak-Evidence-and-Inheritability-Scoring.md)
- [EX-007 — Similarity versus Inheritability Delta Lab](../examples/EX-007-Similarity-versus-Inheritability-Delta-Lab.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)

*Release note: forward links and the figure reference are planned repository assets. No benchmark has been executed for this paper; all numerical examples are synthetic.*
