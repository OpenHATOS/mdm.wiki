# NIST SP 1800-19: Trusted Cloud: VMware Hybrid Cloud IaaS

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *Trusted Cloud: Security Practice Guide for VMware Hybrid Cloud Infrastructure as a Service (IaaS) Environments* (Volumes A–C) |
| Number | NIST SP 1800-19, final |
| Authors | M. Bartock, D. Dodson, M. Souppaya (NIST) with Dell/EMC, Gemalto, HyTrust, IBM, Intel, RSA, VMware and K. Scarfone |
| Date | April 2022 |
| Pages | 202 |
| DOI | https://doi.org/10.6028/NIST.SP.1800-19 |
| Project page | https://www.nccoe.nist.gov/projects/trusted-cloud-vmware-hybrid-cloud-iaas-environments |
| Wiki copy | [NIST.SP.1800-19.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.1800-19.pdf) |

Page numbers on this page are PDF page numbers.

## Summary

SP 1800-19 shows how **trusted compute pools** keep cloud workloads on verified hardware in approved locations. The pools rest on **hardware roots of trust**: Intel TXT measured launch plus a TPM. The protection holds while workloads run and while they migrate between an on-premises VMware cloud and IBM Cloud.

The solution has these parts:
- measured-launch attestation against "Good Known Host" values;
- asset or geolocation tags provisioned into the TPM;
- workload encryption whose keys are **released only on trusted, correctly tagged hosts**;
- key management in FIPS 140-validated HSMs (KMIP), controlled by the organization;
- MFA and **four-eyes approval** for administrators;
- configuration-compliance scanning against hardening templates and **DISA STIGs**;
- micro-segmentation and central logging.

It builds on NISTIR 7904. The setting is the data center, not endpoints. The attestation and key-release pattern still carries over directly to TPM-based device posture.

## Key definitions (Appendix C, p. 67)

- **Attestation:** "The process of providing a digital signature for a set of measurements securely stored in hardware, and then having the requester validate the signature and the set of measurements."
- **Hardware root of trust:** "An inherently trusted combination of hardware and firmware that maintains the integrity of information."
- **Trusted compute pool:** a group of hardware "tagged with specific and varying security policies".

## Threats and mitigations (Table 3-1, pp. 21–23)

| Threat | Mitigation |
|---|---|
| BIOS or VMM tampering | Measure at boot and compare with clean-room or Good Known Host values |
| Unauthorized admin access | Two-factor authentication with a cryptographic token, least privilege, monitoring |
| Destructive admin change | A "secondary approval workflow" (the four-eyes principle) |
| Configuration drift | Continuous monitoring against hardening templates |
| Key interception | FIPS 140-validated, KMIP-compliant key management in an HSM |
| Untrusted location | Run only on known-good servers in authorized locations |
| Data exposure in transit | "end-to-end encryption with mutual authentication" |

## Control mapping (Appendix A, pp. 59–62)

Table A-1 is labelled "Rev. 5", but some of its titles use Rev. 4 wording. It lists these controls:
- AC-3, AC-4, AC-17, AC-20
- AU-2 through AU-12
- CA-7
- CM-3, CM-4, CM-8, CM-9, CM-10
- IA-2 through IA-5, IA-7
- MA-2 through MA-6
- RA-3, RA-5
- SA-18 (in Rev. 5 this moved to **SR-9/SR-10**)
- SC-2, SC-3, SC-7, SC-8, SC-12, SC-13, SC-15, SC-16, **SC-28**
- SI-2, SI-4, **SI-7**

The CSF mapping includes PR.DS-6 (integrity checking).

## Relevance to OpenHATOS

The items below are derived by the project. On Fedora laptops, the counterparts of Intel TXT are UEFI Secure Boot, TPM 2.0 measured boot (PCRs plus the event log) and fwupd HSI.

1. **Remote attestation as a posture input** (SI-7, IA-3(4)):
   - The agent sends a TPM2 quote over the firmware, Secure Boot, boot loader and UKI PCRs, together with the event log.
   - The quote is signed by an attestation key bound to the enrolled identity.
   - `mdm-api` compares the values with known-good baselines for each model and OS version.
2. **Attestation-gated access.** Attestation decides mTLS certificate renewal, admission as a WireGuard mesh peer and issuance of the Wi-Fi 802.1X certificate. This is the device version of "decrypt only on a trusted host".
3. **LUKS2 sealed to TPM PCR policy** (SC-28(3)). Escrowed recovery keys are encrypted under keys the organization controls, in an HSM or KMS, and are never stored in plaintext.
4. **Four-eyes approval** for these actions:
   - recovery-key retrieval;
   - remote wipe;
   - mass revocation;
   - changes to CA trust.
5. **Offline root CA** in hardware, with an issuing CA in an HSM or KMS. The Helm docs should describe how to set this up.
6. **Deny-by-default mesh ACLs.** Denied flows generate events (AC-4, SC-7).

See [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity) and [DoD Policy, RMF and Zero Trust](DoD-Policy-RMF-and-Zero-Trust) (Device pillar).
