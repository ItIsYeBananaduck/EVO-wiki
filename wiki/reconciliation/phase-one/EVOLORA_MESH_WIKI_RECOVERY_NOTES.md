---
title: "EVOLoRA Mesh wiki-side recovery notes"
type: page
tags: ['evo', 'reconciliation', 'mesh']
updated: 2026-12-01
---

# EVOLoRA Mesh — wiki-side recovery

What the canonical wiki already says about weighting and application-specific
constraints. Code-level recovery of the Mesh algorithms is a separate pass.
This note does not reconstruct source code, and it does not add a numeric rule
the wiki does not already contain.

Wiki revision: `ItIsYeBananaduck/EVO-wiki` `78149956df2989729ab373423c058274d93e2215`
plus the Phase One pages on this branch. Legacy implementation evidence, not
read as code: `ItIsYeBananaduck/EVO` `845047c3e8eb1dfa99729c08ae4335007b651244`.
Prior-round statement of the on-device / delta boundary and the Fly.io question:
`EVO-foundation/EVO_DOCTRINE_RECONCILIATION_REPORT.md` §5 at
`90fe93ea90ae83247e5f3449807e14581a6cd355`.

## Code at legacy EVO `845047c3`, not adopted as doctrine

Read at `flutter_app/lib/features/evolora_mesh/`. This is what the code does.
U5 in `UNRESOLVED_DECISION_REGISTER.md` is the open choice. The numbers below
are citations of that code. They are not a new weighting rule.

| What the code does | Where |
|---|---|
| `effectiveInfluence = baseWeight × relevance × availability` | `mesh_engine.dart` lines 29–47, inside `buildContributions` |
| `PolicyWeights.defaultWeights` is a static table of numeric base weights for U, T, GU, GT by `MeshContext` | `policy_weights.dart` lines 13–56. Values are not restated here. |
| Relevance is `0` when the count is `0`; otherwise `min(1, log(1+count)/log(1+k))` with `k` defaulting to `20` | `relevance.dart` |
| Count is a 30-day lookback of decision records where that kind's `effectiveInfluence` is already `> 0` | `decision_log_store.dart` `countBy` |
| That count cannot leave zero if it starts at zero, because influence is the product that includes relevance. The audit conclusion, which the formula supports: relevance stays 0, so adapters do not gain influence. `Cold Start Safety.md` (global dominates until user data exists) is not what this code does. | same two files |
| Availability is `0` or `1` from account role (user, user with trainer, trainer self, trainer client). Comments still mention ENF. The enum does not. | `availability.dart` lines 46–86; `lora_kind.dart` |
| Four kinds: U, T, GU, GT. Comment: ENF and VOICE were removed because Qwen2.5 responds without them. No `META` symbol in this enum. | `lora_kind.dart` |
| `blend` is a weighted average: sum of `effectiveInfluence × suggestion`, divided by total influence, then clamped | `mesh_engine.dart` `blend` |
| `select` returns `candidates.first` when influence is `> 0` and when it is not. `decide` records a rationale naming the highest-influence contribution and returns that first candidate. | `mesh_engine.dart` `select`, `decide` |
| Decision records are appended for both paths | `decision_record.dart`, `decision_log_store.dart` |

## Audit classification of what can leave LoRA behind

This is the audit's portability split. It is not an owner decision, and it does
not choose the three-factor product over the wiki's two-factor rule.

Can be stated without a LoRA adapter or a model-weight edit: the four evidence
classes (U, T, GU, GT), a static authority table, the product of the three
factors, the 0/1 role gates, the numeric blend, and the decision records.

Cannot be carried as the model-independent mechanism: llama.cpp scale
application, GGUF paths, and ENF/VOICE/META. `lora_kind.dart` already omits ENF
and VOICE from the enum. `EVOLORA_MESH_ARCHITECTURE.md` still describes them
and shows example scales. `EVOLoRA Mesh.md` says those adapters were removed
and names a GGUF base model. META was not found as a symbol in `lora_kind.dart`.

## Preserved wiki rule, still in conflict with the code

