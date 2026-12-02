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
not an approved formula and they are not approved constants. Decision 24
corrects what U, GU, GT, and T mean. This note's tables were recovered under
the older reading, including T as a column in the client mesh and increase
sets U 1.0, GU 0.5, GT 0.9, T 0.0. Those figures stay research and historical
evidence. They are not approved under the corrected meanings. Authority values
per category and the formula remain open. The three-factor product remains a
lean, not approval. The authority table is not made adaptive. Gating GT behind
Plus is a proposed commercial policy, not a decision recorded in these tables.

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
  `0.0…2.0`, skip weights `<= 0`, skip missing GGUF files). No production
  construction of `MeshRouter` was found. Adapter-scale routing must not
  become a LoRA or GGUF dependency.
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

`MeshContext` (`mesh_context.dart` lines 1–15) has exactly ten values. The
seven rows above, plus `nutritionAdjust`, `recoveryGuidance`, and
`generalQuery`. Those three have no row.

`PolicyWeights.baseWeight` (`policy_weights.dart` lines 9–10) returns `0.0`
when the context or the kind is absent. The code and the comments do not say
whether a missing row is unfinished or an explicit zero-influence policy.
That question is unresolved. A missing row is not classified as a policy here.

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

The wiki pages are the canonical wording. The same sentences also exist in the
legacy repo under `smartdocs/raw/deprecated/doctrine-mirrors/`. Those copies are
evidence only.

- `Cold Start Safety.md`: "New users must experience predictable, safe behavior
  before personalization occurs. Global systems dominate until sufficient user
  data exists. User-specific adaptations are suppressed during early phases."
  No number defines sufficient. This reconciliation adds none.
- `User LoRA Silence Condition.md`: "User-specific intelligence must not act
  without sufficient experience. If the User LoRA has no relevant signal, it
  contributes zero influence. This applies even if authority weight is high.
  Global Trainer dominates early."
- `Effective Weight.md`: `effective_weight = authority_weight × relevance`.
  If relevance is 0, effective weight is 0. Cold starts are safe by default.
  Personalization grows. "Global rules fade as user confidence increases"
  describes relevance changing. It does not make the authority table adaptive.
  The code adds availability as a third factor. The owner is leaning toward
  that three-factor product. That lean is not final approval.

The lock does not implement that. It zeroes every source, including GU and GT,
so global systems do not dominate. The empty-history test
(`evolora_mesh_test.dart` lines 20–34, context `executionMicroadjust`) expects
every `effectiveInfluence` to be 0. That expectation is the lock, not the
intended cold start. `Cold Start Safety.md` does not happen in this code.
That conflict is recorded. It is not repaired here.

`EVOtraining — StrainSync System.md` has a separate playlist cold start. It is
not a mesh rule.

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

Production code calls `blend` only from
`WeeklyOverloadDecisionService._blendParameter`
(`weekly_overload_decision_service.dart` lines 315–327). The mesh test also
calls it (lines 105–113) with a fixture clamp of 0.0 to 0.4. That clamp is
test-only.

Per-kind suggestions and clamps (lines 330–487), historical recovered values.
Hold suggestions are 0.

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

Clamps: increase load 0.01 to 0.03; decrease load −0.05 to −0.02; otherwise
load 0. Reps and sets are 0 to 1 on increase and −1 to 0 on decrease. Rest is
−15 to 0 on increase and 0 to 30 on decrease.

A raw blend of 0 sits outside the increase-load range and outside the
decrease-load range. These numbers are what the service stores. They are not
an approved rule.

If the user has a trainer, `suggestedOnly` is true (line 195).
`WeeklyOverloadPlanApplicationService.apply` (lines 83–91) stores the patch and
does not change the plan when `suggestedOnly` is true or the week is a deload
week.

## How decide and blend are actually called

`MeshEngine.blend` is called only by `WeeklyOverloadDecisionService._blendParameter`
and by the mesh test. `MeshEngine.decide` is called only by
`SafetySubstitutionService` (line 89), `WeeklyOverloadDecisionService` (line 131),
and `DeloadForcedStopService` (line 148). `MeshEngine.select` is called only
from `decide` (`mesh_engine.dart` lines 87–88).

`select` (`mesh_engine.dart` lines 60–72) assigns `candidates.first` on both
sides of the influence check. The comment says contributions currently apply
equally to every candidate, and that a later version would be
candidate-specific. `decide` (lines 103–112) writes the kind with the highest
`effectiveInfluence` into the rationale only. Ties take the lower
`LoRAKind.index`. The returned selection is `result.selection`, not that kind.

