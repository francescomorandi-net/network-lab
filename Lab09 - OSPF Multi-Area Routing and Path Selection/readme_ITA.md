# Lab 09 - OSPF Multi-Area e selezione dei percorsi

## Obiettivo

Progettare e implementare una rete OSPF Multi-Area per dimostrare la propagazione delle rotte, la selezione dei percorsi e i principali comportamenti del protocollo di routing OSPF.

### Nota progettuale

Poiché questo laboratorio comprende diverse funzionalità avanzate di OSPF che operano insieme, questa nota progettuale evidenzia i principali comportamenti da osservare durante i test della topologia.

La topologia è stata progettata esclusivamente a scopo dimostrativo, per evidenziare specifici comportamenti di OSPF che sarebbero difficili da osservare in una rete di piccole dimensioni e con una struttura semplice.

In particolare, il laboratorio dimostra le seguenti funzionalità:

- **Preferenza delle rotte intra-area rispetto alle rotte inter-area.** Per raggiungere la rete `10.0.0.4`, i costi OSPF sono stati modificati intenzionalmente affinché il percorso attraverso R3 (Area 1) abbia una metrica inferiore rispetto al percorso interamente interno alla Backbone Area. Nonostante ciò, OSPF continua a preferire il percorso intra-area attraverso R1 (`10.0.0.2`) o R2 (`10.0.0.18`), dimostrando che la tipologia della rotta ha una priorità maggiore rispetto alla sola metrica.

- **Equal-Cost Multi-Path (ECMP).** I percorsi attraverso R1 e R2 sono stati configurati con lo stesso costo totale per raggiungere la rete `10.0.0.4`. Di conseguenza, lo switch Layer 3 SWDIST installa entrambe le rotte nella tabella di routing ed esegue il bilanciamento del traffico. Questo comportamento può essere osservato tramite `show ip route` e verificato anche con `traceroute`, che può mostrare percorsi differenti in base alla rotta selezionata da OSPF.

- **Propagazione della rotta predefinita.** Il router di frontiera R2 annuncia una rotta predefinita nel dominio OSPF utilizzando il comando `default-information originate`, simulando l'accesso a una rete esterna (WEB/Internet). Il NAT non è stato configurato intenzionalmente, poiché non rientra negli obiettivi di questo laboratorio e verrà affrontato in un laboratorio dedicato.

- **Interfacce passive (Passive Interface).** Le interfacce collegate alle LAN, dove non sono presenti altri router OSPF, sono state configurate come passive. Questo consente di annunciare le reti senza inviare inutilmente pacchetti Hello. Il comportamento può essere verificato tramite `show ip ospf interface`.

#### Prerequisiti

Lab08 - Rapid PVST+ e migliori pratiche di configurazione

## Topologia

### Topologia generale

![Topologia generale Lab 09](Lab09_OSPF_Multi-Area_Routing_and_Path_Selection.PNG)

### Topologia di routing (vista dettagliata)

![Topologia di routing Lab 09](Lab09_OSPF_Multi-Area_Routing_and_Path_Selection_Routing_View.PNG)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- OSPFv2

## Verifica

- `show running-config`
- `show startup-config`
- `show ip protocols`
- `show ip ospf database`
- `show ip ospf neighbor`
- `show ip ospf interface brief`
- `show ip ospf interface`
- `show ip route`
- Verifica della connettività end-to-end tramite ping
- Verifica del percorso tramite `traceroute`

## Concetti appresi

Questo laboratorio è stato progettato per dimostrare il processo decisionale di OSPF e approfondire la comprensione del funzionamento del protocollo.

Evidenzia inoltre come una corretta progettazione della rete permetta all'amministratore di influenzare il comportamento di OSPF, rendendo le decisioni di routing prevedibili e controllate.
