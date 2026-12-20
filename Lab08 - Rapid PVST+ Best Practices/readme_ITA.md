# Lab 08 - Rapid PVST+ e migliori pratiche di configurazione

## Obiettivo

Implementare una configurazione Rapid PVST+ orientata a un ambiente di produzione, selezionando un Root Bridge appropriato, ottimizzando i percorsi di inoltro di livello 2 e proteggendo le porte di accesso tramite PortFast e BPDU Guard, due delle funzionalità STP più rilevanti supportate da Cisco Packet Tracer.

#### Nota progettuale

Per impostazione predefinita, Rapid PVST+ ha eletto uno switch di accesso come Root Bridge, sulla base del Bridge ID più basso.

In questo laboratorio, lo switch di distribuzione è stato intenzionalmente configurato come Root Bridge, per ottenere percorsi di inoltro di livello 2 prevedibili e deterministici, più rappresentativi di un'architettura di rete aziendale e in grado di semplificare le future attività di troubleshooting.

PortFast e BPDU Guard sono stati inoltre configurati su tutte le porte di accesso, per consentire una convergenza più rapida delle porte edge e proteggere la rete da collegamenti accidentali tra switch. Sebbene Cisco IOS permetta comunemente di abilitare queste funzionalità tramite configurazione globale, Cisco Packet Tracer non ne riproduce sempre il comportamento in maniera coerente. Per questo motivo, nel laboratorio sono state configurate singolarmente su ciascuna porta di accesso.

Root Guard e Loop Guard sono stati intenzionalmente esclusi, poiché il loro comportamento non può essere dimostrato in modo affidabile a causa delle limitazioni dell'ambiente Cisco Packet Tracer.

#### Prerequisiti

Lab07 - Routing Inter-VLAN tramite Switch Virtual Interfaces (SVI)

## Topologia

![Topologia Lab 08](Lab_08_Rapid_PVST+_Best_Practices.PNG)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- Rapid PVST+
- PortFast
- BPDU Guard

## Verifica

- `show running-config`
- `show startup-config`
- `show spanning-tree`
- `show spanning-tree interfaces <interface> details`
- `show mac address-table` (verifica dell'apprendimento degli indirizzi MAC e dell'inoltro dei frame attraverso lo spanning tree Rapid PVST+ attivo)
- Verifica della connettività end-to-end tramite ping

## Concetti appresi

Questo laboratorio rafforza la comprensione dell'importanza di Rapid PVST+ nella prevenzione dei loop di livello 2, mantenendo una topologia di rete prevedibile.

Attraverso la selezione manuale del Root Bridge e l'implementazione di PortFast e BPDU Guard sulle porte edge, ho applicato le migliori pratiche comunemente adottate nelle reti aziendali per migliorare sia le prestazioni sia la sicurezza.

La configurazione è stata verificata tramite comandi di controllo STP, analisi della tabella degli indirizzi MAC e utilizzo della modalità Simulation di Cisco Packet Tracer, per osservare il comportamento dell'inoltro dei frame di livello 2.
