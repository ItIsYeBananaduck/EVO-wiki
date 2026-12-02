---
title: "Historical distributed and EVO OS recovery"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Historical distributed and EVO OS recovery

Wiki recovery, plus a read-only audit of legacy EVO at
`845047c3e8eb1dfa99729c08ae4335007b651244` on `testing`. Each topic has three
labels. They are not collapsed.

- **Historical intent** is what the cited wiki page says. Where the audit
  cited an in-repo smartdocs copy of the same document, this note keeps the
  wiki path already checked here. Code comments are not intent.
- **Implemented functionality** is what that audit found the code does. It is
  evidence. It is not an owner decision, and it is not approval that the code
  is correct.
- **Validated capabilities** are tests or audits that actually exercised the
  path. A doctrine-mirror `implementation_status` field is intake metadata.
  It is not a test and it is not validation.

The audit's working tree was clean. This wiki was not written from inside
EVO. Smart-Context-System and EVO-foundation were not in that audit workspace.
Every code citation below is from EVO.

## What the code is

The code that exists is **(A) one EVO coordinating its own authorized
devices.** **(B) collaboration across independently owned EVOs is not
implemented.**

Historical Hive and Swarm pages describe (A). Governed EVO-to-EVO
communication in `wiki/doctrine/EVO_Selective_Participation_Doctrine.md` is
(B). The audit does not implement (B).

Evidence the audit gave for (A), and for the absence of (B):

- `Hive Definition` in the wiki says the Hive is the collection of Alice
  instances on a user's devices (`wiki/doctrine/Hive Definition.md` lines
  13–16). The audit's smartdocs copy says the same thing.
- `hive_devices` is keyed by `user_id`, and its policies allow only
  `auth.uid() = user_id`
  (`supabase/migrations/20260214140000_create_hive_devices.sql` lines 4–7
  and 20–38). No Dart reference to the table `hive_devices` was found.
- Discovery drops a peer whose `hiveHash` differs
  (`flutter_app/lib/core/hive/hive_discovery_service.dart` lines 213–219).
  `hiveId` is a local UUID from `HiveStore.createHive` (`hive_store.dart`
  lines 340–347) or `joinHive` (lines 366–372).
- `HivePairingService` comments say both devices verify the same Supabase
  user (`hive_pairing_service.dart` lines 15–24). The check that runs
  compares PIN hashes (lines 197–198 and 242–257).

Current product decisions that sit on top of this recovery, without rewriting
the historical pages: an Anchor Node improves availability and is not
mandatory for an ordinary user; Apple Private Cloud Compute is not an
approved dependency and was absent from EVO; transport, background execution
mechanisms, permission schemas, and direct professional knowledge-base access
are not finalized.

Four lease descriptions stay distinct. Decision 23, 2 December 2026, says
they are historical engineering candidates, not architectural contracts.
Hive, Main Node, Anchor Node, and supplementary-node roles are doctrine in
`wiki/doctrine/EVO_Hive_Continuity_Doctrine.md`. Message ordering,
synchronization, offline reconciliation, simultaneous interactions, execution
leases, duplicate-response prevention, and recovery stay engineering. This
note does not pick a lease. Clarification 1, 7:58 AM CT, 2 December 2026:
an Anchor is not required for an ordinary user. When configured, persistent
availability for demanding work is an operational objective, not an
unconditional guarantee. Clarification 3: Swarm is approved architecture.
Its mechanisms, effectiveness, scalability, and performance benefit remain
research. Approval is not implementation readiness.

1. `Execution Lease Rule.md`: one Hive member executes at a time.
2. `EVOconnect — Hive Node Architecture.md`: a leaseholder can be task-scoped,
   and there is not necessarily a single global leaseholder.
3. The running `HiveLeaseManager`: a live lease and a background lease at the
   same time.
4. `packages/hive` `HiveLease`, reached only through `NoOpHiveTransport`, and
   `InMemoryHiveTaskClaimStore`, constructed in tests. Connect does not use
   the claim store.

`HiveRuntimeWiring.enableWanMailboxSync` already being `true`, the phone's
placeholder battery and thermal advertisement, and `NoOpHiveTransport` are
what the code does. They are not recorded here as intended architecture.

