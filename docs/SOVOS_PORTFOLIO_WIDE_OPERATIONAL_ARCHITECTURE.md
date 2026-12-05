# SOVOS Portfolio-Wide Operational Architecture

**Status:** INCUBATING — iterative architecture map and review record, not new normative authority  
**Revision:** 0.1.0 (2026-12-04, America/Los_Angeles)  
**Purpose:** make the entire founder-built software estate legible to the owner, Operating Partner, project Foremen, server agents and independent reviewers. Explain how independently owned products can cooperate across Life AND Business, where their implementations differ from their intended composition, and which existing sources must be consulted before acting.  
**Scope:** public-safe logical portfolio map; exact installed versions, private repository evidence, account/tenant bindings, network topology and credentials stay with authorized restricted sources.  
**Review state:** initial repository-derived synthesis; server-side reconciliation outstanding. No architecture changes, activation, installations, charges, sends or production cutovers are authorized by this document.

## 1. Authority and reading order

SOVOS means **Sovereign Operations System**, formerly ADLBOS. It is the owner-rooted doctrine and portable information/operating architecture, not a standalone runtime, centralized ledger, product SKU or executable.

Read the existing authorities rather than reconstructing them here:

| Concern | Controlling source |
| --- | --- |
| Owner authority, delegation, cryptographic grants | [Owner Authority Constitution](../OWNER_AUTHORITY_CONSTITUTION.md), [Cryptographic Authority Profile](../CRYPTOGRAPHIC_AUTHORITY_PROFILE.md) |
| Product ownership and current topology | [Current Ecosystem Architecture](../CURRENT_ECOSYSTEM_ARCHITECTURE.md) |
| Meaning, source, revision, evidence, uncertainty | [Information Infrastructure](../SOVOS_INFORMATION_INFRASTRUCTURE.md), [Cross-Product Seam Contract](../CROSS_PRODUCT_SEAM_CONTRACT.md) |
| Purpose, human altitude, capacity and life enrichment | [Human Freedom Doctrine](../SOVOS_HUMAN_FREEDOM_OPERATING_DOCTRINE.md), [Freedom & Leverage](../SOVOS_FREEDOM_AND_LEVERAGE_OPERATING_MODEL.md), [Driverless Business](../SOVOS_DRIVERLESS_BUSINESS_DOCTRINE.md) |
| Agent operations and installation | [AGENTS](../AGENTS.md), [Golden Path](../AGENT_OS_GOLDEN_PATH.md), [server handoff](agent-os-golden-path/SERVER_AGENT_HANDOFF.md) |
| Discovery, workforce composition, routines | [Full-surface discovery](agent-os-golden-path/12-full-surface-business-discovery-audit-and-workforce-inference.md), [Portfolio Business Compiler](agent-os-golden-path/13-portfolio-business-compiler-routine-analytics-and-leverage-progression.md), [Routine Compiler](../SOVOS_ROUTINE_COMPILER_AND_TEMPLATE_LIBRARY.md) |
| Initiative, integrated drives, reinforcement | [Master Loop](02-sovos-master-loop-draft.md), [composition/provenance](09-sovos-master-loop-composable-provenance-and-agent-first-contract.md), [P0 drives](SOVOS_INTEGRATED_DRIVES_AND_REINFORCEMENT_SPEC.md) |
| Commercial work | [Revenue Engine profile](../commercial-work/revenue-engine.v1.json), [commercial work contract](../contracts/operator-commercial-work.v1.schema.json) |
| Runtime software inventory and installation | [Wirebot prototype BOM](agent-os-golden-path/wirebot-prototype-runtime-bom.md), its linked restricted evidence companion, package BOM and existing installer gap register |
| Distributed retail provisioning and fleet scaling | [Owner-directed no-hosting boundary and qualification requirements (SOVOS #56)](https://github.com/Startempire-Wire/agent-driven-life-business-os/pull/56) — independent customer-owned/funded infrastructure, founder-free onboarding, Go runtime binding, no operator retail placement or new VPS; topology candidates require qualification. |
| Repository status and navigation | [Repository Integrity](REPOSITORY_INTEGRITY.md), [Documentation Index](README.md) |

This is a portfolio-level navigation/composition and discrepancy index. It does not create another task graph, inventory of required Wirebot packages, approval authority, memory, scheduler, ontology, product catalogue, deployment manifest or financial ledger. Domain products remain the authoritative sources for their own state and effects. Owner-accepted contracts outrank this synthesis. Do not promote historical or candidate text into new doctrine. If a correction requires a normative change, propose it in its owning contract, with the owner-rooted approval path.

## 2. The operating objective — human freedom, not automation volume

The human owns direction, values, priorities and reserved judgment, remains on the loop with visibility/interrupt/takeover/revocation, enters the loop for genuine exceptions or new authority, and should be outside already-authorized routine operation. The Operating Partner is responsible for portfolio coordination, not personally implementing every engineering task. Foremen own scoped projects/workstreams. Specialists operate their assigned work; a model, session, runtime, worker and body are different identities.

Three connected frontiers govern improvement: **Capacity**, **Economic**, and **Life Enrichment**. Economic returns are one means to owner-valued freedom; not every returned hour or dollar should be reinvested into work. Life and business domains are equal first-class concerns. Personal information remains scoped to consented sources; no inference from weak signals should become an owner's truth.

```mermaid
flowchart TD
  H[Human purpose, owner authority and reserved decisions] --> W[Wirebot Operating Partner and portfolio coordination]
  S[SOVOS doctrine and portable information laws] -. governs .-> W
  S -. governs .-> F[Focusa governed work and cognition]
  W --> P[Portfolio Business Compiler and Workforce Composer]
  P --> F
  W <--> M[Owner-scoped context, portable memory and knowledge]
  F --> R[Foremen, workers, runtime harnesses]
  R --> E[Domain APIs, CLI, UIAI and permitted computer operations]
  E --> D[Independent domain-owned effects and evidence]
  D --> V[Verification, settlement and source-domain acceptance]
  V --> K[Wirebot private leverage and Quiet Kaizen / Perpetua continuity]
  K --> W
  V -. optional projection .-> N[W.I.N.S. and consented network participation]
  K --> L[Capacity, economic margin and life enrichment]
  L --> H
```

Arrows are conceptual responsibility/information paths, not guaranteed live network calls. This is not a centralized pipeline: the product owner admits and settles its own effects.

## 3. Evidence vocabulary and classification

For every component **and every individual seam**, use separate axes. One row can be source-confirmed yet have unknown runtime state.

- **Basis:** A = current controlling architecture or accepted contract; S = inspected repository source/documentation (state exactly which); H = dated historical design; C = proposed or inferred candidate; U = unresolved/discovered only. Multiple labels may coexist.
- **Implementation:** unknown / specified / source implemented / tested at exact source / installed / configured / reachable / exercised / verified outcome / customer-proven. These are distinct observations, not a single monotonic score. Record only what evidence establishes.
- **Disposition:** required by an applicable accepted contract / conditional / selected / independent product / upstream dependency / excluded or historical / unresolved. Do not use portfolio presence as a package entitlement or install instruction.
- **Authority:** owner, environment, business/tenant, source owner, grant and applicable policy; separate reachability, capability, entitlement, activation, consent and current action authority.
- **Evidence:** record exact source revision or immutable link, observation date, method, source-owned reference, redaction classification, independent receiver/effect confirmation, and acceptance criteria. For unknown or private evidence, publish only a safe pointer or classification.

A README may document a product; it does not prove execution, uptime, release quality or an active integration. A passing test is not a production outcome. An external effect is not a source-domain accepted outcome. Missing data is unknown, not zero. A public link is not a grant to disclose private content.

## 4. Portfolio capability index

Stable PA IDs are document anchors for review, **not** new runtime IDs or tasks. Map actual software artifacts through the existing Wirebot SW IDs where applicable. One repository can supply many components; a product may span multiple repositories, and one product can be sold independently without being installed for a Wirebot customer.

The basis column describes the initial review's evidence type, not production readiness. Product source owners named here are logical identities; private source locators and exact SHAs are maintained in their existing restricted records. The server agent is asked to correct ambiguous names, recover omitted owners and identify existing adapters.

### 4.1 Constitutional, cognitive, coordination and interaction components

| ID | Component / canonical owner | Responsibility and boundaries | Basis |
| --- | --- | --- | --- |
| PA-01 | SOVOS | Constitutional, semantic, deployment and cross-product laws; no duplicate runtime/store. | A |
| PA-02 | Wirebot Core / Operating Partner | Owner relationship, portfolio attention, initiative, private leverage, coordination and integration; not global Foreman. Master Loop is its coordinating composition, not a second scheduler. | A/S |
| PA-03 | OpenClaw | Upstream persistent partner harness, channels, native automations; not an entitlement or architecture authority. | A/S |
| PA-04 | Pi and admitted worker harnesses | Individual execution and tools, provider/model selection; identity/authority survive a runtime change. Upstream and first-party extensions distinguished. | A/S |
| PA-05 | Focusa | Projects, Workstreams, Foremen, CRIST, Workpoints, intention/commitment, governed authority, Evidence, receipts, trajectory, metacognition, continuity and recovery. Advisory cognition is not a blanket gate; consequential effects still obey actual authority. | A/S |
| PA-06 | Focusa Silent Sessions | Durable background governed work; part of Focusa, not a new service authority. | S |
| PA-07 | Focusa Workforce | Specialist operations projection and intent surface over Focusa; Wirebot owns Workforce Composer. | A/S |
| PA-08 | UIAI Engine | Canonical approved browser/computer observations, interaction, diagnostics, evidence handles and takeover; does not own project state or all OS enforcement. | A/S |
| PA-09 | Veragensia | Agent Computer/body, runtime placement/enforcement, secure attention and desktop composition; distinguish development targets from deployed profiles. | A/S |
| PA-10 | Context Core / portable memory / knowledge adapters | Situation, context, review and recall; exact writer and source resolution per Core and portable-memory contracts. No second universal memory. | A/S |
| PA-11 | Global Sovereign Workspace / agent skills / Agent-KB | Shared scope-aware operating doctrine, skill discovery and knowledge; exact local/global provenance, load state and canonical owner require reconciliation. | C/U |
| PA-12 | Flow Mesh | Bidirectional coordination across trackers (Asana, Git/Beads, Discord), policy, conflicts, task mapping and event receipts; not a competing Focusa Workpoint store. | A/S |
| PA-13 | MeriFolio | Portable worker identity, verified work records, professional standing, Folios, Seals and Visas; do not confuse with Focusa authority or a model/runtime identity. | A/S |
| PA-14 | Wirebot Go / Wirebot App | Primary initial Go experience, later full App cutover with same owner/partner/runtime/receipts; UI never grants authority. | A/S |
| PA-15 | Voice relay / supported channels / W.I.N.S. | Separate transport, conversation semantics and optional recognition/progression. W.I.N.S. is not required for base private leverage. | A/S |
| PA-16 | Perpetua (two related uses to disambiguate) | SOVOS Perpetua continuous follow-through/feedback concept; separately named Perpetua replayable proof/story and demo project. Confirm actual implementation binding; don't treat either as a new scheduler or the sole receipt authority. | A/S/C |
| PA-17 | Autonomy Garden / Scoreboard / Master Observer | Existing autonomy, observation and measurement efforts; resolve exact owning implementations and contracts. No activity-only scoring or self-awarded outcome. | A/C |

### 4.2 Economic, commercial and research instruments

| ID | Component / source owner | Responsibility and boundaries | Basis |
| --- | --- | --- | --- |
| PA-20 | SendyKit | Agent-native email operations: API/CLI, campaigns, sequences, transactional messaging, provider routing, compliance, health, licensing, analytics; some specs are draft. Sendy core and provider truth remain distinct. | S |
| PA-21 | SendyKit store, WP extension, theme, public docs | Separate store-only commerce, customer-side WordPress adapter, presentation and documentation projections. Canonical product source vs public docs sync; do not deploy store credentials or MU-plugins to customers. | S/U |
| PA-22 | SendyKit financial gateway | Proposed credits, MPP/x402 and issuing channels. Reuse verified patterns only, not a universal payment authority; settlement remains provider/merchant owned. | S/C |
| PA-23 | WPUIAI | Governed WordPress website assembly, client intake, layout rules and design verification. Distinct from general browser execution. | S |
| PA-24 | WPUIAI AI Cloud Admin / AI API | Commerce catalogue, product licensing, paid-truth issuance and setup handoff; separate AI API owner/inference routing still needs verification. | A/S/U |
| PA-25 | WorkRouter | Opportunity discovery, normalization, freshness, matching, routing, pursuit and domain analytics; route acceptance and authority differ from an opportunity match. | S |
| PA-26 | Wirebase | Business/acquisition and counterparty intelligence; early architecture, not a verified live acquisition platform. | S |
| PA-27 | SovPress | Portable publishing, edition/source/rights verification and reusable production. Publishing permission and purchaser rights remain distinct from technical artifact verification. | S |
| PA-28 | The Entrepreneur's Path / Flight Notes and future publications | Independent intellectual property, publishing and distribution assets; book checkout, fulfillment, edition and rights owned by their product/merchant systems. | S/U |
| PA-29 | Startempire Wire Network | Parent/community identity, Ring Leader, Connect, member resources, network synchronization and distribution. Federation/participation opt-in; independently verify component-specific owner. | A/S |
| PA-30 | The Wire / Draftees / staffing / listings / pitch / network PWA | Signals, runnable briefs, opportunity claims, workforce participation and community surfaces. The Wire docs include Wirebot delegation and W.I.N.S. projections; other repository functions remain provisional pending inspection. | A/S/U |
| PA-31 | Focusa Market Lab | Domain-owned financial research, predictions, exact accounting and bounded trading-agent work. Source describes incomplete real-effect qualification; not an authorization to trade or spend. | S |
| PA-32 | SignalOS | Planned proof-backed workrooms and knowledge formation; do not imply current production integration. | S |
| PA-33 | Anothene / Anothenics | Experimental computational substrate and research; Focusa intended to progressively adopt mature primitives. Hypotheses are not verified facts or proof of consciousness. | S |
| PA-34 | Philoveracity / Rework | Company/research and commercialization doctrine, not necessarily a runtime; distinguish prior services, current products and incubating projects. | S |
| PA-35 | Other historical, experimental and supporting repositories | Includes archived/forked learning repos, legacy plugins, experimental OS projects and minor utilities; triage by actual capability, current source owner, consumers and relevance rather than deleting or promoting by name. | U |

### 4.3 Host, build, lifecycle, operational safety and access

| ID | Component / source owner | Responsibility and boundaries | Basis |
| --- | --- | --- | --- |
| PA-40 | Pvdify | Self-hosted application deployment platform; container, config, releases, scaling and rollback design. Candidate reuse for managed Wirebot workloads only after source/runtime and isolation review. Distinguish native Pvdify daemon from historical Dokku/Podman App Factory plan. | S/H/C |
| PA-41 | Server Guardian | Host-local health, pressure, hygiene, scratch leases, budgets and cleanup evidence. Not the deployment, backup, task or cognition authority. | S |
| PA-42 | Agent Audit | Process/session/Git/filesystem observation; telemetry alone is not proof of accepted work or authority to interrupt. | S |
| PA-43 | Autonomy Guard | Portable controls for unattended workflow safety, delivery and intervention; verify owning consumer, no competing scheduler. | S |
| PA-44 | Wirebot Installer / SOVOS setup tooling | Discovery, signed setup, greenfield/brownfield audit, release, commissioning and readiness. Separate install and subsequent useful result. | A/S |
| PA-45 | Wirebot Provisioning | Tenant/membership lifecycle adapter and acknowledgment of downstream transitions. Not itself proof of isolated runtime readiness. | A/S |
| PA-46 | Wirebot Website / merchant and licensing integrations | Offer catalogue, purchase, entitlement and setup handoff through verified owning merchant/issuer. Price display, signed entitlement, admission and fulfillment differ. | A/S |
| PA-47 | Wirebot Platform State | Discovered repository; exact owner, purpose, writer/consumer and implementation state unresolved. | U |
| PA-48 | Focusa Operators Portal | Portable client/operator interface independent of the Chief of Staff runtime; source documents prospective deeper primitive integration. | S |
| PA-49 | Authentication and model-provider helpers | OpenAI Auth Bridge, Pi OpenRouter extension and analogous wrappers; inventory as conditional/historical until exact installed provider and authorization verified. | S/C |
| PA-50 | Wiki/knowledge CLI and supporting service adapters | Wiki.js, approved knowledge/tool wrappers and first-party helpers; actual source/use/custody must be checked. | S/C |
| PA-51 | External host and edge infrastructure | VPS providers, Cloudflare DNS/TLS/tunnels/access, private mesh, SSH, vaults, systemd, container runtimes, proxies, backups and object stores. Provider truth and runtime proof separate from architecture. | A/H/S |
| PA-52 | Engineering infrastructure | GitHub, Git, CI, registries, Beads, Asana, Discord, build toolchains and tests; repository/spec is change record, not canonical runtime or outcome. | A/S |
| PA-53 | Marketing site and commerce infrastructure | WordPress, WHM/cPanel, MainWP, EDD, MemberPress, Stripe, Sendy, SMTP/SES and related integrations; domain/merchant/source ownership per installation, not blanket dependency. | H/S |
| PA-54 | Runtime data and recovery infrastructure | Product-owned DBs, queues, evidence stores, backups/restores, credentials, migrations, resource and lifecycle reconciliation. Exact instances and ownership belong in restricted inventory. | A/U |

The canonical Wirebot BOM (v0.3.5, 2026-11-28) enumerates 190 software/related-artifact rows and 22 identified first-party repositories at its dated scope. Those are neither the entire portfolio nor verified active installations. Use that BOM for runtime artifacts and package crosswalks; use this document for independent portfolio/domain relationships and unresolved cross-product seams.

## 5. Current founder workflow vs target

**Inferred current practice (review needed):** Owner develops ideas and priorities with an external advisory/audit assistant, captures design/specification and implementation work in canonical product repositories, then directs a server-based Chief of Staff and/or build agents. Agents develop in scoped codebases and provide evidence. Independent review produces corrections that return to the owning workstream. Some handoffs, exception routing and continuation still depend on the owner manually relaying messages. Do not generalize one historical failure into every active agent.

**Target:** the owner supplies the desired outcome and boundaries; Wirebot maintains owner-wide priorities, detects concerns and opportunities, delegates to scoped Foremen and existing workers, and continues inside standing authority. Focusa preserves/advises governed execution and continuation; no fabricated blanket hold. Existing scheduling and native work mechanisms handle recurrence and durable successors. Product adapters perform the effect; verified receipts settle the exact obligation; Wirebot synthesizes the next useful move. External review is a separable independent assurance lane, not a prerequisite for every safe action. Human review is needed only at real reserved authority, legal, safety or judgment boundaries.

```mermaid
flowchart LR
  I[Intent, signal or due routine] --> C[Wirebot concern and initiative]
  C --> B[Existing authority and source binding]
  B --> T[Focusa scoped work / native lease]
  T --> X[Domain-specific effect]
  X --> R[Independent source receipt]
  R --> A[Settlement and accepted outcome]
  A --> Q[Reinforcement and next authorized action]
  Q --> C
  B -->|genuine exception| H[Owner decision / narrow hold]
  H --> B
  X -->|ambiguous effect| K[Reconcile before retry]
  K --> R
```

For the exact mechanism use the Master Loop and integrated-drives specification. No additional top-level loop, worker, scheduler or obligation store is proposed. Important failure modes: reply-and-stop, no durable successor, stale context, orphaned active leases, duplicate effects, false success, wrong owner/tenant, unverified receiver, ownership by claim rather than active writer. Preserve ordinary life/business operation while engineering improves the system.

## 6. Cross-product operating lanes

Each lane is a compositional hypothesis/contract crosswalk, not a statement that every arrow is integrated. The server agent should identify at least one real source-to-effect-to-receipt trace or the precise missing boundary for each applicable lane. Independent lanes must not wait for complete portfolio documentation.

| Lane | Sequence and canonical effect | Acceptance example |
| --- | --- | --- |
| L01: owner life/admin | Consented calendar/mail/documents and owner intent → Wirebot → routine/Focusa assignment → authorized domain adapter → source outcome → private leverage | Correct commitment handled, receiver verified, next obligation recorded; protected personal boundaries honored. |
| L02: business operation | Portfolio discovery → routine compiler → accepted blueprint and Workforce Composer → Focusa Foreman/work → domain system → owner-valued outcome | A recurring obligation settles without repetitive prompting, with actual source evidence. |
| L03: product creation | Demand/owner intent → spec and scoped repo/Beads work → Pi/Focusa → implementation/test → qualified deployment → proof | Source SHA, tests, installed revision and real useful result distinct. |
| L04: marketing and distribution | Approved audience/offer → SendyKit plan/segment/preflight → authorized send → provider delivery/suppression feedback → attributable conversion | Exact audience and consent, message/event receipt and lawful suppression; no fake sent status or mass contact by inference. |
| L05: customer sale/fulfillment | Storefront → actual merchant settlement → source order/entitlement → product fulfillment → verified customer access → support/renewal | Independent buyer completes exact eligible offer, entitlement and useful delivery; refund/revoke tested where applicable. |
| L06: customer runtime setup | Paid entitlement → Installer discovery and signed setup → managed or dedicated profile → tenant admission, first result → Go/App/approved channel | Two independent identities remain isolated, failed binding fails closed, recovery and rollback verified. |
| L07: economic opportunities | WorkRouter/Wirebase/The Wire discovery → eligibility/freshness → MeriFolio/Focusa bounded pursuit → domain result and settlement → standing and leverage | Source-current opportunity, granted authority, independently accepted result. No external contact solely because of a match. |
| L08: publishing | Owned source/rights → SovPress edition and artifact qualification → website/merchant → authorized distribution and fulfillment → edition continuity | Exact approved edition, rights, real purchase and accessible artifact; technical verification ≠ publication grant. |
| L09: infrastructure operations | Host observation → Guardian/Agent Audit → domain-owned remediation plan → permitted runtime/deployment owner → independent readback and recovery | Measured capacity and safe rollback/restore; no uncontrolled cleanup or host reuse. |
| L10: learning and improvement | Source outcome/contradiction → Focusa metacognition/knowledge → approved skill/routine/policy proposal → owning PR/review → verified improvement | Before/after outcome evidence; no self-granted policy or architecture authority. |
| L11: research and finance | Market/financial sources → domain-owned deterministic analysis and governed execution proposal → specific authority → source settlement | Research separated from real money; no execution or spending grant here; accounting and reconciliation remain canonical. |
| L12: freedom/capacity reinvestment | Accepted outcomes → private leverage synthesis → owner-defined Life Enrichment or economic/capacity choice → approved next action | Returned time/attention/margin actually advances owner-valued life; not automatically more work. |

## 7. Historical App Factory and current infrastructure reconciliation

The earlier SendyKit Master Automation Plan (Spec 11, January 2026) described a Pvdify App Factory with Cloudflare edge, WHM/cPanel marketing sites, Dokku/Podman application workloads, Claude/Beads orchestration, WPUIAI's earlier block-assembly role, SendyKit marketing and Stripe commerce/fulfillment. It is historical design evidence, not current inventory. The separate Pvdify repository describes a self-hosted container control plane with API/CLI, systemd, release/rollback and routing.

The newer SOVOS topology separates:

- dedicated full-Sovereign: owner-specific persistent VPS, owner-specific private Tailscale mesh, owner-controlled local body, durable partner identity and no cross-owner shared runtime; validate existing operator.environment.v1;
- managed non-full-Sovereign: operator-managed tenant/workload isolation with explicit data, memory, secrets, resources, routing, lifecycle and recovery; do not claim dedicated status or weaken the existing contract;
- local/body/hybrid residency: partner identity and authority persist across placements; enforce safe writer/reconciliation and transport boundaries.

The server agent should reconcile the historical App Factory against actual present host/container/deployment ownership, not resurrect its old single-host assumption, infer available capacity, or deploy Pvdify without an explicit fit decision. Existing Pvdify, installer, provisioning, Guardian, CI and other adapters should be evaluated before proposing a new platform. Preserve production service boundaries, independently verify tenant isolation, resource limits, rollback and restoration. A backup receipt is not a clean-host restore. No raw hostnames, paths, addresses, topology details or resource bottlenecks in this public map; maintain restricted source evidence instead.

## 8. Cross-repository seams and questions

These IDs identify review subjects, not implementation tickets. Search for existing owning issue/Bead/PR before proposing changes. No absent result from repository search proves an integration is absent. A seam can remain intentionally independent.

| Seam | Intended producer → consumer / boundary | Initial basis and verification question |
| --- | --- | --- |
| SE-01 | Wirebot ↔ Focusa ↔ OpenClaw/Pi | A: exact identity/lease/Workstream, authority, receipt settlement and durable successor; verify native paths. |
| SE-02 | Focusa ↔ UIAI ↔ Veragensia | A: observation freshness, evidence handles, body authority, execution and independent verification. |
| SE-03 | Wirebot ↔ Flow Mesh ↔ trackers | A/S: source IDs, revisions, conflict/dedup, no double writer, actual task/effect receipt. |
| SE-04 | Wirebot ↔ memory/context/workspace | A/C: consent, source ownership, recall/use, correction/forgetting, scope across agents and restart. |
| SE-05 | Wirebot App/Go ↔ installer/provisioning/issuer | A/S: exact buyer, offer, signed grant, scoped runtime, receipt and useful outcome; no operator fallback. |
| SE-06 | Installer/provisioning ↔ Pvdify/other deployment owners | C: determine whether present adapter already exists, assess source and deployed fit for managed tenants; no parallel provisioning service. |
| SE-07 | Guardian ↔ deployment owner ↔ Agent Audit | C/S: host budget vs app lifecycle vs observation; reconcile actual interfaces and safe remediation. |
| SE-08 | Wirebot/Focusa ↔ SendyKit | C/S: admitted campaign/transactional action, plan/preflight, consent, delivery events and source outcome; discover actual existing skills/CLI/API and grant. |
| SE-09 | SendyKit ↔ website/store/CRM integrations | S: exact audience/customer/account, consent, order/subscription ownership, dedup and receipt. |
| SE-10 | SendyKit payment foundations ↔ book/WorkRouter | S: source-level reuse of verifier/challenge/replay patterns found in owning designs. Not a shared service or settlement proof. Keep merchant/product authority; qualify MPP/x402 separately and do not copy product-specific SKUs or pricing. |
| SE-11 | SovPress ↔ book commerce/distribution | S/C: immutable edition, rights, release/rollback, purchaser entitlement and permitted messages. |
| SE-12 | WorkRouter ↔ Focusa ↔ MeriFolio | S/A: matching vs pursuit authority, exact opportunity revision, accepted work record/standing; verify actual runtime coverage. |
| SE-13 | Wirebase/Market Lab ↔ Focusa/UIAI | S/C: independently owned intelligence, execution and proof; no synthetic financial outcomes or autonomous trading authorization from this map. |
| SE-14 | Startempire Wire/The Wire/Draftees ↔ Wirebot/W.I.N.S. | A/S: membership and claim scope, delegation, accepted wins, privacy and opt-in federation. |
| SE-15 | Perpetua proof/story project ↔ Focusa/UIAI and approved distribution | S/C: verifiable replay/story source vs marketing artifact; distinguish from private follow-through mechanism. |
| SE-16 | Agent Audit/Autonomy Guard ↔ Focusa/Wirebot | C/S: observation and intervention are bounded; telemetry does not settle a work obligation. |
| SE-17 | Anothene/SignalOS ↔ Focusa | S/C: maturity/compatibility and independent purpose; no experimental runtime promoted into mandatory dependencies. |
| SE-18 | Cross-portfolio reuse of existing primitives, skills and deployment tools | C: inventory what is actually available and referenced by agents, source/consumer/version and reusable evidence; avoid copies and overbroad sharing. |
| SE-19 | Commercial outcomes ↔ Wirebot private leverage | A: source-domain receipts, attribution, real cash/fulfillment versus activity; no second financial ledger, no self-awarded outcome or points. |

## 9. Server-agent review protocol — continuous, bounded and evidence-first

This is the owner-requested shared review surface. Use its PR conversation and review threads for public-safe corrections. All raw evidence stays in already-authorized private owning repositories/records. Do not publish previously restricted repository details, infrastructure vulnerabilities, credential locations, personal/client information, live configuration, internal logs or secret-bearing output; use redacted summaries and safe evidence IDs. Public reviewers must not need access to private artifacts to understand the uncertainty. If details are required, place them in an existing restricted evidence home or an owner-approved private PR and link only a safe reference.

### Round 1: reverse-inventory and validate

1. Read the authority files, existing BOM and restricted companion; reconcile the public map with current authorized GitHub organizations, default branches, server checkouts and actual deployed artifacts (including omitted, historical, private, forked and disabled components). Reuse existing inventory, Golden Path, Guardian and audit tools; use read-only discovery, never secret dumps. Distinguish first-party authored code, upstream forks and external providers.
2. Inventory each authorized environment's actual services, containers, processes, registries, timers/cron, worker/session/skill bindings, entrypoints and network/deployment ownership. Reconcile repository→artifact→service→consumer; preserve exact revision and timestamp in restricted evidence. Include inactive/excluded/unknown and access limitations; never assume that absent in one host means nonexistent.
3. Audit PA rows and SE seams by actual interfaces, owners, direction, data/authority references, writers, failure/retry/recovery, receiver and accepted outcome. Map related existing issue/PR/Bead; check if a supposedly missing adapter already exists.
4. Reconstruct current founder workflows using actual safe traces (L01–L12): what happened, who/which worker/runtime did it, what data and authority were bound, where it stopped or continued, and what was independently accepted. Mark target vs observed. Record missing proof rather than fabricate a trace.
5. Compare historical Pvdify/SendyKit App Factory with current managed/dedicated estate, portfolio-wide SendyKit and commercial rails; confirm reusable components before new build. Include current life/business, customer delivery, research, network and knowledge surfaces, not only engineering.
6. Run the existing SOVOS contract/integrity tests on the proposed branch if authorized and safe. If unavailable, report exact failure or unrun status. No paid CI, deploy, sends, spend, credentials, destructive change or tenant migration under this documentation request.

### Review comment schema

Use one top-level batch summary per round plus targeted inline review comments or a small patch. Keep the PR readable and actionable:

```text
ROUND / reviewer / observed_at / exact reviewed head
PA-xx / SE-xx / Lxx (or NEW)
VERDICT: CONFIRM | CORRECT | ADD | SPLIT | RETIRE | UNKNOWN | CONFLICT
BASIS: A | S | H | C | U
IMPLEMENTATION: specified / tested / installed / etc. (only proved state)
CURRENT CLAIM:
CORRECTED CLAIM:
CANONICAL OWNER / direction / consumer:
EVIDENCE: safe public source or restricted evidence identifier + date/method
EXISTING WORK: owning issue/Bead/PR (safe pointer)
NEXT: exact missing observation or proposed doc patch
LIMITS: scope, uncertainty and why no effect/authority is claimed
```

Server agent may propose documentation patches on the review branch if assigned the writer role. Independent reviewer reconciles evidence and comments against the exact head; no silent overwrite of concurrent work. Use the GitHub PR discussion to exchange findings rather than require the owner to copy lengthy reports. Owner remains authority for any actual normative change. Do not merge merely because comments have been posted.

### Iteration and completion

- r0.1: initial source-derived portfolio synthesis, pending server review.
- r0.2: server reconciliation of owners, artifact placements and current/target states; split uncertain names and omitted components.
- r0.3: traceable seam review, current workflow paths, receiver/effect proof pointers and exact unresolved gaps; no separate implementation backlog.
- r1.0: owner-reviewed, evidence-classified navigation baseline; unresolved rows can remain explicitly unresolved with owner/next observation. Do not falsely mark them verified or make all-product completion a documentation release gate.
- Subsequent changes: update stable IDs and links on the relevant owning PR; record date, reason and evidence, maintain docs navigation; if normative source changes, revise this derived map in the same review or follow-up. Use a new PR after this one merges. Recheck affected sections after material deployment, contract or product changes rather than build an unnecessary second monitoring system.

The server agent and independent reviewer should keep ordinary authorized work moving while this map is refined. This review is not a blanket portfolio freeze.

## 10. Initial discrepancy register

| ID | Finding | Review action |
| --- | --- | --- |
| D01 | Initial maps treated every connected product as one stack. Actual authority is federated/domain-owned; not all independent products are runtime dependencies. | Validate dispositions and product-owner boundaries against existing contracts. |
| D02 | SOVOS documentation uses the formal name Sovereign Operations System, not a separate deployable OS product. | Preserve compatibility slug and established authority. |
| D03 | January App Factory is historical, with potentially reusable Pvdify and marketing tools; present fleet topology is not established by the document. | Inspect private current inventory and exact deployment owner. |
| D04 | SendyKit is broader than email marketing, but payment and agent runtime specifications vary in maturity. | Inspect code/tests and qualified runtime; separate draft, live and historical, confirm payment reuse vs shared service. |
| D05 | Perpetua refers to related follow-through and replayable proof/story concerns; actual implementation relationship uncertain. | Identify source-owned contracts/artifacts and eliminate naming ambiguity. |
| D06 | Personal-life, capacity and relationship/enrichment were underrepresented in previous economically focused maps. | Verify L01/L12, keep owner-defined outcomes and privacy separate from economic scoring. |
| D07 | Some repositories had unavailable README/source retrieval; platform state, several network plugins, AI API and other supporting projects remain unresolved. | Recover through authorized tree/checkout/manifest inspection; do not infer function from names alone. |
| D08 | Earlier discussion inferred Pvdify, SendyKit, Guardian, WorkRouter and other integrations from complementary purposes. | Require actual seam evidence or explicit candidate/exclusion, not implied installed wiring. |
| D09 | Source review does not prove tenant isolation, clean-host restore, customer acceptance, or sustained autonomous follow-through. | Refer to existing owning gap/acceptance work; do not re-open or duplicate verified tasks. |
| D10 | Shared skills/knowledge may exist in several workspaces or harness registries. | Map real provenance, installed/loaded state, authority and consumers; distinguish knowledge availability from actual use. |

## 11. Public source guide and restricted evidence boundary

The principal source relationships are in Section 1 and the existing BOM. Additional public-facing product identities include [SendyKit](https://sendykit.dev/), [SendyKit docs](https://docs.sendykit.dev/), [Wirebot](https://wirebot.chat/), [WorkRouter](https://workrouter.app/), [Startempire Wire](https://startempirewire.com/), [Focusa](https://focusa.dev/), [UIAI Engine](https://github.com/WPUIAI/uiai-engine), and [Focusa source](https://github.com/Startempire-Wire/focusa). Public site existence does not establish deployment readiness or license/price truth.

The initial reviewer consulted connected repository documentation for SendyKit (master index, infrastructure, App Factory, product, transactional messaging, compliance, agent runtime, financial gateway and release map), Pvdify, the book's payment reuse analysis, WorkRouter, MeriFolio, Wirebase, Market Lab, SovPress, WPUIAI, server and agent safeguards, network components, the operator portal and runtime BOM. Private exact paths/revisions and observed runtime evidence must be recorded by authorized agents in existing restricted homes, not replicated into this public document. The initial pass did not exhaust all repositories, source files, host environments or source consumers and did not run live acceptance tests.

### Revision log

| Revision | Date | Change | Validation |
| --- | --- | --- | --- |
| 0.1.0 | 2026-12-04 | Initial portfolio capability map, operating lanes, seams, historical App Factory reconciliation, authority boundaries and review protocol. | Connected source/doc review; server/runtime reconciliation and contract test run pending. |

