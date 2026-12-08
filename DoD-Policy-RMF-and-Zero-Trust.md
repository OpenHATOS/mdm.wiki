# DoD Policy, RMF and Zero Trust

> Report section. ← [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) · Next: [CMMC, DFARS and FedRAMP](CMMC-DFARS-and-FedRAMP) · Hub: [Compliance Overview](Compliance-Overview)

Research date: 2026-12-08.
- **Access to sources.** dodcio.defense.gov, esd.whs.mil, nsa.gov and media.defense.gov block automated fetches (HTTP 403). The URLs below are the official ones. Some details were confirmed only through search results or secondary sources, and those are marked *(secondary)*.
- **Naming.** Since September 2025 the department also uses the name "**Department of War (DoW)**". Newer documents refer to "DoWI 8510.01" and similar ([OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2), p. 2).

## 1. Core issuances

| Issuance | Status | Summary | URL |
|---|---|---|---|
| **DoDI 8500.01** *Cybersecurity* | 14 Mar 2014, Change 1 on 7 Oct 2019 | DoD cybersecurity policy. Requires all DoD systems to be categorized under CNSSI 1253 and to use SP 800-53 controls, whether or not they are NSS ([OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2), p. 186). | https://www.esd.whs.mil/Portals/54/Documents/DD/issuances/dodi/850001_2014.pdf |
| **DoDI 8510.01** *RMF for DoD Systems* | 19 Jul 2022; now listed as "DoWI 8510.01" | The DoD Risk Management Framework, covering ATO, IATT, ATO with conditions, DATO and type authorization. | https://www.esd.whs.mil/Portals/54/Documents/DD/issuances/dodi/851001p.PDF |
| **CSRMC** (Cybersecurity Risk Management Construct) | Announced 24 Sep 2025 | Presented as the successor to RMF. It has five phases (Design, Build, Test, Onboard, Operate) and ten tenets, including automation and continuous monitoring. **No reissued DoDI was found.** Treat RMF and eMASS as still in force. | https://dodcio.defense.gov/In-the-News/Article/4367432/department-of-war-announces-new-cybersecurity-risk-management-construct/ · https://breakingdefense.com/2025/09/dod-issues-replacement-for-risk-management-framework/ |
| **cATO** (continuous ATO) | DoD CIO evaluation criteria | Requires an existing ATO plus continuous monitoring, active cyber defense and a secure DevSecOps supply chain. | https://dodcio.defense.gov/Portals/0/Documents/Library/cATO-EvaluationCriteria.pdf |
| **CNSSI 1253** | Version current since about Mar 2022 *(uncertain)* | Categorization and control baselines and overlays for NSS. DoD uses it in place of SP 800-53B. | https://www.cnss.gov/CNSS/issuances/Instructions.cfm |
| **DoDI 8551.01** *PPSM* | 2014, Change 1 on 27 Jul 2017 | Every port and protocol must be registered against the PPSM Category Assurance List. | https://www.esd.whs.mil/Portals/54/Documents/DD/issuances/dodi/855101p.pdf |
| **DoDI 8520.02 / 8520.03** | PKI enabling; identity authentication | DoD PKI and CAC/PIV (or approved external PKI) for authenticating users and devices. | https://public.cyber.mil/pki-pke/ |
| **DoDD 8140.01 / DoDM 8140.03** | 2020 / 15 Feb 2023 | Cyber workforce qualification. Applies to the people who operate a deployment, not to the software. | https://csiac.dtic.mil/wp-content/uploads/2025/11/2025-11-04-csiac-dow-cybersecurity-policy-chart.pdf |
| **eMASS** | System of record | Holds RMF packages: controls, CCIs, STIG checklists (CKL/CKLB) and POA&Ms. | — |

The relationship between NIST and DoD is stated in [SP 800-53r5](Ref-NIST-SP-800-53r5) (p. 2, fn. 11): "[DODI 8510.01] provides guidance for the Department of Defense." The DoD-specific values for each control come from CNSSI 1253 overlays and DISA SRGs and STIGs.

## 2. NIAP, CNSSP 11 and CSfC

