# NIST SP 800-219 Rev. 1: macOS Security Compliance Project (mSCP)

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *Automated Secure Configuration Guidance from the macOS Security Compliance Project (mSCP)* |
| Number | NIST SP 800-219r1; supersedes SP 800-219 (June 2022) |
| Authors | M. Trapnell, E. Trapnell, M. Souppaya (NIST); B. Gendler (NIST OISM); D. Brodjieski (NASA); A. Golbig (Jamf); K. Scarfone; B. Heiserman |
| Date | July 2023 |
| Pages | 36 (i–vi + 1–26) |
| DOI | https://doi.org/10.6028/NIST.SP.800-219r1 |
| Landing page | https://csrc.nist.gov/pubs/sp/800/219/r1/final |
| Project | https://github.com/usnistgov/macos_security · https://pages.nist.gov/macos_security/ |
| Wiki copy | [NIST.SP.800-219r1.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-219r1.pdf) |

## Summary

mSCP is an open-source project led by NIST, started in August 2019 with NASA, **DISA** and LANL (p. 3). It replaces prose macOS hardening guides with a **library of YAML rules**. Each rule has:
- a shell `check` and its expected `result`;
- a `fix`, either a script or a signed configuration profile;
- **organization-defined values (ODVs)**;
- a `references` block that maps the rule to SP 800-53r5/r4, SP 800-171r2, the **DISA macOS STIG** (with SRG and CCI IDs and STIG severity), CNSSI 1253, CIS Benchmarks and Controls v8, and **CCE**.

Generator scripts build several outputs from these rules: baselines, human-readable guides, profiles, a compliance and remediation script with **exemptions** (`exempt: true` plus `exempt_reason`), **SCAP 1.3** data streams, and mappings to new frameworks (pp. 4–11).

[SP 800-70r5](Ref-NIST-SP-800-70r5) holds mSCP up as the model "catalog of controls" checklist. It is the closest existing template for OpenHATOS policy content.

## One rule shows the whole mapping chain (Fig. 2, pp. 8–9)

```yaml
id: sysprefs_screensaver_timeout_enforce
references:
  cce: [CCE-91074-5]
  cci: [CCI-000057]
  800-53r5: [AC-11, IA-11]
  800-171r2: [3.1.10]
  srg: [SRG-OS-000029-GPOS-00010]
  disa_stig: [APPL-12-000004]
  cis: { benchmark: [2.3.1 (level 1)], controls v8: [4.3] }
odv: { hint: "seconds", default: 1200, stig: 900, cis_lvl1: 1200, cis_lvl2: 1200 }
tags: [800-53r5_low, 800-53r5_moderate, 800-53r5_high, 800-171, cnssi-1253, cis_lvl1, stig]
severity: "medium"
```

The STIG value (900 s) and the CIS value (1200 s) live in the same rule as per-benchmark ODVs. That lets one rule serve both a "STIG high-water mark" profile and a moderate-baseline profile.

## Key definitions

- **Baseline** (p. 6): "a catalog of recommended configuration settings, not a checklist or benchmark".
- **Benchmark** (p. 6): "defines values in addition to a set of controls", published by organizations such as DISA and CIS.
- **Tailoring** follows 800-53r5 **PL-10 / PL-11** (p. 11). A customized benchmark "may no longer be compliant with the original requirements" (p. 12).

## Proposed OpenHATOS adoption

The table below is the project's interpretation. It is not text from the PDF.

| mSCP feature | OpenHATOS equivalent |
|---|---|
| One YAML file per rule with `check`, `result` and `fix` | A Fedora rule library. Checks and fixes use native mechanisms: dconf locks, systemd drop-ins, `update-crypto-policies`, firewalld/nftables, authselect/PAM, auditd, SELinux, dnf5, Flatpak, fwupd. |
| `references` block | 800-53r5, 800-171 (r2 and r3), GPOS SRG, RHEL STIG IDs (labelled *derived*), CCI, CCE and CSF 2.0 on every rule. See [DISA STIGs and SRGs](DISA-STIGs-and-SRGs). |
| ODVs with per-benchmark values | Organization-defined parameters with `stig`, `cis`, and `moderate` defaults. |
| `exempt` / `exempt_reason` | Server-enforced exceptions with approver, expiry, scope and compensating control (CM-6c). |
| Signed mobileconfig profiles (p. 10) | Signed policy bundles from `mdm-api`, verified by `mdm-serviced` (SI-7(6), CM-14). |
| `generate_scap.py` and `generate_mapping.py` | XCCDF/ARF results, CKLB export, and OSCAL component definitions. See [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling). |
| macOS version keys | A `platforms.fedora.{min,max}` range per rule, validated in QEMU VMs for each Fedora release. |

mSCP warns that its scripts "are not meant to replace enterprise-class configuration and management tools" (p. 16). OpenHATOS fits the role the PDF calls "vendors of device management ... tools" (Appendix A, p. 15).

## Related pages

- [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling): ComplianceAsCode is the Linux counterpart of this pattern.
- [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements)
