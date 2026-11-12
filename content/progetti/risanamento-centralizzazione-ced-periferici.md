---
title: "Audit Infrastrutturale, Hardening & Centralizzazione di CED Dipartimentali Periferici"
description: "Due diligence tecnica sul campo, messa in sicurezza perimetrale/IAM e piano di dismissione delle sale server periferiche per un polo pubblico multi-dipartimento, con rientro dei carichi e delle licenze nel Data Center Centrale in HA."
url: "/progetti/risanamento-centralizzazione-ced-periferici/"
type: "progetti"
translationKey: "cs-peripheral-remediation"
weight: 40
kicker: "Progetto 04 · Audit, Remediation & Consolidamento Sedi"
sector: "Ente Pubblico Multi-Dipartimento"
scale: "3 Dipartimenti · 35+ Subnet · Aule & Laboratori · Rientro in Core DC"
role: "Lead Infrastructure & Security Auditor"
metrics:
  - value: "35+ Subnet"
    label: "Rilievo IP/MAC & Bonifica Conflitti"
  - value: "Zero EoL"
    label: "Piano Dismissione OS & HW >10 Anni"
  - value: "NGFW & IAM"
    label: "Lockdown Accessi, VPN & Domini AD"
  - value: "Core DC"
    label: "Rientro VM, Licenze & Backup HA"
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

## 1. Contesto & Criticità Rilevate in Fase di Audit

Nell'ambito del programma di razionalizzazione delle sedi periferiche di un grande ente pubblico, è stato condotto un **audit tecnico-forense approfondito** su un polo territoriale autonomo a servizio di **3 dipartimenti, laboratori di ricerca, aule informatiche e sale regia multimediali**, facendo emergere gravi rischi operativi e di cybersecurity (*Shadow IT* stratificato):

* **Obsolescenza critica e degrado hardware silente:** presenza in sala server locale di nodi fisici con **12–14 anni di anzianità**, fuori garanzia, con **dischi SAS guasti e batterie dei controller cache RAID esaurite**, oltre a sistemi operativi e database da tempo *End-of-Life* (`Windows Server 2003 / 2008 R2`, release Linux non più supportate).
* **Assenza di backup affidabili e rischi di sicurezza:** salvataggi del cluster di virtualizzazione locale eseguiti manualmente via script verso un **NAS consumer andato fuori servizio**, superfici di amministrazione firewall/switch esposte senza restrizioni rigorose e **doppio dominio Active Directory legacy** con proliferazione di privilegi amministrativi tra gli utenti.
* **Frammentazione di rete e vincoli fisici alla migrazione:** oltre **35 sottoreti pubbliche e private** (`/24`–`/27`) distribuite sui vari piani con **conflitti di IP statici documentati**, autenticazione Wi-Fi di edificio legata a istanze RADIUS sui vecchi controller e software scientifici di laboratorio vincolati a **chiavi hardware USB fisiche** innestate sui server obsoleti.

## 2. Architettura Target & Piano di Risanamento

L'intervento ha definito un percorso strutturato per trasformare il polo periferico in una **sede "edge-only" sicura e priva di server critici locali**, trasferendo l'erogazione dei servizi nel **Data Center Centrale ad Alta Affidabilità**:

<div class="arch-diagram">
  <img src="/images/projects/peripheral-remediation-it.svg" alt="Schema architetturale del piano di audit, hardening NGFW/AD e centralizzazione dei CED dipartimentali periferici verso il Core Data Center" loading="lazy" />
  <div class="arch-caption">Schema logico sanitizzato · Metodologia in 3 fasi e transizione da CED locale degradato a sede Edge servita dal Core Data Center HA</div>
</div>

* **Contenimento Immediato & Hardening Perimetrale (NGFW):** messa in sicurezza prioritaria della coppia di firewall perimetrali di polo con chiusura delle interfacce di gestione esposte, accesso amministrativo confinato su canali VPN/OOB autenticati, revisione delle credenziali degli switch di piano e riordino dei gateway per le oltre 35 subnet di edificio.
* **Bonifica IPAM/DHCP & Segregazione di Piano:** eliminazione sistematica dei conflitti di indirizzamento IP statico rilevati negli uffici, nelle aule didattiche e nelle regie audio-video, separando logicamente le reti docenti/ricerca, laboratori studenti, dispositivi multimediali e management apparati.
* **Rifacimento Identity (AD / IAM) & Continuità Wi-Fi:** superamento dei due domini legacy compromessi da debiti tecnici ultradecennali a favore di una nuova architettura **Active Directory strutturata secondo il principio del minimo privilegio**, disaccoppiando il servizio **RADIUS / 802.1X** dai vecchi server fisici per garantire continuità trasparente alla rete wireless dipartimentale.
* **Svuotamento Sala Server Locale & Onboarding nel Core DC:** piano puntuale di migrazione per ciascuna delle oltre 20 macchine virtuali e dei servizi fisici dipartimentali (distinguendo tra workload migrabili a caldo, applicativi con IP cablati nel codice da isolare/riadattare e sistemi *End-of-Life* da sottoporre a *re-platforming*), accompagnato dalla **centralizzazione dei license server scientifici** per eliminare il vincolo dei dongle USB locali e dall'integrazione nello storage SAN e nel **backup enterprise 3-2-1** centrale.

## 3. Metodologia di Esecuzione sul Campo

1. **Rilievo Fisico & Diagnostica Profonda:** ispezione diretta di rack, linee UPS, apparati di rete e raccolta dei report diagnostici dei controller storage/RAID per individuare i guasti imminenti prima di qualunque operazione di migrazione.
2. **Matrice di Dipendenza per Singolo Workload:** classificazione puntuale di ogni server fisico e virtuale per referente, sistema operativo, stato del supporto, vincoli di rete/licenza e finestra di fermo sostenibile con i laboratori.
3. **Decommissioning Controllato:** trasferimento progressivo sul cluster enterprise centrale, inserimento sotto monitoraggio H24 e spegnimento definitivo delle macchine obsolete e degli storage fuori supporto.

## 4. Benefici Ottenuti

* **Abbattimento immediato del rischio di data-loss e intrusione:** eliminazione dei punti critici legati a controller RAID degradati, NAS di backup guasti, sistemi operativi non patchabili ed esposizioni amministrative.
* **Governance unificata e riduzione dei costi operativi:** superamento della gestione frammentata su sale server dipartimentali non presidiate a favore degli SLA di continuità, sicurezza e backup del Data Center Centrale.
* **Continuità per didattica e ricerca:** tutela delle attività di laboratorio, della copertura Wi-Fi e delle licenze software specialistiche durante l'intero processo di bonifica tecnologica.
