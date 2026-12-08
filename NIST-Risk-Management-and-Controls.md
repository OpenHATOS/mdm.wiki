# NIST Risk Management, Controls and Baselines

> Report section. ← [CMMC, DFARS and FedRAMP](CMMC-DFARS-and-FedRAMP) · Next: [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling) · Hub: [Compliance Overview](Compliance-Overview)

Every status below was checked on csrc.nist.gov or nist.gov on 2026-12-08.

## 1. The hierarchy

```
FISMA / OMB A-130
  └─ SP 800-37r2  Risk Management Framework  (DoD: DoDI 8510.01, CNSSI 1253)
       └─ SP 800-53r5  control catalog (Release 5.2.0)
            ├─ SP 800-53B  Low / Moderate / High / Privacy baselines  (DoD NSS: CNSSI 1253)
            ├─ SP 800-53A  assessment procedures
            ├─ overlays (SCOR), e.g. CUI overlay, OT overlay, HPC overlay (SP 800-234 draft)
            └─ CM-6 "common secure configurations"
                 └─ SP 800-70r5 National Checklist Program → DISA STIGs, CIS, mSCP, SCAP content
```

## 2. RMF and the control catalog

| Publication | Status | Notes | URL |
|---|---|---|---|
| **SP 800-37 Rev. 2** RMF | Final Dec 2018; no r3 | Steps: Prepare, Categorize, Select, Implement, Assess, Authorize, Monitor | https://csrc.nist.gov/pubs/sp/800/37/r2/final |
| **SP 800-53 Rev. 5**, **Release 5.2.0** | Final; 5.2.0 issued **27 Aug 2025** | Issued under **EO 14306** for secure software updates and patches. New items: **SA-15(13)**, **SA-24** (Design for Cyber Resiliency) and **SI-02(07)** (root cause analysis of failed updates). Revised: **SI-07(12)**. Available as a PDF, through CPRT and as OSCAL. See [Ref page](Ref-NIST-SP-800-53r5). | https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final · https://csrc.nist.gov/news/2025/nist-releases-revision-to-sp-800-53-controls |
| **SP 800-53A Rev. 5** | Final Jan 2022; procedures updated to 5.2.0 | Assessment objectives for each control | https://csrc.nist.gov/pubs/sp/800/53/a/r5/final |
| **SP 800-53B** | Final Dec 2020; **baselines unchanged by 5.2.0** | Low, Moderate, High and Privacy baselines; tailoring guidance; how to build overlays | https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final |
| SP 800-53 Rev. 6 | **No draft** | NIST defines a "major release" as a new revision | https://csrc.nist.gov/projects/risk-management/sp800-53-controls/public-comments |
| **CPRT** | Live | Reference data in JSON and XLSX, including 800-53 5.2.0 and 800-171r3 | https://csrc.nist.gov/projects/cprt/catalog |
| **Overlay repository (SCOR)** | Live | Overlays for communities, technologies, environments and system types | https://csrc.nist.gov/projects/risk-management/sp800-53-controls/overlay-repository |

**Overlays and tailoring.**
- 800-53 parameters are either *assignment* or *selection* operations ([SP 800-53r5](Ref-NIST-SP-800-53r5), pp. 10–11).
- An **overlay** fixes those parameter values and adds or removes controls for one type of system.
- Practitioners in two areas asked for overlays with organization-defined values: HPC ([IR 8476](Ref-NIST-IR-8476)) and OT, where the DoW OT overlays are still "forthcoming" ([OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2)).
- **OpenHATOS should model policy parameters as typed organization-defined parameters (ODPs),** so that one tailored profile can drive both enforcement and assessment.

## 3. CUI: SP 800-171 and SP 800-172

| Publication | Status | Notes | URL |
|---|---|---|---|
| **SP 800-171 Rev. 3** | Final 14 May 2024 | 17 families. Adds PL, SA and SR to align with the 800-53B Moderate baseline. Introduces **ODPs** (Appendix D). The CM requirements 03.04.01–03.04.12 include 03.04.08 *Authorized Software: Allow by Exception* and 03.04.10 *Component Inventory*. 03.13.11 says "FIPS-validated cryptography is recommended". | https://csrc.nist.gov/pubs/sp/800/171/r3/final |
| SP 800-171A Rev. 3 | Final 14 May 2024 | Assessment procedures | https://csrc.nist.gov/pubs/sp/800/171/a/r3/final |
| SP 800-171 Rev. 2 | Superseded, **but still the CMMC and DFARS basis** | 110 requirements | https://csrc.nist.gov/pubs/sp/800/171/r2/upd1/final |
| **SP 800-172 Rev. 3** / 172A r3 | Final **May 2026** | Enhanced requirements against APTs. Not yet cited by CMMC Level 3. | https://csrc.nist.gov/pubs/sp/800/172/r3/final |

See [CMMC, DFARS and FedRAMP](CMMC-DFARS-and-FedRAMP).

## 4. Frameworks

