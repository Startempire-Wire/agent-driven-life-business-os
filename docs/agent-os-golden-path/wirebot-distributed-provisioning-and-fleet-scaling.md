# Wirebot distributed provisioning, customer-owned infrastructure and fleet scaling

**Status:** owner direction recorded (2026-12-02; recovered 2026-12-04); implementation and candidate topology under review.  
**Version:** 0.1.0 — proposed canonical extension to the [Golden Path](../../AGENT_OS_GOLDEN_PATH.md), subject to [Owner Authority Constitution](../../OWNER_AUTHORITY_CONSTITUTION.md).  
**Scope:** public-safe logical/commercial architecture for Wirebot.chat, Wirebot Go and independent customer installations. This is not a purchase order, capacity commitment, new entitlement, production authorization, or claim of operational readiness. Private account/host facts, cost inventory and customer evidence stay in the restricted owner records.

## 1. Owner directives — mandatory design boundaries

- DP-01 **Wirebot is a software/agent-operations business, not a hosting provider.** Do not sell or default to operator-owned compute tenancy, bulk-purchase infrastructure for buyers, resell provider/network subscriptions, or make the operator responsible for a growing fleet's compute bills. Distinguish running the common commercial/client services from hosting buyers' agents or data. Managing a buyer's infrastructure within consent is not selling that infrastructure.
- DP-02 Prefer customer-owned and customer-paid compatible infrastructure: adopt an existing qualified customer environment, or let the buyer approve and pay their provider directly. Bind the actual owner principal, provider account, resource and revocable delegated authority. No blanket root grants or customer credentials in commercial/client systems. Never place a buyer on the founder's reference runtime or production hosts as fallback. Customer-owned private mesh where required, not a resold or operator-funded network subscription. Select no paid or free plan based on unsupported commercial rights.
- DP-03 Reuse and qualify existing services/Cloudflare capabilities before any additional procurement. No new operator VPS purchases or automatic operator-host capacity expansion under this direction. Existing operator hosts are not retail placement capacity. No provider provisioning bill or account may be silently shifted to Wirebot.
- DP-04 Standard onboarding is founder-free: commercial offer -> verified payment and exact grant -> protected owner binding -> approved target -> signed, compatible installation -> private runtime admission -> first authorized useful result -> Go interaction/recovery. Keep exact original 111-step installer and Golden Path dependencies, expression deltas, voluntary source grants and component ownership. A founder meeting, full App, Discord/Network membership or Care+ is not a standard gate.
- DP-05 Go is the first standard customer operating surface. It accesses the correct independent runtime; common front door does not imply common runtime, data or inference budget. Preserve same account, purchase, runtime, rights and receipts for later App adoption; no forced reinstall/repurchase or founder fallback.
- DP-06 Full Sovereign retains dedicated customer VPS, customer-controlled private mesh and owner-controlled local body. The separately contracted private/on-premises path remains distinct ($250,000 minimum for on-premises per owner direction); no implication that retail includes enterprise commissioning.
- DP-07 Portable lifecycle: cancel Wirebot billing/grants and revoke delegated access; keep customer-owned provider account, resources and data intact. Export/migrate with consent and verified restore, rollback, audit and work deduplication. Customer independently controls provider cancellation. No silent infrastructure deletion or recurring charges.
- DP-08 Progressive release: qualify each offer and actual delivery lane, then monetize independently useful increments with truthful availability and pending entitlements. Wirebot One is a bounded offer, not a sixth Expression; no invented license or mandatory dependency. A missing unrelated lane must not block verified offer-level first value. No sale of an unqualified delivery promise.

## 2. Qualification candidates — not approved implementation choices

| Candidate | Required investigation / decision |
|---|---|
| Existing Cloudflare services for public edge, identity-aware routing, coordination/receipts or stateless control-plane functions | Inventory current subscribed capabilities, limits, security, isolation, costs, data residency, service terms and durability; use existing services where proven. No paid upgrade or binding production placement by implication. |
| Customer-owned VPS (OVH is a candidate) or eligible existing customer host | Compare API/account enrollment, direct billing, regional availability, allowed delegated scopes, compatible OS/arch, resource lifecycle and provider receipts. Provider choice is replaceable; do not hardcode a new universal VPS prerequisite. |
| Containerized runtime inside the customer boundary | Qualify per offer/Expression, including persistent volumes, network isolation, backup/restore, resource sizing, image signing, upgrade and recovery. Containers are packaging, not permission to co-host unrelated buyers. |
| Cloudflare Containers or other runtime execution | Candidate only. Prove persistent agent, memory, process lifecycle, mesh access, cold starts, volume/durability, compatibility, isolation and cost. No claim that it can replace a persistent VPS or run every Expression. |
| Shared public Go presentation/control plane vs private per-customer Go delivery | Qualify both where appropriate. Shared UI/routing may be suitable if it exposes only authenticated scoped routing and minimal necessary state; runtime placement remains customer-owned and isolated. Do not mandate duplicate per-customer frontends or move customer data into a shared host without approval. |
| Private networking | Prefer customer-owned Tailscale where eligible; customer handles any required provider plan, no Wirebot resale or cost assumption. Qualify actual terms and account ownership; keep provider-neutral private-mesh contract. |

