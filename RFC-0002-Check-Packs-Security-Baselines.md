# RFC-0002: Check Packs: Security Baselines for Reporting and Enforcement

- **Status:** Proposed
- **Target Milestones:** [Foundations: Admin Access & Check Framework](https://github.com/OpenHATOS/mdm/milestone/7); [Check Packs: Baseline Content](https://github.com/OpenHATOS/mdm/milestone/8); [Fleet Usability for Small Business & Home](https://github.com/OpenHATOS/mdm/milestone/9)
- **Tracking Epic:** [#61](https://github.com/OpenHATOS/mdm/issues/61)
- **Tracking Issues:** [#62](https://github.com/OpenHATOS/mdm/issues/62), [#63](https://github.com/OpenHATOS/mdm/issues/63), [#64](https://github.com/OpenHATOS/mdm/issues/64), [#65](https://github.com/OpenHATOS/mdm/issues/65), [#66](https://github.com/OpenHATOS/mdm/issues/66), [#67](https://github.com/OpenHATOS/mdm/issues/67), [#68](https://github.com/OpenHATOS/mdm/issues/68), [#69](https://github.com/OpenHATOS/mdm/issues/69), [#70](https://github.com/OpenHATOS/mdm/issues/70), [#71](https://github.com/OpenHATOS/mdm/issues/71), [#72](https://github.com/OpenHATOS/mdm/issues/72), [#73](https://github.com/OpenHATOS/mdm/issues/73), [#74](https://github.com/OpenHATOS/mdm/issues/74), [#75](https://github.com/OpenHATOS/mdm/issues/75), [#76](https://github.com/OpenHATOS/mdm/issues/76), [#77](https://github.com/OpenHATOS/mdm/issues/77), [#78](https://github.com/OpenHATOS/mdm/issues/78), [#79](https://github.com/OpenHATOS/mdm/issues/79), [#80](https://github.com/OpenHATOS/mdm/issues/80), [#81](https://github.com/OpenHATOS/mdm/issues/81), [#82](https://github.com/OpenHATOS/mdm/issues/82)
- **Background research:** [Compliance Overview](Compliance-Overview), [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements), [DISA STIGs and SRGs](DISA-STIGs-and-SRGs), [NIST Risk Management and Controls](NIST-Risk-Management-and-Controls)

---

## 1. Summary

This RFC adds one model that every security feature in `OpenHATOS/mdm` reports through:

- a **check** is one testable security rule, such as "the root disk is encrypted" or "the screen locks after 15 minutes";
- a **check pack** is a named, versioned set of checks with settings, such as *Essentials*, *Recommended* or *Strict*;
- each check in an assigned pack runs in a **mode**: `off`, `report` or `enforce`.

An admin picks a pack for their fleet, and can change the mode of any check. The agent (`mdm-serviced`) evaluates each check, fixes it when the mode is `enforce` and a safe fix exists, and reports a structured result. The server (`mdm-api`) turns the results into a device state, a fleet score, alerts and reports.

The goal is **not** to certify a fleet against a federal STIG. The goal is to give a head of household or a small business owner the protections that large organizations get from STIGs, NIST SP 800-53 and CIS benchmarks, in plain language, with safe defaults.

---

## 2. Motivation

### 2.1 What exists today

Each feature reports its own result in its own shape:

| Feature | How it reports today |
|---|---|
| Policy reconciliation (#15) | `DeviceStatus.policy_statuses` |
| Packages (#18) | `package_summary.security_updates_count`; `compliant` is false when it is not 0 |
| Repo audit (#19) | `RepoAuditReport.compliant` |
| Flatpak (#20), firmware (#21) | `flatpak_summary`, `firmware_summary` |
| Posture (#23, in progress) | `SecurityPostureReport` with `PostureCheckResult`, mandatory checks from the untyped `policies["posture.mandatory_checks"]` string |
| Disk, firewall, USB, desktop, network, DNS, browser, accounts (#22, #24 to #31) | Each adds another `Option<…>` field to `DeviceStatus` and another field to `DeviceSpec` |

`DeviceStatus.compliant` is one boolean. Several code paths set it, and the last one wins. An admin cannot:

- choose which rules matter for their fleet;
- choose between "tell me" and "fix it";
- see *why* a device fails in plain language, or what to do about it;
- accept a known risk for a period of time;
- give a report to an insurer or a customer.

### 2.2 Who this is for

| Persona | Fleet | Needs |
|---|---|---|
| **Head of household** | 3 to 15 Fedora laptops and desktops; no IT background | Safe defaults that fix themselves; a short "what is wrong and how to fix it" list; alerts by email or phone |
| **Small business owner** | 10 to 50 devices; maybe a part-time IT helper | The above, plus stricter packs, exceptions with a reason and an expiry, history, and a report for cyber insurance or a customer security questionnaire |
| **Power user / MSP** | Several fleets | Custom packs, per-check overrides, export, API |

---

## 3. Goals and non-goals

**Goals**

1. One `CheckResult` shape for every feature, past and future.
2. Admin-selectable packs, with a mode for each check.
3. Enforcement that is safe by default: preview, guardrails, re-check after fixing, and a stop after repeated failures.
4. Plain-language titles, reasons and fix steps, with references to STIG/SRG, NIST SP 800-53 and CIS for people who want them.
5. Offline operation: the agent evaluates and enforces from the last signed policy bundle (#15) when the server is not reachable.

**Non-goals**

- Certification, an ATO, or a claim of "STIG compliant". Fedora has no DISA STIG (see [DISA STIGs and SRGs](DISA-STIGs-and-SRGs)). The *Strict* pack is "derived from" STIG and SRG guidance only.
- Running SCAP/XCCDF content. Checks are native Rust probes. OSCAL export is a later, optional feature (§ 12).
- FIPS 140-3 validated cryptography. That is a separate maintainer decision (see [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity)).

---

## 4. Concepts

| Term | Meaning |
|---|---|
| **Check** | One testable rule with a stable ID, such as `disk.root_encrypted`. The definition (probe and fix) is code in the agent. |
| **Check catalog** | All checks that one agent version knows, with metadata. Served by `GET /api/v1/checks`. |
| **Check pack** | A named, versioned list of `(check ID, mode, parameters, severity override)`. Built-in packs are read-only; admins can copy them into custom packs. |
| **Mode** | `off`: not evaluated. `report`: evaluate and report. `enforce`: evaluate, fix when it fails and a fix exists, then evaluate again. |
| **Assignment** | Which pack applies to a device, plus per-check overrides. Per device first; per group when #33 lands. |
| **Resolved check set** | The server merges the assignment, pack and overrides into a flat list and puts it in the signed policy bundle. The agent only acts on this list. |
| **Result** | The outcome of one evaluation, with what was found and what was expected. |
| **Exception** | An admin decision to accept a failing check for a device or the fleet, with a reason and an expiry date. |
| **Device state** | `compliant`, `at_risk` or `non_compliant`, computed from results (§ 8). |

---

## 5. Data model (`mdm-core`)

All types are `serde` types in a new `mdm_core::checks` module. Validation never panics on untrusted input.

```rust
/// Stable, namespaced identifier: `<area>.<rule>`, lower-case ASCII, digits and `_`.
/// Examples: `disk.root_encrypted`, `desktop.screen_lock`.
pub struct CheckId(String); // validated constructor; FromStr; Display

pub enum Severity { Critical, High, Medium, Low }

pub enum CheckMode { Off, Report, Enforce }

pub enum ReferenceKind { Nist80053, Stig, Srg, Cis, Cci, Wiki, Other }
pub struct Reference { pub kind: ReferenceKind, pub id: String, pub url: Option<String> }

pub enum RemediationKind {
    /// The agent can fix it.
    Automatic,
    /// The agent can fix it, but only when the admin opts in for this check
    /// (for example, a change that can lock a user out or needs a reboot).
    AutomaticOptIn,
    /// A person must act (for example, encrypt an existing disk); steps are shown.
    Manual,
}

/// Catalog entry. Built from code in the agent; also served by the API.
pub struct CheckDefinition {
    pub id: CheckId,
    pub version: u32,                 // bump when meaning or probe changes
    pub title: String,                // "Disk encryption is on"
    pub rationale: String,            // plain language: why this matters
    pub fix_steps: String,            // plain language: how a person fixes it
    pub category: String,             // "Disk & data", "Updates", ...
    pub default_severity: Severity,
    pub remediation: RemediationKind,
    pub reboot_may_be_required: bool,
    pub parameters: Vec<ParameterDefinition>, // name, type, default, allowed range
    pub applies_to: Applicability,    // platform, form factor, required facts (#26)
    pub references: Vec<Reference>,
}

/// One entry in a pack.
pub struct PackEntry {
    pub check: CheckId,
    pub mode: CheckMode,
    pub severity: Option<Severity>,             // override
    pub parameters: BTreeMap<String, ParamValue>, // typed: bool, int, string, list
}

pub struct CheckPack {
    pub id: String,           // "essentials", "recommended", "strict", or a custom slug
    pub version: u32,
    pub title: String,
    pub description: String,
    pub built_in: bool,
    pub entries: Vec<PackEntry>,
}

/// What the agent receives, inside the signed bundle (`DeviceSpec.checks`).
pub struct ResolvedCheck {
    pub check: CheckId,
    pub mode: CheckMode,
    pub severity: Severity,
    pub parameters: BTreeMap<String, ParamValue>,
    pub excepted_until: Option<DateTime<Utc>>,
}

pub enum CheckStatus { Pass, Fail, Error, NotApplicable, Unknown }

pub enum EnforcementOutcome {
    NotAttempted,             // mode was `report`, or the check passed
    Previewed { changes: Vec<String> },
    Fixed { changes: Vec<String> },
    FixFailed { reason: String },
    Suspended { reason: String }, // circuit breaker tripped (§ 7.3)
}

pub struct CheckResult {
    pub check: CheckId,
    pub check_version: u32,
    pub status: CheckStatus,
    pub severity: Severity,
    pub mode: CheckMode,
    pub observed: String,      // "LUKS2 on / ; /home not encrypted"
    pub expected: String,      // "root and /home encrypted"
    pub evaluated_at: DateTime<Utc>,
    pub enforcement: EnforcementOutcome,
    pub excepted: bool,
    pub evidence: BTreeMap<String, String>, // small key/value detail for reports
}
```

`DeviceSpec` gains `checks: Vec<ResolvedCheck>`. `DeviceStatus` gains `check_results: Vec<CheckResult>` and `state: DeviceState`. `DeviceStatus.compliant` stays for backward compatibility and becomes `state == Compliant`.

Feature-specific *inventories* (packages, Flatpaks, firmware, disks, USB devices, facts) stay in their own fields and endpoints. Only the *pass/fail rule* moves into checks.

The untyped `DeviceSpec.policies["posture.mandatory_checks"]` key from #23 is replaced by pack entries.

---

## 6. Delivery and trust

1. The admin assigns a pack and overrides with the API or web UI (requires admin login, [#62](https://github.com/OpenHATOS/mdm/issues/62)).
2. `mdm-api` resolves the assignment into `Vec<ResolvedCheck>` and includes it in the Ed25519-signed policy bundle (#15). Exceptions are resolved into `excepted_until`.
3. `mdm-serviced` verifies the bundle and acts only on the resolved list. An unsigned or tampered bundle never changes enforcement (#15, #17).
4. A check ID that the agent does not know (version skew) is reported as `Unknown` with `observed = "agent does not support this check"`. The agent never fails closed on an unknown ID.
5. Pack versions are recorded with results, so a report can say "evaluated against Recommended v3".

---

## 7. Agent design (`mdm-serviced`)

### 7.1 Provider trait

```rust
#[async_trait]
pub trait CheckProvider: Send + Sync {
    /// Checks this provider implements, with their definitions.
    fn definitions(&self) -> &[CheckDefinition];

    /// Read-only. Must not change the system.
    async fn evaluate(&self, ctx: &CheckContext, check: &ResolvedCheck) -> CheckResult;

    /// Compute the changes a fix would make, without making them.
    async fn preview(&self, ctx: &CheckContext, check: &ResolvedCheck) -> Result<Vec<String>, CheckError>;

    /// Make the changes. Called only when mode is `Enforce` and `evaluate` returned `Fail`.
    async fn remediate(&self, ctx: &CheckContext, check: &ResolvedCheck) -> EnforcementOutcome;
}
```

`CheckContext` holds the facts (#26), a clock, a command runner and a file-system root. Tests replace these with fakes, so all unit tests stay in memory and never touch the host (see AGENTS.md).

Each existing feature becomes a provider:

| Provider | Issue | Example checks |
|---|---|---|
| `packages` | #18, #19 | `updates.security_pending`, `updates.reboot_pending`, `packages.repo_signatures` |
| `flatpak` | #20 | `flatpak.remotes_allowed` |
| `firmware` | #21 | `firmware.updates_pending`, `firmware.hsi_level` |
| `disk` | #22 | `disk.root_encrypted`, `disk.home_encrypted`, `disk.recovery_key_escrowed` |
| `posture` | #23 | `boot.secure_boot`, `selinux.enforcing`, `kernel.hardening_sysctl` |
| `firewall` | #24 | `firewall.enabled`, `firewall.open_ports` |
| `usb` | #25 | `usb.mass_storage_blocked` |
| `desktop` | #27 | `desktop.screen_lock`, `desktop.no_autologin` |
| `network` | #28 | `network.no_open_wifi_autoconnect` |
| `dns_trust` | #29 | `dns.encrypted`, `trust.unmanaged_cas` |
| `browser` | #30 | `browser.managed_policy` |
| `accounts` | #31 | `accounts.unauthorized_admins`, `accounts.password_quality`, `accounts.lockout` |
| new providers | this RFC | `updates.automatic_enabled`, `crypto.system_policy`, `ssh.server_hardened`, `logging.*`, `time.sync`, `surface.*`, `backup.recent`, `integrity.*`, `agent.no_tamper_events` |

### 7.2 Evaluation loop

- Runs at every reconcile interval and after a new bundle arrives; `mdm checks run` triggers it on demand.
- Each check has a timeout (default 30 s). A timeout or probe error gives `Error`, never a panic.
- Results are cached locally so `mdm` and `mdm-gui` can show them offline.
- Only *changed* results are sent in full; unchanged results send `(check, status, evaluated_at)`.

### 7.3 Enforcement guardrails

1. **Preview first.** When a check moves to `enforce`, or its pack version changes, the first run is a preview only. The admin sees the planned changes (`EnforcementOutcome::Previewed`) and confirms in the UI, unless the pack entry sets `auto_confirm = true`. Built-in *Essentials* auto-confirms only checks marked `Automatic`.
2. **Opt-in for risky fixes.** `AutomaticOptIn` checks (for example, SSH or account changes) never fix themselves unless the admin turns on fixing for that check.
3. **Validate before activate.** Every fix that writes a config file validates it first (`sshd -t`, `visudo -cf`, `firewall-cmd --check-config`, JSON schema for browser policy) and writes atomically.
4. **Never cut the agent off.** Firewall, DNS, network and SSH fixes must keep the path from `mdm-serviced` to `mdm-api` working; the provider tests this before and after the change and rolls back when it fails.
5. **Re-check.** After a fix, the agent evaluates again. The result is `Fixed` only when the second evaluation passes.
6. **Circuit breaker.** After 3 failed fixes in a row for one check, the agent stops trying (`Suspended`) and reports it, until the pack or the check settings change.
7. **Maintenance window.** Fixes that need a reboot or restart user sessions wait for the window set in the assignment (default: report the need, do not reboot).

---

## 8. Device state and scoring

Severity weights: Critical 10, High 5, Medium 2, Low 1.

| State | Rule |
|---|---|
| `non_compliant` | Any `Critical` or `High` check is `Fail` and not excepted |
| `at_risk` | No Critical/High failures, but any `Medium`/`Low` check is `Fail`, or any enabled check is `Error`/`Unknown` for longer than 24 h |
| `compliant` | Every enabled check is `Pass`, `NotApplicable` or excepted |

**Device score** = 100 × (sum of weights of passing checks) ÷ (sum of weights of enabled, applicable checks). Excepted checks count as passing for the score but are listed separately. **Fleet score** = mean of device scores; the UI also shows the count of devices in each state.

A device that has not checked in for longer than the stale limit (default 7 days) shows `stale` in the UI, whatever its last state was.

---

## 9. Exceptions

- Scope: one device, or the whole fleet (later: a group).
- Fields: check ID, scope, reason (required), created by, created at, expires at (required, at most 365 days).
- While active, the result is reported with `excepted = true`; the observed value is still shown.
- When the exception expires, the check counts again and the admin gets an alert 7 days before.
- Every create, change and delete is an audit event (#33).

---

## 10. Built-in packs

Modes: **E** = enforce, **R** = report, **–** = off. Parameters in brackets.

| Check | Severity | Essentials (home) | Recommended (small business) | Strict (STIG-derived) | NIST SP 800-53 |
|---|---|---|---|---|---|
| `updates.security_pending` [max age 7 d / 7 d / 3 d] | Critical | R | E | E | SI-2 |
| `updates.automatic_enabled` | High | E | E | E | SI-2 |
| `updates.reboot_pending` [max age 7 d / 3 d / 1 d] | Medium | R | R | R | SI-2 |
| `packages.repo_signatures` | High | R | E | E | CM-14, SI-7 |
| `flatpak.remotes_allowed` | Medium | – | R | E | CM-11 |
| `firmware.updates_pending` | Medium | R | R | R | SI-2 |
| `firmware.hsi_level` [min 1 / 1 / 2] | Low | – | R | R | SI-7 |
| `disk.root_encrypted` | High | R | R | R | SC-28 |
| `disk.home_encrypted` | High | R | R | R | SC-28 |
| `disk.recovery_key_escrowed` | Medium | R | E | E | SC-28, CP-9 |
| `boot.secure_boot` | High | R | R | R | SI-7 |
| `selinux.enforcing` | High | E | E | E | AC-3 |
| `kernel.hardening_sysctl` | Medium | – | E | E | CM-6, SC-39 |
| `kernel.lockdown` | Low | – | – | R | SI-7 |
| `firewall.enabled` | High | E | E | E | SC-7 |
| `firewall.open_ports` [allowlist] | Medium | – | R | E | CM-7 |
| `usb.mass_storage_blocked` | Medium | – | – | R | MP-7 |
| `desktop.screen_lock` [idle 15 / 15 / 10 min] | High | E | E | E | AC-11 |
| `desktop.no_autologin` | High | R | E | E | IA-2 |
| `network.no_open_wifi_autoconnect` | Medium | – | R | R | AC-18 |
| `dns.encrypted` | Low | – | R | R | SC-8, SC-20 |
| `trust.unmanaged_cas` | Medium | – | R | R | SC-17 |
| `browser.managed_policy` | Medium | – | R | E | CM-6 |
| `accounts.unauthorized_admins` [allowlist] | High | R | R | R | AC-6 |
| `accounts.no_empty_passwords` | High | E | E | E | IA-5 |
| `accounts.password_quality` [min length 8 / 12 / 15] | Medium | – | E | E | IA-5 |
| `accounts.lockout` [5 / 5 / 3 tries] | Medium | – | E | E | AC-7 |
| `crypto.system_policy` [DEFAULT / DEFAULT / FUTURE] | Medium | R | E | E | SC-13 |
| `ssh.server_hardened` | High | R | R | E | AC-17 |
| `logging.journal_persistent` | Medium | E | E | E | AU-4, AU-9 |
| `logging.auditd` | Medium | – | – | E | AU-2, AU-12 |
| `time.sync` | Medium | E | E | E | AU-8 |
| `surface.unneeded_services` [denylist] | Medium | – | R | E | CM-7 |
| `surface.kernel_modules` | Low | – | – | E | CM-7 |
| `surface.core_dumps` | Low | – | R | E | SC-28 |
| `backup.recent` [max age 7 d / 3 d / 1 d] | High | R | R | R | CP-9 |
| `integrity.aide` | Medium | – | – | R | SI-7 |
| `integrity.fapolicyd` | Medium | – | – | R | CM-7(5) |
| `agent.no_tamper_events` | High | R | R | R | SI-4 |

Notes:

- Disk encryption and Secure Boot cannot be turned on safely by an agent on a running system, so they are `R` in every pack and show manual fix steps.
- `Strict` is labelled "derived from DISA STIG/SRG guidance" and never "STIG compliant".
- Built-in pack content is a versioned data file in the repository and changes through review, like code.

---

## 11. API (`mdm-api`)

All endpoints except the device-facing ones require admin authentication. All errors are RFC 9457 Problem Details.

| Method and path | Purpose |
|---|---|
| `GET /api/v1/checks` | Catalog: definitions, plain-language text and references |
| `GET /api/v1/packs`, `GET /api/v1/packs/{id}` | Built-in and custom packs |
| `POST /api/v1/packs`, `PUT /api/v1/packs/{id}`, `DELETE /api/v1/packs/{id}` | Custom packs (copy a built-in pack, then edit) |
| `PUT /api/v1/devices/{id}/assignment` | Pack, overrides, maintenance window |
| `GET /api/v1/devices/{id}/checks` | Latest results for one device |
| `GET /api/v1/devices/{id}/checks/{check}/history` | Status changes over time |
| `POST /api/v1/devices/{id}/checks/{check}/confirm-enforcement` | Confirm a previewed fix |
| `GET /api/v1/fleet/compliance` | Fleet score, device states, top failing checks |
| `GET/POST/DELETE /api/v1/exceptions` | Exceptions |
| `GET /api/v1/reports/compliance?format=csv\|pdf` | Report export |

Storage (new migrations): `check_packs`, `device_assignments`, `check_results` (latest result per device and check), `check_result_changes` (append-only, status changes only), `check_exceptions`.

---

## 12. User experience

- **Web, fleet view:** fleet score, device counts by state, "top 5 problems" across the fleet with one-click links to the devices.
- **Web, device view:** results grouped by category, failing first. Each failure shows the title, *why it matters*, *how to fix it*, the mode, and actions: "Fix now" (enforce once), "Accept risk…" (exception), "Turn off".
- **Agent, local:** `mdm checks` and a page in `mdm-gui` show the same list to the person using the device, with the fix steps. A person can ask for a re-check after fixing something by hand.
- **Alerts:** a new failure of a Critical/High check, a device going stale, an exception about to expire, or a tripped circuit breaker sends an alert (email, ntfy or webhook).
- **Reports:** CSV and a one-page PDF summary per fleet. A mapping view answers common cyber-insurance questions (encryption, patching, backups, MFA, admin rights, firewall) from check results. OSCAL Assessment Results export can come later (see [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling)).

---

## 13. Migration of in-flight work

1. Land the `mdm_core::checks` types and the provider trait first.
2. Port #23 (`PostureCheckResult` → `CheckResult`) as the reference provider and delete `posture.mandatory_checks`.
3. Port the packages, repo audit, Flatpak and firmware code on `main` (#18 to #21) to providers that emit checks, keeping their inventories.
4. Retrofit the #22 and #24 to #31 implementations to emit checks before they merge. Their detailed inventories and feature settings (for example the NetworkManager profiles in #28) stay feature fields; only pass/fail rules become checks.
5. Make `DeviceStatus.compliant` derived from `DeviceState` only, and remove the ad hoc assignments in `mdm-service` and `mdm-api`.

---

## 14. Testing

- Unit tests: every check has a pass, a fail and a not-applicable case, using fake probes and fixture files in memory.
- Pack tests: built-in packs only refer to catalog checks; parameters are in range; resolution with overrides and exceptions is deterministic.
- Signing tests: changing `checks` in a bundle without re-signing is rejected.
- End-to-end: every `Automatic` and `AutomaticOptIn` fix is tested in a QEMU VM (`just e2e-qemu`) for fail → fix → pass, and for rollback when validation fails. Per AGENTS.md, no functional test changes the development workstation.

---

## 15. Open questions

1. Should *Essentials* apply security updates automatically (`E`), or only make sure automatic updates are on? This RFC chooses the second and keeps `updates.security_pending` as `R`.
2. Should a household admin be able to hide the technical references entirely? Proposed: show them under a "Details" toggle.
3. Should custom packs be shareable as signed files between fleets (for MSPs)?
4. How long to keep `check_result_changes`? Proposed default: 400 days.

---

## 16. Implementation plan

Order follows the blocked-by links on GitHub. Issues in the same step can be done in parallel.

| Step | Issues | Milestone |
|---|---|---|
| 0 | Merge or close the open dependency PRs, starting with the Nuxt security update (#5) | — |
| 1 | [#62](https://github.com/OpenHATOS/mdm/issues/62) admin authentication; [#63](https://github.com/OpenHATOS/mdm/issues/63) check framework core types and `CheckProvider` | Foundations |
| 2 | [#64](https://github.com/OpenHATOS/mdm/issues/64) result storage, state and score; [#66](https://github.com/OpenHATOS/mdm/issues/66) port #18 to #21 to providers; [#81](https://github.com/OpenHATOS/mdm/issues/81) local results in `mdm` and `mdm-gui` | Foundations / Usability |
| 3 | [#65](https://github.com/OpenHATOS/mdm/issues/65) pack and policy assignment; [#67](https://github.com/OpenHATOS/mdm/issues/67) enforcement guardrails | Foundations |
| 4 | Retrofit and merge providers: [#23](https://github.com/OpenHATOS/mdm/issues/23) (reference), [#22](https://github.com/OpenHATOS/mdm/issues/22), [#24](https://github.com/OpenHATOS/mdm/issues/24), [#27](https://github.com/OpenHATOS/mdm/issues/27), [#31](https://github.com/OpenHATOS/mdm/issues/31), [#25](https://github.com/OpenHATOS/mdm/issues/25), [#28](https://github.com/OpenHATOS/mdm/issues/28), [#29](https://github.com/OpenHATOS/mdm/issues/29), [#30](https://github.com/OpenHATOS/mdm/issues/30); new checks [#69](https://github.com/OpenHATOS/mdm/issues/69) to [#75](https://github.com/OpenHATOS/mdm/issues/75) | Phase 3 / Phase 4 / Check Packs |
| 5 | [#68](https://github.com/OpenHATOS/mdm/issues/68) built-in packs | Check Packs |
| 6 | [#76](https://github.com/OpenHATOS/mdm/issues/76) exceptions; [#77](https://github.com/OpenHATOS/mdm/issues/77) alerts; [#78](https://github.com/OpenHATOS/mdm/issues/78) reports; [#79](https://github.com/OpenHATOS/mdm/issues/79) single-host deployment; [#80](https://github.com/OpenHATOS/mdm/issues/80) easy enrollment; [#82](https://github.com/OpenHATOS/mdm/issues/82) docs | Usability |
| 7 | [#33](https://github.com/OpenHATOS/mdm/issues/33) groups, rings and audit; [#32](https://github.com/OpenHATOS/mdm/issues/32) remote commands; then the [RFC-0001](RFC-0001-Private-Access-Mesh-MagicDNS-TLS) mesh ([#34](https://github.com/OpenHATOS/mdm/issues/34) to [#40](https://github.com/OpenHATOS/mdm/issues/40)), whose posture predicates now use check results | Phase 5 / Phase 6 |
