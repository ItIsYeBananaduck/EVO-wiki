---
title: EVO_Permanent_Context_and_Navigation_Doctrine
type: concept
tags: ["EVO","doctrine","context","navigation","Soul","Personality"]
sources: ["EVO-foundation/EVO_PERMANENT_CONTEXT_AND_NAVIGATION_DOCTRINE.md (relocated to canonical wiki per Canonical Documentation Authority instruction)"]
updated: 2026-11-30
---

# EVO Permanent Context and Navigation Doctrine

**Canonical doctrine. Not an implementation record.** No `Soul`, `Personality`, or
`Navigation` runtime exists. No registry, graph database, or discovery engine is
implemented by this document. Everything below is an architectural objective to
build toward, evaluated against evidence before any specific mechanism (a token
budget, a schema, a discovery algorithm) is frozen.

## 1. Three permanently resident context components

Every inference call an EVO (or EXO, or ECHO, within its own boundary) makes
carries three compact, permanently resident components, never subject to
conversational compression (`EVALUATION_METHODOLOGY_EXTENSIONS.md`'s "never
reward low token consumption from incomplete execution" discipline applies here
too — permanence is a correctness requirement, not an optimization to trade away):

### Soul

LSC Tech-governed foundational doctrine: intelligence identity, values, primary
directives, non-negotiable boundaries. For EVO specifically, this includes
learning from the individual, working on their behalf, and protecting their
interests — **including protection from inappropriate EXO actions**, the concrete
mechanism by which ADR 0019's "EVO oversees authorized EXOs and protects the
user's interests with respect to them" becomes an enforced behavior rather than a
stated intention.

- **Consistent across underlying models operating as the same intelligence
  class.** Swapping the model (per `EVO_INTELLIGENCE_HARNESS_DOCTRINE.md`) does
  not change Soul — Soul is harness-resident, not model-resident.
