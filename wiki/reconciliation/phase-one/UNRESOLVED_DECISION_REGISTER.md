---
title: "Phase One unresolved decision register"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Unresolved decision register

Only questions this reconciliation could not settle without guessing. Each one
blocks a later contract or would change a boundary. Research tasks the owner
already deferred, and open questions already written on a canonical page that
this round did not reopen, are listed at the end so they are not mistaken for
new decisions.

Pinned revisions: `wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md`.

## U1. Does EVE share the personal intelligence harness?

`wiki/doctrine/EVO_Intelligence_Harness_Doctrine.md` and
`wiki/doctrine/EVO_Permanent_Context_and_Navigation_Doctrine.md` describe the
shared harness, Soul, Personality, and Navigation for EVO, EXO, and ECHO.

`EVO-foundation` `docs/adr/0019-evo-exo-echo-identity-doctrine.md` (Status:
**Proposed**, revision `90fe93ea90ae83247e5f3449807e14581a6cd355`) says all four
classes, including EVE, share that harness and `EVO_IDENTITY_ARCHITECTURE.md`.

`wiki/doctrine/ADR-002 - Authority Separation Doctrine (Alice vs EVE).md`
(Status: Accepted) keeps EVE institution-aligned and structurally distinct.
`wiki/doctrine/EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md` gives EVE
organization-controlled hosting, which is a different hosting category from
the individual's local EVO.

Phase One reconciles EVE as the fourth class and does not move it onto the
personal harness. Owner confirmation is required before a foundation contract
treats EVE as a harness peer of EVO.

## U2. What may inform EVOmind besides the individual's own data?

`wiki/doctrine/EVOmind_Aggregation_Exclusion.md` excludes aggregate EVO user
data from personalized behavioral, physiological, and emotional understanding.
It does not assign that data a reduced weight.

No reviewed doctrine page distinguishes that exclusion from:

- established psychological knowledge (a body of professional literature)
- guidance from the individual's own professional

`wiki/doctrine/Alice-Limits.md` still forbids diagnosis, clinical advice, and
acting as a therapist. That limit does not answer whether non-clinical use of
established knowledge or of a named professional's guidance is allowed.
`wiki/doctrine/EVOmind_Therapy_Mode_and_Research_Hypothesis.md` records Therapy
Mode as local, session-scoped, and one-way, and records the baseline hypothesis
as a hypothesis. It also does not draw this distinction.

Until the owner answers, implementations must exclude aggregate user data and
must not invent a third evidence class.

## U3. Fly.io and LoRA federation, carried forward

`wiki/doctrine/EVOLORA_MESH_ARCHITECTURE.md` places weekly aggregation of user
deltas on Fly.io. `wiki/doctrine/EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md`
records the conflict and leaves it open: whether Fly.io remains the backend,
and whether LoRA weight-delta federation remains the mechanism under the
model-independent harness.

The prior-round report `EVO-foundation/EVO_DOCTRINE_RECONCILIATION_REPORT.md` §5
reported the same conflict and did not resolve it. Phase One does not resolve
it. EVOmind's exclusion of aggregate user data does not decide the mechanism
other applications may use.

## U4. One store or several, behind the word "vault"

`wiki/doctrine/Smart_Context_Storage_Boundaries.md` names the product
responsibilities and cites three implementations that already use the word:

- Legacy `packages/core/lib/src/vault/evo_vault.dart`: encrypted credentials,
  not turns.
- Foundation `EVOVault`: `TURN`, `STEP_OUTPUT`, `DERIVED_ARTIFACT` (audit:
  unused), plus `ContextManifest` and `StepExecutionEvidence`. Broader than
  original turns.
- Smart-Context-System `db.js`: raw segments called vault, checkpoints read
  as the archive.

Terminology clarification is decided by that page. What is not decided is
whether a later design should split them into separate stores or keep them as
namespaces inside the existing package. This round does not authorize a rename,
a migration, or an abstraction change.

## U5. Which mesh behavior is the evidence contract?

