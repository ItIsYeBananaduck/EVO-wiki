---
title: "Historical distributed and EVO OS recovery"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Historical distributed and EVO OS recovery

Wiki recovery only. Each topic has three labels. They are not collapsed.

- **Historical intent** is what the cited page says.
- **Implemented functionality** is code that was read. This pass did not
  re-audit legacy EVO. Implementation is **pending the read-only EVO audit**.
  No path in the EVO repository is claimed here.
- **Validated capabilities** means a measured result. None were run. Validation
  is pending.

Two architectures stay distinct.

- **(A)** One EVO distributing computation across devices that one individual
  authorized. Hive and Swarm, as written below, are this. They are not
  collaboration between separately owned EVOs.
- **(B)** Multiple independently owned EVOs collaborating across ownership
  boundaries. That is the governed EVO-to-EVO principle in
  `wiki/doctrine/EVO_Selective_Participation_Doctrine.md`. Hive and Swarm are
  not that principle.

Current product decisions that sit on top of this recovery, without rewriting
the historical pages: an Anchor Node improves availability and is not
mandatory for an ordinary user; Apple Private Cloud Compute is not an
approved dependency; transport, background execution mechanisms, permission
schemas, and direct professional knowledge-base access are not finalized.

## Hive

Historical intent. `wiki/doctrine/Hive Definition.md` lines 13–16: the Hive is
the collection of Alice instances running locally on a user's devices. Each
device runs a local model. Members share chat, tasks, and state. Only one
device holds the execution lease. `wiki/components/hive.md` lines 14–26 says
the same collection, one lease holder, and that heavy compute can go to idle
members while the lease holder remains the source of truth for user-visible
state. `wiki/doctrine/Hive (Multi-Device Alice) MOC.md` lines 12–13: Alice
operates across the user's devices while remaining a single executor. Line 40:
no concurrent execution, no duplicate side effects, predictable behavior.
`wiki/doctrine/Connect Hive Architecture.md` lines 11–30: Hive is the
coordination layer (discovery, capability detection, task distribution). "Hive
coordinates. Swarm computes." `wiki/doctrine/Desktop Orchestration via Hive.md`
lines 12–16 and 29–42: route environment work to a capable device of the same
Hive, one active execution node, Hive coordinates and Swarm computes.
`wiki/doctrine/Connect — Hive v1 Protocol + Sequential Child Execution.md`
lines 34–35: Connect v1 cross-device execution uses a primary node model and
structured runbook tasks.

`wiki/doctrine/EVOconnect — Hive Node Architecture.md` lines 65–116 names Main,
Anchor, Worker, and Leaseholder roles inside one Hive. Lines 145–155 say a
leaseholder is task-scoped and there is not necessarily a single global
leaseholder. That sentence conflicts with `Execution Lease Rule.md` lines
13–16, which say only one Hive member may execute at a time. Both sentences
are historical. This note does not pick one.

Implemented: pending the read-only EVO audit. Validated: none.

## Swarm

Historical intent. `wiki/doctrine/Connect Swarm Architecture.md` lines 16–37:
Swarm executes distributed workloads under Hive coordination, and distributed
power still obeys centralized governance. `wiki/doctrine/Swarm Activation Criteria.md`
lines 13–16: Swarm starts only when single-node compute is insufficient or
undesirable, and not for a trivial prompt. `wiki/doctrine/Swarm Task Sharding.md`
lines 13–15: the lease holder decomposes heavy inference into bounded shards
with an input slice, an output schema, a budget, and disallowed actions.
`wiki/doctrine/Swarm Merge Rule.md` lines 13–15: the lease holder validates
shard outputs, resolves conflicts, and produces one response. The same
single-owner Hive is the boundary. Companion pages in this wiki, not restated
line by line here: `Swarm (Parallel Inference) MOC.md`, `Swarm Parallel Inference.md`,
`Swarm Shard Catalog.md`, `Swarm Shard Retry Policy.md`, `Swarm Work Ticket.md`.

Implemented: pending the read-only EVO audit. Validated: none. A later
benchmark may compare Swarm with other modes. That benchmark is research. It
is not a result (`UNRESOLVED_DECISION_REGISTER.md`).

## Anchor Nodes

Historical intent. `wiki/doctrine/EVOconnect — Hive Node Architecture.md`
lines 94–116: the Anchor is the most powerful operational node, often a
desktop or always-on machine, and "the primary operational compute backbone
of the Hive." `wiki/doctrine/alice-hosting-anchor-runtime.md` lines 155–166:
the anchor is the persistent on-device Hive node for the desktop, including
presence when no foreground app is running, task ingress, state sync, and
Swarm coordination. Lines 168–176: the anchor is a runtime host. The Task
Manager and Delegator keep authorization. The anchor does not execute a task
the Delegator has not authorized. Lines 178–185: talent-only auto-execution,
no silent start, cancellation, and a durable audit before completion.

Other hosting notes in `wiki/doctrine/` whose filenames begin
`alice-hosting-` describe hosting variants around that runtime. This recovery
cites the anchor runtime page as the specification of the anchor's job. It
does not treat every hosting note as a second definition of the Anchor.

Current doctrine, which does not edit those pages: an Anchor improves
availability and is not mandatory for an ordinary user.

Implemented: pending the read-only EVO audit. Validated: none.

## Supplementary nodes

