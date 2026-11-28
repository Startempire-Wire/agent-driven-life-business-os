# SOVOS — Sovereign Operations System

## An Agent-Driven Life & Business Operating System

> **Compatibility note:** this architecture was developed as **Agent-Driven Life & Business OS (ADLBOS)**. ADLBOS, the current repository slug, existing schema IDs, economic-model paths and historical references remain compatibility identifiers. SOVOS is the human-facing architecture/doctrine name; the software implementations retain their own names, including Wirebot, Focusa, UIAI Engine and Veragensia. See [SOVOS Rebrand and Compatibility Migration](./docs/SOVOS_REBRAND_MIGRATION.md).

A portable architecture and deployment doctrine for a human-owned AI operating system spanning life, business, workforce, computers and optional network participation.

**SOVOS is the integration substrate and doctrine. It is not another runtime, application, database or product tier.**

## More than product architecture

SOVOS is not only the topology that connects Wirebot, Focusa, UIAI Engine, Veragensia and other software.

It is built on a **sovereign information infrastructure**: portable laws for identity, semantic meaning, source ownership, provenance, authority, freshness, evidence, causal correlation and accepted outcomes.

~~~text
doctrine
→ information constitution
→ sovereign information infrastructure
→ operational architecture
→ software implementations
→ user/agent surfaces
~~~

The products remain independent canonical owners in their domains. SOVOS does not centralize them into one database or universal ontology; it defines how information can cross those boundaries without losing meaning or sovereignty.

See [SOVOS Information Infrastructure Doctrine](./SOVOS_INFORMATION_INFRASTRUCTURE.md).

For a purpose-based map of current doctrine, implementation plans, machine contracts, evidence and historical material, use the [SOVOS Documentation Index](./docs/README.md).

**Wirebot prototype:** [Runtime bill of materials and installer/onboarding crosswalk](./docs/agent-os-golden-path/wirebot-prototype-runtime-bom.md) — Proto through Sovereign, with a separate row for each first-party OpenClaw package or plugin.

**Deploying agent entry point:** [`starter.md`](./starter.md) is the complete, general SOVOS Agent Starter. For an owner-private, environment-specific version use the existing [activation blueprint script](./scripts/activation-blueprint.py) with `--format starter --audit ... --intent ... --output /PRIVATE/customer/starter.md`. The generated file includes the entire general rule set plus evaluated setup posture, first-value routine and next actions. It is advisory and does not install software or confer authority.

## Human freedom is the operating outcome

The historical **Agent-Driven Life & Business Operating System** description remains intentionally useful: SOVOS exists to move routine operational burden from the human to governed agents across life and business.

The goal is **not** to require a human approval at every step, nor to remove the human from authority.

~~~text
human
  purpose · direction · values · reserved authority
        ↓
agents
  routine operation · coordination · execution · monitoring
        ↓
machines / software
        ↓
Evidence + accepted outcomes
        ↑
human attention only where human judgment or authority is genuinely required
~~~

SOVOS places the human at the right altitude: **source of purpose and authority, on the loop for oversight and intervention, in the loop for genuine human boundaries, and out of routine operational loops that are already safely delegated.**

A compact Philoveracity-derived operating principle is:

> **Do not confuse the wing with the flight.**

Agents, models, automations and machines are instruments. The operating outcome is returned human capacity: less operational gravity and more freedom for owner-defined purpose, judgment, relationship, creation and stewardship.

See [SOVOS Human Freedom Operating Doctrine](./SOVOS_HUMAN_FREEDOM_OPERATING_DOCTRINE.md).

The broader **Freedom & Leverage** model connects returned capacity to economic freedom, financial breathing room, relationships, life enrichment and owner-defined reinvestment of time/money/attention. It also defines the Revenue Spine, Financial Freedom & Recovery Spine, Relationship/Life Enrichment Spine, three owner frontiers and implementation proof sequence.

See [SOVOS Freedom & Leverage Operating Model](./SOVOS_FREEDOM_AND_LEVERAGE_OPERATING_MODEL.md).

The mathematical-intelligence and composable-experience implementation path is defined by [SOVOS Mathematical Intelligence and Composable Experience Architecture](./SOVOS_MATHEMATICAL_INTELLIGENCE_AND_COMPOSABLE_EXPERIENCE.md). It keeps advanced probability/statistics/optimization behind a stable human-facing Wirebot composition vocabulary, reuses Focusa cognition/Evidence/trusted A2UI primitives, and preserves UIAI Engine as browser/computer observation, actuation and proof owner.

