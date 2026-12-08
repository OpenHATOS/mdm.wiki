# NIST SP 800-53 Rev. 5: Security and Privacy Controls

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *Security and Privacy Controls for Information Systems and Organizations* |
| Number | NIST SP 800-53 Revision 5 |
| Author | Joint Task Force (NIST, DoD, ODNI, CNSS) |
| Date | September 2020, with updates to 10 Dec 2020 (this PDF) |
| Pages | 492 |
| DOI | https://doi.org/10.6028/NIST.SP.800-53r5 |
| Landing page | https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final |
| Wiki copy | [NIST.SP.800-53r5.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-53r5.pdf) |

## Summary

SP 800-53 Rev. 5 is the U.S. federal catalog of security and privacy controls. Under FISMA and OMB Circular A-130, federal information systems must use it. DoD applies it through the Risk Management Framework ([DoDI 8510.01](DoD-Policy-RMF-and-Zero-Trust)) and through CNSSI 1253 (p. 2, fn. 11).

The controls are grouped into 20 two-letter families. Each control has a base statement, a discussion, related controls, optional enhancements and organization-defined parameters. Rev. 5 made several changes:
- Controls are outcome-based.
- Privacy controls are merged into the main catalog.
- A Supply Chain Risk Management (SR) family is added.
- The Low/Moderate/High baselines moved out of this document into **SP 800-53B**.

DISA STIGs, CIS Benchmarks and the macOS Security Compliance Project all map their technical settings back to this catalog. That makes it the common reference for every compliance mapping in OpenHATOS.

> **Version warning.** This PDF is the December 2020 text. The current control text is **Release 5.2.0 (27 Aug 2025)**. NIST issued that release in response to EO 14306, and it adds controls for secure software updates and patches ([SP 800-238](Ref-NIST-SP-800-238), p. 16). It is published online through CPRT and in OSCAL, at https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final. Use the current release for mappings, and use this PDF for page citations.

## Structure (printed page numbers)

- **Ch. 1, Introduction (pp. 1–6):** applicability, audience and relationship to other publications. "Commercial entities ... producing component products and systems" are named as part of the audience (p. 3).
- **Ch. 2, Fundamentals (pp. 7–15):**
  - The 20 families (Table 1, p. 8): AC, AT, AU, CA, CM, CP, IA, IR, MA, MP, PE, PL, PM, PS, PT, RA, SA, SC, SI, SR.
  - The anatomy of a control (Fig. 1, p. 9).
  - Parameters (pp. 10–11). *Assignment* and *selection* parameters are the model for the per-rule "ODV" values in [mSCP](Ref-NIST-SP-800-219r1) and for the fixed values in a STIG.
  - Implementation approaches: common, system-specific and hybrid (pp. 11–13).
- **Ch. 3, The Controls (pp. 16–373).** Family start pages: AC p. 18, AU p. 65, CA p. 83, CM p. 96, IA p. 131, MP p. 171, RA p. 238, SA p. 249, SC p. 292, SI p. 332, SR p. 363.
- **Appendix C, Control Summaries (p. 428 ff.).** Marks each control as implemented by the system (S), the organization (O), or both (O/S). Filter on "S" to find the controls an MDM agent or server can implement technically.

## The controls that matter most to an MDM

| Control | Page | Why it matters to OpenHATOS |
|---|---|---|
| **CM-2** Baseline Configuration, (2), (3) | p. 97 | The declarative policy *is* the baseline. Keep earlier versions "to support rollback". |
| **CM-3** Change Control, (1)–(3), (7) | pp. 98–101 | Change records with approval, and automated deployment "across the installed base". |
| **CM-6** Configuration Settings, (1), (2) | pp. 103–104 | Names **STIGs** as "common secure configurations". Deviations must be "identified, documented, and approved". This is the control that brings STIGs into scope. |
| **CM-7** Least Functionality, (4), (5), (6) | pp. 104–107 | Blocklist and allowlist modes for RPMs and Flatpaks; Flatpak sandboxing as a confined environment. |
| **CM-8** Component Inventory, (1)–(3), (7) | pp. 107–110 | Inventory of RPMs, Flatpaks and firmware. Respond to unauthorized components by disabling network access, isolating them, or notifying. |
| **CM-11** User-Installed Software | p. 112 | Policy on installing packages and on Flatpak remotes. |
| **CM-14** Signed Components | p. 114 | Refuse unsigned RPMs and firmware (see the RPM signature audit, issue #19). |
| **IA-3** Device Identification and Authentication, (1), (4) | pp. 135–136 | TPM identity plus mTLS. IA-3(4) covers device attestation "based on its configuration and known operating state". |
| **IA-5(2)** PKI-based authentication | pp. 138–142 | Validate the full certificate chain and check revocation; keep a local revocation cache for offline agents. |
| **SC-8(1)** Transmission confidentiality and integrity | pp. 304–306 | mTLS and WireGuard. |
| **SC-12(1)** Key availability | p. 308 | "Escrowing of encryption keys is a common practice ... A forgotten passphrase is an example of losing a cryptographic key." This is the LUKS2 escrow requirement. |
| **SC-13** Cryptographic Protection | pp. 308–309 | FIPS-validated or NSA-approved cryptography. See [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity). |
| **SC-28(1), (3)** Protection of Information at Rest | pp. 316–317 | Full-disk encryption, and keys in a "hardware-protected key store". The discussion names the TPM. |
| **SI-2** Flaw Remediation, (2)–(6) | pp. 333–334 | dnf5 and fwupd remediation, with SLA time periods. |
| **SI-7** Integrity, (1), (9), (10), (15) | pp. 345–348 | Boot-process and firmware integrity (fwupd HSI, Secure Boot); code authentication before install. |
| **RA-5** Vulnerability Monitoring | pp. 242–245 | Use standard identifiers (CVE, CPE, CVSS, CCE) in findings. |
| **CA-7** Continuous Monitoring, (4), (6) | pp. 90–92 | Posture reporting with automation support. |
| **AU-2/3/8/9/12** | pp. 65–78 | Server and endpoint audit trails with UTC time stamps. |
| **AC-8, AC-11, AC-7** | pp. 39–43 | Login banner, GNOME idle lock, faillock. These are the most common STIG settings. |
| **MP-6(8)** Remote purge | p. 175 | Crypto-erase by destroying LUKS keyslots. |
| **SA-10, SA-11, SR-4** | pp. 273–279, 366 | Obligations on OpenHATOS as a software producer: signed releases, testing, provenance and SBOM. |

The full mapping from controls to features is in [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements).

## Related pages

- [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls): SP 800-37, 800-53A, 800-53B and CPRT.
- [DISA STIGs and SRGs](DISA-STIGs-and-SRGs): how CCIs link STIG rules back to these controls.
- [NIST SP 800-70r5](Ref-NIST-SP-800-70r5): CSF 2.0 → 800-53 → CCE → check.
