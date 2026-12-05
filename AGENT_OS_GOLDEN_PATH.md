# Agent OS Golden Path

**Status:** CURRENT deployment and operations doctrine  

> A versioned deployment and operations doctrine for turning a fresh or brownfield environment into a verified, agent-native Life & Business OS. Executable coverage remains partial; the field-tested deployment spine remains valuable, while current product ownership is reconciled against the live ecosystem architecture.

- **Golden Path target:** `0.2.5-candidate`
- **Canonical owner authority:** [`OWNER_AUTHORITY_CONSTITUTION.md`](./OWNER_AUTHORITY_CONSTITUTION.md)
- **Current cross-product architecture:** [`CURRENT_ECOSYSTEM_ARCHITECTURE.md`](./CURRENT_ECOSYSTEM_ARCHITECTURE.md)
- **Foundational operating contract:** [`AGENTS.md`](./AGENTS.md)
- **Agent-contract optimization profile:** [`AGENT_CONTRACT_OPTIMIZATION_PROFILE.md`](./AGENT_CONTRACT_OPTIMIZATION_PROFILE.md)
- **Reference Agent Computer profile:** [`AGENT_COMPUTER_REFERENCE_PROFILE.md`](./AGENT_COMPUTER_REFERENCE_PROFILE.md)
- **Reference Ambient Operator profile:** [`AMBIENT_OPERATOR_REFERENCE_PROFILE.md`](./AMBIENT_OPERATOR_REFERENCE_PROFILE.md)
- **Reference Portable Memory profile (incubating):** [`PORTABLE_MEMORY_REFERENCE_PROFILE.md`](./PORTABLE_MEMORY_REFERENCE_PROFILE.md)
- **Default configuration for an approved single-server OpenClaw deployment:** [One server for a Wirebot-style agent](docs/agent-os-golden-path/wirebot-single-server-default.md)
- **Owner-directed distributed Wirebot provisioning and no-hosting boundary (candidate implementation):** [Distributed customer provisioning and fleet scaling](docs/agent-os-golden-path/wirebot-distributed-provisioning-and-fleet-scaling.md) — customer-funded infrastructure, founder-free commissioning, qualification and acceptance; no new operator VPS or retail hosting by default.
- **Field-tested working spine:** [`docs/agent-os-golden-path/02-agent-os-golden-path-ordered-tasks.md`](./docs/agent-os-golden-path/02-agent-os-golden-path-ordered-tasks.md)
- **Composable workforce catalogue:** [`docs/agent-os-golden-path/09-composable-ai-workforce-catalogue-and-client-assignment-matrix.md`](./docs/agent-os-golden-path/09-composable-ai-workforce-catalogue-and-client-assignment-matrix.md)
- **Freedom & Leverage operating model:** [`SOVOS_FREEDOM_AND_LEVERAGE_OPERATING_MODEL.md`](./SOVOS_FREEDOM_AND_LEVERAGE_OPERATING_MODEL.md)
- **Owner notification / response channel doctrine:** [`SOVOS_OWNER_NOTIFICATION_AND_RESPONSE_CHANNEL.md`](./SOVOS_OWNER_NOTIFICATION_AND_RESPONSE_CHANNEL.md)
- **Current Wirebot application integration architecture:** [`docs/agent-os-golden-path/10-wirebot-application-family-startempire-wire-integration-architecture.md`](./docs/agent-os-golden-path/10-wirebot-application-family-startempire-wire-integration-architecture.md)
- **Current cross-product gap audit:** [`docs/agent-os-golden-path/11-agent-os-golden-path-seamless-autonomy-gap-audit.md`](./docs/agent-os-golden-path/11-agent-os-golden-path-seamless-autonomy-gap-audit.md)
- **Stage 5 full-surface business discovery audit:** [`docs/agent-os-golden-path/12-full-surface-business-discovery-audit-and-workforce-inference.md`](./docs/agent-os-golden-path/12-full-surface-business-discovery-audit-and-workforce-inference.md)
- **Portfolio Business Compiler / routine analytics / leverage progression:** [`docs/agent-os-golden-path/13-portfolio-business-compiler-routine-analytics-and-leverage-progression.md`](./docs/agent-os-golden-path/13-portfolio-business-compiler-routine-analytics-and-leverage-progression.md)
- **Routine Compiler runtime closure plan:** [`docs/agent-os-golden-path/14-routine-compiler-runtime-closure-plan.md`](./docs/agent-os-golden-path/14-routine-compiler-runtime-closure-plan.md)

