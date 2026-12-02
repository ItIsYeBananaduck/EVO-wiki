---
title: Smart Context Storage Boundaries
type: concept
tags: ["EVO","doctrine","smart-context","vault"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/doctrine/EVO Vault Architecture.md
  - wiki/doctrine/EVO — MemoryBrief and Conversation Memory.md
updated: 2026-12-01
---

# Smart Context Storage Boundaries

Product responsibilities for conversational context. This page names them. It
does not rename a package, migrate a store, or change a contract.

## Canonical logical names

Decision 26B, 2 December 2026. These are logical names. They are not approval
to rename a package, an interface, a table, or a database. Physical database
organization stays an engineering decision (Decision 25), provided ownership,
security, atomicity, provenance, and recoverability are preserved. Physical
separation is not required merely so the databases match these words.

When this page describes Smart Context, it does not use a bare "Archive" or a
bare "Vault."

| Canonical name | Responsibility | Earlier term this name supersedes |
|---|---|---|
| Vault | Protected credentials and authentication material | The 1:17 PM name Credential Store. `EVO Vault Architecture.md` already used Vault for secrets. That historical page is not renamed. |
| Context Vault | Original conversational turns | The 1:17 PM use of the bare name Vault for original turns |
| Context Archive | Compressed conversational context, topic history, and source references | The 1:17 PM bare name Archive for hot-loadable compressed topics |
| Knowledge Bases | Structured, evolving knowledge | The name already used on `EVO_Dynamic_Knowledge_Bases_Doctrine.md`. Not a Smart Context store. |
| Knowledge Archive | Archived structured knowledge | No earlier canonical name. It is not the Context Archive. |
| Execution Storage | Talent outputs, manifests, and execution evidence | The 1:17 PM name "execution storage" |

Smart Context originated as a subsystem that was a candidate for evaluation
with Hermes before adoption into EVO. The names above are the reconciliation
of that vocabulary with EVO.

Smart Context is the management of whichever conversational material is
presented during an inference call. The Context Vault and the Context Archive
are Smart Context components. They are not the general-purpose knowledge
architecture. The EVO Journal and Knowledge Bases are separate persistent
understanding. A Journal entry is not a Context Archive topic. A knowledge
base is not the Context Vault.

## Storage sovereignty and retention

Decision 26A. Everything necessary for meaningful inference remains available
on device. EVO must not require cloud storage or connectivity to retain its
essential intelligence. Fine-grained historical evidence and eligible assets
may be compressed, relocated, or offloaded to local historical storage, to an
authorized Anchor or supplementary node, or to user-authorized encrypted cloud
storage. The Context Archive database remains local. Remotely archived
datasets are distinct from the Context Archive itself. EVO retains sufficient
local knowledge, summaries, and retrieval references to identify and recover
detailed historical evidence. Hive may delegate retrieval and inference to a
better-equipped authorized node. Multi-cloud account linking and storage
orchestration are intended capabilities. Linking an authentication provider
and authorizing storage are separate concerns. A cloud provider supplies
optional storage. It is not primary inference, intelligence ownership, or
orchestration. Storage optimization must not silently become permanent
deletion. Unavailable historical evidence is identified. It is not fabricated.

Decision 26C. Preservation is the default. Storage optimization may be
automatic. Permanent deletion requires explicit authorization, including a
deletion policy the individual has configured. Three questions stay distinct:
retention is how long information exists; residency is where it is physically
stored; context inclusion is whether it participates in the current inference.
Original turns may be losslessly compressed or relocated when eligible, while
integrity, attribution, chronology, and retrievability stay. Context Archive
representations and structured knowledge may have different retention and
residency from original turns. Extracting knowledge does not make the original
conversation disposable.

Specific retention periods, compression thresholds, synchronization protocols,
encryption key recovery, provider selection, eviction policies, retention
durations, eligibility criteria, and storage thresholds remain engineering.
This page does not set them.

An earlier statement on this page left every physical location, including the
compressed-topic store, as an open engineering choice. Decision 26A now says
the Context Archive database remains local. Other physical organization stays
engineering. That narrowing is recorded in the decision register and is not
given a further exception here.

Existing atomicity, ownership, authorization, persistence, and recovery stay.
Physical storage organization is an engineering evaluation, recorded under
technical architecture in
`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md`. This page
does not split a database, migrate data, or change a runtime contract.

## Implementations already using these words

The read-only audit found stores that do not match the names above one-to-one.
They are evidence. None of them is renamed here.

1. **Legacy credentials.** `ItIsYeBananaduck/EVO`
   `845047c3e8eb1dfa99729c08ae4335007b651244`,
   `packages/core/lib/src/vault/evo_vault.dart`. `EVOvault` encrypts capability
   values and injects them under an approval. It does not store conversation
   turns. It is the implementation nearest the canonical Vault (credentials).
   The 1:17 PM name for that job was Credential Store. Decision 26B supersedes
   that name. The wiki page
   `EVO Vault Architecture.md` is the disclosure thesis beside it.

2. **Foundation `EVOVault`.** `ItIsYeBananaduck/EVO-foundation`
   `90fe93ea90ae83247e5f3449807e14581a6cd355`.
   `Sources/EVOFoundation/VaultRecord.swift` `RecordKind` is `TURN`,
   `STEP_OUTPUT`, and `DERIVED_ARTIFACT`. The audit reports `DERIVED_ARTIFACT`
   unused by the conversation runtime. The same tree stores `ContextManifest`
   and `StepExecutionEvidence`. That package currently holds both original
   turns and Execution Storage. ADR 0002, ADR 0003, ADR 0016–0018, and ADR 0020
   still describe write-once records, the user-scoped Journal contract,
   manifests, and authorization at the vault boundary. Those contracts stay.

3. **Smart-Context-System segments.** `ItIsYeBananaduck/Smart-Context-System`
   `b9692ebe0c63865cd2a72e18528dcd7ef00acdf8`,
   `packages/smart-context-daemon/src/db.js`. The `segments` table is commented
   "Segments (vault)" (line 532) and is searched by `searchVault`. Checkpoints
   are read through `query_archive` (line 508). In that prototype, raw segments
   are called the vault and checkpoints are the archive. That naming is
   evidence of the Context Vault and Context Archive jobs. It is not a
   physical-layout decision.

## Historical conversational memory

`EVO — MemoryBrief and Conversation Memory.md` describes a local JSONL
conversation-memory store (`memories.jsonl`, semantic / episodic / procedural
items, a 2000-item prune, hybrid vector-and-keyword retrieval). That is a
historical implementation of conversational recall, verified against code at the
time it was written. It is not the definition of Context Vault, Context Archive, or Smart
Context. Its retrieval weights are not adopted as evidence-governance rules.
See `wiki/reconciliation/phase-one/EVOLORA_MESH_WIKI_RECOVERY_NOTES.md`.

`ItIsYeBananaduck/Smart-Context-System` at `b9692ebe0c63865cd2a72e18528dcd7ef00acdf8`
is a separate L1/L2/L3 offload prototype. It is historical evidence. It is not
this product boundary.

## Related

- [[EVO Vault Architecture.md]]
- [[EVO — MemoryBrief and Conversation Memory.md]]
- [[EVO_Journal_Doctrine.md]]
- [[EVO_Dynamic_Knowledge_Bases_Doctrine.md]]
- [[EVO_Permanent_Context_and_Navigation_Doctrine.md]]
- [[Curator_Cognitive_Role.md]]
- [[Advanced Vault Protocol.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
