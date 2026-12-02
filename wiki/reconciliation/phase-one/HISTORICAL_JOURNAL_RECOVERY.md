---
title: "Historical journal recovery"
type: page
tags: ['evo', 'reconciliation', 'journal']
updated: 2026-12-01
---

# Historical journal recovery

The original purpose of `User Journal System.md` and `Work Journal System.md`
is recovered below and is not deleted. On 5:23 PM CT, 1 December 2026 the
owner approved this disposition: those two journals are superseded as separate
architectural components. Their page text is not rewritten and they are not
deleted. Their underlying functionality is preserved in the shared EVO Journal,
associated knowledge bases, Methods and Talents, and execution evidence.

The shared EVO Journal encompasses both understanding the individual and
learning about EVO's own behavior, reasoning, effectiveness, and professional
capabilities. Professional learning is no longer exclusively owned by the
historical Connect application. EVO authors its own Journal. The individual
may challenge, correct, contextualize, or request deletion of knowledge
without directly rewriting EVO's historical interpretation. The
individual-owned EVOmind Journal remains a separate component.

An earlier draft of this note said the two specs stay in force and are not
superseded. That draft is replaced by the disposition above. The comparison of
unique functions stays.

Pages below are quoted from this branch. Historical files were not edited.
They match `78149956df2989729ab373423c058274d93e2215` for these two specs.
Runtime evidence is legacy EVO `845047c3e8eb1dfa99729c08ae4335007b651244`.

The Intelligence Identity map previously grouped `User Journal System.md` with
the EVOmind Journal. That citation is corrected on the map so the EVOmind
Journal is not the User Journal. This note does not collapse the recovered
User Journal text into the EVOmind Journal.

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
| EVOmind Journal | The individual's own conversational and traditional journal. ECHO is curated from it. `MOC Intelligence Identity.md` no longer cites `User Journal System.md` as that journal. The User Journal page itself still describes an Alice-maintained layer. That page is historical architecture. |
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
neighbors. The approved disposition preserves them. It does not drop them.

- An Alice-maintained durable profile of this person is understanding of the
  individual. The owner placed that in the shared EVO Journal.
- Sources that are logs remain execution evidence. The User Journal page
  already refuses to store one-off and session-only noise as the memory itself.
- Write gates for repetition, stability, cross-session usefulness, and a
  correction that changes understanding stay as Journal write discipline on
  `EVO_Journal_Doctrine.md`, which already refuses schedule-filling entries.
- The individual may challenge, correct, contextualize, or request deletion.
  The individual does not directly rewrite EVO's historical interpretation.
  That replaces both "may not directly edit" and a replacement entry that
  drops the original, without deleting the historical page.
- A reasoning failure about how EVO worked is EVO's learning about its own
  reasoning. The owner placed that in the same shared Journal, not in a
  Connect-owned Work Journal.
- The purpose of understanding this person without an opaque or user-edited
  blob is the Journal EVO authors.

The owner also named associated knowledge bases, Methods, and Talents as
places where underlying functionality is preserved. This note does not assign
a preference, a tone cue, or a behavior signal to a particular base, Method,
or Talent. The owner did not make that assignment.

The EVOmind Journal stays the individual's own journal. It is not the
destination for the User Journal's Alice-maintained profile.

The original unique list, kept so it is not lost from this recovery:

- Preferences, recurring goals, stable patterns, communication style, friction
  points, tone cues, and behavior signals.
- Sources: EVOtraining logs, EVOmind logs and journal entries, EVOlearn
  history, and selective Connect. Logs among those sources stay execution
  evidence. The interpreted observations are Journal material, as the owner
  placed understanding of the individual in the shared Journal.
- Write gates: repetition, stability, cross-session usefulness, a correction
  that changes understanding; refusal of one-off moments, temporary mood,
  low-signal notes, and session-only context.
- The historical control was view, delete, and challenge, with no direct edit,
  and a new or replacement entry whose reasoning failure went to the Work
  Journal. Current doctrine keeps challenge, correction, context, and a
  request to delete, and keeps the original interpretation. It does not keep a
  separate Work Journal as the outlet.

Overlap with `Alice Journal System.md` remains: both refuse one-off noise, and
both keep a correction from deleting the underlying evidence. That overlap
does not make the historical User Journal page the EVOmind Journal.

## Work Journal against those neighbors

Functions on the Work Journal page. The approved disposition preserves them
in the shared EVO Journal as EVO's learning about its own behavior, reasoning,
effectiveness, and professional capabilities. Professional learning is not
exclusively owned by Connect.

- Workflow patterns, agent behavior, prompt and issue structure, execution
  failures, reusable heuristics, and reasoning mistakes. The interpreted
  lesson is Journal material. Raw logs stay execution evidence, which is what
  the historical page already refused to copy without interpretation.
- Sources named on the page: Connect execution logs, task outcomes, GitHub
  issue and PR patterns, external agent observations, and corrections of an
  incorrect inference. This note does not invent a new store for each source.
- Write gates for repeatable workflows, repeated agent success or failure, a
  reasoning flaw worth remembering, and a reusable heuristic, plus the refusal
  of single-run noise, raw logs without interpretation, and vague lessons.
- Other applications may still benefit. Connect is not the exclusive owner of
  how those lessons are formed.

The owner named associated knowledge bases, Methods, and Talents as additional
preservation destinations. A heuristic is not automatically a Method or a
Talent. This note does not promote one. The EVOmind Journal is not the
destination for this work-learning.

## What this note does not do

It does not edit the historical pages. It does not delete them. It does not
assign a field to a named knowledge base, Method, or Talent beyond the
destinations the owner named. It does not choose a schema.

