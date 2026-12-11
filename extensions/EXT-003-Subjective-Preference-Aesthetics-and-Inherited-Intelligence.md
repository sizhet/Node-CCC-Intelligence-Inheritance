# EXT-003 — Subjective Preference, Aesthetics and Inherited Intelligence

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Version: v0.1.0 | Research Extension | December 2026

## Abstract

People inherit not only facts, constraints and methods, but also ways of noticing, appreciating, arranging, expressing and choosing. A person may borrow the rhythm of a poem, the organization of a familiar room, the visual balance of a painting or the convenience of a colleague's workflow without adopting the source's entire preference system. Such inheritance is often partial, contextual and supported by weak evidence. This extension proposes a structural representation of preference-bearing intelligence within NCII. It distinguishes preference observations from inferred preferences, expressive success from factual correctness, and personal appreciation from permission to act. It develops candidate primitives, a versioned preference inheritance record, a controlled synthetic experiment and a research agenda for preference-aware method growth. Subjectivity is treated as an additional dimension of intelligence, not as noise to be removed or a universal objective to be imposed. All proposed algorithms and comparative advantages remain subject to validation.

![Intelligence transmission, circulation and evolution](../figures/Fig-004-Intelligence-Transmission-Circulation-and-Evolution.png)

*Figure 4. The NCII circulation continuum provides a conceptual foundation for studying the movement and transformation of preference-bearing intelligence. The figure is a shared framework illustration, not evidence of aesthetic learning performance.*

## 1. Everyday intelligence beyond objective optimization

Consider a person rearranging a desk after visiting a friend's workshop. The person may inherit the idea of keeping frequently used objects within reach, while rejecting the friend's color scheme and adapting the arrangement to a smaller space. Another person may prefer a visually quiet desk even if retrieval requires slightly more movement. Both may be competent, yet their choices differ.

A reader may enjoy the pacing of a story without endorsing its narrator's opinions. A designer may borrow the contrast between dense and empty regions in an original composition without copying its content. A learner may prefer an example-first explanation in one domain and a formal definition in another.

These cases motivate the hypothesis that a substantial class of everyday inheritance concerns partial evaluative and expressive intelligence. No claim about its population-wide prevalence is made here. The research question is whether explicit structural representations can improve its discovery, controlled reuse and revision.

## 2. Preference-bearing intelligence as a CCC asset

A Node CCC may contain descriptive, operational and evaluative intelligence. A preference-bearing asset can express a comparison, an attention pattern, a desired experience, a tolerance, a conditional choice or a style relation. It need not assert an objective property of the world.

Distinguish four objects:

- Preference observation: a recorded choice, rating, statement or response under specified conditions.
- Preference hypothesis: a candidate explanation or generalization of those observations.
- Preference-bearing asset: a scoped representation suitable for discovery or qualified reuse.
- Preference-guided method: an operation or calling path that uses such assets to generate or select alternatives.

For example, choosing a spacious layout once is an observation, not proof of a stable preference for minimalism. The choice could reflect fatigue, accessibility needs, a deadline or the available alternatives. A preference hypothesis must retain these residuals rather than convert one observation into an unconditional identity label.

## 3. Subject, context and Perspective

Represent a preference request as

`r = (s, o, a, P, C, t, U)`

where `s` is the authorized preference subject, `o` is the evaluated object or alternative set, `a` is the candidate asset, `P` is the evaluation Perspective, `C` is the context, `t` is the observation or validity time, and `U` is the intended use.

Candidate evaluation Perspectives include convenience, comfort, expressive resonance, visual balance, familiarity, novelty, accessibility and task efficiency. These are illustrative local Perspectives, not a replacement for canonical Subject-SOS role trees.

A preference may change with the subject's role, task, environment or experience. The same person can prefer a dense engineering dashboard during diagnosis and a sparse presentation during communication. The system should preserve both observations and their conditions instead of forcing them into a contradictory global profile.

## 4. Preference is not a single universal scalar

A useful MVP can represent evaluation as a vector:

`v_P(x | s,C) = (utility, convenience, comfort, aesthetic_fit, novelty, uncertainty)`.

Components require defined scales and observation procedures. Some may remain unknown. Pairwise comparisons, partial orders, explicit vetoes and sets of acceptable alternatives can be more faithful than a forced total ranking.

A weighted score may be used for a specific, authorized decision when the weights and scales are meaningful. It is not a universal measure of beauty or human value. Different subjects' ratings need not be interpersonally comparable. Even one subject's ratings may not be comparable across contexts without calibration.

