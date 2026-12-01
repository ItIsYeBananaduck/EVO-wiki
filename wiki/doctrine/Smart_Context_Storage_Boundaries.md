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

## Three product responsibilities

- **Vault.** The database of original conversation turns.
- **Archive.** Compressed conversational topics that can be hot-loaded.
- **Smart Context.** The management of whichever conversational material is
  presented during an inference call.

The Vault and the Archive are Smart Context components. They are not the
general-purpose knowledge architecture. The EVO Journal
(`EVO_Journal_Doctrine.md`) and knowledge bases
(`EVO_Dynamic_Knowledge_Bases_Doctrine.md`) are separate persistent
understanding. A Journal entry is not an Archive topic. A knowledge base is not
the Vault.

## Three implementations already called "vault"

The read-only audit found three stores. They are not collapsed, and none of
them is renamed here. The product words above are the Phase One direction.
These implementations are evidence of what exists.

1. **Legacy credential vault.** `ItIsYeBananaduck/EVO`
   `845047c3e8eb1dfa99729c08ae4335007b651244`,
   `packages/core/lib/src/vault/evo_vault.dart`. `EVOvault` encrypts capability
   values and injects them under an approval. It does not store conversation
   turns. `wiki/doctrine/EVO Vault Architecture.md` is the disclosure thesis
   this package sits near. The thesis is not the turn store.

2. **Foundation `EVOVault`.** `ItIsYeBananaduck/EVO-foundation`
   `90fe93ea90ae83247e5f3449807e14581a6cd355`.
   `Sources/EVOFoundation/VaultRecord.swift` `RecordKind` is `TURN`,
   `STEP_OUTPUT`, and `DERIVED_ARTIFACT`. The audit reports `DERIVED_ARTIFACT`
   unused. The same tree stores `ContextManifest`
   (`Sources/EVOFoundation/ContextManifest.swift`) and `StepExecutionEvidence`
   (`Sources/EVOFoundation/ExecutionEvidence.swift`). `StableId.swift`
   `IdNamespace` is `CONVERSATION`, `TALENT_RUN`, `JOURNAL`, and `IDENTITY`.
   ADR 0002, ADR 0003, ADR 0016–0018, and ADR 0020 still describe write-once
   records, the user-scoped Journal contract, manifests, and authorization at
   the vault boundary. This store is broader than original conversation turns.

3. **Smart-Context-System segments.** `ItIsYeBananaduck/Smart-Context-System`
   `b9692ebe0c63865cd2a72e18528dcd7ef00acdf8`,
   `packages/smart-context-daemon/src/db.js`. The `segments` table is commented
   "Segments (vault)" (line 532) and is searched by `searchVault`. Checkpoints
   are read through `query_archive` (line 508). In that prototype, raw segments
   are the vault and checkpoints are the archive. That naming is evidence. It
   is not, by itself, the product boundary in the section above.

Terminology clarification is this page. Whether the three implementations
should later become separate stores, or remain one package with namespaces, is
not decided. See
`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md`.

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
