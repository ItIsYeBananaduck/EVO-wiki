---
title: "EVOLoRA Mesh recovery notes"
type: page
tags: ['evo', 'reconciliation', 'mesh']
updated: 2026-12-01
---

# EVOLoRA Mesh recovery

Review record. The model-independent weighting engine is to be preserved.
Adaptive intelligence must not depend on LoRA adapters, model-weight
modification, GGUF adapter layouts, or the historical ENF, VOICE, and META
adapters.

Numbers copied from legacy code are **historical recovered values**. They are
not an approved formula and they are not approved constants. The owner is
leaning toward the three-factor product because role and evidence eligibility
matter for application profiles. That lean is not final approval. The authority
table is not made adaptive.

The eventual engine must be independently testable without a language model.
Deterministic weighting must require no inference. That is a requirement. It
is not an implementation.

Sources:

- Legacy EVO `845047c3e8eb1dfa99729c08ae4335007b651244`, read only.
- Wiki pages below as they stand on this branch, historical pages unchanged
  from `78149956df2989729ab373423c058274d93e2215`.
- Read-only recovery that supplied the line citations. This note does not add
  numbers that recovery did not show.

## What is preserved without LoRA

These can be stated without an adapter or a weight edit:

- Four evidence sources: U, T, GU, GT.
- The static per-decision authority table below.
- The product of base, relevance, and availability, once a formula is approved.
  Any zero factor forces influence 0. The three-factor product is the code and
  the owner's current lean. It is not declared canonical.
- Role gates that include or drop a source entirely.
- Numeric blending: a weighted average of numeric suggestions, then a caller clamp.
- A decision record of each source's base, relevance, availability, influence,
  and rationale.
- Categorical decision policies as a separate mechanism from that average.
  Selecting the highest-weighted candidate is not assumed to be right for every
  category.

These cannot be the model-independent mechanism:

- llama.cpp scale application (`MeshRouter.selectAdapters`, scale clamped
  `0.0…2.0`, skip weights `<= 0`, skip missing GGUF files).
- GGUF paths under `AliceAssets/adapters/{user,trainer,global}/*.gguf`.
- ENF, VOICE, and META. `lora_kind.dart` lines 1–9 is only U, T, GU, GT. The
  comment says ENF and VOICE were removed because Qwen2.5 answers without them.
  macOS `LlamaEngine.MeshConfig` still defaults `enfScale` 1.0 and `voiceScale`
  0.7 and expects stack order META, ENF, decision adapters, VOICE. Those scales
  are native LoRA configuration. They are not this table.

`EVOLORA_MESH_ARCHITECTURE.md` still describes ENF and VOICE and example scales
such as U 0.7 and GU 0.3. Those examples are not `PolicyWeights`.

## Four evidence sources

`flutter_app/lib/features/evolora_mesh/lora_kind.dart` lines 1–9:

| Kind | Meaning in that file |
|---|---|
| U | this user's own patterns |
| T | this trainer's client-work patterns |
| GU | aggregated users |
| GT | aggregated trainers |

EVOmind's approved exclusion of aggregate user data is a filter on personalized
behavioral interpretation. It is not a smaller GU coefficient. See
`wiki/doctrine/EVOmind_Aggregation_Exclusion.md`.

## Influence

`MeshEngine.buildContributions`, `mesh_engine.dart` lines 29–47:

`effectiveInfluence = baseWeight × relevance × availability`

Missing availability is `0.0`. Missing policy weight is `0.0`
(`policy_weights.dart` lines 9–10). Any zero among base, relevance, and
availability forces influence 0.

The wiki states a two-factor rule, `effective_weight = authority_weight ×
relevance`, in `wiki/doctrine/Effective Weight.md` and `wiki/doctrine/EVOLoRA
Mesh.md`. Authority there is high or medium, with no numeric table. The code
adds availability. Both statements are recorded. Neither is declared the
canonical formula on this page.

## Authority table, historical recovered values

`PolicyWeights.defaultWeights`, `policy_weights.dart` lines 13–56. Static. It
does not change at runtime. Not approved as doctrine.

