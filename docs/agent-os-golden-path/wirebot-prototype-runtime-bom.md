# Wirebot prototype runtime bill of materials

**Version: 0.3.1. First inventory pass and latest reconciliation: November 28, 2026. Status: iterative until complete.** This is the public, expression-ordered crosswalk from prototype capabilities to installer and onboarding requirements. It is not an install manifest or a live configuration export. The [expression package BOM](16-wirebot-five-expression-package-bill-of-materials.md) owns package inclusion and entitlement; use the [installer gap register](15-wirebot-five-model-greenfield-brownfield-installer-gap-register.md) for remediation. This document is the single canonical public software BOM: it includes every identified public and private software repository reference. The [restricted evidence companion](https://github.com/Startempire-Wire/wirebot-installer/blob/main/docs/PROTOTYPE-RUNTIME-EVIDENCE.md) (private repository) retains deployment-specific versions, operational receipts and evidence, not a separate product BOM.

> **Inventory and Setup Agent:** Keep this matrix iterative until complete. Reconcile it after installer, onboarding or runtime changes and when new live evidence arrives. Add or retire a stable row before changing what is inherited. Record owner, package disposition, exact version or contract, discovery path, authority, test and receiver/effect evidence (or a reasoned exclusion) in the owning record. Never use discovery as authorization to install, enable or copy a live job. Maintain one complete public software BOM; use the restricted evidence companion only for deployment-specific evidence and provenance. A private source reference belongs on the public software row and must be labelled Private.

## How to read the levels

**Level 1 is model-free.** Fixed rules, scheduling, health checks, alarm decisions, receipts and their configured delivery must not require a model. This is an execution property, not an expression. Proto can use one-shot safety checks and the host can have its own maintenance, but **no Wirebot-owned recurrence or recurring alarm ships in Proto**. From least to greatest: **Proto → Tempo → Crew → Chief → Sovereign**. A higher expression inherits compatible, authorized capability contracts; it does not inherit enabled jobs, accounts, access, credentials, state, topology or provider defaults.

For inventory evidence, distinguish **documented → present → loaded/registered → exercised → outcome verified**. Registered or enabled does not prove execution; successful execution does not prove delivery or an authorized business effect. Track disabled, held, historical and out-of-scope objects separately, never as install defaults. Keep these evidence states separate from package disposition (required, selectable, conditional or excluded). Examples below are capability families to reconcile, not a claim every component is in active use or every check has passed.

## Commercial crosswalk — 2026-11-28

Prices are USD per month, observed on [wirebot.chat](https://wirebot.chat/) on 2026-11-28 for the five Expressions. A displayed price is not an independently verified paid SKU, active lease, bundled inference, production fulfillment or release qualification. The merchant remains the price/offer authority; record the observation date and source on every revision. One is separately identified and is **a proposal, not an available paid offer**.

| Offer ID (BOM reference, not a merchant SKU) | Offer | USD/month | Commercial state | Capability boundary | Original installer graph |
| --- | --- | ---: | --- | --- | --- |
| WB-O01 | Wirebot One | 59 (proposed) | Proposed bounded entry subscription; not approved for charge or activation | One predefined Follow-Through job and one scoped Workstream | Conditional applicability overlay; no new graph node or Expression chain |
| WB-E01 | Proto — Maker | 299 | Publicly displayed | Bounded interactive useful work; no packaged recurrence or workforce | 23 common gates + 19 Proto = 42 |
| WB-E02 | Tempo — Steward | 449 | Publicly displayed | Proto + approved routines, schedules and alarms | 42 + 16 = 58 |
| WB-E03 | Crew — Foreman | 799 | Publicly displayed | Tempo + bounded workforce, Foreman and specialists | 58 + 16 = 74 |
| WB-E04 | Chief — Chief of Staff | 1,599 | Publicly displayed | Crew + persistent owner-wide Life and Business coordination | 74 + 16 = 90 |
| WB-E05 | Sovereign — Operating Partner | 2,999 | Publicly displayed | Chief + contracted owner-controlled estate, custody and recovery | 90 + 21 = 111 |

**Wirebot One** is a distinct proposed offer/package discriminant, **not a sixth Expression, a discounted Proto, or Tempo rights**. Recovered proposal (Nov 22, reconciled Nov 27): one predefined Follow-Through job, one Focusa Workstream, one weekly scheduled run, up to eight manual runs/month, one integration, owner-provided inference and Go/qualified-channel delivery. Scope counters belong at the issuer and admitted runtime, not the UI; retries, billing reset, template change, exact product identity, release manifest, hosting and economics remain unqualified. The restricted companion references the owning offer/installer/Go proposals. No distinct Wirebot Two contract has been recovered; do not invent one. Other candidate configurations and unapproved add-on prices remain in the restricted commercial source, not the public retail catalogue.

Care+ is separate optional coverage, not a sixth Expression, a mandatory step, or a substitute for native Guardian installation or independent licenses. Operator Deployment, third-party inference, hosting and separately owned product rights are distinct commercial dimensions. Do not infer customer costs or recurring entitlements from these display prices. No public purchase CTA, SKU assignment, billing change, or launch authorization is implied by this inventory.

## Granular software register — v0.3.1 (2026-11-28)

**This is the primary software BOM: 188 individually identified line items.** CI-01–32 below are navigation/capability rollups, **not** substitutes for these SW rows. The five Expression prices and the separate proposed One price remain in the commercial crosswalk above. Each independently versioned application, daemon, executable, plugin, SDK, library, external provider or explicitly identified source-only component has its own ID. A logical architecture contract is marked as such, not counted as a proven executable. Separate interfaces can share a deployable artifact; record that relationship rather than install twice. A repository can own many rows.

Columns One/P/T/C/H/S = Wirebot One (proposal), Proto, Tempo, Crew, Chief, Sovereign. **F** = foundation or required logical component under existing contract; **B** = bounded logical use only; **C** = conditional/selected (not default); **H** = commercial/host/setup/delivery surface, not licensed runtime entitlement; **D** = contracted estate profile; **L** = later voluntary client; **X** = not packaged/default (independent rights preserved); **U** = unresolved, no install decision. One's scheduled template is the only proposed One recurrence; no Proto recurrence. External provider costs, separately licensed components and hosting are not inferred to be included in subscription price. No individual unit price is asserted without the source commercial authority.

The gate column references the immutable 111-step graph; the operation column names entries in the separate 110-operation setup catalogue. These are **crosswalk joins, not new operations**, and a join does not mean a native apply adapter exists. For no install association use —. Older catalogue entries that mark OpenClaw or other components for all offers conflict with the current package contract; preserve both source records and resolve applicability before dispatch. The source-only lower-level crates and app dependencies listed here are candidates, not separate installer operations by inference.

### Source ownership and visibility

Wirebot is a composed operating stack, not simply a rebranded OpenClaw installation. Pi and OpenClaw provide upstream runtime capabilities; Wirebot's first-party software supplies the surrounding product, cognition/work governance, browser execution, licensing, setup, coordination, continuity, routing, safeguards and client experience. The per-artifact rows distinguish in-house software from upstream dependencies, external providers, source-only candidates and excluded adjacent products.

This inventory references **22 identified first-party repositories: 15 private and 7 public** (repository visibility checked on November 28, 2026). Across the 188 software/related-artifact rows, 39 reference private first-party repositories, 40 reference public first-party repositories, 96 identify upstream or external provider relationships, and 13 have unresolved source ownership or repository access. These are inventory counts, not active installs, license grants, unique deployable binaries or a measure of code ownership by volume. Excluded or optional adjacent products are explicitly marked; do not count them as required runtime dependencies.

**First-party / Private** links disclose the repository identity only; opening them requires authorized GitHub access. **First-party / Public** links identify publicly accessible source repositories; visibility alone does not establish license terms. **Third-party** identifies independently owned runtime, tool or provider dependencies. Unresolved sources are explicitly marked rather than guessed. Exact private implementation paths, deployed versions, raw receipts, tenant-specific settings, secrets and operational evidence remain in the restricted evidence companion under the same SW IDs. No separate private software list is needed to understand which repositories own the artifacts.

This register is an iterative **product-level software inventory**, not a generated lockfile/transitive dependency SBOM or live fleet attestation.

### A. Purchase, licensing, installation and customer applications (19 rows)

| ID | Software / artifact | Type | CI | One | P | T | C | H | S | Original step(s) | Setup operation ID(s) | Source repository / ownership / visibility |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-001 | Wirebot website | Web app | CI-01 | H | H | H | H | H | H | P00–P02 | `prereq` | [Startempire-Wire/wirebot-website](https://github.com/Startempire-Wire/wirebot-website) — **First-party / Private** (restricted access) |
| SW-002 | WordPress | CMS | CI-02 | H | H | H | H | H | H | P00–P08 | `receipt` | Third-party upstream / provider — exact source or version unpinned |
| SW-003 | Wirebot WordPress theme | Theme | CI-01 | H | H | H | H | H | H | P00–P02 | `prereq` | [Startempire-Wire/wirebot-website](https://github.com/Startempire-Wire/wirebot-website) — **First-party / Private** (restricted access) |
| SW-004 | WPUIAI AI Cloud Admin | WordPress plugin | CI-02 | H | H | H | H | H | H | P06–P12 | `receipt`, `entitlement` | [WPUIAI/wpuiai-ai-cloud-admin](https://github.com/WPUIAI/wpuiai-ai-cloud-admin) — **First-party / Private** (restricted access) |
| SW-005 | Easy Digital Downloads | Commerce plugin | CI-02 | H | H | H | H | H | H | P08–P10 | `receipt` | Third-party upstream / provider — exact source or version unpinned |
| SW-006 | EDD Software Licensing | License plugin | CI-02 | H | H | H | H | H | H | P09–P11 | `entitlement` | Third-party upstream / provider — exact source or version unpinned |
| SW-007 | Stripe Checkout | External payment API | CI-02 | H | H | H | H | H | H | P01–P05 | `receipt` | Third-party upstream / provider — exact source or version unpinned |
| SW-008 | Wirebot signed lease issuer | Issuer module | CI-02 | H | H | H | H | H | H | P10–P12 | `license_handoff`, `license_device_bind` | [WPUIAI/wpuiai-ai-cloud-admin](https://github.com/WPUIAI/wpuiai-ai-cloud-admin) — **First-party / Private** (restricted access) |
| SW-009 | Wirebot Installer | Application | CI-03 | H | H | H | H | H | H | P13–P17 | `release`, `desktop_plan` | [Startempire-Wire/wirebot-installer](https://github.com/Startempire-Wire/wirebot-installer) — **First-party / Private** (restricted access) |
| SW-010 | Wirebot Installer CLI | Executable | CI-03 | H | H | H | H | H | H | P14–P17 | `inventory`, `release` | [Startempire-Wire/wirebot-installer](https://github.com/Startempire-Wire/wirebot-installer) — **First-party / Private** (restricted access) |
| SW-011 | Wirebot first-host adapter | Installer module | CI-03 | H | H | H | H | H | H | P17 / PRO-07–12 | `base_local`, `server_base` | [Startempire-Wire/wirebot-installer](https://github.com/Startempire-Wire/wirebot-installer) — **First-party / Private** (restricted access) |
| SW-012 | SOVOS substrate bootstrap | Shell executable | CI-03 | H | H | H | H | H | H | P14–P17 | `base_local`, `server_base` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-013 | SOVOS brownfield audit | Shell executable | CI-03 | H | H | H | H | H | H | P14 / PRO-05 | `inventory`, `server_inventory` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-014 | Tauri v2 | Desktop framework | CI-03 | C | C | C | C | C | C | P13–P17 | `desktop_agent_path` | Third-party upstream / provider — exact source or version unpinned |
| SW-015 | Wirebot Go | PWA/web app | CI-04 | H | H | H | H | H | H | P18–P22 | `handoff` | [Startempire-Wire/wirebot-go](https://github.com/Startempire-Wire/wirebot-go) — **First-party / Private** (restricted access) |
| SW-016 | Wirebot App | Full graphical app | CI-05 | L | L | L | L | L | L | P22 | `handoff` | [Startempire-Wire/Wirebot-App](https://github.com/Startempire-Wire/Wirebot-App) — **First-party / Private** (restricted access) |
| SW-017 | Wirebot Provisioning | WordPress plugin | CI-06 | C | C | C | C | C | C | P12–P18 | `partner_identity` | [Startempire-Wire/wirebot-provisioning](https://github.com/Startempire-Wire/wirebot-provisioning) — **First-party / Private** (restricted access) |
| SW-018 | MemberPress | Membership plugin | CI-06 | C | C | C | C | C | C | P12–P18 | `partner_identity` | Third-party upstream / provider — exact source or version unpinned |
| SW-019 | Wirebot private gateway | Gateway boundary | CI-06 | B | F | F | F | F | F | P18–P22 / CHF-03 | `runtime_ready`, `handoff` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |

### B. Host tools, private connectivity and credential custody (22 rows)

| ID | Software / artifact | Type | CI | One | P | T | C | H | S | Original step(s) | Setup operation ID(s) | Source repository / ownership / visibility |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-030 | Git | CLI | CI-07 | C | C | C | C | C | C | P14–P17 / PRO-07 | `git_tools` | Third-party upstream / provider — exact source or version unpinned |
| SW-031 | GitHub CLI (gh) | CLI | CI-07 | C | C | C | C | C | C | P14–P17 / PRO-07 | `git_tools`, `github_owner` | Third-party upstream / provider — exact source or version unpinned |
| SW-032 | curl | CLI | CI-07 | C | C | C | C | C | C | P14–P17 / PRO-07 | `base_local`, `server_base` | Third-party upstream / provider — exact source or version unpinned |
| SW-033 | Python 3 | Runtime | CI-07 | C | C | C | C | C | C | P14–P17 | `base_local`, `server_base` | Third-party upstream / provider — exact source or version unpinned |
| SW-034 | Node.js | Runtime | CI-07 | C | C | C | C | C | C | P14–P17 / PRO-08 | `base_local`, `pi`, `server_toolchains` | Third-party upstream / provider — exact source or version unpinned |
| SW-035 | npm | Package manager | CI-07 | C | C | C | C | C | C | P14–P17 | `base_local`, `server_toolchains` | Third-party upstream / provider — exact source or version unpinned |
| SW-036 | Go toolchain | Compiler | CI-07 | C | C | C | C | C | C | P14–P17 / SOV-06 | `server_toolchains` | Third-party upstream / provider — exact source or version unpinned |
| SW-037 | Rust compiler | Compiler | CI-07 | C | C | C | C | C | C | P14–P17 / PRO-09 | `server_toolchains` | Third-party upstream / provider — exact source or version unpinned |
| SW-038 | Cargo | Package manager | CI-07 | C | C | C | C | C | C | P14–P17 / PRO-09 | `server_toolchains` | Third-party upstream / provider — exact source or version unpinned |
| SW-039 | jq | CLI | CI-07 | C | C | C | C | C | C | P14–P17 | `inventory` | Third-party upstream / provider — exact source or version unpinned |
| SW-040 | OpenSSH | CLI/service | CI-07 | C | C | C | C | C | D | P13–P17 / SOV-04 | `host_key`, `mesh_ssh` | Third-party upstream / provider — exact source or version unpinned |
| SW-041 | Tailscale | Mesh client | CI-07 | C | C | C | C | C | D | P13–P18 / SOV-04 | `mesh_enrollment`, `mesh_desktop`, `mesh_node_admission`, `mesh_ssh` | Third-party upstream / provider — exact source or version unpinned |
| SW-042 | Bitwarden | Vault service/client | CI-07 | C | C | C | C | C | C | P13–P17 | `vault_account`, `vault` | Third-party upstream / provider — exact source or version unpinned |
| SW-043 | rbw | Vault CLI | CI-07 | C | C | C | C | C | C | P13–P17 | `rbw_client`, `vault` | [doy/rbw](https://github.com/doy/rbw) — Third-party upstream |
| SW-044 | pinentry | Credential UI | CI-07 | C | C | C | C | C | C | P13–P17 | `rbw_client` | Third-party upstream / provider — exact source or version unpinned |
| SW-045 | systemd | Service manager | CI-07 | C | C | C | C | C | C | P14–P17 / SOV-05 | `server_base` | Third-party upstream / provider — exact source or version unpinned |
| SW-046 | launchd | Service manager | CI-07 | C | C | C | C | C | C | P14–P17 | `base_local` | Third-party upstream / provider — exact source or version unpinned |
| SW-047 | Docker | Container runtime | CI-07 | C | C | C | C | C | C | P14–P17 / SOV-05 | `server_base` | Third-party upstream / provider — exact source or version unpinned |
| SW-048 | Podman | Container runtime | CI-07 | C | C | C | C | C | C | P14–P17 / SOV-05 | `server_base` | Third-party upstream / provider — exact source or version unpinned |
| SW-049 | cloudflared | Tunnel CLI/service | CI-07 | C | C | C | C | C | C | P13–P18 / SOV-04 | `cloudflare_tools`, `cloudflare_verify` | Third-party upstream / provider — exact source or version unpinned |
| SW-050 | Cloudflare Wrangler | CLI candidate | CI-07 | U | U | U | U | U | U | P13–P18 | `cloudflare_tools` | Third-party upstream / provider — exact source or version unpinned |
| SW-051 | OVHcloud | External provider | CI-07 | C | C | C | C | C | D | P13–P14 / SOV-02–04 | `cloud_account`, `server_select` | Third-party upstream / provider — exact source or version unpinned |

### C. Pi, Focusa and UIAI Engine (28 rows)

| ID | Software / artifact | Type | CI | One | P | T | C | H | S | Original step(s) | Setup operation ID(s) | Source repository / ownership / visibility |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-060 | Pi coding agent | Agent runtime | CI-08 | B | F | F | F | F | F | PRO-08 | `pi`, `pi_model` | [earendil-works/pi](https://github.com/earendil-works/pi) — Third-party upstream |
| SW-061 | Focusa Pi bridge | Pi extension | CI-11 | B | F | F | F | F | F | PRO-09–10 | `focusa`, `pi_rpc_attach`, `focusa_setup_bind` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-062 | Focusa daemon | Rust service | CI-11 | B | F | F | F | F | F | PRO-09 | `focusa`, `focusa_license_verify` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-063 | Focusa CLI | CLI | CI-11 | B | F | F | F | F | F | PRO-09 | `focusa` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-064 | Focusa Core | Rust library | CI-11 | B | F | F | F | F | F | PRO-09–12 | `focusa`, `focusa_project_bind` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-065 | Focusa licensing | Rust library | CI-11 | B | F | F | F | F | F | P11 / PRO-09 | `focusa_license_verify` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-066 | Focusa harness adapters | Rust library | CI-11 | B | F | F | F | F | F | PRO-08–10 | `pi_rpc_attach` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-067 | Focusa session runner | Rust component | CI-11 | C | C | C | C | C | C | PRO-16 / CRW-09–12 | `pi_resume_verify` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-068 | Focusa Terminal UI | Rust client component | CI-11 | C | C | C | C | C | C | PRO-09–10 | `focusa` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-069 | Focusa TUI | Rust client component | CI-11 | C | C | C | C | C | C | PRO-09–10 | `focusa` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-070 | Focusa menubar | Desktop app | CI-11 | C | C | C | C | C | C | PRO-09–10 | `focusa` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-071 | Focusa Awareness | OpenClaw plugin | CI-11 | C | C | C | C | C | C | PRO-10 / CHF-06 | `product_layers` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-072 | Agent Stateful Cognitive Runtime | Rust component | CI-11 | U | U | U | U | U | U | PRO-12 / CHF-08 | `product_layers` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-073 | Cognitive State Projection | Rust component | CI-11 | U | U | U | U | U | U | PRO-12 / CHF-08 | `product_layers` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-074 | Focusa Pi client tool gateway | Rust component | CI-11 | U | U | U | U | U | U | PRO-10–12 | `pi_rpc_attach` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-075 | Focusa Letta adapter | Rust component | CI-15 | C | C | C | C | C | C | CHF-08 / SOV-11 | `product_layers` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-076 | Focusa A2UI renderer | UI package | CI-11 | U | U | U | U | U | U | P22 | `handoff` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-077 | Focusa Elements | UI package | CI-11 | U | U | U | U | U | U | P22 | `handoff` | [Startempire-Wire/focusa](https://github.com/Startempire-Wire/focusa) — **First-party / Public** |
| SW-078 | UIAI Engine | Go browser service | CI-12 | B | F | F | F | F | F | PRO-11–15 | `uiai` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-079 | UIAI CLI (uiai) | CLI | CI-12 | B | F | F | F | F | F | PRO-11 | `uiai` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-080 | UIAI Pi integration | Agent extension | CI-12 | B | F | F | F | F | F | PRO-11–12 | `uiai`, `pi_rpc_attach` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-081 | UIAI OpenClaw adapter | Plugin | CI-12 | C | C | C | C | C | C | PRO-11 / CHF-06 | `uiai`, `product_layers` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-082 | UIAI Cockpit | Desktop app | CI-12 | C | C | C | C | C | C | PRO-11 / P22 | `uiai`, `handoff` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-083 | UIAI browser profile tool | Go CLI | CI-12 | C | C | C | C | C | C | PRO-11 | `uiai` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-084 | UIAI EPWA capture digest | Go CLI | CI-12 | C | C | C | C | C | C | PRO-14–15 | `uiai`, `first_result` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-085 | UIAI EPWA authenticity digest | Go CLI | CI-12 | C | C | C | C | C | C | PRO-14–15 | `uiai`, `first_result` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-086 | UIAI EPWA threat scan | Go CLI | CI-12 | C | C | C | C | C | C | PRO-14–15 | `uiai`, `first_result` | [WPUIAI/uiai-engine](https://github.com/WPUIAI/uiai-engine) — **First-party / Public** |
| SW-087 | Chromium | Browser executable | CI-12 | C | C | C | C | C | C | PRO-11–15 | `uiai` | Third-party upstream / provider — exact source or version unpinned |

### D. Core, runtime and knowledge/memory APIs (26 rows)

| ID | Software / artifact | Type | CI | One | P | T | C | H | S | Original step(s) | Setup operation ID(s) | Source repository / ownership / visibility |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-100 | Wirebot Core API | Go service | CI-09 | B | F | F | F | F | F | P18 / CHF-06 | `runtime_ready`, `api_proof` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-101 | Context Core | Go service | CI-10 | B | B | B | B | F | F | PRO-12 / CHF-08 / SOV-08 | `product_layers`, `api_proof` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-102 | Wirebot Memory Sync | Go service | CI-14 | C | C | C | C | C | C | PRO-16 / CHF-08 / SOV-11 | `product_layers` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-103 | Wirebot CLI (wb) | Go CLI | CI-09 | C | C | C | C | C | C | P14–P18 | `customer_tools_path` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-104 | Wirebot CLI (wbt) | Go CLI | CI-09 | C | C | C | C | C | C | P14–P18 | `customer_tools_path` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-105 | Wirebot authority CLI | CLI | CI-09 | C | C | C | C | C | C | P11 / P18 | `api_policy`, `api_proof` | Source owner / repository unresolved — no verified source link |
| SW-106 | Wirebot Core expression bundle | Release package | CI-09 | B | F | F | F | F | F | P15–P17 | `release`, `entitlement` | [verioussmith/wirebot-workspace](https://github.com/verioussmith/wirebot-workspace) — **First-party / Private** (restricted access) |
| SW-107 | OpenClaw Gateway | Agent service | CI-13 | C | X | C | C | F | F | CHF-03–07 | `openclaw_install`, `openclaw_ready` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-108 | OpenClaw CLI | CLI | CI-13 | C | X | C | C | F | F | CHF-03–07 | `openclaw_install` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-109 | OpenClaw native scheduler | Runtime module | CI-17 | C | X | C | C | F | F | TMP-08–15 / CHF-09 | `expression_proof` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-110 | Wirebot Memory Bridge | Plugin | CI-14 | X | X | X | X | C | C | CHF-08 | `product_layers` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-111 | Mem0 API | Python service | CI-15 | C | C | C | C | C | C | CHF-08 / SOV-11 | `product_layers` | Third-party upstream / provider — exact source or version unpinned |
| SW-112 | Wirebot Mem0 plugin | Plugin | CI-15 | C | C | C | C | C | C | CHF-08 / SOV-11 | `product_layers` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-113 | Letta API | Python service | CI-15 | C | C | C | C | C | C | CHF-08 / SOV-11 | `product_layers` | Third-party upstream / provider — exact source or version unpinned |
| SW-114 | Letta relay | Relay service | CI-15 | U | U | U | U | U | U | CHF-08 / SOV-11 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-115 | Local embedding adapter | Python API | CI-15 | C | C | C | C | C | C | CHF-08 / SOV-11 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-116 | Embedding compatibility proxy | Python API | CI-15 | C | C | C | C | C | C | CHF-08 / SOV-11 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-117 | Decision advisory API | Python API | CI-28 | C | C | C | C | C | C | CHF-06–10 / SOV-08 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-118 | Agent KB API | Go service | CI-24 | C | C | C | C | C | D | SOV-09 | `product_layers`, `api_proof` | [Startempire-Wire/agent-kb](https://github.com/Startempire-Wire/agent-kb) — reported module source; repository inaccessible, ownership/visibility unverified |
| SW-119 | Agent Wiki / Wiki.js | Knowledge app | CI-24 | C | C | C | C | C | C | SOV-09 | `product_layers` | Third-party upstream / provider — exact source or version unpinned |
| SW-120 | Agent Wiki GraphQL API | API surface | CI-24 | C | C | C | C | C | C | SOV-09 | `api_proof` | Source owner / repository unresolved — no verified source link |
| SW-121 | Wirebot Wiki CLI (wbwiki) | CLI | CI-24 | C | C | C | C | C | C | SOV-09 | `customer_tools_path` | [verioussmith/wirebot-wiki-cli](https://github.com/verioussmith/wirebot-wiki-cli) — **First-party / Private** (restricted access) |
| SW-122 | Wirebot Platform State | Source/data repository | CI-16 | C | C | C | C | C | C | PRO-12 / CHF-08 | `workspace_inventory` | [Startempire-Wire/wirebot-platform-state](https://github.com/Startempire-Wire/wirebot-platform-state) — **First-party / Private** (restricted access) |
| SW-123 | Wirebot Workspace Sync | Plugin | CI-14 | X | X | X | X | C | C | CHF-08 / SOV-11 | `product_layers` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-124 | Kuzu | Legacy database | CI-15 | X | X | X | X | X | X | SOV-11 | `migration` | Third-party upstream / provider — exact source or version unpinned |
| SW-125 | LanceDB | Legacy database | CI-15 | X | X | X | X | X | X | SOV-11 | `migration` | Third-party upstream / provider — exact source or version unpinned |

### E. Workflows, workforce, routing and host safeguards (26 rows)

| ID | Software / artifact | Type | CI | One | P | T | C | H | S | Original step(s) | Setup operation ID(s) | Source repository / ownership / visibility |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-140 | SOVOS Routine Compiler | Contract/component | CI-17 | B | X | F | F | F | F | TMP-02–07 | `expression_proof` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-141 | SOVOS Routine Template Library | Data pack | CI-17 | B | X | F | F | F | F | TMP-02–04 | `expression_proof` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-142 | SOVOS Routine Packs | Data pack | CI-17 | B | X | F | F | F | F | TMP-02–04 | `expression_proof` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-143 | Wirebot Workforce Composer | Contract/component | CI-19 | X | X | X | F | F | F | CRW-02–08 | `expression_proof` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-144 | Focusa Workforce Extension | Extension | CI-20 | X | X | X | C | C | C | CRW-05–13 | `expression_proof` | [Startempire-Wire/Focusa-Workforce-Extension](https://github.com/Startempire-Wire/Focusa-Workforce-Extension) — **First-party / Public** |
| SW-145 | Wirebot Work Queue | Plugin | CI-19 | X | X | X | F | F | F | CRW-07–12 | `expression_proof` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-146 | Flow Mesh API | Go service | CI-21 | X | X | C | B | B | D | CRW-09–15 / SOV-10 | `product_layers`, `api_proof` | [Startempire-Wire/flow-mesh](https://github.com/Startempire-Wire/flow-mesh) — **First-party / Private** (restricted access) |
| SW-147 | Flow Mesh CLI (mesh) | Go CLI | CI-21 | X | X | C | B | B | D | CRW-09–15 / SOV-10 | `customer_tools_path` | [Startempire-Wire/flow-mesh](https://github.com/Startempire-Wire/flow-mesh) — **First-party / Private** (restricted access) |
| SW-148 | Flow Mesh Identity API | Node API | CI-21 | X | X | C | C | C | C | CRW-09–15 / SOV-10 | `product_layers` | [Startempire-Wire/flow-mesh](https://github.com/Startempire-Wire/flow-mesh) — **First-party / Private** (restricted access) |
| SW-149 | Better Auth | Identity library | CI-21 | X | X | C | C | C | C | CRW-09–15 / SOV-10 | `product_layers` | Third-party upstream / provider — exact source or version unpinned |
| SW-150 | Beads | Task CLI/store | CI-21 | C | C | C | C | C | C | CRW-09–15 / SOV-10 | `workspace_inventory` | Third-party upstream / provider — exact source or version unpinned |
| SW-151 | WorkRouter | Routing API | CI-22 | X | X | X | C | C | C | CRW-07–13 / SOV-10 | `product_layers`, `api_proof` | [Startempire-Wire/workrouter.live](https://github.com/Startempire-Wire/workrouter.live) — **First-party / Private** (restricted access) |
| SW-152 | PostgreSQL | Database service | CI-22 | X | X | X | C | C | C | CRW-07–13 / SOV-05 | `server_backup` | Third-party upstream / provider — exact source or version unpinned |
| SW-153 | Crabbox | Compute adapter | CI-22 | X | X | X | C | C | C | CRW-07–13 | `expression_proof` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-154 | Wirebot Sensors | Plugin | CI-18 | C | X | F | F | F | F | TMP-08–15 / SOV-12 | `expression_proof` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-155 | Guard host-control | Plugin | CI-25 | C | C | C | C | C | C | TMP-10 / SOV-12 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-156 | Autonomy Guard Python SDK | SDK | CI-25 | C | C | C | C | C | D | TMP-10 / SOV-12 | `product_layers` | [Startempire-Wire/autonomy-guard](https://github.com/Startempire-Wire/autonomy-guard) — **First-party / Private** (restricted access) |
| SW-157 | Autonomy Guard JavaScript client | SDK | CI-25 | C | C | C | C | C | D | TMP-10 / SOV-12 | `product_layers` | [Startempire-Wire/autonomy-guard](https://github.com/Startempire-Wire/autonomy-guard) — **First-party / Private** (restricted access) |
| SW-158 | Autonomy Guard collector | API candidate | CI-25 | C | C | C | C | C | U | TMP-10 / SOV-12 | `product_layers` | [Startempire-Wire/autonomy-guard](https://github.com/Startempire-Wire/autonomy-guard) — **First-party / Private** (restricted access) |
| SW-159 | Server Guardian | Go daemon/CLI | CI-25 | C | C | C | C | C | D | SOV-12 | `product_layers` | [Startempire-Wire/server-guardian](https://github.com/Startempire-Wire/server-guardian) — **First-party / Private** (restricted access) |
| SW-160 | Master Loop | Architecture contract | CI-16 | X | B | B | B | F | D | TMP-10–15 / CHF-09 / SOV-11 | `expression_proof` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-161 | Portable Memory | Architecture contract | CI-16 | B | B | B | B | F | D | PRO-16 / CHF-08 / SOV-11 | `product_layers` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-162 | Master Observer | Architecture contract | CI-16 | X | X | C | C | F | D | TMP-10 / CHF-09 / SOV-11 | `expression_proof` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-163 | Perpetua | Architecture contract | CI-16 | X | X | C | C | F | D | TMP-10–15 / CHF-09 | `expression_proof` | [Startempire-Wire/agent-driven-life-business-os](https://github.com/Startempire-Wire/agent-driven-life-business-os) — **First-party / Public** |
| SW-164 | Wirebot Fusion Engine (WFE) | Architecture contract | CI-16 | U | U | U | U | U | U | P18 / CHF-06 | `product_layers` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-165 | Wirebot expression skill pack | Versioned data pack | CI-09 | B | F | F | F | F | F | PRO-06 / PRO-13 | `product_layers` | [verioussmith/wirebot-workspace](https://github.com/verioussmith/wirebot-workspace) — **First-party / Private** (restricted access) |

### F. Channel, media, external providers and excluded adjacent products (32 rows)

| ID | Software / artifact | Type | CI | One | P | T | C | H | S | Original step(s) | Setup operation ID(s) | Source repository / ownership / visibility |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-180 | Discord | External channel | CI-26 | C | C | C | C | C | C | P18 / CHF-05 | `discord_enrollment`, `discord_verify` | Third-party upstream / provider — exact source or version unpinned |
| SW-181 | OpenClaw Discord adapter | Plugin | CI-26 | C | C | C | C | C | C | P18 / CHF-05 | `discord_bind`, `discord_verify` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-182 | Wirebot Discord Context | Plugin | CI-26 | X | X | X | X | C | C | CHF-05–08 | `product_layers` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-183 | Wirebot Voice Relay | Transport plugin | CI-27 | X | X | X | X | C | C | SOV-13 / CHF-05 | `product_layers` | [Startempire-Wire/wirebot-voice-relay](https://github.com/Startempire-Wire/wirebot-voice-relay) — **First-party / Public** |
| SW-184 | Wirebot Google Meet adapter | Compatibility plugin | CI-27 | X | X | X | X | C | C | SOV-13 / CHF-05 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-185 | Wirebot Zoom Meetings adapter | Compatibility plugin | CI-27 | X | X | X | X | C | C | SOV-13 / CHF-05 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-186 | OpenClaw Google Meet | Upstream plugin | CI-27 | X | X | X | X | C | C | SOV-13 / CHF-05 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-187 | OpenClaw Zoom Meetings | Upstream plugin | CI-27 | X | X | X | X | C | C | SOV-13 / CHF-05 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-188 | Local speech-to-text API | Python API | CI-27 | C | C | C | C | C | C | SOV-13 / CHF-05 | `product_layers` | Source owner / repository unresolved — no verified source link |
| SW-189 | faster-whisper | STT library | CI-27 | C | C | C | C | C | C | SOV-13 / CHF-05 | `product_layers` | Third-party upstream / provider — exact source or version unpinned |
| SW-190 | Wirebot Twilio SMS | Plugin | CI-27 | X | X | X | X | C | C | SOV-13 / CHF-05 | `product_layers` | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-191 | Twilio | External API | CI-27 | X | X | X | X | C | C | SOV-13 / CHF-05 | `product_layers` | Third-party upstream / provider — exact source or version unpinned |
| SW-192 | ntfy | Notification service | CI-26 | C | C | C | C | C | C | TMP-10 / CHF-05 | `expression_proof` | Third-party upstream / provider — exact source or version unpinned |
| SW-193 | GitHub | External source | CI-30 | B | C | C | C | C | C | P18 / SOV-14 | `github_account`, `github_workspace` | Third-party upstream / provider — exact source or version unpinned |
| SW-194 | Gmail API | External API | CI-30 | B | C | C | C | C | C | P18 / SOV-14 | `first_source_enrollment` | Third-party upstream / provider — exact source or version unpinned |
| SW-195 | Google Calendar API | External API | CI-30 | B | C | C | C | C | C | P18 / SOV-14 | `first_source_enrollment` | Third-party upstream / provider — exact source or version unpinned |
| SW-196 | Google Drive API | External API | CI-30 | B | C | C | C | C | C | P18 / SOV-14 | `first_source_enrollment` | Third-party upstream / provider — exact source or version unpinned |
| SW-197 | Google Workspace CLI (gog) | CLI | CI-30 | C | C | C | C | C | C | P18 / SOV-14 | `customer_tools_path` | Source owner / repository unresolved — no verified source link |
| SW-198 | HubSpot CRM | External API | CI-30 | B | C | C | C | C | C | P18 / SOV-14 | `first_source_enrollment` | Third-party upstream / provider — exact source or version unpinned |
| SW-199 | Cloudflare API | External API | CI-30 | C | C | C | C | C | C | P18 / SOV-14 | `cloudflare_enrollment`, `cloudflare_verify` | Third-party upstream / provider — exact source or version unpinned |
| SW-200 | Asana API | External API | CI-30 | C | C | C | C | C | C | CRW-09–15 / SOV-14 | `first_source_enrollment` | Third-party upstream / provider — exact source or version unpinned |
| SW-201 | Google Tasks API | External API | CI-30 | C | C | C | C | C | C | CRW-09–15 / SOV-14 | `first_source_enrollment` | Third-party upstream / provider — exact source or version unpinned |
| SW-202 | Telegram | External channel | CI-26 | C | C | C | C | C | C | P18 / SOV-13 | `alt_channel` | Third-party upstream / provider — exact source or version unpinned |
| SW-203 | OpenAI | Inference provider | CI-30 | C | C | C | C | C | C | PRO-08 | `openai_auth`, `model_account_openai` | Third-party upstream / provider — exact source or version unpinned |
| SW-204 | OpenRouter | Inference provider | CI-30 | C | C | C | C | C | C | PRO-08 | `openrouter_auth`, `model_account_openrouter` | Third-party upstream / provider — exact source or version unpinned |
| SW-205 | OpenCode Go | Inference provider | CI-30 | C | C | C | C | C | C | PRO-08 | `opencode_go_auth`, `model_account_opencode_go` | Third-party upstream / provider — exact source or version unpinned |
| SW-206 | Startempire Wire Network | Independent app | CI-31 | X | X | X | X | X | X | — | — | [Startempire-Wire/Startempire-Wire-Network](https://github.com/Startempire-Wire/Startempire-Wire-Network) — **First-party / Public** |
| SW-207 | Ring Leader | WordPress API plugin | CI-31 | X | X | X | X | X | X | — | — | [Startempire-Wire/Startempire-Wire-Network-Ring-Leader](https://github.com/Startempire-Wire/Startempire-Wire-Network-Ring-Leader) — **First-party / Public** |
| SW-208 | Scoreboard | Network API | CI-31 | X | X | X | X | X | X | — | — | [Startempire-Wire/wirebot-core](https://github.com/Startempire-Wire/wirebot-core) — **First-party / Private** (restricted access) |
| SW-209 | WINS Portal | Separate app/interface | CI-31 | X | X | X | X | X | X | — | — | Source owner / repository unresolved — no verified source link |
| SW-210 | Draftees | Marketplace contract | CI-31 | X | X | X | X | X | X | — | — | [Startempire-Wire/Startempire-Wire-Network](https://github.com/Startempire-Wire/Startempire-Wire-Network) — **First-party / Public** |
| SW-211 | Wirebot Quotes API | API service | CI-31 | X | X | X | X | X | X | — | — | [verioussmith/wirebot-quotes-api](https://github.com/verioussmith/wirebot-quotes-api) — **First-party / Private** (restricted access) |

### G. Individual OpenClaw registry adapter candidates (35 rows)

| ID | Software / artifact | Type | CI | One | P | T | C | H | S | Original step(s) | Setup operation ID(s) | Source repository / ownership / visibility |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SW-240 | OpenClaw registry: browser | Plugin candidate | CI-12 | C | C | C | C | C | C | PRO-11 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-241 | OpenClaw registry: memory-core | Plugin candidate | CI-15 | C | C | C | C | C | C | CHF-08 / SOV-11 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-242 | OpenClaw registry: github | Plugin candidate | CI-30 | C | C | C | C | C | C | P18 / SOV-14 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-243 | OpenClaw registry: llm-task | Plugin candidate | CI-17 | C | X | C | C | C | C | TMP-06–11 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-244 | OpenClaw registry: azure-speech | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-245 | OpenClaw registry: deepgram | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-246 | OpenClaw registry: elevenlabs | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-247 | OpenClaw registry: senseaudio | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-248 | OpenClaw registry: tts-local-cli | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-249 | OpenClaw registry: alibaba | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-250 | OpenClaw registry: anthropic | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-251 | OpenClaw registry: clawrouter | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-252 | OpenClaw registry: cloudflare | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-253 | OpenClaw registry: codex | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-254 | OpenClaw registry: copilot-proxy | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-255 | OpenClaw registry: fal | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-256 | OpenClaw registry: github-copilot | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-257 | OpenClaw registry: google | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-258 | OpenClaw registry: huggingface | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-259 | OpenClaw registry: kie | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-260 | OpenClaw registry: lmstudio | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-261 | OpenClaw registry: meta | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-262 | OpenClaw registry: microsoft | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-263 | OpenClaw registry: microsoft-foundry | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-264 | OpenClaw registry: minimax | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-265 | OpenClaw registry: nvidia | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-266 | OpenClaw registry: ollama | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-267 | OpenClaw registry: openai | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-268 | OpenClaw registry: opencode-go | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-269 | OpenClaw registry: openrouter | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-270 | OpenClaw registry: runway | Plugin candidate | CI-27 | C | C | C | C | C | C | CHF-05 / SOV-13 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-271 | OpenClaw registry: sglang | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-272 | OpenClaw registry: together | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-273 | OpenClaw registry: vllm | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |
| SW-274 | OpenClaw registry: xai | Plugin candidate | CI-30 | C | C | C | C | C | C | PRO-08 / CHF-06 | `product_layers` | [OpenClaw upstream](https://docs.openclaw.ai/gateway/protocol) — Third-party runtime/adapter registry; exact artifact as applicable |

### Completeness and acceptance rule

Every future discovered app, independently versioned executable/service, installed package, plugin, adapter, or provider integration receives a separate immutable SW ID before any inclusion decision. Never use a plural category as an artifact row; never silently renumber, delete, add entitlement or mark unknowns as present. For an internal library or UI subcomponent establish whether compiled in, independently shipped, or source-only. Record exact source revision/release/digest, native dependency relations, platform, artifact signature/SBOM, applicable offer grant, owner, operation, install/reuse/repair/leave-alone/hold decision, health, activation, receiver proof or reasoned exclusion. A newly found artifact is not permission to install it. Costs require separately verified vendor/licensing evidence.

Known limits of this pass: prior prototype plugin registry recorded 45 loaded and 40 disabled entries; the restricted source explicitly enumerates 45 distinct loaded IDs, each reconciled to its own SW row. Any difference is an open inventory discrepancy, not guessed names. Disabled rows without known IDs, opaque timers, other machines, user cron, container images, package-manager locks, unpinned Go API releases and exact transitive dependency manifests still require native enumeration. The existing 27 routine registrations and 21 named host timer candidates are operational evidence, not extra software packages. Keep them in the restricted companion; all actual executable owners must acquire SW rows as identified. CI-32 Care+ remains an independent service contract, not a software artifact to install.

## Component and application coverage index (capability rollups only)

This is a **logical, source-grounded reconciliation index** keyed to the existing WB/OC rows and installer gates. It complements, does not replace, the [package BOM](16-wirebot-five-expression-package-bill-of-materials.md) and proposed [inclusion/service manifest](https://github.com/Startempire-Wire/agent-driven-life-business-os/pull/48). One column is separate because its restricted template is not inherited by the five Expressions. The granular SW register above is the complete public source-owner index, including exact private repository names/links with explicit visibility labels. The restricted companion retains deployment-specific evidence for the same IDs. Unknowns do not authorize inclusion.

Legend: **F** = logical foundation/required boundary; **B** = bounded scope or mission only; **C** = conditional/selected/independent grant; **H** = host or delivery surface, not inherited agent entitlement; **D** = contracted Sovereign profile; **L** = later voluntary client; **—** = not packaged; **?** = unresolved applicability. For One, all entries are proposed. For all packages, F is an intended contract, not proof of an installed or separately licensed binary. A native physical service may be conditional behind a logical boundary; resolve exact versions and grants in the source-owned manifest.

| ID | Component, application or dependency | One | Proto | Tempo | Crew | Chief | Sovereign | Existing installer join / owning boundary |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CI-01 | Wirebot website, Explorer, Your Wirebot, checkout handoff | H | H | H | H | H | H | P00–P02, P12; website/merchant |
| CI-02 | Canonical commerce: WordPress, EDD, Stripe, licensing, signed issuer/lease, recovery | H | H | H | H | H | H | P00–P12; merchant, not customer-local mandatory software |
| CI-03 | Setup and Readiness / installer CLI / desktop wrapper (Tauri target) | H | H | H | H | H | H | P13–P17, PRO-05–07/17–18; qualified platform builds only |
| CI-04 | Wirebot Go browser/PWA, phone and desktop | H | H | H | H | H | H | P18–P22; initial primary experience, private gateway/session and real outcome |
| CI-05 | Full Wirebot App | L | L | L | L | L | L | P22; later optional attachment, no forced migration or second purchase |
| CI-06 | Provisioning, onboarding, protected activation and private gateway | H | H | H | H | H | H | P12–P18; exact owner/device, no legacy shared-tier inference |
| CI-07 | Host OS, supported system packages, container/runtime tooling, private connectivity and model account | C | C | C | C | C | D | P13–P17, PRO-07–08, SOV-01–06; source-owned platform/topology selection |
| CI-08 | Pi / compatible interactive runtime, provider adapter | B | F | F | F | F | F | WB-P03; PRO-08/10; one qualified provider and exact account |
| CI-09 | Wirebot Core API / runtime authority / operating relationship | B | F | F | F | F | F | WB-P01–03; P18, CHF-03–07; logical admission, not blanket daemon install |
| CI-10 | Context Core / Operator World Model | B | B | B | B | F | F | WB-P06/H02; PRO-12, CHF-08–10; scope grows by contract |
| CI-11 | [Focusa](https://github.com/Startempire-Wire/focusa), Pi extension, Workstreams/Workpoints/Trajectories, Reflex Primitives, Evidence | B | F | F | F | F | F | WB-P04/OC-01; PRO-09–12; independent product rights preserved |
| CI-12 | [UIAI Engine](https://github.com/WPUIAI/uiai-engine), browser, native/agent interfaces, EPWA evidence | B | F | F | F | F | F | WB-P05/OC-02; PRO-11–15; scope and real action/receipt proof |
| CI-13 | OpenClaw gateway | C | — | C | C | F | F | WB-P03/H01; selected owner or CHF-03, no universal Proto requirement |
| CI-14 | Bounded task continuity, correction and memory synchronization boundary | B | B | B | B | F | F | WB-P06/H02; PRO-12/16, CHF-08, SOV-11; exact store/sync adapter conditional |
| CI-15 | Mem0, Letta, embeddings and compatibility proxy | C | C | C | C | C | C | WB-H02; CHF-08, SOV-08/11; distinct stores, pin selected artifacts |
| CI-16 | Portable Memory / Master Loop / Observer and Perpetua | — | B | B | B | F | D | WB-P06/H01/H02/S02; existing continuity contract only; full owner-wide loop not lower-tier entitlement |
| CI-17 | SOVOS Routine Library and Compiler, native scheduler and receipt ledger | B | — | F | F | F | F | WB-T01/T05; TMP-02–15; One predefined template only, no custom compilation right |
| CI-18 | Model-free alarms, sensor checks, missed-run recovery | B | — | F | F | F | F | WB-T02/T03/OC-03–04; TMP-08–15; One only for its admitted run; host safeguards independent |
| CI-19 | Workforce Composer, Foreman, specialist workers, queue and worker contracts | — | — | — | F | F | F | WB-C01/C02/OC-05; CRW-02–15; no lower-tier packaged workforce |
| CI-20 | [Focusa Workforce Extension](https://github.com/Startempire-Wire/Focusa-Workforce-Extension) | — | — | — | C | C | C | WB-C01/C02; CRW-05–13; independently selected worker interface |
| CI-21 | Flow Mesh API, projection and adapters; identity service | — | — | C | B | B | D | WB-C01/H02/S01; CRW-09–15, SOV-10; not source execution/authority |
| CI-22 | Work routing, external worker/compute adapters | — | — | — | C | C | C | WB-C01/S01; CRW-07–13; selected source only, no cutover inferred |
| CI-23 | Persistent Chief orchestration, cross-domain operating pulse | — | — | — | — | F | F | WB-H01/H02; CHF-03–15 |
| CI-24 | Agent KB API, Agent Wiki/Wiki.js, knowledge CLI and policy lookup | C | C | C | C | C | D | WB-P01/H02; SOV-09; exact source/release unresolved where unavailable |
| CI-25 | Autonomy Guard and Server Guardian (separate safeguards) | C | C | C | C | C | D | WB-T02/T03/S01; SOV-12 reuse; optional Care+ does not create a duplicate agent/daemon |
| CI-26 | Discord and other channel adapters | C | C | C | C | C | C | WB-P03/H03; P18/P22, CHF-05/15; Go first, no mandatory Discord |
| CI-27 | [Wirebot Voice Relay](https://github.com/Startempire-Wire/wirebot-voice-relay), STT/TTS, meeting/voice adapters | — | C | C | C | C | C | WB-H03/OC-08–10; SOV-13; advanced media conditional and qualified; no implied duplex/meeting permission |
| CI-28 | Advisory API, compatibility routing/proxy and identity/pairing | C | C | C | C | C | C | WB-P03/H02; P11–18, CHF-06, SOV-08; separate trust/permission boundaries |
| CI-29 | Host backup, integrity, recovery, export, migration and estate observability | C | C | B | B | B | D | WB-T04/S01/S02; PRO-16, TMP-10/13, SOV-05/16–20; Proto has no Wirebot-owned recurring backup |
| CI-30 | Optional external sources: GitHub, Workspace, CRM, Cloudflare, channels, other MCP/API providers | B | C | C | C | C | C | WB-T05/H02; P18, SOV-14; provider relationship, not installed Wirebot-owned software |
| CI-31 | Optional Network / Scoreboard / WINS relationship | C | C | C | C | C | C | Explicit independent Network consent; never required for standalone first value or Sovereign custody |
| CI-32 | Optional Care+ coverage | C | C | C | C | C | C | Existing checkout/activation overlay and SOV-12; separate grant and coverage, no price or scope assumed |

**Scope reconciliation flags:** The existing package BOM and proposed service manifest allow multiple placement profiles and say no default dedicated environment for Proto–Chief. The later One offer/installer planning preserves the owner's customer VPS + Tailscale direction; reconcile shared/managed alternatives, actual cost responsibility and supported topology in the authoritative contracts before activation. Do not silently reinterpret either source as approval of a new customer topology. The exact Core/Context/Memory Sync physical composition, Guardian applicability, lower-tier selected media, and Agent KB release custody need source-owner qualification; no expansion of the five packages is approved by this crosswalk. The earlier OC-08–10 eligibility for expanded voice/meeting packages remains the governing runtime boundary unless explicitly changed; CI-27 C denotes optional related interface discovery, not lower-tier expanded-voice entitlement.

## Installer reconciliation: preserve all 111 original steps

The original graph contains 23 P00–P22 common gates and 88 Expression steps: PRO-00–18, TMP-00–15, CRW-00–15, CHF-00–15, SOV-00–20. Its 111-step digest, ordered dependencies and source-owned applicability are unchanged. Existing installer proposals reconcile Care+ and Go-first using 12 conditional review checkpoints; those are not additional unconditional operations. One requires an exact separately approved manifest/applicability overlay, never a 112th step, invented sixth chain or Proto alias.

| Existing gates | What the inventory must account for | Evidence required |
| --- | --- | --- |
| P00–P12 | CI-01/02/06: selection, merchant price/payment, identity, license, signed lease, device activation | Exact paid line, owner, offer/package, independently owned grants and recovery; no duplicate charge/license |
| P13–P17 / PRO-05–12 | CI-03/07–15: read-only target audit, release, minimal substrate, provider → Pi → Focusa → UIAI → admitted delta | Greenfield/brownfield/mixed plan; exact native release, compatible artifact/digest and scoped install/reuse/repair/hold/rollback receipts |
| P18–P22 / PRO-13–18 | CI-04/05/06/09–12/26: verified private gateway, partner identity, first useful work and Go handoff | Real source-side outcome, owner-visible receipt, browser/PWA relaunch and recovery; later full App attachment only |
| TMP-00–15 | CI-17/18/29: exact routine grant, template, blueprint, instance, actual scheduler, alarms and receipt | Natural run, dedupe, model-free detection, pause/recovery and intended receiver |
| CRW-00–15 | CI-19–22: commissioned workforce, isolated workers, accepted assignment and evidence | One writer, native worker activity, lifecycle/settlement and accepted effect |
| CHF-00–15 | CI-09/10/13–16/23/26–28: persistent Chief, continuity and cross-domain authority | Durable owner identity, exact scope, real accepted outcome, no duplicate effects |
| SOV-00–20 | CI-07/21/24/25/29: contracted estate, service lockfile, private mesh, knowledge, memory, Guardians, connectors, exit | SOV-12 reuse for Guardians; actual restore/export/failover, source endpoint and full acceptance |
| Existing conditional overlay | CI-32: optional Care+, Go-first, One applicability | Distinct grant, absent/pending Care+ does not block base; only existing applicable operations dispatch |

The public crosswalk is not the executable graph or runtime manifest. Installer proposals, simulation and local source tests are not live installation proof. Track exact owner/operation and failure evidence in the restricted companion, including disconnected sources, unresolved ownership and deliberately excluded apps. The complete machine/deployment inventory is still open.

## Revision and maintenance rules

- 2026-11-28 / v0.1.0 — original prototype inventory; all original WB/OC/I rows retained.
- 2026-11-28 / v0.3.1 — unified public source register: all 22 verified first-party repository identities and links now appear directly on their relevant software rows, with public/private visibility and third-party distinctions. No package scope, prices, installer graph or access permissions changed.
- 2026-11-28 / v0.3.0 — granular SW register and matching restricted source rows; category rollups no longer count as software line items. All original steps and package boundaries preserved.
- 2026-11-28 / v0.2.0-review — commercial observations, One proposal, CI component/application coverage index and 111-step reconciliation added; no entitlement, graph, runtime, deployment, checkout or public sales changes authorized.
- Keep stable IDs; append additions with date, source revision, visibility, owner, applicability, package status, observed state and evidence/explicit exclusion. Changes in source-owned pricing, offers or dependency manifests require dated reconciliation, not copying stale prices or replacing authoritative manifests.
- Reconcile public and restricted records after each owning release/installer/offer change. Publish exact public and private repository names/links directly on the appropriate SW rows, with current visibility and an explicit restricted-access label for private repositories. Never copy raw deployment names, secrets, customer data, private PR URLs or live configuration into this public crosswalk. Escalate unresolved ownership, conflicting applicability, or proposed scope change instead of silently adding/removing a component. Maintain one owning inventory and references, not new duplicate execution systems.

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
- Public and private component owners link back to these row IDs from their own repositories. Exact repository names and links belong in the public SW register; keep deployment-specific evidence in the restricted companion only.