Owner-facing momentum/exception delivery and two-way Chief-of-Staff communication use the transport-neutral attention model plus approved channels. The current ntfy-oriented reference is [SOVOS Owner Notification & Response Channel Doctrine](./SOVOS_OWNER_NOTIFICATION_AND_RESPONSE_CHANNEL.md).

### Driverless Business

The long-term operational expression is **Driverless Business**: a business whose purpose, routines, information, decision patterns, authority and exception handling are mapped well enough that governed agents can carry ordinary operation without continuous human intervention.

Driverless means **the human may drive, but does not have to keep holding the wheel**.

The owner remains the source of purpose and authority and can inspect, interrupt, redirect, revoke or take over.

See [SOVOS Driverless Business Doctrine](./SOVOS_DRIVERLESS_BUSINESS_DOCTRINE.md).

Current architecture authority and product ownership are defined by:

```text
OWNER_AUTHORITY_CONSTITUTION.md
CURRENT_ECOSYSTEM_ARCHITECTURE.md
AGENT_OS_GOLDEN_PATH.md
AGENTS.md
```

For repository status meanings, current-vs-historical reading order, compatibility-protected paths, and anti-drift rules, see [`docs/REPOSITORY_INTEGRITY.md`](./docs/REPOSITORY_INTEGRITY.md).

Agent-facing contract evolution is governed by `AGENT_CONTRACT_OPTIMIZATION_PROFILE.md`. It is an evidence-gated improvement process, not an architecture authority, runtime learning store or automatic memory system.

## System at a glance

```text
CANONICAL OWNER PRINCIPAL
human / legal owner
        +--> bounded DelegatedHumanPrincipal identities where needed
        ↓
OPERATING PARTNER / CHIEF OF STAFF
Wirebot implementation family
        ↓
OPENCLAW
persistent partner runtime · channels · automations
customer presentation may be “Spock”, “Athena”, etc.
        ↓
FOCUSA
governed work / continuity / authority / Evidence
Project → Workstream → Foreman → Workpoint
        ↓
FOCUSA WORKFORCE
live workforce operations
        ↓
UIAI · VERAGENSIA · Pi · workers · Agent Computers
        ↓
Evidence / settlement
        ↓
source-domain accepted outcome
        ↓
base private leverage / feedback · Wirebot/Perpetua
        ↓ optional by setup
W.I.N.S. progression / recognition / community
        ↓ optional
MeriFolio portable trust / standing
```

Startempire Wire community/federation remains an optional network boundary outside the private critical execution path.

## Foundational laws

### Owner authority

Every deployment establishes its own `CanonicalOwnerPrincipal`.

The owner is root architecture authority. Operational systems may hold canonical truth in their own domains without becoming constitutional architecture authority.

The owner may establish bounded `DelegatedHumanPrincipal` identities for assistants, employees, family members, contractors or service operators. Delegated operation is not co-ownership and is not architecture authority unless separately granted under the owner constitution.

### Partner identity

The persistent Operating Partner is distinct from its presentation name, model/runtime, body and any optional architecture-authority delegation.

A customer may call their partner `Spock` while the implementation family remains Wirebot.

```text
OperatingPartnerPrincipal != ArchitectureAuthorityPrincipal
DelegatedHumanPrincipal    != CanonicalOwnerPrincipal
```

### One concern, one owner

No second databases or authority stores for UI convenience.

Current responsibility map:

| Layer | Current owner | Responsibility |
|---|---|---|
| Owner / architecture authority | deployment Canonical Owner Principal | goals, values, consent, reserved powers, architecture delegation |
| Delegated human operation | owner-scoped human delegation | bounded operational actions only |
| Operating Partner | Wirebot / Wirebot App | life/business orientation, Portfolio Business Compiler, Workforce Composer, base feedback/leverage/Quiet Kaizen synthesis, owner-wide attention |
| Governed work | Focusa | Project, Workstream, Foreman, Workpoint, authority, Evidence, receipts, continuity |
| Workforce operations | Focusa Workforce | roster, work, Direction, Needs You, Evidence/topology projections |
| Browser/computer execution | UIAI Engine | observation, actuation, takeover, diagnostics, execution proof |
| Body/runtime/enforcement | Veragensia | Agent Computer, body/runtime identity, placement, enforcement, human control |
| Workers/harnesses | Pi + compatible agents/runtimes | bounded execution under governed work |
| Outcome/progression projection | W.I.N.S. | optional/setup-aware seasons, score, momentum/leverage presentation, recognition/community over source-domain outcomes |
| Portable worker trust | MeriFolio | portable identity/standing/selective disclosure |
| Community/network | Startempire Wire | relationships, opportunities, optional sovereign federation |
| Public worker marketplace | AI Draftees | discovery, public track record, hire candidate path |

