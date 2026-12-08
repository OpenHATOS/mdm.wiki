# Checklists, SCAP, OSCAL and Tooling

> Report section. ← [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls) · Next: [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity) · Hub: [Compliance Overview](Compliance-Overview)

## 1. Two layers of evidence

| Layer | Standard | What it states | Consumers |
|---|---|---|---|
| **Settings** | SCAP: XCCDF, OVAL, ARF, CCE, CPE | "Rule X passed on device Y at time T" | DISA STIG Viewer, SCC, eMASS, OpenSCAP, Heimdall |
| **Controls** | OSCAL: catalog, profile, component-definition, SSP, assessment-results, POA&M, mapping | "Control AC-11 is implemented by component Z, with this evidence" | RMF/ATO packages, FedRAMP, GRC tools |

OpenHATOS needs to produce **both** layers. CCE IDs and the CCI list connect them: setting → CCE → CCI → 800-53. See [SP 800-70r5](Ref-NIST-SP-800-70r5) Appendix C and [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) §3.

## 2. National Checklist Program

- [SP 800-70r5](Ref-NIST-SP-800-70r5) became final on **8 May 2026**, and r4 was withdrawn on the same day. It recommends a "catalog of controls" approach, CCEs on every setting, continuous posture feeds, and a deviation record with justification for each exception. https://csrc.nist.gov/pubs/sp/800/70/r5/final
- **Repository**: https://ncp.nist.gov/repository. It mirrors DISA STIGs; for example, the RHEL 9 STIG is checklist 1072 and Ubuntu 24.04 is checklist 1274. There is **no checklist specific to Fedora**.
- In FY2025 the NCP added about 216 new or updated automated checklists ([SP 800-238](Ref-NIST-SP-800-238), p. 12).
- **USGCB is legacy.** Its content covers only Windows XP/7 and RHEL 5. https://csrc.nist.gov/projects/united-states-government-configuration-baseline

## 3. SCAP 1.4

- **SP 800-126 Rev. 4 (SCAP 1.4)** became final on **8 Jun 2026**. NIST calls SCAP 1.4 the **"final release"**: SCAP is in maintenance, and OSCAL is the long-term interchange format. https://csrc.nist.gov/pubs/sp/800/126/r4/final and https://csrc.nist.gov/Projects/security-content-automation-protocol/scap-releases/scap-1-4
- Component versions: XCCDF 1.2, OVAL 5.12.3, OCIL 2.0, ARF 1.1, AI 1.1, CCE 5, CPE 2.3, CVSS v4.0 (preferred) or v3.1, CCSS 1.0 and TMSAD 1.0.
- **SCAPVal 1.4.3** (Nov 2026) validates content in SCAP 1.2, 1.3 and 1.4.

## 4. OSCAL

- Current release: **v1.2.3 (7 Aug 2026)**. v1.2.0 (12 Dec 2025) added the **Control Mapping** model. https://github.com/usnistgov/OSCAL/releases and https://pages.nist.gov/OSCAL/
- Models:
  - catalog, profile, mapping;
  - component-definition, system-security-plan;
  - assessment-plan, assessment-results, POA&M.
- Formats: JSON, XML and YAML.
- Official catalogs, including 800-53 5.2.0, are at https://github.com/usnistgov/oscal-content. NIST's CAPORDINO tool converts CPRT data to OSCAL ([SP 800-238](Ref-NIST-SP-800-238), p. 16).

## 5. Open-source tools

