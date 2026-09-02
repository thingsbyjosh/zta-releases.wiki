# Tree

La mappa delle categorie di vetture su cui gira la tua carriera, ordinate per disciplina e per il livello a cui ognuna si colloca. È una mappa, non un menu: su questa schermata non si può cliccare niente.

> L'app non è tradotta in italiano: nomi di schermate, schede e pulsanti restano quelli che vedi a video, in inglese. Qui li trovi in grassetto, spiegati la prima volta che compaiono.

## Come si legge la griglia

Le righe sono le discipline, sempre nello stesso ordine: **Single-seater**, **Touring**, **GT**, **Endurance**, **Entry**, **Offroad**. Sono gli stessi nomi e gli stessi colori del filtro **Discipline** in **Race** (il calendario). **Entry** — kart, Caterham, i monomarca da cui si comincia — è la quinta riga dall'alto, non la prima, quindi cercala verso il fondo.

Le colonne sono i sette livelli di una carriera, da **L1** a **L7**: **Karting & Club**, **Grassroots**, **Regional**, **National**, **International**, **Professional**, **Works**. Il tuo livello è evidenziato nel colore d'accento nell'intestazione di colonna, e tutte le colonne successive sono sbiadite.

Le celle possono essere vuote. **Endurance** comincia a **L3** e prima non ha niente. **Entry** si ferma a **L6** e **Offroad** a **L5**, quindi l'estremità destra di quelle due righe è spoglia.

Ogni scheda è una categoria. Porta il nome della categoria e un'etichetta viola **DLC** quando quella categoria è contenuto a pagamento. Alcune schede portano anche un numerino sulla destra, il conteggio delle vetture di quella categoria. Quel conteggio arriva dal catalogo di gioco che l'app costruisce quando AMS2 gira, quindi su un'installazione appena fatta nessuna scheda mostra un numero. In ogni caso è solo informativo.

## Il tuo livello, e la barra sopra la griglia

La barra dice **Ladder progress** a sinistra e, a destra, qualcosa come **Unlocked to L3 · Regional · Next L4**: il tuo livello con il suo nome, e quello successivo. A **L7** la metà con **Next** sparisce, perché sopra non c'è nulla. Sotto, sette segmenti si riempiono fino al punto in cui sei.

Il tuo livello sale con gli XP e non lo abbassa niente. Correre al tuo livello o sopra paga gli XP che lo muovono; spremere una categoria molto sotto di te non ne paga quasi. La Tree si limita a disegnare il risultato: su questa schermata non c'è nessun comando che cambi qualcosa.

Le schede spente sono tutto il significato di «bloccato» qui: stanno a un livello superiore al tuo. Una scheda non porta nessun altro requisito, e nessuna scheda dice che cosa vuole.

## Sbloccato non vuol dire accessibile

Una scheda accesa non è la promessa che tu possa andare a correrla. È **Race** il posto dove compaiono i vincoli veri. Tre di questi possono fermare una categoria che il tuo livello ha già aperto:

- **By invitation**, grigio e non cliccabile. Passandoci sopra leggi che la griglia è chiusa e che i team assumono dal mercato, quindi per correre lì bisogna firmare un contratto. Noleggiare o comprare la vettura da solo non ti fa entrare, e **NEXT AVAILABLE** non ti farà mai atterrare su uno di quei round finché non hai un contratto in quel campionato.
- **Requires superlicense**. Al campionato serve un permesso che non hai ancora ottenuto. Quel fregio è cliccabile e ti porta al **SUPERLICENSE TEST** che lo apre.
- **Requires DLC**, con il nome del pacchetto dopo. Non possiedi il contenuto su cui gira quel round.

Le categorie storiche funzionano al contrario. Un campionato precedente al 2000 ignora del tutto il tuo livello e ti chiede invece di possedere una delle sue vetture — l'acquisto si fa in [Memories](IT-Memories).

Il vincolo DLC va tenuto distinto dall'etichetta sulla scheda. L'etichetta **DLC** su una scheda della Tree significa *questa categoria è contenuto a pagamento*. Non verifica mai se lo possiedi, quindi resta lì in ogni caso. Per sapere che cosa hai davvero, apri **Settings** → **Content & DLC** → **Manage**: ogni pacchetto è elencato come **Detected** o **Not detected**.

## Perché Race e la Tree non concordano sulle discipline

Perché stanno etichettando due cose diverse.

Una scheda della Tree è una **categoria di vetture**, cioè il raggruppamento che il gioco fa delle sue auto. Una riga in **Race** è un **campionato**: un nome, un calendario, un regolamento e una griglia che il mod costruisce sopra a una di quelle categorie. Una sola categoria può portare più campionati, e la disciplina si decide separatamente sui due lati: per categoria nella Tree, per campionato in **Race**.

Nella maggior parte dei casi coincidono. Questi sono i casi in cui non succede:

