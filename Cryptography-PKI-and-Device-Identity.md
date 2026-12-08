# Cryptography, PKI and Device Identity

> Report section. ← [Checklists, SCAP, OSCAL and Tooling](Checklists-SCAP-OSCAL-and-Tooling) · Next: [OpenHATOS Compliance Requirements](OpenHATOS-Compliance-Requirements) · Hub: [Compliance Overview](Compliance-Overview)

## 1. FIPS 140-3

- **FIPS 140-3** (22 Mar 2019) is the current standard for cryptographic modules. https://csrc.nist.gov/pubs/fips/140-3/final
- **All FIPS 140-2 certificates moved to the Historical list on 21 Sep 2026.** A Historical module may be used only in existing systems, never in new procurements. https://csrc.nist.gov/projects/cryptographic-module-validation-program
- Where the requirement comes from:
  - SP 800-53 **SC-13** names "FIPS-validated cryptography and NSA-approved cryptography" ([SP 800-53r5](Ref-NIST-SP-800-53r5), p. 309).
  - SP 800-171 **3.13.11** applies it to CUI.
  - The RHEL STIGs include a **CAT I** rule that requires FIPS mode.
  - The NCP checklist form has a FIPS 140-2/140-3 field ([SP 800-70r5](Ref-NIST-SP-800-70r5), p. 26).
  - For NSS, CNSSP 15 adds CNSA and CNSA 2.0.
- The [DoW OT SRG](Ref-DoW-Control-Systems-OT-SRG-V2) is an exception. It does not require FIPS 140, and it allows cryptography only after performance testing.

### The OpenHATOS decision: pure-Rust TLS versus FIPS