| Rule | Where | Disposition |
|---|---|---|
| `effective_weight = authority_weight × relevance` | `wiki/doctrine/Effective Weight.md`; repeated in `wiki/doctrine/EVOLoRA Mesh.md` | Wiki statement. Relevance 0 forces effective weight 0. No numbers. Conflicts with the three-factor code. Not selected. See U5. |
| Authority is not influence | `wiki/doctrine/Authority vs Influence.md` | A high-authority component with zero relevance has zero influence. |
| Adapters interpret; they do not store memory | `wiki/doctrine/EVOLoRA Mesh.md` ("The EVO Wiki remembers; the Mesh interprets") | The split survives without LoRA. Structured memory stays in the Journal, knowledge bases, and wiki. A model weight is not the memory. |
| User-specific influence stays silent without relevant evidence | `wiki/doctrine/User LoRA Silence Condition.md` | Qualitative. "Even if authority weight is high." No cutoff number. |
| Cold start withholds user-specific adaptation | `wiki/doctrine/Cold Start Safety.md` | Wiki: "Global systems dominate until sufficient user data exists." The mesh code does not do that. See U5. Phase One adds no definition of sufficient. |
| "Global rules fade as user confidence increases" | `wiki/doctrine/Effective Weight.md`, Implications | Describes relevance changing. Not a second, adaptive formula. `wiki/doctrine/Application_Intelligence_Profiles.md` refuses to make the formula adaptive. |
| On-device personal adapter; only deltas leave | `wiki/doctrine/EVOLORA_MESH_ARCHITECTURE.md` (U "never leaves the device" as restated in `wiki/doctrine/EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md` §4); prior report §5 | Privacy boundary retained. Raw personal data is not the aggregate. |
| Policy enforcement is not an adapter | `wiki/doctrine/EVOLoRA Mesh.md` | Enforcement and style adapters "were removed" on the move to Qwen2.5. Policy is `GatingEngine` and answer repair in code, with a pointer to `wiki/doctrine/EVE Policy Enforcement Model.md`. For model-independent governance, enforcement stays in the harness, not in a weight file. |
| Voice / style is not decision authority | `wiki/doctrine/EVOLORA_MESH_ARCHITECTURE.md` VOICE adapter note | Style does not decide actions. Aligns with Personality conferring no execution authority. |
| User preference and safety are priorities in every app | `wiki/doctrine/Application_Intelligence_Profiles.md` | Phase One. Not converted into coefficients. |
| EVOmind excludes aggregate user data | `wiki/doctrine/EVOmind_Aggregation_Exclusion.md` | Phase One owner direction. Not found in prior doctrine or in the code the audit read. `availability.dart` still enables GU. Filter, not a reduced scale. |
| Baseline-relative meaning in EVOmind | `wiki/doctrine/EVOmind — Signal Model.md` | "Signals do not define meaning." Baseline, context, user feedback. No population cutoff is stated. |
| Clinical boundary | `wiki/doctrine/Alice-Limits.md`; `wiki/doctrine/EVOmind_Therapy_Mode_and_Research_Hypothesis.md` | No diagnosis, no clinical advice, no acting as a therapist. Therapy Mode is the owner's description on that page. The audit found no runtime. The baseline hypothesis is not a validated mapping. |

The wiki formula does not mention LoRA. The engine that applied a different
formula is the code above. A later provider, including Apple Foundation Models,
could apply whichever rule U5 selects without modifying model weights. This
note does not specify that port, and it does not select the rule.

## Historical implementation, not a numeric doctrine

`wiki/doctrine/EVOLORA_MESH_ARCHITECTURE.md` and `wiki/doctrine/EVOLoRA Mesh.md`
describe the same system and disagree on the adapter set.

- Architecture page: six adapters, U, T, GU, GT, ENF, VOICE. ENF always first.
  Example stack scales include `ENF 1.0`, `U 0.7`, `GU 0.3`, `VOICE 0.7`.
  Those numbers appear inside one example. They are not stated as the
  authority table.
- Mesh page: four adapters, GU, GT, U, T. Authority "High" or "Medium" only.
  States that enforcement and style adapters were removed. Scale range on the
  stack is `0.0–2.0`, which is a runtime clamp, not an authority weight.
- GU training: "Weekly federated aggregation (Fly.io)" on the Mesh page;
  "weekly aggregation of user deltas on Fly.io backend" on the architecture
  page. Left open. See U3 in `UNRESOLVED_DECISION_REGISTER.md`.
- Base model named `alice-human-fusion.Q4_K_M.gguf`, Qwen-era note on the Mesh
  page. Model-specific. The harness doctrine already says a model is not the
  identity. Do not drop the weighting rule because the checkpoint was named.

