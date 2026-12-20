# Lab 16 - Autenticazione AAA, RADIUS e IEEE 802.1X

## Obiettivo

Implementazione di un sistema di autenticazione AAA centralizzata tramite server RADIUS per proteggere l'accesso amministrativo SSH ai dispositivi di rete e implementazione dell'autenticazione IEEE 802.1X sulle porte di accesso degli switch, con lo scopo di consentire l'accesso alla rete esclusivamente ai dispositivi che si autenticano correttamente.

### Nota progettuale

Questo laboratorio introduce un sistema di autenticazione centralizzata basato su AAA e RADIUS, integrato nell'infrastruttura di rete già esistente, con lo scopo di proteggere sia gli accessi amministrativi ai dispositivi di rete sia le connessioni degli endpoint alle porte degli switch.

L'autenticazione degli accessi amministrativi tramite SSH è stata affidata a un server RADIUS centralizzato, evitando di utilizzare esclusivamente le credenziali locali configurate sui singoli apparati.

L'autenticazione IEEE 802.1X è stata implementata sulle porte di accesso degli switch. In questa architettura, gli endpoint svolgono il ruolo di *supplicant*, gli switch quello di *authenticator* e il server RADIUS quello di *authentication server*. Gli switch consentono il normale traffico di rete soltanto dopo il completamento dell'autenticazione.

Per dimostrare il funzionamento del controllo degli accessi, PC3 è stato intenzionalmente configurato con credenziali errate. Il dispositivo non supera l'autenticazione IEEE 802.1X e non può comunicare attraverso la porta controllata, come dimostrato dal fallimento dei test di ping.

Durante la configurazione sono stati registrati sul server RADIUS diversi indirizzi IP associati alle interfacce degli apparati di rete. Questa soluzione è stata adottata a causa delle limitazioni di Cisco Packet Tracer, che non consente di selezionare esplicitamente l'indirizzo IP sorgente utilizzato per le comunicazioni RADIUS.

#### Prerequisiti

Lab15 - Gestione della rete e servizi infrastrutturali

## Topologia

![Topologia Lab 16](Lab16_AAA,_RADIUS_and_IEEE_802.1X_Authentication.png)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- OSPFv2
- AAA
- RADIUS
- IEEE 802.1X
- SSH

## Verifica

- `show running-config`
- `show startup-config`
- Verifica dell'accesso SSH dagli endpoint a ciascun dispositivo di rete tramite autenticazione RADIUS.
- Verifica della connettività end-to-end tramite ping da tutti gli host, incluso PC3 con credenziali IEEE 802.1X intenzionalmente errate, per confermare che l'accesso non autorizzato alla rete venga negato.

## Concetti appresi

Questo laboratorio evidenzia l'importanza dell'autenticazione centralizzata nella gestione della sicurezza di una rete aziendale, permettendo di controllare gli accessi attraverso un unico server RADIUS.

L'integrazione di AAA/RADIUS con SSH e IEEE 802.1X ha permesso di implementare due distinti livelli di controllo: la protezione degli accessi amministrativi ai dispositivi di rete e l'autenticazione degli endpoint sulle porte degli switch.

Le verifiche effettuate hanno dimostrato il corretto funzionamento di entrambi i meccanismi, evidenziando come l'autenticazione IEEE 802.1X impedisca il normale accesso alla rete ai dispositivi che non presentano credenziali valide.