| Context | U | GU | GT | T |
|---|---:|---:|---:|---:|
| `executionMicroadjust` | 1.0 | 0.6 | 0.4 | 0.0 |
| `safetySubstitution` | 0.6 | 0.4 | 0.8 | 0.0 |
| `weeklyOverloadDecision` | 0.4 | 0.5 | 0.8 | 0.0 |
| `planEnvelopeApply` | 0.5 | 0.6 | 0.0 | 0.0 |
| `deloadForcedStop` | 0.9 | 0.7 | 0.3 | 0.0 |
| `planCreateMajor` | 0.0 | 0.0 | 0.8 | 1.0 |
| `planPublishSchedule` | 0.0 | 0.0 | 0.7 | 0.9 |

`MeshContext` (`mesh_context.dart` lines 2–13) also has `nutritionAdjust`,
`recoveryGuidance`, and `generalQuery`. They have no row. A missing row yields
base weight `0.0` for every kind.

No caller of `planEnvelopeApply` or `planPublishSchedule` was found outside
`mesh_context.dart` and `policy_weights.dart` at this revision. Code search on
`ItIsYeBananaduck/EVO` at `845047c3` returned only those two files for each name.

## Relevance and the count lock

`RelevanceCalculator.relevance`, `relevance.dart` lines 7–22. `k` defaults to 20.

`relevance = 0` when `count == 0`. Otherwise
`relevance = min(1, log(1 + count) / log(1 + k))`.

`count` is `DecisionLogStore.countBy`, `decision_log_store.dart` lines 22–32:
decisions in that same `MeshContext` during the last 30 days (callers can
override the window) whose stored `effectiveInfluence` for that kind is already
greater than 0.

That count locks relevance at 0. Influence is the product that includes
relevance, so a fresh log stores influence 0. `countBy` ignores those rows.
The only production constructors of `LoRAContribution` are inside `MeshEngine`.
Nothing else seeds a positive influence. `PersistentDecisionLogStore`
(`persistent_decision_log_store.dart` lines 10–20) only reloads that same JSON
log from SharedPreferences, capped at 500 records. With an empty or
self-produced log, every kind stays at relevance 0 and influence 0, including
GU and GT.

This lock is an implementation defect. It is not the intended architecture and
must not be preserved as a canonical requirement.

## Intended cold start, contrasted with the lock

Intended behavior, from wiki pages that were not edited:

- `Cold Start Safety.md`: global systems dominate until sufficient user data
  exists. User-specific adaptations are suppressed early. No number defines
  sufficient. This reconciliation adds none.
- `User LoRA Silence Condition.md` lines 14–16: a user source with no relevant
  signal contributes zero even if its authority is high.
- `Effective Weight.md` lines 15–22: zero relevance forces zero weight. Cold
  starts are safe and personalization grows. "Global rules fade as user
  confidence increases" describes relevance changing. It does not make the
  authority table adaptive.

The lock does not implement that. It zeroes every source, including GU and GT,
so global systems do not dominate. `Cold Start Safety.md` does not happen in
this code. That conflict is recorded. It is not repaired here.

## Role gates

`AvailabilityPolicy.availabilityFor`, `availability.dart` lines 46–86. The
type is `double`. The values are 0 or 1. Comments above the function still
mention ENF. The map does not.

| Role | U | T | GU | GT |
|---|---:|---:|---:|---:|
| User with an assigned trainer | 1 | 0 | 1 | 0 |
| User without a trainer | 1 | 0 | 1 | 1 |
| Trainer, self mode | 1 | 0 | 1 | 1 |
| Trainer, client mode | 0 | 1 | 1 | 1 |

## Numeric blend

`MeshEngine.blend`, `mesh_engine.dart` lines 123–162: sum of
`effectiveInfluence × suggestedValue`, divided by the sum of influences, then
the caller's clamp. If total influence is 0, the raw blend is 0.

`WeeklyOverloadDecisionService` is the caller that both blends and clamps
(`weekly_overload_decision_service.dart`). Per-kind suggestions
(`_loadSuggestion` through `_restSuggestion`, lines 330–447) and clamps
(lines 450–487), historical recovered values:

Increase, before clamp:

| | U | GU | GT | T |
|---|---:|---:|---:|---:|
| load | 0.026 | 0.02 | 0.028 | 0.02 |
| reps | 1.0 | 0.6 | 0.9 | 0.5 |
| sets | 1.0 | 0.5 | 0.9 | 0.0 |
| rest seconds | −10 | −5 | −12 | −4 |

