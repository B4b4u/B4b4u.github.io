---
title: "Multi-Data Center Consolidation, Active-Active Business Continuity & Cloud DR"
description: "Consolidation of 3 legacy virtualization farms (1,000+ VMs) onto an Active-Active metropolitan dark-fiber architecture featuring zero-RPO NVMe Metro-Cluster storage, SDN East-West micro-segmentation, and 3-2-1-1 data protection."
url: "/en/case-studies/multi-datacenter-active-active-bcdr/"
type: "progetti"
translationKey: "cs-multidc-bcdr"
weight: 30
kicker: "Project 03 · Data Center, Business Continuity & Cloud DR"
sector: "Higher Education & Research"
scale: "3 DC Sites + Cloud DR · 1,080+ VMs · ~10 TB vRAM · Active-Active NVMe SAN"
role: "Cloud, Storage & Network Architect"
metrics:
  - value: "1,080+ VMs"
    label: "3-Farm Enterprise Consolidation"
  - value: "RPO = 0"
    label: "Active-Active NVMe Metro-Cluster"
  - value: "3 Sites + Cloud"
    label: "Sync BC, Quorum & Cloud DR"
  - value: "E-W SDN"
    label: "VxLAN Overlay & Micro-Segmentation"
techTags:
  - "Active-Active Metro-Cluster"
  - "NVMe & Dual-Fabric FC SAN"
  - "VxLAN SDN & E-W Firewall"
  - "Multi-Homed BGP4"
  - "3-2-1-1 Tape & Cloud DR"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Initial Context & Challenges

A major public research and higher-education institution serving tens of thousands of users across critical digital platforms (student lifecycle portals, ERP/finance, payment gateways, federated SSO, VDI, and core DNS/mail) operated **3 separate legacy virtualization farms** organically grown across 30+ heterogeneous physical hosts:

* **Large-Scale Silos & Storage Sprawl:** over **1,080 inventoried virtual machines** (~`2,800 vCPUs`, ~`10 TB vRAM`, plus multi-terabyte mission-critical transactional database clusters) fragmented across aging FC, iSCSI, NFS arrays, and **single-host local datastores** lacking high-availability protection.
* **VLAN ID Collisions & Rigid Layer-2 Boundaries:** more than **100 VLANs** scattered across per-host standard vSwitches and partial distributed switches, with **overlapping VLAN IDs across farms** preventing seamless cross-site workload mobility.
* **Lack of Symmetric Site-Level Continuity:** reliance on heterogeneous asynchronous backups without an integrated **Active-Active** metropolitan architecture capable of surviving a complete Data Center outage with zero data loss (`RPO = 0`).

## 2. High-Level Target Architecture

The target blueprint unified compute, storage, networking, and security across a **three-site dark-fiber metropolitan triangle**, backed by an external **Cloud Disaster Recovery vDC**:

<div class="arch-diagram">
  <img src="/images/projects/datacenter-bcdr-en.svg" alt="High-level sanitized architecture diagram of the 3-site Active-Active Data Center fabric featuring VxLAN SDN, NVMe Metro-Cluster, IP Quorum Witness, Robotic Tape Vault, and Cloud DR" loading="lazy" />
  <div class="arch-caption">Sanitized logical blueprint · Active-Active Metro Data Centers (Site A + Site B), third-site Quorum/Tape Vault (Site C), and Cloud DR vDC</div>
</div>

* **Three-Site Dark-Fiber Mesh & Multi-Homed BGP4 Routing:** high-bandwidth optical interconnection linking two metropolitan Active-Active Data Centers (**Site A** and **Site B**) and a third Campus facility (**Site C**), governed by **multi-homed iBGP / eBGP** dynamic routing with automated BGP route failover toward the **Cloud DR virtual Data Center**.
* **Zero-RPO All-NVMe Active-Active Metro-Cluster Storage:** consolidation of legacy storage arrays onto an extended **Dual-Fabric Fibre Channel SAN** (*dedicated cross-site ISLs*) and **All-NVMe / hardware-compressed Flash arrays with SCM caching**, operating in **synchronous Active-Active Metro Mirror** across Site A and Site B with cross-site multipathing, a 3-node **Scale-Out NAS** cluster, and an independent **IP Quorum Witness at Site C** to prevent split-brain scenarios.
* **Stretched VxLAN SDN & Distributed East-West Firewalling:** replacement of rigid VLAN sprawl with a **Layer-2 / Layer-3 VxLAN SDN overlay** featuring stretched *Distributed Logical Switches* and hierarchical `Tier-0` / `Tier-1` logical routing across sites, paired with perimeter **North-South Firewalls** and hypervisor-embedded **Distributed East-West Firewalls** isolating Web, Application, and Database tiers.
* **Converged 3-2-1-1 Data Protection (Snapshots, Disk, Air-Gapped Tape & Cloud DR):** *LAN-free* backup proxies integrated directly with primary NVMe hardware snapshots for rapid `RTO`/`RPO`, secondary disk replication, automated *long-term* vaulting onto an **FC-attached Robotic Tape Library physically housed at Site C** (off-site physical air-gap), and WAN replication to **Cloud DR**.

## 3. Consolidation Roadmap & "Hard-Down" Chaos Validation

To merge all three virtualization farms without disrupting academic, administrative, or research operations, execution followed a structured three-stage methodology:

1. **Deep-Dive Discovery & 100+ VLAN Conflict Remediation:** full telemetry extraction across all legacy clusters, standalone hosts, datastores, and portgroups, establishing a clean **VLAN ID normalization plan** alongside virtual hardware modernization (upgrading legacy emulated NICs to paravirtualized `25 GbE`-ready drivers and aligning guest OS baselines).
2. **Phased Hybrid Migration (Live Cross-DC & Snapshot-Assisted Cutover):** incremental workload consolidation onto high-density dual-socket compute nodes (`1.5 TB RAM` per host, dual `25 GbE` fabric uplinks, and dual `16/32G FC` HBAs), combining zero-downtime live cross-DC migration, low-downtime snapshot-assisted *Quick Migration*, and targeted OS re-platforming.
3. **Physical Fault-Injection ("Hard-Down") Acceptance Testing:** formal pre-production resilience validation via **live physical failure simulations**: pulling redundant PDU power cords, LAN/FC optical transceivers, powering off *Top-of-Rack* switches, **completely powering down an entire Metro-Cluster storage site/node** while verifying uninterrupted multipath I/O and data consistency, forcing Out-of-Band hypervisor host shutdowns, and validating clustered Enterprise DB failovers and tape/disk restores.

## 4. Key Architectural Outcomes

* **Verified Zero-RPO Metropolitan Continuity:** seamless survival of complete single-site storage, network, or compute failures with zero transactional data loss across core institutional platforms.
* **Unified SDN Governance & Micro-Segmentation:** retirement of 30+ heterogeneous hosts and 3 siloed farms into a centrally orchestrated software-defined fabric with per-workload East-West security enforcement.
* **Ransomware-Resilient Multi-Tier Recovery:** end-to-end 3-2-1-1 protection combining high-frequency storage snapshots, secondary disk vaults, physically air-gapped robotic tape at a third campus site, and Cloud DR readiness.