`AliceAnchorResolver` converts an avatar manifest anchor into pixel
rectangles. It is not an Anchor Node runtime.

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
coordination layer (discovery, capability detection, task distribution,
encrypted communication, one leader). "Hive coordinates. Swarm computes."
`wiki/doctrine/Desktop Orchestration via Hive.md` lines 12–16 and 29–42:
route environment work to a capable device of the same Hive, one active
execution node. `wiki/doctrine/Connect — Hive v1 Protocol + Sequential Child Execution.md`
lines 34–35: Connect v1 cross-device execution uses a primary node model and
structured runbook tasks.

`wiki/doctrine/EVOconnect — Hive Node Architecture.md` lines 65–116 names Main,
Anchor, Worker, and Leaseholder roles inside one Hive. Lines 145–155 say a
leaseholder is task-scoped and there is not necessarily a single global
leaseholder. That sentence conflicts with `Execution Lease Rule.md` lines
13–16. Both sentences are historical. This note does not pick one. The code's
dual live/background lease, below, is a third description and is also not
chosen.

Implemented functionality. This is (A). Signed-in
`HomeScreen._initializeHiveServices` (`home_screen.dart` lines 806–905)
starts discovery advertisement, `HiveStateSyncService.start`,
`HiveLeaseManager.start`, `HiveAliceMesh.initialize`, and
`HiveInferenceHandler.startListening`. `main.dart` lines 202–203 loads the
local device registry into `HiveSharedSystem`. Desktop `main_desktop.dart`
lines 134–166 advertises and discovers. State sync broadcasts on LAN and,
because `HiveRuntimeWiring.enableWanMailboxSync` is `true`
(`hive_runtime_wiring.dart` lines 6–10), also starts `HiveMailboxSync`
(`hive_state_sync.dart` lines 43–50). That constant being true is not treated
as the intended architecture. The shared chat, shared task list, and single
execution lease in the Hive Definition are not what these classes do. The
running lease manager is a dual live/background lease
(`hive_lease_manager.dart` lines 9–20).

`HiveSystem` is a field of `HiveSharedSystem` (`hive_shared_system.dart` line
11) and is also constructed by `ConnectHomeScreen`
(`apps/evo_connect/lib/features/connect_home_screen.dart` line 50). `main.dart`
lines 202–203 calls `syncFromRegistry()`. Connect uses the object for local
node and task-status UI (lines 73–251). Both registries are in memory.
`ConnectHivePrimaryNodeInterface` / `RuntimeHivePrimaryNodeTransport` is a
lazy getter (`hive_shared_system.dart` lines 19–24) that nothing else reads.
`HiveOrchestrator` is constructed on `ConnectHomeScreen` (lines 52–56) with
`NoOpHiveTransport`. `orchestrateInference` is not called. The constructor is
logged at lines 74–76. `NoOpHiveTransport`
(`apps/evo_connect/lib/services/noop_hive_transport.dart` lines 3–5) comments
that it is an offline baseline before real Hive transport exists. Its methods
return empty lists, empty streams, or a local lease object with
`'transport': 'noop'` (lines 10–61). That noop is not intended architecture.
`packages/hive` `HiveSystem` (`hive_system.dart` lines 13–175 and 217–311)
registers nodes, heartbeats, and in-memory task execution records. It does
not open a socket or persist across process death. `HIVE_IMPLEMENTATION_SPEC.md`
lines 12–13 is an archived draft in EVO. The audit says its banner predates
the `flutter_app/lib/core/hive/` tree. It is not wiki intent.

