---
title: EVOmind_Therapy_Mode_and_Research_Hypothesis
type: concept
tags: ["EVOmind","doctrine","research","privacy"]
sources: ["EVO_DOCTRINE_RECONCILIATION_REPORT.md", "Alice-Limits.md", "EVOmind — Signal Model.md"]
updated: 2026-11-30
---

# EVOmind Therapy Mode and Research Hypothesis

Records the owner's clarified intent, distinguished explicitly from validated
clinical capability. The literal phrase "Therapy Mode" and a named
one-way/session-scoped reporting spec were not located during a prior recovery
pass (`EVO_DOCTRINE_RECONCILIATION_REPORT.md` §7); this page records the
owner's description so it exists as doctrine going forward, without
fabricating a more detailed historical specification than was actually found.

## Therapy Mode architecture (owner-described)

- **Local**: runs on-device, not dependent on a cloud therapist-reporting
  service.
- **Session-scoped**: observation and reasoning are scoped to the current
  session, not an unbounded standing record.
- **One-way reporting**: any report a therapist receives flows FROM the
  session TO the therapist — never the reverse, and never a live, two-way
  channel the therapist can query on demand.
- **Existing privacy requirements preserved**: `Alice-Limits.md`'s hard
  boundary remains in force — Alice cannot diagnose mental-health conditions,
  cannot give clinical advice, and cannot act as a therapist. Therapy Mode is
  an observation/reporting aid, not a clinical actor.

**This is an architectural description of intent, not a validated or
implemented system.** No Therapy Mode runtime exists. Implementing it is not
authorized by this page.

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
read-only audit of legacy EVO at `845047c3e8eb1dfa99729c08ae4335007b651244`
found no Therapy Mode runtime.

## Related

- [[EVOmind — Signal Model.md]]
- [[EVOmind_Aggregation_Exclusion.md]]
- [[Alice-Limits.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
