---
title: "Segregazione Reti IT/OT, Sicurezza SCADA & Governance IEC 62443 per Trasporto Pubblico Critico"
description: "Progettazione costruttiva della segregazione IT/OT/Segnalamento su dorsale IEEE 802.1aq SPB Multi-VRF per un grande operatore di trasporto metropolitano H24: Industrial DMZ, analisi passiva su Digital Twin OT, Design Authority Operativa (MOP/SAT) e percorso di certificazione IEC 62443 (SL-T 3) / NIS2."
url: "/progetti/segregazione-it-ot-trasporto-metropolitano-iec62443/"
type: "progetti"
translationKey: "cs-rail-ot-iec62443"
weight: 80
kicker: "Progetto 08 · Cybersecurity OT, Segregazione Ferroviaria & Compliance IEC 62443 / NIS2"
sector: "Trasporto Pubblico Metropolitano & Infrastrutture Critiche"
scale: "100+ Siti (Stazioni, Sottostazioni & Depositi) · 3 Data Center & Sale H24 · Backbone SPB Multi-VRF"
role: "OT Network Security Architect & Operational Design Authority"
metrics:
  - value: "IT · iDMZ · OT · SIL"
    label: "Segregazione a 3 domini e Safety ferroviaria"
  - value: "802.1aq SPB & VRF"
    label: "Micro-segmentazione NGFW su dorsale H24"
  - value: "Digital Twin OT"
    label: "Analisi passiva zero-touch, MOP e SAT"
  - value: "IEC 62443 SL-T 3"
    label: "Zones & Conduits, NIS2 e Compliance Pack"
techTags:
  - "IEC 62443 (SL-T 3) & NIS2"
  - "Purdue Model & Industrial DMZ"
  - "IEEE 802.1aq SPB & Multi-VRF"
  - "Passive OT Digital Twin"
  - "Design Authority, MOP & SAT"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Contesto & Vincoli Mission-Critical H24

Un primario operatore di **trasporto pubblico metropolitano e infrastruttura ferroviaria urbana** (oltre **100 siti** tra stazioni sotterranee, sottostazioni elettriche e depositi di superficie elettrificati, **3 Data Center**, Sale Operative H24 e flotta connessa su APN mobile dedicato) ha avviato un programma strutturale di **segregazione delle reti IT e OT** e messa in sicurezza dei sistemi industriali, in allineamento allo standard internazionale **`IEC 62443`** e alla **Direttiva NIS2** per il settore Trasporti:

* **Continuità di servizio H24 e priorità assoluta alla *Functional Safety* (`SIL`):** su un'infrastruttura ferroviaria in esercizio continuo — con finestre di manutenzione notturna estremamente ridotte — la sicurezza fisica dei passeggeri e la regolarità della marcia treni prevalgono sempre su controlli informatici invasivi (*Safety-Aware Cyber Engineering*), escludendo qualsiasi scansione attiva o modifica non validata verso PLC, RTU e apparati SCADA legacy.
* **Stratificazione *brownfield* su dorsale multiservizio ad altissima capacità:** nel tempo sulla medesima dorsale ottica ad alta affidabilità convivevano **oltre 20 domini `VRF`** eterogenei (telecontrollo trazione elettrica e sottostazioni, PLC impianti di stazione, scale mobili/ascensori e antincendio, TVCC, radio `TETRA` e colonnine SOS, bigliettazione elettronica, impianti PLC di ricarica elettrica ad alta potenza nei depositi, oltre a flussi legacy di fonia e ufficio IT da scorporare).
* **Necessità di *Design Authority* indipendente verso la certificazione `SL-T 3`:** esigenza di tradurre le evidenze di assessment in un progetto costruttivo rigoroso (`HLD`/`LLD`), procedure esecutive di migrazione a impatto zero e validazione super partes dei collaudi eseguiti dai system integrator di campo, fino alla predisposizione del fascicolo probatorio per l'ente certificatore.

## 2. Architettura Target: Modello Purdue, Industrial DMZ & Fabric SPB

L'architettura di riferimento ridisegna la postura difensiva lungo l'intero stack **Purdue (`Livelli 0–5`)**, coniugando l'efficienza di trasporto della dorsale carrier-grade con una micro-segmentazione granulare dei flussi industriali:

<div class="arch-diagram">
  <img src="/images/projects/rail-ot-iec62443-it.svg" alt="Schema architetturale sanitizzato della segregazione IT, Industrial DMZ, backbone OT IEEE 802.1aq SPB Multi-VRF e Segnalamento Safety-Critical SIL, con Digital Twin OT passivo e percorso IEC 62443 SL-T 3 / NIS2" loading="lazy" />
  <div class="arch-caption">Schema logico sanitizzato · Segregazione a 3 domini (IT · iDMZ · OT · Segnalamento SIL) su fabric IEEE 802.1aq SPB Multi-VRF, Digital Twin passivo e governance IEC 62443</div>
</div>

