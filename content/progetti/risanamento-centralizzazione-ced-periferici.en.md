---
title: "Infrastructure Audit, Security Hardening & Centralization of Peripheral Campus Server Rooms"
description: "On-site technical due diligence, perimeter/IAM security lockdown, and server room decommissioning roadmap for a multi-department public campus—consolidating legacy workloads and licenses into the Central HA Data Center."
url: "/en/case-studies/peripheral-server-room-remediation-centralization/"
type: "progetti"
translationKey: "cs-peripheral-remediation"
weight: 40
kicker: "Project 04 · Infrastructure Audit, Hardening & Site Consolidation"
sector: "Multi-Department Public Institution"
scale: "3 Departments · 35+ Subnets · Labs & Classrooms · Core DC Migration"
role: "Lead Infrastructure & Security Auditor"
metrics:
  - value: "35+ Subnets"
    label: "IP/MAC Audit & Conflict Cleanup"
  - value: "Zero EoL"
    label: "Decommission Plan for >10yr HW/OS"
  - value: "NGFW & IAM"
    label: "Perimeter Lockdown & AD Redesign"
  - value: "Core DC"
    label: "VM, License & Backup Centralization"
techTags:
  - "Technical Due Diligence"
  - "Shadow IT Remediation"
  - "NGFW & Management Lockdown"
  - "AD & RADIUS Redesign"
  - "Server Room Decommissioning"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Initial Context & Audit Findings

As part of an institution-wide infrastructure consolidation program, an **in-depth on-site technical and security audit** was conducted across an autonomous peripheral campus serving **3 academic/research departments, specialized laboratories, computer classrooms, and AV control rooms**, uncovering severe operational and cybersecurity exposure (*legacy Shadow IT*):

* **Silent Hardware Degradation & End-of-Life Sprawl:** local racks running **12-to-14-year-old out-of-warranty physical servers** suffering from **failed SAS drives and depleted RAID controller cache batteries**, hosting long-unsupported operating systems and databases (`Windows Server 2003 / 2008 R2` and legacy Linux releases).
* **Broken Backups & Critical Identity/Management Exposure:** manual script-based hypervisor backups pointing to a **failed consumer NAS**, unrestricted external management exposure left open on perimeter devices during past emergencies, and **two tangled legacy Active Directory domains** with widespread local/domain admin privilege creep.
* **Subnet Fragmentation & Physical Migration Blockers:** more than **35 public and private floor subnets** (`/24`–`/27`) plagued by **recurring static IP collisions**, building-wide Wi-Fi RADIUS authentication coupled to aging domain controllers, and specialized scientific software locked to **physical USB hardware dongles** plugged into failing hosts.

## 2. Target Architecture & Remediation Blueprint

The engagement established an actionable engineering roadmap to convert the peripheral complex into a **clean, hardened "edge-only" campus** while onboarding all compute, identity, licensing, and storage services into the **Central High-Availability Data Center**:

<div class="arch-diagram">
  <img src="/images/projects/peripheral-remediation-en.svg" alt="High-level sanitized blueprint showing the 3-step audit, NGFW/AD hardening, and decommissioning of peripheral server rooms into the Core HA Data Center" loading="lazy" />
  <div class="arch-caption">Sanitized logical blueprint · 3-phase remediation methodology transitioning degraded local server rooms to an Edge-Only Campus backed by the Core HA DC</div>
</div>

* **Immediate Containment & Perimeter NGFW Hardening:** priority lockdown of the campus HA perimeter firewall pair—closing exposed management interfaces, restricting administrative access to authenticated VPN/OOB channels, rotating floor switch credentials, and standardizing gateway policies across all 35+ building subnets.
* **IPAM/DHCP Cleanup & Floor-Level Segmentation:** systematic elimination of static IP conflicts across offices, computer labs, and multimedia lecture halls, enforcing clean VLAN separation between research staff, student labs, AV equipment, and network management.
* **Identity (AD / IAM) Rebuild & Seamless Wi-Fi Continuity:** retirement of both legacy domains in favor of a **clean Active Directory model enforcing least-privilege RBAC**, while decoupling **802.1X / RADIUS authentication** from aging local servers to preserve uninterrupted campus wireless access.
* **Local Server Room Decommissioning & Core DC Onboarding:** workload-by-workload migration blueprint covering 20+ departmental VMs and physical servers (separating ready-to-move VMs, custom research apps with hardcoded IPs requiring controlled isolation/refactoring, and End-of-Life OS re-platforming), paired with **centralized scientific license servers** removing physical USB dongle dependencies and onboarding everything onto enterprise SAN storage and **automated 3-2-1 backups**.

## 3. Field Execution Methodology

1. **Physical Rack Inspection & Storage Telemetry:** hands-on audit of racks, external UPS units, floor switches, and low-level RAID/SAN controller diagnostic logs to preempt imminent disk-group failures prior to data extraction.
2. **Per-Workload Dependency Mapping:** granular inventory mapping every physical and virtual asset by owner, OS lifecycle, hardcoded IP constraints, licensing mechanism, and laboratory maintenance windows.
3. **Phased Decommissioning:** controlled onboarding onto central enterprise clusters under 24/7 monitoring, followed by permanent power-down and sanitization of end-of-life local hardware.

## 4. Key Architectural Outcomes

* **Elimination of Imminent Data-Loss & Breach Risks:** rapid removal of single points of failure tied to degraded RAID arrays, dead local backup NAS units, unpatchable End-of-Life operating systems, and exposed management interfaces.
* **Centralized Governance & Lower Operational Overhead:** replacement of unmanaged departmental server closets with enterprise Data Center SLAs, automated 3-2-1 data protection, and unified security posture.
* **Uninterrupted Teaching & Research Operations:** seamless preservation of laboratory software licensing, multimedia classrooms, and campus Wi-Fi throughout the consolidation lifecycle.