Validated capabilities. Unit tests cover mailbox envelope encrypt and decrypt
(`flutter_app/test/core/hive/hive_mailbox_sync_envelope_test.dart`),
`HiveStore` (`flutter_app/test/hive_store_test.dart`), and in-memory
`HiveSystem` tracking (`packages/hive/test/hive_system_test.dart`). No test
starts `HomeScreen` hive services or runs two devices. EVOC-252
(`smartdocs/canonical/audits/findings/EVOC-252-hive-state-sync-production-wiring.md`
lines 10–20 and 66–74) is a wiring decision. It says WAN must stay off until
EVOC-246 is validated, while the constant in code is already `true`. That
audit does not execute the path. EVOC-63
(`EVOC-63_SHARED_RUNTIME_HIVE_GOVERNANCE_AUDIT.md` lines 92–99) inventories
the files and calls the Flutter stack "production-rich." It does not run it.
EVOS1-86 (`EVOS1-86-audit-runtime-task-hive-governance-surfaces.md` lines
30–40) found no hive source changes in one documentation diff and says a
later hive diff needs runtime tests. EVOC-220
(`EVOC-220-map-evofy-phase-4-to-core-hive-runtime-orchestration-split.md`
lines 10–20) is a mapping note, not an execution audit.

## Swarm

Historical intent. `wiki/doctrine/Connect Swarm Architecture.md` lines 16–37:
Swarm executes distributed workloads under Hive coordination, and distributed
power still obeys centralized governance. `wiki/doctrine/Swarm Activation Criteria.md`
lines 13–16: Swarm starts only when single-node compute is insufficient or
undesirable, and not for a trivial prompt. `wiki/doctrine/Swarm Parallel Inference.md`
lines 13–15: when a prompt is too heavy for any single device, the lease
holder activates the Swarm, sub-tasks run in parallel, and the lease holder
assembles one output. `wiki/doctrine/Swarm Task Sharding.md` lines 13–15: the
lease holder decomposes heavy inference into bounded shards.
`wiki/doctrine/Swarm Merge Rule.md` lines 13–15: the lease holder validates
shard outputs, resolves conflicts, and produces one response.
`wiki/doctrine/Swarm Shard Retry Policy.md` lines 13–16: retry on another
device when a device is unavailable, one reduced retry on timeout, then
continue with partial results; maximum retries per shard default to 1. The
same single-owner Hive is the boundary. Companion pages not restated line by
line: `Swarm (Parallel Inference) MOC.md`, `Swarm Shard Catalog.md`,
`Swarm Work Ticket.md`. The audit saw smartdocs copies of the parallel,
merge, and retry pages. This note uses the wiki lines.

Implemented functionality. No `Swarm` class, swarm constructor, shard catalog,
merge, or shard retry exists. The only code marks are the comment
"not implemented yet" at `hive_lease_manager.dart` lines 141–145, on
`swarmActive` inside `getDeviceStatus`, and the `HiveWorkType.batchAnalysis`
comment "Batch client analysis (Swarm shard)" at `hive_work_ticket.dart`
lines 31–32, which has no shard, merge, or retry implementation. Swarm is
not implemented. A later benchmark may compare Swarm with other modes. That
benchmark is research. It is not a result and it was not run.

Validated capabilities. None. No swarm test file exists.

## Anchor Nodes

Historical intent. `wiki/doctrine/alice-hosting-anchor-runtime.md` line 14:
the document does not implement the runtime. Lines 20–29: the anchor runtime
is a persistent user-space process on the desktop that keeps Alice available,
hosts the local Hive node, and persists enough task state to survive a
restart. Lines 155–166: in the runtime architecture section, the anchor is
the persistent on-device Hive node, including presence when no foreground app
is running, task ingress, state sync, and Swarm coordination. Lines 168–176:
the anchor is a runtime host. The Task Manager and Delegator keep
authorization. Lines 178–185: talent-only auto-execution, no silent start,
cancellation, and a durable audit before completion.
`wiki/doctrine/EVOconnect — Hive Node Architecture.md` lines 94–116: the
Anchor is the most powerful operational node, often a desktop or always-on
machine, and "the primary operational compute backbone of the Hive." The
audit cited in-repo copies of those pages and did not open the wiki files.
This note keeps the wiki lines.

Current doctrine, which does not edit those pages: an Anchor is not required
for an ordinary user. When configured, persistent availability is an
operational objective, not an unconditional guarantee. Clarification 1.

Implemented functionality. The persistent desktop Anchor Node runtime is not
implemented. No LaunchAgent, systemd unit, or anchor supervisor was found.
Two different "anchor" names exist, and neither is that runtime.

