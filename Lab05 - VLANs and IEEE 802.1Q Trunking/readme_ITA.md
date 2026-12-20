# Lab 05 - VLAN e trunking IEEE 802.1Q

## Obiettivo

Configurare VLAN e trunking IEEE 802.1Q per estendere la connettività di livello 2 tra più switch, implementare le migliori pratiche di sicurezza Layer 2 e verificare la segmentazione della rete basata sulle VLAN.

## Topologia

![Topologia Lab 05](Lab_05_VLANs_and_IEEE_802.1Q_Trunking.PNG)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- VLAN
- Trunking IEEE 802.1Q

#### Configurazioni principali

- VLAN nativa dedicata e non utilizzata
- Limitazione delle VLAN consentite sul collegamento trunk
- Configurazione VLAN intenzionalmente errata per i test di connettività

## Verifica

- `show running-config`
- `show startup-config`
- `show interfaces status`
- `show interfaces trunk`
- `show vlan brief`
- Verifica della connettività end-to-end tramite ping:
  - Tra host appartenenti alla stessa VLAN
  - Verso l'host configurato intenzionalmente nella VLAN errata, per verificare l'isolamento tra VLAN

## Concetti appresi

Questo laboratorio dimostra come le VLAN consentano di segmentare logicamente le reti di livello 2 e come il trunking IEEE 802.1Q permetta di trasportare più VLAN attraverso collegamenti tra switch.

Inoltre, rafforza l'importanza delle migliori pratiche di sicurezza Layer 2 e dimostra come un'assegnazione errata della VLAN impedisca la comunicazione anche tra host appartenenti alla stessa subnet IP.
