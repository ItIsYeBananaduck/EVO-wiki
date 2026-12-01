---
title: "Phase One decision register"
type: page
tags: ['evo', 'reconciliation']
updated: 2026-12-01
---

# Decision register

Three categories only. Product doctrine is what still needs the owner.
Technical architecture is engineering evaluation. Research is empirical
validation. Physical database layout, model selection, concurrency, schema
design, and a numeric visual-evolution threshold are not owner questions.

Closed by the owner on 1:17 PM CT, 1 December 2026, and no longer open:

- Shared harness for EVO, EXO, ECHO, and EVE, each class keeping its own
  boundaries. The earlier U1 is closed.
- Fly.io is not needed. "Whether Fly.io remains the backend" is not an open
  question. The historical sentence in `EVOLORA_MESH_ARCHITECTURE.md` still
  names Fly.io. That file was not edited.
- EVOmind excludes aggregate user data from personalized behavioral
  interpretation. Exclude, do not down-weight.
- Vault, Archive, Credential Store, and execution storage are logical
  responsibilities. They are not approved physical databases or package names.
- User Journal System and Work Journal System are not superseded and not retired.
- The relevance-count lock is a defect, not a requirement.
- Adaptive intelligence does not depend on LoRA, GGUF layouts, or ENF, VOICE,
  and META.

Conflicts between these decisions and the code are listed at the end. They are
not resolved.

## 1. Product doctrine requiring owner decisions

### P1. Weighting formula, not yet canonical

The owner is leaning toward `base × relevance × availability` because role and
evidence eligibility matter for application profiles. That is not final
approval. The two-factor wiki rule remains the wiki statement. The static
authority table is shown for review in
`EVOLORA_MESH_WIKI_RECOVERY_NOTES.md` as historical recovered values. It is not
approved as the canonical table, and it is not to be made adaptive.

Still for the owner, after that review:

- Whether the three-factor product becomes the canonical rule.
- Whether the recovered table, unchanged, becomes the authority table.
- Each categorical policy in that note, one at a time. Highest weight is not
  assumed to be the right rule for every category. Weekly overload's live
  label, safety's similarity sort, and deload's STOP/CONTINUE path are
  recovered constraints, not approved doctrine.
- `nutritionAdjust`, `recoveryGuidance`, and `generalQuery` have no table row,
  so base weight is 0. The code does not say whether that absence is unfinished
  or an explicit zero-influence policy. That question is unresolved. It is not
  decided here. `planEnvelopeApply` and `planPublishSchedule` have rows and no
  caller. No constraint was invented for them.

The eventual engine must be independently testable without a language model.
Deterministic weighting must require no inference. That requirement is decided.
The implementation is not.

### P2. What may inform EVOmind besides the individual's own data

Aggregate EVO user data is excluded. That part is decided.

Still open, and not a third evidence class:

- Established psychological knowledge, as a body of professional literature.
- Guidance from the individual's own professional.
- Tentative Therapy Mode observations.

Constraints that already exist and are not an answer to those three:

- `Alice-Limits.md` lines 21–26: no diagnosis, no clinical advice, no
  relationship blame, no coaching "how to respond," no acting as a therapist.
- `EVOmind — Signal Model.md` lines 29–35: signals do not define meaning.
  Meaning comes from baseline comparison, context, and user feedback. Lines
  64–66: baseline is a rolling, confidence-weighted model of the user's normal,
  with no formula. Lines 155–163: deviation is relative to that baseline.
  Lines 228–235: do not treat derived signals as truth, do not train on
  unresolved ambiguity, do not override the user with a signal inference.
- `EVOmind — Adapter Behavior.md` lines 64–72 and 197–203: no adaptation on raw
  signals, unresolved ambiguity, or a single emotional event. User correction
  overrides interpretation. The adapters it describes are LoRA-style. No code
  for them was found. Silence is not confirmation
  (`EVO_Journal_Doctrine.md`).
- `EVOmind_Therapy_Mode_and_Research_Hypothesis.md` lines 18–33: local,
  session-scoped, one-way to a therapist, still bound by Alice-Limits, no
  runtime, and the page does not authorize implementation. Lines 37–48: the
  baseline hypothesis is not a validated physiological-to-emotional mapping.

### P3. User Journal System and the MOC citation

`User Journal System.md` describes an Alice-maintained durable-observation
layer the user cannot directly edit. `MOC Intelligence Identity.md` cites that
file in the paragraph that defines the user-owned EVOmind Journal. Both stay.
They are not collapsed. Whether those two descriptions are one store is open.
`Work Journal System.md` stays in force as Connect-owned work learning. It is
not an open retirement question. The comparison is
`HISTORICAL_JOURNAL_RECOVERY.md`.

