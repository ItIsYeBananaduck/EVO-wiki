---
title: Application Intelligence Profiles
type: concept
tags: ["EVO","doctrine","intelligence","weighting"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/reconciliation/phase-one/EVOLORA_MESH_WIKI_RECOVERY_NOTES.md
  - wiki/doctrine/EVOLoRA Mesh.md
  - wiki/doctrine/Effective Weight.md
updated: 2026-12-01
---

# Application Intelligence Profiles

Each application may define a domain-specific intelligence profile: how EVO
evaluates and applies knowledge inside that application's domain.

A profile does not create another EVO, another personality, or another Soul.
The individual still has one EVO (`EVO_Identity_Doctrine.md`). Profiles are
domain constraints on that one intelligence.

## Priorities

User preference and safety are priorities in every application. Safety here
includes Soul, `Alice-Limits.md`, and harness-enforced execution limits. Those
are boundaries. They are not evidence weights, and this page does not convert
them into coefficients.

Personality still does not confer execution authority
(`EVO_Permanent_Context_and_Navigation_Doctrine.md`).

## Evidence governance

The model-independent weighting engine is to be preserved. It must not depend
on LoRA adapters, model-weight modification, GGUF layouts, or ENF, VOICE, and
META.

The wiki states `effective_weight = authority_weight × relevance` in
`Effective Weight.md` and `EVOLoRA Mesh.md`. The legacy engine at
`845047c3e8eb1dfa99729c08ae4335007b651244` states
`effectiveInfluence = baseWeight × relevance × availability`
(`mesh_engine.dart` lines 29–47). Any zero factor forces influence 0.

The owner is leaning toward that three-factor product, because role and
evidence eligibility matter for application profiles. That lean is not final
approval. This page does not declare either formula canonical. The authority
table is not made adaptive.

`PolicyWeights.defaultWeights` (`policy_weights.dart` lines 13–56) is a static
table of historical recovered values. The full table, the relevance formula,
the role gates, the blend, and each category's original constraint are in
`wiki/reconciliation/phase-one/EVOLORA_MESH_WIKI_RECOVERY_NOTES.md`. Those
numbers are not approved constants. The relevance count that stays at 0 is an
implementation defect. It is not a canonical requirement. Intended cold start
remains `Cold Start Safety.md`: global systems dominate until sufficient user
data exists, and a source with no relevant signal contributes zero even when
its authority is high. The defect zeroes GU and GT as well, so that page does
not happen in the code.

The eventual engine must be independently testable without a language model.
Deterministic weighting must require no inference. That is a requirement on
the engine. It is not an implementation, and this page does not write one.

Categorical decisions are a separate mechanism from numeric weighted averages.
`MeshEngine.select` returns `candidates.first`. `packages/mesh`
`WeightedSelection` requires weighted selection. That gap is a defect. It does
not make "highest weight" the rule for every category. Each recovered category
constraint is in the notes for review.

In short:

- User preference and safety stay priorities. They are not coefficients.
- Illustrative scales in `EVOLORA_MESH_ARCHITECTURE.md` (for example 0.7 and
  0.3) are an example, not this table.
- `Simple Template Weighting + Exploration.md` keeps its EVOlearn thresholds
  on that page.
- `Shard Confidence Weighting.md` is a Swarm merge rule.
- `EVO — MemoryBrief and Conversation Memory.md` records a 70/30 hybrid
  retrieval implementation. That is historical conversational retrieval.
- The readiness scorer in legacy EVO is EVOtraining readiness. It is not this
  table. Deload is not treated as an ordinary working pattern
  (`Alice Journal System.md`).
- EVOmind excludes aggregate user data. It does not down-weight it
  (`EVOmind_Aggregation_Exclusion.md`).

`Cold Start Safety.md` adds no numeric definition of sufficient, and this page
adds none.

A profile still does not create another EVO. A model swap does not replace
identity, invalidate Talents, or expand authority
(`EVO_Intelligence_Harness_Doctrine.md`).

## Related

- [[EVO_Identity_Doctrine.md]]
- [[Effective Weight.md]]
- [[Authority vs Influence.md]]
- [[EVOLoRA Mesh.md]]
- [[EVOLORA_MESH_ARCHITECTURE.md]]
- [[Cold Start Safety.md]]
- [[User LoRA Silence Condition.md]]
- [[Simple Template Weighting + Exploration.md]]
- [[Shard Confidence Weighting.md]]
- [[EVOmind_Aggregation_Exclusion.md]]
- [[EVO_Intelligence_Harness_Doctrine.md]]
- [[Alice-Limits.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
