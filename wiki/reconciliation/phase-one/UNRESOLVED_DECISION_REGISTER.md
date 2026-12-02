---
title: "Phase One decision register"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Decision register

Three categories only. Product doctrine is what still needs the owner.
Technical architecture is engineering evaluation. Research is empirical
validation. Physical database layout, model selection, concurrency, schema
design, and a numeric visual-evolution threshold are not owner questions.

Closed by the owner on 1:17 PM CT, 1 December 2026, and still closed:

- Shared harness for EVO, EXO, ECHO, and EVE, each class keeping its own
  boundaries. The earlier U1 is closed.
- Fly.io is not needed. "Whether Fly.io remains the backend" is not an open
  question. The historical sentence in `EVOLORA_MESH_ARCHITECTURE.md` still
  names Fly.io. That file was not edited.
- EVOmind excludes aggregate user data from personalized behavioral
  interpretation. Exclude, do not down-weight.
- Storage responsibilities are logical, not approved physical databases or
  package names. Decision 26B later names them Vault, Context Vault, Context
  Archive, Knowledge Bases, Knowledge Archive, and Execution Storage. The
  1:17 PM names Credential Store, bare Vault for turns, and bare Archive are
  superseded by that decision.
- The relevance-count lock is a defect, not a requirement.
- Adaptive intelligence does not depend on LoRA, GGUF layouts, or ENF, VOICE,
  and META.

Also closed by the owner at 5:23 PM CT, 1 December 2026:

- `User Journal System.md` and `Work Journal System.md` are historical. They
  are superseded as separate architectural components. Their page text is not
  rewritten and they are not deleted. Their functionality is preserved in the
  shared EVO Journal, associated knowledge bases, Methods and Talents, and
  execution evidence. The shared Journal covers understanding the individual
  and learning about EVO's own behavior, reasoning, effectiveness, and
  professional capabilities. Professional learning is not exclusively owned by
  historical Connect. EVO authors the Journal. The individual may challenge,
  correct, contextualize, or request deletion without directly rewriting
  EVO's historical interpretation. The individual-owned EVOmind Journal remains
  separate. This replaces the earlier closed line that said the two journals
  are not superseded.
- EVOmind establishes an initial personal baseline through extensive
  onboarding. Conversational journaling supports longitudinal understanding
  through recurring patterns, contextual relationships, behavioral changes,
  and individual feedback. The baseline evolves as understanding improves.
  Established psychological knowledge and authorized professional guidance may
  inform education and supportive approaches. Personal evidence determines the
  interpretation of the individual's behavioral signals. Aggregate user data
  stays excluded. Clinical and diagnostic limits stay in force. No numeric
  baseline formula. No third evidence class. This closes the previous P2.
- Therapy Mode is restricted, asymmetric, bidirectional communication inside
  an explicitly authorized local session, with the therapist permissions and
  prohibitions on `EVOmind_Therapy_Mode_and_Research_Hypothesis.md`. The
  historical one-way requirement is superseded. Effectiveness of prediction
  and regulation assessment remains research (R3). No runtime is authorized.
- Governed EVO-to-EVO communication, as principles only, on
  `EVO_Selective_Participation_Doctrine.md`. Transport protocols, background
  execution mechanisms, permission schemas, and direct professional knowledge
  base access are not decided.
- An Anchor Node is not required for an ordinary user. When configured,
  persistent availability is an operational objective, not an unconditional
  guarantee. Clarification 1.
- Apple Private Cloud Compute is not an approved architectural dependency and
  not an approved exception to intelligence sovereignty.

Conflicts between these decisions and the code are listed at the end. They are
not resolved. From 2 December 2026 every item is also placed in one of four
categories: approved doctrine, proposed commercial policy, engineering
decision, or research question. A research item is not an approved mechanism.
The older P, T, and R identifiers stay so earlier notes still point at them.

## Decisions 01–20 and 21–27

The owner text says preserve approved Decisions 01–20. This register never
used that numbering, and the 2 December text does not restate what 01 through
20 are. No closed item from 1:17 PM or 5:23 PM CT is mapped onto a number in
01–20. That mapping is **numbering not confirmed by owner**. The closed lists
above are the preserved decisions. They are not renumbered.

