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

## Four logical responsibilities

These are product responsibilities. They are not approved physical database
boundaries, and they are not package names.

- **Vault.** Original conversation turns.
- **Archive.** Compressed conversational topics that can be hot-loaded.
- **Credential Store.** Secrets and authentication material. This is the name
  for that responsibility. `EVO Vault Architecture.md` used "Vault" for secrets
  and disclosure. That page is not renamed. The legacy package is not renamed.
- **Execution storage.** Execution records, outputs, inference manifests, and
  evidence.

Smart Context is the management of whichever conversational material is
presented during an inference call. The Vault and the Archive are Smart
Context components. They are not the general-purpose knowledge architecture.
The EVO Journal and knowledge bases are separate persistent understanding.
A Journal entry is not an Archive topic. A knowledge base is not the Vault.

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
   turns. It is the implementation nearest the Credential Store. The wiki page
   `EVO Vault Architecture.md` is the disclosure thesis beside it.

2. **Foundation `EVOVault`.** `ItIsYeBananaduck/EVO-foundation`
   `90fe93ea90ae83247e5f3449807e14581a6cd355`.
   `Sources/EVOFoundation/VaultRecord.swift` `RecordKind` is `TURN`,
   `STEP_OUTPUT`, and `DERIVED_ARTIFACT`. The audit reports `DERIVED_ARTIFACT`
   unused by the conversation runtime. The same tree stores `ContextManifest`
   and `StepExecutionEvidence`. That package currently holds both original
   turns and execution storage. ADR 0002, ADR 0003, ADR 0016–0018, and ADR 0020
   still describe write-once records, the user-scoped Journal contract,
   manifests, and authorization at the vault boundary. Those contracts stay.

3. **Smart-Context-System segments.** `ItIsYeBananaduck/Smart-Context-System`
   `b9692ebe0c63865cd2a72e18528dcd7ef00acdf8`,
   `packages/smart-context-daemon/src/db.js`. The `segments` table is commented
   "Segments (vault)" (line 532) and is searched by `searchVault`. Checkpoints
   are read through `query_archive` (line 508). In that prototype, raw segments
   are called the vault and checkpoints are the archive. That naming is
   evidence of the Vault and Archive jobs. It is not a physical-layout decision.

## Historical conversational memory

`EVO — MemoryBrief and Conversation Memory.md` describes a local JSONL
conversation-memory store (`memories.jsonl`, semantic / episodic / procedural
items, a 2000-item prune, hybrid vector-and-keyword retrieval). That is a
historical implementation of conversational recall, verified against code at the
time it was written. It is not the definition of Vault, Archive, or Smart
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
