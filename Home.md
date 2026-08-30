# Shadows of the Wilds Wiki

Shadows of the Wilds è un action RPG 2D con visuale dall'alto, sviluppato in Java con interfaccia grafica gestita tramite JavaFX. Il giocatore può scegliere il personaggio da usare fra tre classi Guerriero, Mago ed Elfo. Il gioco consiste nell'esplorazione della mappa, combattere contro nemici, scovare risorse e sacchi di monete presenti nella mappa, fare scorta di equipaggiamento presso il mercante e "riposarsi" presso i falò per ripristinare le statistiche vitali e registrare i propri progressi di gioco.

Nella progettazione, oltre allo sviluppo del gameplay, la priorità è stata data all'architettura, puntando a una struttura a livelli, manutenibile e nel rispetto principi SOLID. Infatti, la logica di gioco si trova solo nel Model lasciando la gestione delle dinamiche ai Service, che sono appunto disaccoppiati dalla parte grafica, la view, e dai controller.

***



# Meccaniche e Funzionalità Implementate:

* Character usabili:
  - Guerriero: possiede un combattimento ravvicinato con spada e scudi, alta salute e forte difesa.
  - Mago: possiede un combattimento a distanza, usa la riserva di Mana per lanciare incantesimi e può equipaggiare il TomoTormenta per scatenare una
    tormenta di ghiaccio ad area.
  - Elfo: possiede maggiore agilità sempre con un combattimento a distanza, può equipaggiare frecce penetranti e trappole per orsi.

* Combattimento: 
  gestione degli attacchi a distanza e in mischia tramite hitbox geometriche, con tempi di ricarica per evitare lo spam continuo e meccaniche di calcolo
  del danno basate sui parametri di difesa dei nemici o del player stesso.

* Comportamento dinamico dei nemici: 
  i nemici non si muovono a caso ma seguono un "pattern", ovvero stazionano o pattugliano (IDLE/PATROL), inseguono il giocatore quando entra nel raggio
  di azione (CHASING), attaccano a distanza, rimangono storditi se cadono in una trappola e tornano autonomamente al punto di spawn se il
  giocatore esce dal loro raggio (RETURNING).

* Mappa: 
  La mappa è stata costruita tramite una griglia di tile, aventi degli id.
  Ogni bloocco di tile è suddivisa per texture, ovvero sentieri, ponti, alberi, mura e ostacoli con controllo continuo dei confini e dei blocchi
  non calpestabili.

* Inventario e equipaggiamento: 
  Nell'inventario c'è una borsa dinamica per la gestione degli oggetti equipaggiabili. Dinamica perché in base al personaggio scelto sono solo alcuni
  gli item compatibili che possono essere euipaggiati. C'è in oltre uno slot per item consumabili a effetto immediato ed equipaggiamenti attivi che
  modificano le statistiche di gioco.

* NPC: 
  È presente un mercante con uno shop contenete un catalogo di item acquistabili, anche in questo caso è possibile acquistare solo oggetti equipaggiabili
  per quello specifico personaggio. L'acquisto degli item viene effettuato tramite monete d'oro.

* Checkpoint: 
  Sono appunto identificati con dei falò interattivi distribuiti in 3 punti nella mappa. Avvicinandosi e interagendo con essi, il giocatore ripristina
  istantaneamente la salute e il mana (se previsto dal personaggio) e fissa il punto di salvataggio/respawn.

* Segreti: 
  Sono presenti dei sacchi di monete a volte nascosti, nella mappa che possono essere raccolti e generano un'animazione di monete fluttuanti verso l'HUD.

* Interfaccia e menu di sistema: 
  HUD a schermo presenta barre di salute, mana, scudo e contatore monete. È presente un menù di pausa per sospendere il gioco, uscire completamente o
  tornare al menù principale con l'interazione del tasto ESC. Sono presenti banner di Level Up e schermata di Game Over con ripristino dell'ultimo
  salvataggio. L'avatar del player è interagibile è mostra una finestra con livello corrente e barra degli XP, permette di cambiare nickname e mostra i
  progressi che vengono sbloccati nel livello successivo. In seguito all'uccisione dei nemici che si trovano ai piedi del castello è possibile interagire
  con il tasto azione E per far "concludere" la demo che in questo caso viene rappresentato il primo capitolo.