| Owner number | Where it is recorded | Category |
|---|---|---|
| 01–20 | Numbering not confirmed by owner. Preserved in the closed lists above. | Not assigned |
| 21 | `EVO_Selective_Participation_Doctrine.md`, this register | Approved architecture for the trainer's own portfolio work, not unrestricted client-data access. Clarification 6: P6 stays open. Clarification 3: Swarm is approved architecture; its mechanisms and benefits stay research. Collaborative client programming and the single-Anchor benchmark stay research. PCC stays an unapproved research candidate. |
| 22 | `EVOmind_Aggregation_Exclusion.md` | Approved doctrine. Does not change EVE's organizational aggregation. |
| 23 | `EVO_Hive_Continuity_Doctrine.md`, `HISTORICAL_DISTRIBUTED_AND_EVO_OS_RECOVERY.md` | Approved doctrine for Hive, Main, Anchor, and supplementary roles, and for one identity across nodes. Engineering for ordering, synchronization, offline reconciliation, simultaneous interactions, leases, duplicate-response prevention, and recovery. The four historical lease descriptions are engineering candidates, not contracts. |
| 24 | `Application_Intelligence_Profiles.md`, `EVOLORA_MESH_WIKI_RECOVERY_NOTES.md` | Approved doctrine for the corrected U, GU, GT, and T meanings, which programming set uses which sources, Mesh only for substantial programming decisions, Dynamic Rest, eligibility before retrieval, and safety staying independent. Research and historical for the recovered tables, relevance formula, first-candidate resolution, and numeric constants, including increase sets U 1.0, GU 0.5, GT 0.9, T 0.0. Proposed commercial policy for gating GT behind Plus. P1 stays open for authority values per category and the formula. |
| 25 | `Smart_Context_Storage_Boundaries.md` | Approved doctrine that storage is defined by logical responsibility. Engineering for physical database organization. Physical separation is not required merely to match the names. |
| 26 | `EVO_Identity_Doctrine.md`, `EVO_Intelligence_Harness_Doctrine.md` | Approved doctrine for one owner per instance. Clarification 4: the creator owns the EXO and their EVO may oversee delegated work, with ownership, orchestration, and execution authority kept separate. Clarification 5: ECHO knowledge is authorized at creation only. P4 and P5 stay open. |
| 26A | `Smart_Context_Storage_Boundaries.md` | Approved doctrine for on-device essential intelligence, a local Context Archive, and optional user-authorized cloud storage that is not primary inference. Engineering for retention periods, compression thresholds, synchronization, key recovery, provider selection, and eviction. |
| 26B | `Smart_Context_Storage_Boundaries.md` | Approved doctrine for the six canonical logical names. Not authorization to rename packages, interfaces, tables, or databases. |
| 26C | `Smart_Context_Storage_Boundaries.md`, `EVO_Dynamic_Knowledge_Bases_Doctrine.md` | Approved doctrine that preservation is the default, optimization may be automatic, and permanent deletion needs explicit authorization. Engineering for durations, eligibility, and storage thresholds. |
| 27 | `RECOMMENDED_IMPLEMENTATION_SEQUENCE.md` | Approved in direction only. Implementation is not authorized. The foundation impact assessment is outside this wiki and was not modified. |

## Resolved by owner clarification, 7:58 AM CT, 2 December 2026

These were recorded as contradictions. The owner resolved them. They are not
still unresolved.

1. **Anchor.** An Anchor is not required for an ordinary user. When
   configured, persistent availability for demanding inference and background
   work is the intended role. Availability is an operational objective, not
   an unconditional guarantee.
2. **Aggregation.** EVOtraining's use of GU and GT does not extend to
   EVOmind. Eligibility is application-specific and purpose-specific. EVOmind
   still structurally excludes aggregate user evidence. No shared pool is
   inferred, and no aggregation infrastructure is selected.
3. **Swarm.** Swarm is approved architecture for distributing computation
   across authorized nodes. Mechanisms, effectiveness, scalability, and
   performance benefit remain research. Approval is not implementation
   readiness. Collaborative client programming stays a separate research
   candidate.
4. **EXO.** The creator owns the instance. Their EVO may coordinate and
   oversee authorized delegated work. Ownership, orchestration, and execution
   authority are separate. P4 stays open.