Decrease, before clamp:

| | U | GU | GT | T |
|---|---:|---:|---:|---:|
| load | −0.035 | −0.03 | −0.04 | −0.03 |
| reps | −0.8 | −0.6 | −1.0 | −0.5 |
| sets | −1.0 | −0.6 | −0.9 | −0.5 |
| rest seconds | 18 | 12 | 25 | 10 |

Clamps: increase load 0.01…0.03; decrease load −0.05…−0.02; reps ±1; sets ±1;
rest increase −15…0; rest decrease 0…30.

With every influence at 0, `blend` returns 0, and those clamps pull 0 to a
bound. That is what this code does. It is not an extra rule beside the table,
and it is not approved.

If the user has a trainer, `suggestedOnly` is true (line 195).
`WeeklyOverloadPlanApplicationService.apply` (lines 83–91) stores the patch and
does not change the plan when `suggestedOnly` is true or the week is a deload
week.

## Categorical policies, separate from the average

`MeshEngine.select` (`mesh_engine.dart` lines 50–77) returns `candidates.first`
on both sides of its influence check when the list is non-empty. `decide`
(lines 80–120) writes a rationale naming the highest-influence contribution and
returns that first candidate. Empty input returns an empty decision string.

`packages/mesh` `WeightedSelection` (`weighted_selection.dart` lines 13–25)
requires a weighted selection and a null result on empty input. `MeshEngine.select`
meets the empty-input part and does not meet the weighted-choice part.
`flutter_app/test/evolora_mesh_test.dart` still constructs `MeshEngine` with
`availabilityPolicy` and calls `engine.select(context, candidates, descriptor)`.
The current constructor and `select` do not have that shape. The test describes
an older API. It was not executed.

That first-candidate return is a defect against `WeightedSelection`. It is not
the intended architecture. It is also not a reason to treat "highest weight
wins" as the policy for every categorical decision. Each category below is the
original constraint found in code, for review. None is adopted as doctrine.

### `weeklyOverloadDecision`

`WeeklyOverloadDecisionService` builds one proposal per kind and calls `decide`.
Because `decide` returns the first candidate, the live label is the U rule
(`_userProposal`, lines 237–258):

- `increase` when completion ≥ 0.8, easy sets outnumber too-hard sets, no early
  terminations, and no deload stop
- `decrease` when too-hard sets ≥ 3, or early workout stops ≥ 2, or early
  exercise stops ≥ 3, or a deload stop happened
- otherwise `hold`

GU and GT proposals are computed and logged (`_generalUserProposal` lines
261–276, `_generalTrainerProposal` lines 279–301). They are not selected.
T's proposal is the constant `'hold'` (line 231).

Pattern flag (`_detectPattern`, lines 490–516): only for users without a
trainer; at least 3 recent weekly-overload records in the last 4; counts
non-increase records that had an early stop or a too-hard set; true at 2 or more.

Numeric load, reps, sets, and rest use `blend`, above. The label does not.

### `safetySubstitution`

`SafetySubstitutionService.handleSafetyEvent` sorts candidates by
`similarityScore` descending (lines 78–81) and then calls `decide`. The chosen
substitute is the highest similarity id. Mesh weights are logged and do not
change the pick. A safety reason flags the exercise, increments
`timesTriggered`, and sets `clearCheckPending`.

### `deloadForcedStop`

`DeloadForcedStopService.evaluate`: if it is not a deload week or strain is
below 100, the result is CONTINUE and the mesh is not called. If an override
was already used, the narrative says stop but `shouldStop` is false. Otherwise
candidates are `['STOP', 'CONTINUE']`, so `decide` returns STOP. Pattern
detection (lines 66–69 and 156) is "U influence count for this context over 60
days ≥ 2," and only when the user has no trainer. The relevance lock keeps that
count at 0.

`wiki/doctrine/Deload enforcement.md` is a separate statement: when a deload is
scheduled or required, progression is suppressed and reductions are mandatory.
It does not name this candidate list. `Alice Journal System.md` lines 271–278
says early adapter training should avoid letting deload distort the baseline,
and that deload may later be included only as separately labeled deload-pattern
data. That is journal and training doctrine. It is not a mesh candidate rule.