- `AliceAnchorResolver`
  (`packages/core/lib/src/alice_runtime/alice_anchor_resolver.dart` lines
  7–55) converts an avatar manifest anchor into pixel rectangles.
  `flutter_app/lib/features/alice/runtime/alice_anchor_resolver.dart` line 1
  re-exports `package:evo_core/alice_runtime.dart`.
  `training_alice_runtime_adapter.dart` lines 26 and 72–110 uses it for
  avatar placement. That is avatar pixel geometry, not an Anchor Node.
- `PriorityHivePrimaryNodeSelector`
  (`packages/hive/lib/src/hive_primary_node.dart` lines 71–98 and 106–118)
  ranks desktop above service above phone, tablet, and watch, and skips
  offline or unavailable nodes. `HiveSharedSystem.primaryNodeInterface`
  builds that selector (lines 15–24) and nothing else reads the getter.

Validated capabilities. `packages/hive/test/hive_primary_node_interface_test.dart`
exercises the selector and a fake transport. It does not start a desktop
anchor process. Avatar anchor resolution is a UI geometry helper, not a hive
node test.

## Supplementary nodes

Historical intent. `EVOconnect — Hive Node Architecture.md` lines 119–141:
Worker Nodes are supplementary nodes (tablet, laptop, secondary desktop) that
may run partial workloads. Participation depends on resources, battery,
thermal conditions, permissions, and subscription tier. `Online Nodes Requirement.md`
lines 13–15: a non-lease node must be online to take delegation or Swarm work.
The audit cited an in-repo copy (its lines 115–128) and did not open the wiki
file. This note keeps the wiki lines.

Implemented functionality. No worker-node or supplementary-node type.
`HiveNodeKind` includes phone, tablet, desktop, and watch
(`hive_shared_system.dart` lines 68–79). Those are device kinds, not a
supplementary-worker role.

Validated capabilities. None.

## Device discovery and capability assessment

Historical intent. `Connect Hive Architecture.md` lines 15–17: node discovery
and capability detection are Hive responsibilities. The same list appears in
`Desktop Orchestration via Hive.md` lines 26–27. `Hive (Multi-Device Alice) MOC.md`
lines 32–39 points at capability advertisement, prompt broadcast, and bid
pages. `Hive Bid Protocol.md` lines 21–26: a bid states latency, energy,
confidence, availability, and constraints such as thermal limit. Pairing and
presence pages are linked from the MOC lines 41–43, and pairing pages from
lines 54–61. This note does not add a discovery protocol those pages do not
state. Connect Hive Architecture line 15 names WebRTC peer-to-peer and a
Cloudflare fallback. That is historical text. It is not a finalized transport
for governed EVO-to-EVO communication.

Implemented functionality. This is (A), same-hive filtering.

- `HiveDiscoveryService` uses mDNS `_evo-hive._tcp`
  (`hive_discovery_service.dart` lines 11–18 and 63–80) and ignores a
  different `hiveHash` (lines 213–219). Advertisement TXT includes model
  tier, thermal state, charging, and battery (lines 222–230).
- Production callers: `home_screen.dart` lines 881–889, `main_desktop.dart`
  lines 157–166, `trainer_desktop_view.dart` line 75,
  `desktop_pairing_screen.dart` lines 75–85.
- `HomeScreen` builds the advertised profile with `charging: false`,
  `batteryPct: 100`, and `HiveThermalState.nominal` (`home_screen.dart` lines
  872–878). Those are placeholders, not a live battery or thermal reading,
  and they are not intended architecture.
- `HivePairingService` is called from `home_screen.dart` lines 6018–6100 and
  `trainer_settings.dart` lines 824–862. Verification is the shared PIN hash.
- `HiveBlePairing` (`hive_ble_pairing.dart` lines 15–23) is not constructed
  outside that file. `HiveNetworkPairing` is constructed in
  `hive_debug_screen.dart` line 1264.
- `HiveWebRtcTransport` is constructed by `HiveAliceMesh.initialize`
  (`hive_alice_mesh.dart` lines 377–381) with signaling URL
  `wss://evo-signaling.evoapp.workers.dev` (line 315). `HomeScreen` calls
  `initialize` (line 898).
- `HiveDeviceRegistry` persists to SharedPreferences and comments an iCloud
  path (`hive_device_registry.dart` lines 12–14 and 55–68). It does not write
  `hive_devices`.