5. **ECHO.** Independently authorized knowledge is granted at creation. There
   is no acquisition after activation. Lifecycle restrictions stay. P5 stays
   open.
6. **Professional workload.** Decision 21 approves the architecture, not
   unrestricted client-data access. Professional grants, transport, permission
   schemas, background execution, and cross-owner authorization stay
   unresolved. P6 stays open.
7. **Context Archive.** It must remain locally available. Physical database
   organization stays engineering, subject to residency, security, ownership,
   atomicity, provenance, and recoverability.

## Documentation status, not a doctrine conflict

Clarification 8. The shared intelligence harness is approved doctrine in this
wiki. Foundation ADR 0019 remains Proposed on the foundation revision this
wiki used. That Proposed status is a documentation-status item for
`ItIsYeBananaduck/EVO-foundation`. This wiki does not edit that repository.

The historical one-way Therapy Mode description lived on
`wiki/doctrine/EVOmind_Therapy_Mode_and_Research_Hypothesis.md`. The authority
map marks that description superseded by the restricted bidirectional session
model on the same page. The page was not restored to the one-way text, and no
other historical file was rewritten for it.

Clarification 9. The original assessment baseline for EVO-foundation is
`90fe93ea90ae83247e5f3449807e14581a6cd355`. Foundation `main`, read on
2 December 2026 and not modified, is
`ff6be4a6db75195e22fbf114fb633c8aa43d2fcf`. Its parent is the baseline. The
intervening commit is not assessed here.

Clarification 10. Decisions 01–20 stay **numbering not confirmed by owner**.
No number in that range is invented.

## 1. Product doctrine requiring owner decisions

### P1. Weighting formula, not yet canonical

The owner is leaning toward `base × relevance × availability` because role and
evidence eligibility matter for application profiles. That is not final
approval. The two-factor wiki rule remains the wiki statement. The static
authority table is shown for review in
`EVOLORA_MESH_WIKI_RECOVERY_NOTES.md` as historical recovered values. It is not
approved as the canonical table, and it is not to be made adaptive.

Decision 24 decides what U, GU, GT, and T mean, which set personal and
professional programming use, and that eligibility comes before retrieval.
It does not approve a formula or a number. Still for the owner:

- Whether the three-factor product becomes the canonical rule.
- Authority values per decision category. The recovered table does not become
  the authority table by surviving as historical evidence.
- Each categorical policy in that note, one at a time. Highest weight is not
  assumed to be the right rule for every category. Weekly overload's live
  label, safety's similarity sort, and deload's STOP/CONTINUE path are
  recovered constraints, not approved doctrine.
- `nutritionAdjust`, `recoveryGuidance`, and `generalQuery` have no table row,
  so base weight is 0. The code does not say whether that absence is unfinished
  or an explicit zero-influence policy. That question is unresolved. It is not
  decided here. `planEnvelopeApply` and `planPublishSchedule` have rows and no
  caller. No constraint was invented for them.

The eventual engine must be independently testable without a language model.
Deterministic weighting must require no inference. That requirement is decided.
The implementation is not.

### P6. Remaining professional authorization

Decision 21 approves a trainer's EVO performing its own portfolio work, and
Decision 24 says a client does not receive the trainer's professional
Knowledge Base. The items below are still not finalized. See the contradiction
list. They are not closed.

Governed EVO-to-EVO communication is approved as principles: necessity-driven,
resource-aware, narrowly scoped, revocable, and protective of personal
knowledge. The following are explicitly not finalized and are not owner
decisions to force in this pass:

- transport protocols
- background execution mechanisms
- permission schemas
- direct professional Knowledge Base access
- any grant mechanism beyond narrowly scoped revocable authorization as a
  principle
- any explicit cross-person professional grant

If engineering later designs those, it does so after the owner closes the
product question. They are not listed below as decided technical work.

### P4. EXO governance the EXO page already left open

Who authorizes explicitly external inference, at what granularity, and the
policy for creating and revoking an EXO. The mechanism that records it is
technical, below. `EXO_1_Canonical_Doctrine.md` does not answer these.

### P5. ECHO loss-of-cognitive-function activation

