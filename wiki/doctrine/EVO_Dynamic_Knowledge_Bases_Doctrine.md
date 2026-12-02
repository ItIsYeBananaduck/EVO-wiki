---
title: EVO Dynamic Knowledge Bases Doctrine
type: concept
tags: ["EVO","doctrine","knowledge"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/doctrine/Living Notes — Connect Knowledge System.md
  - wiki/doctrine/Token-Light Knowledge Navigation.md
updated: 2026-12-01
---

# EVO Dynamic Knowledge Bases Doctrine

Dynamic knowledge-base creation is a foundation capability. As EVO discovers a
relevant area of the individual's life, it may establish a knowledge domain for
that area.

EVOlearn extends that capability with knowledge bases dedicated to learning,
research, and temporary study. `Living Notes — Connect Knowledge System.md`
already names "temporary Learn memory" as part of the cognition layer. This page
does not invent that memory's schema. Living Notes themselves stay Connect-owned,
user-approved knowledge objects. They are not silently created, and they are not
the general knowledge-base mechanism.

## Lifecycle

A knowledge base has one of these states:

- Active
- Dormant
- Archived
- Retired

Relevance considers meaningful use, dependencies, uniqueness, the effort
required to reconstruct the knowledge, the individual's intention, and the
retention preference that applies. This page sets no numeric score for those
considerations.

Routine background inspection does not, by itself, count as use and does not
extend relevance.

Reversible transitions among these states may be automated inside an authorized
retention policy. Permanent deletion requires explicit authorization, or a
retention rule the individual has already authorized that covers that deletion.

Archived structured knowledge is the Knowledge Archive. It is not the Context
Archive. The Context Archive is compressed conversational context
(`Smart_Context_Storage_Boundaries.md`). Extracting knowledge does not make
the original conversation disposable. Preservation is the default. Permanent
deletion still requires explicit authorization, including a deletion policy
the individual has configured. Retention, residency, and whether a record
participates in the current inference stay three different questions.

## Ownership and relationships

A knowledge base carries explicit ownership, purpose, access boundaries,
provenance, and a retention policy.

Application, personal, professional, and temporary domains are all allowed.
Related knowledge is not isolated merely because it was created in different
applications. Personal knowledge, professional knowledge, client-specific
information, and organizational information stay separated from each other.
Separation is an access boundary, not an excuse to duplicate the same fact into
every domain.

EVO may relate separate knowledge bases when that relationship is useful and
authorized. Prefer a reference over a copy.

Navigation and knowledge relationships never grant access or execution
authority. Finding a record is not permission to read a record the caller may
not read, and it is not permission to run a Method or Talent.
`EVO_Permanent_Context_and_Navigation_Doctrine.md` already says discovery is not
execution authorization. This page extends that rule to access.

## Two layers inside a domain

Domain knowledge and EVO's understanding of the individual's relationship to
that domain are different records. A change in the individual's relationship
does not rewrite the domain knowledge. A correction of domain knowledge does not
pretend the individual's relationship changed. `EVO_Knowledge_Reconciliation_Doctrine.md`
is how either kind of change is reconciled.

## Querying

Structured knowledge stays directly queryable without semantic search.
`EVO-foundation` ADR 0010 is the technical statement of that requirement, and it
records that the query system is not implemented. `Token-Light Knowledge Navigation.md`
already says navigation precedes search. Semantic retrieval may still exist for
conversational material. It is not the way a structured knowledge base is
addressed.

## Related

- [[EVO_Knowledge_Reconciliation_Doctrine.md]]
- [[Smart_Context_Storage_Boundaries.md]]
- [[Living Notes — Connect Knowledge System.md]]
- [[Token-Light Knowledge Navigation.md]]
- [[EVO_Permanent_Context_and_Navigation_Doctrine.md]]
- [[EVOlearn - System Map.md]]
- [[EVO_Journal_Doctrine.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
