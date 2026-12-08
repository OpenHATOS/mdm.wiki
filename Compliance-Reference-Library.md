# Compliance Reference Library

This page indexes the source documents behind the OpenHATOS compliance research on U.S. DoD (now also called Department of War, DoW) and NIST requirements.

- Each PDF is stored unchanged in this wiki's git repository, under `compliance/pdfs/`, so the project keeps a stable copy.
- Each entry links to a summary page with the bibliographic data, page-cited key points and the relevance to OpenHATOS.
- The analysis built on these documents starts at the [Compliance Overview](Compliance-Overview).

> All documents are U.S. Government works that are publicly released. The NIST publications are not subject to copyright in the United States (see the "Authority" page of each). The DoW OT SRG is marked "Cleared for Open Publication". The copies were downloaded on 2026-12-08. The canonical URL is listed for each document; always check it for newer revisions.

## Controls, checklists and secure configuration

| Document | Date | Description | Summary | PDF |
|---|---|---|---|---|
| **NIST SP 800-53 Rev. 5**: Security and Privacy Controls for Information Systems and Organizations | Sep 2020 (upd. Dec 2020); current release 5.2.0 | The federal control catalog: 20 families, base controls, enhancements and organization-defined parameters. DoD applies it through RMF and CNSSI 1253, and every DISA STIG rule traces back to it through CCIs. CM-6 names STIGs as "common secure configurations". This catalog is the common key for all OpenHATOS compliance mappings. | [Summary](Ref-NIST-SP-800-53r5) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-53r5.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.800-53r5) |
| **NIST SP 800-70 Rev. 5**: National Checklist Program for IT Products | May 2026 | Defines the National Checklist Program (NCP), which counts STIGs as checklists. It gives guidance for checklist users and developers. Rev. 5 adds a "catalog of controls" (rules-library) approach, CCE IDs on every setting, continuous posture feeds, and a CSF 2.0 → 800-53 → CCE → check traceability chain. It retires USGCB and calls military checklists a "high-water mark". | [Summary](Ref-NIST-SP-800-70r5) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-70r5.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.800-70r5) |
| **NIST SP 800-219 Rev. 1**: Automated Secure Configuration Guidance from the macOS Security Compliance Project (mSCP) | Jul 2023 | NIST's reference design for machine-readable hardening content. It has YAML rules with check, fix and organization-defined values, and each rule maps to 800-53, 800-171, the DISA STIG (SRG and CCI), CIS and CCE. Generators produce guides, profiles, compliance scripts with exemptions, and SCAP. It is the closest template for an OpenHATOS Fedora rule library. | [Summary](Ref-NIST-SP-800-219r1) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-219r1.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.800-219r1) |
| **DoW Control Systems/OT Security Requirements Guide, Version 2** | Feb 2026 (cleared Apr 2026) | The Department of War umbrella SRG for all OT and ICS, including SCADA, facility systems, medical and weapon systems. It is written by the RMF TAG, not DISA. It contains a CSF 1.1 profile rated against five mission objectives (availability, integrity and safety first) and tables mapping FIPS 200 and SP 800-82-derived requirements to 800-53. It has no CCIs or check text. It is relevant when OpenHATOS manages Linux engineering workstations or HMIs. | [Summary](Ref-DoW-Control-Systems-OT-SRG-V2) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/DoW_Control_Systems_OT_SRG_V2.pdf) · [canonical](https://dl.dod.cyber.mil/wp-content/uploads/external/pdf/U_Control%20Systems_OT_V2_SRG.pdf) |

## Identity, certificates, networks and platform trust

| Document | Date | Description | Summary | PDF |
|---|---|---|---|---|
| **NIST SP 1800-16**: Securing Web Transactions: TLS Server Certificate Management | Jun 2020 | An NCCoE practice guide (432 pp.) for managing TLS certificates and keys at scale. It covers expiry outages, impersonation and crypto-agility. It sets a 20-policy template: inventory, approved CAs, ≤1-year validity, renewal at 80% of lifetime, the ability to replace all certificates in 2 days, and chain-of-custody logging. It maps to 800-53 and CSF. It shapes the OpenHATOS internal CA, device certificate lifecycle and `mdm-api` TLS. | [Summary](Ref-NIST-SP-1800-16) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.1800-16.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.1800-16) |
| **NIST SP 1800-19**: Trusted Cloud: Security Practice Guide for VMware Hybrid Cloud IaaS | Apr 2022 | An NCCoE guide to trusted compute pools built on hardware roots of trust (TPM plus measured launch). Its topics are attestation against known-good values, key release only to attested and tagged hosts, HSM-backed keys controlled by the organization, four-eyes admin approval, and STIG-based configuration compliance. It is the server-side model for TPM attestation-gated device posture. | [Summary](Ref-NIST-SP-1800-19) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.1800-19.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.1800-19) |
| **NIST SP 800-153**: Guidelines for Securing Wireless Local Area Networks (WLANs) | Feb 2012 | Short guidance on WLAN client and AP security. It covers standardized, centrally managed client configuration, a dual-connection policy (no bridging, users cannot re-enable disabled radios), continuous WLAN monitoring and periodic assessments, and it maps to 800-53 (AC-18, IA-3). It drives the OpenHATOS Wi-Fi and network policy features. | [Summary](Ref-NIST-SP-800-153) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-153.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.800-153) |

