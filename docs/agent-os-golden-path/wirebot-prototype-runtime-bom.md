# Wirebot prototype runtime bill of materials

**First inventory pass: November 28, 2026. Status: iterative until complete.** This is the public, expression-ordered crosswalk from prototype capabilities to installer and onboarding requirements. It is not an install manifest or a live configuration export. The [expression package BOM](16-wirebot-five-expression-package-bill-of-materials.md) owns package inclusion and entitlement; use the [installer gap register](15-wirebot-five-model-greenfield-brownfield-installer-gap-register.md) for remediation. The restricted inventory holds deployment-specific names, versions, operational evidence and private repository links.

> **Inventory and Setup Agent:** Keep this matrix iterative until complete. Reconcile it after installer, onboarding or runtime changes and when new live evidence arrives. Add or retire a stable row before changing what is inherited. Record owner, package disposition, exact version or contract, discovery path, authority, test and receiver/effect evidence (or a reasoned exclusion) in the owning record. Never use discovery as authorization to install, enable or copy a live job. Maintain one public crosswalk and one restricted evidence companion.

## How to read the levels

**Level 1 is model-free.** Fixed rules, scheduling, health checks, alarm decisions, receipts and their configured delivery must not require a model. This is an execution property, not an expression. Proto can use one-shot safety checks and the host can have its own maintenance, but **no Wirebot-owned recurrence or recurring alarm ships in Proto**. From least to greatest: **Proto → Tempo → Crew → Chief → Sovereign**. A higher expression inherits compatible, authorized capability contracts; it does not inherit enabled jobs, accounts, access, credentials, state, topology or provider defaults.

For inventory evidence, distinguish **documented → present → loaded/registered → exercised → outcome verified**. Registered or enabled does not prove execution; successful execution does not prove delivery or an authorized business effect. Track disabled, held, historical and out-of-scope objects separately, never as install defaults. Keep these evidence states separate from package disposition (required, selectable, conditional or excluded). Examples below are capability families to reconcile, not a claim every component is in active use or every check has passed.

## Matrix by first eligible expression

