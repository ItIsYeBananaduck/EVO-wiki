---
title: "Phase One reconciliation matrix"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Reconciliation matrix

Phase One product doctrine, reconciled with the wiki as it stands and with a
read-only audit of the other repositories. Audit findings are evidence. They
are not owner decisions. Numeric values found in code are cited by path and
are not copied into doctrine as a new rule.

## Pinned revisions

| Repository | Role | Revision |
|---|---|---|
| `ItIsYeBananaduck/EVO-wiki` | Product doctrine. This PR. | `78149956df2989729ab373423c058274d93e2215` on `main`, then this branch |
| `ItIsYeBananaduck/EVO-foundation` | Technical contracts. Read only. | `90fe93ea90ae83247e5f3449807e14581a6cd355` |
| `ItIsYeBananaduck/EVO` `testing` | Legacy evidence. Read only. | `845047c3e8eb1dfa99729c08ae4335007b651244` |
| `ItIsYeBananaduck/Smart-Context-System` | Historical prototype. Read only. | `b9692ebe0c63865cd2a72e18528dcd7ef00acdf8` |
| `ItIsYeBananaduck/lsctech-wiki` | Doctrine mirror pin. Not modified. | `5b033f9877c336b5087eb176a7b420fbbbd6b69c`. Its `EVO` submodule is `b05aae9ed043c9f89150b76923b450dcf62c0361`, which is before the EXO, harness, EVE-map, and Therapy Mode commits already on this wiki's `main`. |

Prior round, different scope (trainer, pricing, EVE invariants, Therapy Mode
hypothesis): `EVO-foundation/EVO_DOCTRINE_RECONCILIATION_REPORT.md` at the
foundation pin. Cited where it still holds. Not this Phase One.

## What this branch adds

New doctrine, current product direction, historical pages left in place:

- `wiki/doctrine/EVO_Identity_Doctrine.md`
- `wiki/doctrine/EVO_Visual_Evolution_Doctrine.md`
- `wiki/doctrine/EVO_Selective_Participation_Doctrine.md`
- `wiki/doctrine/EVO_Journal_Doctrine.md`
- `wiki/doctrine/EVO_Knowledge_Reconciliation_Doctrine.md`
- `wiki/doctrine/EVO_Dynamic_Knowledge_Bases_Doctrine.md`
- `wiki/doctrine/Smart_Context_Storage_Boundaries.md`
- `wiki/doctrine/Curator_Cognitive_Role.md`
- `wiki/doctrine/Application_Intelligence_Profiles.md`
- `wiki/doctrine/EVOmind_Aggregation_Exclusion.md`

Records, not doctrine: this folder.

## 1. Identity

| | |
|---|---|
| Affected | `wiki/doctrine/Alice Identity Doctrine.md`, `Single Alice Illusion.md`, `EVO Wiki — One Alice, Many Rooms.md`, `MOC Intelligence Identity.md`, `EVO_Permanent_Context_and_Navigation_Doctrine.md`, `EVO_Intelligence_Harness_Doctrine.md`, `EXO_1_Canonical_Doctrine.md`, `Echo_1_Canonical_Philosophy.md`, `ADR-002 - Authority Separation Doctrine (Alice vs EVE).md` |
| Conflict | Alice Identity Doctrine says EVO's predecessor "reflects the user" ("you, but clearer"). Phase One says EVO is a distinct adaptive intelligence aligned with the individual. |
| Superseded | Those reflection sentences, for current product doctrine only. The historical file is not edited. |
| Retained | One intelligence across apps and devices. No authority over the person. Soul is LSC Tech-authored. Personality is user-defined, subordinate to Soul, and confers no execution authority. Four classes stay distinct. Historical "Alice" is not renamed in old pages. The founder may name his own EVO Alice. |
| Not decided | Whether EVE shares the personal harness. Wiki harness text names three classes. Foundation ADR 0019 is Proposed and says four. U1. |

## 2. Visual evolution

| | |
|---|---|
| Affected | `wiki/doctrine/Alice-Evolution-Spec.md`, `Echo_5_Visual_and_Execution_Supplement.md`, `EXO_1_Canonical_Doctrine.md` |
| Conflict | The evolution spec says cosmetic only, no structural mutation, triggered by an adaptive-phase milestone. Phase One allows compatible anatomical change along one lineage, in three modes, with no phase counter. |
| Superseded | Cosmetic-only, no structural mutation, and phase-milestone trigger, for current product doctrine. The historical file is not edited. |
| Retained | Not a performance reward or punishment. Optional. EXO stays a permanent orb and does not evolve. ECHO inherits a final form and does not evolve. Avatar reset does not reset identity, knowledge, personality, Journal, or Talents. No readiness number is set. Application count, subscription tier, elapsed time, and raw Journal count do not each decide readiness. |

## 3. Participation

