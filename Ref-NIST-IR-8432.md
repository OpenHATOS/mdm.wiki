# NIST IR 8432: Cybersecurity of Genomic Data

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *Cybersecurity of Genomic Data* |
| Number | NIST IR 8432 |
| Authors | R. Pulivarti, N. Martin, F. Byers (NCCoE); J. Wagner, J. Zook, S. Maragh, J. McDaniel (NIST MML); K. Wilson, M. Wojtyniak, B. Kreider, A. France, S. Edwards (MITRE); T. Morris, J. Sheldon (UAH); S. Ross, P. Whitlow (HudsonAlpha) |
| Date | December 2023 |
| Pages | 55 |
| DOI | https://doi.org/10.6028/NIST.IR.8432 (the PDF's citation line has a double-slash typo) |
| Project page | https://www.nccoe.nist.gov/projects/cybersecurity-genomic-data |
| Wiki copy | [NIST.IR.8432.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.IR.8432.pdf) |

## Summary

IR 8432 explains why genomic data needs special cybersecurity and privacy protection. Such data is immutable, unique, reveals kinship and health, and is increasingly valuable (pp. 6–7). The report draws on two NCCoE workshops held in 2022.

It surveys current practice: the NIST RMF (Table 1 maps each RMF step to genomic concerns, pp. 14–15), CSF, the Privacy Framework, zero trust (SP 800-207), **DISA STIGs**, SBOMs, HIPAA, GINA and GDPR. It then lists gaps.

It proposes six solutions:
1. a CSF Profile for genomic data;
2. a Privacy Framework Profile;
3. MUD-based micro-segmentation of sequencers (SP 1800-15);
4. STIG-style hardening for sequencers and analysis pipelines;
5. an RMF demonstration mapped to SP 800-53;
6. a demonstration of federated homomorphic encryption.

## Points relevant to managed Linux workstations

- **DISA STIGs** "can define secure configurations for cyber-physical systems with operating systems". Default OS settings "are typically optimized for usability and have many insecure settings" (p. 17).
- Organizations need "the ability to assess these configurations after maintenance or updates" (p. 20). In other words, they need continuous compliance.
- **Device reset at decommissioning.** Delete data *and stored credentials* (p. 21).
- **Authority-based access**, not only identity-based, and the "confinement problem" (pp. 15–16).
- Sequencer vendors provide no SBOMs (p. 21).

## Relevance to OpenHATOS (indirect)

The report is useful for one deployment type: **sensitive research workstations** that handle genomic data, PHI or CUI on Fedora.

- **Drift detection after updates.** Continuous scanning against STIG and SCAP baselines (CM-6, CA-7).
- **Decommissioning workflow.** When a device is retired:
  - revoke its mTLS certificate and WireGuard keys;
  - crypto-erase its LUKS2 keyslots;
  - destroy its escrowed recovery keys (MP-6, SR-12).
- **Fine-grained, authority-based RBAC** for retrieving recovery keys.
- **SBOM-compatible export** of the RPM, Flatpak and firmware inventory.
- **Privacy-engineering objectives** (predictability, manageability, disassociability) for minimizing telemetry. Device inventory and posture data are themselves personal data. The Privacy Framework 1.1 was finalized on 8 Dec 2026; see [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls).
