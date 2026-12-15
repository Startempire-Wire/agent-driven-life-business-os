# SOVOS Master Loop — Source Coverage, Integration Seams and Completeness

Integration completeness includes the [component contract09](09-sovos-master-loop-composable-provenance-and-agent-first-contract.md).
Every source and seam declares identity, purpose, typed composition boundaries,
feedback/evidence coverage, errors and machine interfaces. Preserve origin and
scope across handoffs; missing coverage remains explicit, never an invisible blob.

**Status:** INCUBATING — source-backed draft register; not a task queue, runtime registry or approval.<br>
**Draft revision:** 0.8.0, 2026-10-12 — full specified implementation scope restored.<br>
**Parent:** [Master Loop](02-sovos-master-loop-draft.md).<br>
**Behavioral annex:** [alarms and simulations](03-sovos-master-loop-alarm-and-simulation-design.md).<br>
**Detailed paper contract:** [integration blueprint](05-sovos-master-loop-integration-blueprint.md).<br>
**Exact/proposed handoffs and policy resolution:** [contract sheets](06-sovos-master-loop-contract-and-policy-resolution.md).<br>
**Worked decisions, finite applicability and final review:** [planning closure](07-sovos-master-loop-planning-closure-and-worked-decisions.md).<br>
**Module/upgrade architecture and developing memory interface:** [modular blueprint](08-sovos-master-loop-modular-composition-and-evolution-blueprint.md).

## 1. Evidence discipline

The operator requested grounding in the ecosystem's documentation, repositories and specifications before any coding. This register makes that ambition inspectable rather than pretending every repository or spec has already been read.

Evidence levels are separate: indexed; content-reviewed; source-implemented; installed/configured; reachable; authorized for exact operation; consumer-verified; outcome-accepted. A document's LIVE/CURRENT label describes its contractual role, not runtime proof. Dated proof remains dated unless revalidated. An incomplete read is not a whole-corpus audit.

Current activity: implement everything specified under the owner's explicit correction. [Closure §8](07-sovos-master-loop-planning-closure-and-worked-decisions.md) supersedes unauthorized feature deferrals, keeps all 50 obligations/full capability families required, and orders an initial complete case through full acceptance. Simplify process and use focused running checks; no omitted models/context/memory/workforce/recovery/composition/surface family or three-check stopping boundary. SOVOS bootstrap is blocked by the real owner/daemon UID boundary, but the doctrine repository is not the runtime owner. Core is independently verified with ready baseline/Genesis; the current request still needs its own matching Core Trajectory/Workpoint before code/dispatch admission. The future memory ABI stays provisional. No private data, product code/schema, Tasks/graphs, services/demos or runtime activation changed; sibling work is preserved.

### 1.1 Working-tree provenance

| Repository/path | Observed local baseline | Review boundary |
|---|---|---|
| SOVOS `/root/agent-driven-life-business-os` | `b5ece20a145fbe54fa3df5d6d7bc4773b103df9d`, published 0.7.0, clean before 0.8.0; prior 0.6.0 `62dbd9d`; prior 0.5.0 `a3b6892`; earlier 0.4.0 `541717e`, 0.3.0 `6c74b7e`, 0.2.0 `1bde0f4`, original `695738c` | Only the eight existing Master Loop documents/index changed; no new annex or product code |
| Focusa `/home/wirebot/focusa` | Older local `16f2eeef0`; local identity/task artifacts preserved | Local selected source is not latest public main; no checkout/update/installation performed |
| Focusa published source | `b10c605e1e0ccbdb43d9650945adde7a87fec25d`, GitHub main observed 2026-10-11 | Current guide and selected core documents/code cached read-only; not installed/runtime qualification |
| Wirebot Core `/home/wirebot/wirebot-core` | `84eee29`; extensive staged/unstaged concurrent work | Current file contents may exceed HEAD; memory/native transition and other staged work are not certified deployed |
| Wirebot App `/home/wirebot/Wirebot-App` | `631a544`; local task artifacts modified, AGENTS untracked | Product process/specs plus selected pure TypeScript projections; runtime wiring unverified |
| Veragensia `/home/wirebot/veragensia` | `847eaee` | Profile/owning-spec inventory and cross-product boundaries; no hardware/actuation acceptance |
| UIAI `/home/wirebot/uiai-lab` | Directory contains demo/workforce material and is not itself a Git root | Not identified as authoritative UIAI Engine checkout; no product-source ownership inferred |
| OpenClaw installed package | `2026.7.1-2 (0790d9f)` reported by CLI; package cron/session docs and selected bundled code | Installed artifact/source observation only, not configured/live scheduler or private data inspection |

These are local observations, not a statement that every remote branch/runtime matches. Short hashes are provenance aids only. Private runtime configuration and secrets are deliberately excluded from public draft content.

## 2. Source ledger — reviewed foundation

### 2.1 SOVOS controlling and supporting sources

