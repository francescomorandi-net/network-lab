# Lab 17 - Tunnel GRE

## Obiettivo

Implementazione di un tunnel GRE tra due router di frontiera per consentire la comunicazione tra più reti private appartenenti a due sedi remote attraverso un'infrastruttura WAN.

Il tunnel permette di trasportare i pacchetti IP originali mediante incapsulamento GRE, mantenendo la compatibilità con le configurazioni NAT/PAT e le policy di sicurezza basate su ACL già presenti nell'infrastruttura.

### Nota progettuale

Questo laboratorio è stato sviluppato partendo dall'infrastruttura utilizzata per la dimostrazione di NAT/PAT, aggiungendo una seconda sede remota con più reti private, allo scopo di simulare la comunicazione tra due infrastrutture aziendali attraverso una rete WAN.

Il tunnel GRE è stato configurato tra i router di frontiera delle due sedi, utilizzando gli indirizzi IP delle rispettive interfacce WAN come endpoint del tunnel. Questa configurazione consente di trasportare il traffico di più subnet private attraverso un unico collegamento logico, senza richiedere un tunnel separato per ciascuna rete.

Il routing è stato configurato per instradare il traffico destinato alle reti private remote attraverso il tunnel GRE, mantenendo il normale percorso WAN per le altre destinazioni. In questo modo, le configurazioni NAT/PAT già presenti continuano a gestire il traffico verso la rete esterna, mentre le comunicazioni tra le sedi mantengono gli indirizzi IP privati originali.

Questo comportamento è stato osservato anche con **Server0**, per il quale è già configurata una traduzione Static NAT che associa il suo indirizzo IP privato a un indirizzo IP esterno dedicato. Nonostante questa configurazione, quando Server0 comunica con le reti private della sede remota attraverso il tunnel GRE, il suo indirizzo IP privato originale viene mantenuto all'interno del pacchetto incapsulato, senza essere sostituito dall'indirizzo esterno associato alla traduzione statica. Questo dimostra come le configurazioni NAT possano coesistere con un percorso di comunicazione tra sedi che preserva l'indirizzamento privato.

Un altro aspetto particolarmente interessante riguarda l'interazione tra GRE e le policy di sicurezza basate su ACL. Sebbene PC4 non possa raggiungere direttamente gli indirizzi WAN `8.8.8.8` e `8.8.8.16` a causa delle restrizioni configurate, riesce a comunicare correttamente con gli host delle reti private remote attraverso il tunnel GRE. Questo comportamento dimostra come l'incapsulamento modifichi le informazioni IP esterne utilizzate per l'inoltro e il filtraggio del traffico sulla WAN.

La modalità Simulation di Cisco Packet Tracer è stata inoltre utilizzata per osservare direttamente l'incapsulamento GRE, verificando che il pacchetto IP originale venga mantenuto all'interno del nuovo pacchetto IP utilizzato per la comunicazione tra i router.

#### Prerequisiti

Lab13 - Traduzione degli indirizzi IPv4 (NAT/PAT)

## Topologia

![Topologia Lab 17](Lab17_Tunnel_GRE.png)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- Static NAT
- Dynamic NAT
- NAT Overload/PAT
- ACL Standard con nome per la classificazione NAT e il filtraggio del traffico
- GRE (Generic Routing Encapsulation)

## Verifica

- `show running-config`
- `show startup-config`
- `show ip access-lists`
- `show ip interface`
- `show interfaces tunnel 1`
- `show ip nat translations`
- `show ip nat statistics`
- Verifica della connettività end-to-end tramite ping tra le reti private di entrambe le sedi.
- Verifica del corretto funzionamento delle configurazioni NAT/PAT già esistenti.
- Verifica che Server0 mantenga il proprio indirizzo IP privato durante le comunicazioni attraverso il tunnel GRE.
- Verifica che PC4 non possa raggiungere direttamente gli indirizzi WAN `8.8.8.8` e `8.8.8.16`, ma possa comunicare con gli host privati remoti attraverso GRE.
- Verifica dell'incapsulamento GRE utilizzando la modalità Simulation di Cisco Packet Tracer.

## Concetti appresi

Questo laboratorio dimostra come GRE permetta a più reti private appartenenti a sedi remote di comunicare attraverso un unico tunnel logico, senza richiedere una connessione dedicata per ciascuna subnet.

L'integrazione con un'infrastruttura NAT/PAT e ACL già esistente ha permesso di approfondire il rapporto tra routing, traduzione degli indirizzi e incapsulamento, evidenziando come il percorso selezionato e il punto in cui vengono applicate le policy di sicurezza influenzino l'elaborazione dei pacchetti.

Le verifiche di connettività e l'analisi dei pacchetti in Simulation Mode hanno consentito di osservare direttamente il funzionamento di GRE e comprendere la distinzione tra gli indirizzi IP originali e quelli utilizzati per trasportare il traffico attraverso la WAN.
