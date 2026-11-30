---
title: MOC Intelligence Identity
type: concept
tags: ["EVO","EXO","ECHO","doctrine"]
sources: ["EVO-foundation/docs/adr/0019-evo-exo-echo-identity-doctrine.md"]
updated: 2026-11-30
---

# MOC Intelligence Identity

## Purpose

Navigation and relationship map for the three intelligence identity classes EVO OS
hosts: **EVO**, **EXO**, and **ECHO**. This document does not restate any of the
three classes' own canonical doctrine — it exists to show how they relate, and to
point to the document that actually defines each one, so that relationship is
recorded once rather than re-derived (or silently diverged on) every time a future
round touches more than one of them.

## The three classes, each defined elsewhere

- **EVO** — the one persistent personal intelligence per individual. Canonical
  decision record: `EVO-foundation/docs/adr/0019-evo-exo-echo-identity-doctrine.md`
  §EVO. Always local inference. Shared identity and cumulative personal knowledge
  across every EVO application the individual uses. Evolves with the individual.
  Oversees authorized EXOs.
- **EXO** — a specialized intelligence created within EVO OS, newly introduced
  (no prior doctrine existed before `EXO_1_Canonical_Doctrine.md`, the canonical
  root for this class). Not a peer of EVO; overseen by it. Restricted
  knowledge/execution scope enforced by the harness. The only class permitted
  explicitly-authorized external inference. Permanent orb/blob form, no
  character evolution.
- **ECHO** — an authorized legacy derived from a specific individual's EVO
  ("Alice acts. Echo reflects."). **Pre-existing, established doctrine** — this
  round recovered and preserved it rather than redesigning it. Canonical roots:
  `Echo_1_Canonical_Philosophy.md` (definition/philosophy), `Echo_2_Architecture.md`
  and `Echo_Deep_Architecture_Spec.md` (architecture), `Echo_3_Security_Activation.md`
  (recipient registration, encryption, and the recovered activation sequence —
  inactivity → eligibility → recipient request → source challenge → grace period
  → unlock; "inactivity does not unlock Echo" alone), `Echo_4_UX_Hall.md` (Hall of
  Echoes), `Council_of_Echoes_Future_Spec.md` (Council of Echoes, itself a future
  spec), `EVOmind_Echo_Compiler_Architecture.md` (how an ECHO is compiled from its
  source EVO), and `Echo_System_Spec.md`/`Echo_Production_Spec.md`. New
  supplemental requirements (visual inheritance, no evolution, action-prop
  animation restriction, no execution/new-knowledge/cross-identity-communication)
  are recorded in `EVO-foundation/docs/adr/0019-evo-exo-echo-identity-doctrine.md`'s
  updated ECHO section as additions to, never replacements of, the documents above.
  **Several points of tension between this recovered doctrine and the owner's own
  recent phrasing, and between it and the current model-independent foundation
  architecture, are reported — not resolved — in
  `EVO-foundation/EVO_ECHO_FOUNDATION_CONFLICTS.md`**: the acronym expansion given
  in recent instruction does not match the recovered files; the doctrine's own
  "one Echo, many recipient-scoped variants" framing differs in vocabulary from
  "multiple ECHOs"; a distinct "loss of cognitive function" activation trigger
  (beyond inactivity) was not located in the files read; and the recovered
  architecture specifies a named model vendor plus a per-person training step,
  in tension with the foundation's model-independent, non-training design.

## Why ECHO belongs to EVOmind specifically

ECHO is produced from the individual's conversational and traditional journals —
reflective material EVOmind houses, distinct from the operational logs other EVO
applications generate. This is *why* EVOmind is ECHO's home application, not an
arbitrary assignment: EVOmind is where the reflective depth an ECHO needs to be
curated from actually lives. See `EVOmind_Canonical_Definition.md` and
`EVOmind_Echo_Compiler_Architecture.md`.

**This reflective material is the user-owned EVOmind Journal — not the same
system as the system-wide, cross-application EVO Journal.** The EVO Journal
(`EVO-foundation/docs/adr/0003-shared-journal-contracts.md`; `IdNamespace.journal`
in code) is EVO's own cumulative knowledge store, user-keyed and contributed to by
every EVO application. The EVOmind Journal is a distinct, EVOmind-specific
conversational/traditional journaling feature (`User Journal System.md`,
`Journal Entry Schema.md`, and the conversational-journaling specification). ECHO
draws on the latter. The two systems are not interchangeable, and no document in
this wiki or in `EVO-foundation` should conflate them.

## Relationships between the three classes

- **EVO ↔ EXO**: oversight, not peerage. EVO creates and governs EXOs; an EXO never
  acts as an independent party the user deals with unsupervised.
- **EVO ↔ ECHO**: derivation, not peerage. An ECHO is derived *from* a specific
  EVO's curated material at a point in time — it does not continue to be that EVO,
  does not communicate with it, and does not receive anything further from it
  after derivation (see the ECHO communication barrier, ADR 0019).
- **EXO ↔ ECHO**: no relationship. Neither communicates with the other, by the
  same communication barrier that isolates ECHO from every other identity
  (EVO, EXO, or another ECHO).
- **Visual architecture**: EVO's evolving form, EXO's permanent orb/blob form, and
  ECHO's frozen final form are intended to share one deterministic,
  capability-aware animation architecture — recorded as a future product
  requirement only (ADR 0019), not designed or implemented anywhere yet.

## Shared architectural foundation

All three classes operate through the **same harness** — the same identity
architecture, governance primitives, and deterministic operational guarantees —
with different capability boundaries layered on top, never three separate
mechanisms. See `EVO-foundation/EVO_INTELLIGENCE_HARNESS_DOCTRINE.md` (model-
independent intelligence identity; model replacement must not replace identity,
invalidate acquired Talents, or expand execution authority) and
`EVO-foundation/EVO_PERMANENT_CONTEXT_AND_NAVIGATION_DOCTRINE.md` (the three
permanently resident context components — Soul, Personality, Navigation — every
one of the three classes carries, each within its own boundary; Soul's EVO-specific
content includes protecting the user from inappropriate EXO actions, the
concrete mechanism behind this document's own "EVO oversees authorized EXOs"
relationship above). Both are canonical doctrine, not implementation records —
no code implements either document yet.

## What this document does not do

It does not redefine, weaken, or supersede any existing ECHO doctrine. It does not
design the EXO harness-enforcement mechanism, the external-inference authorization
flow for EXO, or the shared animation architecture. It is a map, not a
specification.