## Wirebot setup modes

Wirebot exposes four customer/relationship setup modes. **These modes do not by themselves prove a complete full-Sovereign deployment; `operator.environment.v1` covers the dedicated full-Sovereign substrate, not managed hosting.**

| Setup | Base feedback / optimization | W.I.N.S. |
|---|---|---|
| Wirebot Sovereign Operator | always available | optional explicit opt-in |
| Wirebot Sovereign | always available | optional explicit opt-in |
| Wirebot Direct | always available | governed by Direct offer; distinct from Network membership |
| Wirebot Network | always available | governed by Network participation policy |

The four setup modes are not numeric entitlement levels. `Wirebot Sovereign Operator` is not synonymous with the technical `sovereign_builder` admin role. Direct/Network and other non-full-Sovereign managed Wirebot services do not need a customer-owned VPS or tailnet. Where an owner purchases a **full-Sovereign** deployment, the dedicated owner VPS + Tailscale local mesh invariant applies, regardless of how the partner is presented.


## Economic / public-value reference

For future website extraction, proposals and fact-checking, use these current references:

- [Human-equivalent operating cost model](./docs/ADLBOS_HUMAN_EQUIVALENT_COST_MODEL.md)
- [Public value / website fact sheet](./docs/ADLBOS_PUBLIC_VALUE_FACT_SHEET.md)
- [Structured cost-model data](./data/adlbos-human-equivalent-cost-model.v1.json)

The economic model is a **human-equivalent workload benchmark**, not a price sheet, employee-replacement claim, guaranteed savings statement or ROI promise.

## Wirebot and Foreman are different altitudes

Wirebot / the customer-named Operating Partner is portfolio-level:

```text
What matters across life/business?
What should happen?
What should be delegated?
What needs the owner?
What outcome was accepted?
```

A Focusa Foreman is Workstream-level:

```text
What is happening in this Workstream?
What is the current frontier?
Who should execute next?
What is blocked?
What satisfies acceptance?
```

The Chief of Staff is not a global Foreman. A Foreman does not receive the owner's entire private partner context.

## Portfolio Business Compiler

SOVOS assumes an owner may operate several businesses, projects and life domains.

```text
consented source coverage
→ portfolio/business map
→ routine candidate inference
→ reusable template match
→ owner-specific routine blueprint
→ determinization + routine-instance compilation
→ workforce/software/trigger proposal
→ owner composition
→ Focusa-governed assignment
→ OpenClaw/VPS/UIAI execution
→ routine analytics + Evidence
→ source-domain accepted outcome
→ base leverage/momentum projection
→ Quiet Kaizen improvement
→ optional W.I.N.S. progression when enabled
```

The compiler is not another database or runtime. The feedback/optimization loop is base SOVOS capability and does not depend on W.I.N.S.

Routine reuse and routine execution are separate concerns. A portable **Routine Template** suggests a reusable pattern; an owner-specific **Routine Blueprint** binds evidence and proposed scope; a compiled **Routine Instance** freezes the exact trigger, assignment, step contracts, authority, reliability and acceptance needed for stable execution.

See [SOVOS Routine Compiler and Template Library Doctrine](./SOVOS_ROUTINE_COMPILER_AND_TEMPLATE_LIBRARY.md), the canonical [starter routine template catalog](./routine-templates/README.md), and the composable [Routine Packs](./routine-packs/README.md). W.I.N.S., when enabled for the current setup, is an enhanced progression/recognition/community lens over the same source-qualified outcome and leverage truth. Its game-like dynamics should help the owner feel real momentum from meaningful outcomes and compounding leverage, never reward empty activity or compulsive interaction.

## Workforce Composer versus Focusa Workforce

**Workforce Composer** belongs at the Wirebot/organization-design altitude:

```text
What role/team should exist?
What should it own?
What capabilities/tools/data/budget are required?
Who should supervise it?
Should an existing worker or Draftee fill it?
```

**Focusa Workforce** operates the resulting governed organization:

```text
Who is working?
On what?
What is blocked?
What needs the owner?
What is proven?
Where is execution happening?
```

Canonical path:

```text
need / deficiency
→ Wirebot recommendation
→ Workforce Composer
→ CRIST / assignment packet
→ owner/governance acceptance
→ Focusa Workstream/Foreman binding
→ Focusa Workforce operations
→ execution
→ Evidence / settlement
→ accepted outcome
```

