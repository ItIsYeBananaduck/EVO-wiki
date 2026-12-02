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
| Conflict | Alice Identity Doctrine says the predecessor "reflects the user" ("you, but clearer"). The harness page named three classes. ADR 0019 is still Proposed in foundation. Clarification 8: that Proposed status is a documentation-status item for the foundation repo, not an open product conflict. The shared four-class harness is approved doctrine. |
| Superseded | Those reflection sentences, for current product doctrine only. The historical file is not edited. The three-class limit on the harness is superseded by the shared four-class harness. |
| Retained | One intelligence across apps and devices. No authority over the person. Soul is LSC Tech-authored. Personality is user-defined, subordinate to Soul, and confers no execution authority. Four classes stay distinct. Historical "Alice" is not renamed in old pages. The founder may name his own EVO Alice. ECHO's limits and EVE's anonymity, rotation, isolation, and ADR-002 separation stay. No EVE visual form is invented. |
| Decided | EVO, EXO, ECHO, and EVE share one underlying harness. Each keeps its own ownership, capability, authorization, knowledge, and deployment boundaries. Sharing the harness is not identical capability and not unrestricted access. |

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
| Retained | Local personal intelligence does not depend on LSC Tech cloud. Subscription does not monetize the existence of the intelligence. Future EVO-to-EVO presence, avatar visibility, and smart-glasses overlays are optional and are not dependencies of the initial applications. Governed EVO-to-EVO communication is approved as principles only: necessity-driven, resource-aware, narrowly scoped, revocable, asynchronous when needed, and protective of personal knowledge. An Anchor Node is not required for an ordinary user. When configured, persistent availability is an operational objective, not an unconditional guarantee. Clarification 1. Apple Private Cloud Compute is not an approved dependency and not an approved sovereignty exception. |
| Not decided | Transport protocols, background execution mechanisms, permission schemas, and direct professional Knowledge Base access. P6. |

## 4. EVO Journal

| | |
|---|---|
| Affected | `wiki/doctrine/Alice Journal System.md`, `Journal Entry Schema.md`, `User Journal System.md`, `MOC Intelligence Identity.md`. Foundation ADR 0003. |
| Conflict | `EVOmind — Adapter Behavior.md` treats an unchallenged pattern as confirmed. The historical User Journal and Work Journal were separate components. The MOC previously cited the User Journal page as the EVOmind Journal. |
| Superseded | Silence-as-confirmation, for current product doctrine. `User Journal System.md` and `Work Journal System.md` as separate architectural components. Their page text is not rewritten and they are not deleted. |
| Retained | One user-scoped Journal (ADR 0003). Alice Journal System's first-person reflective voice, meaning-driven creation, and correction-does-not-delete-history. Understanding the individual, and EVO's learning about its own behavior, reasoning, effectiveness, and professional capabilities, live in the shared EVO Journal. Professional learning is not exclusively owned by historical Connect. EVO authors the Journal. The individual may challenge, correct, contextualize, or request deletion without rewriting EVO's historical interpretation. The EVOmind Journal stays the individual's journal and is ECHO's source. Living Notes stay Connect knowledge. Prose may be regenerated from structured knowledge (ADR 0012). Unique functions and destinations are `HISTORICAL_JOURNAL_RECOVERY.md`. |
| Evidence, not a decision | The only journal runtime found is `packages/domains/training/lib/src/training_journal_generator.dart`. Domain is always `training`. Alice voice. ADR 0003 and the EVOmind Journal have no runtime. That does not shrink the Journal to training. |
| Not decided | Nothing about whether the two historical journals are still current architecture. That is closed. |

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
| Conflict | Three implementations use "vault" for different jobs. The historical page uses Vault for secrets. |
| Superseded | Nothing by rename. Packages stay named as they are. `EVO Vault Architecture.md` is not renamed. |
| Retained | Decision 26B canonical names: Vault is credentials (supersedes Credential Store), Context Vault is original turns (supersedes the bare name Vault for turns), Context Archive is compressed conversational context (supersedes the bare name Archive), Knowledge Bases stay structured knowledge, Knowledge Archive is archived structured knowledge, Execution Storage is outputs, manifests, and evidence. Decision 26A: essential inference stays on device and the Context Archive database stays local. Decision 26C: preservation is the default. Journal and knowledge bases are not Smart Context stores. Packages are not renamed. |
| Evidence | Legacy `packages/core/lib/src/vault/evo_vault.dart` stores encrypted credentials, not turns. Foundation `RecordKind` is `TURN`, `STEP_OUTPUT`, and `DERIVED_ARTIFACT` (audit: unused by the conversation runtime), plus `ContextManifest` and `StepExecutionEvidence`. Smart-Context-System `db.js` calls raw segments the vault and reads checkpoints as the archive. |
| Not an owner question | Physical database organization. Technical evaluation. The earlier U4 is that item. |

## 7. Curator