Hard feasibility, safety, accessibility requirements and permissions remain separate from preference scores. MTE governs candidate selection and resource allocation; a local preference score is only one possible input.

## 5. Candidate inheritance primitives

| ID | Primitive | Candidate operation |
|---|---|---|
| PA-01 | Selective Feature Borrowing | Retain a preferred local feature while excluding unrelated source properties. |
| PA-02 | Relational Style Mapping | Transfer contrast, rhythm, balance or ordering relations rather than literal content. |
| PA-03 | Preference Comparison | Localize dimensions explaining a choice among alternatives. |
| PA-04 | Contextual Preference Adaptation | Transform a preference-bearing asset for a different task or environment. |
| PA-05 | Convenience Method Inheritance | Borrow a local operation that reduces experienced effort. |
| PA-06 | Negative Preference Inheritance | Retain a disliked or failed pattern as scoped avoidance intelligence. |
| PA-07 | Multi-Source Preference Composition | Propose a new alternative combining compatible features from multiple sources. |
| PA-08 | Perspective Re-expression | Express an inherited evaluative relation in another medium or representation. |
| PA-09 | Preference Boundary Probing | Identify conditions under which an observed preference changes. |
| PA-10 | Preference Revision and Branching | Preserve, specialize, revise or retire an asset when new evidence appears. |

These are candidate specializations of the NCII inheritance primitives, not a closed taxonomy or ten independently validated algorithms. They can overlap. Their engineering value depends on explicit interfaces, counterexamples and reproducible qualification procedures.

## 6. Partial inheritance and dependency preservation

Suppose an original layout has three assets: a repeated visual rhythm, a muted palette and a dense information arrangement. A target may inherit the rhythm, exclude the palette and conditionally inherit the density only when legibility requirements are met.

Use the four mask states from [SPEC-004](../specs/SPEC-004-Partial-Inheritance-Masks-and-Transformation-Operators.md): Include, Exclude, Conditional and Undecided. A transformation may change medium, scale, spacing or role assignment. Dependencies must be retained or explicitly replaced. A visual rhythm that depends on contrast cannot be assumed to survive arbitrary changes in contrast.

The source's popularity, reputation or aesthetic success is not transferable evidence of target success. A candidate mapping requires target-context observations. Likewise, borrowing a preference-bearing structure does not imply adopting the source person's beliefs, identity or entire style.

## 7. Weak evidence and preference inheritability

Similarity can help discover a candidate but does not establish preference inheritability. Two layouts with high visual similarity may differ in readability. Two apparently unrelated workflows may share a valuable low-effort interaction pattern.

Following [SPEC-002](../specs/SPEC-002-Weak-Evidence-and-Inheritability-Scoring.md), distinguish representation similarity from directed, conditional inheritability. A candidate assessment should identify the selected asset, target context, transformation, supporting observations, conflicts and unresolved residuals.

An explicit statement of preference can be strong evidence of what the subject presently requests, while still providing weak evidence about future contexts. Behavioral signals may be ambiguous. Absence of a choice is not necessarily dislike. Repeated copies of one rating do not create independent evidence.

## 8. Two-Ways CCC qualification for subjective intelligence

Forward qualification asks: if the proposed preference hypothesis applies, what observable response or comparison should follow under specified conditions?

Backward qualification asks: given the observed response, which preference hypotheses and alternative explanations remain compatible?

For example, a person chooses a sparse interface. A forward hypothesis predicts a similar choice when information content and accessibility are controlled. Backward analysis considers visual calm, faster scanning, familiarity, reduced cognitive demand or a temporary task requirement.

The two directions are complementary, not logical inverses or independent evidence by default. Counterexamples and controlled changes can narrow applicability. A subject's explicit correction should be recorded as new evidence and should trigger appropriate revision. The system must not insist that an inferred profile is more authoritative than the person's current authorized instruction.

## 9. Qualification dimensions and operational permissions

A candidate may be expressive but factually misleading, aesthetically preferred but inaccessible, convenient but unsafe, or culturally familiar but inappropriate for a new audience.

Maintain separate qualification dimensions for factual correctness, functional feasibility, expressive effectiveness, preference fit, accessibility and authorization. A supported preference hypothesis does not automatically grant execution or recursive support permissions.

Use the lifecycle and scoped permissions in [SPEC-003](../specs/SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md) and [SPEC-007](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md). Discovery, proposal, scoped reuse, execution and recursive support are distinct. A system may recommend a reversible layout alternative without permission to alter a person's actual workspace.

## 10. Candidate Preference Inheritance Record

