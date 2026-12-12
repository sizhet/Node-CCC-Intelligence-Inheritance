# Relay — NCII

**Node CCC Intelligence Inheritance (NCII)**  
*From Weak-Evidence Reasoning and Everyday Intelligence Inheritance to Growing Intelligence Cantilevers and Autonomous Method Learning*  
Baseline: v0.1.0 | December 2026

## 1. Purpose

This directory is the entry point for incremental research contributions to NCII. The initial release establishes a research baseline; subsequent Relay Pieces may extend, challenge, refine, implement, or independently evaluate that baseline without requiring a wholesale reconstruction of the repository.

NCII studies how intelligence can be partially inherited, transformed, qualified, and used to support further intelligence growth. Its research organization should embody the same principles. A contributor need not solve an entire problem. A small observation, a counterexample, an improved transformation operator, a reproducible experiment, or a newly discovered constraint may constitute a valuable contribution.

See the [open invitation](../RELAY-INVITATION.md), [future directions](../FUTURE-DIRECTIONS.md), and [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) for the broader research agenda.

## 2. Relay as a Growing Intelligence Cantilever

![Conceptual architecture of growing intelligence cantilevers](../figures/Fig-013-Weak-Evidence-and-Gaps-Cantilever-Engineering.png)

*Conceptual research architecture, not an experimentally established performance result. The governing semantics are specified in SPEC-010 and SPEC-011.*

A Relay Piece may supply an anchor, a candidate extension, a new support, a counterexample, or a more precise description of a Gap. The following correspondences are proposed as a research organization model, rather than a claim that all research must follow a linear path.

| GIC object | Research relay interpretation |
|---|---|
| Gap | An unresolved question, missing method, evidence deficit, or engineering limitation |
| Anchor | A versioned research asset with an explicit scope of support |
| Frontier | The current boundary of an investigation |
| Segment | A proposed or qualified incremental contribution |
| Support | Evidence, a reproducible computation, a constraint, or a qualified method supporting a particular extension |
| Residual | Remaining uncertainty, conflict, failure, or limitation |

A useful contribution may revise an anchor, shorten an invalid extension, or expose an infeasible objective. Growth is not synonymous with increasing the number of documents or extending every branch. A qualified contribution does not automatically become a qualified recursive support for another contribution.

## 3. Initial relay entry points

The following opportunities are indexed against the initial research program. They are invitations, not claims of completed work or assignments to named contributors.

| Invitation | Minimum useful contribution | Related residuals | Hypotheses |
|---|---|---|---|
| RI-01 Small-change intelligence | One contextualized everyday inheritance case | OR-001 | H01 |
| RI-02 Similarity versus inheritability | A paired example where similarity and useful transfer diverge | OR-003 | H02 |
| RI-03 Partial inheritance | A mask, dependency closure, or transformation test | OR-002, OR-004 | H01 |
| RI-04 Growing organization | A weak network fixture with a proposed or rejected parent | OR-006, OR-007 | H03, H04 |
| RI-05 Two-Ways CCC | A forward/backward investigation with explicit evidence dependencies | OR-008 | H05 |
| RI-06 Low-cost exclusion | A scoped exclusion rule and a false-exclusion test | OR-009 | H06 |
| RI-07 Anti-jamming | A duplicate, provenance-cycle, or budget stress fixture | OR-010, OR-011 | H06, H07 |
| RI-08 Growing cantilever | A bounded extension with a documented join contract | OR-012, OR-013 | H08 |
| RI-09 Active support | A controlled observation or independent support test | OR-014, OR-015 | H09, H10 |
| RI-10 LLM active distillation | A reproducible elicitation and external qualification protocol | OR-016 | H11 |
| RI-11 Method learning | A retained method or learning-policy revision tested on held-out tasks | OR-017 | H12 |
| RI-12 Collective relay | A portable contribution package and a reuse evaluation | OR-018 | Exploratory; H12 where applicable |

Consult the [hypothesis registry](../research/TESTABLE-HYPOTHESES.md) for actual hypothesis definitions and the [primitive registry](../research/INHERITANCE-PRIMITIVES-REGISTRY.md) for operation semantics. The mappings above are suggested starting points, not exclusive classifications.

## 4. Incremental directory convention

A small contribution may initially be submitted as a single Markdown document or a reproducible fixture. When it develops into a substantial research unit, the recommended organization is:

```text
relay/
├── README.md
└── RP-001-Descriptive-Research-Title/
    ├── README.md
    ├── RP-001-Descriptive-Research-Title.md
    ├── extensions/
    ├── specs/
    ├── examples/
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   └── OPEN-RESIDUALS-AND-RELAY.md
    ├── figures/
    └── implementation/
```

This tree is illustrative. Create only the directories and files required by the contribution. RP-001 is an example of a future NCII-local identifier, not an existing Relay Piece. Identifiers in other SI repositories remain scoped to those repositories. Assign a stable identifier when a contribution is registered; use a descriptive working title before registration. Do not renumber accepted contributions to reflect changing priorities.

A Relay Piece should identify its baseline, entry question, inherited assets, new contribution, evidence, limitations, and remaining research opportunities. Local README files should provide navigation and explain how the contribution relates to the parent research program.

## 5. Minimum Relay Piece contract

The following YAML is a suggested human-readable submission template, not a finalized machine schema. Null values represent missing information, not negative evidence. An observation-only contribution need not invent a computational model or a validation result.

```yaml
relay_id: null
relay_version: 0.1.0
baseline: NCII-v0.1.0
title: null
contributors: []
contribution_type: observation
related_invitations: []
related_residuals: []
related_hypotheses: []
source_assets: []
source_versions: []
perspectives: []
problem_or_gap: null
inherited_fragments: []
transformation: null
applicability_conditions: []
dependencies: []
new_contribution: null
evidence_refs: []
provenance_roots: []
qualification:
  outcome: Inconclusive
  scope: null
  procedure: null
permissions_requested: []
permissions_granted: []
residuals: []
reproduction_instructions: null
rights_and_attribution: null
status: Proposed
supersedes: null
```

Evidence references should identify accessible source material or explain access restrictions. Record whether a result is analytical, synthetic, executed, comparative, or independently confirmed using the conventions in [CLAIMS-AND-EVIDENCE.md](../research/CLAIMS-AND-EVIDENCE.md). A synthetic fixture can be valuable without being a real-world measurement. An AI-generated explanation is not independent confirmation of the claim it explains.

## 6. Open generation, controlled admission

The proposed relay workflow is:

```mermaid
flowchart TD
    A[Observation or research residual] --> B[Candidate Relay Piece]
    B --> C[Scope, rights and provenance review]
    C --> D[Low-cost exclusion and duplicate checks]
    D --> E[MTE-guided prioritization]
    E --> F[Qualification or controlled probe]
    F --> G{Scoped outcome}
    G -->|Supported| H[Versioned integration]
    G -->|Refuted| I[Retain scoped negative result]
    G -->|Inconclusive or conflicted| J[Defer, revise or branch]
    H --> K[Separate recursive-support review]
    I --> L[Residual registry]
    J --> L
    K --> L
    L --> A
```

This is a proposed manual or future automated workflow. No active submission service, review board, or automated qualification engine is implied.

Low-cost exclusion may identify a duplicate, an incompatible interface, an explicit hard-constraint conflict, a scoped historical refutation, a dependency problem, or a permission restriction. Exclusion decisions should retain their scope and reasons. Resource-based deferral is not refutation. Weak evidence alone is not a sufficient reason to reject a potentially useful contribution.

MTE-guided prioritization should consider the prospective research value and cost of investigation, including the opportunity cost of pursuing competing Gaps. A score is not a substitute for evidence or permission. Contributions may be archived as observations or proposals without being admitted as qualified reusable intelligence.

## 7. Qualification and recursive support

Use the qualification procedures in [SPEC-007](../specs/SPEC-007-Multi-Perspective-and-Two-Ways-CCC-Qualification.md) and the lifecycle conventions in [SPEC-003](../specs/SPEC-003-Intelligence-Inheritance-Edge-and-Lifecycle.md). Keep contribution status, qualification outcome, and operational permissions distinct.

A supported result must identify the target, perspective, conditions, evidence, and permitted use. Inconclusive and conflicted results should remain visible. A negative result should be retained within its tested scope rather than generalized into an unrestricted prohibition.

Before granting recursive-support permission, check the proposed downstream use, join contract, dependency closure, evidence provenance, and cumulative distortion. Obtain new support where existing evidence is insufficient. If the source changes, localize affected downstream assets and requalify or invalidate them as appropriate.