| ID | Kind | First eligible | Capability or interface | Installer/onboarding verification |
| --- | --- | --- | --- | --- |
| WB-P01 | Control / CLI | Proto | One-shot environment discovery, readiness, health, evidence and recovery | Identify the runtime and executable; distinguish missing, reusable, conflicting and unsupported installations. Prove a model-free health/receipt check and a scoped recovery; do not add recurrence. |
| WB-P02 | API / CLI | Proto | Verified offer, issuance, enrollment, admission and onboarding progress | Verify exact paid or approved expression before activation. Bind the enrolled operator and instance; show steps and receipts in the onboarding surface without making it the execution owner. |
| WB-P03 | Plugin / API / CLI | Proto | Bounded interactive runtime, Pi or approved compatible adapter, model/provider adapter and one operator channel | Verify eligible adapter/revision, actual identity and a received first response; provider catalog/installation alone does not grant model or account use. Prove deterministic checks separately from inference. |
| WB-P04 | Plugin / API / CLI | Proto | Focusa or approved equivalent: task continuity, scoped authority, correction and evidence | Resume the correct task and scope after reconnect; check authority/evidence in the owning service. Awareness is not permission and is not proof of a durable mutation. |
| WB-P05 | Plugin / API | Proto | UIAI or approved compatible browser interface; bounded human/agent interaction | Verify the selected session, actual action and evidence through its owning adapter. Do not substitute an installed generic browser integration. |
| WB-P06 | Plugin / API | Proto | Current-task working state and evidence | Prove bounded resume and correction without importing another operator’s data, history or cross-tenant authority. |
| WB-T01 | Routine / API / CLI | Tempo | Scheduled and event-driven jobs; routine register, manual and natural execution, deduplication | Name each trigger owner and approved job scope. Prove a natural run, no duplicate effects, pause/resume, and a useful receipt. Keep model-assisted work separate from the deterministic trigger path. |
| WB-T02 | Alarm / API | Tempo | Severity, required delivery, quiet rules, acknowledgement, retries and recovery | Trigger a safe test for each required path; verify the intended receiver, acknowledgement/recovery, bounded retries and no duplicate notifications. Prove this with inference unavailable. |
| WB-T03 | Routine / alarm / CLI | Tempo | Sensors, recurring preflight, heartbeat/availability, observability and housekeeping | Distinguish Wirebot-owned recurrence from host/vendor maintenance. Verify one owner, model-free detection, stale-signal behavior and routing; do not copy a prototype timer. |
| WB-T04 | Routine / alarm / CLI | Tempo | Scheduled backup, integrity checks and restore alarms | Verify retention and destination authority, backup integrity, alert receipt and a scoped restore. These are recurring safeguards, not the Sovereign custody package. |
| WB-T05 | Routine / plugin / API | Tempo | Bounded scheduled operator workflows and reviews; optional enrolled source, inbox, calendar or messaging integrations | Verify model/account selection if needed, exact source and receiver scope, human approval where required, idempotency and actual effects. No workflow or account is copied by default. |
| WB-C01 | Routine / plugin / API / CLI | Crew | Workforce Composer, Foreman and bounded specialists; routing, queue, acceptance and recovery | Admit each worker and executor, prove one writer and native acceptance, then read back the actual effect. A queue or orchestration service being online is not integration proof. |
| WB-C02 | Routine / alarm / API | Crew | Worker/specialist health, escalation, conflict and failed handoff recovery | Prove failed or stale work routes to the responsible lane; replay only after confirming effects and ownership. |
| WB-H01 | Routine / alarm / plugin / API | Chief | Persistent OpenClaw runtime and cross-domain coordination, operating pulse and escalation | Verify session/instance persistence and actual owner-wide outputs. Verify admitted connectors separately; narrower persistence or a job label is not Chief readiness. |
| WB-H02 | Plugin / API / CLI | Chief | Contextual memory and connector federation; operator state, task continuity and curated knowledge | Verify each source, tenant/grant, purpose, write owner and data boundary. Distinguish conversational memory, structured and episodic records, working context, projection and knowledge. Do not confuse any one store with the others. |
| WB-H03 | Plugin / API | Chief, conditional | Expanded channels, voice/meeting or collaboration adapters for owner-wide work | Check explicitly selected channel/room identity, consent, media, applicable permissions and receipt. Optional adapters are not presumed entitled or exercised. This does not change the one-channel Proto contract. |
| WB-S01 | API / CLI / alarm | Sovereign, contracted | Dedicated private mesh or local body, instance routing and failsafe | Verify contracted host/account custody, scoped admission, failover and rejection of unintended destinations. A reachable endpoint is not estate qualification. |
| WB-S02 | Routine / alarm / API / CLI | Sovereign, contracted | Estate-level backup/recovery, retention, portability and export | Prove restore and owner access to usable export across the contracted scope, including fallback without inference. Do not transfer prototype data to the new estate. |

## First-party packages and plugins for OpenClaw

One row per artifact we build or maintain, including source-only and compatibility artifacts. This is a product crosswalk, not a report of which artifacts are loaded, enabled or entitled in any deployment. An upstream adapter with the same plugin ID does not satisfy an in-house artifact row. The restricted evidence holds exact package names, releases, provenance and observed states.

| ID | First applicability | First-party artifact | Kind | Crosswalk | Installer/onboarding check |
| --- | --- | --- | --- | --- | --- |
| OC-01 | Proto, compatible adapter | Focusa Awareness | Plugin | WB-P04 | Keep scoped continuity and advisory awareness distinct from admission. |
| OC-02 | Proto, compatible adapter | UIAI Engine OpenClaw adapter | Plugin | WB-P05 | Verify the registered browser interface; no generic browser substitute. |
| OC-03 | Tempo, or host control plane | Wirebot Sensors | Plugin | WB-T03 | Qualify signal ownership, no-model checks, and alarm routing. Not a Proto schedule. |
| OC-04 | Tempo, or host control plane | Guard host-control adapter | Plugin | WB-T02 | Treat administrative controls separately from the scheduler alarms. Do not ship owner access as a default. |
| OC-05 | Crew | Wirebot Work Queue | Plugin | WB-C01 | Verify explicit worker admission, one writer and accepted effects. |
| OC-06 | Chief, contextual use | Wirebot Memory Bridge | Plugin | WB-P06 / WB-H02 | Verify context authority and storage boundaries; do not copy live memories. Bounded Proto task state does not imply this bridge. |
| OC-07 | Chief, conditional | Wirebot Discord Context | Plugin | WB-H02 / WB-H03 | Separate contextual enrichment from the upstream Discord transport. |
| OC-08 | Chief, conditional | Wirebot Voice Relay | Plugin package | WB-H03 | Verify selected voice transport, consent, and the intended destination. |
| OC-09 | Chief, compatibility only | Wirebot Google Meet adapter | Plugin package | WB-H03 | Keep the in-house compatibility artifact separate from the upstream meeting adapter. |
| OC-10 | Chief, compatibility only | Wirebot Zoom Meetings adapter | Plugin package | WB-H03 | Keep the in-house compatibility artifact separate from the upstream meeting adapter. |
| OC-11 | Chief or contracted Sovereign, conditional | Wirebot Workspace Sync | Plugin | WB-H02 / WB-S02 | Qualify the projection boundary and destination; do not infer activation from the presence of another sync service. |
| OC-12 | Cross-expression package, after profile selection | Wirebot Core expression bundle | Release package; not a plugin | WB-P01 / I02 | Select the approved composition and version; the release manifest is not installation evidence. |

