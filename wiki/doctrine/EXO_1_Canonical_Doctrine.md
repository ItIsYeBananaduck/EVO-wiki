---
title: EXO_1_Canonical_Doctrine
type: concept
tags: ["EVO","EXO","doctrine"]
sources: ["EVO-foundation/docs/adr/0019-evo-exo-echo-identity-doctrine.md"]
updated: 2026-11-30
---

# EXO_1_Canonical_Doctrine

**EXO is a newly introduced intelligence class — no prior EXO doctrine existed
before this document.** Unlike ECHO (see `Echo_1_Canonical_Philosophy.md` and its
companion specs), this is not a recovery or preservation of established doctrine;
it is the first canonical record of EXO, authored from the owner-established
requirements recorded in `EVO-foundation/docs/adr/0019-evo-exo-echo-identity-doctrine.md`.
Any future EXO specification work should treat *this* document as the doctrinal
root, the same role `Echo_1_Canonical_Philosophy.md` plays for ECHO.

## Definition

EXO is a specialized intelligence **created within EVO OS** — not a peer of EVO,
not a second personal intelligence, and not derived from a person the way ECHO is.
Where EVO is the one persistent, evolving, personally-knowledgeable intelligence a
human owns, an EXO is a bounded, purpose-built intelligence.

Clarification 4, 7:58 AM CT, 2 December 2026. The individual who creates an EXO
owns that instance. Their EVO may coordinate and oversee its authorized
delegated work. Ownership, orchestration, and execution authority are separate.
The earlier wording on this page that EVO creates and oversees the EXO is that
oversight relationship. It is not a claim that EVO owns the instance. Creation,
external-inference authorization, and revocation remain the open questions
below.

## Relationship to EVO

- **Not a peer.** The owner's EVO may coordinate and oversee every authorized
  EXO and protects the user's interests with respect to it — an EXO does not
  act as an independent party the user deals with directly and unsupervised.
  Oversight is not ownership and is not execution authority. Clarification 4.
- **Not a knowledge peer either.** An EXO accumulates **domain competence** over
  time (it gets better at what it is for), but never **intimate personal
  knowledge** — the same boundary that keeps EVO's cumulative personal knowledge
  (ADR 0019) from leaking into a bounded, specialized identity that was never meant
  to hold it.

## Inference sourcing — the one identity class permitted external inference

EXO may use **local or explicitly authorized external inference**. This is
deliberate and specific: EXO is the *only* identity class in the EVO/EXO/ECHO set
permitted to use external (non-local) inference at all, and only when that
external use is explicitly authorized — never a default, never silent. EVO itself
is always-local (ADR 0019); ECHO has no independent inference sourcing question at
all (it is conversational/reflective only, over the originating EVO's own
preserved material). This is the one place in the doctrine where "model-independent"
foundation architecture and a *specific* allowed deviation from local-only meet —
flagged explicitly rather than left as an implicit exception.

## Restricted knowledge and execution scope — enforced by the harness

An EXO's knowledge and execution scope are **restricted by the harness**, not by
convention, not by the EXO's own self-restraint, and not by a prompt instructing it
to behave. This mirrors the governed-execution discipline already established for
Methods and Talents (`EVO_TALENT_IMPLEMENTATION_PLAN.md`): a boundary that can be
talked around by a sufficiently persuasive conversation is not a boundary. The
mechanism by which the harness enforces this is not designed in this document —
this is doctrine, not an implementation plan — but the requirement that *some*
structural mechanism (not a social one) must enforce it is canonical from the
moment this document exists.

## Visual form

- **Permanent orb/blob visual form.**
- **No character evolution.** An EXO looks the same for its entire lifetime,
  unlike EVO, which evolves with the individual over time (ADR 0019). This is a
  deliberate visual signal distinguishing "a bounded tool EVO created" from "the
  individual's own evolving personal intelligence" at a glance, without requiring
  a user to inspect anything else to tell the two apart.
- The permanent orb/blob form, EVO's own evolving form, and ECHO's frozen final
  form are intended to share one deterministic, capability-aware animation
  architecture — recorded as a **future product requirement only** (ADR 0019),
  not designed or implemented by this document.
  `EVO_Visual_Evolution_Doctrine.md` states the three modes for EVO and leaves
  the permanent orb as EXO's form.

## Open questions this document does not resolve

- The exact harness mechanism enforcing knowledge/execution restriction.
- The exact authorization flow for "explicitly authorized external inference" —
  who authorizes it, at what granularity, and how that authorization is recorded
  and later verifiable (this is the same class of problem
  `EVO_IDENTITY_ARCHITECTURE.md` addresses for conversation/talent-run ownership;
  an EXO's inference-sourcing authorization is a natural future extension of that
  architecture, not solved by it today).
- Creation, lifecycle, and revocation mechanics for an EXO itself (ADR 0019 does
  not specify these, and this document does not invent them).

These are named as open questions rather than answered, consistent with this round's
instruction that this is a documentation-only deliverable. Who authorizes
external inference, and the policy for creating and revoking an EXO, remain
product questions. The recording mechanism is technical evaluation. See
`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md`.

## Related

- [[MOC Intelligence Identity.md]]
- [[EVO_Visual_Evolution_Doctrine.md]]
- [[EVO_Intelligence_Harness_Doctrine.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