## Operator Deployment

`Operator Deployment` is an implementation/deployment offer, not a new runtime/authority tier.

It composes existing dimensions:

```text
purchase / participation
runtime isolation
hosting / operation
federation / sharing
interface / access
```

### Required Sovereign Operator Environment

A **complete full-Sovereign SOVOS Operator Environment** is owner-specific and dedicated. Non-full-Sovereign Wirebot offerings are delivered through operator/Startempire-managed, customer-isolated workloads rather than requiring each customer to own a VPS. See `CURRENT_ECOSYSTEM_ARCHITECTURE.md` §0.3.

Every **full-Sovereign** deployment MUST have:

~~~text
one Canonical Owner Principal
+ one owner-specific persistent VPS
+ one owner-specific Tailscale private mesh / tailnet
+ at least one owner-controlled local computer/body joined to that mesh
+ one durable Operating Partner identity
+ no cross-owner runtime/state by default
~~~

The VPS is the always-available cloud body and durable service/scheduling anchor. The Operating Partner may actively reside on the VPS, on an owner-controlled local body, or across both in a hybrid topology. Moving between cloud and local bodies MUST NOT create a new partner identity or merge authority/state across owners.

The VPS may be customer-managed, operator-managed on the customer's behalf, or hybrid, but it remains **dedicated to that owner**. Managed Wirebot offerings may use isolated provider-owned infrastructure; they are not by themselves a complete **full-Sovereign Operator Environment**. The Golden Path's first-value routine methodology applies to both.

This invariant is machine-readable as `operator.environment.v1`.

Individual machines and models remain replaceable inside that private environment.

A **full-Sovereign** SOVOS Operator deployment includes:

```text
customer owner
+ optional delegated human operators
+ customer-named Wirebot Operating Partner on OpenClaw
+ Focusa
+ Focusa Workforce
+ UIAI Engine
+ Tailscale private mesh
+ at least one persistent remote VPS
+ optional additional Veragensia bodies/Agent Computers
+ optional Startempire federation
```

`Sovereign` describes ownership/isolation/authority posture. It does not automatically mean DIY, self-hosted, unmanaged, offline or non-networked.

## Capability, entitlement and authority

Never collapse:

```text
supported
entitled
activated / connected
authorized
available / healthy
consented for this effect
```

A product purchase, human operator role or network membership never silently grants worker/runtime authority.

This separation allows contextual ecosystem expansion without architecture forks.

## Federation versus fleet

One Operator's multiple daemons, machines or bodies are a:

```text
fleet / multi-daemon aggregation
```

Reserve:

```text
sovereign federation
```

for explicit sharing between independently scoped Operators/nodes.

Federation never implies pooled memory, inherited owner authority, shared credentials or ambient private access.

## Shared cross-product seams

Cross-product joins belong to SOVOS as small portable reference envelopes, not another integration database.

Current families:

```text
operator.environment.v1
operator.partner_profile.v1
operator.surface_handoff.v1
operator.attention.v1
operator.attention_policy.v1
operator.correlation.v1
operator.capability_posture.v1
operator.closure.v1
operator.credential_use_ref.v1
operator.routine_candidate.v1
operator.routine_pack.v1
operator.routine_template.v1
operator.routine_blueprint.v1
operator.routine_instance.v1
operator.leverage_snapshot.v1
```

Products implement adapters while retaining their own canonical state.

Actionable envelopes carry explicit schema/producer version, source reference/revision, correlation, issue/observation time, expiry where relevant and idempotency/replay metadata where retries may mutate state.

Unsupported consequential versions fail closed. Stale cached projections remain inspectable but do not silently become current authority.

Credential handoffs carry opaque use references, never reusable secret material. The owning credential authority resolves or denies the reference at execution time.

## Human attention

One source-bearing attention model should power owner-facing `Needs You` projections across Wirebot, Workforce, UIAI and Veragensia.

Examples:

```text
approval
owner truth / clarification
authentication / takeover
budget/resource exception
recovery decision
meaningful blocker
network opportunity
```

The source domain resolves the item. No central duplicate approval store.

Acknowledging, hiding or dismissing an item in one presenter is not source-domain resolution. Consequential action revalidates current source state.

## Evidence and outcomes

Preserve:

```text
activity
!= Evidence
!= verified Evidence
!= settlement / receipt
!= accepted life/business outcome
!= portable standing
```

Preferred closure:

