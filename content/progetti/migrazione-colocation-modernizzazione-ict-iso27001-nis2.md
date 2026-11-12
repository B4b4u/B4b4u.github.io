---
title: "Migrazione Data Center in Colocation, Modernizzazione ICT & Adeguamento ISO 27001 / NIS2"
description: "Trasferimento Data Center a fermo minimo tramite overlay VxLAN su IPsec Aggregate (10 Gbps / BGP), evoluzione verso IAM modulare e hypervisor Open Source, standardizzazione VPN B2B e supporto tecnico per certificazione ISO/IEC 27001 e qualifica NIS2 Supply Chain."
url: "/progetti/migrazione-colocation-modernizzazione-ict-iso27001-nis2/"
type: "progetti"
translationKey: "cs-colocation-iso-nis2"
weight: 70
kicker: "Progetto 07 · Migrazione Colocation, Modernizzazione ICT & Compliance NIS2"
sector: "Impresa B2B & Filiera Strategica NIS2"
scale: "Sede HQ + Polo Colocation 10 Gbps · Rete L3 BGP · SGSI ISO 27001 & NIS2"
role: "Lead Infrastructure & Cybersecurity Advisor"
metrics:
  - value: "VxLAN / IPsec"
    label: "Migrazione Colocation 10G a fermo minimo"
  - value: "L3 BGP & CGNAT"
    label: "Refactoring rete e VPN B2B zero-overlap"
  - value: "IAM, MFA & VE"
    label: "Modernizzazione Directory, DNS e Hypervisor"
  - value: "ISO 27001 · NIS2"
    label: "Controlli Annex A, procedure ICT e Supply Chain"
techTags:
  - "VxLAN over IPsec Aggregate"
  - "10G Colocation & BGP"
  - "VPN B2B CGNAT (RFC 6598)"
  - "IAM, MFA & Open-Source VE"
  - "ISO/IEC 27001 & NIS2"
hideMeta: true
ShowToc: false
ShowPostNavLinks: false
draft: false
---

## 1. Contesto & Obiettivi di Trasformazione

Un'azienda tecnologica B2B operante come **fornitore strategico per grandi committenti soggetti alla Direttiva NIS2** aveva la necessità di coniugare il trasferimento fisico del proprio Data Center primario con un salto di maturità strutturale sia sul piano architetturale sia su quello della governance di sicurezza:

* **Trasloco Data Center senza blocchi operativi:** migrazione dei sistemi di virtualizzazione e core networking da un polo hosting storico interconnesso in fibra spenta (*Dark Fiber* Layer 2) verso una nuova infrastruttura di **Colocation a 10 Gbps**, preservando la continuità delle VLAN condivise durante il *lift-and-shift* per poi superare definitivamente i limiti del Layer 2 esteso.
* **Debito tecnico su identità, rete e virtualizzazione:** presenza di piattaforme directory monolitiche legacy, subnet stratificate nel tempo, tunnel VPN eterogenei verso clienti/partner e necessità di pianificare l'evoluzione verso stack di virtualizzazione e gestione identità moderni, sostenibili e dotati di MFA nativa.
* **Certificazione ISO/IEC 27001 & Qualifica Fornitori NIS2:** passaggio da prassi sistemistiche consuetudinarie a procedure ICT formalizzate, verificabili e allineate ai controlli dell'**Annex A (`ISO/IEC 27001:2022`)**, requisito essenziale anche per superare i *Vendor Risk Assessment* imposti dai clienti corporate regolamentati.

## 2. Architettura Target & Evoluzione Infrastrutturale

Il programma plurifase ha combinato ingegneria di rete avanzata per la migrazione a caldo con il rinnovamento progressivo dello stack infrastrutturale e perimetrale:

<div class="arch-diagram">
  <img src="/images/projects/colocation-nis2-modernization-it.svg" alt="Schema architetturale sanitizzato della migrazione in Colocation 10 Gbps via VxLAN/IPsec e BGP, modernizzazione IAM/MFA e hypervisor su SAN, standardizzazione VPN B2B su CGNAT e governance ISO 27001 / NIS2" loading="lazy" />
  <div class="arch-caption">Schema logico sanitizzato · Transizione HQ ↔ Colocation 10G (VxLAN/IPsec → BGP), modernizzazione stack ICT e presidio ISO 27001 / NIS2</div>
</div>

