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

The wiki states one rule, in `Effective Weight.md` and `EVOLoRA Mesh.md`:

`effective_weight = authority_weight × relevance`

Relevance of zero means influence of zero. Those pages describe authority as
high or medium. They do not publish a numeric authority table.

The legacy mesh code states a different rule. At `ItIsYeBananaduck/EVO`
`845047c3e8eb1dfa99729c08ae4335007b651244`,
`flutter_app/lib/features/evolora_mesh/mesh_engine.dart` lines 29–47 set
`effectiveInfluence = baseWeight × relevance × availability`.
`policy_weights.dart` lines 13–56 hold `PolicyWeights.defaultWeights`, a static
numeric table. This page does not copy that table and does not choose it over
the wiki rule. The choice is
`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md` item U5.

Neither statement makes the formula adaptive. "Global rules fade as user
confidence increases," in `Effective Weight.md`, describes relevance changing
with evidence. It does not authorize a second formula.

The recovery, with paths, is
`wiki/reconciliation/phase-one/EVOLORA_MESH_WIKI_RECOVERY_NOTES.md`. The audit's
keep-versus-LoRA split recorded there is evidence, not an owner decision. In
short:

- The wiki states two factors. The code states three. This page does not
  choose. Both are model-independent in the sense that neither sentence
  requires a LoRA file. The historical engine that ran the three-factor product
  was a LoRA mesh. U5 holds the choice.
- Illustrative stack scales in `EVOLORA_MESH_ARCHITECTURE.md` (for example 0.7
  and 0.3) are an example, not a numeric rule. The static table in
  `policy_weights.dart` is also not copied.
- `Simple Template Weighting + Exploration.md` is an EVOlearn template-selection
  constraint with its own existing thresholds. Those thresholds stay in that
  page. They are not generalized into this formula.
- `Shard Confidence Weighting.md` is a Swarm merge rule. It is a different
  mechanism.
- `EVO — MemoryBrief and Conversation Memory.md` records a 70/30 hybrid
  retrieval implementation. That is historical conversational retrieval, not
  this formula.
- EVOmind does not apply aggregate user data at a reduced weight. It excludes
  that data from personalized behavioral understanding
  (`EVOmind_Aggregation_Exclusion.md`).

The objective is model-independent evidence governance that can run on Apple
Foundation Models and on other local providers. `EVO_Intelligence_Harness_Doctrine.md`
already says a model swap does not replace identity, invalidate Talents, or
expand authority. A profile is subject to that rule.

`Cold Start Safety.md` says global systems dominate until sufficient user data
exists. The mesh code does not do that: its relevance count stays at zero, so
influence stays at zero. `User LoRA Silence Condition.md` says a user adapter
with no relevant signal contributes nothing. How cold start should behave is
part of U5. This page adds no threshold for "sufficient."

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