Not an owner decision yet. The wiki and the legacy code disagree, and the code
disagrees with itself. This reconciliation does not pick, and it does not copy
the numeric table into doctrine.

Wiki, `wiki/doctrine/Effective Weight.md` and `wiki/doctrine/EVOLoRA Mesh.md`:
`effective_weight = authority_weight × relevance`. Authority is high or medium.
No numeric table.

Code, legacy EVO `845047c3e8eb1dfa99729c08ae4335007b651244`:

- `flutter_app/lib/features/evolora_mesh/mesh_engine.dart` lines 29–47:
  `effectiveInfluence = baseWeight × relevance × availability`.
- `policy_weights.dart` lines 13–56: `PolicyWeights.defaultWeights` is a static
  numeric table for U, T, GU, and GT. The numbers stay in that file.
- `relevance.dart`: `k` defaults to 20; count 0 returns 0; otherwise
  `min(1, log(1+count)/log(1+k))`.
- `decision_log_store.dart` `countBy`: 30-day lookback, and a record counts
  only when that kind's `effectiveInfluence` is already greater than 0.
  A start at zero therefore stays at zero. Adapters do not acquire influence
  through this counter.
- `Cold Start Safety.md` says global systems dominate until user data exists.
  That is not what this code does. Nothing in the engine becomes the global
  default when every influence is zero.
- `availability.dart` lines 46–86: availability is 0 or 1 from the account
  role.
- `blend` is a weighted average of parameter suggestions by
  `effectiveInfluence`.
- `select` returns `candidates.first` on both sides of its influence check.
  `decide` still writes a rationale naming the contribution with the highest
  influence, and returns that first candidate.

The audit's note that four evidence classes, the static table, the product of
three factors, the role gates, the numeric blend, and the decision records can
exist without LoRA — and that llama.cpp scales, GGUF paths, and ENF/VOICE/META
cannot — is a portability classification. It is not a choice of formula.

Questions inside this one item, all still open:

- Two factors, as the wiki states, or three, as `buildContributions` states?
- Does the static table become the authority table, or stay historical code?
- What should cold start do, given the counter never leaves zero and the wiki
  says global systems dominate?
- Is the decision rule `blend`, or `candidates.first`?

## U6. Which Curator is the starting point?

`wiki/doctrine/Curator_Cognitive_Role.md` preserves the owner conception: a
local role that compresses topics and maintains the Archive, not a fifth
intelligence. The only implementation the audit found is
`packages/smart-context-daemon/src/curator.js` in Smart-Context-System
`b9692ebe0c63865cd2a72e18528dcd7ef00acdf8`, an HTTP compressor with an 800-character
truncation fallback, plus `distiller.js`. Legacy EVO does not call it.

Whether a later contract starts from that HTTP prototype, from the local-role
conception, or from neither until a validation pass, is open. The 800-character
fallback is not adopted here.

## Already open elsewhere, not re-asked

These remain open because their own pages left them open. Phase One does not
close them and does not add a second question.

- EXO harness enforcement, external-inference authorization, and EXO lifecycle:
  `wiki/doctrine/EXO_1_Canonical_Doctrine.md`
- ECHO loss-of-cognitive-function activation, and the named-model training
  stack as a candidate for supersession:
  `EVO-foundation/EVO_ECHO_FOUNDATION_CONFLICTS.md`, referenced from
  `wiki/doctrine/Echo_5_Visual_and_Execution_Supplement.md` and
  `wiki/doctrine/MOC Intelligence Identity.md`
- A token budget for Soul, Personality, and Navigation: named as unfrozen in
  `wiki/doctrine/EVO_Permanent_Context_and_Navigation_Doctrine.md`
- Curator starting point: asked once, as U6. The page does not also pick a
  model.
- A numeric definition of "sufficiently broad and deep" visual-evolution
  understanding: the owner directed that no threshold be set without research
  (`wiki/doctrine/EVO_Visual_Evolution_Doctrine.md`)
