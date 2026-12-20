# Lab 10 - Configurazione del server DHCP e del DHCP Relay

## Obiettivo

Progettare e implementare una soluzione DHCP centralizzata, utilizzando un router Cisco come server DHCP e le interfacce SVI di livello 3 come agenti DHCP Relay.

Il laboratorio dimostra l'assegnazione dinamica degli indirizzi IPv4 attraverso più VLAN e verifica i requisiti di raggiungibilità di livello 3 tra il server DHCP e gli agenti Relay.

#### Nota progettuale

Un router Cisco dedicato è stato configurato come server DHCP centralizzato, con pool DHCP separati per la VLAN 10 e la VLAN 20.

Poiché il server DHCP si trova in una subnet differente rispetto ai client, le interfacce SVI della VLAN 10 e della VLAN 20 sullo switch di distribuzione sono state configurate come agenti DHCP Relay tramite il comando `ip helper-address`. Questo consente di inoltrare i messaggi DHCP broadcast dei client al server DHCP remoto, permettendo il completamento dell'intero processo DORA attraverso i confini di livello 3.

Il laboratorio verifica inoltre il ruolo del campo `giaddr` nei messaggi DHCP. Il Relay inserisce in questo campo l'indirizzo dell'interfaccia SVI rivolta verso i client, consentendo al server DHCP di identificare la subnet di origine della richiesta e selezionare il pool di indirizzi appropriato.

L'analisi dei pacchetti in Cisco Packet Tracer ha inoltre mostrato che il Relay utilizza l'indirizzo della SVI corrispondente come IP sorgente durante l'inoltro del messaggio DHCP verso il server.

Per dimostrare l'importanza della raggiungibilità bidirezionale di livello 3, il processo DHCP è stato inizialmente testato senza una rotta di ritorno dal server DHCP verso le VLAN dei client, causando il fallimento dello scambio DHCP.

Successivamente, è stata configurata una rotta statica riassuntiva (`192.168.0.0/19`) verso il Relay, garantendo la raggiungibilità sia della VLAN 10 sia della VLAN 20 e consentendo il corretto completamento del processo DHCP.

#### Prerequisiti

Lab07 - Routing Inter-VLAN tramite Switch Virtual Interfaces (SVI)

## Topologia

![Topologia Lab 10](Lab10_DHCP_Server_and_Relay_Configuration.PNG)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- Server DHCP
- DHCP Relay

## Verifica

- `show running-config`
- `show startup-config`
- `show ip dhcp pool`
- `show ip dhcp binding`
- `show ip route`

### Verifica lato client

- `ipconfig /all`
- `ipconfig /renew`

## Concetti appresi

Questo laboratorio dimostra come i servizi DHCP centralizzati possano fornire un indirizzamento IP dinamico attraverso più segmenti di rete grazie all'utilizzo del DHCP Relay.

Evidenzia inoltre la necessità di una corretta raggiungibilità di livello 3 tra il server DHCP e gli agenti Relay, in particolare in questa architettura, dove il Relay inoltra i messaggi DHCP utilizzando come indirizzo IP sorgente quello della SVI rivolta verso i client, anziché l'indirizzo dell'interfaccia direttamente collegata al server DHCP.
