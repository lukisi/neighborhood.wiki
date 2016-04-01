# Modulo Neighborhood - Analisi Funzionale

  1. [Ruolo del modulo](#Ruolo_del_modulo)
  1. [Operazioni di base](#Operazioni_di_base)
  1. [Caratteristiche degli archi](#Caratteristiche_degli_archi)
  1. [Identità multiple in un nodo](#Identit.2BAOA_multiple_in_un_nodo)
    1.  [Costituzione della prima identità - Associazioni mantenute dal nodo](#Costituzione_della_prima_identit.2BAOA_-_Associazioni_mantenute_dal_nodo)
    1.  [Creazione di una nuova identità](#Creazione_di_una_nuova_identit.2BAOA-)
    1.  [Rimozione di un arco-identità](#Rimozione_di_un_arco-identit.2BAOA-)
  1. [Requisiti](#Requisiti)
  1. [Deliverables](#Deliverables)
  1. [Classi e interfacce](#Classi_e_interfacce)

## <a name="Ruolo_del_modulo"></a>Ruolo del modulo

Il ruolo fondamentale del modulo Neighborhood è il rilevamento dei collegamenti (detti _archi_) che si possono realizzare con altri nodi diretti vicini, la loro realizzazione e la misurazione del costo associato a tali archi.

Un arco associa una specifica interfaccia di rete del nodo corrente con una specifica interfaccia di rete di un altro nodo diretto vicino. Tecnicamente, con il termine _diretto vicino_ si intende che le due interfacce di rete suddette sono collegate ad un comune [dominio broadcast](https://en.wikipedia.org/wiki/Broadcast_domain).

Come vedremo in seguito, non sono ammessi due archi che partendo da una stessa interfaccia di rete del nodo corrente colleghino a due distinte interfacce di rete di uno stesso nodo diretto vicino. Per questo ogni arco deve identificare univocamente non soltanto la specifica interfaccia di rete di un vicino, ma anche il nodo vicino come entità nel suo insieme.

L'identificativo di un nodo vicino è chiamato NeigborhoodNodeID. Esso è un concetto interno al modulo Neighborhood. Riassumendo, ogni arco associa una interfaccia di rete del nodo corrente ad una coppia composta dal NeigborhoodNodeID del vicino e dal MAC address della sua interfaccia.

Come diretta conseguenza del ruolo di realizzazione e mantenimento degli archi, al modulo Neighborhood è demandato anche il compito di permettere agli altri moduli la comunicazione tra nodi:

*   Lato client. Il modulo fornisce metodi per produrre gli stub che gli altri moduli dell'applicazione usano per comunicare con i nodi (diretti vicini o con indirizzo IP).
*   Lato server. Il modulo viene interrogato quando si ascolta una richiesta per sapere se passarla a uno (o piu d'uno) skeleton nel nodo corrente, il quale potrà richiamare metodi anche di altri moduli.

## <a name="Operazioni_di_base"></a>Operazioni di base

Il modulo fa uso delle [tasklet](/Netsukuku/ita/docs/Librerie/TaskletSystem), un sistema di multithreading cooperativo. Attraverso di esso esegue il monitoraggio delle schede di rete lasciando libero il chiamante di svolgere altri task.

Il modulo fa uso del framework [ZCD](/Netsukuku/ita/docs/Librerie/ZCD), precisamente appoggiandosi alla libreria di livello intermedio _ntkdrpc_ prodotta con questo framework per formalizzare i metodi remoti usati nel demone _ntkd_.

Quando si inizializza, il modulo produce l'identificativo NeigborhoodNodeID del proprio nodo.

Il modulo riceve subito l'elenco delle interfacce di rete che deve gestire. Ad ognuna associa un indirizzo locale detto _indirizzo di scheda_.

Rileva i nodi vicini raggiungibili attraverso una (o più) interfacce di rete e ne reperisce l'identificativo NeigborhoodNodeID + MAC. Si veda sotto la trattazione dell'argomento degli archi multipli con un unico nodo vicino: essi sono ammessi solo se diversi MAC del vicino sono rilevati da diverse interfacce di rete del nodo corrente. Per verificare questo vincolo è necessario identificare un nodo vicino come singola entità (con il NeigborhoodNodeID) e non basarsi soltanto sui distinti MAC address.

Con ogni vicino, poi, si accorda per la creazione (o meno) di un arco. L'accordo potrebbe non essere raggiunto perché uno dei due vertici ha già un numero di archi elevato. Se l'accordo viene raggiunto entrambi i nodi vengono anche a conoscenza dell' _indirizzo di scheda_ del vicino.

Sia _k_ un arco che il modulo nel nodo corrente _a_ ha creato con un vicino _b_. La struttura dati che il modulo mantiene per l'arco _k_ contiene:

*   L'identificativo di _b_ (NeighborhoodNodeID).

*   Il MAC address dell'interfaccia di rete di _b_.

*   L' _indirizzo di scheda_ associato dal nodo _b_ a detta interfaccia.

*   L'interfaccia di rete di _a_.

*   Il costo dell'arco.

Quando il modulo crea un nuovo arco, esso imposta le rotte nelle tabelle del kernel per rendere possibile la comunicazione via TCP con il vicino attraverso gli _indirizzi di scheda_.

Nel tempo, il modulo gestisce la costituzione di nuovi archi, la rimozione di archi, i cambiamenti del costo degli archi.

## <a name="Caratteristiche_degli_archi"></a>Caratteristiche degli archi

Quando si crea un arco esso esiste per entrambi i nodi.

* * *

Tra due nodi vicini ci possono essere più collegamenti. Ad esempio i nodi A e B possono avere entrambi una interfaccia di rete wireless e una ethernet ed essere collegati sia con un cavo (direttamente o per il tramite di un [hub](https://en.wikipedia.org/wiki/Ethernet_hub)) sia con le interfacce wireless (in modalità ad-hoc o per il tramite di un access point). Oppure ancora, un nodo C con due interfacce di rete ethernet può essere collegato tramite due cavi ad un unico [switch](https://en.wikipedia.org/wiki/Network_switch) al quale è collegato anche il nodo D.

Ci chiediamo: in quali casi può essere utile che i due nodi tengano in considerazione più di un arco? Se i collegamenti sono su distinti [domini di collisione](https://en.wikipedia.org/wiki/Collision_domain), è utile considerarli in modo distinto, poiché le trasmissioni fatte su un collegamento non influenzano la capacità dell'altro collegamento. Ad esempio i nodi A e B possono sfruttare in parallelo i due collegamenti (uno via cavo e l'altro via etere). Consideriamo il caso del nodo C che ha le due interfacce ethernet C<small><sub>0</sub></small> e C<small><sub>1</sub></small> collegate tramite due cavi ad uno switch<small><sup>1</sup></small>. Supponiamo che il nodo D sia collegato allo stesso switch con un solo cavo collegato alla sua interfaccia D<small><sub>0</sub></small>. Supponiamo che sia in corso una trasmissione di dati da D<small><sub>0</sub></small> a C<small><sub>0</sub></small>. Allora questa trasmissione influenza la capacità del collegamento tra D<small><sub>0</sub></small> e C<small><sub>1</sub></small>; quindi non potremmo usare questi due collegamenti in parallelo in modo efficiente.

Supponiamo, invece, che il nodo D sia collegato allo stesso switch con due cavi collegati alle sue interfacce D<small><sub>0</sub></small> e D<small><sub>1</sub></small>. Supponiamo che sia in corso una trasmissione di dati da D<small><sub>0</sub></small> a C<small><sub>0</sub></small>. Allora questa trasmissione, per le caratteristiche di uno switch, non influenza la capacità del collegamento tra D<small><sub>1</sub></small> e C<small><sub>1</sub></small>; quindi potremmo usare questi due collegamenti in parallelo in modo efficiente.

Si consideri inoltre che uno switch, pur realizzando distinti domini di collisione, forma un unico [dominio broadcast](https://en.wikipedia.org/wiki/Broadcast_domain); questo significa che il nodo C tramite la sua interfaccia C<small><sub>0</sub></small> con un messaggio in broadcast rileva la presenza del nodo D anche attraverso la sua interfaccia D<small><sub>1</sub></small>. E la stessa cosa vale per la coppia D<small><sub>0</sub></small> e C<small><sub>1</sub></small>. Però non ha senso considerare tutti questi 4 possibili archi: lo sfruttamento ottimale si ha con due archi, ad esempio D<small><sub>0</sub></small>-C<small><sub>0</sub></small> e D<small><sub>1</sub></small>-C<small><sub>1</sub></small>, che possono essere usati per due trasmissioni in parallelo che non si disturbano a vicenda.

Per avvicinarci allo sfruttamento ottimale descritto sopra, implementiamo questa regola: il modulo consente la costituzione di un secondo arco tra i nodi A e B solo se le interfacce di rete di entrambi i nodi sono diverse da quelle su cui è realizzato il primo arco.

*   <small>Nota 1: Si consideri la differenza tra uno switch e un hub. Ovviamente un nodo non è in grado di sapere se il segmento di rete a cui è collegato tramite una sua interfaccia è supportato da uno switch o da un semplice hub. Quando un nodo gestisce più di una interfaccia di rete si ipotizza sempre che siano collegate a diversi domini di collisione o per lo meno ad uno switch. Non avrebbe senso collegare due interfacce ethernet di un singolo nodo ad un unico hub, perché in nessun caso si potrebbero sfruttare in parallelo.</small>

* * *

Il costo di un arco in una direzione (da A verso B?) può essere diverso dal costo nella direzione inversa. Cioè ogni vertice effettua una misurazione del costo dell'arco indipendente da quella fatta dall'altro vertice. Questo non è utile quando il costo rappresenta il round-trip time, ma può esserlo se rappresenta la larghezza di banda in uscita.

* * *

Quando un nodo rimuove un arco tenta di comunicarlo al vertice collegato perché faccia altrettanto.

## <a name="Identit.2BAOA_multiple_in_un_nodo"></a>Identità multiple in un nodo

Introduciamo il concetto di _identità_. In un singolo nodo possono in dati momenti sussistere diverse _identità_. La ragione di essere di queste identità sarà discussa in dettaglio nella trattazione del modulo QSPN, quando si parla di nodi virtuali.

Ogni _identità_ di un nodo ha un suo identificativo. Questo identificativo è distinto dal NeigborhoodNodeID, il quale è un concetto interno al modulo Neighborhood. L'identificativo assegnato ad una _identità_ di un nodo lo chiamiamo semplicemente NodeID.

Il NodeID assegnato a ogni _identità_ è essenzialmente un intero di 32 bit scelto a caso, assumendo che sia univoco a livello dei domini di collisione in cui il nodo partecipa con le sue interfacce di rete. Questo dettaglio implementativo non è di pertinenza del modulo Neighborhood. Il modulo sa solo che il NodeID può essere usato come identificativo univoco che si riferisce ad una precisa _identità_ all'interno di un preciso nodo.

Ogni nodo ha sempre una e una sola _identità principale_. L'identità principale del nodo non è sempre la stessa: il nodo può in un certo momento creare una nuova identità e farla diventare la sua principale. L'identità principale (i concetti espressi in questa frase verranno chiariti in seguito nel documento) è quella che gestisce le interfacce di rete _reali_ del nodo nel _network namespace default_, ognuna con il suo indirizzo di scheda.

Il modulo Neighborhood non ha conoscenza diretta di quali siano le _identità_ che vivono nel suo nodo in un dato momento.

Abbiamo visto che la presenza di identità multiple in un nodo è supportata dal framework ZCD. Con questo intendiamo evidenziare che è possibile realizzare uno stub che possa essere usato da una precisa identità del nodo _a_, indichiamola con _a<small><sub>0</sub></small>_, per chiamare un metodo remoto su una precisa identità del nodo _b_, indichiamola con _b<small><sub>0</sub></small>_.

Abbiamo detto inoltre che fra i ruoli del modulo Neighborhood c'è quello di permettere agli altri moduli dell'applicazione la comunicazione con altri nodi. Ora aggiungiamo che un particolare modulo può essere interessato a questo tipo di identificazione precisa della identità all'interno di un nodo. Un altro modulo, invece, potrebbe essere agnostico rispetto a queste identità, e voler semplicemente chiamare un metodo remoto su un particolare nodo. Chiamiamo il primo tipo un _modulo consapevole di identità_ o _modulo di identità_ o _identity-aware_. Il secondo tipo è un _modulo di nodo_ o _whole-node_. Di norma in un modulo _di identità_ c'è una classe di cui viene creata una specifica istanza per ogni _identità_ che il nodo assume.

Il modulo Neighborhood, lato client, deve saper produrre uno stub per ogni esigenza. Inoltre, lato server, deve saper individuare un elenco (con zero, uno o più elementi) di root-dispatcher a partire dal discriminatore contenuto in un messaggio ricevuto (cioè dall'oggetto CallerInfo); questi dispatcher, se il modulo da chiamare è un _modulo di identità_, devono saper indirizzare ognuno una precisa istanza del modulo da chiamare. Ricordiamo che l'oggetto CallerInfo è fornito dalla libreria di livello intermedio del framework ZCD prodotta con "rpcdesign" e che contiene queste informazioni:

*   Un ISourceID.
*   Un IUnicastID o un IBroadcastID.
*   L'indirizzo IP che ha trasmesso il pacchetto. Il modulo Neighborhood lato client farà in modo che nei messaggi trasmessi ai diretti vicini (quindi sempre per i messaggi trasmessi in UDP), questo indirizzo identifichi univocamente una interfaccia di rete del nodo che trasmette. Il nodo che riceve riconosce questo indirizzo se ha già realizzato un arco con quella interfaccia.
*   Nel caso di pacchetti TCP, l'indirizzo IP usato come destinazione. Il modulo Neighborhood lato client farà in modo che nei messaggi trasmessi ai diretti vicini, questo indirizzo identifichi univocamente una interfaccia di rete del nodo destinatario.
*   Nel caso di pacchetti UDP, l'interfaccia di rete del nodo da cui è stato ricevuto il messaggio.

Nei casi in cui il modulo che vuole comunicare è _di identità_, il NodeID che identifica una _identità_ di un nodo è una parte essenziale delle classi che si usano come ISourceID, IUnicastID e IBroadcastID nella produzione di stub per chiamare metodi remoti.

Facciamo un esempio di un modulo _di identità_ (ad esempio QSPN) in cui una precisa identità del nodo _a_, indichiamola con _a<small><sub>0</sub></small>_, vuole chiamare un metodo remoto su una precisa identità del nodo diretto vicino _b_, indichiamola con _b<small><sub>0</sub></small>_, passando attraverso l'arco _x_. Il nodo _a_ chiama un metodo di Neighborhood per produrre uno stub di tipo _identity_aware_unicast_. In questo metodo il nodo passa un INeighborhoodArc che identifica l'arco _x_ (questo è l'oggetto fornito dal modulo Neighborhood al suo esterno per rappresentare uno specifico arco formato con un diretto vicino). In questo oggetto è identificata l'interfaccia di rete di _a_ e il MAC address dell'interfaccia di rete di _b_. Inoltre in questo metodo il nodo passa il NodeID di _a<small><sub>0</sub></small>_ e questo sarà usato dal modulo Neighborhood per produrre un IdentityAwareSourceID. Infine in questo metodo il nodo passa il NodeID di _b<small><sub>0</sub></small>_ e questo sarà usato dal modulo Neighborhood per produrre un IdentityAwareUnicastID. Lo stub prodotto in questo modo trasmetterà su una sola interfaccia di rete, univocamente individuata dal INeighborhoodArc passato al metodo. Per il lato server vedremo sotto come il nodo _b_ aveva istruito il suo modulo Neighborhood perché potesse gestire questo tipo di IUnicastID.

Nelle trasmissioni _unicast_ è sempre individuato un solo arco tra _a_ e _b_. Per le trasmissioni in TCP questo è scontato, nel senso che il nodo _b_ riceve il messaggio una sola volta attraverso l'interfaccia di rete specifica di quell'arco. E le trasmissioni unicast fatte dai moduli _di identità_ sono sempre in TCP, come vedremo in seguito.

In particolare, nelle trasmissioni _identity_aware_unicast_ abbiamo aggiunto come informazioni le identità _a<small><sub>0</sub></small>_ e _b<small><sub>0</sub></small>_; grazie a queste il nodo ricevente _b_ (non il modulo Neighborhood, bensì il suo utilizzatore) è in grado di identificare la specifica istanza del _modulo di identità_ da coinvolgere e anche di sapere (grazie a delle associazioni che vedremo meglio sotto) se esiste quello specifico _arco-identità_ così individuato.

Facciamo un altro esempio di un modulo _di identità_ in cui una precisa identità del nodo _a_, indichiamola con _a<small><sub>0</sub></small>_, vuole chiamare un metodo remoto su un set di precise identità dei nodi diretti vicini, diciamo _b<small><sub>0</sub></small>_, _b<small><sub>1</sub></small>_, _c<small><sub>0</sub></small>_ e _d<small><sub>0</sub></small>_. Il nodo _a_ chiama un metodo di Neighborhood per produrre uno stub di tipo _identity_aware_broadcast_. In questo metodo il nodo passa il NodeID di _a<small><sub>0</sub></small>_ e questo sarà usato dal modulo Neighborhood per produrre un IdentityAwareSourceID. Inoltre in questo metodo il nodo passa i vari NodeID di _b<small><sub>0</sub></small>_, _b<small><sub>1</sub></small>_, _c<small><sub>0</sub></small>_ e _d<small><sub>0</sub></small>_ e questi saranno usati dal modulo Neighborhood per produrre un IdentityAwareBroadcastID. Lo stub prodotto in questo modo trasmetterà su tutte le interfacce di rete gestite dal nodo _a_. Per il lato server vedremo sotto come i nodi, ad esempio _b_, _c_, _d_ ed anche _e_, avevano istruito ognuno il suo modulo Neighborhood perché potesse gestire questo tipo di IBroadcastID.

Nelle trasmissioni _broadcast_ non sono individuati specifici archi tra _a_ e gli altri nodi. Infatti il messaggio è trasmesso su tutte le interfacce di _a_ e contiene come IBroadcastID un oggetto che non individua gli specifici MAC address dei destinatari. Guardiamo cosa succede alla ricezione da parte di uno dei nodi, diciamo _b_. Il nodo _b_ quando riceve il messaggio trasmesso dalla interfaccia _eth0(a)_ del nodo _a_ leggendolo dalla sua interfaccia _eth0(b)_, se esiste l'arco _eth0(a)-eth0(b)_, non può fare altro che esaminarlo. In particolare, nelle trasmissioni _identity_aware_broadcast_ abbiamo aggiunto come informazioni le identità _a<small><sub>0</sub></small>_ e _b<small><sub>0</sub></small>_ e _b<small><sub>1</sub></small>_. Il nodo _b_ se l'arco _eth0(a)-eth0(b)_ è associato a un _arco-identità_ _a<small><sub>0</sub></small>-b<small><sub>0</sub></small>_ deve processarlo su questo _arco-identità_. Allo stesso modo se l'arco _eth0(a)-eth0(b)_ è associato anche su un _arco-identità_ _a<small><sub>0</sub></small>-b<small><sub>1</sub></small>_ deve processarlo anche su questo _arco-identità_. Se i nodi _a_ e _b_ hanno più di un arco che li collega, questa cosa può ripetersi per diverse volte a seguito di un solo messaggio broadcast, ad esempio anche con _wlan0(a)_ e _wlan0(b)_.

Nei casi in cui il modulo che vuole comunicare è _di nodo_, il NeigborhoodNodeID costituisce la parte essenziale delle classi che si usano come ISourceID, IUnicastID e IBroadcastID nella produzione di stub per chiamare metodi remoti.

Facciamo un esempio di un modulo _di nodo_ in cui un nodo _a_ vuole chiamare un metodo remoto su un nodo diretto vicino _b_, passando attraverso l'arco _x_. Il nodo _a_ chiama un metodo di Neighborhood per produrre uno stub di tipo _whole_node_unicast_. In questo metodo il nodo passa un INeighborhoodArc che identifica l'arco _x_ in cui è identificata l'interfaccia di rete di _a_ e il MAC address dell'interfaccia di rete di _b_. Il modulo Neighborhood usa il suo NeigborhoodNodeID per produrre un WholeNodeSourceID. Inoltre dal INeighborhoodArc _x_ si può reperire il NeighborhoodNodeID di _b_; questo sarà usato dal modulo Neighborhood insieme al MAC address dell'interfaccia di rete di _b_ per produrre un WholeNodeUnicastID. Lo stub prodotto in questo modo trasmetterà su una sola interfaccia di rete, univocamente individuata dal INeighborhoodArc passato al metodo. Per il lato server vedremo sotto come il nodo _b_ aveva istruito il suo modulo Neighborhood perché potesse gestire questo tipo di IUnicastID.

Come detto prima, nelle trasmissioni _unicast_ è sempre individuato un solo arco tra _a_ e _b_. Per le trasmissioni in UDP questo non è scontato. Infatti il messaggio è trasmesso solo su una interfaccia di _a_ ma potrebbe essere rilevato da diverse interfacce di _b_. Per questo dobbiamo usare come IUnicastID un oggetto che individua uno specifico MAC address di _b_. Quindi il nodo _b_ esamina il messaggio solo quando lo legge da quella particolare interfaccia e non dalle altre. Le trasmissioni unicast fatte dai moduli _di nodo_ possono essere in TCP o in UDP, come vedremo in seguito. In UDP vengono in effetti fatte solo dallo stesso modulo Neighborhood in due situazioni: quando non ha ancora realizzato l'arco o quando lo ha appena rimosso.

In tutti i casi, quindi, il nodo _b_ esamina il messaggio solo una volta.

Facciamo un altro esempio di un modulo _di nodo_ in cui un nodo _a_ vuole chiamare un metodo remoto su un set di nodi diretti vicini, diciamo _b_, _c_ e _d_. Il nodo _a_ chiama un metodo di Neighborhood per produrre uno stub di tipo _whole_node_broadcast_. Il modulo Neighborhood usa il suo NeigborhoodNodeID per produrre un WholeNodeSourceID. Inoltre in questo metodo il nodo passa i vari INeighborhoodArc di _b_, _c_ e _d_; i relativi NeighborhoodNodeID (senza guardare i MAC address) saranno usati dal modulo Neighborhood per produrre un WholeNodeBroadcastID. Lo stub prodotto in questo modo trasmetterà su tutte le interfacce di rete gestite dal nodo _a_. Per il lato server vedremo sotto come i nodi, ad esempio _b_, _c_, _d_ ed anche _e_, avevano istruito ognuno il suo modulo Neighborhood perché potesse gestire questo tipo di IBroadcastID.

Come detto prima, nelle trasmissioni _broadcast_ non sono individuati specifici archi tra _a_ e gli altri nodi. Quindi ogni nodo che riceve il messaggio potrebbe esaminarlo diverse volte. Diciamo quindi che, soprattutto per i _moduli di nodo_, le trasmissioni broadcast verso un set di nodi avvengono sempre su tutti gli archi esistenti.

Ovviamente anche lo stesso modulo Neighborhood, il quale è di per se un modulo _di nodo_, può usare in completa autonomia le modalità sopra esposte per effettuare chiamate Unicast e Broadcast.

*   **: serve questo?** Alcuni moduli (ad esempio PeerServices) prevedono la possibilità di chiamare un metodo remoto su un nodo che non è un diretto vicino ma si può raggiungere con un TcpClient ad un certo indirizzo IP. In questi casi il destinatario del messaggio è sempre uno solo. Anche in questi casi un modulo potrebbe essere consapevole della presenza di più _identità_ in un nodo e voler individuare una particolare identità sulla quale chiamare il metodo remoto. In questi casi il nodo chiamante deve essere a conoscenza non solo dell'indirizzo IP a cui raggiungere il nodo, ma anche del NodeID della identità su cui operare.

Esaminiamo cosa avviene lato server. Una descrizione passo passo è presente in questo [documento](/Netsukuku/ita/docs/ModuloNeighborhood/ChiamateLatoServer).

Abbiamo anticipato che, per gestire le comunicazioni lato server, all'inizio della sua attività il modulo Neighborhood deve essere istruito su come gestire le chiamate che riceve. L'utilizzatore del modulo dovrà dire al Neighborhood:

*   se ricevi un IUnicastID di tipo IdentityAwareUnicastID:
    *   usa questa callback
        *   IAddressManagerSkeleton? _get_identity_skeleton(NodeID source_id, NodeID unicast_id, string peer_address)_

    *   la quale restituirà <null> oppure un root-dispatcher che potrà accedere solo i moduli _di identità_, e in particolare la istanza indicata nell'IdentityAwareUnicastID. Si noti che in questo caso non abbiamo previsto il parametro _dev_; infatti una chiamata unicast ad un modulo _di identità_ è sempre fatta in protocollo TCP; solo il modulo Neighborhood fa in alcuni casi chiamate unicast in UDP al suo omologo, ma il modulo Neighborhood è un modulo _di nodo_.

*   se ricevi un IBroadcastID di tipo IdentityAwareBroadcastID:
    *   usa questa callback
        *   Gee.List<IAddressManagerSkeleton> _get_identity_skeleton_set(NodeID source_id, Gee.List<NodeID> broadcast_set, string peer_address, string dev)_

    *   la quale restituirà una lista (che può essere vuota) di root-dispatcher ognuno dei quali potrà accedere solo i moduli _di identità_, e in particolare una precisa istanza. Nell'insieme questi dispatcher copriranno tutte le _identità_ che sono presenti nel IdentityAwareBroadcastID e vivono in questo nodo.

*   se ricevi un IUnicastID di tipo WholeNodeUnicastID e ti riconosci come destinatario:
    *   usa questa istanza
        *   IAddressManagerSkeleton _node_skeleton_

    *   la quale è un root-dispatcher che potrà accedere solo i moduli _di nodo_.

*   se ricevi un IBroadcastID di tipo WholeNodeBroadcastID e ti riconosci fra i destinatari:
    *   usa ancora l'istanza _node_skeleton_.

Il modulo viene subito inizializzato con le callback da chiamare per gestire le chiamate _IdentityAware_ e lo skeleton da usare per le chiamate _WholeNode_. Di modo che è pronto a gestire le chiamate che il nodo potrà ricevere.

Grazie al framework ZCD, quando un metodo remoto viene invocato, l'implementazione del metodo riceve un oggetto chiamato _CallerInfo_. Con tale oggetto esso può identificare attraverso quale _arco-nodo_ o _arco-identità_ tale messaggio è pervenuto. Per realizzare questa associazione il modulo Neighborhood deve fornire essenzialmente due metodi:

*   _NodeID get_identity(ISourceID source_id)_ - Solo per i messaggi destinati a moduli _di identità_, dato l'identificativo del mittente di un messaggio ricevuto restituisce il NodeID dell' _identità_ del mittente. Tale dato è contenuto nella classe IdentityAwareSourceID, che è interna al modulo Neighborhood.

*   _INeighborhoodArc get_node_arc(ISourceID source_id, string dev)_ - Solo per i messaggi destinati a moduli _di nodo_, dato l'identificativo del mittente di un messaggio ricevuto e il nome dell'interfaccia di rete su cui il messaggio è stato ricevuto, restituisce l'istanza di arco (INeighborhoodArc). Nella classe WholeNodeSourceID, che è interna al modulo Neighborhood, è contenuto il NeighborhoodNodeID.

*   Se non è possibile associare questi dati ad un arco, il modulo Neighborhood restituisce null. In teoria questo caso si può verificare solo se un _arco-nodo_ prima valido (altrimenti il metodo remoto non doveva essere affatto invocato) è stato rimosso pochi istanti prima. In questo caso l'esecuzione del metodo andrebbe "probabilmente" interrotta, ma questo è di pertinenza del codice che implementa il metodo remoto.

### <a name="Costituzione_della_prima_identit.2BAOA_-_Associazioni_mantenute_dal_nodo"></a>Costituzione della prima identità - Associazioni mantenute dal nodo

Con il termine nodo indichiamo l'utilizzatore del modulo Neighborhood.

Quando il nodo _a_ inizia l'attività, assume una _identità_ che è la sua _identità principale_. Chiamiamola _a<small><sub>0</sub></small>_. Di fatto questo significa che crea un NodeID e crea una prima istanza di ogni modulo _di identità_.

Il nodo mantiene una associazione _ns_ tra questa identità e il network namespace default. Lo indichiamo dicendo _ns(a<small><sub>0</sub></small>) = ""_. La stringa vuota rappresenta il network namespace default, altrimenti avremmo il nome del network namespace.

Il nodo mantiene una associazione _in_ tra questa identità e un'altra associazione. Questa associazione interna _in(a<small><sub>0</sub></small>)_ (interfacce gestite da _a<small><sub>0</sub></small>_) è tra ogni interfaccia di rete reale gestita dal nodo e una struttura dati che rappresenta l'interfaccia gestita dall'identità.

Ad esempio: costruiamo la struttura dati _n_ che identifica l'interfaccia "eth0". Abbiamo questi membri:

*   _n.dev = "eth0"_.

*   _n.mac = "02:AF:78:2E:C8:B6"_.

*   _n.linklocal = "169.254.201.13"_.

e poi diciamo che questa struttura è associata all'interfaccia reale "eth0" come viene gestita da _a<small><sub>0</sub></small>_:

*   _in(a<small><sub>0</sub></small>)("eth0") = n_.

Per la _identità principale a<small><sub>p</sub></small>_ abbiamo sempre che _ns(a<small><sub>p</sub></small>) = ""_ e _in(a<small><sub>p</sub></small>)("xyz").dev = "xyz"_. Cioè la _identità principale_ gestisce le interfacce reali che sono nel network namespace default.

Quando il modulo Neighborhood forma un arco _i_, questo rappresenta un collegamento tra una interfaccia di rete reale di _a_ e una interfaccia di rete reale del nodo collegato, chiamiamolo _b_. Da questo momento il nodo mantiene una associazione _f_ tra la coppia _a<small><sub>0</sub></small>-i_ e un set di identità nel nodo _b_.

Dopo aver formato l'arco _i_ il nodo viene a conoscenza (come lo fa non è di pertinenza del modulo Neighborhood) che sopra questo arco devono appoggiarsi _n_ _archi-identità_ tra _a<small><sub>0</sub></small>_ e le identità _b<small><sub>0</sub></small>_ ... _b<small><sub>n-1</sub></small>_. Viene a conoscere inoltre per ognuna di queste identità di _b_, sempre relativamente all'arco _i_, un MAC-address e un indirizzo di scheda. Memorizza tutti questi dati nell'associazione _f_.

Riassumendo, _f(a<small><sub>0</sub></small>-i)_ è un set di oggetti che chiamiamo _arco-identità_. Un suo elemento, diciamo _w_, rappresenta l'arco-identità _a<small><sub>0</sub></small>-b<small><sub>j</sub></small>_ che si appoggia sull'arco _i_. L'elemento _w_ contiene:

*   _w.peer_nodeid_ - Il NodeID di _b<small><sub>j</sub></small>_.

*   _w.peer_mac_ - Il MAC address dell'interfaccia gestita da _b<small><sub>j</sub></small>_. Se _b<small><sub>j</sub></small>_ è la _identità principale_ del nodo _b_ allora questo MAC address risulta essere lo stesso che si può reperire dall'oggetto arco _i_.

*   _w.peer_linklocal_ - L' _indirizzo di scheda_ dell'interfaccia gestita da _b<small><sub>j</sub></small>_. Se _b<small><sub>j</sub></small>_ è la _identità principale_ del nodo _b_ allora questo _indirizzo di scheda_ risulta essere lo stesso che si può reperire dall'oggetto arco _i_.

### <a name="Creazione_di_una_nuova_identit.2BAOA-"></a>Creazione di una nuova identità

Abbiamo detto che la creazione di una nuova _identità_ di un nodo non è una scelta del modulo, ma del suo utilizzatore. Vediamo come questo avviene.

*   Per una comprensione delle motivazioni di queste _identità_ e del loro rapporto con gli _indirizzi di scheda_ si veda il documento ["Modulo QSPN - Esempio di uso degli indirizzi virtuali"](/Netsukuku/ita/docs/ModuloQSPN/Esempio1/Step1), in particolare la premessa.

Esaminiamo il caso in cui, a fronte di una migrazione, il nodo corrente _a_ crea una nuova identità _a<small><sub>1</sub></small>_, cioè un nuovo NodeID, basata su una sua precedente identità _a<small><sub>0</sub></small>_.

*   All'inizio della procedura di migrazione, il nodo prepara alcuni dati. Questi dati vanno individuati o scelti subito, soprattutto se si tratta della migrazione di un intero cluster che ha altri membri oltre all'identità _a<small><sub>0</sub></small>_, perché durante la procedura potranno essere oggetto di comunicazioni con i diretti vicini che così verificheranno se appartengono al cluster. Appena il nodo decide che una sua identità migra, subito prepara questo set di dati che chiamiamo _MigrationData migration_data_:

    *   _migration_id_ - Identificativo numerico univoco per la migrazione. Questo è stato in precedenza condiviso dai nodi membri del cluster che migra.

    *   _old_id_ - L'identità che migra, in questo esempio _a<small><sub>0</sub></small>_.

    *   _new_id_ - L'identità nuova, in questo esempio _a<small><sub>1</sub></small>_. Questo identificativo viene immediatamente scelto.

    *   _devices_ - Il nodo prepara una mappa vuota di oggetti _MigrationDeviceData_ associati ad una interfaccia di rete reale.

    *   Cioè: <tt>HashMap<string,MigrationDeviceData> devices</tt>.

    *   Per ogni interfaccia di rete reale _r_:

        *   Il nodo crea subito una nuova pseudo-interfaccia _p(r)_ che usa fisicamente _r_.

        *   Crea una istanza di _MigrationDeviceData_ che contiene:

            *   _real_mac_ - L'indirizzo MAC di _r_.

            *   _old_id_new_dev_ - Il nome di _p(r)_.

            *   _old_id_new_mac_ - L'indirizzo MAC di _p(r)_.

            *   _old_id_new_linklocal_ - Un nuovo indirizzo link-local scelto ora che verrà in seguito assegnato a _p(r)_.

        *   Mette tale oggetto in _devices[r]_.

*   Di fatto, la creazione di una nuova identità consiste nell'istanziare un nuovo QspnManager. Cioè: _a<small><sub>1</sub></small>_ è un nuovo NodeID associato ad una nuova istanza di ogni modulo _di identità_, in particolare il modulo QSPN.

*   Se _a<small><sub>0</sub></small>_ era la _identità principale_, allora _a<small><sub>1</sub></small>_ diventa la _identità principale_.

*   L'utilizzatore del modulo manteneva l'associazione _ns_ tra l'identità _a<small><sub>0</sub></small>_ e un network namespace _n<small><sub>old</sub></small>_. Se _a<small><sub>0</sub></small>_ era la _identità principale_, allora _n<small><sub>old</sub></small>_ era il network namespace default.

*   L'utilizzatore del modulo, in autonomia, crea un network namespace temporaneo _n<small><sub>temp</sub></small>_. Poi aggiorna le sue associazioni: alla vecchia identità _a<small><sub>0</sub></small>_ associa _n<small><sub>temp</sub></small>_. Alla nuova identità _a<small><sub>1</sub></small>_ associa _n<small><sub>old</sub></small>_. D'ora in poi _a<small><sub>1</sub></small>_ gestirà le interfacce di rete (reali o pseudo) che sono in _n<small><sub>old</sub></small>_.

*   In pseudo codice:
    *   _n<small><sub>temp</sub></small>_ = new network_namespace().

    *   _n<small><sub>old</sub></small>_ = _ns(a<small><sub>0</sub></small>)_.

    *   _ns(a<small><sub>0</sub></small>)_ = _n<small><sub>temp</sub></small>_.

    *   _ns(a<small><sub>1</sub></small>)_ = _n<small><sub>old</sub></small>_.

*   L'utilizzatore del modulo manteneva anche l'associazione _in(a<small><sub>0</sub></small>)_ (interfacce gestite da _a<small><sub>0</sub></small>_) tra ogni interfaccia di rete reale gestita dal nodo e l'interfaccia (reale o pseudo) gestita dall'identità.

*   Per ogni interfaccia di rete reale _r_:

    *   Avendo creato la pseudo-interfaccia _p(r) = migration_data.devices[r].old_id_new_dev_, sposta _p(r)_ sul namespace _n<small><sub>temp</sub></small>_: sarà infatti gestita da _a<small><sub>0</sub></small>_, mentre quella che prima gestiva _a<small><sub>0</sub></small>_ sarà gestita da _a<small><sub>1</sub></small>_.

    *   Associa il nuovo indirizzo link-local _addr(p(r)) = migration_data.devices[r].old_id_new_linklocal_ a _p(r)_ in _ns(a<small><sub>0</sub></small>)_, cioè _n<small><sub>temp</sub></small>_.

    *   Memorizza le nuove associazioni descritte sopra con questo pseudo-codice:
        *   _in(a<small><sub>1</sub></small>)(r)_ = _in(a<small><sub>0</sub></small>)(r)_.

        *   _in(a<small><sub>0</sub></small>)(r)_ = new _struttura_dati()_.

        *   _in(a<small><sub>0</sub></small>)(r).dev_ = _p(r)_.

        *   _in(a<small><sub>0</sub></small>)(r).mac_ = _mac(p(r)) = migration_data.devices[r].old_id_new_linklocal_.

        *   _in(a<small><sub>0</sub></small>)(r).linklocal_ = _addr(p(r))_.

*   L'utilizzatore del modulo manteneva anche una associazione _f_ tra la coppia _a<small><sub>0</sub></small>-i_ (formata dall'identità _a<small><sub>0</sub></small>_ e un arco _i_ che il modulo Neighborhood aveva realizzato tra il nodo _a_ e un altro nodo) e un set di identità nel nodo collegato all'arco _i_.

*   Entriamo nel dettaglio dell'associazione _f_. Per ogni arco _i_:

    *   L'arco _i_ collega una interfaccia di rete reale di _a_ con una interfaccia di rete reale del nodo collegato. Sia _b_ questo nodo. Chiamiamo _ir(i)_ l'interfaccia reale che in _a_ è l'end-point dell'arco _i_.

    *   L'identità _a<small><sub>0</sub></small>_ poteva essere la _principale_ oppure no. Se non lo era, allora non gestiva l'interfaccia reale _ir(i)_ bensì una pseudo-interfaccia. Questa usa fisicamente _ir(i)_ ma ha un diverso MAC address e un diverso _indirizzo di scheda_. In generale abbiamo detto che indichiamo con _in(a<small><sub>0</sub></small>)(ir(i))_ l'interfaccia (reale o pseudo) gestita da _a<small><sub>0</sub></small>_ che usa fisicamente l'interfaccia di rete reale _ir(i)_.

    *   Nel nodo _b_, analogamente, possono esistere più identità. Una di esse, la _principale_, gestisce l'interfaccia di rete reale. Le altre gestiscono ognuna una pseudo-interfaccia che è stata creata sulla reale ma ha un diverso MAC address e un diverso _indirizzo di scheda_ rispetto ai dati riportati dall'arco _i_.

    *   L'associazione _f_ nel nodo _a_, collega la coppia _a<small><sub>0</sub></small>-i_ a un set contenente zero o una o più di queste identità di _b_. Supponiamo che siano _n_. Scriviamo _f(a<small><sub>0</sub></small>-i).size = n_.

    *   Per ogni elemento _w_ di questo set _f(a<small><sub>0</sub></small>-i)_:

        *   Sia _b<small><sub>j</sub></small>_ l'identità di _b_ a cui _w_ si riferisce.

        *   Questa struttura dati _w_ la chiamiamo per brevità _arco-identità_ _a<small><sub>0</sub></small>_-_b<small><sub>j</sub></small>_.

        *   La struttura dati _w_ contiene:

            *   _w.peer_nodeid_ - Il NodeID di _b<small><sub>j</sub></small>_.

            *   _w.peer_mac_ - Il MAC address dell'interfaccia di rete (reale o pseudo) gestita da _b<small><sub>j</sub></small>_ che usa fisicamente l'interfaccia reale di _b_ che è l'end-point dell'arco _i_.

            *   _w.peer_linklocal_ - L' _indirizzo di scheda_ dell'interfaccia (reale o pseudo) gestita da _b<small><sub>j</sub></small>_ che usa fisicamente l'interfaccia reale di _b_ che è l'end-point dell'arco _i_.

        *   Altre informazioni su questo _arco-identità_, che sono in realtà valide per tutti gli elementi del set _f(a<small><sub>0</sub></small>-i)_, sono:

            *   _ns = ns(a<small><sub>0</sub></small>)_ - Il nome del network namespace gestito da _a<small><sub>0</sub></small>_.

            *   _dev = in(a<small><sub>0</sub></small>)(ir(i)).dev_ - Il nome dell'interfaccia (reale o pseudo) gestita da _a<small><sub>0</sub></small>_ che usa fisicamente l'interfaccia reale di _a_ che è l'end-point dell'arco _i_.

            *   _mac = in(a<small><sub>0</sub></small>)(ir(i)).mac_ - Il MAC dell'interfaccia (reale o pseudo) gestita da _a<small><sub>0</sub></small>_ che usa fisicamente l'interfaccia reale di _a_ che è l'end-point dell'arco _i_.

            *   _linklocal = in(a<small><sub>0</sub></small>)(ir(i)).linklocal_ - L' _indirizzo di scheda_ dell'interfaccia (reale o pseudo) gestita da _a<small><sub>0</sub></small>_ che usa fisicamente l'interfaccia reale di _a_ che è l'end-point dell'arco _i_.

*   Ci sono da fare delle operazioni per ogni _arco-identità_ che parte da _a<small><sub>0</sub></small>_ ora che la nuova identità _a<small><sub>1</sub></small>_ è stata creata basandosi sulla precedente identità _a<small><sub>0</sub></small>_.

*   Per l'esattezza, quali operazioni vanno fatte dipende anche dal fatto che l'identità nel nodo collegato abbia o meno partecipato anch'essa alla migrazione.
*   Per ogni _arco-identità_ _w<small><sub>0</sub></small>_ che parte da _a<small><sub>0</sub></small>_:

    *   Sia _i_ l'arco su cui si appoggia _w<small><sub>0</sub></small>_. Sia _b_ il nodo collegato all'arco _i_.

    *   Sia _b<small><sub>j</sub></small>_ l'identità collegata a _w<small><sub>0</sub></small>_.

    *   Il nodo _a_ crea un duplicato _w<small><sub>1</sub></small>_ dell'arco per assegnarlo ad _a<small><sub>1</sub></small>_. _w<small><sub>1</sub></small> = w<small><sub>0</sub></small>.copy(); f(a<small><sub>1</sub></small>-i).add(w<small><sub>1</sub></small>)_.

    *   Oltre a assegnare il nuovo _arco-identità_ alla nuova identità nell'associazione _f_, il nodo passa un IQspnArc alla nuova istanza di QspnManager. Quindi abbiamo una stretta relazione tra questa struttura dati _w<small><sub>1</sub></small>_ e l'oggetto IQspnArc. Si potrebbe ipotizzare che è questa struttura a implementare l'interfaccia IQspnArc e ad essere passata al QspnManager.

    *   Cambia i dati dell'arco assegnato ad _a<small><sub>0</sub></small>_ relativamente all'interfaccia locale:

        *   _w<small><sub>0</sub></small>.ns = ns(a<small><sub>0</sub></small>)_.

        *   _w<small><sub>0</sub></small>.dev = in(a<small><sub>0</sub></small>)(ir(i)).dev_.

        *   _w<small><sub>0</sub></small>.mac = in(a<small><sub>0</sub></small>)(ir(i)).mac_.

        *   _w<small><sub>0</sub></small>.linklocal = in(a<small><sub>0</sub></small>)(ir(i)).linklocal_.

    *   In realtà questi dati sono stati cambiati automaticamente nel momento in cui sono stati cambiati i valori nelle associazioni _ns(a<small><sub>0</sub></small>)_ e _in(a<small><sub>0</sub></small>)_.

    *   Il nodo _a_ deve comunicare al nodo _b_ il _migration_id_ visto prima e le informazioni che sono relative al _device_ su cui è realizzato l'arco _i_. In questa stessa comunicazione il nodo _b_, se la sua identità interessata _b<small><sub>j</sub></small>_ ha partecipato alla stessa migrazione, risponde con le informazioni che sono relative al _device_. Nel dettaglio:

        *   Il nodo _a_ comunica:

            *   _migration_id_ - L'identificativo della migrazione.

            *   _peer_id_ - L'identificativo della identità _b<small><sub>j</sub></small>_ in _b_.

            *   _old_id_ - L'identificativo della vecchia identità _a<small><sub>0</sub></small>_ in _a_.

            *   _new_id_ - L'identificativo della nuova identità _a<small><sub>1</sub></small>_ in _a_.

            *   _old_id_new_mac_ - Il MAC della nuova pseudo-interfaccia gestita da _a<small><sub>0</sub></small>_ per questo arco. Cioè _in(a<small><sub>0</sub></small>)(ir(i)).mac_ ossia l'equivalente della scrittura _w<small><sub>0</sub></small>.mac_.

            *   _old_id_new_linklocal_ - L'indirizzo link-local della nuova pseudo-interfaccia gestita da _a<small><sub>0</sub></small>_ per questo arco. Cioè _in(a<small><sub>0</sub></small>)(ir(i)).linklocal_ ossia l'equivalente della scrittura _w<small><sub>0</sub></small>.linklocal_.

        *   Il nodo _b_ risponde:

            *   Se _b<small><sub>j</sub></small>_ ha partecipato alla stessa migrazione:

                *   _peer_new_id_ - L'identificativo della nuova identità frutto della migrazione di _b<small><sub>j</sub></small>_, chiamiamola _b<small><sub>k</sub></small>_.

                *   _peer_old_id_new_mac_ - Il MAC della nuova pseudo-interfaccia gestita da _b<small><sub>j</sub></small>_ per questo arco.

                *   _peer_old_id_new_linklocal_ - L'indirizzo link-local della nuova pseudo-interfaccia gestita da _b<small><sub>j</sub></small>_ per questo arco.

            *   Altrimenti:
                *   "OK".
    *   Il nodo _a_ ora sa se l'identità _b<small><sub>j</sub></small>_ ha partecipato anch'essa alla migrazione. Se sì, il nodo _a_ conosce i dati _peer_old_id_new_mac_ e _peer_old_id_new_linklocal_ che sono riferiti a _b<small><sub>k</sub></small>_, la quale ora gestisce la vecchia interfaccia del nodo _b_ che prima era gestita da _b<small><sub>j</sub></small>_.

    *   Se _b<small><sub>j</sub></small>_ ha partecipato alla migrazione:

        *   Il nodo _a_ cambia i dati dell'arco assegnato ad _a<small><sub>0</sub></small>_ relativamente all'interfaccia remota:

            *   _w<small><sub>0</sub></small>.peer_mac = peer_old_id_new_mac_.

            *   _w<small><sub>0</sub></small>.peer_linklocal = peer_old_id_new_linklocal_.

        *   Il nodo _a_ cambia i dati dell'arco assegnato ad _a<small><sub>1</sub></small>_ relativamente alla _identità_ remota:

            *   _w<small><sub>1</sub></small>.peer_nodeid_ = Il NodeID di _b<small><sub>k</sub></small>_.

    *   Il nodo _a_ aggiunge alle tabelle nel network namespace _ns(a<small><sub>0</sub></small>)_ la rotta verso _w<small><sub>0</sub></small>.peer_linklocal_ partendo da _old_id_new_linklocal_ su _in(a<small><sub>0</sub></small>)(ir(i)).dev_.

    *   Il nodo _b_ a sua volta, ora sa che l'identità _a<small><sub>0</sub></small>_ in _a_ ha migrato e ha dato luogo a _a<small><sub>1</sub></small>_; sa anche che _a<small><sub>0</sub></small>_ aveva un _arco-identità_ con _b<small><sub>j</sub></small>_ appoggiato sul suo arco _i_; ovviamente sa anche se l'identità _b<small><sub>j</sub></small>_ ha partecipato anch'essa alla migrazione formando _b<small><sub>k</sub></small>_.

    *   Se _b<small><sub>j</sub></small>_ ha partecipato alla migrazione:

        *   Il nodo _b_ non ha bisogno di fare nulla in questo momento. Le sue variazioni le apporterà di sua iniziativa poiché anche in esso è avvenuta la migrazione di _b<small><sub>j</sub></small>_ in _b<small><sub>k</sub></small>_.

    *   Altrimenti:
        *   Il nodo _b_, come vedremo in dettaglio poco più sotto, forma un nuovo _arco-identità_ _b<small><sub>j</sub></small>_-_a<small><sub>1</sub></small>_; cambia i dati dell' _arco-identità_ _b<small><sub>j</sub></small>_-_a<small><sub>0</sub></small>_, cioè MAC e linklocal; aggiunge una rotta nelle tabelle di un suo namespace (quello gestito da _b<small><sub>j</sub></small>_) per l'arco _b<small><sub>j</sub></small>_-_a<small><sub>0</sub></small>_.

Tutte queste operazioni non coinvolgono direttamente il modulo Neighborhood. Esso resta comunque in grado, ricevendo dall'utilizzatore i NodeID aggiornati, di produrre uno stub per moduli _di identità_ per comunicare dalla sua nuova identità ad uno o più diretti vicini. Resta anche in grado, dato un messaggio ricevuto che è per moduli _di identità_, di identificare, per mezzo delle callback ricevute all'inizio, se è per la sua nuova identità e da parte di chi.

Esaminiamo il caso in cui un nodo vicino _b_ crea una nuova identità _b<small><sub>1</sub></small>_ basata su una sua precedente identità _b<small><sub>0</sub></small>_. La precedente identità _b<small><sub>0</sub></small>_ era collegata attraverso un arco _i_ (o più di uno) alla identità del nodo corrente _a<small><sub>k</sub></small>_, la quale non è cambiata. Sia _w_ l' _arco-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>0</sub></small>_ che si appoggia su _i_.

*   Il nodo _a_ riceve sull'arco _i_ da parte del nodo _b_ la comunicazione di cui sopra (_migration_id_, _peer_id_, _old_id_, _new_id_, _old_id_new_mac_, _old_id_new_linklocal_) dalla quale deduce che sono cambiati gli estremi dell' _arco-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>0</sub></small>_.

*   Il nodo _a_ riconosce _a<small><sub>k</sub></small>_ in _peer_id_. Inoltre riconosce _b<small><sub>0</sub></small>_ in _old_id_ e ritrova nelle sue associazioni l' _arco-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>0</sub></small>_ che si appoggia sull'arco _i_.

*   Il nodo _a_ inoltre viene a conoscenza del NodeID di _b<small><sub>1</sub></small>_ (_new_id_) con il quale dovrà formare un nuovo _arco-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>1</sub></small>_. Questo _arco-identità_ avrà per MAC e linklocal i valori che aveva l' _arco-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>0</sub></small>_.

*   Il nodo _a_ inoltre viene a conoscenza dei nuovi valori MAC e linklocal che ora andranno cambiati nell' _arco-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>0</sub></small>_.

*   Il nodo _a_, poiché l'identità _a<small><sub>k</sub></small>_ non ha partecipato alla migrazione _migration_id_, risponde subito semplicemente "OK".

*   Cerca nell'elenco che ha nell'associazione _f(a<small><sub>k</sub></small>-i)_ l' _arco-identità_ _w_ che lo collega a _b<small><sub>0</sub></small>_.

*   Memorizza _old_peer_linklocal = w.peer_linklocal_.

*   Memorizza _old_peer_mac = w.peer_mac_.

*   Aggiunge sulle tabelle di routing di _ns(a<small><sub>k</sub></small>)_ la rotta che collega _in(a<small><sub>k</sub></small>)(ir(i)).linklocal_ a _old_id_new_linklocal_.

*   Aggiorna tutte le rotte sulle tabelle di routing di _ns(a<small><sub>k</sub></small>)_ che usano _w_ come gateway. Ora dovranno avere _old_id_new_linklocal_.

*   Mantiene nelle tabelle di routing di _ns(a<small><sub>k</sub></small>)_ la rotta che collega _in(a<small><sub>k</sub></small>)(ir(i)).linklocal_ a _old_peer_linklocal_. Questa ora servirà il nuovo _arco-identità_ di cui sotto.

*   Aggiorna i dati:
    *   _w.peer_mac = old_id_new_mac_.

    *   _w.peer_linklocal = old_id_new_linklocal_.

*   Il nodo _a_ crea un nuovo _arco-identità_ sull'arco _i_ da _a<small><sub>k</sub></small>_ a _b<small><sub>1</sub></small>_ che avrà come valori linklocal e MAC _old_peer_linklocal_ e _old_peer_mac_. Lo aggiunge all'elenco che ha nell'associazione _f(a<small><sub>k</sub></small>-i)_.

Tutte queste operazioni non coinvolgono direttamente il modulo Neighborhood. Esso resta comunque in grado, ricevendo dall'utilizzatore i NodeID aggiornati, di produrre uno stub per moduli _di identità_ per comunicare da una sua identità alla nuova identità del vicino _b_. Resta anche in grado, dato un messaggio ricevuto che è per moduli _di identità_, di identificare, per mezzo delle callback ricevute all'inizio, se è per una sua identità da parte della nuova identità del vicino _b_.

### <a name="Rimozione_di_un_arco-identit.2BAOA-"></a>Rimozione di un arco-identità

In un certo momento, l'utilizzatore del modulo decide che una certa _identità_ del nodo corrente _a<small><sub>k</sub></small>_ non deve avere più archi verso una certa _identità_ di un suo vicino _b<small><sub>j</sub></small>_; quindi per ogni arco che il modulo Neighborhood aveva creato tra _a_ e _b_, l'utilizzatore del modulo fa alcune operazioni per rimuovere gli _archi-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>j</sub></small>_.

In precedenza l'utilizzatore del modulo si era dovuto occupare di rimuovere (o cambiare) tutte le rotte che usavano quell'arco come gateway.

*   Per ogni arco _i_:

    *   Il nodo _a_ comunica sull'arco _i_ al nodo _b_ che sta rimuovendo il suo _arco-identità_ _a<small><sub>k</sub></small>_-_b<small><sub>j</sub></small>_ sull'arco _i_ affinché anche il nodo _b_ apporti le modifiche alle sue associazioni.

    *   Cerca nell'elenco che ha nell'associazione _f(a<small><sub>k</sub></small>-i)_ l' _arco-identità_ _w_ che lo collega a _b<small><sub>j</sub></small>_.

    *   Elimina dalle tabelle di routing di _ns(a<small><sub>k</sub></small>)_ la rotta che collegava _in(a<small><sub>k</sub></small>)(ir(i)).linklocal_ a _w.peer_linklocal_.

    *   Elimina _w_ dall'elenco _f(a<small><sub>k</sub></small>-i)_.

Tutte queste operazioni non coinvolgono direttamente il modulo Neighborhood.

## <a name="Requisiti"></a>Requisiti

*   Implementazione del sistema di tasklet.
*   Delegati per la gestione delle chiamate ricevute:
    *   _get_identity_skeleton_ - Una callback per gestire gli IdentityAwareUnicastID.

    *   _get_identity_skeleton_set_ - Una callback per gestire gli IdentityAwareBroadcastID.

    *   _node_skeleton_ - Uno skeleton del root-dispatcher per gestire gli WholeNodeUnicastID e gli WholeNodeBroadcastID.

*   La (o le) interfaccia di rete da monitorare.
*   Durante le operazioni del modulo è possibile aggiungere o rimuovere una interfaccia di rete da monitorare.
*   Numero massimo di archi da realizzare.
*   Factory per creare uno "stub" per invocare metodi remoti nei nodi vicini.
*   Manager di indirizzi e rotte.

## <a name="Deliverables"></a>Deliverables

*   Emette un segnale per:
    *   Avvenuta assegnazione dell' _indirizzo di scheda_ ad una interfaccia di rete gestita.

    *   Costituzione di un arco. Significa anche avvenuto inserimento della rotta nelle tabelle.
    *   Rimozione di un arco. Significa anche avvenuta rimozione della rotta nelle tabelle.
    *   Variazione del costo di un arco.
    *   Avvenuta rimozione dell' _indirizzo di scheda_ ad una interfaccia di rete che non si gestisce più.

*   Fornisce metodi per:
    *   _current_arcs_ - Ottenere l'elenco degli archi ora presenti.

    *   _get_dispatcher_ - Dati alcuni parametri relativi ad un messaggio in unicast ricevuto (IUnicastID, ISourceID, peer_address, dev), eventualmente servendosi dei delegati passati per associare i NodeID ad uno skeleton, dopo aver verificato di processare il messaggio solo una volta (in caso di protocollo UDP in presenza di molteplici interfacce di rete nel nodo corrente collegate su un solo broadcast domain), restituisce una istanza di skeleton del root-dispatcher se il messaggio è da processare, oppure null.

    *   _get_dispatcher_set_ - Dati alcuni parametri relativi ad un messaggio in broadcast ricevuto (IBroadcastID, ISourceID, peer_address, dev), eventualmente servendosi dei delegati passati per associare i NodeID ad uno skeleton, restituisce una lista (che può essere vuota) di istanze di skeleton del root-dispatcher: il messaggio è da processare su ognuna di queste istanze.

    *   _get_identity_ - Solo per i messaggi destinati a moduli _di identità_, dato l'identificativo del mittente di un messaggio ricevuto, cioè una istanza di ISourceID, ottenere il NodeID dell' _identità_ del mittente. Se non è possibile ottenerlo, restituisce null.

    *   _get_node_arc_ - Solo per i messaggi destinati a moduli _di nodo_, dato l'identificativo del mittente di un messaggio ricevuto, cioè una istanza di ISourceID, e il nome dell'interfaccia di rete su cui il messaggio è stato ricevuto, ottenere l'istanza di arco (INeighborhoodArc). Se non è possibile ottenerlo, restituisce null.

    *   _get_stub_identity_aware_unicast_ - Dato un arco che collega questo nodo, chiamiamolo _a_, ad un altro nodo vicino, chiamiamolo _b_, dato l'identificativo di una _identità_ che risiede in _a_, chiamiamola _a<small><sub>k</sub></small>_, dato l'identificativo di una _identità_ che risiede in _b_, chiamiamola _b<small><sub>j</sub></small>_, ottenere un oggetto stub utilizzabile per chiamare un metodo remoto su un modulo _di identità_ da _a<small><sub>k</sub></small>_ a _b<small><sub>j</sub></small>_. Questo stub dialoga con il nodo remoto con protocollo reliable.

    *   _get_stub_whole_node_unicast_ - Dato un arco che collega questo nodo, chiamiamolo _a_, ad un altro nodo vicino, chiamiamolo _b_, ottenere un oggetto stub utilizzabile per chiamare un metodo remoto su un modulo _di nodo_ da _a_ a _b_. Questo stub dialoga con il nodo remoto con protocollo reliable.

    *   _get_stub_identity_aware_broadcast_ - Dato l'identificativo di una _identità_ che risiede in _a_, chiamiamola _a<small><sub>k</sub></small>_, dato un set di identificativi di _identità_ che risiedono in alcuni nodi vicini, ottenere un oggetto stub utilizzabile per inviare un messaggio in broadcast destinato a un modulo _di identità_ di queste _identità_.

    *   Il modulo produrrà uno stub che si occuperà di inviare il messaggio in broadcast su tutte le interfacce di rete gestite.
    *   Quando si invia un messaggio tramite questo oggetto l'invio del messaggio è asincrono: procederà in una nuova tasklet, mentre il metodo non fornirà alcuna risposta al chiamante. E' possibile fornire un oggetto in cui un determinato metodo (callback) verrà richiamato dopo un certo tempo se per qualcuno degli archi noti al modulo non si avrà ricevuto un messaggio di ACK dal vicino collegato. Questo controllo viene fatto sugli archi che sono esistenti al momento dell'invio **e** sono ancora presenti alla scadenza del timeout. Il metodo callback viene chiamato una volta per ogni arco che fallisce e avrà quell'arco come argomento, così che il chiamante possa prendere un provvedimento, ad esempio riprovando con diverse chiamate unicast reliable. Si noti che in questo caso ad un arco passato alla callback possono corrispondere diversi _archi-identità_.

    *   _get_stub_whole_node_broadcast_ - Dato un set di archi che collegano ad alcuni nodi vicini, ottenere un oggetto stub utilizzabile per inviare un messaggio in broadcast destinato a un modulo _di nodo_ di questi nodi vicini.

    *   Il modulo produrrà una istanza di IBroadcastID che indicherà come destinatari i nodi che sono identificati dagli archi che sono stati passati a questo metodo.
    *   Il modulo poi produrrà uno stub che si occuperà di inviare il messaggio in broadcast su tutte le interfacce di rete gestite.
    *   Quando si invia un messaggio tramite questo oggetto l'invio del messaggio è asincrono e non reliable: si veda la spiegazione del metodo precedente. Tuttavia in questo caso ad un arco passato alla callback non corrispondono diversi _archi-identità_.

    *   _remove_my_arc_ - Forzare la rimozione di un arco.

## <a name="Classi_e_interfacce"></a>Classi e interfacce

L'implementazione del sistema di tasklet è passata al modulo dal suo utilizzatore. Si tratta di una istanza dell'interfaccia ITasklet che è descritta nel relativo [documento](/Netsukuku/ita/docs/Librerie/TaskletSystem#Interfacce).

* * *

Una interfaccia di rete passata al modulo è un oggetto istanza di una classe di cui il modulo conosce l'interfaccia INeighborhoodNetworkInterface. Tramite questa interfaccia il modulo può:

*   Leggere il nome dell'interfaccia di rete, es: wlan0 (proprietà _dev_).

*   Leggere il MAC address dell'interfaccia di rete, es: CC:AF:78:2E:C8:B6 (proprietà _mac_).

*   Misurare il round-trip time (la latenza) con un vicino (metodo _measure_rtt_).

* * *

La stub factory è un oggetto di cui il modulo conosce l'interfaccia INeighborhoodStubFactory. Tramite essa il modulo può:

*   Creare uno stub per chiamare un metodo via UDP in broadcast sui nodi vicini (metodo 'get_broadcast').
*   Il modulo specifica una o più interfacce di rete, ciascuna con l'indirizzo da usare come _source_, sulle quali desidera che lo stub invii il messaggio.

*   Inoltre il modulo specifica l'oggetto ISourceID che lo stub includerà nel messaggio come identificativo della _identità_ del mittente.

*   Inoltre il modulo specifica l'oggetto IBroadcastID che lo stub includerà nel messaggio. In questo modo viene indicato a ogni vicino che riceve il messaggio se debba considerarsi tra i destinatari (con una o più delle sue _identità_).

*   Infine il modulo può indicare un'istanza dell'interfaccia IAckCommunicator se vuole ricevere dopo il timeout la lista dei MAC address che hanno segnalato con un ACK la ricezione del messaggio. Tale interfaccia è fornita dalla libreria di livello intermedio _ntkdrpc_ prodotta per usare il framework ZCD.

*   Creare uno stub per chiamare un metodo via UDP su uno specifico vicino (metodo 'get_unicast').
*   Il modulo specifica l'interfaccia di rete, con l'indirizzo da usare come _source_, sulla quale desidera che lo stub invii il messaggio.

*   Inoltre il modulo specifica l'oggetto ISourceID che lo stub includerà nel messaggio come identificativo della _identità_ del mittente.

*   Inoltre il modulo specifica l'oggetto IUnicastID che lo stub includerà nel messaggio per indicare a ogni vicino che lo riceve se è lui (una sua _identità_) il destinatario.

*   Infine il modulo può specificare se si vuole attendere l'esecuzione del metodo da parte del vicino o no. Se no, allora la corretta ricezione del messaggio da parte del vicino **non** è garantita.

*   Il modulo usa questa modalità per comunicare con un vicino quando ancora non è stata negoziata la creazione dell'arco e quindi non è ancora possibile realizzare la connessione via TCP.
*   Creare uno stub per chiamare un metodo via TCP su uno specifico indirizzo (metodo 'get_tcp').
*   Il modulo specifica l'indirizzo di scheda associato all'arco.
*   Inoltre il modulo specifica l'oggetto ISourceID che lo stub includerà nel messaggio come identificativo della _identità_ del mittente.

*   Inoltre il modulo specifica l'oggetto IUnicastID che lo stub includerà nel messaggio per indicare al nodo ricevente quale sia (fra le sue _identità_) il destinatario.

*   Infine il modulo può specificare se si vuole attendere l'esecuzione del metodo da parte del vicino o no, ma comunque se il metodo ritorna senza l'eccezione StubError la ricezione da parte del vicino è garantita.

*   Il modulo usa questa modalità per comunicare in modo reliable con un nodo vicino attraverso un suo arco.

* * *

Il manager di rotte e indirizzi è un oggetto di cui il modulo conosce l'interfaccia INeighborhoodIPRouteManager. Tramite essa il modulo può:

*   Dato il nome di una interfaccia di rete e un indirizzo IP [link-local](http://en.wikipedia.org/wiki/Link-local_address) nella dotted form, aggiungere l'indirizzo IP all'interfaccia di rete (metodo 'add_address');

*   Dato il nome di una interfaccia di rete, il suo indirizzo IP link-local associato e un altro indirizzo IP link-local nella dotted form, aggiungere la rotta con scope link verso un vicino sull'interfaccia specificando come src preferito l'indirizzo di scheda (metodo 'add_neighbor');
*   Dato il nome di una interfaccia di rete, il suo indirizzo IP link-local associato e l'indirizzo IP link-local di un vicino, rimuovere la rotta con scope link verso il vicino dall'interfaccia (metodo 'remove_neighbor');
*   Dato il nome di una interfaccia di rete e il suo indirizzo IP link-local associato, rimuovere l'indirizzo IP dall'interfaccia (metodo 'remove_address').

Il modulo lo usa per rendere possibile la comunicazione via TCP coi vicini tramite un indirizzo fisso. Il modulo associa ad ogni interfaccia di rete che gestisce un indirizzo detto _indirizzo di scheda_. Per ogni arco che realizza, il modulo aggiunge la rotta con scope link verso l'indirizzo di scheda dell'interfaccia del vicino collegata all'arco. Quando rimuove l'arco rimuove anche la rotta. Quando il modulo cessa di gestire un'interfaccia rimuove il relativo indirizzo.

Tramite questo meccanismo il modulo gestisce solo gli indirizzi di scheda della _identità principale_ del nodo corrente, nel network namespace default. Allo stesso modo, esso imposta le rotte verso gli indirizzi di scheda della _identità principale_ di ogni nodo vicino, sempre nel network namespace default. Per la gestione delle altre _identità_, sia come indirizzi propri sia come rotte verso gli indirizzi dei vicini, il nodo le gestisce in autonomia, senza l'intervento del modulo Neighborhood.

* * *

La classe usata per l'identificativo di una identità, cioè NodeID, è definita nella libreria [Common](/Netsukuku/ita/docs/Librerie/Common). Il modulo Neighborhood ha una dipendenza su questa libreria, quindi conosce tale classe.

La conoscenza del modulo Neighborhood relativamente a tale classe si limita al fatto di sapere che essa è serializzabile secondo la modalità usata in JsonGlib.

* * *

La classe usata per l'identificativo di un nodo, cioè NeighborhoodNodeID, è interna al modulo Neighborhood. Anche essa è serializzabile secondo la modalità usata in JsonGlib.

* * *

Un arco è un oggetto (NeighborhoodRealArc) noto al modulo. Grazie alle informazioni memorizzate in esso (my_nic, mac) il modulo è in grado di evitare la creazione di ulteriori archi verso lo stesso vicino se non usano interfacce di rete distinte da ambo i lati. Sempre con le informazioni memorizzate in questo oggetto (nic_addr) il modulo è in grado di produrre lo stub che realizza la chiamata di un metodo remoto in TCP (reliable).

L'interfaccia dell'oggetto arco nota all'esterno del modulo, INeighborhoodArc, permette solo un sottoinsieme di operazioni:

*   Leggere il MAC dell'interfaccia di rete del vicino collegata su questo arco (proprietà 'neighbour_mac').
*   Leggere l'indirizzo di scheda dell'interfaccia di rete del vicino collegata su questo arco (proprietà 'neighbour_nic_addr').
*   Leggere il costo dell'arco (proprietà 'cost').
*   Leggere l'interfaccia di rete dell'arco (proprietà 'nic').

* * *

Quando si chiama il metodo che produce uno stub per l'invio di messaggi in broadcast, può essere passato un oggetto che contiene il codice e i dati necessari a gestire l'evento di 'mancata ricezione di un ACK da un arco entro il timeout'. Tale oggetto implementa l'interfaccia INeighborhoodMissingArcHandler. L'interfaccia permette di:

*   lanciare il codice che gestisce una arco mancante, passandogli l'arco (metodo 'missing').

* * *

Il costo di un arco può essere espresso con diverse metriche (latenza, larghezza di banda, ...). Attualmente l'implementazione del modulo misura la latenza e la esprime con un intero in microsecondi.

La latenza è il tempo che impiega un messaggio da noi a raggiungere il vertice collegato. In realtà quello che si può misurare, quindi quello che il modulo memorizza come costo, è il round-trip time (RTT).