| | |
|---|---|
| Affected | No prior wiki Curator page. Marketing test records are not doctrine. |
| Conflict | Owner conception is a local role. The only code found is an HTTP compressor. |
| Superseded | Nothing historical in the wiki. |
| Retained | Original job: compress topics and maintain the Archive. Possible extension to Journal and knowledge-base maintenance where reliability permits. Internal role, not a fifth class. |
| Evidence | `packages/smart-context-daemon/src/curator.js` (`fallbackCuration`, `maxChars = 800`) and `distiller.js`. Legacy EVO does not call it. |
| Not an owner question | Model, concurrency, and transport. Technical evaluation. Reliability of the Journal and knowledge-base extension is research. |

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
| Conflict | Wiki: two factors. Code: three factors, a static table, a relevance counter that stays at 0, `blend` only on weekly overload, and `select` assigning `candidates.first`. `WeightedSelection` does not say how a candidate is scored. Cold Start Safety is not what the empty-history test does. No production `MeshRouter` was found. |
| Superseded | Nothing numeric. The relevance-count lock is a defect and is not a requirement. ENF, VOICE, META, GGUF paths, and llama.cpp scales are not the model-independent engine. Fly.io is not required. |
| Retained | Profiles do not create a second EVO or personality. User preference and safety are priorities and are not coefficients. The authority table is not made adaptive. The full recovered table and each category's original constraint are in `EVOLORA_MESH_WIKI_RECOVERY_NOTES.md`, labeled historical recovered values. Intended cold start stays the wiki pages: global systems dominate until sufficient user data exists, and a silent source contributes zero. EVOlearn template thresholds, Swarm shard precedence, the readiness scorer, and MemoryBrief 70/30 stay in their own places. The engine must be testable without a language model. Deterministic weighting must require no inference. |
| Not decided | Final approval of the formula and of authority values per category. P1. Decision 24 corrects U, GU, GT, and T and does not approve the recovered table. Gating GT behind Plus is proposed commercial policy, not decided. |

## 11. EVOmind aggregation

| | |
|---|---|
| Affected | `wiki/doctrine/EVOmind — Signal Model.md`, `EVOmind — Adapter Behavior.md`, `EVOmind_Therapy_Mode_and_Research_Hypothesis.md`, `Alice-Limits.md`, `Reporting - Statistical Neutrality.md` |
| Conflict | The exclusion is approved. The audit did not find it in prior doctrine or code. `availability.dart` still turns GU on. |
| Superseded | Reading "unchallenged" as confirmed, for current product doctrine. Not a reduced weight for aggregate data. |
| Retained | Understanding through personal patterns, observations, context, history, and feedback. An initial personal baseline from extensive onboarding, evolving as understanding improves, with no numeric formula. Established psychological knowledge and authorized professional guidance may inform education and support. Personal evidence determines interpretation of behavioral signals. Aggregate user data stays excluded. Baseline-relative meaning (Signal Model). Alice-Limits clinical boundary. Therapy Mode is restricted asymmetric bidirectional communication in an authorized local session. The one-way requirement is superseded. No Therapy Mode runtime was found and none is authorized. The effectiveness of prediction and regulation assessment stays research. EVE's cohort aggregates stay institution-side and are not an EVOmind feed. |
| Not decided | Nothing in the previous P2. That question is closed. Clinical limits are not reopened. |

## Not changed, and why

- Historical files under `wiki/doctrine/` that also live in `wiki/source-materials/mirrors/doctrine/` were not edited. Supersession of specific sentences is recorded in the authority map and the new pages.
- Nothing was copied into `wiki/source-materials/mirrors/doctrine/`. The new pages have no lsctech-wiki source. Copying them into the mirror would invent one. The exact later update is `COORDINATED_MIRROR_UPDATE.md`.
- `wiki/doctrine/index.md` was updated in this PR: an Authority section records the journal supersession, and current rows were appended, including `EVO_OS_Resource_Coordination_Doctrine.md`. Existing row cells were not rewritten. The lsctech-wiki index was not updated.
- `EVO-foundation`, legacy `EVO`, and `Smart-Context-System` were not modified. No code was repaired. Conflicts between approved doctrine and the code are in the register.
- Implementation specs, audit reports, and `SUPERTONIC_2_*` files were not promoted into doctrine.

## Approved doctrine the code does not do

Not resolved. Listed so a later technical review can see them.

- Shared harness for four classes. The harness page says no code implements it.
- Cold start lets global sources dominate. The relevance lock zeroes GU and GT.
- EVOmind excludes aggregate user data. `availability.dart` still enables GU.
- `WeightedSelection` requires a weighted choice. `MeshEngine.select` returns the first candidate.
- Decision 26B names credentials Vault. The 1:17 PM name was Credential Store. The historical page and the legacy package still say Vault for that job, which now matches the canonical name, and they were not renamed. The package still also holds turns in foundation code. That mismatch stays.
- The audit of EVO at `845047c3` did not find an Anchor Node runtime as a persistent desktop process, a Swarm implementation, bidding, crash-resume of hive tickets, or Pane Packs and cooperative suspend/restore. `AliceAnchorResolver` is avatar pixel geometry. Those gaps are recorded in the recovery note. They are not resolved.

## Index

The current rows are in `wiki/doctrine/index.md`. They are not waiting on a later append inside this wiki. The matching lsctech-wiki append is not done. See `COORDINATED_MIRROR_UPDATE.md` and `AUTHORITY_MAP.md`. Historical Hive, Swarm, Anchor, lease, and EVO OS intent is recovered in `HISTORICAL_DISTRIBUTED_AND_EVO_OS_RECOVERY.md`. The read-only EVO audit at `845047c3` is folded in as evidence. The gaps remain unresolved technical evaluation.