* **Migrazione Colocation tramite *VxLAN over IPsec Aggregate* e Transizione a L3 BGP:** disaccoppiamento del trasporto fisico (*underlay*) dal livello logico (*overlay*) configurando un **aggregato IPsec** su cui incapsulare `VxLAN`. La soluzione è stata validata preventivamente sulla *Dark Fiber* esistente spostando le VLAN di produzione sul tunnel cifrato prima del trasloco fisico; all'attivazione del nuovo link a **10 Gbps** verso il polo di Colocation è bastato associare i nuovi tunnel all'aggregato per ripristinare istantaneamente i servizi, avviando poi la **Fase 2 verso una rete Full-Routed Layer 3 con peering dinamico BGP** e uscita Internet centralizzata su NGFW.
* **Audit Spazi IP & Standardizzazione VPN B2B Zero-Overlap (`RFC 6598`):** censimento completo di subnet, interfacce VLAN/loopback e rotte sui firewall di sede e Data Center, accompagnato dalla definizione di uno **standard vincolante per le VPN IPsec Site-to-Site** verso clienti e partner: adozione esclusiva di `IKEv2` con cifratura autenticata `AES-256-GCM` / gruppi ellittici `ECP` con `PFS`, scambio chiavi *Out-of-Band* cifrato e **doppio NAT simmetrico obbligatorio su spazio CGNAT (`100.64.0.0/10`)** con *Proxy-ID* rigorosi per eliminare alla radice ogni conflitto di indirizzamento `RFC 1918`.
* **Modernizzazione IAM, MFA, DNS & Piattaforma di Virtualizzazione:** progettazione della dismissione dei vecchi servizi directory monolitici a favore di uno **stack modulare Enterprise Open Source** (Directory LDAP/AD strutturata, portale web *Self-Service Password* per gli utenti, motore **MFA** centralizzato con supporto token hardware e separazione tra **DNS autoritativo e ricorsivo**), affiancata dal piano di evoluzione dell'hypervisor verso **piattaforma di virtualizzazione Enterprise Open Source su storage SAN** e backup **3-2-1 immutabili e cifrati**.
* **Hardening Perimetrale, Ottimizzazione Log & Vulnerability Assessment:** riordino delle policy NGFW, tuning e *rate-limiting* del collettore centralizzato dei log di sicurezza, esecuzione di cicli di **Vulnerability Assessment** e coordinamento **Penetration Test** sui portali e servizi esposti con rimozione immediata dei vettori di enumerazione e superficie superflua.

## 3. Governance Operativa, ISO/IEC 27001 & Filiera NIS2

Parallelamente ai cantieri tecnologici, l'affiancamento continuativo ha strutturato l'impianto procedurale e documentale del reparto ICT:

1. **Formalizzazione delle Procedure ICT:** redazione e revisione tecnica delle procedure operative chiave (*Gestione Identità e Controllo Accessi onboarding/offboarding*, *Change Management infrastrutturale*, *Patch & Vulnerability Management*, *Backup & Restore Policy con test periodici*, *Incident Handling & Prontezza ICT per la Continuità Aziendale*) e aggiornamento dell'*Asset Inventory* e degli schemi di rete.
2. **Allineamento Tecnico `ISO/IEC 27001:2022` (Annex A):** verifica puntuale della coerenza tra matrici di responsabilità (`RGSI`, `Amministratori di Sistema`, `Responsabili di Processo`), controlli tecnici implementati sui sistemi e requisiti della norma, curando la raccolta sistematica delle **evidenze oggettive** e partecipando agli audit dell'Organismo di Certificazione.
3. **Qualifica Fornitori & Compliance NIS2 Supply Chain:** adeguamento delle misure tecniche, delle tempistiche di notifica incidenti e della postura documentale ai capitolati di sicurezza imposti dai grandi committenti soggetti a NIS2, assistendo l'azienda nella compilazione tecnica dei questionari di *Vendor Risk Assessment*.

## 4. Risultati Ottenuti

* **Continuità di business durante il cambio Data Center:** trasferimento dell'infrastruttura critica in Colocation `10 Gbps` senza impatti sull'operatività aziendale grazie all'architettura ponte `VxLAN over IPsec Aggregate`, seguita dalla razionalizzazione *Full-Routed* BGP.
* **Sicurezza B2B standardizzata e scalabile:** azzeramento dei conflitti di rete nelle interconnessioni con clienti/fornitori tramite doppio NAT su spazio `CGNAT` e profili crittografici moderni verificabili.
* **Vantaggio competitivo nella Supply Chain regolamentata:** trasformazione della conformità `ISO/IEC 27001` e `NIS2` da adempimento formale a reale solidità tecnica documentata, abilitando la qualifica presso committenti enterprise.
