# NIST SP 1800-16: Securing Web Transactions: TLS Server Certificate Management

> Part of the [Compliance Reference Library](Compliance-Reference-Library). Report hub: [Compliance Overview](Compliance-Overview).

| Field | Value |
|---|---|
| Title | *Securing Web Transactions: TLS Server Certificate Management* (Volumes A–D) |
| Number | NIST SP 1800-16, final |
| Authors | M. Akram, W. Barker, R. Clatterbuck, D. Dodson, B. Everhart, J. Gilbert, W. Haag, B. Johnson, A. Kapasouris, D. Lam, B. Pleasant, M. Raguso, M. Souppaya, S. Symington, P. Turner, C. Wilson (NCCoE with Venafi, DigiCert, F5, Symantec, Thales, MITRE) |
| Date | June 2020 |
| Pages | 432 (A: Executive Summary; B: Risks & Best Practices; C: Architecture; D: How-To) |
| DOI | https://doi.org/10.6028/NIST.SP.1800-16 |
| Project page | https://www.nccoe.nist.gov/projects/building-blocks/tls-server-certificate-management |
| Wiki copy | [NIST.SP.1800-16.pdf](https://raw.githubusercontent.com/wiki/OpenHATOS/mdm/compliance/pdfs/NIST.SP.1800-16.pdf) |

Page numbers on this page are PDF page numbers.

## Summary

SP 1800-16 is an NCCoE practice guide on managing TLS server certificates and their private keys at enterprise scale. It names three main risks:
1. outages from expired certificates;
2. server impersonation through fraudulent certificates or stolen keys;
3. slow recovery from a CA compromise or a broken algorithm, which the guide calls a lack of **crypto-agility**.

**Volume B** gives a reusable template of 20 certificate policies and maps them to CSF and SP 800-53. **Volume C** describes the reference architecture: a certificate manager, internal and public CAs, an HSM, ACME, Kubernetes cert-manager and TLS inspection.

TLS *client* certificates are out of scope (pp. 18, 143). OpenHATOS device mTLS certificates are therefore covered here only by analogy.

## Recommended policy defaults (Vol. B §5.1)

The guide shows suggested values in angle brackets, for example "<30>". Organizations may tighten or loosen them.

| Policy | Default | Page |
|---|---|---|
| Inventory fields | Subject, SANs, validity, issuer, key and signature algorithm, locations, owner, KU/EKU, and others. Offline and backup systems are included. | 37–38 |
| Ownership | Functional groups, not individuals | 38–39 |
| Approved CAs | An explicit list; at least two public CAs plus a backup internal CA | 39–40 |
| Validity | ≤ one year | 40–41 |
| Key length | RSA ≥ 2048, ECDSA ≥ 224 per SP 800-131A (use P-256 or larger today) | 41–42 |
| Wildcards | Not allowed | 42–43 |
| Automation | Automate enrollment, installation, monitoring and replacement "wherever possible" | 43–44 |
| Automated RA | Requesters must be authenticated, and requested names must match patterns | 44 |
| Renewal | At least 30 days before expiry. For lifetimes under 60 days, renew at 80% of the lifetime | 46–47 |
| Crypto-agility | "Replace all certificates on their systems within <2> days" | 47–48 |
| Monitoring | Notifications at 90, 60 and 30 days, with escalation | 49 |
| Logging | "a complete chain of custody" for keys and certificates | 49–50 |
| Relying parties | Trust only the CAs that are required | 52 |
| Protocols | REST, SCEP, ACME and EST | 56 |

Vol. C sends TLS server configuration to **SP 800-52** (p. 143). It also notes that TLS 1.3 forward secrecy rules out passive inspection (p. 186).

## Control mapping

Vol. B Table 2 (pp. 89–123) maps the policies to these controls:
- AC-1, AC-5, AC-6, AC-16
- AU-2, AU-3, AU-6, AU-12, AU-13
- CA-7
- CM-2, CM-3, CM-6, CM-8, CM-12
- CP-2, CP-13
- **IA-3, IA-4, IA-5, IA-9**
- IR-4
- RA-5
- SA-10
- **SC-8, SC-12, SC-17, SC-23**
- SI-4
- among others.

The CSF mappings in the guide use SP 800-53 Rev. 4 informative references.

## Relevance to OpenHATOS

The guide covers OpenHATOS's internal TLS server certificates directly, including the certificate for `mdm-api`. Device mTLS certificates follow it only by analogy.

1. **Certificate inventory in `mdm-api`** with the §5.1.1 fields. The agent reports the certificates and trust anchors present on the device, which the guide calls "configuration discovery ... via an authenticated connection or agent" (p. 54).
2. **Issuance policy:** validity of one year or less, renewal at 80% or less of lifetime, ECDSA P-256 or RSA-2048 at minimum, SHA-256 or stronger, and no wildcards. The FIPS-mode algorithm list is on [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity).
3. **Automated RA:**
   - Each enrollment request must be authenticated by TPM attestation or an existing mTLS identity.
   - The requested SAN must be bound to the device ID.
   - Admins can optionally approve first-time enrollments.
4. **Keys:**
   - Device keys are non-exportable and live in the TPM.
   - CA keys and the key that encrypts the escrow database are held in an HSM or KMS (p. 157).
5. **Monitoring:**
   - Reports at 90, 60 and 30 days.
   - Escalation for devices that are offline and have not renewed.
   - Metrics exported to the SIEM.
6. **Crypto-agility:**
   - A bulk re-issue action selected by issuer, algorithm or issue date, with a progress dashboard.
   - Rollover of the CA trust bundle.
7. **Revocation** with approval, plus a deny-list check at the mTLS layer.
8. **Trust minimization.** The agent pins the MDM CA for `mdm-api` connections and does not use the system's public CA bundle.
9. **Helm chart:** supports cert-manager `Certificate` resources or externally supplied secrets.

See [RFC-0001](RFC-0001-Private-Access-Mesh-MagicDNS-TLS) for the project's internal TLS design.
