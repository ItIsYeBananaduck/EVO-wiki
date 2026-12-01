---
title: "Historical journal recovery"
type: page
tags: ['evo', 'reconciliation', 'journal']
updated: 2026-12-01
---

# Historical journal recovery

`User Journal System.md` and `Work Journal System.md` stay in force. They are
not superseded and they are not retired. An earlier draft of
`EVO_Journal_Doctrine.md` treated a peer User Journal, and a replacement entry
that drops the original, as superseded. That disposition is withdrawn. It is
not a decision.

Pages below are quoted from this branch. Historical files were not edited.
They match `78149956df2989729ab373423c058274d93e2215` for these two specs.
Runtime evidence is legacy EVO `845047c3e8eb1dfa99729c08ae4335007b651244`.

`MOC Intelligence Identity.md` groups `User Journal System.md` with the
user-owned EVOmind Journal. This note does not collapse that citation into the
page's own text, and it does not collapse the page into the EVO Journal.

## User Journal System, as written

`wiki/doctrine/User Journal System.md`.

Purpose: the user-specific memory layer Alice maintains about an individual.

Scope: durable observations. Preferences, recurring goals, stable patterns,
communication style, friction points, tone cues, behavior signals.

Allowed sources: EVOtraining logs, EVOmind logs and journal entries, EVOlearn
interaction history, selective Connect interactions.

Write when a pattern repeats, an observation appears stable, the information is
useful across sessions, or a correction materially changes understanding of the
user.

Do not write one-off moments, temporary mood states, low-signal observations,
or session-only context with no durable value.

The user may view, delete, and challenge entries. The user may not directly
edit entries.

When an entry is challenged, the journal is revised through a new or
replacement entry. The old understanding is not manually rewritten by the user.
The reasoning failure is logged separately in the Work Journal.

Principle: help Alice understand this user over time without an opaque or
user-edited blob.

The page does not use the words "EVO Journal."

## Work Journal System, as written

`wiki/doctrine/Work Journal System.md`.

Purpose: the work-knowledge memory layer governed by Connect.

Scope: what Alice learns about doing work better. Productive workflow patterns,
agent behavior observations, prompt and issue structure lessons, execution
failures, reusable heuristics, reasoning mistakes and corrections.

Allowed sources: Connect execution logs, task outcomes, GitHub issue and PR
patterns, external agent observations, user correction events when Alice
inferred incorrectly.

Write when a workflow pattern appears useful and repeatable, an agent
repeatedly succeeds or fails under similar conditions, a correction reveals a
reasoning flaw worth remembering, or a task outcome suggests a reusable
heuristic.

Do not write noise from a single inconclusive run, raw logs copied without
interpretation, or lessons too vague to reuse.

Connect owns it because Connect is the execution and observation layer. Other
apps may benefit. Connect governs how lessons are formed, refined, and promoted.

Principle: how Alice learns to work better, not who the user is.

## What each neighbor already is

| Neighbor | What it is, on the pages that define it |
|---|---|
| Shared EVO Journal | EVO's reflective first-person journal. One user-scoped journal, ADR 0003. What EVO learned about the individual and about EVO's own behavior. Original interpretation, correction, and current understanding stay distinct. `EVO_Journal_Doctrine.md`, `Alice Journal System.md`. |
| EVOmind Journal | The individual's own conversational and traditional journal. ECHO is curated from it. `MOC Intelligence Identity.md`. The MOC cites `User Journal System.md` in that paragraph. The User Journal page itself describes an Alice-maintained layer the user cannot directly edit. |
| Personal knowledge bases | The individual's knowledge, lifecycle, and access boundary. `EVO_Dynamic_Knowledge_Bases_Doctrine.md`. Not a journal of observations Alice keeps about the person. |
| Professional knowledge bases | Professional and client-specific knowledge, separated from personal knowledge. Not Connect's work-learning journal. |
| Methods and Talents | Authorized capabilities. Navigation and reconciliation must not silently rewrite them. |
| Execution records and evidence | What happened: logs, step outputs, manifests. Evidence. Not an interpretation, and not a reusable heuristic. |

