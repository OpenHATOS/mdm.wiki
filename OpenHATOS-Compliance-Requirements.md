# OpenHATOS Compliance Requirements

> Report section. ← [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity) · Hub: [Compliance Overview](Compliance-Overview) · Sources: [Compliance Sources](Compliance-Sources)

This page turns the research into product requirements for OpenHATOS.

**Priority levels**
- **P0**: required before OpenHATOS can credibly be offered for DoD or NIST-regulated use.
- **P1**: high value.
- **P2**: later or strategic.

These are recommendations, not legal obligations. Items marked **[decision]** need a maintainer decision.

## A. Compliance content, scanning and reporting

| # | Requirement | Pri | Basis |
|---|---|---|---|
| A1 | Build a **rule library modeled on mSCP**. Each rule has its own file with `check`, `result`, `fix` and `rollback`. It also carries organization-defined values (ODVs) with separate values per benchmark (`stig`, `cis`, `moderate`), a min/max Fedora version, a DISA severity, and references to CCE, CCI, SRG, STIG ID, 800-53r5, 800-171r2/r3 and CSF 2.0. | P0 | [800-219r1](Ref-NIST-SP-800-219r1) §3.2; [800-70r5](Ref-NIST-SP-800-70r5) pp. 8, 10, 41 |
| A2 | Evaluate SCAP content on the agent: run `oscap xccdf eval --results-arf` against the Fedora `scap-security-guide` data stream plus a tailoring file, and record the SSG version with the result. | P0 | [Tooling](Checklists-SCAP-OSCAL-and-Tooling) §5; RA-5(b) |
| A3 | Keep the full set of DISA identifiers on every finding (V, SV-rev, STIG ID, SRG ID, CAT, CCI) and map each to 800-53r5 through a versioned CCI table. Show roll-ups by CAT and by control family. | P0 | [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) §3 |
| A4 | Export results as **CKLB** (STIG Viewer 3), **CKL**, **XCCDF 1.2 and ARF 1.1**, and optionally OHDF. | P0 | [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) §4 |
| A5 | **Handle the Fedora gap explicitly.** Ship profiles mapped to the GPOS SRG and an *RHEL-10-STIG-derived* profile, and never claim "STIG compliant". Also support RHEL 9/10 clients. **[decision]** | P0 | [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) §6 |
| A6 | Treat **exemptions and deviations** as first-class records. Each one has a reason, an approver (AO), an expiry, a scope (device or group) and a compensating control. Report them separately from failures. | P0 | CM-6c; [800-70r5](Ref-NIST-SP-800-70r5) pp. 7–10; [IR 8476](Ref-NIST-IR-8476) |
| A7 | Do **continuous verification**: on a schedule, on events, and after updates. Report drift in near real time. | P0 | CA-7(6), CM-6(1), SI-6; [IR 8432](Ref-NIST-IR-8432) p. 20 |
| A8 | Offer several profiles: Moderate, CIS, OSPP and STIG-derived. Treat the STIG-derived profile as a "high-water mark", not the default. | P1 | [800-70r5](Ref-NIST-SP-800-70r5) p. 9 |
| A9 | Track DISA's quarterly releases. Pin benchmark versions and show a diff when a rule revision (`SV-…rN`) changes. | P1 | [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) §4 |
| A10 | Generate Kickstart `%addon org_fedora_oscap` or `--fix-type kickstart` content for hardening enrollment images at install time. | P2 | [Tooling](Checklists-SCAP-OSCAL-and-Tooling) §5 |
| A11 | Run every scan and remediation **only in QEMU/KVM VMs** (`just e2e-qemu`, `oscap-ssh`). Parsers are tested with fixtures. | P0 | AGENTS.md; [800-70r5](Ref-NIST-SP-800-70r5) pp. 19–20 |

## B. Control mapping and OSCAL

| # | Requirement | Pri | Basis |
|---|---|---|---|
| B1 | Load the SP 800-53 **5.2.0**, 800-171r3 and 800-172r3 catalogs from OSCAL or CPRT, and store the catalog version with every mapping. | P0 | [NIST RM](NIST-Risk-Management-and-Controls) §2 |
| B2 | Give each policy type typed **ODP** variables, for example the SI-2 time frame and the AC-11 timeout, so one tailored profile drives both enforcement and assessment. | P0 | 800-53 §2.2; 800-171r3 App. D |
| B3 | Emit **OSCAL v1.2.x**: a component definition (agent and server), an SSP fragment, assessment results for each run, POA&M entries for open findings, and optionally a mapping. Validate in CI and round-trip through compliance-trestle in a container. | P1 | [Tooling](Checklists-SCAP-OSCAL-and-Tooling) §4 |
| B4 | Let users select a baseline (800-53B Low, Moderate, High or Privacy; the CUI overlay; 172r3) and show coverage gaps. | P1 | [NIST RM](NIST-Risk-Management-and-Controls) |
| B5 | Provide a **CMMC Level 2 (800-171r2)** mapping now and a Rev. 3 mapping alongside it. | P1 | [CMMC](CMMC-DFARS-and-FedRAMP) §2 |

