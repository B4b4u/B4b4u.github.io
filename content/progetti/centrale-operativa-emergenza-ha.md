---
title: "Migrazione Zero-Downtime & Infrastruttura HA per Centrale Operativa di Emergenza H24"
description: "Messa in produzione su cluster SAN 32Gb FC full-SSD e migrazione a caldo senza interruzione di servizio della piattaforma integrata CAD, GIS e CTI/PABX Duplex per una centrale operativa provinciale di emergenza-urgenza sanitaria."
url: "/progetti/centrale-operativa-emergenza-ha/"
type: "progetti"
translationKey: "cs-emergency-dispatch"
weight: 20
kicker: "Progetto 02 · Sistemi Mission-Critical & Continuità H24"
sector: "Emergenza Sanitaria · H24"
scale: "Sala Operativa H24 · 4 Tier Server HA · PABX Duplex · SAN 32Gb FC"
role: "Infrastructure & Migration Architect"
metrics:
  - value: "Zero Fermo"
    label: "Cutover H24 su Linee Soccorso"
  - value: "32Gb FC"
    label: "Cluster HA & SAN Full-SSD"
  - value: "90+ Test"
    label: "Collaudo E2E su PABX Staging"
  - value: "< 5 Min"
    label: "Rollback Parallelo in 5 Step"
techTags:
  - "CAD / GIS / CTI Integration"
  - "SAN 32Gb FC Full-SSD"
  - "PABX Duplex & CSTA"
  - "Cluster DB & L7 HA"
  - "Zero-Downtime Cutover"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Contesto & Criticità Iniziali

L'intervento ha riguardato il rinnovo architetturale completo e la messa in produzione della nuova piattaforma tecnologica integrata di **gestione chiamate, cartografia e coordinamento mezzi (CAD / GIS / CTI)** per una **Centrale Operativa Provinciale di Emergenza-Urgenza Sanitaria H24**, concepita come modello pilota standardizzato per l'estensione su scala multi-centrale:

* **Vincolo assoluto di continuità salvavita:** impossibilità di interrompere o degradare anche per pochi secondi la ricezione delle chiamate di emergenza, il dispacciamento radio dei mezzi di soccorso e la registrazione vocale legale.
* **Complessità di integrazione eterogenea:** necessità di far convergere fonia critica (*PABX Duplex*, code pubbliche prioritarie, forze dell'ordine, postazioni operatore), flussi radio territoriali, portali web per i reparti ospedalieri, anagrafe sanitaria e servizi cloud di geolocalizzazione mobile/video-chiamata.
* **Superamento dell'architettura precedente:** transizione da un applicativo legacy stratificato verso un'infrastruttura multi-tier segregata, ad alta affidabilità e interamente tracciata.

## 2. Architettura di Massima

La nuova architettura on-premise è stata disegnata per eliminare ogni punto singolo di guasto lungo l'intera catena fonia-dati-postazione operatore:

<div class="arch-diagram">
  <img src="/images/projects/emergency-dispatch-it.svg" alt="Schema architetturale di massima della Centrale Operativa Emergenza H24 con cluster SAN 32Gb FC, PABX Duplex, CTI HA e Sala Operativa Dual-NIC" loading="lazy" />
  <div class="arch-caption">Schema logico sanitizzato · Dominio isolato HA su SAN 32Gb FC, doppio link CTI/PABX Duplex e postazioni sala operativa Dual-NIC</div>
</div>

* **Cluster Compute HA, SAN 32Gb FC Full-SSD & Dominio Isolato:** infrastruttura virtualizzata su nodi enterprise multi-socket interconnessi a uno storage **SAN 32Gb Fibre Channel full-SSD**, segregata in un **dominio Active Directory dedicato** con coppia di Domain Controller ridondati per garantire pieno isolamento di sicurezza rispetto alla rete aziendale ordinaria.
* **Stack Applicativo Multi-Tier Ridondato:** separazione rigorosa su quattro livelli ad alta affidabilità: **Web Tier in HA** dietro **Load Balancer Layer 7 HTTPS** (portali operativi e richieste trasporti secondari dai reparti ospedalieri), **Cluster Database Failover (Active/Passive)** con audit log granulare delle missioni, **Application & Radio Gateway Tier** (motore di dispatch, telemetria stati radio, vista anagrafica assistiti) e **doppio nodo Middleware CTI in fault-tolerance automatica**.
* **Integrazione Fonia Critica (PABX Duplex) & Resilienza GIS:** interfacciamento protocollo *CSTA/CTI* ridondato verso la centrale telefonica **PABX Duplex ad alta affidabilità** — con monitoraggio in tempo reale di oltre 10 code pubbliche prioritarie e code personali operatore senza alterare i flussi verso i registratori vocali legali — affiancato da canali esterni sicuri per **video-ispezione / GPS mobile del chiamante** e **cartografia GIS ibrida** con mappe vettoriali offline precaricate su ogni postazione in caso di isolamento WAN.
* **Micro-Segmentazione Firewall & Postazioni Dual-NIC:** postazioni di sala operativa attestate su doppia interfaccia di rete (*Dual-NIC*), regole firewall *least-privilege* tra tutti i tier server, rete fonia, database anagrafici esterni e accessi amministrativi VPN autenticati, con sonde di monitoraggio continuo su servizi ed endpoint HTTPS/TCP.

## 3. Strategia di Cutover H24 & Piano di Rollback

Per eseguire la transizione a centrale operativa attiva senza perdere alcuna chiamata di soccorso, il piano di messa in produzione è stato strutturato su quattro presidi ingegneristici:

1. **Pre-Collaudo End-to-End su PABX di Staging ("Muletto"):** esecuzione preventiva fuori linea di **oltre 90 test case funzionali, prestazionali e di sicurezza** (smistamento code ACD, ribaltamento scheda chiamata su GIS, invio stati radio, stress test di carico e failover dei nodi HA) su una centrale telefonica secondaria speculare a quella di produzione.
2. **Migrazione Progressiva a Blocchi ("Swing" Postazioni):** rotazione graduale a caldo delle postazioni di sala operativa nel nuovo dominio con coesistenza controllata del client legacy e della nuova consolle, mantenendo in ogni istante il 100% dei posti operatore presidiati e operativi.
3. **Cutover CTI Parallelo con Rete di Sicurezza Hardware:** commutazione telefonica assistita dall'attivazione temporanea della *modalità emergenza hardware* sui telefoni fisici capofila del PABX e accensione del nuovo link CTI **mantenendo attivo e inalterato in parallelo il link CSTA legacy**.
4. **Procedura di Rollback Immediato in 5 Step & Presidio H24:** predisposizione di un protocollo formale di ritorno indietro in 5 passaggi eseguibile in meno di 5 minuti (riattivazione emergenza PABX, spegnimento nuovo servizio CTI e riapertura immediata dei client legacy già pre-autenticati), accompagnato da presidio specialistico continuativo in sala operativa su tutti i turni H24.

## 4. Benefici Architetturali Ottenuti

* **Zero disservizio sul soccorso pubblico:** passaggio in produzione completato a centrale attiva senza caduta di chiamate, perdita di registrazioni vocali o interruzione del coordinamento mezzi.
* **Alta affidabilità end-to-end e continuità offline:** eliminazione dei colli di bottiglia su storage, database, web e middleware CTI, con piena operatività cartografica locale anche in scenario di guasto della connettività esterna.
* **Modello standardizzato e replicabile:** definizione di una baseline infrastrutturale, di sicurezza e di collaudo riutilizzabile per la migrazione omogenea di ulteriori centrali operative territoriali.
