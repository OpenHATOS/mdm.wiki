# Compliance Overview: U.S. DoD and NIST Requirements for OpenHATOS MDM

This report surveys the U.S. Department of Defense and NIST security requirements that apply to OpenHATOS MDM. It covers STIGs, SRGs, the RMF, NIST controls, CMMC and cryptography, and turns them into product requirements for an open-source Linux MDM made of:
- `mdm-serviced` and the CLI/GUI, which manage Fedora Workstation 45 endpoints;
- `mdm-api`, an Axum/PostgreSQL server on Kubernetes.

- **Research date:** 2026-12-08.
- **Sources:**
  - the documents in the [Compliance Reference Library](Compliance-Reference-Library), cited by page;
  - online research on primary sources (csrc.nist.gov, cyber.mil, ecfr/govinfo, acquisition.gov, NIAP, GitHub), with URLs on every page and in [Compliance Sources](Compliance-Sources).

> **Status and caveats.**
> - This is engineering research, not legal or accreditation advice.
> - Since 2026, several DoD sites (cyber.mil, dodcio.defense.gov, esd.whs.mil, nsa.gov) block automated access. Facts that come from mirrors or secondary sources are marked as such.
> - The department now also uses the name **Department of War (DoW)**, so newer documents say "DoWI" where they used to say "DoDI".

## Report pages

| # | Page | What it covers |
|---|---|---|
| 1 | [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) | What STIGs and SRGs are, IDs and CCIs, formats and tools, the STIGs that apply to OpenHATOS, and the **Fedora gap** |
| 2 | [DoD Policy, RMF and Zero Trust](DoD-Policy-RMF-and-Zero-Trust) | DoDI 8500.01/8510.01, CSRMC, cATO, CNSSI 1253, PPSM, PKI, NIAP/CNSSP 11, CSfC, and the ZT Device pillar |
| 3 | [CMMC, DFARS and FedRAMP](CMMC-DFARS-and-FedRAMP) | DFARS 7012/7019/7020/7021, CMMC 2.0 levels and phases, 800-171 r2 vs r3, FedRAMP 20x, Impact Levels |
| 4 | [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls) | SP 800-37, 800-53 Release 5.2.0, 800-53A/B, overlays, 800-171r3/172r3, CSF 2.0, Privacy Framework 1.1, endpoint SPs |
| 5 | [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling) | NCP, SCAP 1.4, OSCAL 1.2.3, ComplianceAsCode, OpenSCAP, mSCP, MITRE SAF, Trestle, and the proposed pipeline |
| 6 | [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity) | FIPS 140-3, rustls/aws-lc-rs FIPS, WireGuard vs FIPS, PQC (IR 8547), certificate lifecycle, TPM attestation |
| 7 | [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements) | Prioritized product requirements traced to controls and sources, plus the open decisions |
| — | [Compliance Reference Library](Compliance-Reference-Library) | The 12 stored PDFs, each with a description and a summary page |
| — | [Compliance Sources](Compliance-Sources) | Bibliography of every URL used |

## Executive summary

1. **SP 800-53 is the common reference.** DoD applies the NIST SP 800-53 Rev. 5 controls through the RMF (DoDI 8510.01) and CNSSI 1253. **CM-6** names DISA STIGs as the "common secure configurations" ([SP 800-53r5](Ref-NIST-SP-800-53r5), p. 104). Every STIG rule maps back to 800-53 through a **CCI**. The current catalog is **Release 5.2.0** (Aug 2025). It added controls for software updates and patches, such as **SI-2(07)**, that apply directly to the dnf5, Flatpak and fwupd features.
2. **DISA has no Fedora STIG.** ComplianceAsCode also has no Fedora `stig` or `cui` profile. OpenHATOS should:
   - assess Fedora against the **GPOS SRG**;
   - offer a profile that is clearly labelled **"derived from the RHEL 10 STIG"**;
   - support RHEL clients;
   - never claim "STIG compliant" for Fedora.

   See [DISA STIGs and SRGs §6](DISA-STIGs-and-SRGs).
