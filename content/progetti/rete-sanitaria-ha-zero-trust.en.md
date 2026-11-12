---
title: "Multi-Hospital Core Backbone, Geo-HA NGFW & Zero-Trust NAC Redesign"
description: "End-to-end architectural redesign across core routing, data centers, campus switching, and SD-WAN for a 24/7 multi-hospital public healthcare organization—eliminating single points of failure and enforcing clinical IoMT micro-segmentation."
url: "/en/case-studies/healthcare-network-ha-zero-trust/"
type: "progetti"
translationKey: "cs-healthcare-network"
weight: 10
kicker: "Project 01 · Mission-Critical Network & Security Architecture"
sector: "Public Healthcare · 24/7"
scale: "4 Hospitals · 3 Data Centers · 25+ Clinics · 350+ Switches"
role: "Network & Security Architect"
metrics:
  - value: "10 Gbps"
    label: "BGP4 & Dark Fiber Core"
  - value: "Zero SPOF"
    label: "Geo-Redundant NGFW HA"
  - value: "30+ Sites"
    label: "Hospitals, DCs & SD-WAN"
  - value: "Zero-Trust"
    label: "HA NAC, NDR & IoMT VLANs"
techTags:
  - "BGP4 Core Mesh"
  - "Multi-VDOM NGFW HA"
  - "MLAG Campus & DC"
  - "NAC & IoMT Security"
  - "Dual-Hub SD-WAN"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Initial Context & Challenges

The healthcare organization operated an organically grown network supporting **4 primary hospitals and administrative hubs**, **3 Data Centers** (primary, Disaster Recovery, and local), and **over 25 territorial clinics and outpatient facilities** under strict 24/7 clinical continuity requirements:

* **Legacy Backbone & Aging Hardware:** a `1 Gbps` carrier ring running mixed OSPF and static routes alongside an access/core switching fleet averaging over 10 years of age.
* **Flat East-West Exposure & Blind Spots:** over 170 ward-based VLANs lacking effective inter-VLAN firewalling and relying on static IP addressing, preventing visibility or automated containment for unmanaged endpoints and electromedical devices (*IoMT*).
* **Critical Single Points of Failure (SPOFs):** centralized Internet egress through a single cluster, a Disaster Recovery Data Center dependent on the primary campus core switches, and remote clinics constrained by costly, low-bandwidth MPLS circuits.

## 2. High-Level Target Architecture

The modernization blueprint redesigned the entire network around **strict role separation, full-mesh resilience, and Zero-Trust access control**:

<div class="arch-diagram">
  <img src="/images/projects/healthcare-backbone-en.svg" alt="High-level sanitized architecture diagram showing the BGP4 hospital core mesh, Geo-HA Multi-VDOM NGFW clusters, NAC, and SD-WAN" loading="lazy" />
  <div class="arch-caption">Sanitized logical blueprint · Separation of BGP4 Core, Multi-VDOM NGFW Clusters, MLAG Campus/DC, and Dual-Hub SD-WAN</div>
</div>

* **10 Gbps Core Mesh & Pure Dynamic BGP4:** redundant interconnection across the 4 primary hospital hubs via owned dark fiber and dual 10 Gbps links, isolated on `RFC 6598` (`100.64.0.0/10`) transit space to prevent private IP overlaps, governed by a structured per-site/per-VDOM *Autonomous System Number* (ASN) hierarchy with zero static routes.
* **Geo-Redundant NGFW Clusters & Multi-VDOM Isolation:** clean separation at every primary site between *Perimeter Firewalls* (Internet, VPN, SD-WAN hubs, regional healthcare networks) and *Internal/DC Firewalls* (Data Center DMZ, hospital wards, building systems), deployed as **geographic HA clusters** over dedicated dark fiber between the two main hubs and partitioned into role-specific **VDOMs**.
* **MLAG Campus & Data Center Switching:** deployment of 350+ enterprise switches across 2/3-tier hospital campus fabrics and *Top-of-Rack* Data Center pairs using **MLAG** rather than shared control-plane stacking—enabling hitless firmware maintenance—backed by a dedicated *Out-of-Band Management* network.
* **Clinical (IoMT) Micro-Segmentation & HA NAC:** termination of all ward and service VLANs directly on internal structural firewalls, dedicated VLAN isolation for **electromedical equipment (IoMT)** designed alongside Clinical Engineering, centralized DHCP, and **dual geo-redundant NAC appliances** integrated with **NDR** and **EDR** telemetry for automated device profiling and port quarantine.
* **Dual-Hub SD-WAN for Territorial Clinics:** full retirement of legacy MPLS circuits across 25+ clinics in favor of fiber broadband with dual IPsec overlays homed on distinct primary hospital hubs, combined with locally inspected *Internet Breakout*.

## 3. Zero-Downtime 24/7 Migration Strategy

To safeguard uninterrupted hospital operations, execution was phased into parallel, low-risk workstreams:

1. **Centralized Management & Parallel Core Build:** upfront deployment of centralized NGFW, switching, and NAC orchestration platforms, followed by parallel construction of the new BGP4 core mesh (including an IPsec-over-L3 contingency design to decouple timelines from physical dark-fiber delivery).
2. **Isolated Convergence Testing & Controlled Bridge:** route-injection and failover convergence testing across the air-gapped BGP4 ring to eliminate asymmetric routing prior to opening a single controlled redistribution bridge with the legacy network.
3. **Asynchronous Per-VDOM & Ward-by-Ward Cutover:** staging new VDOM policies on non-overlapping subnets, migrating remote SD-WAN clinics and regional services incrementally, and transitioning individual hospital wards in coordinated windows with DHCP and NAC pre-provisioned.

## 4. Key Architectural Outcomes

* **True Mission-Critical Resilience:** complete elimination of architectural SPOFs, full network independence for the Disaster Recovery Data Center, and hitless maintenance across core switching and firewall tiers.
* **Enforceable Clinical Zero-Trust:** continuous asset visibility, strict isolation of sensitive electromedical (IoMT) and OT equipment, and automated containment across NAC, NGFW, and NDR sensors.
* **Scalability & OPEX Efficiency:** removal of 1 Gbps bottlenecks and costly MPLS links in favor of centrally governed 10 Gbps / SD-WAN connectivity across 30+ healthcare locations.
