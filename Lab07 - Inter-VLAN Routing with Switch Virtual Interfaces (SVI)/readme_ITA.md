# Lab 07 - Routing Inter-VLAN tramite Switch Virtual Interfaces (SVI)

## Obiettivo

L'obiettivo di questo laboratorio è implementare il routing Inter-VLAN utilizzando le Switch Virtual Interfaces (SVI) su uno switch multilayer.

Sostituendo l'architettura Router-on-a-Stick con lo switching di livello 3, la rete adotta una struttura più scalabile e orientata agli ambienti aziendali, mantenendo la segmentazione logica tra le VLAN.

Inoltre, viene introdotta una VLAN di management dedicata, per separare il traffico di gestione dell'infrastruttura dal traffico degli utenti e preparare la rete a future implementazioni di sicurezza e amministrazione.

## Topologia

![Topologia Lab 07](Lab_07_Inter-VLAN_Routing_with_Switch_Virtual_Interfaces_(SVI).PNG)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- Switch Virtual Interface (SVI)
- Routing Inter-VLAN

## Verifica

- `show running-config`
- `show startup-config`
- `show interfaces status`
- `show interfaces trunk`
- `show vlan brief`
- `show ip interface brief`
- `show ip route`
- Verifica della connettività end-to-end tramite ping
- Verifica del percorso tramite `traceroute`

## Concetti appresi

Questo laboratorio dimostra come le Switch Virtual Interfaces (SVI) consentano il routing Inter-VLAN, eliminando la necessità di utilizzare un router esterno.

Inoltre, rafforza la comprensione dello switching di livello 3, dei gateway predefiniti e della segmentazione logica della rete, introducendo una VLAN di management dedicata per separare il traffico di gestione dell'infrastruttura da quello degli utenti, all'interno di un'architettura aziendale più scalabile.
