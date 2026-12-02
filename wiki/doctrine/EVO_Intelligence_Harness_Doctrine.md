---
title: EVO_Intelligence_Harness_Doctrine
type: concept
tags: ["EVO","EXO","ECHO","EVE","doctrine","harness"]
sources: ["EVO-foundation/EVO_INTELLIGENCE_HARNESS_DOCTRINE.md (relocated to canonical wiki per Canonical Documentation Authority instruction)"]
updated: 2026-11-30
---

# EVO Intelligence Harness Doctrine

**Canonical doctrine. Not an implementation record.** Everything below describes an
architectural objective — what must be true once the harness exists — never a
claim that it is already built, tested, or validated. Where this document
references `EVO-foundation` code that already exists (`EVOModelAbstraction`'s
protocol family, `EVOProviderAFM`), it does so only to show the objective is
grounded in a real, working precedent, not to claim the full doctrine below is
already implemented by that code.

## The core claim

**Intelligence identity is independent of the underlying inference model.** An
EVO, EXO, or ECHO is not "whichever model happens to be running it" — it is a
persistent identity (`EVO_IDENTITY_ARCHITECTURE.md`), a body of acquired knowledge
and competence, a governance record, and a continuity of relationship with its
owner. A model is an interchangeable reasoning component underneath that identity,
not the identity itself.

## Division of responsibility

| Belongs to the architecture (the harness) | Belongs to the model |
|---|---|
| Persistent knowledge (the Journal, the EVOmind Journal, acquired domain competence) | Reasoning over a given input |
| Acquired competence (a promoted Talent's frozen step definition and governance status, `EVO_TALENT_IMPLEMENTATION_PLAN.md`) | Interpretation of ambiguous or open-ended input |
| Governance (Method approval, Talent promotion/revocation, execution-scope boundaries) | Generation of text, structured output, or a decision within a step's declared scope |
| Continuity (identity persists across sessions, devices, and model swaps) | — nothing persists in the model between calls; every call this research program has built is a fresh session, never a reused one (`EVOProviderAFM`'s own established pattern) |

**The harness provides deterministic, repeatable, governed operational behavior.**
This is not a new claim — it restates, as doctrine, what `EVOVault`'s atomicity
guarantees (ADR 0016-0018) and `ConversationRuntime`'s non-deviation discipline
already demonstrate in working code: the *behavior around* a model call (ordering,
atomicity, ownership, non-skippable steps) is enforced by the harness, never left
to the model to get right by being well-instructed.

## Model replacement must not replace identity, invalidate Talents, or expand authority

Three specific, checkable guarantees:

1. **Model replacement must not inherently replace intelligence identity.**
   Swapping the model an EVO reasons through does not create a new EVO, does not
   reset its `PrimaryEVOIdentity` (`EVO_IDENTITY_ARCHITECTURE.md` §4), and does
   not sever its relationship to the individual's accumulated knowledge.
2. **Model replacement must not invalidate acquired Talents.** A promoted
   Talent's `frozenStepDefinitionHash` (`EVO_TALENT_IMPLEMENTATION_PLAN.md` §1)
   certifies a step sequence, not a model. Swapping the model that executes a
   step does not un-promote the Talent — though it may change the step's
   *reasoning quality* (next section), which is a different, independently
   evaluated question.
3. **Model replacement must not expand execution authority.** A step's
   `allowedTools`/`ActionIdentity` (`EVO_TALENT_IMPLEMENTATION_PLAN.md` §5) are
   harness-enforced boundaries, not something a more capable model earns the
   right to exceed by being more capable. A "smarter" model executing the same
   step has exactly the same tool grant as a less capable one did.

## Reasoning-quality differences are real and must be evaluated, not assumed

This doctrine does **not** claim every model performs identically once wrapped by
the harness — the opposite. `COGNITIVE_EVALUATION_FINDINGS.md`'s own Round 3
findings (a 135M checkpoint failing structured tasks two different engines both
failed identically) are the concrete precedent: the harness's job is to make
*operational* behavior uniform (atomicity, ownership, step ordering), never to
paper over or assume away genuine differences in a model's *reasoning* capability.
Any claim that a given model is "good enough" for a given Method/Talent/
conversational role requires its own evaluation, on its own evidence, the same
discipline this research program's provider-evaluation rounds already established
— this doctrine does not grant a pass to skip that evaluation for a future model
swap.

## EVO, EXO, ECHO, and EVE — one harness, different boundaries

EVO, EXO, ECHO, and EVE sit on one underlying intelligence harness: the same
identity architecture, governance primitives, and deterministic operational
guarantees. Sharing that harness does not give them identical capabilities or
unrestricted access. Each class keeps its own governed ownership, capability,
authorization, knowledge, and deployment boundaries. The boundary is enforced
by that harness, not by a separate mechanism per class.

- **EVO**: individual-owned. Always-local inference. Knowledge accumulation
  within its owner's authorization. Oversees EXOs.
- **EXO**: owned by the individual who creates it. That person's EVO may
  coordinate and oversee authorized delegated work. Ownership, orchestration,
  and execution authority are separate. Clarification 4, 7:58 AM CT,
  2 December 2026. Local inference, or external inference only when explicitly
  authorized. Harness-restricted knowledge and execution. No intimate personal
  knowledge. Creation, external-inference authorization, and revocation stay
  unresolved.
- **ECHO**: independently authorized knowledge at creation only. No knowledge
  acquisition after activation. Clarification 5. No execution authority, no
  communication with any other identity. It reflects over already compiled
  material. Activation triggers stay unresolved.
- **EVE**: organization-owned. Operates within authorized organizational
  infrastructure. Anonymity, identity rotation, organizational isolation, and
  ADR-002 authority separation stay. EVE does not receive an individual's
  private EVO knowledge by sharing the harness. No visual form for EVE is
  stated here.

## Phase One

The shared harness is decided. `EVO_Identity_Doctrine.md` states the one-EVO
rule and the class boundaries this harness has to carry. ECHO's limits and
EVE's separation are not weakened.

Clarifications 4 and 5, 7:58 AM CT, 2 December 2026, are the EXO and ECHO
bullets above. The shared harness remains approved doctrine. Foundation ADR
0019 staying Proposed is a documentation-status item for that repository,
recorded in the decision register. This page does not edit foundation.

## Related

- [[MOC Intelligence Identity.md]]
- [[EVO_Identity_Doctrine.md]]
- [[EVO_Permanent_Context_and_Navigation_Doctrine.md]]
- [[EXO_1_Canonical_Doctrine.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]

## What this document does not claim

It does not claim `EVOModelAbstraction` already implements every guarantee above
— it implements the *protocol* for provider independence (confirmed,
`EVO_FOUNDATION_PLAN.md` §3.4), not the identity-continuity, Talent-invalidation-
resistance, or authority-non-expansion guarantees this document adds as doctrine
for a harness that does not exist as a complete system yet. It does not design
`EVOIdentity`'s or `EVOMethodsTalents`' implementation (both remain design-only,
per `EVO_IDENTITY_ARCHITECTURE.md` and `EVO_TALENT_IMPLEMENTATION_PLAN.md`'s own
gates). It authorizes no code.
