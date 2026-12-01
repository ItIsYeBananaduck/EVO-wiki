---
title: EVOmind Aggregation Exclusion
type: concept
tags: ["EVO","EVOmind","doctrine","privacy"]
sources:
  - wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md
  - wiki/doctrine/EVOmind — Signal Model.md
  - wiki/doctrine/EVOmind_Therapy_Mode_and_Research_Hypothesis.md
  - wiki/doctrine/Alice-Limits.md
updated: 2026-12-01
---

# EVOmind Aggregation Exclusion

This exclusion is the owner-approved Phase One direction. The read-only audit
did not find it in earlier doctrine or in legacy or foundation code. It is not
a recovered invariant, and the code is not a decision to drop it.

EVOmind is the only EVO application that does not use collective user
aggregation to establish personalized behavioral understanding.

Its understanding of an individual's behavioral, physiological, and emotional
patterns is based on that individual's own patterns, context, history, and
feedback. Aggregate user data is excluded from that purpose. It is not admitted
at a reduced weight.

"Aggregate user data" includes the historical Global User adapter
(`EVOLoRA Mesh.md`, `EVOLORA_MESH_ARCHITECTURE.md`: population-level response
trends, federated user deltas) and any later mechanism that would feed other
EVO users' data into this individual's behavioral understanding.

`flutter_app/lib/features/evolora_mesh/availability.dart` lines 46–86, at legacy
EVO `845047c3e8eb1dfa99729c08ae4335007b651244`, still sets GU to 1 for several
account roles. That is evidence the exclusion is not implemented. It does not
define a reduced weight to use instead.

The on-device boundary for a user's own adapter, and the open question of
whether federation runs on Fly.io, are unchanged and are not decided by this
exclusion. See `EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md`.

## What is already doctrine, and is retained

`EVOmind — Signal Model.md`: signals do not define meaning. Meaning is learned
through baseline comparison, context, and user feedback. Baseline is that
individual's own rolling baseline. Deviation is relative to it, not an absolute
population cut. This page does not add a numeric baseline rule. The signal
model's own "weighted outputs" and "confidence-weighted" baseline are
qualitative descriptions in that page. This page does not turn them into
coefficients.

`Alice-Limits.md`: EVO does not diagnose mental-health conditions, does not give
clinical advice, and does not act as a therapist. Those limits stay in force
inside EVOmind, including in Therapy Mode.

`EVOmind_Therapy_Mode_and_Research_Hypothesis.md`: Therapy Mode, as the owner
described it, is local, session-scoped, and one-way toward a therapist. The
longitudinal baseline hypothesis is a research hypothesis, not a validated
clinical capability. The audit found no Therapy Mode runtime. This exclusion is
compatible with that page. It does not validate the hypothesis, and it does not
authorize an implementation.

`EVOmind — Adapter Behavior.md` still requires interpretation before adaptation,
and still records a user correction as a correction event. Its treatment of an
unchallenged pattern as confirmed is superseded by `EVO_Journal_Doctrine.md`:
silence is not confirmation.

## What this page does not decide

No page reviewed in this reconciliation distinguishes, for EVOmind,
established psychological knowledge and a specific professional's guidance from
aggregate EVO user data. Aggregate user data is excluded. Whether a body of
established psychological knowledge, or guidance from the individual's own
professional, may inform EVOmind is not answered here. It is recorded in
`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md`.

EVE's institutional aggregates (`ADR-002 - Authority Separation Doctrine (Alice vs EVE).md`,
`Reporting - Statistical Neutrality.md`) are a different system. They are
cohort reporting under identity isolation. They are not a feed into EVOmind's
model of one person, and this page does not open that feed.

## Related

- [[EVOmind — Signal Model.md]]
- [[EVOmind — Adapter Behavior.md]]
- [[EVOmind_Therapy_Mode_and_Research_Hypothesis.md]]
- [[EVOmind_Canonical_Definition.md]]
- [[Alice-Limits.md]]
- [[Application_Intelligence_Profiles.md]]
- [[EVOLoRA Mesh.md]]
- [[EVOLORA_MESH_ARCHITECTURE.md]]
- [[EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md]]
- [[ADR-002 - Authority Separation Doctrine (Alice vs EVE).md]]
- [[Reporting - Statistical Neutrality.md]]
- [[EVO_Journal_Doctrine.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
