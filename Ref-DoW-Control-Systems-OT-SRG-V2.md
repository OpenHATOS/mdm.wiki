# DoW Control Systems / Operational Technology SRG, Version 2

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *DoW Control Systems/Operational Technology Security Requirements Guide* |
| Version | Version 2. No V#R# release number is given. |
| Issuer | Department of War (formerly DoD), DoW CIO. "Developed by the RMF TAG Secretariat and **not DISA**" (§1.5, p. 8). DISA hosts it on DoW Cyber Exchange. |
| Date | Cover date 27 Feb 2026. Cleared for open publication 28 Apr 2026. |
| Pages | 221 (i–ii + 1–218) |
| Distribution | Unclassified, cleared for open publication. No lettered distribution statement was found. |
| Source | https://dl.dod.cyber.mil/wp-content/uploads/external/pdf/U_Control%20Systems_OT_V2_SRG.pdf |
| Wiki copy | [DoW_Control_Systems_OT_SRG_V2.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/DoW_Control_Systems_OT_SRG_V2.pdf) |

Page numbers are the printed numbers. The PDF page number is the printed number plus 3.

## Summary

This SRG is the Department of War's umbrella security guide for **all operational technology and industrial control systems**. That covers SCADA, DCS, PLCs, facility-related control systems, medical systems and **weapon systems**, from Unclassified up to TOP SECRET (SCI is excluded) (p. 2).

It is **not a typical DISA SRG**. It has no SRG IDs, CCIs, CAT severities, check or fix text, or XCCDF (pp. 1–2, 8). It has three layers instead:
1. A **NIST CSF 1.1 profile** that rates each subcategory against five mission objectives (availability, integrity, human safety, environmental safety, physical security), with tiers for Low, Moderate and High criticality (§2.2).
2. Written reasons for each high-priority rating (§2.3).
3. Tables that map FIPS 200 "basic" requirements and SP 800-82-derived "derived" requirements to **SP 800-53** controls (§3.4, Tables 1-1 to 1-18).

The guide puts **availability and safety ahead of confidentiality**. Patches, cryptography, IDS and authentication are to be applied only after testing shows they will not disrupt the physical process. It cites **SP 800-82 Rev. 2** and **CSF 1.1**, not 800-82r3 or CSF 2.0. Overlays for specific OT types are described as "forthcoming" (p. 3).

## Governance

- Authority: DoWI 8510.01 (RMF) and DoWI 8500.01. Systems are categorized under **CNSSI 1253**, and SP 800-53 controls apply "regardless of whether they are National Security Systems (NSS) or non-NSS" (p. 186).
- Uses the five-level **UFC 4-010-06** architecture, not Purdue (p. 13).
- Authorization options include ATO, Assess Only and **type authorization** (pp. 16–17).
- Transition: new assessments use V2 right away. Systems already under continuous monitoring must submit a POA&M within 30 days (p. 9).

## Requirement themes most relevant to managed endpoints

| Theme | Reference | Requirement |
|---|---|---|
| Unattended patching is dangerous | p. 1 | A NASA case: a patch reboot stopped oven monitoring, and a fire went undetected for 3.5 hours. |
| Patch testing | SI 1.6, p. 209 | "adequately test the patch to determine the acceptability of its side effects" |
| Rollback and fail-safe | PR.IP-1/3, pp. 39–47 | Keep previous baselines "to allow for rollback"; define "fail-to-known state procedures"; use deny-all, permit-by-exception for software execution. |
| Change audit | Table 1-3, pp. 190–191 | "an auditable trail of reviews and approvals for all changes" |
| Unauthorized changes | DE.CM (High), pp. 55–58 | "Continually monitor for unauthorized configuration changes" |
| Host IDS | SI 1.5, p. 209 | Host IDS on "HMIs, SCADA servers, and engineering workstations" |
| Removable media | MP 1.7–1.8, p. 199 | Prohibit unauthorized media; "Incorporate policy management software to enforce media protection policy" |
| Portable devices | PE 1.10, p. 201 | "portable engineering workstations ... are never allowed outside of the control system/OT network" |
| Segmentation | §1.8, PR.AC-5, pp. 15–16, 33 | Separate from the corporate network at minimum; air gap "where feasible"; use a DMZ if the networks must talk. |
| Fail-safe operation | SC 1.5, p. 208 | Systems must not "depend entirely on the network to function" (SC-24). |
| Cryptography | SC 1.3, p. 207 | "if and only if they are deemed an appropriate solution after extensive performance testing" |
| Authentication | Table 1-7, p. 196 | IA-2, **IA-3** device authentication, no default passwords, MFA "where advisable". Compensating controls are allowed. |

The SRG never mentions mobile devices, MDM, Linux, FIPS 140, TPM or CAC.

## Relevance to OpenHATOS

This applies when Fedora hosts serve as **engineering workstations, HMI consoles or maintenance laptops** in an OT enclave. The design inputs below are the project's own conclusions; the SRG does not name them.

1. **An "OT mode" policy class.** It includes:
   - maintenance windows set by an operator;
   - no automatic reboot;
   - **report-only** enforcement;
   - staged test-ring rollout;
   - drift alerts with no automatic remediation.
2. **Two-person approval** for policy changes (AC-3(2)), versioned and signed policy bundles, and immutable audit (AU-10(1)).
3. **Air-gapped operation:**
   - on-prem only;
   - local mirrors for dnf, Flatpak and LVFS, or signed export/import bundles;
   - agents keep enforcing the last known good policy while offline (SC-24).
4. **The WireGuard mesh must never bridge OT and IT** (CA-3, CA-9).
5. **Posture checks:**
   - presence of a host IDS;
   - USB/media policy;
   - an "OT workstation" seen on a non-OT network (PE 1.10).
6. **Compliance reports** map to the SRG table and item numbers (for example "Table 1-5 item 1.7") and to CSF 1.1 subcategories. There are no CCIs to score.

See also [DISA STIGs and SRGs](DISA-STIGs-and-SRGs) and [DoD Policy, RMF and Zero Trust](DoD-Policy-RMF-and-Zero-Trust).
