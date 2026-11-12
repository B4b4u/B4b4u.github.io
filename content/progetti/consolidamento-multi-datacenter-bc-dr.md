---
title: "Consolidamento Multi-Data Center, Business Continuity Active-Active & Cloud DR"
description: "Unificazione di 3 farm di virtualizzazione eterogenee (oltre 1.000 VM) su un'architettura metropolitana Active-Active in fibra dedicata, con storage Metro-Cluster NVMe a RPO zero, micro-segmentazione SDN Est-Ovest e protezione 3-2-1-1."
url: "/progetti/consolidamento-multi-datacenter-bc-dr/"
type: "progetti"
translationKey: "cs-multidc-bcdr"
weight: 30
kicker: "Progetto 03 · Data Center, Business Continuity & Cloud DR"
sector: "Alta Formazione & Ricerca"
scale: "3 Siti DC + Cloud DR · 1.080+ VM · ~10 TB vRAM · SAN NVMe Active-Active"
role: "Cloud, Storage & Network Architect"
metrics:
  - value: "1.080+ VM"
    label: "Consolidamento di 3 Farm Legacy"
  - value: "RPO = 0"
    label: "Metro-Cluster NVMe Active-Active"
  - value: "3 Siti + Cloud"
    label: "BC Sincrona, Quorum & Cloud DR"
  - value: "SDN E-W"
    label: "VxLAN Overlay & Micro-Segmentazione"
techTags:
  - "Active-Active Metro-Cluster"
  - "NVMe & Dual-Fabric FC SAN"
  - "SDN VxLAN & E-W Firewall"
  - "Multi-Homed BGP4"
  - "3-2-1-1 Tape & Cloud DR"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Contesto & Criticità Iniziali

Un grande ente pubblico di alta formazione e ricerca, con decine di migliaia di utenti attivi e servizi digitali critici (portali istituzionali, carriere didattiche, sistemi ERP/contabili, servizi di pagamento, autenticazione federata, VDI e DNS/posta), operava su **3 farm di virtualizzazione storiche distinte** cresciute in modo disomogeneo su oltre 30 host fisici:

* **Frammentazione su larga scala:** oltre **1.080 macchine virtuali censite** (~`2.800 vCPU`, ~`10 TB vRAM`, decine di TB di database transazionali mission-critical) ripartite tra silos separati, con coesistenza di array SAN FC, iSCSI, NAS NFS e **datastore locali su singolo host** privi di reale alta affidabilità.
* **Conflitti di switching e rigidità L2:** oltre **100 VLAN** stratificate tra virtual switch standard per singolo nodo e switch distribuiti parziali, con **sovrapposizioni dirette di VLAN ID** tra le tre farm che bloccavano la mobilità a caldo dei carichi tra Data Center.
* **Assenza di Business Continuity simmetrica:** dipendenza da repliche asincrone eterogenee e necessità di migrare verso un modello metropolitano **Active-Active** capace di assorbire la perdita completa di un intero Data Center senza perdita di dati (`RPO = 0`).

## 2. Architettura di Massima

Il nuovo impianto infrastrutturale ha ridisegnato calcolo, storage, rete e sicurezza su una **topologia tri-sito interconnessa in fibra ottica dedicata**, estesa da un quarto livello di **Disaster Recovery in Cloud**:

<div class="arch-diagram">
  <img src="/images/projects/datacenter-bcdr-it.svg" alt="Schema architetturale di massima del polo metropolitano Active-Active su 3 siti con SDN VxLAN, Metro-Cluster NVMe, Witness IP Quorum, Tape Vault e Cloud DR" loading="lazy" />
  <div class="arch-caption">Schema logico sanitizzato · Polo metropolitano Active-Active (Sito A + Sito B), terzo sito Quorum/Tape Vault (Sito C) e Cloud DR vDC</div>
</div>

