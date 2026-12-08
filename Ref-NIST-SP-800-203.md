# NIST SP 800-203: 2017 Annual Report, NIST/ITL Cybersecurity Program

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *2017 Annual Report: NIST/ITL Cybersecurity Program* |
| Number | NIST SP 800-203 |
| Editors | Patrick O'Reilly, Kristina Rigopoulos (NIST ITL); co-editors Larry Feldman, Greg Witte (G2, Inc.) |
| Date | July 2018. Covers FY2017: 1 Oct 2016 to 30 Sep 2017. |
| Pages | 183 PDF pages ("175 pages" per the citation line) |
| DOI | https://doi.org/10.6028/NIST.SP.800-203 |
| Wiki copy | [NIST.SP.800-203.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-203.pdf) |

Page numbers on this page are PDF page numbers.

> **Historical document.** It sets no requirements. Use it for background only. For current program rules, cite current sources, including the [FY2025 report](Ref-NIST-SP-800-238).

## Summary

This is NIST ITL's annual report on its cybersecurity program for fiscal year 2017. It summarizes the following work:
- **Risk management:** the draft SP 800-53 Rev. 5 and SP 800-37 Rev. 2.
- **Cryptography:** the post-quantum competition, with 82 submissions, 69 of them complete (p. 14).
- **Validation programs:** CAVP, CMVP and the SCAP Validation Program.
- **Security automation:** SCAP, SWID, the NVD and the National Checklist Program.
- **NCCoE:** its practice guides.
- **Roots of trust:** the draft **SP 800-193** on platform firmware resiliency (p. 123).

## Points that show where today's rules came from

- **CMVP:** "federal agencies are required to use validated cryptographic modules for the protection of sensitive unclassified information" (p. 71). FIPS 140-3 was still pending in FY2017 (p. 73).
- **SCAP:** "supports automated vulnerability checking, verifying the installation of patches, checking security configuration settings, verifying technical-control compliance" (p. 110). The SCAP 1.2 components (XCCDF, OVAL, OCIL, ARF, CPE, CCE, CVE, CVSS, and others) are listed on p. 112.
- **NCP:** 476 checklists, 183 of them in SCAP (p. 117). The checklists were sorted into **Tiers I–IV**, with Tier III/IV being "fully vetted SCAP content" (p. 118). [SP 800-70r5](Ref-NIST-SP-800-70r5) replaced the tiers with content types.
- **NVD:** CVE, CPE and CVSS data published in SCAP form (p. 116).

## Relevance to OpenHATOS

- Run or ingest SCAP content (XCCDF and OVAL), and report ARF results (CM-6, CA-7).
- Map the RPM, Flatpak and firmware inventory to CVE and CVSS data through CPE or vendor advisories (RA-5, SI-2).
- Document the FIPS 140 module status (SC-13). Today that means **FIPS 140-3**, because FIPS 140-2 certificates became Historical on 21 Sep 2026. See [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity).
- fwupd HSI and LVFS updates align with SP 800-193's protect, detect and recover model (SI-7).
