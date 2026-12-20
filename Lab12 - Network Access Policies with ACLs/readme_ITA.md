# Lab 12 - Policy di accesso alla rete tramite ACL

## Obiettivo

Implementare e verificare policy di accesso alla rete utilizzando ACL Standard ed Extended all'interno di una topologia OSPF Multi-Area già esistente, controllando la comunicazione tra le reti interne, l'accesso a servizi specifici e il traffico da e verso Internet.

### Nota progettuale

- **Policy 1 – Protezione Anti-Spoofing verso Internet**

  Una ACL Standard è stata applicata in ingresso sull'interfaccia rivolta verso Internet, per bloccare il traffico con indirizzi IP sorgente appartenenti agli intervalli privati RFC1918. Questa configurazione fornisce una protezione anti-spoofing di base contro i pacchetti che entrano nella rete con indirizzi sorgente privati che non dovrebbero provenire da Internet.

- **Policy 2 – Restrizione dell'accesso a Internet**

  L'accesso a Internet dalla rete Restricted (`192.168.40.0/24`) è stato negato mediante una ACL Standard applicata in uscita sull'interfaccia rivolta verso Internet. Questo posizionamento garantisce che venga bloccato soltanto il traffico della rete Restricted effettivamente diretto all'esterno dell'infrastruttura, senza dover escludere esplicitamente le numerose reti interne che devono rimanere raggiungibili.

- **Policy 3 – Isolamento delle reti**

  La comunicazione tra la rete Users (`192.168.10.0/24`) e la rete Restricted (`192.168.40.0/24`) è stata negata in entrambe le direzioni.

  La policy è stata distribuita sui gateway di entrambe le reti, filtrando il traffico non autorizzato vicino alla rispettiva sorgente. Questo impedisce ai pacchetti destinati a essere scartati di attraversare inutilmente l'infrastruttura di routing condivisa.

  Tale approccio riduce inoltre la dipendenza da un unico punto di filtraggio: se una delle due ACL venisse rimossa, l'altra impedirebbe comunque il completamento della comunicazione bidirezionale tra le due reti. Tuttavia, ciò non costituisce una ridondanza completa, poiché il traffico unidirezionale potrebbe ancora raggiungere la rete opposta.

- **Policy 4 – Controllo dell'accesso ai servizi**

  L'accesso dalla rete Users (`192.168.10.0/24`) al server remoto è stato limitato ai protocolli HTTP, HTTPS, DNS e ICMP.

  Tutto il restante traffico proveniente dalla rete Users e diretto al server viene negato, mentre il traffico non interessato da questa policy rimane consentito.

- **Considerazioni sull'utilizzo di un firewall stateful**

  Non è stata implementata una policy speculare specifica per bloccare le connessioni avviate da Internet verso la rete Restricted.

  In una tipica architettura aziendale, questa funzione verrebbe normalmente gestita da un firewall stateful posizionato al perimetro della rete. In questo laboratorio non è stato implementato un firewall, poiché l'obiettivo è concentrarsi specificamente sull'applicazione delle policy tramite ACL.

- **ACL stateless e traffico di risposta del server**

  Non è stata implementata una ACL speculare sul lato server per filtrare il traffico di ritorno verso la rete Users.

  Le ACL tradizionali sono stateless e non mantengono informazioni sulle sessioni stabilite. Le connessioni avviate dai client utilizzano normalmente porte sorgente effimere (*ephemeral ports*), che diventano porte di destinazione nel traffico di risposta del server.

  Di conseguenza, una semplice policy speculare basata sulle porte dei servizi non è in grado di identificare automaticamente il traffico di risposta legittimo.

  Un firewall stateful, invece, mantiene lo stato delle sessioni e può distinguere dinamicamente il traffico di ritorno legittimo dalle nuove connessioni avviate dall'esterno.

- **Test delle ACL e OSPF ECMP**

  Per verificare la Policy 1 – Protezione Anti-Spoofing verso Internet senza aggiungere ulteriori reti esterne alla topologia, sono state configurate interfacce loopback con indirizzi appartenenti agli intervalli privati RFC1918 sul router che simula Internet.

  Durante i test effettuati con `tracert`, sono state osservate sequenze di hop apparentemente insolite, dovute alla presenza di percorsi OSPF ECMP con lo stesso costo ma un numero differente di hop. Questa situazione può portare sonde successive a seguire percorsi diversi.

  Nonostante tale comportamento, il test ha prodotto il risultato previsto, confermando il corretto funzionamento della policy anti-spoofing.

#### Prerequisiti

Lab09 - OSPF Multi-Area e selezione dei percorsi

## Topologia

### Topologia generale

![Topologia generale Lab 12](Lab12_Network_Access_Policies_with_ACLs.png)

### Dettaglio delle policy

![Dettaglio delle policy Lab 12](Lab12_Network_Access_Policies_with_ACLs_details_policies.png)

## Tecnologie

- Dispositivi Cisco
- Cisco IOS
- IPv4
- OSPFv2
- ACL Standard ed Extended con nome

## Verifica

- `show running-config`
- `show startup-config`
- `show ip access-list`
- `show ip interface`
- `show ip route`
- Verifica della connettività end-to-end tramite ping
- Verifica del percorso tramite `traceroute`

## Concetti appresi

Il posizionamento e la direzione di applicazione delle ACL sono importanti quanto la loro configurazione, poiché determinano dove viene filtrato il traffico e con quale efficienza vengono applicate le policy di sicurezza.

Le ACL Standard ed Extended offrono livelli di controllo differenti: le ACL Standard filtrano il traffico in base agli indirizzi sorgente, mentre le ACL Extended consentono un filtraggio più granulare basato su sorgente, destinazione, protocollo e servizio.

Le ACL tradizionali sono stateless e presentano limitazioni nell'applicazione di controlli speculari al traffico client-server. In questo laboratorio non è stata implementata una ACL sul lato server verso la VLAN 10, poiché le risposte alle connessioni avviate dai client sono destinate a porte effimere che non possono essere conosciute in anticipo.

Un controllo stateful, come quello fornito da un firewall, consentirebbe invece dinamicamente il traffico appartenente a sessioni precedentemente stabilite.

Quando più policy di sicurezza devono essere applicate alla stessa interfaccia e nella stessa direzione, le relative regole devono essere combinate all'interno di un'unica ACL.

**N.B. – Routing Multipath:** negli ambienti con percorsi multipli, i risultati di `traceroute` richiedono un'interpretazione attenta, poiché sonde successive possono seguire percorsi differenti e produrre sequenze di hop apparentemente insolite.

Questo comportamento non indica necessariamente un problema di routing o di connettività. Nel laboratorio, nonostante l'output anomalo di `traceroute`, il comportamento del traffico e l'applicazione delle policy hanno prodotto i risultati previsti.
