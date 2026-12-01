---
title: "EVO Wiki Log"
type: page
tags: ['lsctech', 'evo']
updated: 2026-07-20
---

# EVO Wiki Log

> Append-only. Actions: create, update, index, reconcile.

## 2026-07-20 create | EVO wiki subtree
- Created wiki scaffold under `/Users/lsctech/Developer/EVO/wiki/`
- Mirrored doctrine originals from `/Users/lsctech/EVO/*.md` via symlink into `source-materials/mirrors/doctrine/`
- Mirrored canonical docs from `smartdocs/canonical/` into `source-materials/mirrors/canonical/`
- Created SCHEMA.md, index.md, log.md, and overview pages

## 2026-11-30 create | EXO canonical doctrine and Intelligence Identity map
- Created `doctrine/EXO_1_Canonical_Doctrine.md` -- EXO is newly introduced (no prior doctrine existed); canonical root authored from owner-established requirements recorded in EVO-foundation ADR 0019.
- Created `doctrine/MOC Intelligence Identity.md` -- relationship map across EVO/EXO/ECHO, referencing existing canonical documents (Echo_1..4, Echo_System_Spec, Echo_Production_Spec, EVOmind_Echo_Compiler_Architecture, Council_of_Echoes_Future_Spec) rather than duplicating them.
- ECHO doctrine itself was NOT recreated -- recovered and preserved; conflicts between recovered ECHO doctrine and EVO-foundation's current model-independent architecture are reported, not resolved, in EVO-foundation/EVO_ECHO_FOUNDATION_CONFLICTS.md.

## 2026-12-01 reconcile | Phase One doctrine, draft for owner review
- Added current-direction pages under `wiki/doctrine/` for identity, visual evolution, selective participation, the one Journal, knowledge reconciliation, dynamic knowledge bases, Smart Context storage names, the Curator role, application profiles, and the EVOmind aggregate-data exclusion. Historical doctrine files were not rewritten. Supersession is stated in the new pages.
- Added `wiki/reconciliation/phase-one/` (matrix, unresolved register, implementation sequence, mesh recovery notes). Those records are not doctrine and are not indexed.
- Did not append `wiki/doctrine/index.md` and did not copy the new pages into `wiki/source-materials/mirrors/doctrine/`. Both stay identical to the lsctech-wiki pin until a coordinated update.
- Cited, and did not adopt, the legacy mesh formula, the three vault implementations, the Smart-Context Curator, and the training-only journal runtime. Open items stay in the register.