* **Interconnessione Tri-Data Center in Fibra Dedicata & Routing BGP4:** maglia ottica ad alta capacità e bassa latenza tra i due Data Center primari di Business Continuity (**Sito A** e **Sito B**) e il terzo presidio di Campus (**Sito C**), governata da routing dinamico **iBGP / eBGP multi-homed** con meccanismi di failover automatico degli annunci pubblici e interni verso il sito di **Disaster Recovery Cloud (vDC)**.
* **Storage Metro-Cluster Full-NVMe Active-Active (`RPO = 0`):** consolidamento degli array legacy su una **Dual-Fabric SAN Fibre Channel** estesa tra siti (*ISL dedicati*) e sistemi storage **Full-NVMe con compressione hardware e tier SCM**, configurati in **replica sincrona Active-Active** tra Sito A e Sito B con **multipathing cross-site**, cluster **NAS Scale-Out** a 3 nodi e nodo **Witness IP Quorum indipendente sul Sito C** per prevenire condizioni di *split-brain*.
* **SDN Multi-Sito (VxLAN) & Micro-Segmentazione Firewall N-S / E-W:** superamento dei limiti delle VLAN fisiche tramite fabric **SDN overlay Layer 2 / Layer 3 (VxLAN)** con *Distributed Logical Switch* e routing logico gerarchico (`Tier-0` / `Tier-1`) esteso tra i due Data Center, affiancato da **Firewall Nord-Sud** di perimetro e **Firewall Distribuito Est-Ovest** direttamente a bordo hypervisor per isolare i flussi tra Web, Application Server e Cluster Database.
* **Data Protection 3-2-1-1 (Snapshot, Disco, Tape Air-Gap & Cloud DR):** architettura di salvataggio convergente con proxy *LAN-free* integrati con le snapshot hardware dei volumi NVMe per abbattere `RTO`/`RPO`, replica su repository secondario, copia *long-term* su **Tape Library robotizzata su SAN FC nel Sito C** (*air-gap* fisico fuori sede) e replica geografica verso **Cloud DR**.

## 3. Strategia di Consolidamento & Collaudo "Hard-Down"

Per unificare le tre farm senza interrompere i portali accademici, amministrativi e di ricerca, il programma di transizione è stato articolato in tre fasi rigorose:

1. **Assessment Analitico & Bonifica Conflitti su 100+ VLAN:** inventario puntuale di host, datastore, dipendenze applicative e matrici di rete delle tre farm, seguito dal piano di normalizzazione dei **VLAN ID duplicati** e dall'ammodernamento del virtual hardware (aggiornamento schede virtuali legacy verso driver paravirtualizzati ad alte prestazioni `25 GbE` e riallineamento versioni SO/hypervisor).
2. **Consolidamento Graduale Ibrido (Live & Quick Migration):** migrazione progressiva sui nuovi cluster compute ad alta densità (`1,5 TB RAM` per nodo, uplinks `25 GbE` e HBA `16/32G FC` ridondati), combinando spostamento a caldo (*live migration* cross-DC), replica assistita a fermo minimo (*Quick Migration* basata su snapshot) e *re-platforming* selettivo dei carichi legacy.
3. **Collaudo Funzionale Distruttivo (*Fault-Injection* Fisica):** validazione dell'intero impianto tramite **simulazione reale di guasto fisico a caldo** prima del rilascio definitivo: disconnessione forzata di linee PDU, bretelle ottiche LAN e HBA FC, spegnimento fisico di switch *Top-of-Rack*, **spegnimento completo di un intero nodo/sito storage Metro-Cluster** con verifica di continuità I/O e integrità dati, spegnimento *Out-of-Band* di host hypervisor e failover dei nodi Database enterprise e dei restore da disco/tape.

## 4. Benefici Architetturali Ottenuti

* **Business Continuity metropolitana effettiva:** continuità trasparente dei servizi critici e dei database transazionali con `RPO = 0` anche a fronte di indisponibilità totale di una sala Data Center.
* **Eliminazione dei silos e sicurezza Est-Ovest nativa:** razionalizzazione di oltre 30 host eterogenei e 3 farm isolate in un unico dominio software-defined governato centralmente, con micro-segmentazione granulare per singolo workload.
* **Protezione multilivello resiliente al ransomware:** combinazione verificata di snapshot storage immutabili/frequenti, repliche multi-sito, nastro robotizzato fisicamente separato sul terzo sito e capacità di ripartenza in Cloud DR.
