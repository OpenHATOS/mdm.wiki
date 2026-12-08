# DISA STIGs and SRGs

> Report section. ← [Compliance Overview](Compliance-Overview) · Next: [DoD Policy, RMF and Zero Trust](DoD-Policy-RMF-and-Zero-Trust) · Sources: [Compliance Sources](Compliance-Sources)

Research date: 2026-12-08. Since 2026, cyber.mil has been a JavaScript-only site, and some of its pages redirect automated clients to a DoD login. Facts marked *(mirror)* were confirmed on NIST NCP, stigviewer.com or cyber.trackr.live and not on cyber.mil itself. Direct file links on `dl.dod.cyber.mil` still work.

## 1. What STIGs and SRGs are

- A **Security Requirements Guide (SRG)** covers a whole technology class, for example "General Purpose Operating System" or "Container Platform". Its requirements come from NIST SP 800-53 by way of CCIs. A **STIG** (Security Technical Implementation Guide) applies one SRG to one product and adds concrete *Check* and *Fix* text. Source: MITRE Vulcan summary of the DISA Vendor STIG Process Guide, https://vulcan.mitre.org/disa-process/vendor-stig-process-guide.
- If no STIG exists for a product, the matching SRG applies. Example from the Kubernetes STIG: "use the specific vendor STIG or technology Security Requirements Guide (SRG)", https://ncp.nist.gov/checklist/996.
- NIST counts a STIG as a "security configuration checklist" ([SP 800-70r5](Ref-NIST-SP-800-70r5), p. 4 fn. 1). SP 800-53 **CM-6** names STIGs as "common secure configurations" ([SP 800-53r5](Ref-NIST-SP-800-53r5), p. 104). This is how STIG compliance comes into scope for federal and DoD systems.
- Sunset products are listed at https://public.cyber.mil/stigs/sunset/. These are STIGs and SRGs that DISA no longer maintains.

## 2. How STIGs are produced

- Some STIGs are written by DISA. Others are written by vendors under the **Vendor STIG Process Guide V4R3 (8 Apr 2025)**, which has these stages:
  1. An intent form.
  2. A planning meeting.
  3. Development in stages: Stage 1 delivers 10 sample requirements in 2 weeks, and Stages 2–4 follow at 30, 60 and 90 days.
  4. DISA validation, including product testing.
  5. A decision brief to the DISA Authorizing Official.
