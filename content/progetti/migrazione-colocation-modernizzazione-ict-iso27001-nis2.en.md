---
title: "Colocation Data Center Migration, ICT Modernization & ISO 27001 / NIS2 Alignment"
description: "Low-downtime Data Center relocation via VxLAN over IPsec Aggregate overlays (10 Gbps / BGP), evolution toward modular IAM and enterprise Open Source virtualization, B2B VPN standardization, and technical enablement for ISO/IEC 27001 certification and NIS2 Supply Chain qualification."
url: "/en/case-studies/colocation-migration-ict-modernization-iso27001-nis2/"
type: "progetti"
translationKey: "cs-colocation-iso-nis2"
weight: 70
kicker: "Project 07 · Colocation Migration, ICT Modernization & NIS2 Compliance"
sector: "B2B Enterprise & NIS2 Strategic Supply Chain"
scale: "HQ + 10 Gbps Colocation DC · Routed L3 BGP · ISO 27001 ISMS & NIS2"
role: "Lead Infrastructure & Cybersecurity Advisor"
metrics:
  - value: "VxLAN / IPsec"
    label: "Low-downtime 10G Colocation cutover"
  - value: "L3 BGP & CGNAT"
    label: "Routed fabric & overlap-free B2B VPNs"
  - value: "IAM, MFA & VE"
    label: "Modernized Directory, DNS & Hypervisor"
  - value: "ISO 27001 · NIS2"
    label: "Annex A controls, ICT SOPs & Supply Chain"
techTags:
  - "VxLAN over IPsec Aggregate"
  - "10G Colocation & BGP"
  - "CGNAT B2B VPN (RFC 6598)"
  - "IAM, MFA & Open-Source VE"
  - "ISO/IEC 27001 & NIS2"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Context & Transformation Drivers

An established B2B technology company operating as a **strategic supplier to enterprise clients regulated under the EU NIS2 Directive** needed to pair the physical relocation of its primary Data Center with a comprehensive upgrade in both infrastructure engineering and formal security governance:

* **Zero-Disruption Data Center Relocation:** migrating virtualization clusters and core networking away from an incumbent hosting facility (historically linked via Layer-2 *Dark Fiber*) to a new **10 Gbps Colocation Data Center**, preserving stretched Layer-2 VLAN continuity during physical hardware *lift-and-shift* before transitioning to a clean Layer-3 routed architecture.
* **Legacy Identity, Network & Virtualization Debt:** retiring monolithic legacy directory appliances, overlapping subnet allocations, and ad-hoc partner VPN configurations in favor of modular identity/MFA services and sustainable enterprise virtualization on SAN storage.
* **ISO/IEC 27001 Certification & NIS2 Supply Chain Qualification:** replacing informal operational habits with auditable ICT procedures aligned with **ISO/IEC 27001:2022 Annex A** controls—essential both for third-party certification audits and for passing stringent **NIS2 Vendor Risk Assessments** mandated by corporate customers.

## 2. Target Architecture & Infrastructure Modernization

The multi-phase roadmap combined resilient overlay networking for seamless cutover with a structured modernization of core compute, identity, and perimeter defense layers:

<div class="arch-diagram">
  <img src="/images/projects/colocation-nis2-modernization-en.svg" alt="Sanitized architecture blueprint of the 10 Gbps Colocation migration via VxLAN/IPsec and BGP, modular IAM/MFA and SAN hypervisor evolution, CGNAT B2B VPN standardization, and ISO 27001 / NIS2 governance" loading="lazy" />
  <div class="arch-caption">Sanitized logical blueprint · HQ ↔ 10G Colocation transition (VxLAN/IPsec → BGP), ICT stack modernization, and ISO 27001 / NIS2 governance</div>
</div>

* **Colocation Cutover via *VxLAN over IPsec Aggregate* & L3 BGP Evolution:** decoupling the physical transport underlay from the logical network overlay by terminating `VxLAN` over a logical **IPsec Aggregate** interface. First validated live across the legacy *Dark Fiber* by shifting production VLANs onto the encrypted overlay ahead of hardware transport; upon lighting up the new **10 Gbps WAN** at the Colocation facility, bringing up the new IPsec member tunnels instantly restored Layer-2 reachability, paving the way for **Stage 2 transition to a Full-Routed Layer-3 BGP fabric** with centralized NGFW Internet breakout.
* **IP Address Audit & Overlap-Free B2B VPN Standard (`RFC 6598`):** full audit of physical, VLAN, loopback, and tunnel subnets across HQ and DC firewalls, establishing a **mandatory technical standard for third-party Site-to-Site IPsec VPNs**: enforcing `IKEv2` with `AES-256-GCM` authenticated encryption and elliptic-curve `ECP` Diffie-Hellman groups (`PFS`), encrypted *Out-of-Band* PSK exchange, and **mandatory symmetric Double-NAT over dedicated `RFC 6598` CGNAT space (`100.64.0.0/10`)** with strict Phase-2 *Proxy-ID* enforcement to eliminate `RFC 1918` IP collisions with customer or supplier networks.
* **Modular IAM, MFA, DNS & SAN Virtualization Roadmap:** architecting the replacement of legacy monolithic directory servers with a **modular Enterprise Open Source identity stack** (centralized LDAP/AD directory, user *Self-Service Password* portal, centralized **MFA** engine supporting hardware tokens, and decoupled authoritative/recursive **DNS**), alongside migrating workloads onto **Enterprise Open Source virtualization backed by SAN storage** and encrypted, immutable **3-2-1 backups**.
* **Perimeter Hardening, Log Optimization & Vulnerability Assessments:** refactoring NGFW rulebases, tuning centralized security log collection and licensing efficiency, and conducting **Vulnerability Assessments** and coordinated **Penetration Testing** across public-facing web portals to close information-disclosure and brute-force vectors.

## 3. Operational Governance, ISO/IEC 27001 & NIS2 Supply Chain

Alongside hands-on infrastructure engineering, ongoing advisory structured the organization's operational security management system (`ISMS`):

1. **Formalization of Operational ICT Procedures:** authoring and technically reviewing core *Standard Operating Procedures* (*Identity & Access Control onboarding/offboarding*, *Infrastructure Change Management*, *Patch & Vulnerability Management*, *Backup & Periodic Restore Testing*, and *Security Incident Handling & ICT Continuity Readiness*), paired with updated network diagrams and *Asset Inventories*.
2. **Technical Alignment to `ISO/IEC 27001:2022` (Annex A):** reconciling organizational responsibility matrices (`ISMS Manager`, `System Administrators`, `Process Owners`) and technical system configurations against *Annex A* requirements, curating **objective audit evidence**, and providing specialist support during formal Certification Body audits.
3. **NIS2 Supply Chain Qualification:** aligning technical controls, contractual transparency, and incident notification SLAs with the cybersecurity requirements of NIS2-regulated enterprise clients, directly supporting *Vendor Risk Assessment* questionnaires.

## 4. Key Architectural & Business Outcomes

* **Seamless Data Center Relocation:** physical transfer of core compute and network infrastructure to a `10 Gbps` Colocation facility with minimal maintenance windows thanks to the staged `VxLAN over IPsec Aggregate` bridge and subsequent BGP routing evolution.
* **Conflict-Free B2B Connectivity:** repeatable, cryptographically hardened partner VPN onboarding immune to private IP address overlaps via symmetric `CGNAT` translation.
* **Audit-Ready Compliance & Commercial Qualification:** turn-key alignment between real technical controls and `ISO/IEC 27001:2022` / `NIS2 Supply Chain` documentation, strengthening customer trust and enterprise contract qualification.
