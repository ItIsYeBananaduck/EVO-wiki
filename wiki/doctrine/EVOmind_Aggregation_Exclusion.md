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

This exclusion is intentional and approved. Understanding develops through the
individual's personal patterns, observations, context, history, and feedback.
Aggregate user data is excluded from personalized behavioral, physiological,
and emotional interpretation. It is not admitted at a reduced weight.

The read-only audit did not find this exclusion in earlier doctrine or in
legacy or foundation code. `availability.dart` lines 46–86, at legacy EVO
`845047c3e8eb1dfa99729c08ae4335007b651244`, still sets GU to 1 for several
account roles. That is evidence the exclusion is not implemented. It does not
define a reduced weight, and it does not reopen the exclusion.

"Aggregate user data" includes the historical Global User source and any later
mechanism that would feed other EVO users' data into this individual's
behavioral understanding. Fly.io is not required for that question. The
weighting engine must not depend on LoRA. See
`EVO_Intelligence_Sovereignty_and_Ecosystem_Services.md`.

## What is already doctrine, and is retained

`EVOmind — Signal Model.md` lines 29–35: signals do not define meaning. Meaning
is learned through baseline comparison, context, and user feedback. Lines
64–66: baseline is that individual's rolling baseline, with no formula. Lines
155–163: deviation is relative to it. Lines 228–235: do not treat derived
signals as truth, do not train on unresolved ambiguity, and do not override
the user with a signal inference. This page does not add a numeric baseline
rule and does not turn "confidence-weighted" into a coefficient.

`Alice-Limits.md` lines 21–26: no diagnosis, no clinical advice, no assigning
relationship blame, no coaching how to respond, and no acting as a therapist.
Those limits stay in force inside EVOmind, including in Therapy Mode.

`EVOmind_Therapy_Mode_and_Research_Hypothesis.md` lines 18–33: Therapy Mode, as
the owner described it, is local, session-scoped, and one-way toward a
therapist, still bound by Alice-Limits. The audit found no runtime. The page
does not authorize implementation. Lines 37–48: the baseline hypothesis is not
a validated physiological-to-emotional mapping.

`EVOmind — Adapter Behavior.md` lines 64–72 and 197–203: no adaptation on raw
signals, unresolved ambiguity, or a single emotional event. A user correction
overrides interpretation. The adapters it describes are LoRA-style, and no code
for them was found. Its treatment of an unchallenged pattern as confirmed is
superseded by `EVO_Journal_Doctrine.md`: silence is not confirmation. The rest
of the page stays.

## What this page does not decide

No third evidence class is created. Still open, for the owner:

- established psychological knowledge
- guidance from the individual's own professional
- tentative Therapy Mode observations

Those are not aggregate EVO user data, and they are not answered by the
exclusion. The constraints in the section above still apply. The open item is
`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md`.

EVE's institutional aggregates stay cohort reporting under identity isolation.
They are not a feed into EVOmind's model of one person.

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