| | |
|---|---|
| Affected | `wiki/doctrine/EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md`, `EVO — Subscription & Capability Philosophy.md` |
| Conflict | None that required a historical page to be rewritten. |
| Superseded | Nothing. |
| Retained | Local personal intelligence does not depend on LSC Tech cloud. Subscription does not monetize the existence of the intelligence. Future EVO-to-EVO presence, avatar visibility, and smart-glasses overlays are optional and are not dependencies of the initial applications. |

## 4. EVO Journal

| | |
|---|---|
| Affected | `wiki/doctrine/Alice Journal System.md`, `Journal Entry Schema.md`, `User Journal System.md`, `MOC Intelligence Identity.md`. Foundation ADR 0003. |
| Conflict | `EVOmind — Adapter Behavior.md` treats an unchallenged pattern as confirmed. `User Journal System.md` can be read as a second Alice-owned journal whose challenge path replaces the entry. |
| Superseded | Silence-as-confirmation. A peer User Journal beside the one EVO Journal. A replacement entry that drops the original interpretation. |
| Retained | One user-scoped Journal (ADR 0003). Alice Journal System's first-person reflective voice, meaning-driven creation, and correction-does-not-delete-history. EVOmind Journal stays the individual's journal and is ECHO's source. Living Notes stay Connect knowledge. Prose may be regenerated from structured knowledge (ADR 0012). |
| Evidence, not a decision | The only journal runtime found is `packages/domains/training/lib/src/training_journal_generator.dart`. Domain is always `training`. Alice voice. ADR 0003 and the EVOmind Journal have no runtime. That does not shrink the Journal to training. |

## 5. Knowledge reconciliation

| | |
|---|---|
| Affected | `wiki/doctrine/EVO_Permanent_Context_and_Navigation_Doctrine.md`, `Token-Light Knowledge Navigation.md`. Foundation ADR 0010 and ADR 0012. |
| Conflict | None that this round resolved by inventing a schema. |
| Superseded | Nothing in a historical file. |
| Retained | A correction and a genuine change are different events. Navigation finds dependencies without replaying conversation. Discovery is not execution authority. Structured knowledge is queryable without semantic search. Methods, Talents, permissions, and execution records are not silently rewritten. ADR 0010 and ADR 0012 record the direction and say the mechanisms are not implemented. |

## 6. Smart Context storage

| | |
|---|---|
| Affected | `wiki/doctrine/EVO Vault Architecture.md`, `EVO — MemoryBrief and Conversation Memory.md`, `EVO_Permanent_Context_and_Navigation_Doctrine.md` |
| Conflict | Three implementations use "vault" for three jobs. See `Smart_Context_Storage_Boundaries.md`. |
| Superseded | Nothing by rename. Packages stay named as they are. |
| Retained | Product direction: Vault is original turns, Archive is hot-loadable compressed topics, Smart Context is what is presented at inference. Journal and knowledge bases are not those components. |
| Evidence | Legacy `packages/core/lib/src/vault/evo_vault.dart` stores encrypted credentials, not turns. Foundation `RecordKind` is `TURN`, `STEP_OUTPUT`, and `DERIVED_ARTIFACT` (audit: unused), plus `ContextManifest` and `StepExecutionEvidence`. Smart-Context-System `db.js` calls raw segments the vault and reads checkpoints as the archive. |
| Not decided | Whether those stores later split. U4. |

## 7. Curator

| | |
|---|---|
| Affected | No prior wiki Curator page. Marketing test records are not doctrine. |
| Conflict | Owner conception is a local role. The only code found is an HTTP compressor. |
| Superseded | Nothing historical in the wiki. |
| Retained | Original job: compress topics and maintain the Archive, including concurrently with the primary EVO in the original conception. Internal role, not a fifth class. Implementation is unvalidated. Background work yields to foreground limits. |
| Evidence | `packages/smart-context-daemon/src/curator.js` (`fallbackCuration`, `maxChars = 800`) and `distiller.js`. Legacy EVO does not call it. |
| Not decided | U6. The 800-character fallback is not a product limit. |

## 8 and 9. Knowledge bases

| | |
|---|---|
| Affected | `wiki/doctrine/Living Notes — Connect Knowledge System.md`, `Token-Light Knowledge Navigation.md`, `EVOlearn - System Map.md`. ADR 0010, ADR 0012. |
| Conflict | Living Notes are never created silently. Dynamic bases may be established as life areas are discovered. Those are different objects. |
| Superseded | Nothing that would merge Living Notes into the general base, or the Smart Context Archive into knowledge-base archival. |
| Retained | Living Notes stay user-approved Connect knowledge. States: Active, Dormant, Archived, Retired. No numeric relevance score. Background inspection does not extend relevance. Permanent deletion needs authorization or an already authorized retention rule. Personal, professional, client-specific, and organizational knowledge stay separated. References preferred over copies. Navigation does not grant access or authority. Domain knowledge is distinct from the individual's relationship to that domain. |

## 10. Application profiles and mesh weighting