## Installer and onboarding checks still to close

| Gap | Owning surface | Evidence that closes it |
| --- | --- | --- |
| I01 — Exact package | Offer/payment and issuance; installer preflight | Approved/paid offer → authenticated proof → exact expression → enrollment/admission. Show failure or safe hold for wrong or ambiguous proof. |
| I02 — Greenfield | Installer and runtime packages | Verified dependency and version manifests plus successful scoped install/rollback for each applicable expression. Base bootstrap is not the full expression. |
| I03 — Brownfield and mixed estate | Installer discovery and runtime admission | Read-only audit → explicit reuse, repair or hold → installed-instance and tenant match → reversible, typed execution. No guessing from service names or reusing unverified accounts. |
| I04 — First useful outcome | Setup UI, typed executor and owning service | App progress tied to real step receipts; first receipt in the intended channel; recovery/resume after interruption without reapplying effects. |
| I05 — Recurrence and alarms | Runtime, scheduler and delivery | Natural run plus received output (or observed expected silence); test outage and recovery separately. Exercise threshold, deduplication, acknowledgement and no-model paths. |
| I06 — Higher expression and optional adapters | Component owners and admission | Verify worker/connector admission and least scope per selected package. Validate dedicated operations on a contracted estate; document every deliberately excluded dependency. |
| I07 — Inventory and repository coverage | Inventory and Setup Agent, component maintainers | Every relevant job, alarm, plugin, API and CLI maps to a stable row, an owning artifact and independently observed evidence or an explicit exclusion. Complete public-safe backlinks and private owner links. |

Before using a row as an installer input, run the applicable checks for **clean, existing and mixed** setups. For observations with external effects, verify the receiving service or destination; confirm expected quiet separately from failed delivery. Record the exact failure and what remains held, not a generic success label.

## Ownership and links

- SOVOS: [documentation index](../README.md), [package BOM](16-wirebot-five-expression-package-bill-of-materials.md), [installer gap register](15-wirebot-five-model-greenfield-brownfield-installer-gap-register.md).
- Existing SOVOS sources: [routine compiler and template library](../../SOVOS_ROUTINE_COMPILER_AND_TEMPLATE_LIBRARY.md) (routine contracts and templates); [Master Loop alarm design](../03-sovos-master-loop-alarm-and-simulation-design.md) (alarm semantics and design). Neither is a record of what the prototype actually runs.
- Public component sources: [Focusa Pi awareness inventory](https://github.com/Startempire-Wire/focusa/blob/main/docs/current/PI_PLUGIN_AWARENESS_HANDOFF_INVENTORY_2026-06-15.md) (historical subsystem inventory); [UIAI Engine API exposure inventory](https://github.com/WPUIAI/uiai-engine/blob/main/docs/AGENT_NON_BROWSER_API_EXPOSURE_INVENTORY.md) (subsystem surface); [Focusa Workforce](https://github.com/Startempire-Wire/Focusa-Workforce-Extension) (optional governed worker interface); [Wirebot Voice Relay](https://github.com/Startempire-Wire/wirebot-voice-relay) (optional voice transport). Component owners retain their inventories. Do not copy their tables here.
- Proposed installer follow-through: [expression-aware preflight](https://github.com/Startempire-Wire/agent-driven-life-business-os/pull/45) and [inclusion matrix/service install manifest](https://github.com/Startempire-Wire/agent-driven-life-business-os/pull/48). These proposals are not runtime or onboarding proof.
- Restricted component owners link back to these row IDs from their own repositories. Keep private repository names and deployment evidence in the restricted inventory only.
