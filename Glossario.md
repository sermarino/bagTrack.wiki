**Block**  
Un blocco contiene un insieme ordinato di transazioni. È crittograficamente collegato al blocco precedente e, a sua volta, è collegato per essere blocchi successivi. Il primo blocco in una tale catena di blocchi è chiamato blocco della genesi (genesis block). I blocchi vengono creati dal sistema di ordinazione e convalidati dai peer.

**Chain**  
La catena del ledger è un registro delle transazioni strutturato come blocchi di transazioni con hash. I peer ricevono blocchi di transazioni dal servizio di ordinazione, contrassegnano le transazioni del blocco come valide o non valide in base alle politiche di approvazione e alle violazioni della concorrenza e aggiungono il blocco alla catena di hash sul file system del peer.

**Chaincode**  
Una chaincode è un programma scritto in Go, Java o node.js che implementa un’interfaccia. Chaincode viene eseguito dentro un contenitore Docker, inizializza e gestisce il ‘ledger’ attraverso le transazioni inviate dalle applicazioni. In genere gestisce la logica aziendale concordata dai membri della rete, quindi è simile a uno  ‘smart contract’. Una chaincode può essere invocata per aggiornare o interrogare il ‘ledger’ in una transazione proposta.

**Channel**  
Un channel, in italiano: canale, Hyperledger Fabric è una "sottorete" privata di comunicazione tra due o più membri di rete specifici, allo scopo di condurre transazioni private e riservate. Un canale è definito dai membri (organizzazioni), dai anchor peer (peer di ancoraggio) per membro, dal ledger condiviso, dalle applicazioni chaincode e dai nodi del servizio di ordinazione. Ogni transazione sulla rete viene eseguita su un canale, in cui ciascuna parte deve essere autenticata e autorizzata a effettuare transazioni su quel canale. Ogni peer che si unisce a un canale ha la propria identità fornita da un provider di servizi di appartenenza, MSP, Membership Service Provider, che autentica ogni peer nei suoi peer e servizi di canale.

**Docker**  
Docker è uno strumento progettato per semplificare la creazione, la distribuzione e l'esecuzione di applicazioni utilizzando i contenitori. I contenitori consentono a uno sviluppatore di impacchettare un'applicazione con tutte le parti di cui ha bisogno, come librerie e altre dipendenze, e distribuirla come un unico pacchetto. In un certo senso, Docker è un po 'come una macchina virtuale. Ma a differenza di una macchina virtuale, anziché creare un intero sistema operativo virtuale, Docker consente alle applicazioni di utilizzare lo stesso kernel Linux del sistema su cui sono in esecuzione e richiede solo che le applicazioni vengano spedite con cose che non sono già in esecuzione sul computer host. Ciò fornisce un significativo aumento delle prestazioni e riduce le dimensioni dell'applicazione.

**Ledger**  
Registra immutabilmente tutte le transazioni generate da smart contracts (che in Hyperledger Fabric sono contenuti in una chaincode)

**Membership Service Provider (MSP)**  
Si riferisce a un componente astratto del sistema che fornisce credenziali ai client e ai peer che partecipano a una rete Hyperledger Fabric. I clienti utilizzano queste credenziali per autenticare le loro transazioni e i peer usano queste credenziali per autenticare i risultati dell'elaborazione delle transazioni. Sebbene fortemente connessa ai componenti dei sistemi di elaborazione delle transazioni, questa interfaccia mira a definire i componenti dei servizi di appartenenza, in modo tale che le implementazioni alternative di questo possano essere collegate senza problemi senza modificare il nucleo dei componenti di elaborazione delle transazioni del sistema.

**Orderer**  
Responsabile dell'imballaggio delle transazioni in blocchi e della loro distribuzione ai peer di ancoraggio attraverso la rete.

**Organizzazione**   
Conosciuto anche come "membro", le organizzazioni sono invitate a unirsi alla rete blockchain da un fornitore di servizi blockchain. Un'organizzazione si unisce a una rete aggiungendo il proprio Membership Service Provider (MSP) alla rete. Il MSP definisce come gli altri membri della rete possono verificare che le firme (come quelle relative alle transazioni) siano state generate da un'identità valida, emessa da tale organizzazione. I diritti di accesso specifici delle identità all'interno di un MSP sono regolati da politiche concordate anche al momento dell'adesione dell'organizzazione alla rete. Un'organizzazione può essere grande come una multinazionale o piccola come un individuo. L'endpoint della transazione di un'organizzazione è un peer. Una raccolta di organizzazioni forma un consorzio. Mentre tutte le organizzazioni di una rete sono membri, non tutte le organizzazioni faranno parte di un consorzio.

**Peer**   
Una rete blockchain è composta principalmente da un insieme di peer node (o, semplicemente, peer). I peer sono un elemento fondamentale della rete perché ospitano registri e smart contracts. Smart contracts e ledger vengono utilizzati per incapsulare i processi condivisi e le informazioni condivise in una rete. Questi aspetti di un peer li rendono un buon punto di partenza per comprendere una rete Fabric.

**Smart Contract **  
Uno smart contract è il codice - invocato da un'applicazione client esterna alla rete blockchain - che gestisce l'accesso e le modifiche a un insieme di coppie chiave-valore nello World State. In Hyperledger Fabric,gli smart contract vengono definiti chaincode. Il chaincode dello smart contract viene installato su nodi peer e istanziato su uno o più canali.

**Transazione**  
Richiamare o creare un'istanza dei risultati inviati per l'ordinazione, la convalida e il commit

**World State**  
Conosciuto anche come "current state", lo World State  è un componente del HyperLedger fabric ledger. Lo World State rappresenta i valori più recenti per tutte le chiavi incluse nel registro delle transazioni della catena. Chaincode esegue le proposte di transazione in base ai dati dello World State perché lo questo fornisce accesso diretto al valore più recente di queste chiavi anziché doverle calcolare attraversando l'intero registro delle transazioni. Lo World State cambierà ogni volta che cambia il valore di una chiave (ad esempio, quando la proprietà di un'auto - la "chiave" - viene trasferita da un proprietario all'altro - il "valore") o quando viene aggiunta una nuova chiave ( viene creata un'auto). Di conseguenza, lo World State è fondamentale per un flusso di transazione, poiché lo stato corrente di una coppia chiave-valore deve essere noto prima che possa essere modificato. I peer eseguono il commit degli ultimi valori nello World State del ledger per ogni transazione valida inclusa in un blocco elaborato.

**YAML**  
(pronunciato ˈjæməl. Un acronimo ricorsivo per "YAML Ain't Markup Language") è un linguaggio di serializzazione dei dati leggibile dall'uomo. Viene comunemente utilizzato per i file di configurazione e nelle applicazioni in cui i dati vengono archiviati o trasmessi. YAML prende ispirazione da molti linguaggi di programmazione ed è disponibile per molti di essi come Java, C/C++, Python e Javascript.