***



### Tabella dei Comandi di Gioco

| Comando / Tasto | Azione Eseguita | Dettagli |
| :--- | :--- | :--- |
| <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, <kbd>D</kbd> / o Frecce | **Movimento 4 Direzioni** | Spostamento continuo con orientamento dello sprite (`fronte`, `retro`, `sinistra`, `destra`) e calcolo collisioni con ostacoli e confini mappa. |
| <kbd>SPAZIO</kbd> | **Attacco** | Spada ad arco attacco ravvicinato (Guerriero), freccia a traiettoria lineare (Elfo), sfera magica di ghiaccio con consumo Mana (Mago). |
| <kbd>Q</kbd> | **Usa Consumabile** | Utilizzo istantaneo dell'oggetto equipaggiato nello slot consumabile (*Pozione HP*, *Pozione Mana*, *Cote*). |
| <kbd>F</kbd> | **Abilità Speciale** | Attivazione dell'abilità secondaria (es. piazzamento *Trappola per Orsi* con stordimento o *Muro di Ghiaccio*). |
| <kbd>E</kbd> | **Interazione** | Dialogo e Shpo con il Mercante Barnaby , riposo con cura e salvataggio al Falò, raccolta sacchi d'oro segreti. |
| <kbd>TAB</kbd> | **Apertura/Chiusura Inventario** | Apertura dell'overlay con borsa e slot di equipaggiamento. |
| <kbd>ESC</kbd> | **Menu di Pausa / Chiusura** | Sospensione del Game Loop e chiusura immediata delle finestre attive (Negozio / Inventario). |
| <kbd>Click SX</kbd> | **Selezione & Acquisto** | Drag/click di oggetti tra gli slot, acquisto dal catalogo item del negozio e interazione con i pulsanti UI. |



***


# Architettura e linee guida di sviluppo
Il progetto è organizzato secondo il pattern MVC arricchito da un Service Layer, rispettando rigorosamente il disaccoppiamento, ovvero il Model non conosce la grafica.
Questo serve a garantire l'estendibilità richiesta dalla specifica, se in un domani si volesse ampliare ad un'interfaccia completamente diversa come 
per esempio web o mobile non è necessario modificare la logica di gioco.

L'architettura si basa su principi di disaccoppiamento realizzati tramite design pattern:

-MVC e Service Layer: 
 separano i dati puri del Model dalla grafica, View, i Controller gestiscono gli eventi e il Game Loop, delegando le implementazioni e le dinamiche a
 service dedicati.

-Factory: 
 la creazione di armi, armature, pozioni e tomi è centralizzata in ItemFactory, permettendo di istanziare oggetti da stringhe identificative senza
 accoppiare il codice alle classi concrete.

-State: 
 i comportamenti dei nemici e le schermate di gioco sono gestiti da stati comportamentali definiti, che controllano le reazioni e i cambi di contesto, 
 garantendo una gestione più pulita.

-DTO:
 rappresentano lo stato persistente dei dati, viene incapsulato in strutture dati isolate dalle classi concrete.

***



# Organizzazione e responsabilità dei package

| Package | Scopo e Responsabilità |
| :--- | :--- |
| `model.character` | Modella le entità del gioco, ovvero l'astrazione `Player`, la base `GenericPlayerClass`, le classi concrete Guerriero, Mago, Elfo, il `Nemico`, il `Mercante` e le classi per l'enumerazione degli stati e del comportamento (`NemicoState`, `Direction`). |
| `model.items` | Gestisce gli oggetti, il tipo astratto `Item`, le astrazioni comportamentali degli item `IUsable` e `IEquippable`, l' `Inventory`, la struttura dati per lo shop `ShopItem`, la factory `ItemFactory` e tutti gli item concreti. |
| `model.map` | Definisce la generazione dello spazio di gioco, ovvero la matrice di tile che genera la `Mappa` e i punti di rigenerazione `CheckPoint`. |
| `model.save` | Contiene i DTO destinati al salvataggio dei dati, `GameSaveData`, `PlayerSaveData`, `EnemySaveData`, `ItemSaveData`, `CheckPointSaveData`. |
| `service` | Concentra l'intera logica di business ed elaborativa, quindi la verifica delle collisioni (`MovimentiService`), la risoluzione degli attacchi e la balistica di gioco (`AttaccoService`), i comportamenti dinamici dei nemici (`NemiciService`), compravendita (`ShopService`), gestione dell'inventario (`InventarioService`) e lettura/scrittura file di slvataggio(`JsonSaveLoadService`). |
| `controller` | Gestisce la reattività dell'applicazione, quindi intercetta gli input da tastiera, verifica l'avanzamento del Game Loop, invoca i servizi e aggiorna le viste. |
| `view` | Si occupa unicamente del rendering grafico in JavaFX, quindi il disegno delle matrici di tile, l'animazioni degli sprite, HUD di gioco, finestre di dialogo e risoluzione delle immagini (`ItemImageResolver`). |

