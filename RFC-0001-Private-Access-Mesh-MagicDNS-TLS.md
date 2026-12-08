# RFC-0001: Private Access Mesh, MagicDNS, and Internal TLS Certificates

- **Status:** Proposed
- **Target Milestone:** [Milestone 6: F45 Phase 6: Private Access Mesh, MagicDNS & TLS](https://github.com/OpenHATOS/mdm/milestone/6)
- **Tracking Issues:** [#34](https://github.com/OpenHATOS/mdm/issues/34), [#35](https://github.com/OpenHATOS/mdm/issues/35), [#36](https://github.com/OpenHATOS/mdm/issues/36), [#37](https://github.com/OpenHATOS/mdm/issues/37), [#38](https://github.com/OpenHATOS/mdm/issues/38), [#39](https://github.com/OpenHATOS/mdm/issues/39), [#40](https://github.com/OpenHATOS/mdm/issues/40)
- **Target Client Baseline:** Fedora Workstation 45 (Linux 7.2, kernel WireGuard, `nftables`/`firewalld`, `systemd-resolved`, `update-ca-trust`, `systemd-creds`)

---

## 1. Summary

This RFC specifies a Tailscale-style private access overlay (**MDM Mesh / ZTNA**) integrated directly into `OpenHATOS/mdm`. System administrators define declarative, **posture-gated access grants** in `mdm-api` / `web/` to grant enrolled devices private access to internal organizational resources, complete with:

1. **Peer-to-peer WireGuard overlay tunnels** with NAT traversal and a stateless encrypted relay (`mdm-relay`).
2. **Posture-gated Access Grants** evaluated directly against live MDM compliance state (security advisories, disk encryption, Secure Boot/SELinux).
3. **MagicDNS** via a local stub resolver and `systemd-resolved` split-DNS so internal hosts and services are addressed by memorable names (`*.corp.internal`) without leaking internal queries to public DNS.
4. **Automatic short-lived TLS certificates** issued by an MDM-managed internal CA trusted automatically by enrolled endpoints, with optional public ACME (DNS-01) support.

---

## 2. Motivation & Landscape Analysis

### Why Integrate Private Access into MDM?

Enterprise endpoint teams increasingly reject running separate, disconnected agents for MDM, VPN/ZTNA, and posture checking (`OpenHATOS/EEP.wiki` single-agent imperative). Because `OpenHATOS/mdm` already owns:

- **Hardware-backed device identity** (TPM 2.0 + mTLS, [#14](https://github.com/OpenHATOS/mdm/issues/14)),
- **Signed policy delivery** (Ed25519 `DeviceSpec`, [#15](https://github.com/OpenHATOS/mdm/issues/15)),
- **Live security posture** (`dnf5` CVEs, LUKS2/Stratis encryption [#22](https://github.com/OpenHATOS/mdm/issues/22), Secure Boot/SELinux [#23](https://github.com/OpenHATOS/mdm/issues/23)), and
- **OS & browser CA trust stores** (`update-ca-trust` [#29](https://github.com/OpenHATOS/mdm/issues/29), Firefox/Chromium `ImportEnterpriseRoots` [#30](https://github.com/OpenHATOS/mdm/issues/30)),

embedding private access directly into `mdm-serviced` and `mdm-api` eliminates glue code and makes **zero-trust posture-gated access** a first-class primitive.

### Comparison Against Existing Solutions

| Solution | Data Plane | Self-Hosted Control Plane | MagicDNS | Automatic TLS | Native MDM Posture | License / Language |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Tailscale** | WireGuard + ICE/DISCO + DERP | Proprietary SaaS | Yes (`100.100.100.100`) | Public Let's Encrypt (CT-logged) | External integrations | Go; BSD-3-Clause clients / proprietary server |
| **Headscale** | WireGuard (Tailscale clients) | Yes (Go) | Yes | Via Tailscale client | Limited | Go; BSD-3-Clause |
| **NetBird** | WireGuard + ICE/STUN/TURN | Yes (Go) | Yes (group nameservers) | Control-plane only | Built-in posture | Go; BSD-3-Clause |
| **Firezone** | WireGuard (Gateway ZTNA) | Cloud control plane | Gateway DNS | MDM X.509 device trust | Strong | Rust; source-available |
| **Nebula** | Noise Protocol | Lighthouses + PKI (CLI) | Optional | Overlay identity PKI | Cert groups | Go; MIT |
| **OpenHATOS MDM Mesh** | Kernel WireGuard + `mdm-relay` | Yes (`mdm-api`, AGPL-3.0) | Yes (`systemd-resolved`) | **MDM Internal CA** (+ optional public ACME) | **Native (`DeviceStatus`)** | **Rust** (`MIT OR Apache-2.0` client / `AGPL-3.0-or-later` server) |

---

## 3. Architecture Overview

```mermaid
flowchart LR
    subgraph ControlPlane["Control Plane (AGPL-3.0-or-later)"]
        API["mdm-api\nPolicy Compiler + Internal CA"]
        PG[(PostgreSQL)]
        WEB["web/ (Nuxt 3)\nGrants, MagicDNS & Certs UI"]
        RELAY["mdm-relay\nSTUN + Encrypted WS Relay"]
        WEB <--> API
        API <--> PG
    end

    subgraph Workstation["Fedora Workstation 45 Client"]
        AGENT["mdm-serviced\nNetlink WG + nftables + MagicDNS Stub"]
        WG["wg-mdm0\n(Kernel WireGuard)"]
        RES["systemd-resolved\n(~corp.internal split-DNS)"]
        TRUST["update-ca-trust +\nFirefox/Chromium Policies"]
        AGENT --> WG
        AGENT --> RES
        AGENT --> TRUST
    end

    subgraph InternalNet["Org Internal Network / VPC"]
        GW["Enrolled Subnet Gateway\nor Internal Service Node"]
    end

    AGENT <-->|"mTLS Sync / SSE Map\n& Cert Issuance"| API
    WG <-->|"Direct P2P WireGuard UDP"| GW
    WG -.->|"Encrypted Fallback"| RELAY
    RELAY -.->|"Encrypted Fallback"| GW
```

### Separation of Planes

- **Control Plane (`mdm-api`):** Authenticates enrolled devices, stores groups/resources/grants, evaluates live `DeviceStatus` posture, compiles minimal per-device **Signed Network Maps**, and operates the org's intermediate X.509 CA. **Never sees or routes user data traffic.**
- **Data Plane (Kernel WireGuard + `mdm-relay`):** Direct peer-to-peer encrypted WireGuard tunnels (`wg-mdm0`) discovered via STUN/ICE, with automatic fallback to `mdm-relay` (which forwards only WireGuard ciphertext).
- **Provider Abstraction:** `mdm-api` defines a `MeshProvider` trait so the native Rust implementation is the default while still permitting optional external adapters (e.g., NetBird or Headscale) if an organization already runs them.

---

## 4. Data Model (`mdm-core` & `mdm-api`)

Tracked in [#34](https://github.com/OpenHATOS/mdm/issues/34).

- **`MeshNodeConfig`**:
  - `device_id: DeviceId`
  - `wg_public_key: [u8; 32]` (private key generated on-device, sealed with `systemd-creds`, never leaves host)
  - `overlay_ipv4: Ipv4Addr` (allocated from `100.64.0.0/10` RFC 6598 CGNAT space)
  - `overlay_ipv6: Ipv6Addr` (allocated from org ULA prefix `fd7a::/48`)
  - `dns_label: String` (sanitized hostname, unique per org zone)
  - `advertised_cidrs: Vec<IpNet>` (requires explicit admin approval before routing)
  - `endpoints: Vec<SocketAddr>` (discovered local + STUN reflexive candidates)
- **`PrivateResource`**:
  - `id: Uuid`, `name: String` (e.g., `postgres-prod`)
  - `dns_alias: Option<String>` (e.g., `db.prod.corp.internal`)
  - `target: ResourceTarget` (`Node(DeviceId)` | `SubnetCidr { gateway_group, cidr }`)
- **`PosturePredicate`**:
  - `require_compliant: bool`
  - `require_disk_encrypted: bool`
  - `require_secure_boot: bool`
  - `require_selinux_enforcing: bool`
  - `max_unapplied_severity: Option<AdvisorySeverity>`
- **`AccessGrant`**:
  - `id: Uuid`, `name: String`
  - `src_groups: Vec<String>`
  - `dst_resources: Vec<Uuid>`
  - `allowed_ports: Vec<PortRange>` (TCP/UDP/ICMP)
  - `posture: PosturePredicate`
  - `expires_at: Option<DateTime<Utc>>` (supports just-in-time / time-boxed access)

---

## 5. Policy Compilation & Posture-Gated Enforcement

Tracked in [#35](https://github.com/OpenHATOS/mdm/issues/35) and [#36](https://github.com/OpenHATOS/mdm/issues/36).

1. **Server-Side Compilation (`mdm-api`):**
   - On every grant edit, group change, or `DeviceStatus` update, `mdm-api` evaluates `AccessGrant` predicates against live posture for each device.
   - If a workstation fails a grant's `PosturePredicate` (for example, an unapplied `Critical` CVE appears or SELinux drops out of enforcing mode), the target peer/subnet is immediately omitted from both the workstation's and the destination resource's compiled **Network Map**.
   - Each Network Map is wrapped in an Ed25519-signed envelope with a monotonic revision number (reusing [#15](https://github.com/OpenHATOS/mdm/issues/15)) and pushed via long-poll / SSE.
2. **Client-Side Enforcement (`mdm-serviced`):**
   - Applies peer keys, endpoints, and `AllowedIPs` to kernel interface `wg-mdm0` via Netlink (no external `wg` binary shelling).
   - Enforces per-grant port/protocol rules on `wg-mdm0` using a dedicated `nftables` table (`inet mdm_mesh`), cooperating cleanly with `firewalld` ([#24](https://github.com/OpenHATOS/mdm/issues/24)).
   - Default-deny: traffic on `wg-mdm0` not matching an active grant is dropped locally before leaving the host and verified again at the destination peer.

---

## 6. NAT Traversal & Encrypted Relay (`mdm-relay`)

Tracked in [#37](https://github.com/OpenHATOS/mdm/issues/37).

- `mdm-serviced` performs lightweight STUN probing against `mdm-relay` to discover reflexive UDP endpoints and exchanges candidates via `mdm-api`.
- Connections initialize over `mdm-relay` (TLS 1.3 WebSocket via `rustls`) for sub-second startup while background UDP hole-punching upgrades the tunnel to a direct P2P WireGuard path whenever possible.
- `mdm-relay` authenticates clients using short-lived mesh tokens issued by `mdm-api` and forwards only opaque WireGuard ciphertext.

---

## 7. MagicDNS on Fedora Workstation 45

Tracked in [#38](https://github.com/OpenHATOS/mdm/issues/38).

- Each organization configures a private DNS suffix (default: `<org>.internal`, e.g., `corp.internal`).
- `mdm-serviced` runs an in-process, read-only DNS stub resolver bound to a dedicated overlay address on `wg-mdm0` (e.g., `100.100.100.100:53`), serving `A`, `AAAA`, `PTR`, and `SRV` records directly from the signed Network Map:
  - `<hostname>.<org>.internal` → device overlay IPv4/IPv6
  - `<resource-alias>.<org>.internal` → target node IP or gateway-routed private IP
- `mdm-serviced` registers the stub resolver with Fedora 45's **`systemd-resolved`** over D-Bus (`org.freedesktop.resolve1.Manager`):
  - `SetLinkDNS(wg-mdm0, [100.100.100.100])`
  - `SetLinkDomains(wg-mdm0, [(~<org>.internal, routing_only=true)])`
- Because the domain is registered as **routing-only**, public DNS queries never touch `mdm-serviced`, and internal `<org>.internal` queries never leak to public or ISP DNS resolvers.

---

## 8. Automatic TLS Certificates

Tracked in [#39](https://github.com/OpenHATOS/mdm/issues/39).

### Primary Mode: MDM-Native Internal CA (Recommended Default)

- `mdm-api` hosts an org intermediate CA (pure Rust `rcgen` + `rustls`, sharing PKI primitives with [#14](https://github.com/OpenHATOS/mdm/issues/14)) whose root CA is automatically deployed to enrolled Fedora 45 workstations via:
  - `/etc/pki/ca-trust/source/anchors/` + `update-ca-trust extract` ([#29](https://github.com/OpenHATOS/mdm/issues/29))
  - Firefox & Chromium `ImportEnterpriseRoots` managed policies ([#30](https://github.com/OpenHATOS/mdm/issues/30))
- Devices request short-lived (24h–7d) leaf TLS certificates via `POST /api/v1/mesh/certs` (or an embedded ACME endpoint):
  - `mdm cert issue grafana.corp.internal`
  - `mdm-api` verifies that the authenticated device owns the MagicDNS FQDN or is an authorized host for that `PrivateResource`.
  - `mdm-serviced` stores private keys with strict permissions and automatically renews certificates before expiry.
- **Advantages over public Let's Encrypt:** Zero public Certificate Transparency (CT) log leakage of internal hostnames, works with private `.internal` TLDs, and works in air-gapped/offline environments.

### Optional Mode: Public ACME (DNS-01)

- For organizations that want unmanaged/BYOD browsers to trust internal HTTPS services on a real domain (e.g., `*.mesh.example.com`), `mdm-api` can optionally broker ACME DNS-01 challenges against a configured DNS provider (e.g., Cloudflare) on behalf of authorized nodes.

---

## 9. Security, Safety & Quality Constraints

- **`unsafe_code = "forbid"`** across all Rust crates (`mdm-core`, `mdm-service`, `mdm-api`, `mdm-relay`).
- **Pure-Rust TLS (`rustls`)** everywhere; zero `openssl-sys` dependencies.
- **Zero-trust verification:** Network Maps are Ed25519-signed; mTLS authenticates all control-plane calls; WireGuard private keys never leave the device.
- **Auditability:** All grant changes, subnet approvals, posture-triggered revocations, and TLS certificate issuances emit structured audit events ([#33](https://github.com/OpenHATOS/mdm/issues/33)).
- **Testing:** End-to-end multi-VM WireGuard, MagicDNS, posture revocation, and internal TLS tests run exclusively inside isolated QEMU/KVM Fedora 45 VMs (`just e2e-qemu`), never mutating host networking.

---

## 10. Implementation Roadmap (Milestone 6)

1. [#34](https://github.com/OpenHATOS/mdm/issues/34) — Mesh node, private resource, and posture-gated grant schema (`mdm-core` + `mdm-api` migrations)
2. [#35](https://github.com/OpenHATOS/mdm/issues/35) — WireGuard coordination plane and posture-aware Network Map compiler (`mdm-api`)
3. [#36](https://github.com/OpenHATOS/mdm/issues/36) — Kernel WireGuard (`wg-mdm0`) + `nftables` grant enforcement (`mdm-serviced`, `mdm-cli`, `mdm-gui`)
4. [#37](https://github.com/OpenHATOS/mdm/issues/37) — Lightweight Rust encrypted relay & STUN service (`mdm-relay` + Helm chart)
5. [#38](https://github.com/OpenHATOS/mdm/issues/38) — MagicDNS local stub resolver and `systemd-resolved` split-DNS
6. [#39](https://github.com/OpenHATOS/mdm/issues/39) — Internal ACME / short-lived TLS CA and `mdm cert` provisioning
7. [#40](https://github.com/OpenHATOS/mdm/issues/40) — Private Access, MagicDNS, Subnet Gateway, and TLS Certs UI (`web/`)
