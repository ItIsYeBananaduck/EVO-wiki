---
title: EVO Hive Continuity
type: concept
tags: ["EVO","doctrine","hive"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/reconciliation/phase-one/HISTORICAL_DISTRIBUTED_AND_EVO_OS_RECOVERY.md
updated: 2026-12-02
---

# EVO Hive continuity

Approved doctrine from Decision 23, 2 December 2026. This page states the
roles. It does not choose a lease algorithm, a transport, or a recovery
procedure. Historical lease pages were not edited. The audit of what the code
does is `wiki/reconciliation/phase-one/HISTORICAL_DISTRIBUTED_AND_EVO_OS_RECOVERY.md`.

## What Hive is

Hive provides a shared communication and coordination environment across an
individual's authorized devices. That is one EVO coordinating its own devices.
It is not collaboration between independently owned EVOs.

- One persistent EVO identity exists across participating nodes.
- Available nodes receive synchronized conversational context.
- Nodes may communicate internally when necessary.
- Only one node delivers the response for a given user interaction.
- Main Node assignment follows active user interaction.
- The Anchor Node is a persistent computational resource intended to remain
  available for demanding inference and background workloads.
- Supplementary nodes may contribute computation or assume the Main Node role.
- The Anchor Node may simultaneously serve as the Main Node.
- Changing the Main Node does not inherently interrupt or transfer background
  work.
- Swarm distributes computation without fragmenting EVO's identity.

The intended experience resembles Apple Handoff and, in time, extends across
authorized devices regardless of manufacturer or operating system.

## What this page does not decide

Message ordering, synchronization, offline reconciliation, simultaneous
interactions, execution leases, duplicate-response prevention, and recovery
mechanisms remain engineering. The four historical lease descriptions are
historical engineering candidates. They are not architectural contracts:

- `Execution Lease Rule.md`, one member executes at a time.
- `EVOconnect — Hive Node Architecture.md` lines 145–155, a task-scoped
  leaseholder and not necessarily one global leaseholder.
- The running dual live/background lease in legacy `HiveLeaseManager`.
- `packages/hive` `HiveLease` through `NoOpHiveTransport`, and the in-memory
  claim store used in tests.

This page does not pick among those four.

## Recorded contradiction, not resolved

Decision 23 says the Anchor Node is a persistent computational resource
intended to remain available. The 5:23 PM CT decision on
`EVO_Selective_Participation_Doctrine.md` says an Anchor Node improves
availability and is not mandatory for an ordinary user. Both sentences stay.
This page does not choose between them.

Decision 23 includes Swarm as the way computation is distributed without
fragmenting identity. Decision 21 says Swarm remains a research candidate for
professional workload execution. The audit found no Swarm implementation.
Those statements are recorded together and are not reconciled here.

## Related

- [[EVO_Selective_Participation_Doctrine.md]]
- [[EVO_OS_Resource_Coordination_Doctrine.md]]
- [[Hive Definition.md]]
- [[Execution Lease Rule.md]]
- [[EVOconnect — Hive Node Architecture.md]]
- [[Connect Hive Architecture.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
