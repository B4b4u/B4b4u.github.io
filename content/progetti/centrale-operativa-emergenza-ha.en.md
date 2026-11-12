---
title: "Zero-Downtime Cutover & Multi-Tier HA Stack for a 24/7 Emergency Dispatch Center"
description: "Production deployment on a 32Gb FC all-flash SAN cluster and live, zero-interruption cutover of an integrated CAD, GIS, and Duplex PABX/CTI platform for a provincial emergency medical dispatch center."
url: "/en/case-studies/emergency-dispatch-ha-cutover/"
type: "progetti"
translationKey: "cs-emergency-dispatch"
weight: 20
kicker: "Project 02 · Mission-Critical Systems & 24/7 Cutover"
sector: "Emergency Medical Services · 24/7"
scale: "24/7 Dispatch Floor · 4 HA Server Tiers · Duplex PABX · 32Gb FC SAN"
role: "Infrastructure & Migration Architect"
metrics:
  - value: "Zero Drop"
    label: "Live 24/7 Emergency Cutover"
  - value: "32Gb FC"
    label: "HA Cluster & All-Flash SAN"
  - value: "90+ Tests"
    label: "Staging PABX E2E Validation"
  - value: "< 5 Min"
    label: "5-Step Parallel CTI Rollback"
techTags:
  - "CAD / GIS / CTI Integration"
  - "32Gb FC All-Flash SAN"
  - "Duplex PABX & CSTA"
  - "SQL Failover & L7 HA"
  - "Zero-Downtime Cutover"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Initial Context & Challenges

This engagement covered the full-stack infrastructure engineering and live production cutover of an integrated **Computer-Aided Dispatch, GIS Mapping, and Computer Telephony (CAD / GIS / CTI)** platform for a **24/7 Provincial Emergency Medical Services (EMS) Dispatch Center**, designed as a repeatable reference blueprint for multi-center regional rollouts:

* **Strict Life-Safety Continuity Mandate:** zero tolerance for dropped emergency calls, delayed ambulance/air-rescue radio dispatch, or gaps in mandatory legal voice recording—even for seconds during cutover.
* **Complex Multi-Channel Convergence:** tight real-time coupling across redundant *Duplex PABX* telephony (10+ priority emergency and inter-agency queues), field radio telemetry gateways, hospital ward web portals, regional patient registries, and mobile caller GPS/video-triage services.
* **Legacy Modernization:** transitioning away from a tightly coupled legacy dispatch environment toward a segregated, auditable, high-availability multi-tier architecture.

## 2. High-Level Target Architecture

The on-premise production stack was engineered to eliminate single points of failure across the entire telephony-to-workstation chain:

<div class="arch-diagram">
  <img src="/images/projects/emergency-dispatch-en.svg" alt="High-level sanitized architecture diagram of the 24/7 Emergency Medical Dispatch Center showing 32Gb FC SAN HA cluster, Duplex PABX, CTI HA, and Dual-NIC dispatch floor" loading="lazy" />
  <div class="arch-caption">Sanitized logical blueprint · Isolated AD domain on 32Gb FC SAN, dual active/rollback PABX CTI links, and Dual-NIC dispatch workstations</div>
</div>

* **HA Compute Cluster, 32Gb FC All-Flash SAN & Dedicated AD Domain:** virtualized enterprise multi-socket compute backed by a **32Gb Fibre Channel all-flash SAN**, logically isolated inside a **dedicated Active Directory domain** with dual redundant Domain Controllers separated from general corporate networks.
* **Redundant Four-Tier Application Stack:** strict role separation across **Load-Balanced HA Web Nodes** behind a **Layer 7 HTTPS Load Balancer** (serving hospital inter-facility transport portals and operational web apps), an **Active/Passive Failover Database Cluster** with full mission audit logging, an **Application & Radio Gateway Tier** (CAD engine, radio status telemetry, health-registry lookup), and **dual fault-tolerant CTI Middleware servers**.
* **Mission-Critical Telephony (Duplex PABX) & Offline-Capable GIS:** redundant *CSTA/CTI* integration with the **Duplex HA PABX**—monitoring priority public emergency queues and operator ACD extensions without disrupting legal voice recorders—paired with secure outbound integrations for **mobile caller GPS / live video triage** and **hybrid GIS workstations** preloaded with local offline vector maps to survive WAN outages.
* **Least-Privilege Firewalling & Dual-NIC Dispatch Floor:** dual-homed (*Dual-NIC*) operator workstations, granular firewall ACLs isolating Web, App, DB, PABX telephony, external health registries, and authenticated VPN admin access, backed by continuous endpoint and service health probes.

## 3. Zero-Downtime 24/7 Cutover & Instant Rollback Strategy

To execute the transition on a live 24/7 emergency floor without losing a single incoming call, the deployment followed a four-stage risk-mitigation methodology:

1. **Pre-Production Validation on a Staging PABX:** full offline execution of **90+ functional, security, and load test cases** (ACD queue routing, automatic caller-to-GIS screen pop, radio status telemetry, queue stress tests, and HA node failover) against a secondary staging PABX mirroring production.
2. **Phased Workstation "Swing" Migration:** rolling block-by-block migration of dispatch floor workstations into the new domain while maintaining controlled coexistence between the legacy client and the new CAD/CTI console—keeping 100% of emergency call-taking seats staffed at all times.
3. **Parallel CTI Cutover with Hardware PABX Safety Net:** controlled transition leveraging hardware *PABX emergency fallback mode* on physical supervisor handsets while bringing up the new CTI middleware **without disconnecting or altering the legacy CSTA link**.
4. **5-Step Sub-5-Minute Rollback Protocol & 24/7 Floor Support:** a pre-rehearsed 5-step instant rollback procedure capable of restoring full operations on the legacy platform within minutes in the event of an anomaly, supported by round-the-clock on-site specialist coverage across every shift.

## 4. Key Architectural Outcomes

* **Uninterrupted Emergency Response:** seamless live transition into production with zero dropped emergency calls, uninterrupted legal voice recording, and continuous field unit dispatch.
* **End-to-End HA & WAN-Outage Resilience:** full redundancy across storage, SQL database, web, and CTI tiers, plus guaranteed local GIS mapping continuity even during external connectivity failures.
* **Repeatable Multi-Center Blueprint:** established a hardened infrastructure, security, and 90+ test-case validation standard ready for subsequent provincial dispatch center migrations.
