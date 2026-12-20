# Lab 15 - Gestione della rete e servizi infrastrutturali

## Obiettivo

Implementazione di un sistema centralizzato di gestione e monitoraggio della rete tramite il protocollo SNMP, integrando servizi infrastrutturali come NTP per la sincronizzazione dell'orario e Syslog per la raccolta dei log.

Implementazione del servizio DNS per la risoluzione dei nomi.

### Nota progettuale

L'architettura centralizza i servizi NTP, Syslog e SNMP su un unico server, mentre DNS viene implementato su un server dedicato. Questo approccio mantiene la topologia semplice, separando al contempo la risoluzione dei nomi dalle funzioni di gestione della rete. In ambienti di produzione di maggiori dimensioni, sarebbe opportuno valutare una maggiore distribuzione dei servizi e l'introduzione di meccanismi di ridondanza.

**NTP – Sincronizzazione dell'orario:** è stata implementata una struttura gerarchica per dimostrare sia la sincronizzazione diretta sia quella a cascata. R1, R2, R3 e SWDIST si sincronizzano direttamente con il server NTP centrale, mentre SW1 e SW2 utilizzano SWDIST e SW4 utilizza R3 come sorgente temporale. Dove supportato, è stata inoltre configurata l'autenticazione tramite chiavi condivise attendibili (*trusted keys*).

**Syslog – Raccolta centralizzata dei log:** tutti i dispositivi di rete inviano messaggi di log al server centrale, mantenendo il livello di severità predefinito (*Informational*, livello 6, e tutti i livelli di maggiore gravità). È stato inoltre abilitato il comando `service timestamps log datetime msec` per includere nei messaggi di log la data e l'ora locali di ciascun dispositivo, con gli orologi degli apparati sincronizzati attraverso NTP.

**SNMP – Monitoraggio e gestione remota della rete:** i dispositivi di rete utilizzano una community Read-Only per il monitoraggio centralizzato. Soltanto SWDIST dispone di un'ulteriore community Read-Write, utilizzata per verificare le operazioni SNMP SET modificando da remoto l'hostname del dispositivo tramite MIB Browser. Per i test è stato utilizzato SNMPv1 a causa delle limitazioni riscontrate nella simulazione di SNMPv3 in Cisco Packet Tracer.

**DNS – Risoluzione dei nomi:** il server DNS dedicato contiene record che associano i nomi dei dispositivi della rete interna ai rispettivi indirizzi IP, consentendo una gestione centralizzata della risoluzione dei nomi.

#### Prerequisiti

Lab09 - OSPF Multi-Area e selezione dei percorsi

## Topologia

![Topologia Lab 15](Lab15_Network_Management_and_Infrastructure_Services.png)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- OSPFv2
- NTP
- Syslog
- SNMP
- DNS

## Verifica

- `show running-config`
- `show startup-config`
- `show ntp status`
- `show ntp associations`
- `show clock detail`
- `show logging`
- Server Syslog: verifica della raccolta centralizzata dei log e dei relativi timestamp.
- SNMP MIB Browser: verifica delle operazioni GET e della gestione remota del dispositivo tramite SNMP SET.
- Test di ping verso i dispositivi interni utilizzando i rispettivi hostname per verificare la risoluzione DNS.

## Concetti appresi

Questo laboratorio ha dimostrato come NTP, Syslog, SNMP e DNS supportino la gestione e il monitoraggio centralizzati dell'infrastruttura di rete.

Ha inoltre evidenziato l'importanza della sincronizzazione NTP e dei timestamp per ottenere messaggi Syslog più chiari, organizzati e cronologicamente coerenti.

Infine, ha permesso di comprendere la differenza tra il monitoraggio SNMP tramite community Read-Only e le operazioni di modifica tramite community Read-Write, oltre alle limitazioni di Cisco Packet Tracer nella simulazione delle funzionalità SNMP più avanzate.
