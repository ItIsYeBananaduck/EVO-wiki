---
title: EVO_Intelligence_Sovereignty_and_Ecosystem_Services
type: concept
tags: ["EVO","EVE","doctrine","sovereignty","commerce"]
sources: ["EVO-foundation/EVO_INTELLIGENCE_SOVEREIGNTY_AND_ECOSYSTEM_SERVICES.md (relocated to canonical wiki per Canonical Documentation Authority instruction)"]
updated: 2026-11-30
---

# Intelligence Sovereignty and Ecosystem Services

**Canonical doctrine. Not an implementation record.** Refines the "always local
inference" doctrine (ADR 0019) by distinguishing **who owns an intelligence** from
**what commercial infrastructure the ecosystem around it may legitimately use**.
The two were previously stated together ("always local, including on authorized
user-owned Anchor devices") in a way that risked being read as "nothing in the
EVO ecosystem may ever touch a network." That reading is corrected here, without
weakening the original sovereignty guarantee for primary personal intelligence.

## 1. Three hosting categories, not one

| Category | Who owns it | Where it runs | Depends on continuous network availability? |
|---|---|---|---|
| **Primary personal intelligence (EVO)** | The individual | Always local, including on authorized user-owned Anchor devices | **No** — this is the guarantee ADR 0019 establishes and this document does not weaken |
| **Organizational intelligence (EVE)** | The organization (school, district, business) | **Organization-controlled infrastructure** — the organization's own servers, not the individual's device and not necessarily LSC Tech's cloud either | Depends on the organization's own infrastructure choices, not on LSC Tech |
| **Ecosystem commercial services** | LSC Tech | LSC Tech-operated cloud | By definition, yes — these are the services that are *supposed* to require connectivity |

**Organization-controlled infrastructure and an LSC-Tech-hosted intelligence
cloud are not the same thing.** EVE may run on a school/district/business's own
servers; this is a deliberate, distinct hosting category from anything LSC Tech
operates centrally — conflating the two would wrongly imply LSC Tech hosts (and
therefore can access) every organization's EVE data by default, which is not the
doctrine.

## 2. What LSC Tech's cloud services are for

LSC Tech may operate cloud services for:

- **Authentication** — account authentication specifically (`EVO_IDENTITY_ARCHITECTURE.md`
  §15's account/device/intelligence-identity/resource-authorization distinction;
  Supabase remains a *candidate*, not selected).
- **Commerce** — billing, subscriptions (EVO Plus and equivalent).
- **Marketplace distribution** — discovery and distribution of trainer services,
  professional Talents, or equivalent offerings across the ecosystem.
- **Authorized professional relationships** — the connective layer that lets a
  client's EVO and a trainer's EVO establish a bounded, consented cross-identity
  relationship (`EVO_ARCHITECTURAL_DECISIONS_PENDING.md` item 15) — the
  relationship's *existence* and *terms* may be brokered centrally even though
  the underlying personal knowledge never leaves local control except through
  that explicit, bounded authorization.
- **Governed collective knowledge development** — aggregation/distribution of
  learning or competence improvements across the ecosystem, under the privacy
  and anonymization constraints existing collective-learning doctrine already
  establishes (§4 below) — not a new, undesigned aggregation mechanism.

## 3. Core local intelligence never depends on these services being reachable

**This is the guarantee that must survive this refinement unweakened.** An EVO's
own persistent identity, accumulated knowledge, and governed execution function
with zero network connectivity. None of the services in §2 are inputs to core
local inference, Method/Talent execution, or Vault read/write — they gate
*ecosystem* capabilities (billing, marketplace visibility, a new professional
relationship being established) layered on top of, never underneath, local
operation. If every LSC Tech service were offline simultaneously, an existing
EVO continues to function for its owner; it simply cannot establish a *new*
billed relationship or appear in marketplace discovery until connectivity
returns.

## 4. Collective learning and aggregate-data distribution — recovered doctrine

**`EVOLORA_MESH_ARCHITECTURE.md`** (wiki) establishes "EVOLoRA Mesh": six LoRA
adapter types layered onto a static base model. The two relevant to collective
learning:

- **U (User)**: on-device, per-user, **never leaves the device**.
- **GU (Global User)**: "aggregated learnings from all users (federated
  learning)... weekly aggregation of user deltas **on Fly.io backend**."
  (T/GT mirror this for trainer-style adapters.)

Established privacy boundary, quoted verbatim: **"User adapters stay on-device"**
— raw personal adapters never cross to the aggregate pool; only weight-*deltas*
feed the weekly federated-aggregation step. This is a real, preserved boundary —
**raw individual data does not become collective data**; only derived,
already-trained deltas do.

**Owner decision, 1 December 2026:** Fly.io is not needed. Whether Fly.io
remains the backend is not an open question. `EVOLORA_MESH_ARCHITECTURE.md`
still names Fly.io. That historical page was not edited. LoRA weight-delta
federation is not the weighting engine. Adaptive intelligence must not depend
on LoRA. If a later mechanism aggregates derived signals for applications other
than EVOmind's behavioral understanding, that mechanism is an engineering
evaluation (`wiki/reconciliation/phase-one/UNRESOLVED_DECISION_REGISTER.md`).
The on-device boundary for raw personal material, quoted above, stays the
historical privacy statement until that evaluation proposes something else.
EVOmind's exclusion of aggregate user data is approved and is not a down-weight
(`EVOmind_Aggregation_Exclusion.md`). The audit found `availability.dart` still
enabling GU. That conflict is recorded and not resolved here.

Apple Private Cloud Compute is not an approved architectural dependency and
not an approved exception to the local sovereignty stated above. Eligibility,
user-paid allowances, quotas, throughput, privacy boundaries, authorization,
background execution, and local fallback are a later technical evaluation.
Nothing in this wiki treats it as required.

## Related

- [[EVOmind_Aggregation_Exclusion.md]]
- [[EVO_Selective_Participation_Doctrine.md]]
- [[EVOLoRA Mesh.md]]

^[wiki/reconciliation/phase-one/RECONCILIATION_MATRIX.md]

Other named collective-learning artifacts found by filename but not read in
full during this round's recovery — `Shard Confidence Weighting.md`, `Template
Selection Mesh.md`, `Teacher Template Sharing Platform.md`, the Swarm-family
docs — are flagged as **found, not yet reviewed**, not as confirmed-absent; a
future round should read them before any further collective-learning design
work, not assume `EVOLoRA Mesh` is the complete picture.

## 5. What this document does not do

It does not select Supabase or any other specific authentication vendor. It does
not design EVE's organization-infrastructure hosting mechanics, the
professional-relationship brokering protocol, or any new collective-learning
aggregation scheme. It does not implement anything. It corrects a doctrine
ambiguity (local sovereignty vs. commercial infrastructure were conflated) and
states the boundary precisely so future design work has it to build against.