## C. Identity, PKI and cryptography

| # | Requirement | Pri | Basis |
|---|---|---|---|
| C1 | Keep **TPM-resident device keys** and mTLS. Pin the MDM CA in the agent. Validate the chain and check revocation, with an offline cache. | P0 | IA-3(1), IA-5(2), SC-28(3), SC-17; [1800-16](Ref-NIST-SP-1800-16) p. 52 |
| C2 | Add **TPM attestation** (quote plus event log, checked against known-good values) as a posture input, and gate certificate renewal and mesh admission on it. | P1 | IA-3(4); [1800-19](Ref-NIST-SP-1800-19); ZT 2.2.1 |
| C3 | Apply the certificate lifecycle policy: validity ≤ 1 year (or 80% renewal for short-lived certificates), alerts at 90/60/30 days, bulk reissue by issuer or algorithm within 2 days, approved revocation, and chain-of-custody logs. | P0 | [1800-16](Ref-NIST-SP-1800-16) §5.1 |
| C4 | Provide an opt-in **FIPS 140-3 build** using rustls with the aws-lc-rs FIPS provider and a documented CMVP certificate. Claim 140-3 only. **[decision: pure-Rust rule]** | P0 for DoD | SC-13, 3.13.11; [Crypto](Cryptography-PKI-and-Device-Identity) §1 |
| C5 | Report the endpoint's FIPS mode and crypto policy as posture. | P0 | RHEL STIG CAT I FIPS rule |
| C6 | Flag **WireGuard as non-FIPS** in strict profiles. Offer IPsec/IKEv2 as an alternative, or require a recorded risk acceptance. **[decision]** | P0 for DoD | [Crypto](Cryptography-PKI-and-Device-Identity) §2 |
| C7 | Support **CAC/PIV and DoD PKI** for admin login (X.509 client certificates, OCSP/CRL, EDIPI mapping) and SAML/OIDC federation. | P1 | DoDI 8520.02/.03; IA-2(12); 800-63-4 |
| C8 | Support enrollment from an **external CA** (EST, SCEP or ACME), such as the DoD NPE PKI. | P1 | ZT 2.1.2, 2.3.6 |
| C9 | **PQC readiness**: a crypto inventory posture item, hybrid ML-KEM TLS, ML-DSA or dual signatures for policy bundles and updates, and documented TPM limits. | P1 | IR 8547; [800-238](Ref-NIST-SP-800-238) |
| C10 | Store **LUKS2 escrow** keys encrypted with an HSM- or KMS-held KEK. Require four-eyes approval to retrieve one, write a tamper-evident audit record for every read, rotate the key after disclosure, and destroy it at retirement. | P0 | SC-12(1), SC-28, AC-3(2), AU-9, MP-6; [1800-19](Ref-NIST-SP-1800-19) |

## D. Endpoint policy coverage (the settings STIGs check most)

| # | Requirement | Controls |
|---|---|---|
| D1 | GDM and console DoD Notice and Consent banner | AC-8 |
| D2 | GNOME idle lock, locked via dconf | AC-11, AC-11(1), AC-12 |
| D3 | faillock and pwquality | AC-7, IA-5(1) |
| D4 | Smart-card (PIV/CAC) login through sssd and authselect | IA-2(1)/(2)/(12) |
| D5 | auditd rules, remote log forwarding, and chrony to an authoritative time source | AU-2/3/12, AU-4(1), AU-8(1) |
| D6 | SELinux enforcing; host firewall; services disabled | AC-3, SC-7(12), CM-7 |
| D7 | USBGuard / removable-media policy | MP-7; [OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2) MP 1.7–1.8 |
| D8 | RPM and Flatpak allowlist and blocklist; signature enforcement; Flatpak remote policy | CM-7(4)/(5), CM-11, CM-14, SI-7(15) |
| D9 | dnf5 and fwupd remediation SLAs; root-cause records for failed updates; reboot deferral | SI-2, **SI-2(07)**, SI-2(3)/(5); [IR 8476](Ref-NIST-IR-8476) |
| D10 | Secure Boot, HSI and firmware version posture | SI-7(9)/(10); SP 800-193 |
| D11 | Wi-Fi profiles (WPA2/3-Enterprise, EAP-TLS); dual-connection policy; users cannot re-enable radios | AC-18(1)/(3)/(4), AC-4, SC-7; [800-153](Ref-NIST-SP-800-153) |
| D12 | Full-disk encryption verified; TPM-sealed keyslot | SC-28(1)/(3) |

