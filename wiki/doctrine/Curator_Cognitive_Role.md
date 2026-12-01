---
title: Curator Cognitive Role
type: concept
tags: ["EVO","doctrine","curator","smart-context"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/doctrine/Smart_Context_Storage_Boundaries.md
updated: 2026-12-01
---

# Curator Cognitive Role

No canonical Curator doctrine page existed in this wiki before this one. The
role below is the owner-approved original conception, preserved, plus the
maintenance work that conception may also cover. It is not a claim that a
Curator runtime exists.

## Original responsibility

The Curator was conceived as a separate local model that can work at the same
time as the primary EVO, compressing topics and maintaining the Archive
(`Smart_Context_Storage_Boundaries.md`). That responsibility is preserved.

## What else it may do

Where capability and reliability allow, the same role may maintain, reconcile,
and organize the EVO Journal and knowledge bases. Journal rules
(`EVO_Journal_Doctrine.md`) and knowledge-reconciliation rules
(`EVO_Knowledge_Reconciliation_Doctrine.md`) still govern that work. The Curator
does not gain a private exception to confirmation state, to the ban on silent
edits of Methods, Talents, permissions, and execution records, or to retention
authorization.

## What the Curator is

The Curator is an internal cognitive role. It is not a fifth intelligence class
and it is not a separate persistent identity beside EVO, EXO, ECHO, and EVE.

Its implementation may be deterministic operations, a specialized local model,
or scheduled inference on the primary model. Which of those is suitable is a
validation question. This page does not select one, and it does not select a
model.

Background maintenance respects foreground performance and the device's
resource limits. It does not extend knowledge-base relevance merely by
inspecting it (`EVO_Dynamic_Knowledge_Bases_Doctrine.md`).

## What code exists, and what it is not

The audit found a Curator only in `ItIsYeBananaduck/Smart-Context-System`
`b9692ebe0c63865cd2a72e18528dcd7ef00acdf8`:

- `packages/smart-context-daemon/src/curator.js` — an HTTP compressor
  (`OpenAICompatibleProvider` calls `fetch`). If the provider chain is
  exhausted, `fallbackCuration` keeps at most 800 characters of the segment
  (`maxChars = 800`). That 800 is the fallback in that file. This page does
  not adopt it as a product limit.
- `packages/smart-context-daemon/src/distiller.js` — `Distiller` reads
  checkpoints and vault segments into a `knowledge_store`. Its confidence
  numbers stay in that file. They are not doctrine.

A code search of legacy EVO at `845047c3e8eb1dfa99729c08ae4335007b651244` did
not find a Curator call. The only hits were unrelated text. Legacy EVO does
not call this Curator.

No wiki Curator page existed before this one. The marketing test records
(`wiki/marketing/smart-context-test-record.md`,
`wiki/marketing/smart-context-test-record-2026-08-21-first-trial.md`) describe
a cloud-model trial. They are not doctrine.

The owner conception preserved above is a local role. The code that exists is
an HTTP compressor in another repository. Which of those a later contract
starts from is unresolved
(`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md`). This page
does not pick a model or a transport.

## Related

- [[Smart_Context_Storage_Boundaries.md]]
- [[EVO_Journal_Doctrine.md]]
- [[EVO_Knowledge_Reconciliation_Doctrine.md]]
- [[EVO_Dynamic_Knowledge_Bases_Doctrine.md]]
- [[EVO_Identity_Doctrine.md]]
- [[Background Inference Rules.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
