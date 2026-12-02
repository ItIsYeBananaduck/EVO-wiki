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
The original EVO-foundation assessment baseline is
`90fe93ea90ae83247e5f3449807e14581a6cd355`. Foundation `main` has since moved
to `ff6be4a6db75195e22fbf114fb633c8aa43d2fcf`. This wiki does not modify
foundation and does not assess that commit.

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
5. **Name the logical stores in contracts** without renaming `EVOVault` or
   migrating data. Decision 26B: Vault is credentials, Context Vault is
   original turns, Context Archive is compressed conversational context,
   Knowledge Archive is archived structured knowledge, and Execution Storage
   is outputs, manifests, and evidence
   (`wiki/doctrine/Smart_Context_Storage_Boundaries.md`). Physical layout stays
   engineering. The Context Archive database remains local.
6. **Evidence governance after the formula is approved.** The owner is leaning
   toward `base × relevance × availability` and has not approved it. Do not
   declare it canonical. Do not copy the recovered authority table in as an
   approved constant, and do not make that table adaptive. Do not preserve the
   relevance-count lock. The engine must be testable without a language model,
   and deterministic weighting must not require inference. Categorical policies
   stay separate from numeric blends until each recovered constraint is
   reviewed. EVOmind's exclusion of aggregate user data is approved and is a
   filter, not a coefficient. Clarification 2: EVOtraining GU and GT do not
   extend to EVOmind, and no shared aggregate pool is inferred. Do not add an
   EVOmind evidence source to import that programming aggregate.
7. **Shared harness, different boundaries.** EVO, EXO, ECHO, and EVE share one
   harness. Do not give EVE EVO's capabilities, knowledge, or deployment, and
   do not weaken ECHO. No EVE visual form is specified.

## Later application enhancements

These consume the contracts above. They are not required for the contracts to
be written.

- Visual modes (static, including a permanent orb; collaborative as the
  default while understanding is narrow; autonomous only after opt-in),
  lineage, anatomical continuity, and avatar reset that does not reset
  intelligence. No readiness threshold until there is research. Not a reward.
- Journal experience: read, read aloud, discuss, correct, add context, confirm,
  morning delivery of an entry that already exists, access from every
  application. `User Journal System.md` and `Work Journal System.md` are
  historical. Their functions are preserved in the shared Journal, associated
  knowledge bases, Methods and Talents, and execution evidence. See
  `HISTORICAL_JOURNAL_RECOVERY.md`.
- Curator behavior stays topic compression and Archive maintenance, with a
  possible extension to Journal and knowledge bases where reliability permits.
  `curator.js` and `distiller.js` are evidence, not the selected
  implementation. Model and concurrency wait on technical evaluation.
- Dynamic knowledge bases in use, including EVOlearn learning, research, and
  temporary bases, and reversible lifecycle transitions inside an authorized
  retention policy. Permanent deletion stays authorized.
- Per-application intelligence profiles that attach domain constraints to the
  one EVO. EVOlearn's existing template-selection thresholds stay in
  `wiki/doctrine/Simple Template Weighting + Exploration.md` and are not copied
  into other apps.
- Therapy Mode as restricted asymmetric bidirectional communication in an
  authorized local session. The one-way requirement is superseded. Still not a
  clinical actor. Still not authorized as a runtime. Effectiveness of
  prediction and regulation assessment stays research.
- Future EVOconnect EVO-to-EVO presence, avatar visibility, and smart-glasses
  overlays. Permission-controlled, and not dependencies of the initial
  applications.
- Collective learning for applications other than EVOmind's behavioral
  understanding is an engineering choice. Fly.io is not required. The
  weighting engine does not depend on LoRA. EVOmind still excludes aggregate
  user data.

## Decision 27 — next native slice, direction only

Approved on 2 December 2026 as the next implementation milestone, in direction
only. This page does not authorize implementation. The foundation technical
impact assessment is not in this wiki and was not modified.

The intended slice is a native SwiftUI EVOtraining application, a shared
EVOTrainingCore application-specific integration boundary, a minimal typed
personal fitness profile, the existing validated deterministic nutrition App
Talent, and the existing foundation identity, persistence, execution, and
evidence guarantees. It is meant to show local identity recovery, typed
personal knowledge, nutrition Talent execution from that knowledge, results
and evidence across restarts, a corrected profile changing the next
calculation, and offline operation without generative inference or cloud
dependencies. The nutrition calculation engine is not rebuilt.

Hive, multi-cloud storage, full Smart Context, EVOLoRA Mesh, avatar
generation, professional accounts, Watch integration, and the complete EVO
Journal are not prerequisites for this slice. The foundation gaps listed above
stay real. They do not block this direction, and this direction does not
implement them.

## Explicitly out of this sequence

Package renames, database migrations, model downloads, new infrastructure,
implementation of Decision 27, and any change to legacy `EVO` or
`Smart-Context-System`.
