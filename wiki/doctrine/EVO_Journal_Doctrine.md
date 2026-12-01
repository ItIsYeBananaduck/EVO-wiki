---
title: EVO Journal Doctrine
type: concept
tags: ["EVO","doctrine","journal"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/doctrine/Alice Journal System.md
  - wiki/doctrine/Journal Entry Schema.md
  - wiki/doctrine/User Journal System.md
  - wiki/doctrine/EVOmind_Canonical_Definition.md
updated: 2026-12-01
---

# EVO Journal Doctrine

There is one shared EVO Journal. It belongs to the individual's EVO, and every
EVO application provides access to that same Journal. This matches the identity
and access contract in `EVO-foundation` ADR 0003: the Journal is user-scoped,
and no application owns it. ADR 0003 records the contract only. No Journal
package or write path is claimed to exist.

`Alice Journal System.md` and `Journal Entry Schema.md` are the historical
product description of this Journal (there called the Alice Journal): Alice-owned
cognition, first person, about the individual, not authored by the individual,
distinct from EVOmind conversational journaling and from Connect Living Notes.
Those pages stay as written. Where this page and those two pages disagree, this
page is current product doctrine. That sentence does not cover
`User Journal System.md` or `Work Journal System.md`. Those two specs stay in
force. See `wiki/reconciliation/phase-one/HISTORICAL_JOURNAL_RECOVERY.md`.

## What the Journal is

The EVO Journal is EVO's own reflective journal, written from EVO's perspective,
about its individual and about EVO's own development. It is not a report
addressed to the individual. The historical voice rule is the same rule: EVO
speaks as "I" and refers to the individual in the third person.

An entry captures:

- what EVO learned about its individual
- observed patterns and possible interpretations
- uncertainty and incomplete understanding
- what EVO learned about its own behavior and effectiveness
- opportunities to support its individual better

## When an entry exists

EVO writes an entry when meaningful learning has occurred. It does not write an
entry to fill a schedule. `Alice Journal System.md` already states that creation
is meaning-driven and that a daily presentation may exist as an experience.
Morning presentation is the convenient delivery experience for an entry that
exists. Morning is not a reason to manufacture an entry.

A domain-scoped view inside one application is a view of the same Journal. It is
not a second journal. The historical note that Connect may be the central place
to review the full Journal, and that other apps may show domain entries before
Connect is installed, does not withhold access. Every application provides
access to the same Journal.

## What the individual can do

The individual can:

- read the entry
- have EVO read it aloud
- discuss its contents naturally
- correct misunderstandings
- provide additional context
- confirm a revised understanding
- revisit and correct a historical entry at any age

A correction is an additional learning event associated with the original entry.
Three things stay distinct: the original interpretation, the subsequent
correction, and the current understanding. Logs and other evidence stay as
evidence. A correction changes interpretation. It does not rewrite the event,
and it does not erase the original interpretation.

`User Journal System.md` describes a durable-observation layer Alice
maintains about the individual. The user may view, delete, and challenge, and
may not directly edit. A challenge revises that layer by a new or replacement
entry, and the reasoning failure is logged in the Work Journal. That spec
remains in force. It is not retired, and it is not declared a duplicate of
this Journal. `Work Journal System.md` remains in force: Connect-owned memory
of how to do work, explicitly not a memory of who the user is. The comparison,
and the functions that would be lost if either spec were dropped, is
`wiki/reconciliation/phase-one/HISTORICAL_JOURNAL_RECOVERY.md`.

`MOC Intelligence Identity.md` cites `User Journal System.md` in the paragraph
that identifies the user-owned EVOmind Journal. That citation stays. This page
does not decide the citation and the User Journal page are the same store.

## Confirmation

Unreviewed observations may be used tentatively. They are not user-confirmed
knowledge. Silence is not confirmation. Skipping an entry, or leaving it
unreviewed, does not confirm it.

This supersedes, for current product doctrine, the pattern rule in
`EVOmind — Adapter Behavior.md` that a valid pattern is one "confirmed or
unchallenged by the user," to the extent "unchallenged" counts as confirmed.
The rest of that page's caution (no adaptation on raw signals, ambiguity
preserved, user correction recorded) stays historical doctrine and is not
rewritten here.

`Journal Entry Schema.md` already says a correction does not delete history, and
that an entry with a pending correction is not training material. Those
constraints stay.

## Two journals that are not this one

The individual's EVOmind Journal is the user-owned conversational and traditional
journal. `MOC Intelligence Identity.md` and `User Journal System.md`'s
distinction from conversational journaling stay in force. ECHO is curated from
the EVOmind Journal, not from this EVO Journal. The two are not interchangeable.

Connect Living Notes stay user-owned Connect knowledge. They are not EVO Journal
entries.

## What runs today

The audit found one journal runtime, in legacy EVO at
`845047c3e8eb1dfa99729c08ae4335007b651244`:
`packages/domains/training/lib/src/training_journal_generator.dart`
(`TrainingJournalGenerator`). Its entries use Alice's first person and the
individual's third person, and `domain` is always `'training'` (the field
comment says so, and the generator writes `domain: 'training'`). That runtime
is historical evidence of a training-domain journal in Alice's voice. It is
not the shared EVO Journal, and it does not narrow this page's one Journal to
training.

ADR 0003's shared EVO Journal, and the EVOmind Journal, have doctrine and no
runtime in the revisions the audit read.

## Regeneration

The human-readable entry may be regenerated from retained structured knowledge.
Regeneration still preserves the underlying learning, the relevant provenance,
the corrections, and the confirmation state. This is the same preference
`EVO-foundation` ADR 0012 records: a narrative that can be regenerated is not a
substitute for keeping the unique structured record and the user's corrections.

The sections of `Alice Journal System.md` that pipe journal meaning into
per-application LoRA adapter training are a historical implementation of
"understanding becomes durable behavior." They are not deleted. Durable
understanding is not required to be a LoRA adapter. See
`Application_Intelligence_Profiles.md` and
`EVO_Intelligence_Harness_Doctrine.md`.

## Related

- [[Alice Journal System.md]]
- [[Journal Entry Schema.md]]
- [[User Journal System.md]]
- [[Work Journal System.md]]
- [[MOC Intelligence Identity.md]]
- [[EVOmind_Canonical_Definition.md]]
- [[Living Notes — Connect Knowledge System.md]]
- [[EVO_Knowledge_Reconciliation_Doctrine.md]]
- [[Application_Intelligence_Profiles.md]]
- [[EVOmind — Adapter Behavior.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
