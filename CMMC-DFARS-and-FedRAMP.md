# CMMC, DFARS and FedRAMP

> Report section. ← [DoD Policy, RMF and Zero Trust](DoD-Policy-RMF-and-Zero-Trust) · Next: [NIST Risk Management, Controls and Baselines](NIST-Risk-Management-and-Controls) · Hub: [Compliance Overview](Compliance-Overview)

This page covers the rules for the **Defense Industrial Base (DIB)**: contractors that handle Federal Contract Information (FCI) or Controlled Unclassified Information (CUI). It also covers cloud authorization for a hosted server. Research date: 2026-12-08.

## 1. DFARS clauses

| Clause | What it requires | Source |
|---|---|---|
| **252.204-7012** Safeguarding Covered Defense Information | Implement **NIST SP 800-171**. Report incidents within 72 hours. A cloud provider that handles CUI must be **FedRAMP Moderate or equivalent**. | [acquisition.gov DFARS 252.204-7012](https://www.acquisition.gov/dfars/252.204-7012-safeguarding-covered-defense-information-and-cyber-incident-reporting.) |
| Class Deviation **2024-O0013** (2 May 2024) | 7012 continues to mean **SP 800-171 Rev. 2** until the deviation is rescinded. No rescission had been found as of Dec 2026. DoD published Rev. 3 ODPs in 2025. | https://www.crowell.com/en/insights/client-alerts/miss-me-with-rev-3-says-dod-dod-issues-class-deviation-linking-dfars-7012-to-nist-sp-800-171-rev-2 · https://www.hklaw.com/en/insights/publications/2025/05/dod-publishes-organization-defined-parameters-for-nist-sp |
| **252.204-7019 / -7020** | SP 800-171 DoD Assessment score posted in SPRS | https://www.govinfo.gov/content/pkg/FR-2025-09-10/html/2025-17359.htm |
| **252.204-7021** (NOV 2025) | Hold the CMMC level required by the contract. Affirm it annually in SPRS. Flow the clause down to subcontractors. | [acquisition.gov DFARS 252.204-7021](https://www.acquisition.gov/dfars/252.204-7021-contractor-compliance-cybersecurity-maturity-model-certification-level-requirements.) |

## 2. CMMC 2.0

- **Program rule**: 32 CFR Part 170, **effective 16 Dec 2024**. Text: https://www.govinfo.gov/content/pkg/FR-2024-10-15/html/2024-22905.htm. eCFR: https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170.
- **Acquisition rule**: 48 CFR DFARS, Case 2019-D041, **effective 10 Nov 2025**. Text: https://www.govinfo.gov/content/pkg/FR-2025-09-10/html/2025-17359.htm.

| Level | Information | Requirements | Assessment |
|---|---|---|---|
| **Level 1** | FCI | The 15 requirements of **FAR 52.204-21(b)(1)** (https://www.acquisition.gov/far/52.204-21) | Annual self-assessment |
| **Level 2** | CUI | All **110 requirements of SP 800-171 Rev. 2**. Conditional status is allowed at ≥80% with a POA&M closed within 180 days. | Self-assessment or C3PAO, every 3 years |
| **Level 3** | Higher-risk CUI | Final Level 2 (C3PAO) **plus 24 requirements from SP 800-172 (Feb 2021)** | DCMA DIBCAC |

**Phased rollout** (32 CFR 170.3(e)):
- Phase 1: 10 Nov 2025 (self-assessments).
- **Phase 2: 10 Nov 2026** (Level 2 C3PAO). *This phase is now in effect.*
- Phase 3: 10 Nov 2027 (Level 3).
- Phase 4: 10 Nov 2028 (full implementation).

Secondary source for the dates: https://www.mayerbrown.com/en/insights/publications/2025/09/department-of-defense-releases-long-anticipated-final-rule-implementing-the-cybersecurity-maturity-model-certification-program.

**Watch items:**
- NIST finalized **SP 800-172 Rev. 3 in May 2026** (https://csrc.nist.gov/pubs/sp/800/172/r3/final). CMMC Level 3 still cites the 2021 version until the rule is amended.
- ComplianceAsCode v0.1.83 added **SP 800-171r3 (CUI) profiles for RHEL 8, 9 and 10 only**. Fedora has none (https://github.com/ComplianceAsCode/content/releases).

### How OpenHATOS fits

- OpenHATOS is **software**, so it is not itself "CMMC certified". When a DIB customer uses it to manage endpoints that handle CUI, it becomes a **Security Protection Asset** inside the customer's assessment scope (32 CFR 170.19). That is the project's interpretation.
- The product should provide a **CMMC Level 2 / SP 800-171r2 mapping** of the requirements it helps meet, and a Rev. 3 mapping alongside it. The table below lists them.

*This mapping is the project's own draft. Check each item against SP 800-171r2 (https://csrc.nist.gov/pubs/sp/800/171/r2/upd1/final) and the CMMC assessment guide before giving it to a customer.*

| SP 800-171 r2 requirement | OpenHATOS capability |
|---|---|
| 3.1.10 / 3.1.11 session lock and termination | GNOME idle-lock policy (dconf locks) |
| 3.1.12 / 3.1.13 remote access monitoring and crypto | WireGuard mesh (see the FIPS caveat), mTLS |
| 3.3.1 / 3.3.2 audit | auditd policy, server audit log |
| 3.4.1 / 3.4.2 baselines and settings | Declarative policy, drift remediation |
| 3.4.6 / 3.4.8 least functionality, allowlisting | RPM and Flatpak allowlists and blocklists |
| 3.4.9 user-installed software | dnf5 and Flatpak remote policy |
| 3.5.3 MFA | Admin MFA; PIV/smart-card login policy |
| 3.8.6 / 3.13.16 CUI at rest | LUKS2 + TPM, with recovery-key escrow |
| 3.13.11 FIPS-validated crypto | FIPS mode build; crypto-policy reporting |
| 3.14.1 flaw remediation | dnf5 / fwupd remediation with SLAs |

## 3. FedRAMP and DoD Impact Levels (hosted `mdm-api`)

- **FedRAMP 20x.** Phase 4 began in Oct 2026, with a Class D pilot and the closeout of Rev5. New Rev5 certifications are expected to stop around Jul 2027. Source: https://www.fedramp.gov/20x/.
- **DoD Impact Levels** are defined in the Cloud Service Provider SRG, which replaced the Cloud Computing SRG.
  - **IL2**: public or non-critical information. FedRAMP Moderate is accepted.
  - **IL4**: CUI. FedRAMP High is accepted, plus DoD-specific requirements.
  - **IL5**: higher-sensitivity CUI and unclassified NSS. Adds CNSSI 1253 overlays and physical separation.
  - **IL6**: SECRET.
  - Sources (secondary): https://www.schellman.com/blog/federal-compliance/the-dod-csp-srg-and-dod-mo-srg and https://cloudsecurityalliance.org/blog/2023/01/26/what-are-the-dod-cloud-computing-security-assessment-requirements.
- **Recommendation.** For DoD use, the realistic path is **customer-hosted (Mission Owner) deployment** on an accredited IL4/IL5 Kubernetes platform such as Platform One or Big Bang. In that case the Mission Owner SRG and the customer's ATO apply, not FedRAMP. A hosted OpenHATOS SaaS that stores DIB customers' CUI or security data would need FedRAMP Moderate or an equivalent under DFARS 7012.

See [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements) §F.