- **CNSSP 11** (28 Feb 2025) requires that COTS IT bought for **national security systems** be NIAP-validated or meet NIAP requirements. Source: DoD IG DODIG-2025-165, https://www.oversight.gov/sites/default/files/documents/reports/2025-09/DODIG-2025-165_Redacted_SECURE_0.pdf.
- **NIAP Protection Profiles relevant to OpenHATOS** (catalog at https://www.niap-ccevs.org/protectionprofiles):
  - **PP-Module for MDM Agent.** Its base PPs are MDM PP 4.0, MDF PP 3.3 and **GPOS PP 4.3**. This is the PP that fits a Linux MDM agent most closely: https://commoncriteria.github.io/mdm-agent/master/mdm-agent-release.html.
  - **PP for Mobile Device Management v4.0** (2019), with a v4.1 draft from Nov 2024: https://www.commoncriteriaportal.org/files/ppfiles/pp_mdm_v4.0.pdf and https://commoncriteria.github.io/mdm/mdm.html.
  - **PP for General Purpose OS v4.3**: https://www.commoncriteriaportal.org/files/ppfiles/PP_OS_4.3.pdf.
  - PP for Application Software v2.0, PP-Module for VPN Client v3.0, and the X.509 Functional Package. These are the 2026 CSfC selections *(secondary)*.
- **CSfC** (NSA Commercial Solutions for Classified) uses layers of NIAP-validated components. The **Mobile Access Capability Package v2.8.0** was published 27 Mar 2026: https://www.nsa.gov/Resources/Commercial-Solutions-for-Classified-Program/capability-packages.
- **Implication.** Without a NIAP evaluation, OpenHATOS can only be used on **non-NSS** DoD systems, and only if an authorizing official accepts the risk. A NIAP evaluation is a strategic decision for later. It needs an accredited lab and a sponsor.

## 3. DoD Zero Trust: the Device pillar

- The **DoD Zero Trust Strategy** (Nov 2022) and the **Capability Execution Roadmap v1.1** (22 Nov 2024) define **91 Target and 61 Advanced activities** across 7 pillars. Target level is required DoD-wide by the **end of FY2027**. Sources: https://dodcio.defense.gov/Portals/0/Documents/Library/ZT-ExecutionRoadmap-v1.1.pdf and the Reference Architecture v2.0 at [ZT Reference Architecture v2.0](https://dodcio.defense.gov/Portals/0/Documents/Library/%28U%29ZT_RA_v2.0%28U%29_Sep22.pdf).
- NSA published **Zero Trust Implementation Guidelines** in January 2026 (Primer, Discovery, Phase One and Phase Two), https://www.helpnetsecurity.com/2026/01/15/nsa-zero-trust-implementation-guidelines/.
- The Device pillar activity list below follows Microsoft's mapping of the DoD activities, https://learn.microsoft.com/en-us/security/zero-trust/dod-zero-trust-strategy-device. T = Target, A = Advanced.

| Activity | Level | OpenHATOS feature |
|---|---|---|
| 2.1.2 NPE/PKI, Device under Management | T | TPM-backed device X.509 identity and mTLS enrollment |
| 2.1.3 Enterprise IdP Pt1 (devices as NPEs) | T | Export device identity to the IdP |
| 2.2.1 Compliance-to-Connect (C2C) Pt1 | T | Posture-gated admission to the WireGuard mesh and network |
| 2.3.3 Application Control and File Integrity Monitoring | T | RPM and Flatpak allowlists; signature audit; integrity checks |
| 2.4.1 Deny Device by Default | T | Enrollment required before any access |
| 2.5.1 Asset, Vulnerability and Patch Management tools ("minimum compliance standards (e.g., STIGs)", with APIs) | T | dnf5, fwupd and inventory, plus a compliance API |
| **2.6.1 Implement UEDM or equivalent**: report compliance status "programmatically, i.e. API" | T | **A device compliance API for policy engines** |
| 2.6.2 / 2.6.3 Enterprise Device Management Pt1/Pt2 | T | Fleet inventory; management from any location |
| 2.7.1 / 2.7.2 EDR integration; XDR Pt1 (SIEM) | T | Posture and audit export to a SIEM |
| 2.3.6 / 2.3.7 Enterprise PKI for M2M | A | Integration with an external CA (DoD NPE PKI, EST/SCEP/ACME) |

The NIST view of zero trust (SP 800-207, SP 1800-35) is covered on [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls). The attestation patterns from [SP 1800-19](Ref-NIST-SP-1800-19) carry over directly to C2C.

## 4. OT and control systems

The [DoW Control Systems/OT SRG V2](Ref-DoW-Control-Systems-OT-SRG-V2) (Feb 2026) applies RMF to all OT. Its priorities are availability and safety first, conservative patching, air-gapped operation, and an audit trail of approvals for every change.

## 5. What this means for the product

See [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements) §C and §F:
- **RMF and eMASS artifacts**: an 800-53 implementation statement at CCI level where possible, an OSCAL component definition, an SBOM, and patch SLAs;
- a **ports and protocols document** for PPSM;
- **CAC/PIV support** for admins;
- a **compliance API** that serves ZT activity 2.6.1.
