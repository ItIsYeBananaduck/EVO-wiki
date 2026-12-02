---
title: "Coordinated mirror update, not performed"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Coordinated mirror update

Not performed. `lsctech-wiki` was not modified. Nothing was copied into
`wiki/source-materials/mirrors/doctrine/`.

lsctech-wiki pin: `5b033f9877c336b5087eb176a7b420fbbbd6b69c`. Its EVO submodule
is `b05aae9ed043c9f89150b76923b450dcf62c0361`, which is before the EXO, harness,
EVE-map, and Therapy Mode commits already on this wiki.

## What a later coordinated update would have to change

1. `lsctech-wiki` doctrine index, the file that corresponds to
   `wiki/doctrine/index.md`. Append the same `current` rows, including
   `EVO_OS_Resource_Coordination_Doctrine.md`, and the same Authority section,
   including the 5:23 PM CT journal supersession. Do not rewrite existing
   rows. Existing cells for file, topic, source_path, last_checked, and status
   stay as they are.
2. The Phase One pages under `wiki/doctrine/` have no source file in
   lsctech-wiki and no twin in `wiki/source-materials/mirrors/doctrine/`.
   That now includes `EVO_OS_Resource_Coordination_Doctrine.md`.
   Copying them into the mirror would invent a source. A coordinated update
   has to decide that they are EVO-wiki-native pages with no mirror source, or
   it has to author real sources first. Until that decision, they stay out of
   the mirror. Not performed.
3. Historical pages that were not edited need no mirror edit. That includes
   `Alice Identity Doctrine.md`, `Alice-Evolution-Spec.md`,
   `EVOmind — Adapter Behavior.md`, `User Journal System.md`, and
   `Work Journal System.md`, and their twins under
   `wiki/source-materials/mirrors/doctrine/`.
4. Pages this branch edited that already exist only on EVO-wiki after the
   submodule pin (the Intelligence Identity map, harness, permanent context,
   EXO, Echo visual supplement, Therapy Mode, sovereignty) are not in the
   submodule tree as those files. A coordinated update would add or refresh
   them in lsctech-wiki from this wiki. It would still not invent mirror
   sources for them.
5. `wiki/log.md` has append-only entries after the submodule pin. A coordinated
   update can append the same entries. It should not rewrite older log lines.
6. Later still, and not performed: append `EVO_Hive_Continuity_Doctrine.md` as
   a current row, and carry Decision 26B's canonical storage names and
   Decision 24's corrected U, GU, GT, and T meanings. Do not copy those pages
   into `wiki/source-materials/mirrors/doctrine/`. Do not rewrite historical
   mesh or vault pages in the mirror to rename Adaptive Rest, T, or Vault.

`wiki/doctrine/index.md` in this PR now diverges from the lsctech-wiki pin on
purpose: the owner asked for the authority distinction in this pull request,
and asked that the mirror copy wait.
