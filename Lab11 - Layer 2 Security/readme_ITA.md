# Lab 11 - Sicurezza di livello 2

## Obiettivo

Progettare e implementare un'infrastruttura di accesso sicura a livello 2, combinando diverse funzionalità di sicurezza Cisco per proteggere la rete da server DHCP non autorizzati, attacchi DHCP Starvation, ARP Spoofing e accessi non autorizzati.

Il laboratorio dimostra come più meccanismi di sicurezza di livello 2 possano operare insieme per rafforzare la sicurezza del livello di accesso, mantenendo il normale funzionamento della rete per i dispositivi autorizzati.

#### Nota progettuale

DHCP Snooping è stato configurato per consentire i messaggi DHCP provenienti dalle porte dell'infrastruttura considerate attendibili (*trusted*), applicando al contempo un limite alla frequenza dei messaggi DHCP sulle porte di accesso non attendibili (*untrusted*), per mitigare gli attacchi DHCP Starvation.

Successivamente, è stato implementato Dynamic ARP Inspection (DAI), utilizzando la tabella di associazione IP-MAC di DHCP Snooping (*binding table*) per verificare il traffico ARP e fornire protezione contro gli attacchi ARP Spoofing.

Durante l'implementazione, è stata prestata particolare attenzione a **DHCP Option 82 (Relay Agent Information Option)**. Quando DHCP Snooping è abilitato, gli switch di accesso possono inserire informazioni Option 82 nei messaggi DHCP inoltrati. A seconda della configurazione del Relay Agent o del server DHCP, questi pacchetti possono essere accettati, ignorati o rifiutati. Poiché Option 82 non era necessaria per questo laboratorio, è stata disabilitata sullo switch di accesso, mantenendo la compatibilità con l'implementazione DHCP Relay già esistente.

Port Security è stato configurato consentendo un massimo di un indirizzo MAC sicuro per ciascuna porta di accesso. Per gli host con indirizzamento dinamico è stato utilizzato l'apprendimento *sticky*, mentre l'host configurato staticamente è stato protetto mediante l'inserimento manuale di un indirizzo MAC sicuro.

È stata selezionata la modalità di violazione `restrict`, per bloccare i dispositivi non autorizzati senza interrompere il normale funzionamento delle porte utilizzate dagli host legittimi, mantenendo inoltre la possibilità di rilevare le violazioni di sicurezza.

Come ulteriore misura di protezione di livello 2 (*Layer 2 hardening*), tutte le interfacce degli switch non utilizzate sono state disabilitate amministrativamente e assegnate a una VLAN inutilizzata (VLAN 99), riducendo la superficie di attacco e prevenendo accessi non autorizzati alla rete.

#### Prerequisiti

Lab10 - Configurazione del server DHCP e del DHCP Relay

## Topologia

![Topologia Lab 11](Lab_11_Layer_2_Security.PNG)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Port Security

## Verifica

- `show running-config`
- `show startup-config`
- `show ip dhcp snooping`
- `show ip dhcp snooping binding`
- `show ip arp inspection`
- `show ip arp inspection interfaces`
- `show port-security`
- `show port-security interface`

### Verifica lato client

- `ipconfig /all`
- `ipconfig /renew`

## Concetti appresi

Questo laboratorio dimostra come diverse funzionalità di sicurezza di livello 2 possano operare insieme per proteggere il livello di accesso della rete.

DHCP Snooping definisce il modello di attendibilità delle porte e costruisce la tabella delle associazioni IP-MAC, Dynamic ARP Inspection utilizza queste informazioni per verificare il traffico ARP e Port Security limita la possibilità di collegare dispositivi non autorizzati alle porte fisiche di accesso.

Il laboratorio evidenzia inoltre l'importanza di configurare correttamente DHCP Option 82 e le interfacce trusted, per garantire sia la sicurezza sia l'interoperabilità con i servizi di rete esistenti.