| Source | Review use | Remaining boundary |
|---|---|---|
| [Owner Constitution](../OWNER_AUTHORITY_CONSTITUTION.md), [AGENTS](../AGENTS.md) | Owner-rooted authority, requested activity, correction, scoped operations | Draft preservation is not implementation/deployment permission |
| [Cryptographic Authority](../CRYPTOGRAPHIC_AUTHORITY_PROFILE.md) | Identity/constitution/runtime hashes, canonical serialization, exact signed delegation and revocation reviewed | A model/process name is not authority; no new principal/key/delegation created |
| [Repository Integrity](REPOSITORY_INTEGRITY.md), [docs router](README.md) | Status vocabulary, protected paths, one canonical concern | This synthesis remains INCUBATING and does not replace current doctrine |
| [Current Ecosystem Architecture](../CURRENT_ECOSYSTEM_ARCHITECTURE.md) | Full-source review during the session; current key boundaries re-read | Product implementations and installed bindings require independent proof |
| [Information Infrastructure](../SOVOS_INFORMATION_INFRASTRUCTURE.md) | Full re-read: identity, typed meaning, provenance, distributed owners | No central fabric service or universal ontology inferred |
| [Human Freedom](../SOVOS_HUMAN_FREEDOM_OPERATING_DOCTRINE.md), [Driverless Business](../SOVOS_DRIVERLESS_BUSINESS_DOCTRINE.md) | Full re-read: human placement and mapped delegated operation | Maturity prose is not a demonstrated driverless domain |
| [Freedom & Leverage](../SOVOS_FREEDOM_AND_LEVERAGE_OPERATING_MODEL.md) | Full re-read: three frontiers, economic/financial/life spines, Perpetua | No universal score, automatic spending or replacement purpose |
| [Mathematical Intelligence](../SOVOS_MATHEMATICAL_INTELLIGENCE_AND_COMPOSABLE_EXPERIENCE.md) | Full re-read: four registries, engine families, human-meaning contract | Staged architecture; algorithms/catalog do not prove running alarms |
| [Routine Compiler](../SOVOS_ROUTINE_COMPILER_AND_TEMPLATE_LIBRARY.md) | Full re-read: five objects, determinization, trigger/reliability/promotion | Generalized compiler/runtime still partial |
| [Cross-Product Seams](../CROSS_PRODUCT_SEAM_CONTRACT.md) | Full re-read: refs, revision/freshness, replay, attention versus resolution | No new global clock/event bus/store |
| [Owner Channels](../SOVOS_OWNER_NOTIFICATION_AND_RESPONSE_CHANNEL.md) | Full re-read: SMS-first where viable, ntfy limits, replies, privacy | Deployment-specific routes and consumer proof required |
| [Portable Memory](../PORTABLE_MEMORY_REFERENCE_PROFILE.md) | Full re-read: incubating lifecycle, tiers, causal eval, ownership gaps | Small-corpus substrate; transcript ownership and production parity unsettled |
| [Agent Computer](../AGENT_COMPUTER_REFERENCE_PROFILE.md), [Ambient Operator](../AMBIENT_OPERATOR_REFERENCE_PROFILE.md) | Purpose/roles/enforcement/conversation sections reviewed | Remaining detailed owning-spec conformance must be audited; not ambient surveillance consent |
| [Contract Optimization](../AGENT_CONTRACT_OPTIMIZATION_PROFILE.md) | Core law, ownership, classes and provenance sections reviewed | Remaining evaluation/migration details pending before any policy changes |
| [Golden Path](../AGENT_OS_GOLDEN_PATH.md) | Current spine/owner/hosting/authority sections reviewed | Detailed deployment sequence remains its existing owner; not forked here |
| [Workforce Catalogue 09](agent-os-golden-path/09-composable-ai-workforce-catalogue-and-client-assignment-matrix.md) | CRIST, worker lifetimes, human VAs, existing managers and memory boundaries reviewed | Remaining profile-by-profile applicability and live capability proofs pending |
| [Discovery 12](agent-os-golden-path/12-full-surface-business-discovery-audit-and-workforce-inference.md) | Full re-read: authorized source coverage, evidence classes, existing work | No actual all-account/device discovery performed by this draft |
| [Portfolio Compiler 13](agent-os-golden-path/13-portfolio-business-compiler-routine-analytics-and-leverage-progression.md) | Full re-read: private loop, setup modes, analytics, optional W.I.N.S. | Not a deployed general compiler |
| [Runtime Closure 14](agent-os-golden-path/14-routine-compiler-runtime-closure-plan.md) | Full re-read: inquiry slice, exact instance/grant/trigger/evidence chain | Existing plan is referenced, not newly decomposed or activated |
| [Seam/Autonomy Audit 11](agent-os-golden-path/11-agent-os-golden-path-seamless-autonomy-gap-audit.md) | Full re-read: identity/workforce/delegation/work-lifecycle/attention/correlation, credentials, memory, control, compatibility, optional federation and closure | Listed joins remain gaps unless separately proven; existing execution-order examples are not activated |
| [Templates](../routine-templates/README.md), [packs](../routine-packs/README.md) | Current catalogs enumerated/re-read; canonical versus compatibility paths | Individual JSON policy/step fit must be reviewed for each chosen binding |
| [Commercial pilot](commercial-work/WIREBOT_HUBSPOT_PILOT.md) | Read-only source boundary, private binding and existing-profile reuse | ChatGPT CRM access is not Wirebot runtime access; no contact/account facts copied |

### 2.2 Machine-readable contract seams

No schemas were changed. Existing strict v1 contracts should be reused where adequate; unsupported additions require explicit evolution, fixtures and old/new consumer proof.

| Existing artifact | Intended reuse / inspection disposition |
|---|---|
| `contracts/operator-routine-instance.v1.schema.json` | Full review: compiled step input/output refs, operation/decision/prompt/attention refs, consequence/idempotency; supervision, grants, trigger owner, reliability, acceptance, lifecycle/privacy |
| `contracts/operator-attention-policy.v1.schema.json` | Full review: notification classes, channel routing, quiet hours, coalescing, consequence ceiling, source revalidation, lock-screen policy |
| `contracts/operator-routine-template.v1.schema.json` | Previously reviewed; recheck exact enums and bindable parameters before draft contract evolution |
| `contracts/operator-routine-candidate.v1.schema.json` | Full source review: evidence/fit/current state/human boundary/readiness; alarm-to-candidate and actual consumer linking remain qualification requirements |
| `contracts/operator-routine-blueprint.v1.schema.json` | Identified owner-specific preview; exact obligation/cell additions pending |
| `contracts/operator-routine-pack.v1.schema.json` | Canonical catalog composition; not identity/activation |
| `contracts/operator-leverage-snapshot.v1.schema.json` | Base private outcome/capacity projection; inspect exact fields before richer economic/life extensions |
| Specified families `operator.attention.v1`, `operator.correlation.v1` | Source-bearing presentation/correlation are specified in current doctrine/audit, but corresponding JSON Schema files are NOT present in this checkout's `contracts/`; materialization and exact case mapping remain gaps |
| Specified closure and opaque credential-use seams | Conceptual cross-product boundaries, not existing `operator-closure` or `operator-credential-use-ref` JSON Schema files in this checkout; exact product contracts/binding remain to be verified |
| `contracts/operator-environment.v1.schema.json` | Dedicated full-Sovereign semantics; cannot relabel managed containers |
| `contracts/operator-commercial-work.v1.schema.json`, `contracts/operator-commercial-work-binding.v1.schema.json`, `commercial-work/revenue-engine.v1.json` | Existing commercial composition/private binding; no added prospecting v1 enums by implication |

The `contracts/` directory inventory was checked during this revision. Distinguish its materialized files above from specified-only families; neither naming nor file existence proves field compatibility. Shared contracts may carry refs, not customer-specific source bodies or reusable secrets.

### 2.3 Product/spec evidence

Paths below are exact inspected or session-carried references, not cross-repository relative Markdown links.

