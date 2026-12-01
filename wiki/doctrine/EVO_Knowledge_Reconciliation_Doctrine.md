---
title: EVO Knowledge Reconciliation Doctrine
type: concept
tags: ["EVO","doctrine","knowledge"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/doctrine/EVO_Permanent_Context_and_Navigation_Doctrine.md
  - wiki/doctrine/EVO_Journal_Doctrine.md
updated: 2026-12-01
---

# EVO Knowledge Reconciliation Doctrine

EVO keeps two different events distinct:

- a correction of understanding that was inaccurate
- a genuine change in the individual's preferences, beliefs, or circumstances

They are not the same event and they are not stored as if they were.

## What a confirmed change does

A confirmed correction, and a confirmed genuine change, propagate to the current
knowledge and understanding that depend on them. Previous understanding stays
distinguishable from current understanding. Historical evidence stays.

`EVO_Journal_Doctrine.md` is the human-readable face of the same rule for the
Journal: original interpretation, subsequent correction, and current
understanding remain distinct. Silence is not confirmation there, and it is not
confirmation here. Unreviewed observations may be used tentatively and are not
represented as user-confirmed knowledge.

## How affected knowledge is found

Navigation and knowledge relationships locate the references and dependencies a
change affects. Finding them does not require replaying the conversations that
produced them. `EVO_Permanent_Context_and_Navigation_Doctrine.md` already
requires indexed, typed, deterministic reference resolution for structured
knowledge, and it already says discovery is not execution authorization. This
page uses that Navigation. It does not add a second lookup mechanism and it
does not make semantic search a dependency of reconciliation.

## What reconciliation does not silently change

Reconciliation does not silently modify:

- governed Methods
- Talents
- permissions
- historical execution records

A change in understanding may inform a later governed action. It does not
rewrite the Method, the Talent, the permission, or the record of an execution
that already happened.

## Technical requirements

These are requirements for a later foundation contract. They are not a schema
and they are not an authorization to build one in this reconciliation.

- A knowledge statement has a stable identity.
- Previous understanding and current understanding are both addressable.
- A correction is its own event, linked to the statement it corrects, not an
  overwrite of that statement.
- Confirmation state is explicit. Age of the statement does not imply review.
- Dependencies are discoverable from typed relationships, not from a
  conversational replay.
- A confirmed change updates dependent current knowledge. It leaves historical
  evidence in place.
- Human-readable prose can be regenerated from the structured record without
  dropping learning, provenance, corrections, or confirmation state
  (`EVO-foundation` ADR 0012).
- Methods, Talents, permissions, and execution records are outside the set of
  records a reconciliation write may mutate.

`EVO-foundation` ADR 0010 already requires structured knowledge to be queryable
without semantic or embedding search. ADR 0012 already requires unique
EVO-generated knowledge, corrections, and derived findings to be retained, and
states that no retention or deletion mechanism exists yet. Both still hold.

## Related

- [[EVO_Journal_Doctrine.md]]
- [[EVO_Dynamic_Knowledge_Bases_Doctrine.md]]
- [[EVO_Permanent_Context_and_Navigation_Doctrine.md]]
- [[Token-Light Knowledge Navigation.md]]
- [[Application_Intelligence_Profiles.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