The trigger remains the open question in
`EVO-foundation/EVO_ECHO_FOUNDATION_CONFLICTS.md`, referenced from
`Echo_5_Visual_and_Execution_Supplement.md`. This round does not invent it.

## 2. Technical architecture requiring engineering evaluation

### T1. Physical storage

Decision 26B names are logical only: Vault (credentials), Context Vault
(original turns), Context Archive (compressed conversational context),
Knowledge Bases, Knowledge Archive, and Execution Storage. They supersede the
1:17 PM names Credential Store, bare Vault for turns, bare Archive, and
"execution storage." Decision 25: physical organization is engineering.
Physical separation is not required merely to match the names. Decision 26A:
the Context Archive database remains local. Whether the other logical stores
share a database or a package is still engineering.
`Smart_Context_Storage_Boundaries.md`. This register does not authorize a
rename, a migration, or a contract change. Ownership, security, atomicity,
provenance, and recoverability stay.

The earlier U4, as an owner question about physical split, is closed by moving
here.

### T2. Curator implementation

The role is decided: internal, not a class; topic compression and Archive
maintenance; possible extension to Journal and knowledge-base maintenance where
reliability permits. `curator.js` and `distiller.js` are evidence. Model,
concurrency, transport, and whether a later build starts from that HTTP
compressor are engineering evaluation. The earlier U6 is this item, not an
owner-doctrine question. No genuine product question remains beyond the role
already stated.

### T3. Aggregation mechanism that is not Fly.io and not LoRA

Fly.io is not needed. LoRA weight-delta federation, GGUF layouts, and
llama.cpp scales are not the weighting engine. If some applications other than
EVOmind still aggregate derived signals, the mechanism is an engineering
choice and must not require LoRA. Raw personal conversation and the EVOmind
exclusion are not reopened here. The on-device boundary for raw personal
material remains the historical privacy statement in
`EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md` until an engineering
review proposes a replacement. This round does not design that replacement.

### T4. Mesh defects to repair only after P1

`MeshEngine.select` returns `candidates.first`. `packages/mesh`
`WeightedSelection` requires weighted selection. The relevance count stays 0,
so cold start does not let global sources dominate. Those are defects against
the intended architecture in the recovery notes. Repairing them is
implementation. It waits on P1, and it is not done in this repository.

### T5. Harness, authorization machinery, and schema

One harness is decided. The code that enforces each class's boundary, the
record shape for journal confirmation, knowledge identity, and EXO
authorization storage, and any token budget for Soul, Personality, and
Navigation, are engineering. No token number is set. EVE is not given EVO's
capabilities by sharing the harness.

### T6. Named-model stacks

ECHO's historical model-vendor training stack, and any remaining Qwen-specific
path, are implementation. The weighting engine does not depend on them.

### T7. EVO OS implementation

Whether EVO OS can coordinate resources as
`EVO_OS_Resource_Coordination_Doctrine.md` states, and whether cooperative
suspension, unloading, and restoration are achievable, is engineering. Do not
assume control of third-party application memory or of all physical RAM.
The performance benefit is also research (R6).

### T8. Hive, Swarm, Anchor, and leases against the spec

The read-only audit of legacy EVO at
`845047c3e8eb1dfa99729c08ae4335007b651244` is folded into
`HISTORICAL_DISTRIBUTED_AND_EVO_OS_RECOVERY.md`. Implementation and validation
are no longer waiting on that audit. T8 remains technical evaluation of the
gaps. This register does not resolve them.

The code that exists is one EVO coordinating its own devices. Collaboration
across independently owned EVOs is not implemented. The audit is evidence of
what the code does. It is not approval that the code matches the wiki, and it
is not an owner decision.

Decision 23 makes Hive, Main, Anchor, and supplementary roles doctrine, and
makes the four lease descriptions historical engineering candidates rather
than contracts. T8 does not choose a candidate. Ordering, synchronization,
offline reconciliation, simultaneous interactions, leases,
duplicate-response prevention, and recovery stay in this item.

Still open as engineering, not closed by the audit:

- Anchor Node runtime as a persistent desktop process is not implemented.
  `AliceAnchorResolver` is avatar pixel geometry, not that runtime.
- Swarm is not implemented. Bidding is not implemented. Crash-resume of hive
  tickets is not implemented. Pane Packs and cooperative suspend/restore are
  not implemented.