***



# Gestione dei Dati e Persistenza

Il salvataggio della sessione di gioco è basato sulla serializzazione su file JSON attraverso la libreria Google Gson, scrivendo i dati nel file savegame.json all'interno della cartella saves/.

I punti chiave sono:

* Uso del DTO per evitare di serializzare oggetti complessi, che non possono essere serializzati, nel package model.save sono state predisposte classi formate solo da campi elementari, collezioni ed enum.

* Integrità del salvataggio per tutte le informazioni rilevanti della partita (coordinate del personaggio, stato vitale, riserva magica, inventario, quantità di monete, entità nemiche superstiti e checkpoint riscossi) che confluiscono in un solo oggetto contenitore, GameSaveData. La persistenza avviene in un singolo passaggio.

* Generazione dinamica dei tipi tramite la Factory. Durante la fase di caricamento dei dati, gli id memorizzati nel JSON vengono interpretati da ItemFactory, ripristinando le istanze con i relativi comportamenti ereditati (IUsable e IEquippable).

* Tutta la gestione della persistenza è situata all'interno di JsonSaveLoadService, classe che implementa l'interfaccia SaveLoadService. I controller richiedono unicamente il salvataggio o il caricamento senza conoscere i dettagli di scrittura del file.

***




# Future Estensioni
L'architettura è stata sviluppata per permettere l'ampliamento delle funzionalità, rispettando il principrio Open/Closed.

Se si volessero aggiungere nuove classi giocatore, è sufficiente creare una nuova classe che erediti da GenericPlayerClass, specificando attributi iniziali e riferimenti grafici. Per il resto delle funzionalità ovvero il movimento, le collisioni, l'HUD e il combattimento basterà utilizzare i metodi già esistenti.
Per l'ggiunta di ulteriori nemici o boss, basta registrare il nuovo id nell'enum NemicoType, calibrare i valori di salute e velocità nei relativi service e associare lo sprite in NemicoView.

Nuovi Item Consumabili o Equipaggiabili:
Per un nuovo oggetto consumabile basterà estendere Item, implementare IUsable e implementare l'effetto all'interno del metodo onUse.
Per un nuovo oggetto dell'equipaggiamento anche in questo caso basterà estendere Item, implementare IEquippable e definire i bonus nei metodi onEquip e onUnequip.
Registrando il nuovo item in ItemFactory, l'oggetto diventerà subito compatibile con l'inventario, acquistabile nello shop e serializzabile su file.

Se si volesssero aggiungere nuovi scenari e Mappe di Gioco, poiché la classe Mappa manipola matrici numeriche astratte, l'aggiunta di nuovi scenari o livelli richiede solo il caricamento di una nuova griglia di interi, con associate ovviamente le texture per quello specifico scenario o livello, lasciando invariata MappaView.

Se si volesse sostituire l'attuale metodo di Persistenza dei dati, per esempio se si volesse usare un database o un formato XML, basterebbe implementare l'interfaccia SaveLoadService in una nuova classe apposita, senza alterare i controller o il model.

Per la modifica dell'Interfaccia Grafica, invece, l'indipendenza del modello da JavaFX permette la totale sostituzione, sviluppando un nuovo layer View e i relativi controller necessari, conservando l'intera logica di gioco.



***

# Strategie di Gameplay
Oltre a scelte strutturali e tecniche, sono state implementate meccaniche di gioco che puntano a rendere l'esperienza coinvolgente e divertente.

La differenza tra gli stili di gioco delle tre classi di personaggi offrono elementi diversi. 