```text
execution
→ Focusa Evidence
→ verification / settlement
→ source-domain accepted outcome
→ base operator.leverage_snapshot.v1
→ optional W.I.N.S. projection according to setup participation
→ optional MeriFolio presentation/standing
```

## Agent-operation complete

Every consequential first-party UI action should map to a canonical versioned operation with appropriate API/CLI/tool parity.

Preferred execution order:

```text
canonical typed operation / API / CLI
→ semantic application interface
→ computer use
```

Computer-use automation between first-party products is a parity defect, not the normal integration strategy.

## Evidence-gated contract evolution

SOVOS can learn from operating reality without letting history rewrite authority.

```text
observe source-bearing behavior
→ attribute the owning cause
→ corroborate independent recurrence
→ stage the smallest useful contract/procedure delta
→ test protected invariants
→ compare baseline vs candidate on held-out cases
→ satisfy required owner/architecture authority
→ roll out narrowly
→ observe
→ keep / improve / revert
```

Training/derivation evidence is not independent validation. Conversation and session history remain provenance unless their canonical owner explicitly promotes a bounded result through the appropriate contract. Product-local lessons stay with the product owner.

The portable proposal envelope is `contracts/agent-contract-change.v1.schema.json`; it standardizes references and gates without creating another database.

## Golden Path

The Golden Path is the field-derived deployment/operations doctrine for assembling these owners correctly.

The working process remains:

```text
Engage + resolve accepted hosting offer
→ Greenfield/Brownfield capability evaluation
→ minimum dedicated VPS/mesh OR managed isolated runtime
→ Operating Partner on existing owner channel
→ one supervised verified useful outcome
→ repeatable routine and customer-visible result
→ discovery, workforce and full Golden Path in parallel
→ ongoing operations / optimization / handoff
```

See [Agent OS Golden Path](AGENT_OS_GOLDEN_PATH.md) and the [single-server default for Wirebot-style agents](docs/agent-os-golden-path/wirebot-single-server-default.md).

Historical packaging/productization details remain useful provenance but do not override current product ownership in `CURRENT_ECOSYSTEM_ARCHITECTURE.md`.

## Current implementation priorities

The largest remaining gaps are joins, not new products:

1. Operating Partner principal + white-label presentation;
2. delegated-human identity/grant/revoke proof;
3. cross-product account/link/revoke;
4. Chief-of-Staff → Focusa/Foreman delegation;
5. Workforce Composer → governed assignment → Workforce lifecycle;
6. shared Needs You attention and source-resolution semantics;
7. exact surface handoff;
8. universal correlation refs;
9. capability/entitlement posture;
10. opaque credential-use refs without secret movement;
11. shared envelope version/freshness/replay behavior;
12. Evidence → settlement → source outcome → base leverage closure, with optional W.I.N.S. projection;
13. sovereign federation end-to-end proof;
14. worker/partner memory isolation;
15. executable binding of Golden Path/task trackers into Focusa-governed work;
16. executable audit → Routine Template → Routine Blueprint → Routine Instance compilation;
17. one real October-2-style routine proven through durable trigger, duplicate/retry/missed-run/failure/revoke semantics and accepted outcome.

See `docs/agent-os-golden-path/11-agent-os-golden-path-seamless-autonomy-gap-audit.md`.

## Build-agent operating law

```text
Owner authority first.
Mission outcome second.
Use the canonical owner for each concern.
Prefer existing primitives.
Keep identities/scopes distinct.
Delegated operation is not ownership.
Keep making progress through tool failure when another safe route exists.
Do not act from stale cached authority state.
Do not move reusable secrets across product seams.
Prove running behavior.
Update current docs when architecture changes.
Do not leave cleanup you created for the owner.
```

Portable contract regressions:

```sh
bash tests/run-contract-tests.sh
```

Start implementation work with `AGENTS.md` plus the owning product repository/spec.

## Ecosystem canonical docs (cross-repo intertwining)

- **Core runtime + settings:** `wirebot-core/docs/12-wirebot-core-documentation-index.md` (router), `docs/20-wirebot-expression-settings-base-and-defaults.md` (prototype 0.1.0), `OPERATIONS.md` / `GATEWAY.md` (restart recap), `TIER_RUNTIME_CONTRACT.md` (BYOK).
- **Website language:** `wirebot-website/docs/website/2026-11-14-wirebot-expressions-language-contract.md` (the five expressions).
- **App:** `Wirebot-App/docs/README.md` (router), partner intent, level-operability contract.
- **Installer chain:** this repo's golden-path docs (BOM doc 16, preflight PR #45, `activation-blueprint.py`).