3. **Evidence must be machine-readable at two levels.**
   - *Setting level:* XCCDF/ARF results and STIG Viewer CKLB for DoD assessors and eMASS.
   - *Control level:* OSCAL 1.2 component definitions, assessment results and POA&Ms for RMF and FedRAMP.

   NIST calls **SCAP 1.4** the "final release", so plan for OSCAL as the long-term format.
4. **Use NIST's macOS model for the policy content.** The macOS Security Compliance Project ([SP 800-219r1](Ref-NIST-SP-800-219r1)) is NIST's reference design: YAML rules, per-benchmark organization-defined values, exemptions, and mappings to 800-53, 800-171, STIG, CIS and CCE. [SP 800-70r5](Ref-NIST-SP-800-70r5) (May 2026) endorses it as the model checklist. OpenHATOS should build a Fedora rule library on this pattern, with first-class **deviations** (justification, approver, expiry).
5. **Cryptography needs decisions.**
   - FIPS 140-2 certificates became Historical on **21 Sep 2026**, so only **FIPS 140-3** counts. A FIPS build of rustls requires **aws-lc-rs**, which conflicts with the project's pure-Rust TLS rule.
   - **WireGuard is not FIPS-approved.**
   - **NIST IR 8547** (final Oct 2026) deprecates RSA and ECC after 2030 and disallows them after 2035.

   See [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity).
6. **The existing feature set already lines up with Zero Trust.** DoD ZT Target level is due by the end of FY2027.
   - TPM device identity, posture checks, package and firmware policy, and the WireGuard mesh map to Device-pillar activities 2.1.2, 2.2.1, 2.5.1 and **2.6.1**.
   - Activity 2.6.1 requires reporting device compliance **through an API**.
   - [SP 1800-19](Ref-NIST-SP-1800-19) shows the attestation-gated key-release pattern.
7. **CMMC Phase 2 is in effect.** Third-party Level 2 assessments began on **10 Nov 2026**, and they still assess **SP 800-171 Rev. 2**. OpenHATOS becomes part of a DIB customer's assessment scope as a Security Protection Asset. It should publish an 800-171 mapping.
8. **The server stack needs hardening too.** STIG guidance exists for Kubernetes, Container Platform, PostgreSQL (Crunchy) and the Application Security & Development (ASD) STIG. The Helm chart should ship defaults that follow them.
9. **Specialized deployments add constraints.**
   - [DoW OT SRG V2](Ref-DoW-Control-Systems-OT-SRG-V2): availability and safety come first, so no automatic reboots, approved maintenance windows, air-gapped mirrors, and two-person change approval.
   - HPC ([SP 800-223](Ref-NIST-SP-800-223), [IR 8476](Ref-NIST-IR-8476)) and genomics ([IR 8432](Ref-NIST-IR-8432)): tailorable STIGs, compensating controls at scale, and decommissioning that removes credentials and keys.

## How the pieces fit

```
                 Law / policy                          Catalog & baselines                 Configuration content            Evidence
 FISMA, OMB A-130, EO 14028/14306 ─┐
 DoDI 8500.01 / 8510.01 (RMF) ─────┼──► SP 800-53r5 (5.2.0) ──► 800-53B / CNSSI 1253 ──► DISA SRG ─► STIG (XCCDF) ──┐
 CNSSP 11 (NIAP) ──────────────────┘          │      ▲             overlays (CUI, OT)      NCP / SP 800-70r5          ├─► CKLB / ARF ─► eMASS
 DFARS 7012/7021, 32 CFR 170 ──► SP 800-171r2/r3 ─┘   │ CCI                                ComplianceAsCode / mSCP ───┘
                                                       └──────────────── CCE ◄─────────── rule library ──► OSCAL (SSP, AR, POA&M)
```

## Next steps for the project

The full list is in [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements). The first P0 items are:
1. Make the open decisions: FIPS build, Fedora STIG posture, WireGuard in FIPS profiles.
2. Define the rule-library schema (mSCP-style) and the exemption model.
3. Add an agent-side `oscap` evaluation with ARF upload, tested only in QEMU VMs.
4. Add the CCI→800-53 table and CKLB/ARF export in `mdm-api`.
5. Add escrow hardening: KEK in an HSM or KMS, four-eyes retrieval, and audit of every read.