-Il Guerriero assorbe i colpi puo difendersi e grazie all'equipaggiamento dello scudo chiodato è possibile avere una maggiore dinamicità durante attacchi di gruppo ed è ideale negli spazi stretti. 

-Il Mago colpisce da lontano i gruppi di nemici attraverso l'attacco ad area del TomoTormenta, dovendo però gestire la riserva di Mana che diminuisce ad ogni colpo lanciato. 

-L'Elfo è più agile e veloce, ha un maggior controllo del territorio e la sua arma vincente è la freccia penetrante che riesce a colpire più nemici nella stessa traiettoria.

-Le statistiche di danno, cura, punti vita, costi degli articoli e tempi di recupero sono raccolti in costanti facilmente modificabili, consentendo di aumentare la  difficoltà del gioco senza toccare la logica interna. 

-La gestione dell'attacco con inseguimento dei nemici e l'utilizzo dello stato RETURNING impedisce che i nemici inseguano il player senza sosta per tutta la mappa. Se il giocatore scappa oltre una certa distanza, l'avversario interrompe l'attacco e l'inseguimento per tornare alla base, permettendo al giocatore di ritirarsi per curarsi o salvare i progressi.

-Le Trappole hanno un effetto di blocco temporaneo (STUNNED) che stordisce il nemico, viene attivato con la TrappolaOrsi, che anche in questo caso è molto utile per gestire gli scontri di gruppo, bloccando il nemico più pericoloso.

-Le risorse come l'oro non si ottengono soltanto combattendo, ma anche esplorando l'ambiente per trovare i sacchi di monete, questo incentiva l'esplorazione (in futuro potrebbe essere ampliato anche ad altri oggetti come la pozione di cura) permettendo al giocatore di accumulare monete a sufficienza per l'acquisto e il potenziamento presso il mercante.

-I checkpoint, ovvero i falò permettono il salvataggio, di azzerare i danni subiti, di recuperare il mana o la difesa dello scudo per poter pianificare le mosse successive ad esempio per una futura implementazione del boss.

***



# Dichiarazione sull'uso di AI

Durante lo sviluppo del progetto sono stati consultati strumenti di IA, tra cui ChatGPT, Google Antigravity e Google Gemini. Sono stati usati esclusivamente come supporto alla comprensione, alla documentazione e per velocizzare alcune operazioni. E stato usato in oltre per avere dei consigli riguardo delle dinamiche di gioco datosi che personalmente non gioco ai videogame e non sono a conoscenza di molti aspetti tecnici di gameplay.

Tutte le decisioni, la progettazione dell'architettura, le scelte del gameplay e la definizione delle gerarchie di classi ed interfacce sono state dettate da me e non sono state generate, sono stati però chiesti consigli sotto alcuni aspetti per il gameplay e per la strutturazione del codice.
Nessun blocco di codice è stato copiato e incollato, ogni frammento generato con AI è stato analizzato, compreso, adattato al progetto e verificato.

### Aree principali di utilizzo di AI:

-Rendering e Game Loop: per la gestione delle animazioni e per la definizione di formule matematiche usate per posizionamento oggetti e nemici e per prelevare la posizione di un oggetto o personaggio nella mappa.

-Logica di gioco, Balistica e Collisioni: in particolare per l'ottimizzazione del movimento del player, per gli stati dei nemici, in particolare quello di "pattuglia" e per l'inseguimento del player. in oltre per il calcolo delle collisioni e delle traiettorie di freccia elfo e colpoMagico del mago.

-Persistenza dei dati: in particolare per velocizzare la scrittura di classi per i dto, GameSaveData, PlayerSaveData, EnemySaveData, ItemSaveData, CheckPointSaveData e per comprendere meglio a livello teorico il funzionamento di json e libreria gson.

-Generazione automatica di costruttori e getter e setter attraverso lombok

-Chiarimenti su errori di compilazione e successiva risoluzione.

-Consigli di refactoring  per migliorare la pulizia del codice.

-Revisione e miglioramento della documentazione.

-Per la generazione iniziale di immagini e file di salvataggio per poter testare il gioco, che sono stati successivamente rimossi. E per la generazione dei testi presenti, e fumetti di dialogo. Anche la generazione delle animazioni è stata gestita con AI.