- Four lease descriptions stay distinct and unresolved: the historical single
  global execution lease, the historical task-scoped leaseholder, the running
  dual live/background lease, and the unused `packages/hive` `HiveLease`
  together with the in-memory claim store.
- `enableWanMailboxSync` already being true, placeholder battery and thermal
  advertisements, and `NoOpHiveTransport` are not treated as intended
  architecture.

### T9. Private Cloud Compute, later evaluation only

Eligibility, user-paid allowances, quotas, throughput, privacy boundaries,
authorization, background execution, and local fallback for Apple Private
Cloud Compute are a later technical evaluation. The audit of EVO at
`845047c3` found no PCC source. PCC is not in any runtime. It is not an
approved dependency and not an approved sovereignty exception.

### Explicitly not finalized now

Transport protocols, background execution mechanisms, permission schemas, and
direct professional Knowledge Base access are not decided and are not owner
decisions to force in this pass. They are named under P6. They are not
implementation candidates to start.

## 3. Research questions requiring empirical validation

### R1. Visual-evolution readiness

No numeric threshold. "Sufficiently broad and deep" is not defined by a count
of applications, a subscription tier, elapsed time, or a Journal length.
Setting a threshold requires research. It is not an owner guess.

### R2. "Sufficient user data" for cold start

The intended rule is qualitative: global systems dominate until sufficient
user data exists, and a source with no relevant signal contributes zero.
The number that would count as sufficient is not in the wiki and is not
invented. The code's lock at zero is a defect (T4), not a research result.

### R3. Therapy Mode effectiveness

The effectiveness of the underlying behavioral prediction and of regulation
assessment remains research. The session rules are approved product doctrine.
They do not approve a prediction mechanism. No runtime is authorized.

### R4. Curator reliability for Journal and knowledge bases

Whether the role is reliable enough to maintain the Journal and knowledge
bases is an empirical question. The product permission to do so where
reliability permits is already stated. This item does not pick a model.

### R5. EVOtraining professional workload benchmark

A future benchmarking requirement. Not results. Not an approved
implementation. Do not run it in this repository.

Initial reference environment: a single Anchor Node, including the owner's
M2 Pro Mac mini with 16 GB of unified memory. Evaluate representative
workloads of 100, 500, 700, and 1,000 clients.

Measure end-to-end processing time; inference latency and throughput; memory
pressure and thermal behavior; context and token requirements; concurrent
versus sequential execution; plan quality and validation failures; data
freshness; performance with other applications running; and performance with
resources made available through cooperative suspension.

Compare four modes: deterministic processing, single-node inference, Swarm
execution, and collaborative EVO-to-EVO execution. A collaborative candidate,
not an approved mechanism: a trainer's EVO supplies phase templates and
programming constraints to an individual's EVO, which prepares a candidate
using knowledge it already holds locally. Trainer authority and individual
privacy must be preserved.

### R6. EVO OS performance benefit

Whether cooperative state preservation, suspension, unloading, and restoration
reduce memory pressure while EVO and the individual work at the same time
requires engineering and empirical validation. It is not an owner number.
T7 is the implementation question. This item is the measurement.

## Approved doctrine the code does not implement

Recorded for the later technical review. Not resolved here.

- Four classes share one harness. `EVO_Intelligence_Harness_Doctrine.md` says
  no code implements that harness yet.
- Cold start should let global sources dominate. The relevance lock zeroes
  GU and GT as well.
- EVOmind excludes aggregate user data. `availability.dart` lines 46–86 still
  sets GU to 1 for the roles in the recovery notes.
- Categorical decisions have their own constraints. `decide` still returns the
  first candidate, so weekly overload's live label is the U rule even when GU
  or GT proposed something else.
- Decision 26B names credentials Vault. The legacy package was not renamed.
  Foundation code still stores turns in a type named for a vault. That
  mismatch is not resolved by the new logical names.
- Against intent already recorded for Hive, Swarm, and EVO OS, the audit of
  EVO at `845047c3` did not find an Anchor Node runtime as a persistent
  desktop process, a Swarm implementation, bidding, crash-resume of hive
  tickets, or Pane Packs and cooperative suspend/restore. Those gaps stay in
  T8. They are not new doctrine and they are not resolved.
