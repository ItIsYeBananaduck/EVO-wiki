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

Decision 22, 2 December 2026. Cross-user behavioral, mood, workplace, and
relationship aggregation is no longer required. Aggregate user evidence must
be structurally excluded from personalized EVOmind interpretation before
evidence weighting. Established psychological knowledge remains available for
appropriate educational and supportive purposes. Individual understanding
develops through personal evidence, observations, corrections, and authorized
professional feedback. This does not alter EVE's separately governed
organizational aggregation.

Clarification 2, 7:58 AM CT, 2 December 2026. EVOtraining's authorized use of
GU and GT does not extend to EVOmind. Aggregation eligibility is
application-specific and purpose-specific. This page's structural exclusion
stands. Do not infer that the applications share an aggregate pool, and do
not select an aggregation infrastructure.

Approved on 5:23 PM CT, 1 December 2026, in addition to that exclusion:

- EVOmind establishes an initial personal baseline through extensive
  onboarding.
- Conversational journaling supports longitudinal understanding through
  recurring patterns, contextual relationships, behavioral changes, and the
  individual's feedback.
- The baseline evolves as EVO's understanding of the individual improves.
  This page states no numeric baseline formula.
- Established psychological knowledge and authorized professional guidance may
  inform education and supportive approaches. Personal evidence determines the
  interpretation of the individual's behavioral signals. That is not a third
  evidence class and it is not a weight on aggregate user data.
- Clinical and diagnostic limits in `Alice-Limits.md`, the Signal Model, and
  Adapter Behavior stay in force. They are not weakened.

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

`EVOmind_Therapy_Mode_and_Research_Hypothesis.md`: Therapy Mode is restricted
asymmetric bidirectional communication inside an explicitly authorized local
session. The earlier one-way requirement is superseded. Alice-Limits still
binds it. The audit found no runtime. The page does not authorize one. A
single observation does not establish a confirmed pattern. The effectiveness
of prediction and regulation assessment stays research. The baseline
hypothesis is not a validated physiological-to-emotional mapping.

`EVOmind — Adapter Behavior.md` lines 64–72 and 197–203: no adaptation on raw
signals, unresolved ambiguity, or a single emotional event. A user correction
overrides interpretation. The adapters it describes are LoRA-style, and no code
for them was found. Its treatment of an unchallenged pattern as confirmed is
superseded by `EVO_Journal_Doctrine.md`: silence is not confirmation. The rest
of the page stays.

## What this page does not decide

Clinical limits stay closed: no diagnosis, no clinical advice, no acting as a
therapist. Aggregate user data stays excluded. Established psychological
knowledge and authorized professional guidance may inform education and
support, and personal evidence still determines interpretation. That decision
is recorded above. It does not create a third evidence class. Therapy Mode's
session rules are on `EVOmind_Therapy_Mode_and_Research_Hypothesis.md`. The
effectiveness of prediction and regulation assessment stays research.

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