```yaml
schema_version: ncii.preference-inheritance/0.1
record_id: PIR-001
version: 1
subject_ref: synthetic-participant-A
source_asset_ref: visual-rhythm@1
target_context_ref: reading-dashboard@1
perspectives: [visual-balance, readability]
intended_use: propose-layout-alternative
mask:
  include: [repeated-spacing-relation]
  exclude: [source-content, source-palette]
  conditional: [density-pattern]
  undecided: []
transformation: adapt-spacing-to-target-grid
observations: []
preference_hypothesis: repeated-spacing-may-improve-fit
alternative_explanations: [familiarity, scanning-effort]
constraints: [minimum-text-size, contrast-requirement]
evidence_roots: []
residuals: [target-preference-unknown, readability-untested]
qualification_status: unqualified
permissions_granted: []
lifecycle: Proposed
retention_policy_ref: synthetic-lab-only
```

The record extends, rather than replaces, the Intelligence Inheritance Edge. Production implementations should reference the actual asset, evidence and permission registries. The example contains no real personal data and does not represent an observed preference.

## 11. Controlled synthetic experiment: a reading dashboard

Consider four original layout alternatives for a reading dashboard. The following numbers are synthetic evaluation fixtures, not human ratings. Higher convenience and aesthetic-fit values are better; lower operation cost is better. The feasibility gate is evaluated independently.

| Alternative | Convenience | Fit A | Fit B | Cost | Feasible |
|---|---:|---:|---:|---:|---|
| X0 baseline | 6 | 5 | 6 | 1 | yes |
| X1 whole-style copy | 8 | 9 | 3 | 2 | no |
| X2 partial rhythm inheritance | 8 | 8 | 6 | 2 | yes |
| X3 partial density inheritance | 9 | 5 | 9 | 3 | yes |

X1 violates a stipulated minimum text-size requirement. It is excluded before preference-based selection. For illustration only, use `J = 0.4 convenience + 0.6 fit` among feasible alternatives. Subject A obtains X0 = 5.4, X2 = 8.0, X3 = 6.6. Subject B obtains X0 = 6.0, X2 = 6.8, X3 = 9.0. The preferred feasible alternatives differ. Cost remains a separate MTE input; these scores alone do not establish the final resource decision.

A context delta changes A's task from leisurely reading to rapid diagnosis. If the stipulated fit for X2 changes to 5 and X3 to 9, their scores become 6.2 and 9.0. This demonstrates conditional ranking in a constructed model, not an empirical finding about human preference.

## 12. Preference learning without premature convergence

The system should preserve multiple viable alternatives when evidence is insufficient or when a subject values variety. Exploration should be bounded and authorized. It should not repeatedly solicit ratings for negligible expected value or optimize engagement against the subject's expressed goals.

A candidate update cycle is:

```text
receive authorized task and context
retrieve scoped preference assets and alternative methods
propose partial inheritance candidates
exclude established hard conflicts and duplicates
select bounded probes through MTE
collect authorized observations and explicit corrections
qualify hypotheses under the relevant Perspectives
retain scoped assets, residuals and competing alternatives
revise or branch stale hypotheses through reversible deltas
```

This is a proposed workflow, not an implemented learning system. Unknown observations remain unknown. A failed probe or unavailable response is not a negative preference label. Changes to external systems require separate authorization and may not be reversible even when internal records are.

## 13. Aesthetic diversity and collective intelligence

Multiple subjects may inherit different aspects of the same source. This can generate a family of alternatives rather than a single canonical solution. In collaborative design, individual preferences, shared functional requirements and negotiated group decisions should be represented separately.

A group vote can summarize choices under a stated procedure, but does not establish objective aesthetic truth. Minority preferences and accessibility needs must not disappear through averaging. Where aggregation is appropriate, preserve the method, participation scope, uncertainty and unresolved conflicts.

A growing differential tree may organize recurring expressive relations, while cross-branch links retain unusual combinations. Repeated successful inheritance may suggest a candidate parent CCC; it does not prove membership. Cultural context, authorship and permission boundaries travel with the asset where relevant.

## 14. Preference intelligence and Growing Intelligence Cantilevers

An unresolved design Gap may concern how to make an explanation clearer, a tool easier to use or a representation more appealing to a particular audience. A small inherited feature can become a candidate cantilever segment: a visual hierarchy, an interaction shortcut or a narrative transition.

The segment may be locally preferred yet fail to support a larger design. Join compatibility, functional constraints and target evidence must be checked before granting recursive support. Active support acquisition can request a comparison, accessibility review, independent observation or an alternative Perspective.

