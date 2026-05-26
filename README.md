[README.md](https://github.com/user-attachments/files/28264581/README.md)
# Aruba CX - Campus network with VSX and EVPN/VXLAN

A hands-on EVE-NG lab exploring a campus EVPN/VXLAN fabric using **Aruba CX** switches in VSX pairs — and the design tensions that come with combining VSX active-active redundancy with an EVPN/VXLAN overlay.

> **Purpose:** Validate whether a VSX+EVPN campus fabric can serve as a credible, interoperable extension of a DC spine-leaf overlay — for real requirements including L2 extension to the DC, WiFi client mobility, and per-department VRF segmentation. Companion lab to [evpn-vxlan-lab--arista-eve-ng](https://github.com/hans375-olo/evpn-vxlan-lab--arista-eve-ng).

---

## Background and Design Question

Aruba's validated campus design includes topologies with VSX pairs at the core and aggregation layers, but these do not include EVPN. Their DC design uses EVPN/VXLAN but without VSX on the spine tier. This lab deliberately sits in the overlap zone — asking whether the two can be meaningfully combined, and at what cost.

The requirements driving the question:

- **L2 extension to the DC** — DC already runs Arista EVPN/VXLAN spine-leaf; campus fabric should extend that overlay rather than terminate it
- **WiFi client mobility** — roaming clients crossing aggregation boundaries need L2 continuity; no Aruba equivalent of Cisco's LISP-based SD-Access
- **VRF segmentation** — per-department traffic isolation end to end, consistently modelled across campus and DC
- **Active-active redundancy** — VSX for dual-homed uplinks and fast failover at every layer

The core tension: **VSX and EVPN solve some of the same problems** (gateway redundancy, active-active forwarding), and combining them creates edge cases — particularly around the anycast VTEP design, BGP config sync via `vsx-sync`, and route-reflector placement.

---

## Topology

```
                    ┌─────────────────────────────────┐
                    │           CORE LAYER             │
                    │                                  │
                    │  ┌──────────┐  ┌──────────┐      │
                    │  │Core-01-1 ╠══╣Core-01-2 │      │  ← VSX pair
                    │  │10.255.255.0 │10.255.255.1     │  ← BGP RR (AS 65001)
                    │  └─────┬────┘  └────┬─────┘      │  ← Shared VTEP: 10.254.254.0
                    └────────┼────────────┼────────────┘
                             │  ╲      ╱  │
                             │   ╲    ╱   │               P2P OSPF links
                             │    ╲  ╱    │
                    ┌────────┼─────╲╱─────┼────────────┐
                    │        │     ╱╲     │             │
                    │  ┌─────┴────╱──╲────┴─────┐       │
                    │  │Aggr-01-1 ╠══╣Aggr-01-2 │       │  ← VSX pair
                    │  │10.255.255.2 │10.255.255.3      │  ← BGP client (AS 65001)
                    │  └──────────┘  └──────────┘       │  ← Shared VTEP: 10.254.254.1
                    │           AGGREGATION LAYER        │
                    └────────────────────────────────────┘
                                    │
                    ┌───────────────┴────────────────────┐
                    │  ┌──────────┐  ┌──────────┐        │
                    │  │Acc-01-1  ╠══╣Acc-01-2  │        │  ← VSX pair (planned)
                    │  │10.255.255.4 │10.255.255.5       │  ← BGP client (AS 65001)
                    │  └──────────┘  └──────────┘        │  ← Shared VTEP: 10.254.254.2
                    │           ACCESS LAYER              │
                    └────────────────────────────────────┘
```

| Device | Role | BGP Loopback (lo0) | VTEP Loopback (lo1, shared) | AS |
|--------|------|-------------------|-----------------------------|----|
| Core-01-1 | VSX Primary / BGP RR | 10.255.255.0/32 | 10.254.254.0/32 | 65001 |
| Core-01-2 | VSX Secondary / BGP RR | 10.255.255.1/32 | 10.254.254.0/32 | 65001 |
| Aggr-01-1 | VSX Primary / BGP Client | 10.255.255.2/32 | 10.254.254.1/32 | 65001 |
| Aggr-01-2 | VSX Secondary / BGP Client | 10.255.255.3/32 | 10.254.254.1/32 | 65001 |
| Acc-01-1 | VSX Primary / BGP Client | 10.255.255.4/32 | 10.254.254.2/32 | 65001 |
| Acc-01-2 | VSX Secondary / BGP Client | 10.255.255.5/32 | 10.254.254.2/32 | 65001 |

### Underlay fabric links

| Link | Subnet |
|------|--------|
| Core-01-1 → Aggr-01-1 | 10.0.0.0/31 |
| Core-01-1 → Aggr-01-2 | 10.0.0.2/31 |
| Core-01-2 → Aggr-01-1 | 10.1.1.0/31 |
| Core-01-2 → Aggr-01-2 | 10.1.1.2/31 |

---

## Design Decisions

### iBGP with core as route reflector

Unlike the companion Arista DC lab (which uses eBGP per RFC 7938), this campus fabric uses **iBGP throughout** — all switches in AS 65001, core switches acting as route reflectors for EVPN. This matches Aruba's validated design pattern for campus and avoids the AS boundary complexity that eBGP-per-leaf would introduce with VSX pairs.

### VSX active-active with anycast VTEP

Each VSX pair shares a single VTEP IP (loopback 1) — identical on both primary and secondary. This is the critical design requirement for EVPN+VSX:

- **loopback 0** — unique per switch; BGP router-ID and update-source
- **loopback 1** — identical on both VSX peers; VXLAN source IP (anycast VTEP)

Both loopbacks are advertised into OSPF. The shared VTEP IP is reachable via ECMP through both VSX members, providing active-active VXLAN forwarding without the remote switches needing any VSX awareness.

### vsx-sync BGP behaviour

`vsx-sync bgp` syncs the full BGP neighbor configuration from primary to secondary. The secondary therefore only requires:

```
router bgp 65001
    bgp router-id <unique loopback0 IP>
    neighbor <x> update-source loopback 0
    neighbor <y> update-source loopback 0
```

Everything else — neighbor remote-as, address-family, route-reflector-client, send-community — is pushed from the primary. Adding full neighbor config on the secondary creates conflicting state and should be avoided.

### OSPF underlay (not eBGP)

OSPF point-to-point on all fabric links with loopbacks redistributed. Simpler operational model for a campus environment where the underlay is stable and the overlay (EVPN) handles the dynamic endpoint learning.

---

## Lab Stages

### Stage 1 — OSPF underlay

**Goal:** All loopbacks reachable across the fabric. ECMP confirmed across both VSX peers at each layer.

Key config elements:
- /31 P2P links, OSPF point-to-point mode
- Both loopback 0 and loopback 1 in OSPF area 0
- Verify all 12 loopbacks (6 switches × 2 loopbacks) reachable from every node

```
show ip ospf neighbors
show ip route
ping 10.255.255.x source loopback 0     ← all BGP loopbacks
ping 10.254.254.x source loopback 1     ← all VTEP loopbacks
```

→ [Stage 1 configs](configs/) | [Stage 1 verification](verification/) *(in progress)*

---

### Stage 2 — VSX establishment

**Goal:** VSX ISL and keepalive operational on all three pairs. Config sync confirmed.

Key config elements:
- LAG 128 as ISL (LACP active, trunk all VLANs, MTU 9198)
- Dedicated VRF for keepalive link
- `vsx-sync bgp evpn ospf static-routes vsx-global`
- Unique system-mac per VSX pair

```
show vsx status
show vsx brief
```

Important: VSX sync does not eliminate the need for unique per-switch config (router-id, loopback IPs, update-source). It syncs neighbour definitions and address-family config from primary — not identity-specific parameters.

→ [Stage 2 configs](configs/) *(in progress)*

---

### Stage 3 — BGP EVPN overlay (primaries)

**Goal:** BGP EVPN established between all primary switches. Core primaries acting as route reflectors.

Key config elements:
- Core switches: full neighbor config + `route-reflector-client` per aggr/access neighbor
- Aggr/access primaries: neighbor core switches, `update-source loopback 0`
- EVPN address family activated with `send-community extended`

```
show bgp l2vpn evpn summary
show bgp l2vpn evpn route-type mac-ip
```

→ [Stage 3 configs](configs/) *(in progress)*

---

### Stage 4 — BGP EVPN overlay (secondaries)

**Goal:** All secondary switches participating in BGP EVPN. Full 6-switch overlay operational.

Key insight: secondary switches require only `bgp router-id` and `update-source loopback 0` per neighbor. Neighbor definitions are synced from the primary via `vsx-sync bgp`. The primary must have the secondary's loopback 0 IP configured as a neighbor for the session to establish.

```
show bgp l2vpn evpn summary      ← on each secondary
show vsx status                  ← confirm config sync in-sync
```

→ [Stage 4 configs](configs/) *(in progress)*

---

### Stage 5 — VXLAN/EVPN end-to-end

**Goal:** VTEP operational on all switches. MAC/IP learning via BGP EVPN Type 2 routes. L2 reachability across the fabric confirmed.

Key config elements:
- `interface vxlan 1 source ip <shared loopback1 IP>` — must point at loopback 1, not loopback 0
- VNI-to-VLAN mapping
- EVPN `rd auto`, `route-target export/import auto`

```
show interface vxlan vteps
show evpn mac-ip
show bgp l2vpn evpn route-type mac-ip
```

→ [Stage 5 configs](configs/) *(in progress)*

---

### Stage 6 — Inter-fabric connectivity (planned)

**Goal:** Campus EVPN fabric peering with Arista DC spine-leaf over GRE-over-IPSec tunnel. L2 extension and Type 5 IP prefix exchange across the campus↔DC boundary via pfSense border.

This stage connects to the companion [Arista DC lab](https://github.com/hans375-olo/evpn-vxlan-lab--arista-eve-ng) running on a separate EVE-NG host, connected over a physical LAN via tunnel.

Open questions under test:
- iBGP campus (AS 65001) peering with eBGP DC (AS 65000) across an eBGP boundary
- Whether VXLAN tunnels can traverse the firewall transparently (outer UDP:4789) or whether the firewall needs VXLAN awareness
- Type 2 MAC/IP route propagation across the site boundary for WiFi mobility use case
- VRF mapping between campus and DC domains

---

## Key VSX + EVPN Lessons Learned

This section documents non-obvious behaviours discovered during the build — the kind of thing that isn't clearly explained in vendor documentation.

**1. Two loopbacks are mandatory, not optional**
Each VSX switch needs a unique loopback (BGP/OSPF identity) and a shared loopback (anycast VTEP). Using the unique loopback as the VXLAN source defeats the anycast VTEP model — remote switches see two separate VTEPs instead of one, and active-active forwarding breaks.

**2. vsx-sync BGP means the secondary config is intentionally minimal**
The secondary should NOT have full neighbor config. Adding it creates state conflicts with what vsx-sync pushes. Secondary needs only: `bgp router-id` and `update-source loopback 0` per neighbor.

**3. update-source is not synced — it must be added manually on the secondary**
Despite `vsx-sync bgp` being configured, `update-source loopback 0` is identity-specific and is not synced. Without it, the secondary sources BGP from a physical interface IP, the remote peer rejects the connection, and the session stays in Active or Idle indefinitely.

**4. The primary must have the secondary's loopback as a configured neighbor**
vsx-sync pushes config from primary to secondary but does not automatically add the secondary's own loopback IP as a neighbor on remote switches. Remote switches (e.g. core RRs) need explicit neighbor statements for both the primary and secondary loopback IPs.

**5. Both VSX switches are route reflectors simultaneously — by design**
With vsx-sync, both core switches end up with identical RR config. This is intentional — each independently reflects routes to its clients. There is no active/standby RR relationship; both are active.

---

## Repository Structure

```
aruba-cx-campus-evpn/
├── README.md
├── configs/
│   ├── stage1-underlay/
│   ├── stage2-vsx/
│   ├── stage3-bgp-primaries/
│   ├── stage4-bgp-secondaries/
│   └── stage5-vxlan-evpn/
├── verification/
│   ├── stage1-underlay.md
│   ├── stage2-vsx.md
│   ├── stage3-bgp-primaries.md
│   ├── stage4-bgp-secondaries.md
│   └── stage5-vxlan-evpn.md
├── topology/
│   └── eve-ng-topology.png
└── notes/
    └── lessons-learned.md
```

---

## EVE-NG Setup

### Environment

EVE-NG Community on Ubuntu, hosted on dedicated physical hardware (32GB RAM). Aruba CX switches run at reduced resources to fit within lab constraints.

| Node | vCPUs | RAM | Notes |
|------|-------|-----|-------|
| Aruba CX (each) | 1 | 2GB | Half recommended; slower boot, functional |
| Ubuntu mgmt/Ansible | 2 | 4GB | Planned |
| Alpine Linux clients | 1 | 256MB | Planned |

### Image used

| Image | Version |
|-------|---------|
| ArubaOS-CX Simulation | 10.14 |

### Aruba CX image (EVE-NG import)

```bash
mkdir -p /opt/unetlab/addons/qemu/arubacx-10.14
cp virtioa.qcow2 /opt/unetlab/addons/qemu/arubacx-10.14/virtioa.qcow2
/opt/unetlab/wrappers/unl_wrapper -a fixpermissions
```

---

## Relationship to Arista DC Lab

This lab is designed to eventually connect to [evpn-vxlan-lab--arista-eve-ng](https://github.com/hans375-olo/evpn-vxlan-lab--arista-eve-ng) — a completed Arista vEOS spine-leaf EVPN/VXLAN fabric. Together they form a multi-vendor, multi-domain test environment for campus-to-DC overlay integration.

| Domain | Platform | Underlay | BGP model | VTEP design |
|--------|----------|----------|-----------|-------------|
| Campus | Aruba CX | OSPF | iBGP, core as RR | Anycast per VSX pair |
| DC | Arista vEOS | eBGP (RFC 7938) | eBGP, spine as RR | Unique per leaf |

The inter-fabric boundary (Stage 6) is where the interesting interoperability questions live.

---

## References

- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432)
- [RFC 8365 — A Network Virtualization Overlay Solution Using EVPN](https://www.rfc-editor.org/rfc/rfc8365)
- [Aruba AOS-CX EVPN-VXLAN Configuration Guide](https://www.arubanetworks.com/techdocs/AOS-CX/10.10/HTML/vxlan/Content/Chp_EVPN/evpn-vxlan-config.htm)
- [Aruba VSX and EVPN Support](https://arubanetworking.hpe.com/techdocs/AOS-CX/10.10/HTML/vxlan/Content/Chp_EVPN/evp-vsx-sup-10.htm)
- [ArubaOS-CX EVPN VXLAN Configuration (Part 2) — random-it-blog.de](https://random-it-blog.de/posts/arubaos-cx-evpn-vxlan-configuration-part-2/)

---

*Lab in progress. Configs and verification outputs added per stage as the build completes.*