## Purpose

ADLBOS defines the portable laws and deployment doctrine for a human-owned life/business operating system. The Golden Path answers:

> **How does an authorized agent take a real environment from zero or partial state to a working, secure, observable, agent-native, recoverable system using the existing product owners—and prove it works?**

The Golden Path is not another runtime, application, workforce database, task system or commercial tier.

It is the repeatable implementation doctrine for composing the ecosystem correctly.

The Wirebot/Wirebot App composition productizes this same real-client deployment process; it is not a reference-host-only shortcut. Memory must meet the [portable memory requirements](PORTABLE_MEMORY_REFERENCE_PROFILE.md#11-required-portability-and-ecosystem-acceptance) on **Windows, Linux and macOS**, across every supported surface and the selected existing deployment profile. Reuse installation identity, product owners and scoped authorization; platform/provider adapters replace local mechanisms, not the contract. §19 of that profile owns the platform/surface acceptance matrix. A working personal installation, browser against a remote Linux server or prototype script does not establish client/platform parity.

## Architecture relationship

Current product/system ownership is defined by `CURRENT_ECOSYSTEM_ARCHITECTURE.md`.

The core chain is:

```text
Canonical Owner Principal
        +--> DelegatedHumanPrincipal identities where explicitly granted
        ↓
Operating Partner / Chief of Staff
Wirebot implementation family; customer-named presentation allowed
        ↓
Focusa governed work
Project → Workstream → Foreman → Workpoint
        ↓
Focusa Workforce
operate / steer / inspect workforce
        ↓
UIAI + Veragensia + Pi/agents/workcells
        ↓
Evidence / receipts
        ↓
source-domain accepted outcome
        ↓
base private leverage / feedback loop
        ↓
optional W.I.N.S. progression projection when enabled
```

W.I.N.S. is not part of the mandatory private critical execution path for Wirebot Sovereign Operator or Wirebot Sovereign. Optional Startempire Wire federation and MeriFolio portable-trust projections remain outside the private critical path unless explicitly engaged.

## Current reconciliation of historical Golden Path material

The detailed Stage 0–8 working spine in `docs/agent-os-golden-path/02-agent-os-golden-path-ordered-tasks.md` contains field-derived process, scars, checks, customer setup sequence and real deployment learning. Preserve those operational lessons.

However, some September 10–13 productization assumptions predate the current Wirebot App and Focusa Workforce architecture. When those older passages conflict with current ownership, apply this rule:

```text
CURRENT_ECOSYSTEM_ARCHITECTURE.md
    owns current cross-product/product ownership

02-agent-os-golden-path-ordered-tasks.md
    owns field-tested deployment sequence, scars and operational learning
```

In particular:

- `Startempire-Wire/Wirebot-App` is now the current Wirebot application-family implementation, rather than an unresolved hypothetical app repository;
- Focusa Workforce is the specialist browser-resident workforce-operations surface;
- Wirebot's Workforce Composer designs/commissions roles and assignments; Focusa Workforce operates active governed work;
- a proposed Tauri wrapper may remain a future packaging/support adapter but is not the product identity or architecture root;
- per-client branded routes may present Wirebot App but should not create separate Chief-of-Staff application implementations;
- Operator Deployment is an implementation/deployment offer mapped onto existing dimensions, not a new authority/runtime tier;
- `Sovereign` describes ownership/isolation/authority posture, not automatically DIY, self-hosted, unmanaged or non-networked;
- Startempire Wire federation remains explicit and optional;
- multi-daemon aggregation inside one Operator is called a fleet/aggregation, not sovereign federation;
- legal/business ownership may differ from the day-to-day human operator; bounded human operation must use explicit delegation rather than implied co-ownership.

## Foundational laws

### 1. One source of truth per concern

Before adding storage, workflow, schema or UI state, identify the existing canonical owner.

Other representations are one of:

```text
projection
cache
index
coordination state
evidence
ephemeral runtime state
```

Never create a second mission/work/authority database because a UI needs a convenient model.

### 2. Identity is layered

Keep distinct:

```text
Canonical Owner Principal
Delegated Human Principal
Operating Partner Principal
optional Architecture Authority Principal
worker/agent identity
runtime/session identity
machine/body identity
```

A customer can call their partner `Spock` while the underlying implementation family remains Wirebot. Branding does not grant authority or change canonical identity automatically.

A delegated human operator remains bounded by the owner-issued grant. Operator access is not owner identity and is not architecture authority.

### 3. Composition is not operation

Wirebot/ADLBOS Workforce Composer answers:

```text
What organization/role should exist?
What should it own?
What tools/data/budget/authority should it receive?
```

Focusa Workforce answers:

```text
Who is working?
What are they doing?
What is blocked?
What needs the owner?
What is proven?
Where is it executing?
```

### 4. Chief of Staff is not global Foreman

The Operating Partner owns portfolio-level orientation and delegation.

The Focusa Foreman owns responsibility for one Workstream's state, frontier, delegation and acceptance path.

Broad partner context never implies broad worker disclosure.

### 5. Capability is not authority

Keep separate:

```text
supported
entitled
activated/connected
authorized
consented for this effect
```

Buying or enabling a product must never silently widen runtime authority.

### 6. Federation is explicit

A sovereign Operator remains useful and complete without Startempire federation.

Federation never means pooled private memory, inherited owner authority, ambient files/messages/projects, shared credentials or automatic remote control.

### 7. API/operation complete

Every consequential first-party UI action should map to one canonical versioned operation with API/CLI/tool parity where applicable.

Normal first-party integration must not require computer-use automation. CUA is a fallback for legacy/external systems and an explicit parity defect when used between first-party products.

### 8. Evidence is not outcome

Preserve:

```text
activity
  != Evidence
  != verification
  != settlement
  != accepted life/business outcome
  != portable standing
```

### 9. Secret reference is not secret disclosure

Cross-product operations carry opaque credential-use references or bounded usage grants, not reusable long-lived secrets.

The owning credential/secret authority resolves or denies the reference at execution time.

### 10. Cached projection is not current authority

Actionable shared projections carry explicit schema/version, source revision, time/freshness and replay/idempotency metadata where appropriate.

Stale/expired cached state may be displayed but must be revalidated before a consequential action.

Acknowledging an item in a presenter is not the same as source-domain resolution.

### 11. Evidence can propose contract evolution; it cannot self-promote

Agent-facing contracts improve under `AGENT_CONTRACT_OPTIMIZATION_PROFILE.md`.

Operational transcripts, Evidence, receipts, failures and accepted outcomes may justify a candidate change. They do not become canonical memory, policy, architecture or authority merely by recurring.

For material semantic changes:

- attribute the causal owner before editing;
- distinguish independent recurrence from duplicate observations of one incident;
- protect constitutional, safety/authority and architecture-boundary rules from frequency-based erosion;
- use the smallest useful candidate;
- validate on representative held-out cases not used to derive the candidate;
- preserve protected invariants and require the appropriate owner/architecture gate;
- verify native instruction/skill loading when placement changes;
- observe post-rollout behavior and keep, improve or revert based on running reality.

Product-local lessons remain with their product owner. ADLBOS defines the portable evolution law without becoming a second learning, Evidence, conversation or outcome store.

## Golden Path phase contract

Each deployment phase retains the same useful shape. Its implementation and checks name the actual OS/architecture, owning installer/adapters and selected surfaces; Linux shell/service commands are reference bindings, not proof for Windows or macOS. Preserve the existing hosting/isolation profile contracts rather than invent a new topology to make a memory test pass:

```text
PURPOSE
INVARIANTS
IMPLEMENTATION
CHECK
GOTCHAS
RECOVERY / ROLLBACK
EXIT CONDITION
```

The field-tested Stage 0–8 spine remains the operational ordering aid:

```text
0 Engage
1 Workstation substrate
2 Operating Partner genesis
3 Resolve hosting profile: dedicated VPS or managed isolated runtime
4 Verify applicable private mesh/local body OR managed tenant isolation
5 Knowledge + audit
6 Primary runtime/administration cutover
7 Operating plane + workforce
8 Ongoing operation + handoff
```

Actual work follows prerequisites rather than rigid phase numbers.

## Operator Deployment mapping

Operator Deployment is represented by existing independent dimensions:

```text
purchase/participation
runtime isolation
hosting/operation
federation/sharing
interface/access
```

A **full-Sovereign** SOVOS customer Operator deployment MUST combine:

```text
customer Canonical Owner Principal
+ optional DelegatedHumanPrincipal identities
+ customer-named Wirebot Operating Partner on OpenClaw
+ dedicated/private Focusa
+ Focusa Workforce
+ UIAI Engine
+ Tailscale private mesh
+ at least one persistent remote VPS
+ optional additional Veragensia Agent Computers/bodies
+ optional Startempire federation
```

For **full-Sovereign** deployments the dedicated VPS and private mesh remain invariant; the Operating Partner may execute cloud-resident, local-resident or hybrid while preserving one durable identity. For non-full-Sovereign Wirebot offerings, the Startempire/operator-managed service supplies customer-isolated container/workload execution and the customer need not own a VPS or tailnet. The managed isolation contract does not claim the dedicated `operator.environment.v1` certification.

The early-value activation lane in `docs/agent-os-golden-path/02-agent-os-golden-path-ordered-tasks.md` operates through the customer's existing authorized channel, without waiting for the future Wirebot GUI or full audit. Preview only: `scripts/activation-blueprint.py`.

No new mode engine is required.

## Workforce activation path

The canonical organizational path is:

```text
audit / observed deficiency
  → proposed role or staffing change
  → Workforce Composer
  → CRIST / assignment packet
  → owner/governance acceptance
  → Focusa authority/work binding
  → active Workforce projection
  → execution
  → Evidence / receipt
  → accepted outcome
```

Draftees may provide candidates. MeriFolio may later provide portable trust. Neither becomes the local work authority.

## Shared ecosystem contracts

Cross-product seams belong at the ADLBOS portable layer and should be implemented as minimal reference envelopes, not another orchestration service.

Required families are defined in `CURRENT_ECOSYSTEM_ARCHITECTURE.md`:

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
```

Product repositories own adapters and behavior behind those references.

Shared actionable envelopes follow the common metadata law from `CURRENT_ECOSYSTEM_ARCHITECTURE.md`: compatibility/version, source, correlation, revision/freshness, expiry where applicable and idempotency/replay semantics for mutations.

## Current phase map

The 0–13 coverage map remains useful:

```text
0  Identity, ownership, deployment profile
1  Environment baseline
2  State ownership
3  Derived state / freshness
4  Human/agent identity, auth, tenancy
5  Agent runtime and execution surfaces
6  Network/routes
7  Discovery/documentation
8  Agent surfaces/interoperability
9  Observability/evidence/cost
10 Secrets/permissions/budgets/revocation
11 Entitlements/licensing
12 Tests/migration/deploy/rollback
13 Launch/acceptance/handoff
```

These are coverage labels, not a second workflow engine.

## Current priorities

The next architectural closures are not additional products. They are seams:

1. `operator.environment.v1` runtime proof: dedicated owner VPS + Tailscale tailnet + local body + cloud/local/hybrid residency + split-brain recovery;
2. Operating Partner principal + white-label presentation;
3. delegated-human principal/grant/revoke proof;
4. Chief-of-Staff → Focusa/Foreman delegation;
5. Workforce Composer → governed assignment → Workforce lifecycle;
6. shared `Needs You` attention projection + source-resolution semantics;
7. exact surface handoff between Wirebot/Workforce/UIAI/Veragensia;
8. cross-product correlation envelope;
9. capability/entitlement/activation posture;
10. opaque credential-use reference path;
11. shared contract compatibility/freshness/replay behavior;
12. Evidence → settlement → source-domain accepted outcome → base leverage/feedback closure, with optional W.I.N.S. projection;
13. sovereign federation account/link/revoke proof;
14. executable Focusa binding for Golden Path/task-ledger work without another task authority.

## Iteration discipline

For each Golden Path improvement:

```text
1. Read current owner/architecture contracts.
2. Inspect actual runtime/product state.
3. Reuse the owning product's primitive.
4. Implement the smallest useful vertical slice.
5. Verify running behavior.
6. Record real scars and recovery lessons.
7. Update the owning document rather than stacking a parallel architecture.
```

Do not preserve obsolete product assumptions merely because they are older. Do not discard proven deployment learning merely because the product surface evolved.

## Completion principle

The Golden Path is successful when a replacement authorized agent can orient from durable state, identify the owner, valid delegated humans and operating partner, discover the applicable products/capabilities, continue governed work through the existing owners, and produce an owner-visible verified outcome without relying on undocumented builder memory or stale cached authority state.

It should also pass the human-altitude test: the deployment must not merely create autonomous machinery. It should reduce operational gravity and return usable capacity to the human while keeping purpose, direction and reserved authority upstream.

> **Do not confuse the wing with the flight.**