- For best-practice settings that have no SRG requirement, vendors use **CCI-000366**.
- Sources: https://public.cyber.mil/stigs/vendor-process/ and https://vulcan.mitre.org/disa-process/vendor-stig-process-guide.
- Example: Crunchy Data wrote the PostgreSQL STIG together with DISA, https://crunchydata.com/blog/crunchy-data-postgresql-16-security-technical-implementation-guide-released-by-disa.
- **MITRE Vulcan** (https://vulcan.mitre.org/) is an open-source tool for writing STIG-ready content from an SRG. It is the path to take if OpenHATOS ever wants its own vendor STIG.

## 3. Identifiers, severity and CCIs

| Identifier | Form | Notes |
|---|---|---|
| Vulnerability (Group) ID | `V-######` | e.g. V-282965 (RHEL 10) |
| Rule ID | `SV-######r######_rule` | The `r` suffix is the rule revision. It changes when the rule text changes. |
| STIG ID | `RHEL-09-######`, `UBTU-24-######` | Specific to the product |
| SRG ID | `SRG-OS-000029-GPOS-00010` | Requirement at the technology-class level |
| CCI | `CCI-######` | Links to a NIST SP 800-53 control or part of one |
| Version | `VnRm` | A new **Version** is a major rewrite and changes IDs. A **Release** is maintenance. |

**Severity** is given as a category:
- **CAT I** (high): if exploited, leads directly and immediately to loss of confidentiality, integrity or availability.
- **CAT II** (medium): has the potential to lead to such a loss.
- **CAT III** (low): degrades the measures that protect against such a loss.

**CCI (Control Correlation Identifier).** A CCI breaks an 800-53 control into one measurable statement. This lets STIG results roll up to 800-53 for RMF. DISA publishes the CCI list (`U_CCI_List.xml`) at https://public.cyber.mil/stigs/cci/. That page now requires login for automated clients. The mSCP rule example in [SP 800-219r1](Ref-NIST-SP-800-219r1) shows the full chain:

`CCE-91074-5 → CCI-000057 → SRG-OS-000029-GPOS-00010 → APPL-12-000004 → AC-11`

## 4. Formats, tools and release cadence

- **XCCDF**: each STIG is published as a "Manual" XCCDF 1.1.4 benchmark. Some STIGs also ship automated **SCAP benchmarks**. Sources: https://ncp.nist.gov/checklist/996 and https://dl.dod.cyber.mil/wp-content/uploads/July-2025-STIGs-to-Be-Released.pdf.
- **SCAP 1.4** (SP 800-126r4, final June 2026) is current. NIST calls it the "final release". See [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling).
- **STIG Viewer 3.x** uses the JSON **.cklb** checklist format. STIG Viewer 2 used XML **.ckl**. User guide: https://dl.dod.cyber.mil/wp-content/uploads/stigs/pdf/U_STIG_Viewer_3-x_User_Guide_V1R7.pdf.
- **SCAP Compliance Checker (SCC)** is made by NIWC Atlantic, https://www.niwcatlantic.navy.mil/scap. Version 5.11 or later is needed for SCAP 1.4. NIWC also publishes SCAP 1.4 benchmarks at https://github.com/niwc-atlantic/scap-content-library.
- **Evaluate-STIG** is a DoD PowerShell scanner that writes CKL/CKLB. It is distributed on cyber.mil.
- **Release cadence**: quarterly maintenance releases, for example the July 2025 release (https://dl.dod.cyber.mil/wp-content/uploads/July-2025-STIGs-to-Be-Released.pdf), plus out-of-cycle releases.
- **Downloads**: https://public.cyber.mil/stigs/downloads/. NIST NCP mirrors STIGs with revision history at https://ncp.nist.gov/repository.

## 5. STIGs and SRGs that apply to OpenHATOS

| Area | Document | Latest found | Source |
|---|---|---|---|
| Endpoint OS (generic) | **General Purpose OS (GPOS) SRG** | V3R3, 22 Sep 2025 *(mirror)* | https://www.stigviewer.com/stigs/general_purpose_operating_system_security_requirements_guide/versions |
| RHEL 9 | **RHEL 9 STIG** | v2r10 (targeted by ComplianceAsCode 0.1.83) | https://access.redhat.com/compliance/disa-stig · https://ncp.nist.gov/checklist/1072 |
| RHEL 10 | **RHEL 10 STIG** | V1R2/V1R3 (first published early 2026) | https://ncp.nist.gov/checklist/1328 · https://www.redhat.com/en/blog/red-hat-enterprise-linux-10-stig-automation-now-matches-disa-stig-v1r2 |
| **Fedora** | **No DISA STIG exists** | — | See §6 |
| Ubuntu 24.04 | Canonical Ubuntu 24.04 LTS STIG | V1R4, 5 Jan 2026 | https://ncp.nist.gov/checklist/1274 |
| MDM server | NIAP **MDM PP v4.0** + **DoD Annex for MDM PP Server V1R3** (7 May 2020); replaces the 2013 MDM SRG | V1R3 | https://dl.dod.cyber.mil/wp-content/uploads/stigs/pdf/U_DoD_Annex_for_MDM_PP_Server_V4-0_V1R3.pdf |
| Mobility policy | Mobile Device Policy STIG | V2R6 *(mirror)* | https://cyber.trackr.live/stig/Mobile_Device_Policy/2/6 |
| `mdm-api` application | **Application Security and Development (ASD) STIG** | V6R4 (~Sep 2025) | https://ncp.nist.gov/checklist/1029 |
| App server and web | Application Server SRG, Web Server SRG | version not confirmed | https://public.cyber.mil/stigs/downloads/ |
| Database | **Crunchy Data Postgres 16 STIG** (covers PG 13–16) | V1R3 | https://ncp.nist.gov/checklist/1246 · https://www.crunchydata.com/solutions/postgres-stig |
| Cluster | **Kubernetes STIG** | V2R5, 5 Jan 2026 | https://ncp.nist.gov/checklist/996 |
| Containers | **Container Platform SRG** | V2R3 (Jul 2025) | https://dl.dod.cyber.mil/wp-content/uploads/July-2025-STIGs-to-Be-Released.pdf |
| Images | DevSecOps Enterprise **Container Hardening Guide** v1.2; Iron Bank | v1.2 (Aug 2022) | https://dl.dod.cyber.mil/wp-content/uploads/devsecops/pdf/Final_DevSecOps_Enterprise_Container_Hardening_Guide_1.2.pdf |
| Cloud | Cloud Computing SRG is **retired**, replaced by the **Cloud Service Provider SRG** (V1R3) and the **Mission Owner SRG** | V1R3 (Jul 2025) | https://public.cyber.mil/dccs/ |
| VPN | VPN SRG (WireGuard is not FIPS-approved) | not confirmed | see [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity) |
| Wireless | Wireless STIGs / WLAN SRG | not confirmed | see [SP 800-153](Ref-NIST-SP-800-153) |
| OT / ICS | **DoW Control Systems/OT SRG V2** (Feb 2026) | V2 | [Summary](Ref-DoW-Control-Systems-OT-SRG-V2) |

MITRE SAF publishes InSpec baselines that check many of these STIGs, for example `mitre/redhat-enterprise-linux-10-stig-baseline` (https://saf.mitre.org/).

## 6. The Fedora gap

- **DISA publishes no STIG for Fedora.** STIGs exist for RHEL, Ubuntu, AlmaLinux 9, Oracle Linux and SLES.
- **ComplianceAsCode has no Fedora `stig` profile.** Its Fedora profiles in v0.1.83 (27 Nov 2026) are `cis`, `cis_server_l1`, `cis_workstation_l1/l2` (draft), `cusp_fedora`, `ospp`, `pci-dss` (v3.2.1), `standard` and `default`. RHEL 10 has `stig`, `stig_gui`, `cui` and `cui_enhanced`. Source: https://github.com/ComplianceAsCode/content/tree/master/products/fedora.
- **Recommended position for OpenHATOS:**
  1. Assess Fedora endpoints against the **GPOS SRG** directly. Also offer a profile **derived from the RHEL 10 STIG** and label it clearly: "RHEL-10-STIG-derived, not DISA-approved".
  2. Never claim "STIG compliant" for Fedora. Say "maps to" instead.
  3. Support RHEL 9 and 10 (and possibly Ubuntu 24.04) clients, so DoD customers can run an OS that DISA has approved.
  4. Record the deviation and residual risk in the customer's RMF package.
- [SP 800-70r5](Ref-NIST-SP-800-70r5) calls military checklists a "high-water mark" and warns that "wholesale adoption ... may lead to unintended consequences" (p. 9). The STIG-derived profile should therefore be one profile among several (Moderate, CIS, OSPP), not the default.
- HPC sites have the same problem. The TOSS 4 STIG was built from the RHEL 8 STIG with DISA ([SP 800-223](Ref-NIST-SP-800-223), p. 18; [IR 8476](Ref-NIST-IR-8476), p. 8). Practitioners asked for STIGs that are not "all-or-nothing" and that accept site-chosen values (IR 8476, pp. 15–16).

## 7. What this means for the product

See [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements) §A. In summary, the product needs:
- **XCCDF/ARF results and CKLB/CKL export**;
- full DISA identifiers on every finding (V, SV, STIG ID, SRG ID, CAT, CCI), mapped to 800-53 Rev. 5;
- content updates on the quarterly release schedule;
- server-side STIG defaults for the Kubernetes, Container Platform and PostgreSQL STIGs in the Helm chart.