| Tool | Status (Dec 2026) | Use in OpenHATOS | URL |
|---|---|---|---|
| **ComplianceAsCode/content** (SCAP Security Guide) | v0.1.83, 27 Nov 2026, BSD-3-Clause. Rules are YAML and build to SCAP data streams, Ansible and Bash. v0.1.83 added SP 800-171r3 **CUI profiles for RHEL 8/9/10**, RHEL 10 STIG v1r3 and RHEL 9 STIG v2r10. | Main content source. The **Fedora** product (CPE `cpe:/o:fedoraproject:fedora:45`) has `ospp`, `cusp_fedora`, `standard`, `pci-dss` (v3.2.1) and draft `cis_workstation_l1/l2`. It has **no STIG and no CUI profile.** | https://github.com/ComplianceAsCode/content |
| `scap-security-guide` package (Fedora) | 0.1.82 stable in F45; 0.1.83 in testing | Data streams installed on the endpoint | https://packages.fedoraproject.org/pkgs/scap-security-guide/scap-security-guide/ |
| **OpenSCAP** | 1.4.6 (22 Oct 2026); `openscap-scanner` 1.4.6 in F45 | `oscap xccdf eval --results-arf`, `oscap-ssh` against VMs, `oscap-podman`, `autotailor`, `generate fix --fix-type bash/ansible/kickstart/blueprint` | https://github.com/OpenSCAP/openscap · https://static.open-scap.org/openscap-1.3/oscap_user_manual.html |
| oscap-anaconda-addon | Low activity | Kickstart `%addon org_fedora_oscap` for hardening at install time | https://github.com/OpenSCAP/oscap-anaconda-addon |
| **NIST mSCP** | "mSCP 2.0, Release 27.1" (Oct 2026). Supports 800-53, 800-171r3/r2 (CMMC), CIS, CNSSI 1253 and DISA STIG. | **Design model** for the OpenHATOS rule library. See [SP 800-219r1](Ref-NIST-SP-800-219r1). | https://github.com/usnistgov/macos_security |
| **Compliance Trestle** (OSCAL Compass) | v5.2.2, CNCF sandbox, Apache-2.0, OSCAL 1.2.1 | Validate and round-trip OSCAL output in CI | https://github.com/oscal-compass/compliance-trestle |
| **MITRE SAF** (Heimdall, SAF CLI, InSpec baselines, Vulcan, eMASSer) | SAF CLI 1.8.0 (Nov 2026). Converters `xccdf_results2hdf`, `hdf2ckl`, `ckl2POAM`. No OSCAL converter. | Optional OHDF export. Use the RHEL 10 STIG InSpec baseline as a cross-check in the VM tests. | https://saf.mitre.org/ · https://github.com/mitre/saf |
| Lula (Defense Unicorns) | Lula 2 has **left OSCAL** | Do not depend on it | https://github.com/defenseunicorns/lula |
| GovReady-Q, OpenControl | Dormant or legacy | Do not build on them | https://github.com/GovReady/govready-q |
| Ubuntu Security Guide | Part of Ubuntu Pro | Reference only | https://documentation.ubuntu.com/security/compliance/usg/ |
| Red Hat Lightspeed (Insights) compliance | RHEL only | Reference model for fleet compliance reporting | https://docs.redhat.com/en/documentation/red_hat_lightspeed/ |

## 6. Recommended pipeline for OpenHATOS

```
rule library (mSCP-style YAML, CCE/CCI/800-53/800-171/SRG refs, ODPs, min/max Fedora)
   │
   ├─► agent enforcement (dconf, systemd, crypto-policies, nftables, dnf5, Flatpak, fwupd)
   ├─► agent verification ─┬─ native checks (CCE-tagged)
   │                       └─ oscap xccdf eval (SSG data stream + tailoring) → ARF
   │
   └─► mdm-api
         ├─ store raw ARF; parse XCCDF results (untrusted XML: size limits, no XXE, no panics)
         ├─ exemptions (reason, approver, expiry, scope, compensating control)
         ├─ export: CKLB / CKL (STIG Viewer, eMASS) · XCCDF/ARF · OHDF (optional)
         └─ export: OSCAL component-definition · SSP fragment · assessment-results · POA&M
```

**Testing rule.** Following [AGENTS.md](https://github.com/OpenHATOS/mdm/blob/main/AGENTS.md):
- Every `oscap` scan and every remediation run happens **only inside QEMU/KVM VMs**, through `just e2e-qemu` or `oscap-ssh` into the VM.
- ARF and XCCDF parsers are unit-tested with fixture files only.
- Nothing runs against the dev workstation.

See [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements) §A–B.
