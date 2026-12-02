---
title: EVOmind_Therapy_Mode_and_Research_Hypothesis
type: concept
tags: ["EVOmind","doctrine","research","privacy"]
sources: ["EVO_DOCTRINE_RECONCILIATION_REPORT.md", "Alice-Limits.md", "EVOmind — Signal Model.md"]
updated: 2026-12-01
---

# EVOmind Therapy Mode and Research Hypothesis

Records the owner's clarified intent, distinguished explicitly from validated
clinical capability. The literal phrase "Therapy Mode" and a named
one-way/session-scoped reporting spec were not located during a prior recovery
pass (`EVO_DOCTRINE_RECONCILIATION_REPORT.md` §7); this page records the
owner's description so it exists as doctrine going forward, without
fabricating a more detailed historical specification than was actually found.

## Therapy Mode architecture

Approved on 5:23 PM CT, 1 December 2026. This supersedes the earlier
requirement on this page that communication be strictly one-way.

- **Local.** The session runs on the individual's device. It does not depend
  on a cloud therapist-reporting service.
- **Explicitly authorized and session-scoped.** The session has a beginning
  and an end. It is not an unbounded standing channel.
- **Restricted asymmetric bidirectional communication.** EVO may communicate
  direct observations, established personal patterns, and clearly labeled
  tentative observations. The therapist may ask the individual to clarify
  their current experience, submit the individual's reported feelings to EVO,
  provide separately attributed professional observations, identify a
  regulation technique, mark the beginning and end of that technique, and
  provide relevant feedback about the individual's response. EVO may use that
  information to refine its personal understanding.
- **A single observation is not a confirmed pattern.** Provenance and
  uncertainty stay attached. Individual feedback stays distinct from EVO's
  interpretation. A physiological change stays distinct from a reported
  emotional experience.
- **What the therapist does not receive.** Unrestricted Journal access, direct
  authority to modify knowledge, or remote control of EVO. EVO does not leave
  a persistent EVO-generated record on the therapist's device.
- **Clinical limits stay.** `Alice-Limits.md` remains in force. EVO does not
  diagnose, does not give clinical advice, and does not act as a therapist.
  Therapy Mode is not a clinical actor.

**This is approved product doctrine for the session boundary. It is not a
runtime.** No Therapy Mode runtime exists. This page does not authorize one.
The read-only audit of legacy EVO at
`845047c3e8eb1dfa99729c08ae4335007b651244` found none.

## Research hypothesis — not a validated capability

> Longitudinal, individualized, multimodal observation combined with personal
> behavioral baselines may improve emotional-state interpretation relative to
> population-level correlations alone.

This is a **research hypothesis**, recorded as such. It is consistent with,
and not contradicted by, `EVOmind — Signal Model.md`'s existing established
principle: "Signals do not define meaning. Meaning is learned through:
baseline comparison, context, user feedback" — i.e., the existing doctrine
already treats signal meaning as baseline-relative, not population-correlation-
based, which is the same direction this hypothesis points, not a departure
from it.

**What this is not**: an established, validated, or clinically-supported
physiological-to-emotional mapping. No such mapping is established by this
page or by any doctrine recovered so far. Testing this hypothesis, if and when
authorized, is a future research activity, not a current product claim. The
effectiveness of behavioral prediction and of regulation assessment remains
that research question. The session rules above do not approve a prediction
mechanism. The
read-only audit of legacy EVO at `845047c3e8eb1dfa99729c08ae4335007b651244`
found no Therapy Mode runtime.

## Related

- [[EVOmind — Signal Model.md]]
- [[EVOmind_Aggregation_Exclusion.md]]
- [[Alice-Limits.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