| Product/source | Grounding and evidence level |
|---|---|
| Focusa `docs/05-intuition-engine.md` | Full re-read; asynchronous, zero-blocking signals only; cannot decide/act/write memory/mutate focus |
| Focusa `crates/focusa-core/src/intuition/signals.rs` | Source inspected: existing `create_signal` uses origin/kind/frame/summary/payload ref/tags; not a full cross-domain alarm contract |
| Focusa `docs/97-focusa-reflex-primitives-spec.md` | Full re-read: typed trigger/context/reflex/evidence/escalation; current registry exposes advisory metadata |
| Focusa `crates/focusa-api/src/routes/reflex.rs` | Selected code inspected: registry-backed read summaries mark `advisory_only: true`; discovery is not activation |
| Focusa `docs/current/FOCUSA_BRAIN_BODY_ANALOGY_GAP_MAP.md` | Organism map/table reviewed; dated 2026-05-26; long corpus index not re-audited as current exhaustive inventory |
| Focusa `docs/UNIFIED_ORGANISM_SPEC.md` | Relevant authority/data/promotion/degraded/integration/retention/JARVIS sections reviewed; older April snapshot conflicts recorded below |
| Focusa `docs/78-bounded-secondary-cognition-and-persistent-autonomy.md` | Status/authority/closed-loop sections re-read; normative target with explicit partial/docs-only limits |
| Focusa `docs/100-context-cognition-spec.md`, `docs/61-domain-general-cognition-core.md` | Earlier session review: bounded/advisory context and generic cognition; not document-ingestion proof |
| Focusa `docs/137-focusa-temporal-authority-deadlines-urgency-grounded-forecasting-spec.md` | Status, ownership, goals and temporal laws re-read; normative draft, not all implemented |
| Focusa `docs/138-focusa-prediction-outcome-calibration-metacognitive-learning-transfer-and-epistemic-governance-spec.md` | Status, maximal primitives, ownership and scope re-read; no full-lineage implementation claim |
| Focusa `docs/167-governed-procedure-compiler-design.md` and `crates/focusa-core/src/procedure_compiler.rs` | Document is design-stage but exported pure `compile_plan` and unit-test source exist; compiler digest omits material semantic fields in both older local and pinned public source; no full routine engine/runtime proof |
| Focusa `docs/current/CALLGRAPH_IMPLEMENTATION_STATE_2026-08-16.md` | Dated inventory understates later source: settlement route exists; not authoritative current worker/consumer proof |
| Focusa `crates/focusa-api/src/routes/callgraph.rs`, `crates/focusa-core/src/callgraph_store.rs` | Selected public dispatch/settlement sections at `b10c605`: ledger commitment differs from worker execution; receipt-only outcome storage and completion-before-compensation ordering require owning-program qualification |
| Focusa #618 and `docs/agent/02-focusa-cohesive-project-flow.md` | Full current issue body/late comments and full pinned guide read: whole coverage plus Prepare/Act/Reconcile/Advance; source-level closure recorded, installed/cross-harness obligations remain distinct |
| Focusa Specs 102/143/164 | Current pinned selected orientation/authority/Genesis and full short Workstream design; project HLT durability, conditional onboarding, continuity and control-plane ownership; no deployed full-flow-kernel claim |
| Exact Workset Flow Ledger Spec 149; proposal-to-settlement Spec 136 | Pinned authority/Workset-Trajectory-Workpoint and verifier/completion/settlement sections read; not full corpus or every operation/call-site conformance |
| Focusa `docs/135b-crist-project-genesis-context-role-interview-spec-tasks.md` | Status, CRIST sequence, iterative state machine and corpus-versus-prompt sections re-read; draft requires approved Spec before Tasks and does not silently rewrite accepted artifacts |
| Focusa `docs/135f-domain-general-ontology-core-semantic-graph-domain-packs-and-reactive-context-spec.md` | Status, foundations/partial implementation and candidate-to-canonical graph/projection sections re-read; domain packs do not create independent runtimes or grant authority |
| Focusa Spec 181 conversation and Spec 175 roles | Full pinned source read in 0.4.0: 181 names Core meaning/lineage/ledger and runtime/provider boundaries but is DRAFT; 175 is concept, not an installed universal permission gate |
| Focusa Spec 137 + `routes/temporal.rs`, core `temporal.rs` | Selected actual scope/request/claim/commit/revise definitions and calendar/authority sections: project-bound time, versioned result/receipt, optional filters not exact-subject proof; no real claim committed |
| Focusa specs 153/182–184, 156, 174; remaining 149/136/138/137 sections | Inventory/prior-session or selected-section basis only; applicable contract/call-site/runtime conformance remains pending |
| Focusa `apps/focusa-awareness/{README.md,index.ts,openclaw.plugin.json}` | Earlier session source/installed divergence evidence; current remote parity not reverified |
| Wirebot Core `docs/specs/PROACTIVE_KERNEL_v3.md` | Relevant historical quality/continuity/sensor/anti-duplication portions re-read; not a runtime prompt or current architecture authority |
| Wirebot Core `docs/MEMORY_DELIVERY_JOBS.md` | Full re-read on 2026-10-11; current concurrent native source work, V1 production, disabled native writes, incomplete cutover/single-writer qualification |
| Wirebot Core `cmd/scoreboard/memory_review_commit.go` | Full inspected local source: `commitApprovedMemory` transaction commits review and allowed sink jobs together; acknowledgement is not provider delivery |
| Wirebot Core `cmd/scoreboard/letta_memory_delivery.go` | Full inspected local source: `deliverNativeLettaMemory` reconciles committed source-qualified content, returns bound provider receipt; not a separate reasoning loop |
| Wirebot Core `cmd/scoreboard/letta_approved_recall.go` | Full inspected local source: current approval, payload hash, exact native/provider binding and committed content checked before disclosure; lexical bounded operator-only recall, not generalized workforce memory |
| Wirebot Core `plugins/wirebot-sensors/index.ts` | Selected local source inspected; synchronous poll functions and prompt hooks coexist with timers; do not generalize historical OVH repair to this checkout |
| Wirebot Core `main.go`, `tenant.go`, `auth.go`, selected `memory.go` and native state/recall handlers | 0.4.0 registration/auth/source inspection: queue/review/delivery/trace scoped; native recall/state operator-only main routes; unversioned generated-ID submission lacks inspected caller dedupe/CAS; trace is private-content. Payload-sensitive job resets/guarded completion already exist; no older correction-deduplication diagnosis revived |
| Wirebot Core memory/Context Core/integration/operations docs and bridge/native code | Earlier session sources plus selected 0.4.0 reads; actual deployed wiring and generalized role disclosure remain unproven |
| Wirebot App `docs/04-wirebot-app-system-map.md` | Current foundation/availability/Google/Flow Mesh/campaign/Perpetua sections re-read; remaining IA/source conformance pending |
| Wirebot App `docs/05-wirebot-app-core-process-contracts.md` | Full process content reviewed, including P1–P11: discovery, correction, routines/research, UI parity, optional participation and commerce |
| Wirebot App `docs/07-wirebot-perpetua-demo-pivot-spec.md`, `docs/10-wirebot-body-independent-partner-continuity-addendum.md` | Full re-read; public demo distinct, one persistent relationship across bodies |
| Wirebot App `src/lib/contracts/perpetua.ts` | Selected pure projection helpers reviewed; active capabilities, routine history/research controls are not backend enforcement or compiler proof |
| Wirebot App `src/lib/ui/trusted-catalog.json` | Exact artifact located; upstream owner and component/version/action conformance need verification |
| Veragensia docs 193/194/195/199/201 | Exact paths inventoried and portable profile reviewed; machine-enforcement/control/transfer/ambient acceptance not re-proven |
| OpenClaw package `docs/automation/cron-jobs.md`, `concepts/session.md`, `reference/session-management-compaction.md` | Full installed-source doc review: SQLite cron, payload/admin boundary, delivery versus message, trigger/retention behavior, Gateway capture/reset/compaction/maintenance; no customer config/session/job access or modifications |
| OpenClaw bundled `server-cron-Cwg2hJro.js`, `cron-cli-CUWsIakL.js`, `cron-tool-C9qaFGtt.js` | Selected source review: declaration-key convergence can update definitions; actual CLI forwards that key; internal conditional update is not demonstrated public CAS. Installed artifacts are not runtime acceptance |
| Core `MEMORY.md` slot section, `MEMORY_BRIDGE_STRATEGY.md` selected anchors, bridge manifest/source inventory, current delivery doc selected section | 0.6.0: existing memory-tool slot/extension bridge and native V1/provider delivery owners are evidence, not a finished general plug-in ABI. Historical status claims remain unqualified; extensive concurrent Core changes preserved |
| Operator's developing memory plug-in blueprint | Operator-stated unfinished work; required Master Loop roles in 08 §7 remain provisional. Exact future document/revision/ports/lifecycle/compatibility must be supplied/reconciled by its owner, not fabricated here |
| JARVIS archived original | Earlier full-session review carried forward; seven-domain intent preserved, live claims rejected without new proof |

### 2.4 External research carried from this session

These primary sources ground candidate selection, not a new live benchmark. No licensed model was installed or paid inference requested for this preservation revision. Recheck exact current release, license, terms, route and hardware before binding.