- **CSF 2.0** (CSWP 29, Feb 2024) is the current version, with no 2.x update. It adds the Govern function. https://www.nist.gov/cyberframework. [SP 800-70r5](Ref-NIST-SP-800-70r5) Appendix C traces CSF 2.0 outcomes through 800-53 to CCE and then to checks. The [DoW OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2) still uses **CSF 1.1**.
- **Privacy Framework 1.1** (CSWP 40) became **final on 8 Dec 2026** and is aligned with CSF 2.0. https://csrc.nist.gov/pubs/cswp/40/nist-privacy-framework-11/final. It matters because escrowed recovery keys and device telemetry are personal data ([IR 8432](Ref-NIST-IR-8432)).

## 5. Endpoint and device publications

| Publication | Status | Relevance | URL |
|---|---|---|---|
| SP 800-124r2 Mobile device security | Final May 2023 | The MDM lifecycle model: deploy, use, dispose | https://csrc.nist.gov/pubs/sp/800/124/r2/final |
| SP 800-207 Zero Trust Architecture | Final Aug 2020 | Device posture feeds the policy decision point | https://csrc.nist.gov/pubs/sp/800/207/final |
| SP 1800-35 Implementing a ZTA | Final 10 Jun 2025 | 19 example builds | https://csrc.nist.gov/pubs/sp/1800/35/final |
| SP 800-193 Platform Firmware Resiliency | Final May 2018 | Protect, detect, recover. Underlies the fwupd/HSI posture checks. | https://csrc.nist.gov/pubs/sp/800/193/final |
| SP 800-155 BIOS integrity measurement | **Development stopped 25 Oct 2024** (moved to TCG) | Cite TCG and 800-193 instead | https://csrc.nist.gov/pubs/sp/800/155/ipd |
| SP 800-147 / 147B BIOS protection | Final 2011 / 2014 | Authenticated firmware updates | https://csrc.nist.gov/pubs/sp/800/147/final |
| SP 800-111 Storage encryption for end-user devices | Final 2007 | Full-disk encryption concepts for LUKS2 | https://csrc.nist.gov/pubs/sp/800/111/final |
| SP 800-40r4 Enterprise patch management | Final Apr 2022 | Maintenance groups; risk-based time frames | https://csrc.nist.gov/pubs/sp/800/40/r4/final |
| SP 800-92r1 Log management | **Draft** (Oct 2023) | Audit pipeline | https://csrc.nist.gov/pubs/sp/800/92/r1/ipd |
| SP 800-63-4 Digital Identity | Final 31 Jul 2025 | Admin AAL2/AAL3; phishing-resistant authenticators | https://csrc.nist.gov/pubs/sp/800/63/4/final |
| SP 800-218 SSDF v1.1 / 800-218r1 (v1.2) | Final 2022 / draft Dec 2025 | Secure development for the project itself | https://csrc.nist.gov/pubs/sp/800/218/final · https://csrc.nist.gov/pubs/sp/800/218/r1/ipd |
| SP 800-161r1 C-SCRM | Final, updated Nov 2024 | Supplier questionnaire | https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final |
| SP 800-128 Security-focused configuration management | Final, updated 2019 | Baseline configuration process | https://csrc.nist.gov/pubs/sp/800/128/upd1/final |
| SP 800-209 Storage infrastructure security | Final Oct 2020 | Server storage | https://csrc.nist.gov/pubs/sp/800/209/final |

Cryptography publications (FIPS 140-3, SP 800-52, 800-57, 800-77, FIPS 203–205 and IR 8547) are covered on [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity).

## 6. Controls that the PDFs connect to OpenHATOS features

| Control | Library sources | OpenHATOS feature |
|---|---|---|
| CM-2, CM-3, CM-6 | [800-53r5](Ref-NIST-SP-800-53r5), [800-70r5](Ref-NIST-SP-800-70r5), [OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2) | Declarative policy, versioned and with rollback; deviations |
| CM-7(4)/(5), CM-11, CM-14 | 800-53r5, [IR 8476](Ref-NIST-IR-8476) | RPM and Flatpak allow/deny lists; signature enforcement |
| CM-8 | 800-53r5, [1800-16](Ref-NIST-SP-1800-16) | Inventory of software, firmware and certificates |
| IA-3, IA-3(4) | 800-53r5, [800-153](Ref-NIST-SP-800-153), [1800-19](Ref-NIST-SP-1800-19) | TPM identity, mTLS, attestation, 802.1X |
| SC-12(1), SC-28(1)/(3) | 800-53r5, 1800-19 | LUKS2 + TPM; recovery-key escrow |
| SI-2, SI-2(07) | 800-53 5.2.0, [800-238](Ref-NIST-SP-800-238) | dnf5 and fwupd remediation; root cause of failed updates |
| SI-7, SI-7(12) | 800-53r5, 1800-19, [800-223](Ref-NIST-SP-800-223) | Firmware and boot integrity (HSI); verifying packages before install |
| CA-7, SI-6 | 800-53r5, 800-70r5 | Continuous posture reporting |

The full traceability table is on [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements).