[AGENTS.md](https://github.com/OpenHATOS/mdm/blob/main/AGENTS.md) requires pure-Rust TLS (`rustls`) and bans `openssl-sys`. For FIPS, rustls uses the **`aws-lc-rs` FIPS provider** (the `fips` feature, `aws-lc-fips-sys`). AWS-LC is a C and assembly library. It is not `openssl-sys`, but it is also **not pure Rust**.

- AWS-LC holds FIPS 140-3 certificates **#4631**, **#5146** and **#5595**. **AWS-LC FIPS 3.0** includes **ML-KEM**.
  - https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4631
  - https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5595
  - https://aws.amazon.com/blogs/security/aws-lc-fips-3-0-first-cryptographic-library-to-include-ml-kem-in-fips-140-3-validation
- The rustls FIPS manual cites certificate #4816 and warns that newer aws-lc-rs versions may still be pending validation: https://docs.rs/crate/rustls/latest/source/src/manual/fips.rs.

**Recommendation (needs a maintainer decision):**
- Keep the default build pure Rust.
- Add an **opt-in `fips` build** that uses rustls with aws-lc-rs FIPS, restricted to TLS 1.2/1.3 with approved suites (no ChaCha20).
- Document the exact CMVP certificate and operational environment that covers the pinned `aws-lc-fips-sys` version.
- Claim **140-3 only**.

On endpoints, report FIPS state as a posture attribute: `/proc/sys/crypto/fips_enabled` and the active `update-crypto-policies` policy. On RHEL 10, FIPS mode can only be enabled at install time.

## 2. WireGuard is not FIPS-approved

- WireGuard uses Curve25519/X25519, ChaCha20-Poly1305 and BLAKE2s. None of these are FIPS-approved for key agreement, encryption or hashing.
  - Red Hat proposed a kernel patch, "wireguard: disable in FIPS mode" (RHEL BZ 1940794).
  - RHEL 10 documentation says "the ChaCha20 algorithm is not FIPS-approved".
  - WireGuard is a Technology Preview in RHEL 9: https://docs.redhat.com/en/documentation/Red_Hat_Enterprise_Linux/9/html/configuring_and_managing_networking/assembly_setting-up-a-wireguard-vpn_configuring-and-managing-networking.
- **What this means for the OpenHATOS mesh ([RFC-0001](RFC-0001-Private-Access-Mesh-MagicDNS-TLS)):**
  1. In a FIPS or "CUI-strict" profile, the policy engine flags WireGuard as **non-FIPS**.
  2. It then offers an **IPsec/IKEv2** alternative (libreswan in FIPS mode, [SP 800-77r1](https://csrc.nist.gov/pubs/sp/800/77/r1/final)), or TLS 1.3 tunnelling with approved suites.
  3. Otherwise it requires an explicit risk acceptance, recorded as a POA&M entry.
- For DoD use, a VPN feature should also follow the **VPN SRG** and the NIAP **PP-Module for VPN Client v3.0** ([DoD Policy, RMF and Zero Trust](DoD-Policy-RMF-and-Zero-Trust)).

## 3. Post-quantum transition

- **FIPS 203** (ML-KEM), **FIPS 204** (ML-DSA) and **FIPS 205** (SLH-DSA) became final on 13 Aug 2024: https://csrc.nist.gov/pubs/fips/203/final. SP 800-227 (KEM recommendations) became final in Sep 2025. HQC was selected as a fifth algorithm in March 2025.
- **NIST IR 8547** became final on **27 Oct 2026**: https://csrc.nist.gov/pubs/ir/8547/final. Its timeline:
  - Quantum-vulnerable algorithms are **deprecated after 2030 and disallowed after 2035**. This covers RSA, ECDSA, EdDSA, DH and ECDH.
  - High-impact and high-value systems must use PQC key establishment by **31 Dec 2030** and PQC signatures by **31 Dec 2031** (EO 14412, OMB M-26-15).
  - Agencies must support **TLS 1.3 by 2 Jan 2030**.
  - Hybrid modes are allowed during the transition.
  - AES-128 or stronger is adequate.
- The same 2030 and 2035 timeline appears in [SP 800-238](Ref-NIST-SP-800-238) (p. 6).
- On the Fedora side, F45 ships OpenSSL 4.0, and crypto-policies enable ML-KEM and ML-DSA: https://fedoraproject.org/wiki/Changes/OpenSSL40.
- **OpenHATOS tasks:**
  - Keep a **cryptographic inventory** of each device as a posture item.
  - Make `mdm-api` ready for hybrid `X25519MLKEM768` TLS once the FIPS provider supports it.
  - Plan ML-DSA, or dual signatures, for policy bundles and agent updates.
  - Document that TPM 2.0 identity keys (RSA or ECC) cannot be post-quantum today.
  - Move server-side escrow wrapping keys to ML-KEM. LUKS2 AES-256-XTS is already post-quantum adequate.

## 4. TLS and key management

- **SP 800-52r2** (TLS) requires TLS 1.3 support. A planning note says r3 is coming: https://csrc.nist.gov/pubs/sp/800/52/r2/final.
- **SP 800-57 Pt 1 r5** is final. r6 is a draft from Dec 2025 that adds PQC and Ascon: https://csrc.nist.gov/pubs/sp/800/57/pt1/r6/ipd.
- The certificate practices in [SP 1800-16](Ref-NIST-SP-1800-16) set these defaults:

| Policy | Default |
|---|---|
| Validity | One year or less. For short-lived certificates, renew at 80% of the lifetime. |
| Algorithms | ECDSA P-256 or stronger, or RSA-2048 or stronger. SHA-256 or stronger. No wildcards. |
| Inventory | Every certificate, with its owner, location, KU/EKU, and issuing CA |
| Monitoring | Alerts at 90, 60 and 30 days, then escalation |
| Crypto-agility | Ability to replace all certificates within 2 days, by issuer or algorithm |
| Logging | Chain of custody for each key and certificate |
| Trust | Relying parties trust only the CAs they need. The agent pins the MDM CA. |
| Protocols | SCEP, ACME and EST |

## 5. Device identity, attestation and keys

| Requirement | Source | OpenHATOS design |
|---|---|---|
| Authenticate each device with bidirectional cryptography before it connects | IA-3(1) ([800-53r5](Ref-NIST-SP-800-53r5), p. 135) | mTLS using a TPM-resident key |
| Attest the device's configuration and known operating state | IA-3(4) (p. 136); [SP 1800-19](Ref-NIST-SP-1800-19) | TPM2 quote and event log, checked against known-good values for each model |
| Release keys only to trusted hosts | [SP 1800-19](Ref-NIST-SP-1800-19) pp. 30, 51–55 | Attestation gates certificate renewal, mesh admission and 802.1X |
| Store keys in hardware | SC-28(3) (p. 317), which names the TPM | Non-exportable TPM keys; LUKS2 sealed to PCR policy |
| Key escrow for availability | SC-12(1) (p. 308): "A forgotten passphrase is an example" | LUKS2 recovery-key escrow in `mdm-api`, encrypted with a key held in an HSM or KMS |
| Four-eyes approval for sensitive admin actions | [SP 1800-19](Ref-NIST-SP-1800-19) p. 22; AC-3(2) | Two approvers for recovery-key retrieval, wipe and mass revocation |
| Offline root CA; issuing CA in an HSM | [SP 1800-19](Ref-NIST-SP-1800-19) pp. 43–44 | Deployment guide for the Helm chart |
| DoD PKI, CAC and PIV | DoDI 8520.02/.03; IA-2(12); ZT 2.1.2 | Admin login by X.509 client certificate; device enrollment from an external CA (EST, SCEP or ACME) |
| Wi-Fi device authentication | [SP 800-153](Ref-NIST-SP-800-153); AC-18(1), IA-3 | 802.1X EAP-TLS using the TPM identity |
| Admin authentication assurance | SP 800-63-4 (final Jul 2025) | AAL2/AAL3 with phishing-resistant authenticators (WebAuthn or PIV) |
