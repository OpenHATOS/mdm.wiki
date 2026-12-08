# NIST SP 800-238: FY2025 Annual Report, NIST Cybersecurity and Privacy Program

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *Fiscal Year 2025 Annual Report for NIST Cybersecurity and Privacy Program* |
| Number | NIST SP 800-238 |
| Editors | Patrick O'Reilly (CSD), Kristina Rigopoulos (ACD), NIST ITL |
| Date | May 2026 |
| Pages | 19 |
| DOI | https://doi.org/10.6028/NIST.SP.800-238 |
| Wiki copy | [NIST.SP.800-238.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-238.pdf) |

## Summary

This is the 23rd NIST cybersecurity annual report (p. 4) and a successor in the series to [SP 800-203](Ref-NIST-SP-800-203). It has six short sections, each listing FY2025 accomplishments:
- Cryptography
- Cybersecurity & AI
- Education & Workforce
- Hardware & Software Security
- Infrastructure Security
- Risk Management

Like SP 800-203, it sets no requirements. It is a useful snapshot of which NIST publications changed in 2025.

## FY2025 items relevant to OpenHATOS

| Item | Page | Why it matters |
|---|---|---|
| **SP 800-53 Release 5.2.0** and **SP 800-53A Release 5.2.0**, issued in response to **EO 14306** "for secure and reliable software updates and patches" | p. 16 | Governs the dnf5, Flatpak and fwupd update pipeline: SI-2(07) root-cause analysis of failed updates, the revised SI-7(12), and SA-24. See [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls). |
| PQC migration timeline: deprecate quantum-vulnerable algorithms **after 2030**, require quantum-resistant ones **by 2035**; HQC chosen as the 5th PQC algorithm | p. 6 | Crypto-agility for mTLS, device certificates and signed policy bundles. See [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity). |
| CMVP tested 262 products; 170 ML-KEM and ML-DSA validations | p. 6 | FIPS 140-3 modules with PQC are becoming available. |
| Ascon lightweight cryptography published as SP 800-232 | p. 6 | Informational. |
| **National Checklist Program** added about **216** new and updated automated checklists | p. 12 | Checklists to consume from https://ncp.nist.gov. See [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling). |
| Draft SP 1800-44A (DevSecOps practices) | p. 12 | Practices for OpenHATOS's own secure development. |
| **SP 800-223** and **draft SP 800-234** (HPC overlay) | p. 14 | See [SP 800-223](Ref-NIST-SP-800-223). |
| Control Overlays for Securing AI Systems (COSAiS), built on SP 800-53 | p. 8 | Shows that the overlay mechanism is still in active use. |
| Updated CUI enhanced requirements (the SP 800-172 family) and a small-business primer | p. 16 | Leads to [CMMC, DFARS and FedRAMP](CMMC-DFARS-and-FedRAMP). |
| **OSCAL**: the CAPORDINO tool converts CPRT datasets to OSCAL | p. 16 | Machine-readable control catalogs for policy mappings. |
| **SP 800-63 Revision 4** (Digital Identity) released | p. 16 | Assurance levels for admin authentication to `mdm-api`. |
| NICE Framework 2.2.0 adds an OT Cybersecurity Engineering work role | p. 16 | Context for the [OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2). |
