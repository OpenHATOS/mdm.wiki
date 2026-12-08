# NIST SP 800-223: High-Performance Computing Security

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *High-Performance Computing Security: Architecture, Threat Analysis, and Security Posture* |
| Number | NIST SP 800-223 (final) |
| Authors | Y. Guo, R. Chandramouli (NIST); L. Wofford (Amazon); R. Gregg, G. Key (DoD HPCMP); A. Clark (LPS); C. Hinton (LANL); A. Prout, A. Reuther (MIT LL); R. Adamson (ORNL); A. Warren (Sandia); P. Bangalore (U. Alabama); E. Deumens (U. Florida); C. Farkas (U. South Carolina) |
| Date | February 2024 |
| Pages | 34 |
| DOI | https://doi.org/10.6028/NIST.SP.800-223 |
| Landing page | https://csrc.nist.gov/pubs/sp/800/223/final |
| Wiki copy | [NIST.SP.800-223.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-223.pdf) |

## Summary

SP 800-223 gives the HPC community a shared vocabulary and a security baseline. Its structure is:
- **Reference architecture:** four zones. These are *access*, *management*, *high-performance computing* and *data storage*.
- **Threat analysis:** threats for each zone, and threats that cross all of them.
- **Posture recommendations:** segmentation, compute-node sanitization, data integrity, container security, and the trade-off between security and performance.

It describes itself as "a conceptual guide, not a checklist of requirements" (p. 1). The follow-on HPC control overlay is SP 800-234, which was still a draft in FY2025 ([SP 800-238](Ref-NIST-SP-800-238), p. 14).

## Points that apply beyond HPC

- **The management zone gets "a separate security posture"** (pp. 6–7). Privileged access goes through a bastion host or a VPN with separate authentication, and management networks are not routed outside the perimeter.
- **Configuration management is "crucial".** Nodes "are subject to a regularly scheduled process to verify configuration and enforce consistency". Configuration-management systems often have "an even more restricted security posture than the management zone as a whole" (p. 7).
- **Root equivalence.** "'root' on a compute node may be equivalent to 'root' on all systems" (p. 11). A fleet-wide trust plane is a single point of failure.
- **Node sanitization (p. 15).** This covers "Validating and checking firmware" and "Checking critical files to ensure that they have not been changed".
- **STIG fit (pp. 17–18).** "available STIGs are typically written for servers or desktops rather than for HPC systems". LLNL, Sandia and LANL worked with DISA on the **TOSS 4 STIG**, which is derived from the RHEL 8 STIG.

## Relevance to OpenHATOS (indirect)

- `mdm-api` and PostgreSQL are a management and configuration-management zone. Isolate them, limit them to a small group of privileged admins, and reach them only through mTLS or the WireGuard management overlay.
- The agent reconciler loop is exactly the "regularly scheduled process to verify configuration and enforce consistency".
- Fedora Workstation laptops *are* desktops, so desktop STIG content (the RHEL family) applies to them more naturally than to HPC. The TOSS 4 STIG shows how to tailor a RHEL-family STIG for one environment. See [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) for the Fedora gap.
- Root equivalence argues for per-device TPM-bound identity and least-privilege server-side authorization, so that a compromised agent cannot speak for the fleet.

Companion document: [NIST IR 8476](Ref-NIST-IR-8476).
