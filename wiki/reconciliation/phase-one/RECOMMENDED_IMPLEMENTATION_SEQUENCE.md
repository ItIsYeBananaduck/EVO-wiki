---
title: "Phase One recommended implementation sequence"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Recommended implementation sequence

Documentation order only. Nothing here authorizes runtime work. The foundation
impact assessment and the code-level EVOLoRA Mesh recovery are separate passes.
`EVO-foundation` was not modified.

Pinned product doctrine is the new Phase One pages in `wiki/doctrine/`.
Technical contracts stay in `EVO-foundation` at
`90fe93ea90ae83247e5f3449807e14581a6cd355` until that pass updates them.

## Immediate foundation requirements

These are contract gaps. Applications should not invent private versions of
them.

1. **Identity attribute, not a new identity.** Record a user-chosen display
   name on the one personal EVO. Do not create a second identity for a name.
   Keep Soul (LSC Tech) and Personality (user expression, no execution
   authority) as `wiki/doctrine/EVO_Permanent_Context_and_Navigation_Doctrine.md`
   already states. Do not rename packages that still say Alice.
2. **Journal contract beyond ADR 0003.** ADR 0003 already makes the Journal
   user-scoped and application-agnostic, and it says the Journal
   implementation is deferred. The missing contract is confirmation state,
   correction as a linked event, original versus correction versus current
   understanding, tentative use of unreviewed observations, and regeneration
   of prose from the structured record (ADR 0012's direction). Silence is not
   a confirmation bit.
3. **Reconciliation and knowledge identity.** ADR 0010 (queryable knowledge,
   no semantic-search dependency) and ADR 0012 (retain unique knowledge and
   corrections; no retention mechanism yet) are the base. Add, still as
   requirements rather than a schema: stable knowledge identity, explicit
   confirmation, typed dependency edges that Navigation can follow, propagation
   only of current understanding, and a hard exclusion of Methods, Talents,
   permissions, and execution records from silent reconciliation writes.
4. **Knowledge-base records.** Ownership, purpose, access boundary, provenance,
   retention policy, and the four lifecycle states (active, dormant, archived,
   retired). References across bases. Navigation must not widen access or
   execution authority. Personal, professional, client-specific, and
   organizational knowledge stay separated. No numeric relevance score.
5. **Name the three vault responsibilities in contracts** without renaming
   `EVOVault` or migrating data. Conversation-turn storage, disclosure of
   secrets, and execution-evidence / manifest storage are different jobs
   (`wiki/doctrine/Smart_Context_Storage_Boundaries.md`). U4 in the unresolved
   register decides later whether they split.
6. **Evidence governance, after U5.** Do not write the weighting contract
   until the owner answers U5. The wiki rule is two factors. The legacy mesh
   code is three factors, a static numeric table, a relevance counter that
   stays at zero, a weighted `blend`, and a `select` that returns the first
   candidate. None of those numbers is adopted here, and the formula is not
   made adaptive. The audit's keep-versus-LoRA split is input to that
   decision, not the decision. EVOmind's exclusion of aggregate user data is
   the Phase One direction and was not found in code; it is a filter, not a
   smaller coefficient (`wiki/doctrine/EVOmind_Aggregation_Exclusion.md`).
   Hold U2 and U3 before any EVOmind evidence source or any federation client
   is specified. Hold U6 before a Curator contract.
7. **Do not implement past an unresolved decision.** U1 (EVE on the personal
   harness) has to be answered before EVE is given Soul, Personality, or
   Navigation residency.

## Later application enhancements

These consume the contracts above. They are not required for the contracts to
be written.

- Visual modes (static, including a permanent orb; collaborative as the
  default while understanding is narrow; autonomous only after opt-in),
  lineage, anatomical continuity, and avatar reset that does not reset
  intelligence. No readiness threshold until there is research. Not a reward.
- Journal experience: read, read aloud, discuss, correct, add context, confirm,
  morning delivery of an entry that already exists, access from every
  application.
- Curator behavior, after U6. The HTTP compressor and Distiller in
  Smart-Context-System are evidence of an existing prototype, not the selected
  implementation. Archive maintenance stays the original job. Foreground
  performance wins.
- Dynamic knowledge bases in use, including EVOlearn learning, research, and
  temporary bases, and reversible lifecycle transitions inside an authorized
  retention policy. Permanent deletion stays authorized.
- Per-application intelligence profiles that attach domain constraints to the
  one EVO. EVOlearn's existing template-selection thresholds stay in
  `wiki/doctrine/Simple Template Weighting + Exploration.md` and are not copied
  into other apps.
- Therapy Mode as a local, session-scoped, one-way reporting aid. Still not a
  clinical actor. Still not authorized as an implementation by the hypothesis
  page.
- Future EVOconnect EVO-to-EVO presence, avatar visibility, and smart-glasses
  overlays. Permission-controlled, and not dependencies of the initial
  applications.
- Collective learning for applications other than EVOmind's behavioral
  understanding, only after U3 is decided. The on-device boundary for raw
  personal adapters stays either way.

## Explicitly out of this sequence

Package renames, database migrations, model downloads, new infrastructure, and
any change to legacy `EVO` or `Smart-Context-System`.