| Scheda nella Tree | La sua riga qui | I campionati che fa correre | La loro disciplina in **Race** |
|---|---|---|---|
| **Copa Truck** | GT | **Copa Truck Brasil**, **British Truck Championship**, **FIA European Truck (ETRC)** | Touring |
| **GTE** | GT | **WEC LMGTE Pro** | Endurance |
| **Sprint Race** | Offroad | **Sprint Race Brasil** | Touring |
| **Garage 56 Le Mans 2023** | Endurance | **Garage 56 Le Mans 2023** | Touring |
| **Copa Uno** | Entry | **Copa Uno**, **Copa Uno LATAM**, **Copa Uno Europa** | Touring |

La conseguenza pratica è nel filtro **Discipline** di **Race**: spunta **GT** e i round dei camion non ci sono, perché **Race** li archivia sotto **Touring**. Quando i due non concordano, è **Race** a decidere in che cosa puoi entrare e come viene filtrato. La riga della Tree è una scelta di catalogazione sulla vettura, e non cambia nient'altro.

Anche i nomi differiscono per lo stesso motivo. Una scheda dice **Stock USA Gen 3**; **Race** e **Championships** chiamano le stesse vetture **NASCAR NextGen**. Una scheda dice **Formula Hybrid Gen 2**; il campionato è **F1 2019 (Hybrid Gen2)**. Se un campionato che corri non compare da nessuna parte nella Tree, cerca la vettura invece del titolo.

## I due fregi nell'angolo

**LEGACY**, con la frase sulla rinascita della tua stirpe, è un segnaposto. Dietro non c'è nulla e non risponde ai clic.

Accanto c'è un fregio etichettato **RATING TIER**, con un punto colorato e uno di sei nomi: **Unknown**, **Prospect**, **Known**, **Established**, **Star**, **Legend**. Quei sei nomi sono le fasce di reputazione — le stesse dell'etichetta con la ★ nell'**Hub** e del nome di fascia grande in **Market**. Quindi il fregio segue i tuoi punti reputazione, qualunque cosa dica l'etichetta.

La barra in alto porta l'immagine speculare dello stesso errore. Sotto al tuo nome l'app stampa **REP** e un numero di quattro cifre, e **quel numero è il tuo Rating, non i tuoi punti reputazione**. Il Rating è il tuo livello sportivo e parte da 1250; la reputazione è la considerazione pubblica, si conta in punti e parte da 0. Si muovono per motivi diversi e non sono intercambiabili. Entrambe le etichette stanno sul numero sbagliato, e quella del **REP** verrà corretta. Fino ad allora, leggi l'angolo come il tuo Rating e questo fregio come la tua fascia di reputazione. [Glossario](IT-Glossary) separa i due numeri per esteso.

## Se qualcosa non torna

- **«Race dice che questa serie è Touring e la Tree l'ha messa sotto GT»** - è la distinzione fra categorie e campionati spiegata sopra. **Race** decide in che cosa entri e come si comporta il filtro **Discipline**; la riga della Tree no.
- **«Una scheda è grigia e nessuno mi dice perché»** - sta a un livello superiore al tuo. È l'unica cosa che spegne una scheda qui. Guarda la barra per **Unlocked to L{n}** e alzalo con gli XP.
- **«Una scheda è accesa ma Race non mi lascia partire»** - leggi il fregio sul round: **By invitation** richiede un contratto firmato con un team, **Requires superlicense** richiede il permesso, **Requires DLC** richiede il pacchetto.
- **«Il fumetto del tutorial dice che le schede bloccate mostrano i requisiti»** - non lo fanno. Una scheda spenta non porta nessun testo di requisito, e il requisito è sempre lo stesso: il tuo livello.
- **«Il fumetto sopra la barra dice che le superlicenze sbloccano il passo successivo»** - non è così. Una superlicenza apre un campionato, non un livello. L'unica cosa che muove il tuo livello sono gli XP.
- **«Non trovo da nessuna parte nella griglia il campionato che corro»** - le schede prendono il nome dalla categoria di vetture, non dal campionato. Cerca la vettura.
- **«Le schede non mostrano i numeri delle vetture»** - l'app non ha ancora un catalogo di gioco. Avvia AMS2 una volta con il mod agganciato. Su questa schermata niente dipende da quel numero.
- **«Cliccare una scheda non fa niente»** - esatto, non è un collegamento. Alle gare si entra da **Race**, e calendario, regole e punteggi di un campionato si leggono in **Championships**.
- **«Le ultime colonne sono tagliate a destra»** - la griglia ha una larghezza minima. Falla scorrere lateralmente, oppure tieni premuto Ctrl e premi il tasto meno per rimpicciolire l'app finché **L7** non ci sta. Ctrl e 0 riporta la scala al 100%.
- **«No ladder data yet.»** - la schermata non ha una carriera da leggere. Carica o crea un profilo pilota e torna qui.

## Vedi anche

- [La scala e l'accesso alle serie](IT-The-Ladder-And-Series-Access)
- [Race](IT-Race)
- [Championships](IT-Championships)
- [Superlicenze](IT-Superlicenses)
- [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)
- [Memories](IT-Memories)
- [Glossario](IT-Glossary)

---

[English](Tree) · [Español](ES-Tree) · [Português](PT-Tree) · **Italiano** · [Deutsch](DE-Tree) · [Français](FR-Tree) · [Русский](RU-Tree) · [한국어](KO-Tree)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
