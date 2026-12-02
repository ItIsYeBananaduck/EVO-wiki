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

## Evidence sources

Decision 24, 2 December 2026, corrects the meaning of the four sources. The
historical pages that called T a trainer adapter were not edited. Their
reading is superseded for current doctrine. The recovered tables, relevance
formula, categorical first-candidate behavior, and numeric constants stay
research and historical evidence. They are not approved.

- **U.** Knowledge acquired from the individual's personal experiences.
- **GU.** Aggregated user knowledge.
- **GT.** Aggregated professional trainer knowledge.
- **T.** Knowledge acquired from the individual's own professional training
  methodology and experience.

Personal programming uses U, GU, and GT, subject to eligibility and
entitlement. Professional programming uses T and GT. A trainer's personal
fitness profile stays distinct from that trainer's professional programming
profile inside the same EVO. T is not an assigned trainer's evidence source
inside a client's Mesh. Trainer-linked clients receive authorized professional
instructions and programming boundaries. They do not receive access to the
trainer's professional Knowledge Base.

Mesh is primarily for substantial programming decisions. Routine adaptive
operations do not require Mesh. The feature previously easy to misname as
Adaptive Rest is Dynamic Rest. This wiki contains no page that spells the old
name. Historical pages were not rewritten because none of them contained it.

Trainer-linked users generally do not require GU or GT for prescribed
programming, because their trainer provides the program. The client's EVO may
adapt workouts within authorized programming boundaries. Substantial changes
outside those boundaries require trainer involvement. Safety constraints stay
independently enforced.

Authority is defined by decision category. Relevance evolves according to
applicable knowledge. Eligibility and applicability are established before
unnecessary evidence retrieval or weighting.

Gating GT behind Plus is a proposed commercial policy. It is not finalized
pricing or access policy, and it is not approved doctrine.

Clarification 2, 7:58 AM CT, 2 December 2026. This page's use of GU and GT is
EVOtraining programming. It does not extend to EVOmind. Eligibility is
application-specific and purpose-specific. Do not infer a shared aggregate
pool, and do not select aggregation infrastructure.

## Evidence governance

The model-independent weighting engine is to be preserved. It must not depend
on LoRA adapters, model-weight modification, GGUF layouts, or ENF, VOICE, and
META. The owner did not approve a formula. Authority values per category and
the formula remain open. The three-factor product remains a lean, not
approval.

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

Categorical `decide` is used only by safety substitution, the weekly-overload
label, and deload forced stop. Numeric `blend` is used only by weekly
overload. `select` is called only from `decide`, and it assigns
`candidates.first` on both sides of the influence check. The comment says a
later version would be candidate-specific. The highest-influence kind is
written into the rationale only. `WeightedSelection` does not say how a
candidate is scored. The older test does not assert a choice between two
candidate strings. `candidates.first` is not canonical. Highest weight is not
assumed to be the rule for every category.

There are exactly ten `MeshContext` values. A missing weight row returns base
weight 0.0. The code does not say whether that absence is unfinished or an
explicit zero-influence policy. This page does not decide that.
`planEnvelopeApply` and `planPublishSchedule` have rows and no caller.
`nutritionAdjust`, `recoveryGuidance`, and `generalQuery` are router-only and
have no row. `executionMicroadjust` and `planCreateMajor` are adapter-scale
routing only. No production construction of `MeshRouter` was found.
Adapter-scale routing must not become a LoRA or GGUF dependency. The
empty-history test expects every influence to be 0. That is the lock, not
`Cold Start Safety.md`. EVOtraining StrainSync playlist cold start is not a
mesh rule.

The full per-category recovery is
`wiki/reconciliation/phase-one/EVOLORA_MESH_WIKI_RECOVERY_NOTES.md`.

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