`wiki/doctrine/EVO — MemoryBrief and Conversation Memory.md` is a different
mechanism: hybrid retrieval at "vector score weight: 70%" and "normalized
keyword score weight: 30%", plus tier caps (3/2/2, 4/3/3, 6/4/4) and
`maxMemories = 2000`. The page says it describes behavior verified against
code. Those numbers are not the Mesh formula and are not adopted as
evidence governance.

## Other weighting pages, recovered and not generalized

| Page | What it governs | Numeric content already in the page | What Phase One does with it |
|---|---|---|---|
| `wiki/doctrine/Simple Template Weighting + Exploration.md` | EVOlearn template tiers (Preferred, Candidate, Avoid) per subject and unit | 3 wins and ≤1 loss to promote; 2 losses to demote; 3 losses to Avoid; 70/30 early-year exploration; 90/10 normal; warm start after 2 wins | Stays an EVOlearn profile constraint. Not copied into the Mesh formula. Not applied to EVOmind. |
| `wiki/doctrine/Shard Confidence Weighting.md` | Swarm shard merge | Confidence score 0–1, then an ordered precedence: schema-valid, higher confidence, narrower scope, architecture veto | A merge rule for parallel shards. Confidence is "advisory, not authoritative." Not personalization weighting. |
| `wiki/doctrine/Risk-Weighted Adaptation.md` | Present in the doctrine tree; not used as a Mesh input | Not adopted | Left in place. Not promoted into the evidence rule, because this pass did not find it to be the Mesh algorithm. |
| `wiki/doctrine/EVOmind — Adapter Behavior.md` | How mind adapters consume interpretation | "User correction … influence future interpretation weighting" with no coefficient. Pattern rule "confirmed or unchallenged" | The qualitative correction effect stays. "Unchallenged" as confirmation is superseded by `wiki/doctrine/EVO_Journal_Doctrine.md`. |
| `wiki/doctrine/EVOmind — Signal Model.md` | Individual baseline | "Weighted outputs," "confidence-weighted" baseline, no coefficients and no population threshold | Retained as baseline-relative doctrine. |
| `wiki/doctrine/Alice Journal System.md` | Journal to adapter pipeline, including "Deload data should not override working-pattern weights" and a mesocycle as the usual first training baseline | No Mesh coefficient. "Usually" a completed mesocycle is a domain note, not a universal threshold | Historical path from meaning to adapter training. Not required to stay LoRA. The "do not treat deload as the working pattern" constraint is a training-domain constraint worth keeping when that domain's profile is written. |
| `wiki/doctrine/Reporting - Statistical Neutrality.md` | EVE / institutional reporting | Escalation does not change metric weighting. Reporting uses aggregated performance distributions | Institutional reporting. Not an input to one person's EVO, and not an EVOmind evidence source. |

## Application-specific constraints worth keeping when profiles are written

These are domain constraints, not new weights.

- **EVOtraining.** `wiki/doctrine/Alice Journal System.md` "EVOtraining Adapter Notes" and "Deload Handling": repeated exposure beats one sample of a split; deload is not the working pattern. `wiki/doctrine/EVOLoRA Mesh.md` `MeshContext` names (`executionMicroadjust`, `weeklyOverloadDecision`, `planCreateMajor`, `nutritionAdjust`, `recoveryGuidance`, `generalQuery`) are historical request classes for that domain.
- **EVOmind.** Baseline-relative signals, individual history and feedback, aggregate user data excluded, clinical limits, silence is not confirmation. Therapy Mode architecture as recorded, still unimplemented.
- **EVOlearn.** Template selection rules above. Student Alice versus institutional EVE stays `wiki/doctrine/ADR-002 - Authority Separation Doctrine (Alice vs EVE).md`. Identity rotation and "no central mapping key" stay. They are not a weighting knob.
- **EVOconnect.** `wiki/doctrine/Living Notes — Connect Knowledge System.md`: Living Notes are user-approved and are not the Journal. That approval gate is a Connect constraint, not a Mesh scale.

## Not copied into doctrine

- The numeric cells of `PolicyWeights.defaultWeights`. They exist in code. Restating them here would invent a second table.
- A decision that the three-factor product replaces the wiki's two-factor rule, or the reverse.
- An adaptive update to either formula.
- A readiness number for visual evolution, for cold start, or for "sufficient user data."
- The example scales 0.7 and 0.3 in `EVOLORA_MESH_ARCHITECTURE.md` as a canonical table.
- A repair of the relevance counter. That is U5.