Existing historical managed-isolated delivery is **not** a blanket retail placement authorization: keep as disabled/unqualified unless independently qualified and explicitly owner-approved consistent with DP-01. A provider-managed customer account is distinct from Wirebot-funded hosting. Do not silently delete existing delivery types or reclassify them as released. Reconcile conflicting historical wording in its source owner.

## 3. Logical boundaries and canonical owners

```mermaid
flowchart TD
  C[Customer and owner principal] --> W[Wirebot.chat commerce / Your Wirebot]
  W --> M[Merchant issuer: order, grant, renewal]
  M --> I[Installer and Golden Path: protected commissioning]
  C --> P[Customer provider account / existing host]
  I -->|scoped delegation and verified resource binding| P
  P --> R[Independent customer runtime and data]
  R -->|authenticated owner-bound admission| G[Core gateway / runtime registry]
  W --> U[Go common or private client]
  U -->|exact owner, purchase, runtime and scope| G
  G -->|authorized interaction only| R
  R --> E[Source-owned effect, receipt and owner acceptance]
  E --> U
```

Website owns offer/journey projection; merchant owns order/license and recovery; Installer owns provider/adoption orchestration and release/target binding; component owners own native installation and receipts; Core owns runtime admission, partner identity, gateway, routing and maintenance authority; Go consumes those scoped contracts and never becomes another agent, provider account, merchant or task/memory authority. Focusa owns governed work/evidence, UIAI owns computer execution, and source systems own effects. SOVOS owns cross-product requirements; portfolio architecture is a navigation/evidence consumer. Do not create a competing provider control plane or second installer if source-owned adapters already exist.

## 4. Required lifecycle and acceptance (implementation obligations)

| ID | Required proof |
|---|---|
| DP-A01 | Exact offer and receipt recovery, one charge/grant, protected owner identity; no duplicate checkout after drop-response. |
| DP-A02 | Existing target adoption and new customer-funded target: verified account/resource owner, compatible readback, explicit quoted order approval only if needed, idempotency key, reconcile uncertain provider result before retry; no operator spend or founder fallback. |
| DP-A03 | Signed release and exact Expression/BOM on approved OS; health and restart receipts; original installer graph preserved; no unrelated source consent or Go installation blocks earliest authorized value. |
| DP-A04 | Two unrelated customer principals and installations: independent credentials, data, volumes, jobs, endpoints, routing and access; negative cross-owner tests and expired/revoked grants; Go denies unbound routes and never falls back to reference runtime. |
| DP-A05 | First useful authorized source effect, receiver readback and acceptance; same-buyer Go Talk, reload, reconnect, result/continuation without duplicate effect. Separate first mission and Go milestones. |
| DP-A06 | Restart, provider delay, partial installation, revoked access, expired entitlement, network partition and unknown effect recovery; resume from trusted receipts, bounded retries and clear actionable failure; no silent stop or duplicated paid operation. |
| DP-A07 | Versioned staged update, health checks, rollback and clean target restore (measure RPO/RTO rather than assert); verify independent customer grants, routine state, and no double execution during migration. Care+ remains optional and rights-scoped. |
| DP-A08 | Cancel/license revoke: preserve customer account, data, infrastructure and independent lifetime rights; export, revoke only authorized grants, no provider resource deletion; later re-enrollment/recovery. |
| DP-A09 | Scale proof without purchasing infrastructure: model 1, 10, 100, 1,000+ independent installations with synthetic registry and rate-limited simulations/load checks; measure control-plane limits, provisioning queue/backpressure, retries, observability, cost per active customer and failure isolation. No claim of live capacity based on synthetic results. |
| DP-A10 | Offer-level cost/terms and support boundaries verified: buyer pays provider, Wirebot collects software/services only; any shared edge/control-plane operating cost measured separately; no zero-cost assumption or cross-subsidy of customer compute. |

Start with a disposable independently authorized customer-funded installation only when ordering authority and exact quote are present; then a second independent buyer-like installation to verify isolation. Use existing test accounts or simulations before spending. Neither a documented path nor a mock is a live acceptance receipt. Record source/head, test command, result, sanitized receiver evidence, gap owner and next authorized action. No production changes or paid tests are authorized by this document.

## 5. Handoff and maintenance

Audit actual code, active PRs, current deployments and provider capabilities; map each DP/DP-A ID to exact owning file/symbol, existing adapter, current state (specified / implemented / installed / exercised / accepted), missing code and acceptance evidence. Reuse incumbent implementation branches; amend source-owned contracts, not duplicate graphs. Delegate ready work immediately within existing grants; provider authorization, actual charges, production cutovers and architectural candidate promotion require appropriate owner authorization. Missing unrelated dependencies do not stop independent authorized work. Report exact unsupported path with next action.

Review this alongside the Golden Path, the existing runtime BOM and portfolio-wide architecture map. The server-agent reviewer must reconcile private host exclusions and provider qualification evidence in restricted records; publish only safe abstract dispositions. Do not present infrastructure qualification as a blanket release gate for already verified independently useful offers.