The relevant engineering contracts are [SPEC-010](../specs/SPEC-010-Growing-Intelligence-Cantilever-Data-Model.md) and [SPEC-011](../specs/SPEC-011-Cantilever-Extension-and-Active-Support-Algorithms.md).

## 8. Anti-research-jamming and sustainable growth

Research intelligence may proliferate, but original evidence must not be artificially multiplied by circular inheritance. Multiple paraphrases, citations, or AI-generated restatements of one source do not create independent observations.

Use canonical identifiers, versioned dependency records, and provenance-root resolution. Preserve conceptual cross-links while preventing circular version-level derivation. Deduplicate equivalent candidates without erasing genuinely distinct perspectives. Apply bounded review budgets and backpressure when candidate generation exceeds qualification capacity.

Track candidate production, scoped qualification, durable reuse, maintenance costs, and unresolved residuals separately. A growing document count is not a measure of validated intelligence growth. Where practical, compare retained value and reuse against the total cost of generation, qualification, and maintenance.

See [SPEC-009](../specs/SPEC-009-Anti-Jamming-Provenance-and-Proliferation-Control.md) and [NCII-011](../papers/NCII-011-Controlled-Intelligence-Proliferation-and-Anti-Jamming.md).

## 9. Portable human–AI research intelligence

Human and AI collaborators may contribute complementary knowledge, perspectives, examples, algorithms, and counterexamples. The resulting research assets should be understandable and reusable beyond the original conversation or particular AI instance.

Record the relevant task context, model or tool version where available, prompts or reproducible procedures when appropriate, source material, and the distinction between generated proposals and observed results. Do not require hidden reasoning traces. Do not claim that a model has acquired persistent internal method intelligence merely because a conversation or external memory contains a successful method.

Protect confidential information, obtain permission for restricted materials, and credit original contributors. AI-mediated explanation can help transfer research context, but cannot replace access rights, independent evidence, or accountable authorship. Contributions should follow the repository's applicable license and any third-party restrictions; verify these before integration.

## 10. Registry and release governance

### Current Relay Piece registry

| Identifier | Title | Status |
|---|---|---|
| — | No numbered Relay Piece registered in this initial index | Open for future contributions |

The initial baseline consists of the core research assets indexed in [CONTENTS.md](../CONTENTS.md). Do not treat proposed future directories as existing files.

When a Relay Piece is accepted for archival, add its identifier, relative link, version, contribution type, qualification scope, and related residuals to this registry. Update the root [CHANGELOG](../CHANGELOG.md) and relevant navigation or research registries when the contribution changes the baseline. Keep superseded versions discoverable through version history; record branches and invalidations explicitly.

A new Relay Piece need not trigger an immediate DOI release. Group compatible increments when useful, while retaining attribution and traceability. A version increment does not itself establish increased evidence maturity.

## 11. Where to begin

- Everyday observations: [NCII-002](../papers/NCII-002-Everyday-Intelligence-and-the-Small-Change-Hypothesis.md) and [EX-001](../examples/EX-001-Everyday-Borrowing-and-Small-Change-Intelligence-Lab.md).
- Algorithmic counterexamples: [EX-007](../examples/EX-007-Similarity-versus-Inheritability-Delta-Lab.md) and [EX-008](../examples/EX-008-MTE-Exclusion-and-Learning-Jam-Stress-Lab.md).
- Frontier engineering: [EX-009](../examples/EX-009-Growing-Intelligence-Cantilever-Lab.md) and [EX-010](../examples/EX-010-Multi-Source-Cantilever-and-Active-Support-Lab.md).
- Method learning: [EX-012](../examples/EX-012-Autonomous-Method-Growth-through-Partial-Inheritance-Lab.md) and the [implementation guide](../implementation/README.md).
- Independent evaluation: [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [baselines](../research/BASELINES-AND-RELATED-WORK.md).

For a broader reading route, return to [START-HERE.md](../START-HERE.md). For a contribution that does not fit the current taxonomy, describe the phenomenon and its residual rather than forcing it into an existing category.

## 12. Closing invitation

A Relay Piece is not required to be a large ingot of intelligence. A small piece of intelligence, with a clear origin, a meaningful destination, and an honest account of its limitations, may become the support for a much larger discovery.

> The value of intelligence lies not only in what it knows, but also in what other intelligence can inherit from it, and what new intelligence can grow from that inheritance.

Let the research itself become an open, qualified, and growing intelligence cantilever.