### P4. EXO governance the EXO page already left open

Who authorizes explicitly external inference, at what granularity, and the
policy for creating and revoking an EXO. The mechanism that records it is
technical, below. `EXO_1_Canonical_Doctrine.md` does not answer these.

### P5. ECHO loss-of-cognitive-function activation

The trigger remains the open question in
`EVO-foundation/EVO_ECHO_FOUNDATION_CONFLICTS.md`, referenced from
`Echo_5_Visual_and_Execution_Supplement.md`. This round does not invent it.

## 2. Technical architecture requiring engineering evaluation

### T1. Physical storage

Vault (original turns), Archive (hot-loadable compressed topics), Credential
Store (secrets and authentication material), and execution storage (records,
outputs, inference manifests, evidence) are logical responsibilities.
`Smart_Context_Storage_Boundaries.md`. Whether they become separate databases,
namespaces, or stay inside the existing `EVOVault` package is an engineering
evaluation. This register does not authorize a rename, a migration, or a
contract change. Atomicity, ownership, authorization, persistence, and recovery
stay.

The earlier U4, as an owner question about physical split, is closed by moving
here.

### T2. Curator implementation

The role is decided: internal, not a class; topic compression and Archive
maintenance; possible extension to Journal and knowledge-base maintenance where
reliability permits. `curator.js` and `distiller.js` are evidence. Model,
concurrency, transport, and whether a later build starts from that HTTP
compressor are engineering evaluation. The earlier U6 is this item, not an
owner-doctrine question. No genuine product question remains beyond the role
already stated.

### T3. Aggregation mechanism that is not Fly.io and not LoRA

Fly.io is not needed. LoRA weight-delta federation, GGUF layouts, and
llama.cpp scales are not the weighting engine. If some applications other than
EVOmind still aggregate derived signals, the mechanism is an engineering
choice and must not require LoRA. Raw personal conversation and the EVOmind
exclusion are not reopened here. The on-device boundary for raw personal
material remains the historical privacy statement in
`EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md` until an engineering
review proposes a replacement. This round does not design that replacement.

### T4. Mesh defects to repair only after P1

`MeshEngine.select` returns `candidates.first`. `packages/mesh`
`WeightedSelection` requires weighted selection. The relevance count stays 0,
so cold start does not let global sources dominate. Those are defects against
the intended architecture in the recovery notes. Repairing them is
implementation. It waits on P1, and it is not done in this repository.

### T5. Harness, authorization machinery, and schema

One harness is decided. The code that enforces each class's boundary, the
record shape for journal confirmation, knowledge identity, and EXO
authorization storage, and any token budget for Soul, Personality, and
Navigation, are engineering. No token number is set. EVE is not given EVO's
capabilities by sharing the harness.

### T6. Named-model stacks

ECHO's historical model-vendor training stack, and any remaining Qwen-specific
path, are implementation. The weighting engine does not depend on them.

## 3. Research questions requiring empirical validation

### R1. Visual-evolution readiness

No numeric threshold. "Sufficiently broad and deep" is not defined by a count
of applications, a subscription tier, elapsed time, or a Journal length.
Setting a threshold requires research. It is not an owner guess.

### R2. "Sufficient user data" for cold start

The intended rule is qualitative: global systems dominate until sufficient
user data exists, and a source with no relevant signal contributes zero.
The number that would count as sufficient is not in the wiki and is not
invented. The code's lock at zero is a defect (T4), not a research result.

### R3. Therapy Mode hypothesis

Personal baselines may interpret emotional state differently from population
correlations. The Therapy Mode page says this is not a validated mapping.
Testing it, if authorized later, is research. Tentative observations from that
work stay inside P2 until the owner decides their status. No runtime is
authorized by this register.

### R4. Curator reliability for Journal and knowledge bases

Whether the role is reliable enough to maintain the Journal and knowledge
bases is an empirical question. The product permission to do so where
reliability permits is already stated. This item does not pick a model.

## Approved doctrine the code does not implement

Recorded for the later technical review. Not resolved here.

- Four classes share one harness. `EVO_Intelligence_Harness_Doctrine.md` says
  no code implements that harness yet.
- Cold start should let global sources dominate. The relevance lock zeroes
  GU and GT as well.
- EVOmind excludes aggregate user data. `availability.dart` lines 46–86 still
  sets GU to 1 for the roles in the recovery notes.
- Categorical decisions have their own constraints. `decide` still returns the
  first candidate, so weekly overload's live label is the U rule even when GU
  or GT proposed something else.
- Credential Store is the product name for secrets. The historical page and
  the legacy package still say Vault. They were not renamed.
