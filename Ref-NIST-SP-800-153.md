# NIST SP 800-153: Guidelines for Securing Wireless LANs

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *Guidelines for Securing Wireless Local Area Networks (WLANs)* |
| Number | NIST SP 800-153 |
| Authors | Murugiah Souppaya (NIST), Karen Scarfone |
| Date | February 2012 |
| Pages | 24 |
| DOI | https://doi.org/10.6028/NIST.SP.800-153 |
| Landing page | https://csrc.nist.gov/pubs/sp/800/153/final |
| Wiki copy | [NIST.SP.800-153.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.800-153.pdf) |

Page numbers on this page are PDF page numbers. Printed page 1 is PDF page 8.

## Summary

SP 800-153 is a short guideline on IEEE 802.11 WLAN security. It covers both access points and the **client devices**, such as laptops, that connect to them. It collects the main recommendations of SP 800-48 and SP 800-97, and it takes precedence over them where they conflict (p. 8).

The guideline has two themes:
1. **Standardized, centrally managed security configurations.** This includes a policy for "dual-connected" clients.
2. **WLAN security monitoring.** This covers continuous monitoring and periodic assessment.

Appendix A maps the guidance to SP 800-53 **Rev. 3** controls. The document is from 2012 and does not cover WPA3 or 6 GHz.

## Key recommendations

1. Define standardized WLAN client configurations, then deploy and verify them automatically (pp. 6, 11).
2. Separate WLANs that have different security profiles, such as guest and internal (pp. 11–12).
3. Have an explicit **dual-connection policy**, for example wired and Wi-Fi at the same time, or several radios at once. Enforce it with automated preventive controls (pp. 12–13). "Non-technical controls are usually not effective enough" (p. 13).
4. **Disable unauthorized interfaces so that users cannot re-enable them**, and disable bridging (pp. 12–13).
5. Enforce "authorized network profiles and/or unauthorized profiles", including location-dependent rules (p. 13).
6. Keep clients compliant "at all times". Detect and correct unauthorized configuration changes centrally (pp. 7, 14).
7. Patch WLAN components at least as often as wired systems (p. 17).
8. Monitor continuously for rogue devices, weak protocols, unusual failed-join patterns, DoS and impersonation (p. 18).
9. Assess at least annually, and at least quarterly if continuous monitoring is incomplete (p. 19).

## Control mapping (Rev. 3 → Rev. 5)

The document lists AC-3, AC-4, **AC-18**, AC-19, AC-20, CA-2, CA-7, CM-6, AU-2, IA-2, **IA-3**, IA-5, IA-8, PE-18, RA-3, RA-5, SC-7, SC-8, SC-9, SI-2 and SI-4 (pp. 20–21).

In Rev. 5:
- SC-9 is merged into SC-8.
- Three AC-18 enhancements correspond directly to this guidance: (1) Authentication and Encryption, (3) Disable Wireless Networking, and (4) Restrict Configurations by Users.

## Relevance to OpenHATOS

Fedora laptops are the "WLAN client devices" this guideline addresses. Items marked *(derived)* are project inferences, not text from the PDF.

- **Declarative Wi-Fi profiles** (CM-6, AC-18):
  - Push NetworkManager profiles that set the SSID, 802.1X/EAP method, a pinned CA and WPA2/WPA3-Enterprise as the minimum.
  - Record a hash of each profile so drift can be detected.
- **Network allowlist and denylist.** Block or flag open, WEP and TKIP networks.
- **Dual-connection policy modes** `prohibit`, `allow-when-needed` and `allow` *(derived)*:
  - Enforce them with nftables or firewalld forwarding rules, `ip_forward=0`, and no bridges.
  - Report violations as posture findings.
- **Prevent users from re-enabling interfaces** *(derived)*. Use polkit restrictions on NetworkManager actions, and rfkill or module blacklisting for radios that are never authorized.
- **802.1X EAP-TLS using the TPM device identity** (IA-3) *(derived)*.
- **Patch cadence** for NetworkManager, wpa_supplicant, linux-firmware and the kernel, handled through dnf5 and fwupd policy.
- **Fleet WLAN posture report** for the annual and quarterly assessments (CA-2, CA-7).

See also [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity) and the Wireless STIG notes on [DISA STIGs and SRGs](DISA-STIGs-and-SRGs).