| Source | Design contribution / unresolved claim |
|---|---|
| [TypeSafe API](https://docs.typesafe.ai/api), [models](https://docs.typesafe.ai/models), [confidence](https://docs.typesafe.ai/confidence) | Typed questions against bounded state; concentration is not empirical calibration; route/version/retention must be explicit |
| [Jev limitations](https://docs.typesafe.ai/model-jaggedness/jev-1.13), [fan-out](https://docs.typesafe.ai/patterns/fan-out) | Literalness, distraction, contradictory criteria and question applicability require tests; deterministic validation remains necessary |
| [Cloudflare Jev route](https://developers.cloudflare.com/ai/models/typesafe/jev/) | Different hosting/terms for the same model; not an independent competitor |
| [Decision 2.0 Kai](https://huggingface.co/vllm-sr/Decision-2.0-Kai-0.6B), [Lux](https://huggingface.co/vllm-sr/Decision-2.0-Lux-9B) | Local candidates; reported GPU latency is vendor/author evidence, not our consumer latency |
| [Laya](https://huggingface.co/convaiinnovations/laya), [Kev](https://github.com/jaredpalmer/kev) | Local alternatives; domain/language tuning and non-controlled comparisons limit general conclusions |
| [GLiClass](https://github.com/Knowledgator/GLiClass) | Narrow labeling candidate, not assumed typed-question parity |
| [Tononi & Koch 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4387509/) | Primary integration/exclusion, perturbation predictions, aggregates/feed-forward and virtual-versus-physical substrate sections inspected; no inference of conscious software |
| [IIT 3.0 primary paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003588) and [IIT 4.0 primary paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011465) | 3.0 overview inspected; 4.0 framework/identification and selected distinction/connectivity examples inspected, including copy-cycle versus specialized lattice; mathematical implementation audit remains incomplete |
| [Tononi/Boly/Massimini/Koch 2016](https://www.nature.com/articles/nrn.2016.44) | Public abstract/authors/references only; paywalled full article not read or purchased |
| [Kleiner/Tull formalization](https://doi.org/10.3389/fams.2020.602973) | Supplementary generalized mathematical treatment, not the requested primary lineage or assumed 4.0 identity |
| [IIT simulation design](03-sovos-master-loop-alarm-and-simulation-design.md), §12 | Versioned source-to-principle-to-test crosswalk, finite-model requirements and constrained multi-objective improvement; no numerical computation or deployed Phi |

## 3. Source coverage and affected-use qualification

The finite design denominator is now dispositioned in [closure §6](07-sovos-master-loop-planning-closure-and-worked-decisions.md): included contract boundaries, conditional capabilities, historical/unreviewed regions and excluded operational mutations. This is not a claim all repositories/code were audited. The table below retains source limitations and affected-use qualification; it is not an invitation to scan unrelated customers, private accounts, backups or every optional product before finishing planning. Actual source/contract contradictions in a selected seam still require resolution before its dependent decomposition.

| Owning area | Current coverage | Required qualification when selected |
|---|---|---|
| SOVOS doctrine/contracts/library | Central current sources reviewed; tracked Markdown inventory observed | Full disposition of remaining root profiles, Golden Path 02/05–11/handoff, structured artifacts and compatibility/history |
| Focusa core/API/harness/Workforce | Selected specs and source seams reviewed | Current source/runtime version; operation-specific inputs/outputs, grants, dispatch/settlement, continuation and consumer proof |
| Wirebot Core/OpenClaw/Context Core | Current docs plus earlier installed observations | Installed plugin/runtime revisions, existing schedules/sensors, genuine automatic inbound, memory and source-auth bindings |
| Wirebot App | Process/organism/body boundaries reviewed | Remaining IA/trajectory/controls, trusted catalog provenance, registered operation bindings, headless and UI consumer proof |
| UIAI Engine | Tool surface known; authoritative checkout not established here | Resolve actual product repo/revision/docs; adapter/error/diagnostic/Evidence/cleanup contracts and installed parity |
| Veragensia | Portable boundary and spec inventory | Exact trust/workload/lease/resource/transfer interfaces and accepted hosting profiles |
| Flow Mesh | Prior repaired projector/provider evidence carried | Current owning task/provider interface, human assignee mapping, loop/deduplication and closed-task versus outcome semantics |
| Knowledge/memory: Agent-KB, Agent Wiki, Mem0, Letta | Portable/current source boundary identified | Fresh retrieval provenance, retention/transcript owner, review/delivery/recall paths, writer fencing and restore proof |
| Public Perpetua/Arena | Explicit distinction recorded | Only public-safe simulation/story needs; do not modify demo for operational convenience |
| W.I.N.S./MeriFolio/Startempire federation | Current portable optional boundaries reviewed | Relevant exact optional projections/disputes/disclosure; off-path proof and no private critical-path dependency |
| SendyKit/campaign marketing | App/source ownership distinction recorded | Only if selected: exact sender/audience/version/suppression/callback/receipt contracts; not a mailbox dependency |
| Third-party connectors/model providers | Candidate sources identified | Current terms/license/version/privacy/cost and exact permitted operations, not an assumption of available credentials |

A repo is not fully reviewed because one README or entry point was opened. An unavailable remote region remains unavailable; it must not become "nothing there" or "all audited." Historical branches and compatibility paths should be dispositioned, not blindly merged into the current plan.

0.3.0's public Focusa review pins `b10c605` rather than treating downloaded files as fully reviewed. Guide/Intuition and issue content were read fully; ontology foundations/authority, secondary cognition roles/status, Context Cognition authority, Workset authority/Trajectory links and verifier/settlement sections were bounded reads. Other downloaded sections remain unreviewed. The older local guide path was absent; the current published guide was found through actual repository discovery, not interpreted as a product outage. Numerical prefix collisions (including two Spec 149 files) require exact title/path/version, not guessed filenames.

Issue #618 is closed, with source-level closure on 2026-09-22 and later publication updates retaining separate release/install/native-loading/consumer obligations. That status is neither absent work nor proof this Master Loop is installed. The blueprint §11 maps the connected contract and relevant primitive families; each actual operation still needs support/evidence disposition.

## 4. Integration contract sheets required before code

Every real seam needs a sheet with: source and consumer repo/revision; owner; exact entry operation/call-site; supported input/output and error versions; source identity/tenant/domain; data minimization/retention; current authority and credential-use; causal cursor/time/revision; replay/idempotency; lease/concurrency; timeout/backpressure; unavailable behavior; receipt/evidence/outcome; correction/pause/revoke; compatibility/migration; producer/consumer/interop/live acceptance. The [resolution annex](06-sovos-master-loop-contract-and-policy-resolution.md), B01–B12, now specifies the shared minimum and exact inspected/proposed entries. Missing facts remain explicit qualification/extension gates, not coder defaults.

| Seam | Existing anchor | Proposed connection / missing proof |
|---|---|---|
| Source → connector cell | Native provider API/event/query; current Wirebot sensors | Exact source classes, scopes, pagination/cursors and health envelopes; no universal ingestion service |
| Connector → intuition/salience | Focusa signal creation, Spec 05, Focus Gate | Scope-bearing bounded event mapping and source revision; domain coverage is not implied by frame signals |
| Expectation → due/absence | Source commitments; temporal authority; existing scheduler | Blueprint §§2,4–5 proposes source-owned expectation and scheduler-owned watch; qualify actual commitment/bind/check/cancel/health operations |
| Several signals → concern | Existing Wirebot product state and semantic correlation/attention/reflex seams | Blueprint proposes minimal Wirebot continuity projection, revision guards and reversible grouping; qualify product persistence/merge/split and notification consumers |
| Uncertainty → fast question | Routine step `decision_policy_ref` / `prompt_contract_ref`; secondary cognition | Provider-neutral question/output mapping, route policy, validator, budgets and abstention |
| Mathematical output → Intelligence Result | Existing four-registry architecture | Actual schemas/engine adapters, applicability and evidence/calibration; no new result database |
| Result → trusted composition | Wirebot trusted catalog/A2UI strategy | Registry/binding revisions, operation registration, error states and accessibility |
| Candidate → accepted instance | Existing v1 candidate/template/blueprint/instance; Focusa pure compiler | Blueprint §3 defines compiler owner/output/rejection and consequence mapping; actual supported linking, semantic identity, acceptance and current grants still need qualification |
| Accepted purpose → whole Workstream/Trajectory | #618, cohesive project guide, Specs 102/143/164 | Same scoped records, distinct goals/waypoints, full required coverage; HLT inference/promotion and current evidence/acceptance links |
| Workstream → Workset/CallGraph/Workpoint | Exact Workset 149 and CallGraph 155 owners | Membership differs from scheduling; cross-cutting links, real dependencies/returns/joins, exact frontier/continuation and independent completion |
| Source/semantic candidate → core primitives | Ontology 135F, reflex 97, Intuition 05, cognition 78, context 100 | Blueprint §11.4 maps input/output/guard consumers; exact registered operations, promotion/verifier policy and relevant family applicability required |
| Receipt → state/gap → advancement | #618 Prepare/Act/Reconcile/Advance and Spec 136 | Verification/settlement refreshes full-outcome gaps and dependency-valid next action; no last-leaf, queue-empty or stale-pre-effect completion |
| Instance → trigger/run | OpenClaw/provider-native scheduler | Installed scheduler API, exact revision, lease/replay/missed-run and durable receipt |
| Work → existing human/agent | Workforce Composer, Focusa, task/CRM owner, Flow Mesh | Identity, accepted responsibility, decline/reassign, capacity and minimal context |
| Assignment → permitted effect | Focusa/executor/provider; UIAI fallback | Live dispatch admission, machine enforcement, exact effect/recovery and receipt |
| Effect → outcome | Source/receiver + Focusa Evidence | Independent acceptance policy, disputed/partial/unknown state and durable settlement |
| Outcome → follow-through | Perpetua over source-linked obligation | Durable next-check owner, momentum hypothesis/horizon and valid terminal disposition |
| Attention → mobile/voice reply | Attention policy; Wirebot/OpenClaw channel owner | Exact channel identity, privacy, retries, authenticated correlation and consequence revalidation |
| Experience → memory/learning | Existing review/delivery and Focusa epistemic owners | Reviewable source/outcome episode → accepted revision → async bound sink receipt; no raw automatic promotion |
| Memory → current concern/action | Portable memory READ/MANAGE lifecycle; native approved recall source | Exact purpose/role scope, eligible revision, freshness, budget and live-source revalidation; no generic worker access inferred |
| Memory correction/delivery → loop health/context | Review eligibility, delivery jobs/trace and existing health owner | Invalidation, visible unavailable/denied state, causal ordering and consumer retrieval proof; no new clock/ledger |
| Body change → same partner | Veragensia/Focusa continuity; App addendum | Enforced handoff/fencing, supported capability loss and receiver proof |
| Integration evaluation → revised design | Isolated synthetic model | Defined transitions/controls; no simulation result becomes production authority |

## 5. Contradictions and compatibility constraints discovered

1. **Older unified-organism ownership:** April guidance calls Flow Mesh canonical task/work graph and Letta only local continuity. Current source/provider/Focusa work boundaries and ongoing native memory redesign are more specific. Preserve intent, resolve through current owners; do not import the old matrix wholesale.
2. **Older degraded-mode bypasses:** direct execution without Focusa and local shadow queues conflict with required current governance/canonical work. Read-only/degraded orientation is not an operational bypass.
3. **Historical JARVIS certainty:** "infrastructure works," heartbeat quotas, fixed model upgrades and mandatory continuous output are intent/history, not current proof. Preserve quality, sensors and continuity without always-execute or alert-volume rules.
4. **Intuition versus action:** Spec 05 cannot decide/act; Spec 97 discovery is advisory. A real permitted reflex effect belongs to the existing action/executor contract, not intuition or registry metadata.
5. **Procedure compiler versus routine compiler:** Spec 167 typed effect/confirmation design and SOVOS routine binding must be crosswalked. No second compiler or softened financial/security confirmation rule is assumed.
6. **Optional W.I.N.S.:** older App wording about outcome ownership must be reconciled with current SOVOS source-domain truth and optional progression. Private loop acceptance cannot depend on participation or public scoring.
7. **Native memory versus deployed V1:** concurrent native source proofs do not establish production cutover, role isolation or a provider/cross-host compare-and-swap lease. Current disabled-write boundary stays intact.
8. **Sensor checkout versus installed repair:** local source contains synchronous polling/prompt-hook paths; earlier OVH timer/asynchronous repair cannot certify this checkout or the present installed body without parity evidence.
9. **App helper versus operational authority:** pure capability/routine/research helper code is a projection; it cannot enforce source grants, research shutdown or backend revision-bound approval by itself.
10. **Catalog versus complete engine:** mathematical registries and routine JSON artifacts are present design/library; no general running organism or cross-business alarm fabric is inferred.
11. **Full-Sovereign versus managed service:** dedicated VPS/mesh/body contract is not a label for any container; local Kai or tailnet access alone proves neither tenant isolation nor sovereignty.
12. **Forecast versus deadline:** hazard/response estimates inform checks; they do not alter accepted source deadlines or waive temporal ownership.

[Closure §6.1](07-sovos-master-loop-planning-closure-and-worked-decisions.md) now records a definite recommended crosswalk for each of these twelve concerns. The paper no longer leaves their interpretation to a coder. Owner/product acceptance and actual consumer qualification remain separate; no sibling contract or runtime was silently amended.

## 6. Final design dispositions — not Tasks or approval

[Closure](07-sovos-master-loop-planning-closure-and-worked-decisions.md) finishes the bounded design recommendations. The following table distinguishes specified design from owner acceptance, deployment values and empirical qualification. These are finite dispositions, not a fresh open-ended planning queue.

| Design subject | Final candidate / parameter boundary | Later acceptance or qualification |
|---|---|---|
| Who persists alarm case/expectation state? | Source-native or authenticated explicit-owner intent; durable attributable source/watch binding; minimal conditionally revised Wirebot projection; existing scheduler; Focusa work. No compulsory external task per reminder | Owner/product review; exact extension and consumer qualification in contract sheets §§2–6, not a new commitment/task database |
| What is the minimum connector/result contract? | 06 B01/common handoff table and closure §4.3 fix typed source/result, coverage, units, assumptions, uncertainty and unavailable behavior; existing registries only | Exact native/accepted extension mapping and versioned producer/consumer proof |
| How are relevance/severity/uncertainty prioritized? | Contract sheet §9 specifies owner/time/consequence/critical path, fairness and parameter types/units/missing-value behavior | Binding-specific values/error costs and held-out calibration before affected activation; not fabricated portable constants |
| Which math engines improve actual cases? | Methods are reservoir, not mandatory footprint | Defined inputs/assumptions/baseline and measured benefit |
| Where does fast judgment execute? | Async; Kai local candidate; hosted only permitted | Hardware/licensing/quality/privacy/budget plus consumer latency |
| What are calibration/abstention thresholds? | Closure §4.2 fixes permitted-choice/error-cost procedure and two worked synthetic losses, not a universal threshold | Actual held-out calibration and owner-approved consequence costs before affected use |
| How are existing humans bound? | Paper-defined offered/accepted/declined/unacknowledged responsibility; incumbent reuse and fenced reassignment | Actual assignee identity/state/handoff/capacity interfaces and current allowed role/context |
| Which current scheduler/run owners are usable? | Installed OpenClaw docs/selected code qualify native command/trigger/declaration surfaces on source level; B03 specifies entry guard and readback | Public conditional mutation/fenced writer, actual current grants and terminal/receiver consumer acceptance; no admin/quiet flag bypass |
| Who maintains native business state? | Recommended primary-loop proposal → sole existing memory-owner sink writer; native disabled/V1 preserved | B11 writer generation, source revision, expiry/takeover, ambiguous completion and restore proof before cutover |
| Who owns transcript truth and retention? | Recommended Spec 181/Core meaning/lineage; actual runtime capture; deployment-owned retention; portable profile's unassigned status is not silently amended | Owner review of this exact crosswalk, B12 adapter/support, collection/correction/erasure/retention acceptance |
| How does outcome-then-momentum close? | Paper-defined independent receiver acceptance, bounded optional momentum, explicit terminal dispositions | Exact source predicates/verifier/settlement policy and horizon; receipt-only workflow completion cannot substitute |
| How does the full Workstream remain connected? | Blueprint §11: project HLT, goal branches, requirements/Worksets, graphs/Workpoints, core primitives and state/gap return paths | Exact supported relations and full coverage/Short-Medium-Full/native surface parity; no strict-container duplication or source-only runtime claim |
| Which setup/channel combinations are supported? | Provider-neutral, explicit hosting and SMS/push limits | Deployment-specific identity, consent, outage, accessibility and cost |
| What does the IIT experiment actually calculate? | Closure §7.2 fixes a four-unit/sixteen-state synchronous IIT 4.0 proposal, priors/background/grain/subset search and separate system/structure targets; off operational path | Numerical software/equation/partition conformance and published-vector reproduction before separately authorized scientific implementation |
| What is the complete source denominator? | Closure §6 assigns included/conditional/historical/excluded areas; current ledger preserves exactly reviewed sources | Accept bounded applicability; qualify actual selected bindings, never claim unreviewed corpus is audited |

### 6.1 Handoff to the agent owning memory implementation

**Reading path:** [Master Loop](02-sovos-master-loop-draft.md), §11.1 → [detailed blueprint](05-sovos-master-loop-integration-blueprint.md), §§8–9,11 → [contract resolution](06-sovos-master-loop-contract-and-policy-resolution.md), B09–B12/§9 → [joint memory simulation](03-sovos-master-loop-alarm-and-simulation-design.md), §10.1 → [IIT research](03-sovos-master-loop-alarm-and-simulation-design.md), §12 → [portable memory profile](../PORTABLE_MEMORY_REFERENCE_PROFILE.md), §§2–13 and ownership routing. These are revision 0.6.0 design proposals, not a memory cutover or implementation assignment. Also read [modular §7](08-sovos-master-loop-modular-composition-and-evolution-blueprint.md): the new plug-in blueprint is unfinished, and our required roles must be mapped/revised against its exact owning revision before dependent interfaces are frozen. Cite the exact fetched Git revision; being pushed does not prove a running agent loaded it.

**Respect active ownership:** this revision does not edit the portable memory profile, Wirebot memory docs/code, review queue, sink jobs, native bindings or V1 runtime. The memory agent continues its existing verified assignment. Its findings can revise these same documents; this handoff does not create another memory backlog, authority or writer.

| Existing source anchor | Reuse opportunity / boundary |
|---|---|
| Portable profile WRITE/MANAGE/READ and five tiers | Existing lifecycle and bounded disclosure; no sixth “gut memory” store |
| `commitApprovedMemory` | Atomic approved revision plus allowed delivery jobs; a Master Loop episode must use the owning review path, not call an internal helper without its authorization |
| `deliverNativeLettaMemory` / `nativeMemorySourceDocument` | Revision-qualified provider document and committed replay reconciliation; do not copy whole cases, raw transcripts or another source's authority |
| `recallNativeApprovedSources` / `handleLettaApprovedRecall` | Local code bounds query to 500 characters and results to 1–10; timeout is 15 seconds; checks current approval/provider binding. Operator-only and lexical: role/tenant-generalized retrieval is NOT proven |
| Documented `GET /v1/memory/delivery/jobs` and `GET /v1/memory/trace/{memory_id}` | Candidate delivery-health evidence surfaces; exact current registration/auth/version and runtime parity must be verified before binding |
| Existing native block/state bindings | Separate primary-loop state-maintenance seam; protected IDs/read-only flags, expected revision and qualified writer generation remain mandatory |
| Focusa evidence/epistemic outcomes | Link information-set/recall revision to result and correction; acceptance remains with source/receiver, not memory |

These are inspected source/doc anchors, not declared public callable contracts. The local Wirebot Core baseline is `84eee29` plus concurrent modifications; its source-qualified native work is not certified deployed by this draft.

**Questions the memory agent should resolve in the owning design, not improvise during a Master Loop build:**

- Which supported operations accept a minimal episode/correction candidate and expose its accepted source revision? Which interface states separate review, enqueue, provider delivery, recall and use?
- How can exact tenant/principal/domain/role/purpose and token/result budgets reach the real consumer without weakening current operator-only boundaries?
- How do rejection, erasure, supersession and expired eligibility invalidate caches/context and remain denied despite old immutable provider history?
- Which writer maintains native business state after verified outcomes? How are generation fencing, expected revision, pause/revoke and ambiguous completion proven across bodies/hosts?
- How are source correction and task/case truth reconciled without memory overriding live assignments, current grants or accepted outcomes?
- Where are transcript truth/retention and permitted episode summarization assigned? What must never be copied into shared doctrine or worker context?
- What actual consumer proves the later recall influenced an appropriate response? Which held-out/null-memory and missing-feedback controls expose a decorative connection?
- What current operation/schema errors and additive or versioned extensions are required? Any proposed shared envelope remains references-only until the owning contracts approve it.

**Receiving-agent disposition:** record each seam as supported-source-only, deployed/consumer-proven, unsupported, conflicting, or proposed extension, with evidence and exact source revision. Return corrections as bounded revisions to this register; never convert the gut–brain metaphor, a memory retrieval, or a simulated Phi into new permission. Proposed callback names/fields in §11.1 are design requirements, not registrations to implement blindly.

### 6.2 Revision 0.6.0 planning and qualification dispositions

| Concern | Paper disposition now | Remaining admission condition |
|---|---|---|
| Compiler handoffs and step/effect translation | Defined in blueprint §3, with immutable semantic identity and live-authority separation | Actual owner contracts/acceptance and source-qualified linking; compiler/settlement findings handled under owning programs |
| Expectation/concern/watch responsibility and lifecycle | Explicit allocation proposed; guarded pre/postconditions and correction/replay paths defined | Product-owner approval and exact supported persistence/calendar/trigger operations |
| Jev/local judgment | Provider-neutral async request/result validity, abstention, privacy and consumer rules defined | Binding-specific approved routes/limits/error costs and future matched evaluation; no new model installed |
| Human ownership/competing effects/resources | Accepted handoff, incumbent reuse, stable logical effect across retry/migration and no-self-renew rules defined | Real actor/provider/lease/conditional-write and budget policies |
| Correction/receiver proof/memory | Dependency-limited invalidation, independent acceptance and current eligibility boundaries defined | Transcript/retention/writer ownership and actual review/delivery/consumer proofs |
| Whole Workstreams and core primitives | #618 Full/Medium/Short, no-orphan coverage, existing progression loop and family guard matrix defined | Exact current semantic/work/verifier/operation support and representative whole-outcome/native consumer acceptance |
| Adversarial acceptance | Twenty-four base plus twelve modular predicates, worked cases and full-scope overlay; B01–B12 and module hook/version/state/upgrade profile | Owner review and future actual producer/consumer/interop/live execution; no pass from prose |
| Scientific/math scope | Version-pure research protocol and explicit complete four-unit next-state proposal; independent operational controls preserved | Actual IIT software/mathematical conformance before optional numerics; no consciousness or operational-dependency claim |
| Worked planning closure | Normal/absence/quiet, recovery races, shared capacity, calibrated cost and human/finite applicability decisions retained in 07 | Original 0.5.0 assignment complete; 0.6.0 explicitly adds the owner's growth requirement rather than claiming the earlier module ABI was final |
| Composable growth/evolution | 08 profiles/hooks/dependencies/lifecycle and thirteen upgrade dimensions, state/effect return/migration/rollback and maturity conditions specified | Exact owning descriptors/extensions/qualification; no new module service or plug-in runtime |
| Developing memory agreement | Required roles/guarantees and six-step two-sided reconciliation in 08 §7 | Current memory ABI is NOT complete; future blueprint can change affected sheets/bindings before dependent build |

The architecture now plans growth/interchangeability/adaptation explicitly. Fifty existing obligations and 36 planned base/modular predicates have owned homes; approval, source support, private parameters and empirical results remain separate. Memory's unfinished interface is an expected targeted reconciliation dependency, not a final invented API or a reason to restart a blanket ecosystem audit.

## 7. Finished planning versus admission to later work

A single unchecked checklist previously mixed design, approval, commissioning and runtime proofs. Replace that ambiguity with this finite matrix. **Specified** means the candidate contains the semantics and proof obligation; it does not mean approved, installed or empirically passed. Decomposition still requires acceptance of the bounded design and required owning extensions.

| Planning coverage now specified | Authoritative design/proof home | Acceptance / later evidence boundary |
|---|---|---|
| Whole purpose, life/business/team scope and no model/IIT narrowing | 02 §§1–3; 05 §11; 07 §1 | Owner acceptance of this exact boundary/revision |
| Finite source denominator, lineage and all twelve conflicts | 04 §§1–5; 07 §6 | Accept crosswalks; current selected-source qualification, no exhaustive-corpus claim |
| Ownership, guarded states, source/watch/concern/attention | 05 §§2,4–5; 06 B01–B03; 07 §2 | Accept proposed persistence/conversation/capture/retention extensions |
| Compiler semantics, version/effect translation and current authority | 05 §3; 06 §4/B06; 03 T01–T03 | Owning versioned contract and compiler/settlement findings addressed before affected work |
| Whole Workstream coverage, core inputs/guards and verified-state advancement | 05 §11; 03 §§8.2,9.2 | Actual native relation/frontier/verifier/consumer support |
| Incumbent employees/routines, acknowledgement and competing resources | 05 §7; 06 B05/§9; 07 §4.1 | Actual source responsibility/capacity/leases and existing automations reconciled before activation |
| Optional judgment and mathematical results/composition | 02 §§6,8; 05 §6; 06 B04; 07 §§4.2–4.3 | Exact supported method/route/assumptions, policy values and held-out benefit |
| Effects, correction, pause/revoke, restart, partial recovery and disaster restore | 05 §§7–8; 06 B03/B06; 07 §3 | Actual conditional/fenced commit boundaries, generations, intent reconciliation and recovery proof |
| Receiver outcome, bounded momentum, useful capacity and human-facing meanings | 05 §§9–10; 06 B08; 07 §§2,5 | Independent predicates/source acceptance; matched total burden, not notification/task counts |
| Memory review/delivery/recall/retention/writer and V1 compatibility | 02 §11.1; 06 B09–B12; 03 §10.1; 07 §3 | Existing memory-owner acceptance/qualification; native disabled until separate cutover proof |
| Isolation, reserved powers, credential/body/channel/trusted surface control | 02 §§2,11–12; 05 §11.4; 06 B07/B12; 03 T12/T19/T23 | Exact current grants, permitted projections, safe takeover, cleanup and applicable consumer evidence |
| Three scenarios/quiet/adversity and 36 base/modular predicates | 03 §§8–11; 07 §§2–5,7.1; 08 §9 | Future isolated producer/consumer/interop/live execution, no invented pass results |
| Module/hook/assembly/lifecycle/multiple upgrade paths | 08 §§2–6,8–10; 05 compiler/control obligations | Exact accepted owner profile/extensions, provenance/guarded host and state/effect/consumer compatibility |
| Developing pluggable-memory agreement | 08 §7; 06 B09–B12 | Exact future memory blueprint/ports reconciled and affected bindings revised before dependent decomposition/build |
| Operational ablations and version-pure finite IIT research | 03 §§10–12; 07 §7 | Separate empirical protocol/math/software conformance and experiment grant; off operational critical path |
| Migration and final stopping/review conditions | 05 §§8,12; 06 §10; 07 §8 | Required owner/product acceptance, separately authorized decomposition/build and affected commissioning |

Full implementation scope is explicit in 07 §8; no built runtime is claimed. Future memory agreement and complete WRITE/MANAGE/READ/control are required dependencies, not omitted work. Verify relevant predicates as capabilities are implemented without erecting a prebuild test wall. Native scope/executor admission and actual effect/receiver permissions remain real requirements; no new ecosystem audit or public disclosure of private bindings is implied.

## 8. Preservation and verification record

This revision changes documentation only. It preserves the whole concept, adds detailed alarm/simulation behavior, enumerates existing seams and exposes missing evidence. It creates no task graph, model adapter, schema, timer, worker, provider account, service or demo change.

Earlier preservation checks covered changed-document relative links, draft status, fences and whitespace; specified-only attention/correlation/closure/credential families were corrected rather than misreported as materialized JSON Schemas. They were not whole-product or deployed-runtime proof.

Revision 0.2.0 changed-document validation covered four files and 88 relative links, explicit incubating/version markers, fence balance, bounded size and secret-like credential patterns; it found no issues. Readback reviewed the new memory contract, source/claim distinctions and mathematical version boundaries. The portable memory profile and concurrent Wirebot memory-delivery document were not modified by this revision.

Those 0.2.0 checks were NOT the full repository/contract suite: the execution-host route was reachable, but the governed dispatch failed and no matching job was found; the suite did not run. This was not a failed test or permission for ungoverned/local heavy fallback. Historical no-paid-CI rehearsal remains historical; billing-denied Actions were not failed tests.

Revision 0.3.0's change is paper-only: four revised companions/index plus one numbered integration blueprint, with proposed signatures, 50 stable requirement IDs and 16 design-level falsification predicates—not runtime schemas, Tasks or CallGraphs. Current pinned Focusa guide/issue/core source and preserved concurrent memory anchors inform it. Five-file static checks cover 106 relative links, version/status, fences, size, secret-like patterns and requirement-to-proof-family coverage. Each companion remains below 500 lines. These checks validate document consistency, not scenario execution or semantic correctness by themselves.

The 0.3.0 approved-host offline-suite launch was not accepted either; a successful diagnostic ledger read found no matching job. The suite was not run, not failed, and no local/raw heavy fallback was substituted. Validation/publication details belong in the delivery receipt. No runtime, simulator, model, memory cutover or cross-surface activation is claimed.

Revision 0.4.0 adds only the numbered contract-resolution annex and reconciles the four existing companions/index: 50 design obligations remain, now linked to twelve handoff sheets and 24 planned predicates. OpenClaw package code/docs, pinned Focusa temporal/conversation/role contracts and current local memory routes were reviewed; no customer data or runtime API effects were exercised. Static-check counts/publication identities belong in the delivery receipt. Full suites/model/simulation/consumer results were not run; unchanged unadmitted execution is not retried or replaced with raw/local heavy work.

Publication is documentation-only to the existing `Startempire-Wire/agent-driven-life-business-os` repository on `main`; branch/source presence is not installed runtime or proof that another agent loaded the revision. The publication commit and remote readback belong in the delivery receipt rather than a self-referential commit hash in these documents.

Revision 0.5.0 completes the bounded planning package with 07's worked normal/absence/recovery/contention/cost/human decisions, finite source and contradiction dispositions, operational protocol and hand-specified four-unit transition proposal. It adds no obligations, Tasks, schema or runtime. Static/document/transition checks and publication identities belong in the receipt; no full suite, model, simulator, native consumer or IIT calculation was run.

Revision 0.6.0 adds 08's first-class modularity/composition/hook/lifecycle/evolution design, provisional memory role/port agreement and later reconciliation, plus twelve planned conformance cases. All eight documents are reconciled to that scope; existing 50 obligations and current memory/V1/disabled-write ownership remain. No module schema/runtime/loader/registry, source data or product implementation changes.

Revision 0.7.0's interpretation of Leverage² as permission to defer features was rejected by the owner. Revision 0.8.0 removes those exclusions in place, preserves concrete first seams without making them final acceptance, and requires full specified implementation with focused verification rather than test machinery. Readback of Core main/tenant memory registrations confirms source routes, not deployed consumer support. SOVOS preview's preserved error is HTTP 403 `owner_runner_required`: ancestor uid 0 differs from daemon uid 549. Its missing project artifacts are not repaired by changing ownership/hardening. Eliminate unnecessary execution onboarding of the doctrine repo: Core's actual code owner is verified high-confidence, bootstrap/Genesis ready, but current-continuity Trajectory/Workpoint not found. Establish this request's matching Core work rather than borrow an unrelated packet.

Current owner steering requires the complete specified implementation, not unauthorized narrowing. Core Genesis start returned `coordination_conflict`; its existing coordination packet belongs to `focusa-cont-wirebot-app-user0`, not this request. The current request's own Core Trajectory/Workpoint still must be established without hijacking it. Preserve memory/sibling work and actual source/consumer limits. This correction changes documents only; no Tasks/code/runtime/schedule/native-memory result is claimed.

## 9. OpenClaw plugin integration closure — 2026-12-12 (proposed supplement to docs03 §12.6)

Owner requires actual Focusa and Wirebot OpenClaw plugins, not just conceptual faculties, to be mapped under the existing IIT-inspired doctrine. This is additive to B01–B12, all50/all36, V01–V06 and IR01–IR16. No new registry, scheduler, plugin, store, authority or mandatory external provider. See [Workspace component inventory](https://github.com/verioussmith/wirebot-workspace/blob/proposal/wirebot-master-task-list/docs/_sync/PROTOTYPE_COMPONENTS.md), [Core #144](https://github.com/Startempire-Wire/wirebot-core/pull/144), [Focusa #759](https://github.com/Startempire-Wire/focusa/pull/759), [Anothene #3](https://github.com/Startempire-Wire/anothene/pull/3).

| Existing boundary | Canonical responsibility and required feedback | Existing work owner |
|---|---|---|
| OpenClaw / Focusa Awareness (B01/B04; S02/J02/J03) | Scope-qualified context and actual permitted capability invocation; active inquiry, temporal/prediction, metacognition, evidence, contradiction and next-choice use; ordinary conversation need not bootstrap Pi/project | [Focusa #709](https://github.com/Startempire-Wire/focusa/issues/709), [#122](https://github.com/Startempire-Wire/focusa/issues/122), [Core #79](https://github.com/Startempire-Wire/wirebot-core/issues/79) |
| Sensors / Context Core / Radar / alarms (B01–B03; S01–S08) | Existing sensor condition and coverage → uncertainty → bounded qualified observation → independent outcome → correction and changed attention; no false calm, no new polling daemon | [Core #136](https://github.com/Startempire-Wire/wirebot-core/issues/136), [#128](https://github.com/Startempire-Wire/wirebot-core/issues/128), Focusa Radar |
| Work queue / Flow Mesh / native continuation (B05–B08; W/E/L/C families) | Forecast and verified priorities → eligible native operation → independent receiver proof → settlement or exact durable successor; no duplicate effect, no report-as-completion | [Core #130](https://github.com/Startempire-Wire/wirebot-core/pull/130), [#129](https://github.com/Startempire-Wire/wirebot-core/pull/129), [Workspace #31](https://github.com/verioussmith/wirebot-workspace/pull/31) |
| Memory bridge / Portable Memory / Observer / Perpetua (B09–B12; M/L/V families) | Current authorized recall and correction → attention/decision → independently qualified outcome → existing candidate review and consumer readback → actual later choice; no new promotion writer | Core #79/#136 and existing memory owner |
| Discord history and voice / runtime sync / Guard / source-only and legacy plugins (B01/B07/B12; U/C/P families) | One scoped reply path; capture and correction; truthful capability health; verified revision, privacy, restart and failure isolation. Source-only is not enabled; optional Guard cannot gate native progress. | Core #79/#77/#99/#22, [platform-state #3](https://github.com/Startempire-Wire/wirebot-platform-state/pull/3), incumbent channel/host owners |

Apply Core docs24 differential acceptance and SOVOS docs03 §12.6 / IR13 to each mapped interface and end-to-end causal cycle. For every plugin and applicable operation preserve manifest/source/build/installed/load/eligibility/actual invocation/receiver evidence as distinct facts, exact native host/SDK generation, declared hook and tool policy, source revision, source independence, identity, scope, authority, error and freshness, independent output, downstream consumer and durable successor. Map all applicable tool families, routines and surfaces; record a reason for non-applicability. Matched directional-cut, copy-equivalent/common-input, delayed/duplicate, correction, provider loss, wrong-scope, compromised source and overconnection controls must test meaningful changes in actual decisions/outcomes, not mere context concatenation. Never cut live safety guards or identify operational lift as formal Phi. A missing optional edge is an explicit degraded state; independently authorized work proceeds. No new runtime or numerical IIT result claimed.

Current evidence is a synchronized component baseline and inspected repository source, not a live exhaustive fleet or operation inventory. Core docs08 and Focusa Spec93 carry detailed shortfalls. The baseline reports OpenClaw 2026.12.4, 51 loaded and 45 disabled, and an enabled but failed voice relay; it is not proof of 51 functional services. Preserve existing release and entitlement profiles. Design completion is distinct from implementation and installed qualification; no blanket cross-product approval or runtime activation is implied.