- `packages/ai-runtime/lib/src/capability_map.dart` lines 25–39 and
  `alice_capability_map.json` are Alice capability namespaces. They are not
  the hive device profile.

Validated capabilities. `flutter_app/test/hive_p2p_e2ee_readiness_test.dart`
checks `HiveWebRtcTransport.isSecureSignalingUrl`. It does not open a peer
connection. No discovery, BLE, or pairing test was found. EVOC-63 lines
119–120 lists BLE and network pairing as blocked by platform plugins. That
is an extraction note, not a passing device test.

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
  be task-scoped rather than one global lease.

Implemented functionality. No bid request, bid response, or bid scorer exists
in Dart. Bidding is not implemented.

The lease objects in code are not the historical rules, and they are not each
other. They stay unresolved against the two historical sentences above.

- `HiveLeaseManager` (`hive_lease_manager.dart` lines 9–20 and 81–137) keeps
  a live lease and a background lease at the same time. Conflict rule is
  lower `device_id` lexicographically (lines 100–108 and 218–238). Heartbeat
  interval is 10 seconds and three misses release (lines 29–30 and 158–160).
  `HomeScreen` starts it (line 895). It does not revoke tool grants and does
  not require a foreground change.
- `packages/hive` `HiveLease` (`hive_orchestration.dart` lines 7–45) is
  acquired through `HiveLeaseTransport`. The only production transport is
  `NoOpHiveTransport.acquireLease` (lines 39–52), which returns a local
  object and stores nothing. `HiveOrchestrator.orchestrateInference` is not
  called. The noop transport is not intended architecture.
- `InMemoryHiveTaskClaimStore` (`hive_task_claim.dart` lines 96–193)
  acquires, renews, releases, and sweeps expired claims in a process-local
  map. Production construction is only inside tests
  (`packages/hive/test/hive_orchestration_test.dart` and
  `hive_task_claim_test.dart`). Connect's orchestrator does not pass a claim
  store (`connect_home_screen.dart` lines 52–56).

Validated capabilities. `packages/hive/test/hive_task_claim_test.dart` and
`hive_orchestration_test.dart` exercise the in-memory claim store and
orchestrator with fake transports. `flutter_app/test/core/hive/hive_work_dispatcher_test.dart`
lines 13–19 calls `HiveLeaseManager.resetForTesting` and `dispatcher.start`
inside the test. No test covers bid selection, atomic lease transfer, or an
offline holder pausing delegation.

## Distributed task execution

Historical intent. Hive distributes by bid and work ticket
(`Hive Bid Protocol.md` lines 27–33). Swarm distributes by shards
(`Swarm Task Sharding.md` lines 13–15). Desktop orchestration sends an
environment task to the device that has the environment
(`Desktop Orchestration via Hive.md` lines 18–23). `Connect — Hive v1 Protocol + Sequential Child Execution.md`
line 35 adds sequential child execution under a primary node. All of that is
one user's Hive. The work-ticket page is linked from the bid protocol. The
audit also found `HiveWorkDispatcher` citing `HIVE_IMPLEMENTATION_SPEC.md`
(`hive_work_dispatcher.dart` lines 13–21): background work to the
background-lease holder, interactive work to the live-lease holder,
cross-tier inference to the highest model tier, otherwise queue locally.
That comment is code, not a replacement for the wiki intent above.

Implemented functionality. This is still (A), and the dispatch method is not
on a production call path.

- `HiveWorkDispatcher.submit` (`hive_work_dispatcher.dart` lines 74–128)
  routes with `_findBestDevice` (lines 131–175). `start` is called only from
  the dispatcher test (test lines 17–19). No production call of
  `HiveWorkDispatcher.instance.start` was found, so `_myDeviceId` stays unset
  outside tests.
- `main_desktop.dart` lines 218–233 assigns `onExecuteTicket` to the nightly
  task map. Nothing in production calls `submit` except
  `HiveModelRouter.delegateInference` (`hive_model_router.dart` lines 63–86).
  `delegateInference` and `HiveModelRouter.shouldDelegate` have no callers
  outside `hive_model_router.dart`.