A preference residual can also redirect the Gap itself. What initially appears to be a demand for a more attractive interface may turn out to be a demand for clearer navigation. This is a hypothesis to test, not an inference to impose. The GIC should support stopping, deferral and alternative branches rather than indefinite personalization.

## 15. LLM–NCII active distillation

LLMs can propose analogies, original variants, candidate style relations and alternative explanations of preference observations. Their linguistic fluency does not certify the preferences of a real subject. Model-generated ratings must be labeled synthetic unless grounded in an authorized observation process.

An inheritance interview can ask which feature travels, which is excluded, which transformation is required, what conditions matter, what would falsify the hypothesis and what independent observation is needed. SI can return qualified structural assets and counterexamples to the next LLM call. This is external structural feedback, not necessarily parameter learning.

Distill reusable methods such as generating a small set of contrasting alternatives or isolating one visual dimension in a controlled comparison. Qualify those methods independently on held-out tasks. Avoid copying protected expression or inferring sensitive personal attributes from aesthetic choices.

## 16. Proposed MVP and falsifiable hypotheses

Use 24 original synthetic design tasks across reading, navigation and workspace organization, with six synthetic preference profiles and context changes. Split development and holdout tasks by design family; freeze policies before evaluation. A later human study would require informed consent, accessible alternatives, a suitable ethics review where applicable, and a separately justified sample size.

| Group | Configuration |
|---|---|
| E0 | Whole-style copying with common hard gates |
| E1 | Similarity retrieval with common hard gates |
| E2 | Partial feature and relation inheritance |
| E3 | E2 plus contextual preference qualification and MTE |
| E4 | E3 plus revision, provenance and active support |
| E5 | Governed LLM–NCII hybrid |

Use matched resource budgets and common feasibility and permission gates. Record valid alternative coverage, preference-fit regret relative to the synthetic oracle, hard-constraint violations, correction latency, diversity, cost and held-out reuse. Do not expose oracle labels to candidate generators. Report per-profile outcomes, not only averages.

- H1: Partial inheritance increases feasible alternative coverage relative to whole-style copying.
- H2: Context-conditioned assets reduce preference prediction errors under context changes.
- H3: Active comparisons reduce ambiguity relative to passive observations at matched cost.
- H4: Provenance and revision reduce stale preference reuse without excessive maintenance cost.
- H5: Governed hybrid generation increases qualified novel alternatives per resource unit relative to non-hybrid baselines.

Each hypothesis can fail. Define effect thresholds and uncertainty reporting before running experiments. No comparative experiment has been executed for this extension.

## 17. Boundaries, privacy and anti-jamming

Preference records can be personal and sensitive. Collect only authorized information necessary for the task, allow correction and deletion through the appropriate storage controls, limit retention and access, and avoid transferring personal profiles between subjects without permission. Do not infer sensitive identities or psychological diagnoses from style choices.

Anti-jamming mechanisms should suppress exact duplicates, preserve scoped negative evidence, cap repeated probing, track provenance and avoid circular confirmation. Distinct observations may still be correlated. Preference diversity is not duplication merely because alternatives are difficult to rank.

Related research directions include preference learning, multi-objective optimization, recommender systems, human-computer interaction, computational creativity and aesthetic evaluation. This extension proposes a structural integration with NCII; it does not establish novelty over all prior work or superiority over established methods. A systematic literature comparison remains an open Relay task.

## 18. Collective Learning Relay invitation

A reader can contribute a case without knowing SI terminology. Describe an original or authorized example of something borrowed from another person's arrangement, expression or method. Record the selected feature, excluded feature, transformation, context, observed response, alternative explanation and possible counterexample. Separate what was actually observed from what is inferred. Suggest a low-cost test and a condition under which the inheritance should be revised.

Useful companion texts include [NCII-006](../papers/NCII-006-Partial-Full-and-Conditional-Intelligence-Inheritance.md), [EXT-001](EXT-001-Intelligence-Circulation-Efficiency-and-Granularity.md), [EXT-002](EXT-002-Language-Art-Culture-and-Inheritance-Intelligence.md), [EX-003](../examples/EX-003-Metaphor-and-Cross-Domain-Structural-Inheritance-Lab.md) and [EX-011](../examples/EX-011-LLM-NCII-Active-Distillation-Lab.md).

The central research principle is to make subjective intelligence structurally expressible and selectively inheritable without erasing the subject, context or diversity that gives it meaning. Intelligence can travel; preference must remain attributable, revisable and appropriately scoped.