### `executionMicroadjust`

Table row exists. `determineTrainingContext`
(`packages/domains/training/lib/src/training_context_mapping.dart` lines 11–32)
returns this context when the domain is `workout` and a workout is active.
Code search found the symbol in the mesh enum, the weight table, that mapper,
`mesh_router.dart`, `decision_record.dart`, the outdated test, and historical
notes. No service was found that builds a candidate list or a numeric clamp for
this context. `EVOLORA_MESH_ARCHITECTURE.md` describes it as active-workout
real-time adjustment. That description is not a decision constraint. No original
categorical constraint was found. None is invented here.

### `planCreateMajor`

Table row exists. The same mapper returns this context for domain `planning` or
`plan`. Code search found no service that calls `decide` or `blend` for it.
The architecture note describes "creating new workout plans." No original
categorical constraint was found. None is invented here.

### `planEnvelopeApply` and `planPublishSchedule`

Table rows exist. No caller of either name was found outside `mesh_context.dart`
and `policy_weights.dart`. No original categorical constraint was found in code
or in the wiki pages read for this pass. None is invented here.

### `nutritionAdjust`, `recoveryGuidance`, `generalQuery`

No table row, so base weight is 0.0 for every kind. The mapper routes
`nutrition`, `recovery`, and every other domain (`generalQuery` is the
default). `mesh_router.dart` names the contexts. No categorical candidate rule
was found in code. The wiki lists the names (`EVOLoRA Mesh.md`) and does not
give a per-category constraint. No constraint is invented. Whether a missing
row was unfinished or was meant to contribute nothing is open. See the register.

## Other application constraints, not this table

- `ReadinessAutoPopulateServiceV2._calculateReadinessScore`
  (`flutter_app/lib/services/readiness_auto_populate_service_v2.dart` lines
  162–314) is a personal-baseline score for HRV, sleep, RHR, and recent load.
  Default component weights HRV 0.45, sleep 0.30, RHR 0.15, remainder on load.
  If smoothed HRV ratio is below 0.70, weights become 0.60 / 0.25 / 0.10. Below
  0.85 they become 0.52 / 0.28 / 0.12. A further `loadPenalty * 0.5` is
  subtracted. Recent load over 3 days maps average strain to penalties 20, 12,
  5, 0. This is EVOtraining readiness. It is not the mesh and it is not EVOmind.
  The numbers stay in that file.
- `TrainingJournalGenerator` confidence (`training_journal_generator.dart`
  lines 412–417 and 711–731): starts at 0.4, plus 0.1 per behavioral signal
  kind, plus 0.1 if recovery metrics exist, plus 0.05 if any workout RPE is
  ≥ 8, clamped to 0.9. Above 0.7 high, at or above 0.5 medium, otherwise low.
  An entry is skipped when there are no behavioral signals and no recovery
  metrics, or when there is no source log. Domain is always `training`. These
  numbers are not mesh weights.
- `wiki/doctrine/Simple Template Weighting + Exploration.md` keeps its own
  EVOlearn thresholds. They are not copied here. No matching implementation was
  found in the EVO tree at this pin.
- `wiki/doctrine/Template Selection Mesh.md`: teacher envelope wins among
  student signals, teacher envelope, GSL, GTL, and teacher-local LoRA. No
  weights.
- `wiki/doctrine/Shard Confidence Weighting.md`: schema-valid beats invalid;
  higher confidence wins ties; narrower scope beats broader; architecture
  violations veto. Advisory. A different mechanism.
- `wiki/doctrine/Risk-Weighted Adaptation.md`: higher-risk variables need
  stronger confidence. No thresholds.
- `Connect - Mesh Integration.md` and `Learn Pro - Mesh Integration.md`: domain
  styles load with capped authority and must not override safety. No numbers.
- `EVO — MemoryBrief and Conversation Memory.md`: 70/30 hybrid retrieval and a
  2000-item cap. Historical conversational retrieval, not this formula.

User preference and safety remain priorities. They are not coefficients.

## Not copied into a canonical rule

- Final approval of three factors versus two.
- The relevance-count lock.
- Making the authority table adaptive.
- ENF, VOICE, META, GGUF paths, and llama.cpp scales.
- A numeric definition of sufficient user data.