| | |
|---|---|
| Affected | `wiki/doctrine/EVOLoRA Mesh.md`, `Effective Weight.md`, `Authority vs Influence.md`, `EVOLORA_MESH_ARCHITECTURE.md`, `Cold Start Safety.md`, `User LoRA Silence Condition.md`, `Simple Template Weighting + Exploration.md`, `Shard Confidence Weighting.md`, `EVO — MemoryBrief and Conversation Memory.md` |
| Conflict | Wiki: two factors, qualitative authority. Code: three factors, a static numeric table, a relevance counter that stays at 0, `blend` as a weighted average, `select` returning `candidates.first`. Cold Start Safety is not what the code does. Architecture page still describes ENF/VOICE and example scales; the mesh page and `lora_kind.dart` say ENF/VOICE were removed. |
| Superseded | Nothing numeric, and not the two-factor rule. Choosing would be a guess. U5. |
| Retained | Profiles do not create a second EVO or personality. User preference and safety are priorities and are not coefficients. The formula is not made adaptive. EVOlearn template thresholds and Swarm shard precedence stay in their own pages and are not generalized. MemoryBrief's 70/30 retrieval weights stay a historical implementation. On-device personal data versus deltas, and the open Fly.io question, stay as in the prior report §5 and `EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md`. |
| Evidence | Paths in `EVOLORA_MESH_WIKI_RECOVERY_NOTES.md`. Audit split, not an owner decision: four evidence classes, static table, three-factor product, role gates, numeric blend, and decision records can be stated without LoRA. llama.cpp scale, GGUF paths, and ENF/VOICE/META cannot. `lora_kind.dart` has U, T, GU, GT only. META was not found there. |

## 11. EVOmind aggregation

| | |
|---|---|
| Affected | `wiki/doctrine/EVOmind — Signal Model.md`, `EVOmind — Adapter Behavior.md`, `EVOmind_Therapy_Mode_and_Research_Hypothesis.md`, `Alice-Limits.md`, `Reporting - Statistical Neutrality.md` |
| Conflict | Phase One excludes aggregate user data from EVOmind's personalized behavioral understanding. The audit did not find that exclusion in prior doctrine or code. `availability.dart` still turns GU on. |
| Superseded | Reading "unchallenged" as confirmed, for current product doctrine. Not a reduced weight for aggregate data. |
| Retained | Baseline-relative meaning (Signal Model). Alice-Limits clinical boundary. Therapy Mode as the owner's description on its page: local, session-scoped, one-way. The audit found no Therapy Mode runtime. The research hypothesis stays a hypothesis. EVE's cohort aggregates stay institution-side and are not an EVOmind feed. Prior-report EVE invariants (identity rotation, no central mapping key) stay. |
| Not decided | U2. No page distinguishes established psychological knowledge, or a named professional's guidance, from aggregate EVO user data. |

## Not changed, and why

- Historical files under `wiki/doctrine/` that also live in `wiki/source-materials/mirrors/doctrine/` were not edited. Supersession is recorded in the new pages. Editing them would fork the lsctech-wiki identity.
- `wiki/doctrine/index.md` was not given new rows. It matches the lsctech-wiki submodule pin. Rows for the new pages need a coordinated lsctech-wiki update. They are not appended here.
- Nothing was copied into `wiki/source-materials/mirrors/doctrine/`. The new pages have no lsctech-wiki source. Copying them into the mirror would invent one.
- `EVO-foundation`, legacy `EVO`, and `Smart-Context-System` were not modified. The foundation impact assessment and the code-level mesh port are separate passes.
- Implementation specs, audit reports, and `SUPERTONIC_2_*` files were not promoted into doctrine.

## Index rows to append later, not in this PR

When lsctech-wiki and this wiki are updated together, append these rows to
`wiki/doctrine/index.md`. Do not rewrite existing rows.

| file | topic | source_path | last_checked | status |
|---|---|---|---|---|
| [[EVO_Identity_Doctrine.md]] | identity | — | 2026-12-01 | active |
| [[EVO_Visual_Evolution_Doctrine.md]] | visual | — | 2026-12-01 | active |
| [[EVO_Selective_Participation_Doctrine.md]] | participation | — | 2026-12-01 | active |
| [[EVO_Journal_Doctrine.md]] | journal | — | 2026-12-01 | active |
| [[EVO_Knowledge_Reconciliation_Doctrine.md]] | knowledge | — | 2026-12-01 | active |
| [[EVO_Dynamic_Knowledge_Bases_Doctrine.md]] | knowledge | — | 2026-12-01 | active |
| [[Smart_Context_Storage_Boundaries.md]] | smart-context | — | 2026-12-01 | active |
| [[Curator_Cognitive_Role.md]] | curator | — | 2026-12-01 | active |
| [[Application_Intelligence_Profiles.md]] | intelligence | — | 2026-12-01 | active |
| [[EVOmind_Aggregation_Exclusion.md]] | evomind | — | 2026-12-01 | active |
