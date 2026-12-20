# Lab 06 - Routing Inter-VLAN tramite Router-on-a-Stick (ROAS)

## Obiettivo

L'obiettivo di questo laboratorio è implementare il routing Inter-VLAN utilizzando l'architettura Router-on-a-Stick (ROAS).

Attraverso la configurazione di sottointerfacce IEEE 802.1Q, il router fornisce connettività di livello 3 tra VLAN precedentemente isolate, mantenendo la segmentazione di livello 2.

### Nota progettuale e prerequisiti

Lab 05 - VLAN e trunking IEEE 802.1Q

La topologia è stata intenzionalmente mantenuta invariata rispetto al laboratorio precedente, per dimostrare chiaramente l'implementazione della tecnologia Router-on-a-Stick (ROAS).

Sebbene questa architettura asimmetrica non sia rappresentativa di un ambiente di produzione, permette di evidenziare efficacemente la soluzione alle limitazioni di comunicazione introdotte nel laboratorio precedente.

## Topologia

![Topologia Lab 06](Lab06_Router-on-a-stick_(ROAS)_Inter-VLAN_Routing.PNG)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- Router-on-a-Stick (ROAS)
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

Questo laboratorio dimostra come Router-on-a-Stick (ROAS) consenta il routing Inter-VLAN, fornendo connettività di livello 3 tra VLAN precedentemente isolate attraverso un unico collegamento trunk IEEE 802.1Q.

Inoltre, rafforza la comprensione della relazione tra VLAN, subnet IP e gateway predefiniti, mostrando come una corretta configurazione del routing di livello 3 permetta la comunicazione tra le reti mantenendo la segmentazione di livello 2.
