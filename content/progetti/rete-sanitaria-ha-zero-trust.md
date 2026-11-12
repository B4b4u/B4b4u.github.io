---
title: "Rifacimento Backbone Multi-Ospedaliero, Perimetro NGFW & Zero-Trust NAC"
description: "Ridisegno integrale dell'infrastruttura di rete core, data center, campus e SD-WAN per un'azienda sanitaria pubblica multi-presidio H24, con eliminazione dei single point of failure e micro-segmentazione degli apparati elettromedicali."
url: "/progetti/rete-sanitaria-ha-zero-trust/"
type: "progetti"
translationKey: "cs-healthcare-network"
weight: 10
kicker: "Progetto 01 · Architettura di Rete & Sicurezza Critica"
sector: "Sanità Pubblica · H24"
scale: "4 Poli Ospedalieri · 3 Data Center · 25+ Sedi · 350+ Switch"
role: "Network & Security Architect"
metrics:
  - value: "10 Gbps"
    label: "Backbone BGP4 & Dark Fiber"
  - value: "Zero SPOF"
    label: "Cluster NGFW Geografici"
  - value: "30+ Sedi"
    label: "Ospedali, DC & SD-WAN"
  - value: "Zero-Trust"
    label: "NAC HA, NDR & Reti IoMT"
techTags:
  - "BGP4 Core Mesh"
  - "NGFW Multi-VDOM HA"
  - "MLAG Campus & DC"
  - "NAC & IoMT Security"
  - "SD-WAN Dual-Hub"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Contesto & Criticità Iniziali

L'ente sanitario operava su un'infrastruttura stratificata nel tempo a supporto di **4 presidi ospedalieri e direzionali principali**, **3 Data Center** (primario, Disaster Recovery e locale) e **oltre 25 strutture socio-sanitarie territoriali**, con esigenze stringenti di continuità clinica H24:

* **Backbone e apparati datati:** anello geografico legacy a `1 Gbps` con routing ibrido OSPF/statico e parco switch con anzianità media superiore a 10 anni.
* **Segmentazione inefficace e assenza di visibilità:** oltre 170 VLAN di reparto prive di filtraggio est-ovest effettivo e indirizzamento IP statico diffuso, con impossibilità di profilare o isolare dispositivi non censiti e apparati elettromedicali (*IoMT*).
* **Single Point of Failure (SPOF) architetturali:** navigazione Internet centralizzata su un unico snodo, sito di Disaster Recovery dipendente dai core switch del sito primario e sedi periferiche vincolate a circuiti MPLS rigidi, costosi e soggetti a saturazione.

## 2. Architettura di Massima

Il progetto di rinnovamento ha ridefinito l'intera architettura su principi di **separazione dei ruoli, resilienza full-mesh e controllo Zero-Trust**:

<div class="arch-diagram">
  <img src="/images/projects/healthcare-backbone-it.svg" alt="Schema architetturale di massima del backbone multi-ospedaliero BGP4, cluster NGFW Multi-VDOM, NAC e SD-WAN" loading="lazy" />
  <div class="arch-caption">Schema logico sanitizzato · Separazione Backbone BGP4, Cluster NGFW Multi-VDOM, Campus/DC MLAG e SD-WAN territoriale</div>
</div>

* **Backbone Core a 10 Gbps & Routing BGP4 puro:** interconnessione ridondata in fibra spenta proprietaria e link 10 Gbps simmetrici tra i 4 poli principali, isolata su spazio di indirizzamento dedicato `RFC 6598` (`100.64.0.0/10`) per azzerare conflitti IP, con schema gerarchico di *Autonomous System Number* (ASN) per sede e per dominio logico, eliminando ogni rotta statica.
* **Cluster NGFW Geografici & Dominio Multi-VDOM:** disaccoppiamento netto in ogni presidio tra *Firewall Perimetrali* (Internet, VPN, concentratori SD-WAN, interconnessioni sanitarie regionali) e *Firewall di Struttura/DC* (DMZ Data Center, reparti, reti tecniche), attestati in **cluster geografico attivo** su fibra spenta dedicata tra i due poli principali e suddivisi in **VDOM indipendenti** per semplificare governance e policy.
* **Switching Campus/Data Center in MLAG:** rinnovo di oltre 350 switch enterprise su topologie a 2/3 livelli nei presidi e coppie *Top-of-Rack* nei Data Center configurate in **MLAG** (evitando lo stacking sui livelli core/distribuzione per consentire aggiornamenti firmware *hitless* senza disservizio), affiancate da rete di *Management Out-of-Band* dedicata.
* **Micro-Segmentazione Clinica (IoMT) & NAC in Alta Affidabilità:** terminazione di tutte le VLAN sui firewall di struttura, segregazione dedicata per **apparati elettromedicali** (definita con l'Ingegneria Clinica) e impianti tecnici/OT, migrazione a DHCP centralizzato e introduzione di **doppio nodo NAC in HA** integrato con sonde **NDR** ed **EDR** per onboarding controllato e quarantena automatica delle porte in caso di anomalia o sostituzione dispositivo.
* **SD-WAN Dual-Hub per le Sedi Territoriali:** dismissione completa della rete MPLS a favore di connettività in fibra con doppio tunnel IPsec attestato su coppie distinte di poli ospedalieri primari per failover trasparente e *Local Internet Breakout* ispezionato localmente.

## 3. Strategia di Migrazione in Continuità H24

Per tutelare l'operatività ospedaliera continua, il piano di esecuzione è stato ingegnerizzato per fasi parallele a impatto zero sul core clinico:

1. **Management Plane & Staging Isolato:** dispiegamento preventivo delle piattaforme centralizzate di orchestrazione NGFW/Switching/NAC e costruzione in parallelo del nuovo anello BGP4 (con opzione di transito temporaneo IPsec over L3 per svincolarsi da eventuali ritardi di posa delle fibre).
2. **Validazione Convergenza & Interconnessione Controllata:** iniezione di rotte di test e collaudo dei tempi di failover sull'anello isolato per prevenire routing asimmetrico, seguito da un singolo punto controllato di mutua ridistribuzione con l'infrastruttura legacy.
3. **Cutover Graduale per VDOM e Singolo Reparto:** preparazione dei nuovi VDOM su subnet temporanee non sovrapposte e migrazione progressiva asincrona dei servizi critici, dei siti remoti SD-WAN (liberando immediatamente banda e ridondanza) e infine dei singoli reparti ospedalieri in finestre concordate.

## 4. Benefici Architetturali Ottenuti

* **Continuità operativa reale:** eliminazione totale dei punti singoli di guasto, piena autonomia del Data Center di Disaster Recovery e possibilità di manutenzione sugli apparati core senza interruzione dei servizi sanitari.
* **Postura Zero-Trust verificabile:** visibilità puntuale degli asset connessi, isolamento nativo delle apparecchiature elettromedicali e risposta automatizzata tra NAC, firewall e sonde NDR.
* **Scalabilità e riduzione OPEX:** superamento dei colli di bottiglia a 1 Gbps e dei canoni MPLS, con gestione centralizzata uniforme su oltre 30 sedi.