`packages/mesh/lib/src/weighted_selection.dart` lines 13–24 says an
implementation performs weighted selection and returns null when either list
is empty. It does not say how a candidate is scored. The older test named
`selection picks highest influence LoRA` (`evolora_mesh_test.dart` lines 37–71)
asserts that the contribution whose influence is above 0 is U, and that the
selected string is the only candidate `'optionA'`. It does not assert a choice
between two candidate strings. The test's `select(context, candidates, descriptor)`
is not the current constructor.

`candidates.first` is not a canonical rule. The relevance lock is not a
canonical rule. Highest-weighted candidate is not assumed to be the rule for
every category. The categories below are historical recovered behavior, not
approved doctrine.

## Each MeshContext

There are ten. None of the numbers below is an approved constant.

### `executionMicroadjust`

Adapter-scale only. No `decide`, no `blend`, no per-kind proposal, no clamp.

Router: domain `workout` and `isActiveWorkout`
(`training_context_mapping.dart` lines 18–20; `mesh_router.dart` lines 36–37).
`EVOLoRA_Mesh_Implementation_Plan.md` calls it "Live workout adjustments."
That name is not a decision constraint.

Row (`policy_weights.dart` lines 14–18): U 1.0, GU 0.6, GT 0.4, T 0.0. The
zero is written in the table. No comment says what that zero means beyond the
number.

The empty-history test uses this context and expects every influence to be 0
(`evolora_mesh_test.dart` lines 20–34). That is the lock, described above.

### `safetySubstitution`

Categorical, through `decide`. No `blend`, no per-kind proposal, no clamp.

`SafetySubstitutionService.handleSafetyEvent`
(`safety_substitution_service.dart` lines 48–93). The gate is
`SafetyReason.impliesSafety` (`safety_substitution_models.dart` lines 16–29):
pain, sharp pain, joint discomfort, cramp, and dizziness or nausea substitute
and flag. Equipment, time, and other do not. Candidates are exercise ids
sorted by `similarityScore` descending (lines 78–93). The live pick is the
highest similarity, not a mesh weight. `hasTrainer` only turns GT off
(lines 84–88; `availability.dart` lines 73–76).

The test named `mesh selection picks candidate favored by GT influence`
(`safety_substitution_service_test.dart` lines 98–138) expects `'second'`.
In that fixture `'second'` is the higher similarity (0.6 versus 0.5). The
seeded record gives GT influence 1.0 and does not attach either id to a kind.
The test name and the assertion are not the same rule.

Row (lines 20–24): U 0.6, GU 0.4, GT 0.8, T 0.0.

### `weeklyOverloadDecision`

Both mechanisms. `decide` returns the label (lines 122–136). The service
stores `selection.key` (lines 130–136). It does not index the label by the
rationale's winning kind. No comment in the service says the label is the
highest-influence kind's proposal. Because `select` returns `candidates.first`,
the live label is the U proposal.

`blend` returns load, reps, sets, and rest (lines 138–172 and 315–327). The
suggestions and clamps are in the section above. Hold suggestions are 0.

Per-kind label rules (lines 228–301):

- U, `_userProposal` lines 237–258: `increase` when completion is at least 0.8,
  easy sets outnumber too-hard sets, there are no early stops, and there was
  no deload stop. `decrease` when too-hard sets are at least 3, early workout
  stops are at least 2, early exercise stops are at least 3, or a deload stop
  happened. Otherwise `hold`.
- T is the constant `'hold'` (line 231). There is no T proposal function.
- GU, `_generalUserProposal` lines 261–276: `hold` after a deload stop.
  `increase` when completion is at least 0.85, easy sets are at least too-hard
  sets, early workout stops are at most 1, and early exercise stops are at
  most 2. Otherwise `hold`.
- GT, `_generalTrainerProposal` lines 279–301: `hold` after a deload stop.
  `increase` when completion is at least 0.9, too-hard sets are at most 1,
  each early-stop count is at most 1, and there was no deload stop.
  `decrease` when too-hard sets are at least 3 or either early-stop count is
  at least 2. Otherwise `hold`.