The only journal runtime found is `TrainingJournalGenerator`
(`packages/domains/training/lib/src/training_journal_generator.dart`). Domain
is always `training`. Alice's first person. It is not the EVOmind Journal and
it is not the Work Journal. ADR 0003 and the EVOmind Journal have no runtime
in the revisions read.

## User Journal against those neighbors

Functions that are on the User Journal page and are not the same object as the
neighbors. Losing the spec would lose these, even if a neighbor keeps a
similar sentence:

- An Alice-maintained durable profile of this person: preferences, recurring
  goals, stable patterns, communication style, friction points, tone cues, and
  behavior signals, as a memory layer rather than a reflective essay.
- Sources that explicitly cross EVOtraining logs, EVOmind logs and journal
  entries, EVOlearn history, and selective Connect. The shared EVO Journal does
  not list that source set. The EVOmind Journal does not list it either.
- Write gates tied to repetition, stability, cross-session usefulness, and a
  correction that changes understanding of the user, plus the matching refusal
  of one-off moments, temporary mood, low-signal notes, and session-only context.
- User authority limited to view, delete, and challenge, with a prohibition on
  direct edit. The shared EVO Journal lets the individual correct and add
  context and requires the original interpretation to remain. Those are not the
  same control. The EVOmind Journal is the individual's own journal.
- Challenge handling that revises by a new or replacement entry, does not let
  the user manually rewrite the old understanding, and sends the reasoning
  failure to the Work Journal. The shared Journal's rule that original
  interpretation stays distinct is a different rule. This note does not replace
  either rule with the other.
- The stated purpose: understand this user without an opaque or user-edited blob.

The MOC's citation is a real map, and the page's purpose is a different
description. Both stay. This round does not decide they are one store.

Overlap that is not identity: `Alice Journal System.md` also refuses one-off
noise and temporary context, and it records corrections without deleting logs.
That overlap does not make the User Journal a duplicate of the Alice Journal.
The Alice Journal is reflective cognition, including what Alice learned about
her own effectiveness. The User Journal is the durable observation layer about
the user, and it points reasoning failures at the Work Journal.

Personal knowledge bases would not keep the write gates, the no-direct-edit
rule, the challenge-to-Work-Journal link, or the "Alice maintains this" voice.
Methods and Talents would turn observations into authorized capabilities.
Execution records would keep the logs the User Journal is not supposed to be.

## Work Journal against those neighbors

Functions that would be lost if this spec were retired:

- A Connect-owned memory of how to do work, explicitly not a memory of who the
  user is.
- The subject list: workflow patterns, agent behavior, prompt and issue
  structure, execution failures, reusable heuristics, reasoning mistakes and
  corrections.
- Sources the other journals do not name: Connect execution logs, task
  outcomes, GitHub issue and PR patterns, external agent observations, and user
  corrections of an incorrect inference.
- Write gates for repeatable workflows, repeated agent success or failure,
  a reasoning flaw worth remembering, and a reusable heuristic, plus the
  refusal of single-run noise, raw logs without interpretation, and vague lessons.
- Connect's ownership of formation, refinement, and promotion, with other apps
  allowed to benefit without owning the journal.
- The User Journal's outlet for a reasoning failure. That link exists only if
  the Work Journal exists as specified.

The shared EVO Journal includes "what EVO learned about its own behavior and
effectiveness." That sentence is about the personal intelligence's reflection.
It does not give Connect ownership, GitHub and agent-observation sources, or
the separation from "who the user is." Folding the Work Journal into the EVO
Journal would drop those.

The EVOmind Journal is the individual's reflective material. It is not work
heuristics. Personal and professional knowledge bases are domain knowledge, not
lessons about agent failure. Methods and Talents are capabilities; a heuristic
is not a Method until something else authorizes that promotion, and this spec
does not do so. Execution records are the raw logs this page says not to copy
without interpretation. The interpreted, reusable layer above those logs is the
Work Journal.

## What this note does not do

It does not merge the two specs into the EVO Journal or into knowledge bases.
It does not change the MOC paragraph. It does not mark either file superseded
in `wiki/doctrine/index.md`. It does not choose a schema.