Historical intent. `EVOconnect — Hive Node Architecture.md` lines 119–141:
Worker Nodes are supplementary nodes (tablet, laptop, secondary desktop) that
may run partial workloads. Participation depends on resources, battery,
thermal conditions, permissions, and subscription tier. `Online Nodes Requirement.md`
lines 13–15: a non-lease node must be online to take delegation or Swarm work.

Implemented: pending the read-only EVO audit. Validated: none.

## Device discovery and capability assessment

Historical intent. `Connect Hive Architecture.md` lines 15–17: node discovery
and capability detection are Hive responsibilities. The same list appears in
`Desktop Orchestration via Hive.md` lines 26–27. `Hive (Multi-Device Alice) MOC.md`
lines 32–39 points at capability advertisement, prompt broadcast, and bid
pages. `Hive Bid Protocol.md` lines 21–26: a bid states latency, energy,
confidence, availability, and constraints such as thermal limit. Pairing and
presence pages are linked from the MOC lines 41–43, and pairing pages from
lines 54–61 (`Device Linking via QR.md`,
`Hive Pairing Trust Model` as a linked title, presence icons). This note does
not add a discovery protocol those pages do not state. Connect Hive
Architecture line 15 names WebRTC peer-to-peer and a Cloudflare fallback.
That is historical text. It is not a finalized transport for governed
EVO-to-EVO communication.

Implemented: pending the read-only EVO audit. Validated: none.

## Node bidding and execution leases

Historical intent.

- `Hive Bid Protocol.md` lines 13–33: if the lease holder should not run the
  work, it broadcasts a bid request, selects a winner, issues a work ticket,
  and merges the result. Side effects stay with the lease holder unless the
  ticket delegates them.
- `Hive Bid Scoring Rule.md` lines 13–16: hard gate on completing within
  constraints, then latency or energy, confidence, thermal and battery
  posture, then least disruption. The lease holder may auto-select unless the
  user overrides.
- `Execution Lease Rule.md` lines 13–16: one member executes. The lease is
  held by the device the user is actively using. Devices without it do not
  execute tools.
- `Lease Transfer Protocol.md` lines 13–17: transfer on an explicit focus
  change, revoke the previous device's tool grants, confirm the new lease,
  and make the transfer atomic.
- `Offline Lease Holder Rule.md` lines 13–16: an offline lease holder may
  still run local inference and accept prompts. Hive and Swarm delegation
  wait until connectivity returns, then state sync reconciles.
- `EVOconnect — Hive Node Architecture.md` lines 145–155: a leaseholder can
  be task-scoped rather than one global lease. Recorded above as a conflict
  with the single-lease rule. Not resolved.

Implemented: pending the read-only EVO audit. Validated: none.

## Distributed task execution

Historical intent. Hive distributes by bid and work ticket
(`Hive Bid Protocol.md` lines 27–33). Swarm distributes by shards
(`Swarm Task Sharding.md` lines 13–15). Desktop orchestration sends an
environment task to the device that has the environment
(`Desktop Orchestration via Hive.md` lines 18–23). `Connect — Hive v1 Protocol + Sequential Child Execution.md`
line 35 adds sequential child execution under a primary node. All of that is
one user's Hive.

Implemented: pending the read-only EVO audit. Validated: none.

## Resource-aware scheduling

Historical intent. Bid scoring prefers charging and cool devices
(`Hive Bid Scoring Rule.md` lines 15–16). Swarm activation prefers parallel
work when it is thermally or electrically safer (`Swarm Activation Criteria.md`
lines 15–16). Worker participation depends on battery and thermal state
(`EVOconnect — Hive Node Architecture.md` lines 136–141). Workspace scheduling
is in `EVOconnect — Workspace Resource Orchestration.md` lines 145–151
(memory, CPU, user activity, active tasks, pane importance, preferences) and
`EVOconnect — Pane & View System.md` lines 512–534.

Implemented: pending the read-only EVO audit. Validated: none.

## Interrupted task recovery

Historical intent. `Offline Lease Holder Rule.md` lines 15–16: delegation is
unavailable offline, and state sync reconciles on reconnect.
`Connect - Failure States & Resilience.md` lines 13–18 names node offline,
internet loss, Swarm timeout, partial execution, and background task
expiration, and states graceful fallback to local, no hanging tasks,
automatic reassignment, and clear status. The page does not specify the
reassignment algorithm.

Implemented: pending the read-only EVO audit. Validated: none.

## EVO OS memory and resource management

Historical intent, now also stated as current doctrine of intent in
`wiki/doctrine/EVO_OS_Resource_Coordination_Doctrine.md`.

- `EVO — Pane Pack Architecture.md` lines 346–360: pane packs collapse,
  suspend, restore, save state, and release heavy resources when inactive.
  Lines 364–383: Alice may open and coordinate panes and must respect pane
  permissions. Access to a pane is not access to the whole domain app.
- `EVOconnect — Workspace Resource Orchestration.md` lines 65–104: active,
  collapsed, suspended, and hibernated states. Lines 154–169: third-party
  apps are managed only if the user allows it, and the goal is not to take
  control from the user. Lines 173–194: Alice explains a memory tradeoff
  instead of silently closing important work.
- `EVOconnect — Pane & View System.md` lines 173–201 and 512–534: a suspended
  pane and a resource-aware workspace that can recommend suspension while
  keeping a lightweight surface.

The sources do not say EVO may seize third-party application memory or that
EVO is guaranteed all physical RAM. Current doctrine does not add that claim.

Implemented: pending the read-only EVO audit. Validated: none. Whether the
benefit is achievable is engineering and research, not an owner number.