`suggestedOnly` is `input.hasTrainer` (line 195). Pattern detection is off
when a trainer is present. Otherwise it needs 3 weekly records in the last 4
and at least 2 non-increase records that had an early stop or a too-hard set
(lines 490–516). `WeeklyOverloadPlanApplicationService.apply` does not change
the plan when `suggestedOnly` is true or the week is a deload week
(`weekly_overload_plan_application_service.dart` lines 83–91).

This context is also the router mapping for domain `workout` when no workout
is active (`training_context_mapping.dart` lines 21–22).

Row (lines 26–30): U 0.4, GU 0.5, GT 0.8, T 0.0.

### `planEnvelopeApply`

Unused. The only references are the enum (`mesh_context.dart` line 5) and the
weight row (lines 32–36): U 0.5, GU 0.6, GT 0.0, T 0.0. No `decide`, `blend`,
router case, proposal, or clamp. No comment says why the row exists. No
original decision constraint was found. None is invented.

### `deloadForcedStop`

Categorical gates, then `decide`. No `blend`, no per-kind proposal, no clamp.

`DeloadForcedStopService.evaluate` (`deload_forced_stop_service.dart` lines
93–178):

- Not a deload week, or strain band `lt100`: log `CONTINUE` and do not call
  the engine (lines 105–122).
- Override already used: log `STOP`, return `shouldStop: false` and
  `allowOverride: false` (lines 125–145).
- Otherwise candidates are `['STOP', 'CONTINUE']` and `decide` is called
  (lines 147–152). `shouldStop` is `winner == 'STOP'` (line 169). Because
  `select` returns the first candidate, that path returns STOP.
- Availability passed in is always `AccountDescriptor.user()` with no trainer
  id (line 151), even when `hasTrainer` is true. `hasTrainer` only suppresses
  pattern detection (line 156).
- Pattern: U count for this context over 60 days is at least 2 (lines 66–69).

Nothing outside tests calls this service. The live workout screen has a
separate stop (`live_workout_screen.dart` lines 4650–4661): deload week, daily
strain score at least 100, and `_enforceStrainStop`, then `_finishWorkout`.
That path does not mention `MeshContext` or `MeshEngine`.

`wiki/doctrine/Deload enforcement.md` says that when a deload is scheduled or
required, progression is suppressed. It does not name this candidate list.
`Alice Journal System.md` says early adapter training should not let deload
distort the baseline. That is journal doctrine, not this service.

Row (lines 38–42): U 0.9, GU 0.7, GT 0.3, T 0.0.

### `planCreateMajor`

Adapter-scale only. No `decide`, no `blend`, no proposal, no clamp.

Router: domain `planning` or `plan` (`training_context_mapping.dart` lines
23–25; `mesh_router.dart` lines 40–41). The implementation plan calls it
"Plan creation." That name is not a decision constraint.

Row (lines 44–48): T 1.0, GT 0.8, U 0.0, GU 0.0.

### `planPublishSchedule`

Unused. Enum line 8 and weight row lines 50–54: T 0.9, GT 0.7, U 0.0, GU 0.0.
No caller, proposal, or clamp. No comment says why the row exists. No original
decision constraint was found. None is invented.

### `nutritionAdjust`

Router only. Domain `nutrition` (`training_context_mapping.dart` lines 26–27;
`mesh_router.dart` lines 42–43). Enum comment: "Nutrition adjustment context."
No weight row, so `baseWeight` is 0.0 by the `??` at `policy_weights.dart`
lines 9–10. No `decide`, `blend`, proposal, or clamp. The code and comments
do not say whether the missing row is unfinished or an explicit zero-influence
policy. This note does not classify it.

### `recoveryGuidance`

Same shape. Domain `recovery` (mapping lines 28–29; router lines 44–45).
Enum comment: "Recovery guidance context." No weight row. No `decide`,
`blend`, proposal, or clamp. The missing row is not classified as a policy.

### `generalQuery`

Router default for any other domain (mapping lines 30–31; router lines 46–47).
Enum comment: "General query context (default fallback)." That comment names
the fallback route. It does not say the missing weight row is a zero-influence
policy. No weight row. No `decide`, `blend`, proposal, or clamp. `baseWeight`
is 0.0 through the same `??`.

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
- The relevance-count lock, and `candidates.first` as a selection rule.
- Making the authority table adaptive.
- Treating a missing weight row as an explicit zero-influence policy.
- ENF, VOICE, META, GGUF paths, and llama.cpp scales.
- A numeric definition of sufficient user data.
