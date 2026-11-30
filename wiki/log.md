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
