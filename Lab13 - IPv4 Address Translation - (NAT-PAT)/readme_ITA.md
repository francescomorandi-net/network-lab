# Lab 13 - Traduzione degli indirizzi IPv4 (NAT/PAT)

## Obiettivo

Implementare e verificare diversi meccanismi di traduzione degli indirizzi IPv4 sul router di frontiera della rete, integrando Static NAT, Dynamic NAT e NAT Overload/PAT con le policy di accesso alla rete già esistenti.

Il laboratorio dimostra come diverse reti interne possano utilizzare differenti metodi di traduzione, mantenendo criteri di classificazione NAT chiari e privi di sovrapposizioni.

### Nota progettuale

La topologia riprende quella del Lab 12 – Policy di accesso alla rete tramite ACL, mantenendo le policy di traffico precedentemente implementate e introducendo la traduzione degli indirizzi IPv4 sul router Edge.

Sono stati implementati tre diversi meccanismi di traduzione:

- **Static NAT:** associa Server0 (`192.168.30.2`) a un indirizzo IP pubblico dedicato, realizzando una traduzione permanente uno-a-uno e consentendo di raggiungere il server dall'esterno tramite il suo indirizzo *Inside Global*.

- **Dynamic NAT:** traduce gli indirizzi degli host appartenenti alla rete Servers (`192.168.20.0/24`), utilizzando indirizzi IP pubblici assegnati dinamicamente da un pool configurato.

- **PAT (NAT Overload):** fornisce la traduzione degli indirizzi per l'accesso a Internet della rete Users (`192.168.10.0/24`), consentendo a più host interni di condividere l'indirizzo IP pubblico del router Edge.

La rete Restricted (`192.168.40.0/24`) è stata intenzionalmente esclusa dalla classificazione NAT, in coerenza con la restrizione dell'accesso a Internet già implementata nel Lab 12.

La classificazione NAT è stata progettata intenzionalmente per evitare sovrapposizioni non necessarie tra le regole di corrispondenza (*matching*). Le reti associate a Static NAT, Dynamic NAT o soggette a restrizioni di accesso sono esplicitamente escluse dalla classificazione PAT.

Questo approccio permette di identificare immediatamente il comportamento di traduzione previsto e migliora la leggibilità della configurazione, le attività di troubleshooting e la futura manutenzione.

Sono stati inoltre utilizzati nomi descrittivi per le ACL e i pool NAT, così da rendere più facilmente identificabile la relazione tra la classificazione del traffico e le relative policy di traduzione.

#### Prerequisiti

Lab12 - Policy di accesso alla rete tramite ACL

## Topologia

![Topologia Lab 13](Lab13_IPv4_Address_Translation_NAT_PAT.png)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- Static NAT
- Dynamic NAT
- NAT Overload/PAT
- ACL Standard con nome per la classificazione NAT e il filtraggio del traffico

## Verifica

- `show running-config`
- `show startup-config`
- `show ip access-lists`
- `show ip interface`
- `show ip nat translations`
- `show ip nat statistics`
- Generazione di traffico attraverso il confine NAT per verificare le traduzioni tramite ping

## Concetti appresi

Static NAT fornisce un'associazione permanente uno-a-uno tra indirizzi IP, Dynamic NAT assegna indirizzi *Inside Global* provenienti da un pool configurato, mentre PAT consente a più host interni di condividere un unico indirizzo IP pubblico.

La classificazione NAT deve essere progettata in modo chiaro e intenzionale. In questo laboratorio, le regole di traduzione sono state mantenute prive di sovrapposizioni, per migliorare la leggibilità, la prevedibilità del comportamento, le attività di troubleshooting e la manutenibilità della configurazione.

NAT e le policy di accesso alla rete svolgono funzioni differenti: NAT esegue la traduzione degli indirizzi, mentre le ACL determinano quale traffico sia consentito o negato.

Di conseguenza, la rete Restricted rimane esplicitamente bloccata dalla policy di accesso già esistente ed è inoltre esclusa dalla classificazione NAT.