## E. Server (`mdm-api`) hardening

| # | Requirement | Pri | Basis |
|---|---|---|---|
| E1 | Self-assess against the **ASD STIG V6R4** and keep the CKLB in the repo: banner, session timeout and limits, lockout, RBAC with separation of duties, input validation, RFC 9457 errors with no internals. | P1 | [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) §5; SI-10, SI-11 |
| E2 | Audit log: identity, event, UTC time, source, outcome and object for every admin and policy action. Make it tamper-evident, export it to a SIEM, and alert on audit failure. | P0 | AU-2/3/8/9/12; ZT 2.7.2; [1800-16](Ref-NIST-SP-1800-16) §5.1.16 |
| E3 | **Two-person approval** for policy changes, key retrieval, wipe, mass revocation and CA trust changes. | P1 | AC-3(2), AC-5; [1800-19](Ref-NIST-SP-1800-19); [OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2) |
| E4 | Helm defaults aligned with the **Kubernetes STIG V2R5**, **Container Platform SRG V2R3** and **Crunchy Postgres STIG**: non-root, read-only rootfs, all capabilities dropped, seccomp, NetworkPolicies, no SA token, TLS-only Postgres, pgaudit, SCRAM or certificate authentication. | P1 | [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) §5 |
| E5 | Container images that can enter Iron Bank: UBI or hardened base, signed, SBOM, no critical CVEs. | P2 | Container Hardening Guide v1.2 |
| E6 | Document ports, protocols and services for PPSM. | P1 | DoDI 8551.01 |
| E7 | Provide a **device compliance API** for ZT policy engines and IdPs. | P1 | ZT 2.5.1, **2.6.1**, 2.2.1; SP 800-207 |

## F. Deployment modes and authorization

| # | Requirement | Pri | Basis |
|---|---|---|---|
| F1 | **OT / maintenance-window mode**: no automatic reboot, report-only enforcement, staged test rings, operator-approved windows, and drift alerts without automatic remediation. | P1 | [OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2) p. 1, SI 1.6, PR.IP |
| F2 | **Air-gapped operation**: local dnf, Flatpak and LVFS mirrors; signed import bundles; last-known-good enforcement while offline. | P1 | [OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2) §1.8, SC-24 |
| F3 | Customer RMF/CSRMC kit: 800-53 implementation statement, CNSSI 1253 notes, SBOM, vulnerability disclosure policy, patch SLAs and an OSCAL component definition. | P1 | [DoD Policy](DoD-Policy-RMF-and-Zero-Trust) §1 |
| F4 | Secure development of the project itself: SSDF v1.1 (and track v1.2), signed releases, SBOM, provenance, `cargo deny`, and a C-SCRM statement. | P1 | SA-10, SA-11, SR-4; SP 800-218/161 |
| F5 | Consider a **NIAP evaluation** (PP-Module for MDM Agent + GPOS PP; MDM PP) for NSS or CSfC use. **[decision, strategic]** | P2 | CNSSP 11; [DoD Policy](DoD-Policy-RMF-and-Zero-Trust) §2 |
| F6 | For a hosted SaaS: FedRAMP Moderate or equivalent for DIB CUI, and IL4/IL5 for DoD. Prefer customer-hosted Mission Owner deployment. | P2 | [CMMC, DFARS and FedRAMP](CMMC-DFARS-and-FedRAMP) §3 |
| F7 | Optionally submit a "Fedora Workstation – OpenHATOS baseline" to the NCP. | P2 | [800-70r5](Ref-NIST-SP-800-70r5) §5, App. A–B |

## Open decisions for maintainers

1. **FIPS versus pure-Rust TLS (C4).** Allow an opt-in `fips` feature that links aws-lc (C) through rustls?
2. **Fedora STIG posture (A5).** Use a GPOS-SRG mapping, an RHEL-10-STIG-derived profile, RHEL client support, or all three?
3. **WireGuard in FIPS profiles (C6).** Build IPsec as an alternative, or document a risk acceptance?
4. **NIAP (F5).** Pursue certification for NSS and CSfC use?