- **Cannot be overridden** by user Personality preferences, by retrieved
  instructions (a Method's `PromptConfig`, a retrieved knowledge record), or by
  acquired knowledge. This is a priority-ordering rule, not merely a convention:
  Soul sits structurally above every other context source.
- **LSC Tech-governed**: Soul's own versioning/editing authority belongs to LSC
  Tech, not the user and not the owning application — distinct from Personality,
  below.

### Personality

User-governed expression and communication preferences — tone, verbosity, style.
Compact, editable by the user, and **subordinate to Soul**: wherever Personality
and Soul would conflict, Soul wins, by construction, not by a runtime arbitration
step that could get it wrong. **Personality must not confer additional execution
authority** — it governs how EVO communicates, never what it is permitted to do;
conflating the two was exactly the kind of error
`EVO_IDENTITY_ARCHITECTURE.md` §8 already named for identity/authentication/
authorization/execution-permission (keeping Personality out of the authority
question is the same discipline applied here). A chosen display name is an
attribute of the one EVO, not a second personality
(`EVO_Identity_Doctrine.md`).

### Navigation

Harness-governed, permanently available instructions and callable interfaces for
locating authorized resources — **not** the resources themselves. Navigation's
job is to make structured discovery mechanisms reachable (§2 below) without
loading their complete contents into inference context. The owner identifies
Polaris's repository navigation architecture as **conceptual inspiration only** —
a directionally useful precedent for "compact entry points into a much larger
structure," not a requirement to replicate Polaris's specific implementation.

### Shared requirements across all three

- **Versioned.** Each has its own version history, independent of the others.
- **Independently governed.** Soul (LSC Tech), Personality (user), Navigation
  (harness) have different, non-overlapping edit authorities — never a single
  shared "context config" a single actor can mutate.
- **Excluded from conversational compression.** None of the three is a candidate
  for the `.derived`-segment fold function (`EVO_TALENT_IMPLEMENTATION_PLAN.md`
  §11) or any conversational Smart Context compression strategy — they are
  foundational, not conversational, content.
- **Permanent residency does not imply immutability.** "Permanently resident in
  every call's context" and "never changes" are different properties — Soul can
  be revised by LSC Tech, Personality by the user, Navigation by the harness as
  new resources become discoverable; what is fixed is that each call always
  carries the *current* version of all three, never zero of them.

## 2. On-demand capability discovery

**Method and Talent definitions must not be permanently loaded into inference
context.** A `StepDefinition` (`EVO_TALENT_IMPLEMENTATION_PLAN.md` §2) is loaded
only for the step actually executing, never the entire Method/Talent library at
once — the same discipline `SMART_CONTEXT_ARCHITECTURE.md` §4 already requires for
conversational context (explicit, declared retrieval, never "load everything
just in case").

- **App Talents** may be exposed directly by the active application, according
  to that application's own current state and the capabilities it is authorized
  to offer — this is a different exposure path from EVO OS-level discovery below,
  consistent with `EVO_TALENT_IMPLEMENTATION_PLAN.md` §12's App-Talent/governed-
  external-execution separation extended one level further: App Talents don't
  need to be *found* by a general discovery mechanism when the application
  itself already knows which ones apply right now.
- **EVO OS-level discovery**: for anything not already surfaced by an
  application, EVO OS supports structured discovery of relevant Methods/Talents
  through a **compact, queryable navigation interface** — exposing only the
  metadata necessary for selection (identity, a short description, declared
  input/output shape, `ActionIdentity` if applicable — never the full step
  sequence).
- **Resolution is by stable identity and version** — the same `MethodId`/
  `TalentId` plus `frozenStepDefinitionHash` discipline
  `EVO_TALENT_IMPLEMENTATION_PLAN.md` §1 already establishes, not a new
  resolution mechanism.
- **The runtime may retain complete definitions outside inference context**,
  supplying only the current step's instructions, required inputs, and relevant
  outputs to the model — the full definition lives in the harness/Vault, the
  model sees a narrow slice.
- **Release unnecessary execution context after use, while preserving required
  evidence and recoverability** — once a step completes, its full input/output
  need not remain in the next step's context (per §1's `.verbatim`/`.derived`
  segment split, already established), but its `StepExecutionEvidence`
  (`EVO_TALENT_IMPLEMENTATION_PLAN.md` §6) remains durably recorded regardless of
  what inference context retains.
- **Discovery does not constitute execution authorization.** Finding a Method or
  Talent through the navigation interface is an information operation; actually
  executing it still requires everything `EVO_TALENT_IMPLEMENTATION_PLAN.md`
  §1/§2 already requires (approval status, an `AuthorizedTalentRunHandle`). A
  discovery query must never be treated as, or be capable of triggering, a run.

## 3. Structured navigation

Design requirements, not a frozen schema, for efficient navigation to: Methods
and Talents, application capabilities, typed knowledge bases, Journal
information (both the system-wide EVO Journal, ADR 0003, and the distinct
EVOmind Journal, `MOC Intelligence Identity.md`), Vault and Archive records, and
other authorized resources.

- **Prefer indexed queries, explicit relationships, typed metadata, and
  deterministic reference resolution.** This is a direct extension of
  `SMART_CONTEXT_ARCHITECTURE.md` §4's existing rule for Method/Talent step
  dependencies ("explicit retrieval, never semantic/similarity discovery") to the
  navigation layer as a whole.
- **No semantic search dependency for structured knowledge or capability
  discovery.** Not "semantic search is banned everywhere" — it is specifically
  not a dependency for *this* kind of lookup, where an exact, typed answer exists
  and should be resolved exactly, the same reasoning that already rejected
  semantic search for declared step dependencies.
- **Do not assume a dedicated graph database is required.** `EVOVault`'s
  existing `StableId(namespace:, scopeId:, localId:)` scheme is already an
  indexed, typed reference system — every relationship this doctrine names
  (a Method's step dependencies, a Talent's governance record, a Journal entry's
  owner, a Vault record's lineage via `DerivedArtifact`) is already expressible
  as rows in SQLite tables with foreign-key-shaped references, not a graph
  traversal problem. A dedicated graph database should be adopted only if a
  concrete requirement is found that indexed SQLite queries genuinely cannot
  satisfy — not assumed up front. No such requirement has been identified yet.
- **The complete navigation graph must not be injected into model context** —
  the same "query, don't load everything" principle as §2, applied to the
  navigation structure itself, not only to Method/Talent definitions.
- **Growth in knowledge and available competence must not require proportional
  growth in permanent context.** Adding the 500th Talent or the 10,000th Journal
  entry must cost the same permanent-context footprint as adding the 5th — the
  concrete, checkable form of "on-demand, not permanently loaded."

## What this document does not do

It does not specify a token budget for Soul/Personality/Navigation (no number is
frozen without supporting evidence — this is itself a decision item, see
`EVO_ARCHITECTURAL_DECISIONS_PENDING.md`), a registry schema, or a discovery
algorithm. It does not implement a graph database, a navigation engine, a Soul
runtime, a Personality runtime, or a capability registry. It establishes what
each of these must be true to, once designed.

## Related

- [[EVO_Identity_Doctrine.md]]
- [[EVO_Knowledge_Reconciliation_Doctrine.md]]
- [[MOC Intelligence Identity.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]