- `HiveInferenceRouter.requestInference` (`hive_inference_router.dart` lines
  198–220) is documented as the main entry and has no caller outside that
  file. `main.dart` lines 212–215 only calls `initialize`.
  `HiveInferenceHandler.startListening` is called (`home_screen.dart` line
  905) and listens for mesh packets (`hive_inference_handler.dart` lines
  25–31). The sender path is the uncalled `requestInference`.
- `packages/hive` `HiveOrchestrator` (`hive_orchestration.dart` lines
  175–200) can claim a task and pick a route with
  `CapabilityMatchingInferencePolicy` (lines 99–141). Connect constructs it
  on the noop transport and never calls it.
- Acceptance timeout reassignment is in memory (`hive_work_dispatcher.dart`
  lines 525–602). It runs only after `start` and a remote dispatch.

Validated capabilities. `hive_work_dispatcher_test.dart` line 29 starts at
"denies disallowed actions before the action body runs" and drives the
singleton itself. `packages/hive/test/hive_system_test.dart` and
`hive_orchestration_test.dart` are in-memory. None of these is a production
dispatch path. EVOC-220 does not execute tickets.

## Resource-aware scheduling

Historical intent. Bid scoring prefers charging and cool devices
(`Hive Bid Scoring Rule.md` lines 15–16). Swarm activation prefers parallel
work when it is thermally or electrically safer (`Swarm Activation Criteria.md`
lines 15–16). Worker participation depends on battery and thermal state
(`EVOconnect — Hive Node Architecture.md` lines 136–141). The bid protocol
asks for latency, energy, charging, and thermal limits (`Hive Bid Protocol.md`
lines 21–26). Workspace scheduling is in
`EVOconnect — Workspace Resource Orchestration.md` lines 145–151 and
`EVOconnect — Pane & View System.md` lines 512–534. The audit found no
separate in-repo scheduler spec beyond the dispatcher comment at
`hive_work_dispatcher.dart` lines 13–21 and `HiveModelRouter` lines 11–18.
Those comments are not wiki intent.

Implemented functionality.

- Lease-preferred routing checks model tier only
  (`hive_work_dispatcher.dart` lines 137–161 and 178–191).
- Cross-tier routing uses `getDeviceStatus` and skips `offline` and
  `unavailable` (lines 195–225). Unavailable includes thermal `critical` or
  `serious`, battery under 10 while not charging, or model tier `none`
  (`hive_lease_manager.dart` lines 170–179).
- The phone advertisement that feeds those fields is the placeholder at
  `home_screen.dart` lines 872–878. That placeholder is not a live reading
  and is not intended architecture.
- `NativeSchedulerConfig` (`native_scheduler.dart` lines 20–31) has
  `requireCharging`, `requireBatteryNotLow`, and `requireUnmeteredNetwork`
  for the one-device nightly Workmanager job. `main.dart` lines 103–110
  registers it on Android and iOS. That scheduler does not consult
  `HiveLeaseManager`.
- Desktop nightly work is a `Timer.periodic` between 02:00 and 04:00
  (`main_desktop.dart` lines 186–215).

Validated capabilities. `flutter_app/test/native_scheduler_test.dart` covers
registration and diagnostics for the nightly job. No test asserts thermal or
battery routing. The dispatcher test does not claim a live battery reading.

## Interrupted task recovery

Historical intent. `alice-hosting-anchor-runtime.md` line 29: persist enough
task state to survive a restart. `Offline Lease Holder Rule.md` lines 15–16:
delegation is unavailable offline, and state sync reconciles on reconnect.
`Connect - Failure States & Resilience.md` lines 13–18 names node offline,
internet loss, Swarm timeout, partial execution, and background task
expiration, and states graceful fallback to local, no hanging tasks,
automatic reassignment, and clear status. The page does not specify the
reassignment algorithm. The audit found no in-repo comment that states a hive
crash-resume algorithm.

Implemented functionality. Crash-resume of hive tickets is not implemented.
`HiveWorkDispatcher` keeps `_tickets` and `_localQueue` in fields
(`hive_work_dispatcher.dart` lines 34–38). There is no load or save of those
maps. `HiveSystem` task records (`hive_system.dart` lines 217–311) live in
`HiveRegistry` and are disposed with the process (line 473).
`InMemoryHiveTaskClaimStore` is a `Map` (`hive_task_claim.dart` line 102).

