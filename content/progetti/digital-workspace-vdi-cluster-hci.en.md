---
title: "Regional VDI Digital Workspace on an 8-Node HCI Cluster, HA DMZ Gateways & NOC"
description: "Architectural fit-check, performance tuning, DMZ gateway security hardening, and proactive NOC governance for a centralized VDI and Scale-Out File platform running on an 8-node HCI cluster serving 90+ regional offices."
url: "/en/case-studies/regional-vdi-workspace-hci-governance/"
type: "progetti"
translationKey: "cs-hci-vdi-workspace"
weight: 50
kicker: "Project 05 · Hyperconverged Infrastructure (HCI), VDI & NOC"
sector: "Regional Public Agency"
scale: "90+ Regional Offices · 8-Node HCI Cluster · 25+ VDI Hosts · HA ADC Gateways"
role: "HCI, VDI & Security Governance Lead"
metrics:
  - value: "90+ Sites"
    label: "Regional Offices & Remote Work"
  - value: "8-Node HCI"
    label: "10GbE Dual-Socket & Scale-Out Files"
  - value: "HA ADC"
    label: "DMZ Gateways, EV TLS & DTLS Audio"
  - value: "24/7 NOC"
    label: "SNMPv3, IPMI & VDI Observability"
techTags:
  - "8-Node Enterprise HCI"
  - "Enterprise VDI & Golden Image"
  - "DMZ ADC & Secure Gateway"
  - "Scale-Out Files & Storage AV"
  - "Fit-Check & NOC Telemetry"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Initial Context & Operational Drivers

A regional public agency operating a central headquarters alongside **more than 90 territorial branch offices and public service desks** (nearly 100 routed branch subnets across its WAN footprint) delivered operator desktops and remote telework access through a **centralized Digital Workspace (VDI / Shared Desktop)** hosted on an **Enterprise Hyperconverged Infrastructure (HCI)** platform:

* **Consistent User Experience Across 90+ WAN Locations:** strict requirements for fast logon times, deterministic user profile loading, and crystal-clear real-time softphone audio across both regional WAN links and remote home-office connections.
* **High-Exposure Perimeter Gateways:** external workspace delivery fronted in the DMZ by public-facing application gateways requiring *Extended Validation (EV) TLS* trust chains, strong directory authentication, and rapid security patching against critical edge CVEs.
* **End-to-End Platform Governance:** need for a comprehensive architectural *fit-check* across compute, distributed storage, VDI brokering, Active Directory GPOs, and switching—backed by structured NOC observability.

## 2. High-Level Architecture

The governed stack unifies hyperconverged compute/storage, multi-tier virtual desktop delivery, protected scale-out file services, and hardened DMZ access:

<div class="arch-diagram">
  <img src="/images/projects/hci-vdi-workspace-en.svg" alt="High-level sanitized architecture diagram of the regional VDI Digital Workspace running on an 8-node HCI cluster with HA DMZ ADC gateways, Scale-Out Files, and NOC telemetry" loading="lazy" />
  <div class="arch-caption">Sanitized logical blueprint · HA DMZ ADC Gateways, VDI Control Plane, and Protected Scale-Out File Cluster on an 8-Node HCI Fabric</div>
</div>

* **8-Node Enterprise HCI Foundation & Protected Scale-Out Files:** hyperconverged cluster spanning **8 dual-socket physical nodes** over redundant `10 GbE` uplinks, hybrid SSD/HDD distributed storage pools with inline compression and `N-1` reserved self-healing rebuild capacity, paired with a **Distributed Scale-Out File Cluster** (expanded to 4 balanced file-server VMs) protected in real time by **dual HA Storage Antivirus scanner nodes**.
* **Multi-Tier VDI Control Plane & Golden Image Lifecycle:** redundant brokering architecture comprising **4 Web Access Portal nodes**, **dual HA Delivery Controllers/Brokers**, a **dedicated SQL Database Cluster**, and a fleet of **25+ multi-user Shared Desktop Session Hosts** provisioned from centrally governed test and production *Golden Images*—integrated with **4 multi-site Active Directory Domain Controllers**, HA DHCP, and optimized Workspace/GPO policies.
* **Perimeter DMZ with HA ADC / Secure Access Gateways:** external and internal workspace access mediated by an active/passive pair of **Application Delivery Controllers (ADCs) and Layer-7 proxies** in the DMZ, enforcing *Extended Validation* TLS chains, load-balanced `LDAPS` authentication, and **adaptive UDP / DTLS transport** engineered to support low-latency VoIP softphone audio inside virtual sessions.
* **Full-Stack NOC Telemetry:** centralized monitoring probes tracking out-of-band hardware health (`IPMI`), HCI storage controller latency and capacity, active ADC/VDI session metrics, and core Active Directory services.

## 3. Fit-Check, Security Hardening & Optimization Workstreams

1. **HCI & Network Fit-Check Remediation:** formal audit and alignment against vendor reference practices—enabling physical switch `STP edge-port` optimizations, scaling out distributed file services from 3 to 4 nodes, aligning hypervisor/storage controller releases, enabling inline container compression, and enforcing `N-1` rebuild reservations.
2. **Gateway Security Hardening & Compliance:** rapid zero-downtime firmware upgrades across the HA DMZ ADC gateways in response to critical security advisories, full EV certificate chain rollouts, **SNMPv3** encryption enforcement, CA-signed management certificates, and **AIDE** file-integrity monitoring across storage controller VMs.
3. **VDI Logon & Real-Time Audio Engineering:** deep-dive profiling of logon phases and Active Directory GPOs, non-disruptive cumulative update pipelines for VDI *Golden Images*, and end-to-end `UDP/DTLS` audio transport tuning for seamless softphone communications.

## 4. Key Architectural Outcomes

* **Resilient Workspace Delivery Across 90+ Branches:** uniform, centrally secured operator desktops accessible from any territorial office or remote location while keeping sensitive citizen data strictly inside the Data Center.
* **Defense-in-Depth from Edge to Storage:** hardened DMZ gateways, dedicated HA antimalware scanning on shared file repositories, integrity-monitored HCI controllers, and guaranteed `N-1` hardware fault tolerance.
* **Proactive Service Assurance:** continuous NOC visibility across physical nodes, storage pools, gateways, and VDI brokering tiers prior to user-facing impact.
