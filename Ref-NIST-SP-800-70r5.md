# NIST SP 800-70 Rev. 5: National Checklist Program for IT Products

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *National Checklist Program for IT Products: Guidelines for Checklist Users and Developers* |
| Number | NIST SP 800-70 Revision 5; supersedes r4 (Feb 2018) |
| Authors | Stephen D. Quinn (NIST), Blair Heiserman (NIST OISM) |
| Date | **May 2026** |
| Pages | 59 (i–iv + 1–50) |
| DOI | https://doi.org/10.6028/NIST.SP.800-70r5 |
| Landing page | https://csrc.nist.gov/pubs/sp/800/70/r5/final |
| NCP repository | https://ncp.nist.gov/repository |
| Wiki copy | [NIST.SP.800-70r5.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-70r5.pdf) |

## Summary

SP 800-70 Rev. 5 defines NIST's National Checklist Program (NCP). Under it, a "checklist" is any hardening guide, benchmark or **STIG**. The footnote on p. 4 lists "security technical implementation guide (STIG)" as a synonym. A checklist can be prose, machine-readable or executable.

Agencies must use NCP checklists when one is available. FAR 39.101(c) requires "common security configurations available from ... checklists.nist.gov" (p. 4).

The document has guidance for two audiences:
- **Checklist users:** select, tailor, test, document deviations, and deploy.
- **Checklist developers:** an 8-step lifecycle with a 30-day public review.

## What is new in Rev. 5 (Change Log, pp. 49–50)

- A checklist now also covers **executable content** and **artifacts that show security posture** (Abstract, p. i).
- The publication recommends a **"catalog of controls"** (rules-library) approach and names [mSCP](Ref-NIST-SP-800-219r1) as the model (p. 8).
- A **CCE identifier** should be assigned to every setting (p. 8).
- Checklists should feed **continuous monitoring** and "automated data feeds for near real-time posture checks" (p. 1).
- **USGCB is retired.** The U.S. Government environment section and Appendix D are removed.
- **CISA** joins DISA and NSA as a government checklist source. The precedence is NIST → DISA/NSA/CISA → vendor → other (p. 9).
- **Military checklists are a "high-water mark".** Adopting them wholesale "may lead to unintended consequences" (p. 9).
- New **Appendix C, Automating CSF 2.0:** CSF outcome (e.g. PR.AA-01) → SP 800-53r5 control (via OLIR) → **CCE** → executable check (SCAP, shell, Ansible, and others). It says: "When SCAP is unavailable, embed CCE IDs in native automation to maintain traceability" (p. 41).
- References move from 800-53r4 to r5. SCAP 1.4 (SP 800-126r4) is cited.
- The r4 "tiers" are replaced by **content types**: Prose, Automated, SCAP (pp. 11, 17). Rev. 5 does **not** mention OSCAL.

## Points to use in OpenHATOS design

| Topic | Page | Design input |
|---|---|---|
| Deviations | pp. 8–10, 13 fn. 10 | Each deviation needs a "documented justification with risk acceptance" and compensating controls. Exceptions for groups are preferred to enterprise-wide deviations. |
| Context-aware monitoring | p. 7 | Report approved deviations separately; do not produce "a flat list of pass/fail items". |
| Rollback and pilots | pp. 20–21 | Each rule declares its rollback; pilot groups get a "cooling off period"; compare checklist versions to find the "delta". |
| Testing | pp. 9–10, 19–20 | Test in non-operational or virtual environments. This matches the project rule that functional and E2E tests run only in VMs (`just e2e-qemu`). |
| Version range | p. 10 | "Settings that are no longer applicable can be retired by specifying a maximum version." Each rule needs a minimum and maximum Fedora release. |
| Checklist description form | pp. 25–27 | Fields include FIPS 140-2/140-3 compliance, compliance mappings (including DoD), rollback capability and testing information. |
| Vulnerability priority | p. 24 | Use the NVD and **CISA KEV**. |

## Related pages

- [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling)
- [DISA STIGs and SRGs](DISA-STIGs-and-SRGs)
- [NIST SP 800-53r5](Ref-NIST-SP-800-53r5): CM-6 names STIGs as common secure configurations.
- [NIST SP 800-203](Ref-NIST-SP-800-203): the FY2017 NCP state (476 checklists, Tiers I–IV).