`packages/ai-runtime/lib/src/context_preservation.dart` lines 92–160 decides
whether a KV-cache snapshot is required. `session_persistence.dart` lines 207
and 224–281 defines `RuntimeSessionPersistence.restore`.
`RuntimeSessionPersistence(` appears only in `packages/ai-runtime/test/`.
Neither is called from `flutter_app/lib/core/hive`.

The acceptance-timeout reassignment (`hive_work_dispatcher.dart` lines
525–602) changes assignee while the process is alive. It is not recovery
after a crash.

Validated capabilities. `packages/ai-runtime/test/context_preservation_test.dart`
and `session_persistence_test.dart` test those package types in isolation.
They do not restart a hive process or reload a work ticket. No hive
crash-resume test exists.

## EVO OS memory and resource management

Historical intent, now also stated as current doctrine of intent in
`wiki/doctrine/EVO_OS_Resource_Coordination_Doctrine.md`. The audit cited
in-repo copies and did not open these wiki files. This note keeps the wiki
lines.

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
- `alice-hosting-anchor-runtime.md` section 3, from line 99, is the anchor
  resource model. Line 14 says that page does not implement the runtime.

The sources do not say EVO may seize third-party application memory or that
EVO is guaranteed all physical RAM. Current doctrine does not add that claim.

Implemented functionality. No `PanePack` type, workspace orchestrator, or
cooperative suspend, unload, or restore of panes was found under
`apps/evo_connect` or `flutter_app`. Pane Packs and cooperative
suspend/restore are not implemented. Whether the benefit is achievable
remains engineering and research, not an owner number.

What does exist, separately, and is not that orchestration:

- `PowerManagementPlugin` (`power_management_plugin.dart` lines 6–32) calls
  method channel `evo/power_management`. `main_desktop.dart` lines 168–174
  calls `preventSleep` when `canManagePower` is true. The macOS target
  compiles `AppDelegate.swift`, which registers a `PowerManagementBridge`
  whose `preventSleep` prints "no-op on macOS" and returns true
  (`AppDelegate.swift` lines 25 and 169–183). `PowerManagementBridge.swift`
  lines 51–62 creates an `IOPMAssertion`, and that file is not in
  `flutter_app/macos/Runner.xcodeproj/project.pbxproj` sources. The compiled
  handler is the no-op.
- `NativeScheduler` (`native_scheduler.dart` lines 10–14 and 137–185)
  registers `com.evo.evotraining.nightly_federated` and a widget refresh task
  through BGTaskScheduler or Workmanager. `main.dart` lines 96–112 calls it
  on Android and iOS. `nightly_federated_worker.dart` lines 131 and 149
  records results. This is one-device background scheduling for federated
  training and widget refresh, not hive workspace suspension.
- `conversation_memory_manager.dart` line 682 can call
  `embeddingService!.unloadModel()`. That unloads an embedding model. It is
  not pane or hive restore.

Validated capabilities. `native_scheduler_test.dart` tests registration,
disabled config, and diagnostics. No power-assertion test, pane-pack test, or
suspend/restore test exists. EVOC-63 does not mention Pane Packs.

## Apple Private Cloud Compute

Searches in EVO at `845047c3` for `Private Cloud Compute`, `CloudPrivate`,
`apple.com/private-cloud`, and `PCC` found no source or document hit. The
only `PCC` substring is inside an npm integrity hash in
`app/package-lock.json`. PCC is absent from EVO. It remains not an approved
architectural dependency and not an approved exception to intelligence
sovereignty.

## Gaps the audit found, already implied by the intent above

These are not new doctrine. They are what the audit did not find, against
intent this note already records. They are not resolved.

- The Anchor Node runtime, as a persistent desktop process, is not
  implemented. `AliceAnchorResolver` is avatar pixel geometry.
- Swarm is not implemented.
- Bidding is not implemented.
- Crash-resume of hive tickets is not implemented.
- Pane Packs and cooperative suspend/restore are not implemented.
