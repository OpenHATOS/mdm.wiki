# NIST IR 8476: 3rd High-Performance Computing Security Workshop

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *3rd High-Performance Computing Security Workshop: Joint NIST-NSF Workshop Report* |
| Number | NIST IR 8476 |
| Authors | Y. Guo, J. Licata, V. Pillitteri, S. Rekhi (NIST); R. Beverly (NSF); X. Yuan (FSU); G. Key, R. Gregg, S. Bowman (HPCMP & NIWC Atlantic); C. Hinton (LANL); A. Reuther (MIT LL); R. Adamson (ORNL); A. Warren (Sandia); P. Bangalore; E. Deumens; C. Farkas |
| Date | September 2023. The workshop was held 15–16 March 2023 at the NCCoE. |
| Pages | 27 |
| DOI | https://doi.org/10.6028/NIST.IR.8476 |
| Landing page | https://csrc.nist.gov/pubs/ir/8476/final (follows the CSRC URL pattern; not stated in the PDF) |
| Wiki copy | [NIST.IR.8476.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.IR.8476.pdf) |

## Summary

This report covers the third joint NIST-NSF HPC security workshop, attended by 102 people. Session topics included:
- HPC architecture
- operator experience
- RMF implementation, including the **TOSS 4 STIG**, which DISA built from the **RHEL 8 STIG** (p. 8)
- research
- vendor views

The workshop also held four breakouts. Its most practical output is a list of **SP 800-53 controls that practitioners find hardest to implement on large Linux fleets**, each with a suggested compensating approach. It also calls for an HPC-specific control overlay with organization-defined parameters.

The preface warns that the report is a summary of discussion, makes no claim of accuracy, and is not NIST policy (p. iii).

## Hard controls and compensating approaches (pp. 14–16)

| Control | Problem | Suggested approach |
|---|---|---|
| SI-3 Malware protection | Scanning petabyte file systems is slow | Scan edge nodes and system/config file systems |
| SI-7 Integrity | Classic file integrity monitoring does not scale | Use configuration management and validation tools instead |
| AU-2 / AU-6 Audit | Logging every file read is too costly | Monitor at the directory level |
| SI-4 Monitoring | Inline IDS hurts performance | Use out-of-band IDS |
| CM-7(1) Periodic port/service review | Too many dev ports | List known services; scan edge nodes |
| CM-7(5) Allowlisting | "infeasible in a development environment" | Scrutinize apps that open external ports |
| RA-5 Vulnerability scanning | Static analysis slows research | Staged dev/test/prod |
| SA-22 Unsupported components | New hardware arrives before AOs are ready to approve it | (none given) |

Other points from the workshop:
- **STIGs should not be "all-or-nothing".** Sites should be able to implement parts of a STIG with justification and choose their own values (pp. 15–16).
- **Remediation windows tied to categorization.** Example: 60 days versus 90 days for critical vulnerabilities, depending on the system's FIPS 199 categorization (p. 15).
- **Rolling reboots** to patch nodes without breaking long jobs (pp. 7, 15).
- **Future needs (pp. 17–18):** TPM 2.0/vTPM, crypto-agility, signed components, zero trust and **CMMC**.

## Relevance to OpenHATOS

- The controls this report calls hard (SI-2, SI-3, SI-7, CM-7, RA-5, AU-2/AU-6) are exactly the ones an MDM can automate and produce evidence for. The table supplies compensating-control language for compliance reports. For example, SI-7 can be met through "configuration management and validation", which is the job of the declarative reconcilers.
- **Tailorable profiles.** Each rule can be waived with a justification, can take organization-defined parameters, and can be marked not applicable, instead of being simple pass/fail. This matches the mSCP pattern in [SP 800-219r1](Ref-NIST-SP-800-219r1).
- **SLA policies** for package and firmware updates, configured per device group or categorization.
- **Rolling patch with deferral.** This corresponds to the existing reboot-required detection (issue #18).

Companion document: [NIST SP 800-223](Ref-NIST-SP-800-223).