## Sector studies: HPC and genomics

| Document | Date | Description | Summary | PDF |
|---|---|---|---|---|
| **NIST SP 800-223**: High-Performance Computing Security: Architecture, Threat Analysis, and Security Posture | Feb 2024 | A four-zone HPC reference architecture (access, management, compute, storage) with threat analysis and posture guidance. Of general value: the strict posture for the management and configuration-management plane, firmware and critical-file validation, and the observation that STIGs target servers and desktops (TOSS 4 STIG). | [Summary](Ref-NIST-SP-800-223) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-223.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.800-223) |
| **NIST IR 8476**: 3rd High-Performance Computing Security Workshop: Joint NIST-NSF Workshop Report | Sep 2023 | Workshop findings. It lists the SP 800-53 controls that practitioners find hardest on large Linux fleets (SI-2, SI-3, SI-7, CM-7, RA-5, AU-2/6), each with a compensating approach. It asks for tailorable STIGs and an HPC overlay with organization-defined values. It is useful wording for compensating controls in compliance reports. | [Summary](Ref-NIST-IR-8476) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.IR.8476.pdf) · [canonical](https://doi.org/10.6028/NIST.IR.8476) |
| **NIST IR 8432**: Cybersecurity of Genomic Data | Dec 2023 | An NCCoE study of the security and privacy risks of genomic data. It surveys the RMF, CSF, Privacy Framework, zero trust, STIGs and SBOMs, and proposes Profiles, MUD micro-segmentation and STIG-style hardening for sequencers and pipelines. It is relevant to OpenHATOS for sensitive research workstations and for device reset and credential removal at decommissioning. | [Summary](Ref-NIST-IR-8432) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.IR.8432.pdf) · [canonical](https://doi.org/10.6028/NIST.IR.8432) |

## NIST program annual reports (background)

| Document | Date | Description | Summary | PDF |
|---|---|---|---|---|
| **NIST SP 800-238**: Fiscal Year 2025 Annual Report for NIST Cybersecurity and Privacy Program | May 2026 | Program highlights for FY2025: SP 800-53/53A Release 5.2.0 for software updates and patches (EO 14306), the PQC timeline (deprecate after 2030, disallow by 2035), about 216 new NCP checklists, SP 800-63-4, OSCAL tooling (CAPORDINO), and the 800-172 updates. It sets no requirements but gives a current snapshot. | [Summary](Ref-NIST-SP-800-238) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-238.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.800-238) |
| **NIST SP 800-203**: 2017 Annual Report, NIST/ITL Cybersecurity Program | Jul 2018 | A historical snapshot of FY2017: the 800-53r5 drafts, the start of the PQC competition, CMVP/CAVP, SCAP 1.2 and the SCAP Validation Program, NVD, NCP Tiers I–IV, and the draft SP 800-193. It is background only and not a requirement source. | [Summary](Ref-NIST-SP-800-203) | [PDF](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-203.pdf) · [canonical](https://doi.org/10.6028/NIST.SP.800-203) |

## Key documents that are not stored here

The research also relies on these sources. They are linked, not copied, because they are online catalogs, change every quarter, or were not on the requested list:
- DISA STIGs and SRGs: GPOS SRG, RHEL 9 and 10 STIGs, Kubernetes, Container Platform, PostgreSQL and ASD STIGs.
- CNSSI 1253, DoDI 8500.01, DoDI 8510.01.
- NIST SP 800-53B, 800-171r3, 800-172r3, CSF 2.0, SCAP 1.4 (SP 800-126r4), OSCAL, FIPS 140-3, FIPS 203–205 and IR 8547.
- 32 CFR Part 170 (CMMC).

They are listed with URLs on [Compliance Sources](Compliance-Sources).

## Integrity

SHA-256 prefixes of the stored copies:

| File | SHA-256 (first 16 hex) |
|---|---|
| `DoW_Control_Systems_OT_SRG_V2.pdf` | `2e7fc05c8a2a49ee` |
| `NIST.IR.8432.pdf` | `17ac87622e79bb00` |
| `NIST.IR.8476.pdf` | `3492d42356a58823` |
| `NIST.SP.1800-16.pdf` | `6c2584b7f94634e7` |
| `NIST.SP.1800-19.pdf` | `5c5d78c5405860b1` |
| `NIST.SP.800-153.pdf` | `6e8d44de32789ecb` |
| `NIST.SP.800-203.pdf` | `08175adcd5a5da5e` |
| `NIST.SP.800-219r1.pdf` | `4ec71f33946f59c7` |
| `NIST.SP.800-223.pdf` | `ccc9f0d80145c1e3` |
| `NIST.SP.800-238.pdf` | `776192cc06144c3b` |
| `NIST.SP.800-53r5.pdf` | `fc63bcd61715d018` |
| `NIST.SP.800-70r5.pdf` | `3d9bfac71bc75050` |