* **Separazione rigorosa a 3 Domini (`IT`, `OT`, `Segnalamento SIL`) & Industrial DMZ (`iDMZ`):** eliminazione di ogni attraversamento diretto tra rete **Enterprise IT** (sistemi gestionali, postazioni ufficio, VoIP corporate) e rete **Industrial OT**, introducendo una **Industrial DMZ (`Livello 3.5`)** presidiata da cluster **NGFW ad alta affidabilità**. Tutti gli scambi dati, la telemetria e gli accessi remoti dei fornitori transitano esclusivamente tramite *Jump Host* autenticati con **PAM/MFA** e proxy applicativi in `iDMZ`, affiancati dalla separazione dei domini Active Directory/DNS dedicati all'OT e dal rigoroso isolamento fisico/logico del dominio di **Segnalamento Ferroviario *Safety-Critical* (`SIL`)** (limitato ai soli flussi diagnostici mediati).
* **Micro-segmentazione *Zones & Conduits* su Backbone `IEEE 802.1aq SPB` (`IS-IS MAC-in-MAC`):** razionalizzazione dei domini di servizio (`ISID` / `VRF`) sul fabric ottico gerarchico `10G / 40G / 100G+`, scorporando definitivamente le VLAN gestionali IT dagli apparati di stazione, correggendo le estensioni Layer 2 improprie di linea e terminando i **Conduits inter-zona** sui firewall di segmentazione OT con ispezione applicativa dei protocolli industriali (`Modbus`, `IEC 60870-5-104`) e isolamento dedicato per l'infrastruttura di ricarica elettrica dei depositi e l'APN mobile dei mezzi di superficie.
* **Analisi Passiva *"Zero-Touch"* & Validazione su Digital Twin OT:** acquisizione e normalizzazione delle evidenze raccolte tramite sonde passive non invasive (`SPAN`/`TAP`) senza iniettare alcun pacchetto sulla rete di campo. L'utilizzo di un **Digital Twin OT offline** consente di consolidare l'*Asset Inventory* di PLC/RTU/SCADA, ricostruire la matrice reale delle comunicazioni del *System under Consideration (`SuC`)*, correlare l'esposizione CVE con la criticità di esercizio e simulare virtualmente l'effetto delle policy firewall prima dell'applicazione in produzione, integrando i flussi di allarme verso il **SOC**.

## 3. Design Authority Operativa, Ingegneria di Migrazione & Compliance IEC 62443

Il contributo specialistico ha presidiato le fasi ad alto valore ingegneristico lungo il ciclo di vita del programma con ruolo di **Design Authority Operativa**:

1. **Progettazione Costruttiva (`Blueprint`, `HLD` & `LLD`):** normalizzazione dei dati di assessment e del *Safety-Aware High-Level Risk Assessment (`HLRA`, `IEC 62443-3-2`)* per redigere le specifiche costruttive dei cluster NGFW OT, il piano di indirizzamento/routing inter-VRF, le matrici delle regole *Zones & Conduits* e i prerequisiti architetturali per i lotti successivi.
2. **Piani Operativi di Cantiere, *Site Readiness* & `MOP` con Rollback:** traduzione del *Low-Level Design* in **Piani Operativi di Cantiere**, checklist di **Site Readiness** (logistica, accessi, prerequisiti di sicurezza e interferenze) e **Method of Procedure (`MOP`)** passo-passo per le migrazioni progressive per linea e per sito, progettati per concludersi — o eseguire un **rollback deterministico garantito** — entro le strette finestre notturne fuori esercizio.
3. **Validazione *Pre-Deploy* & Supervisione Tecnica Collaudi (`SAT`):** verifica preventiva di conformità delle configurazioni predisposte dai system integrator terzi rispetto al progetto costruttivo, risoluzione delle anomalie pre-rilascio e supervisione specialistica dei **Site Acceptance Test (`SAT`)** in campo con controllo formale delle evidenze prodotte.
4. **Supporto alla Certificazione `IEC 62443-3-3` (`SL-T 3`) & `NIS2`:** predisposizione del **Compliance Pack** documentale, motivazione ingegneristica delle **misure compensative** applicate agli apparati industriali non aggiornabili e difesa tecnica delle scelte architetturali nei tavoli di verifica e certificazione.

## 4. Risultati & Valore Architetturale

* **Innalzamento strutturale della resilienza cyber senza impatti sulla marcia treni:** transizione controllata da una rete multiservizio storicamente permeabile a un modello *Zones & Conduits* rigoroso che tutela in modo nativo i vincoli di *Functional Safety* e la continuità H24 del trasporto pubblico.
* **Governo ingegneristico dei fornitori e riduzione del rischio di cutover:** la combinazione di simulazione preventiva su Digital Twin, validazione *Pre-Deploy* e procedure `MOP` con rollback elimina le improvvisazioni in cantiere durante i rilasci progressivi su oltre cento impianti.
* **Conformità certificabile `IEC 62443 (SL-T 3)` e prontezza `NIS2`:** piena tracciabilità tra analisi del rischio industriale, controlli tecnici NGFW/iDMZ, monitoraggio SOC ed evidenze oggettive di collaudo (`SAT`) pronte per l'audit di terza parte.
