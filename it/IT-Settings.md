# Settings

La schermata dietro l'ingranaggio: quanto è forte l'IA, che cosa viene scritto dentro ogni gara, quali carriere esistono e tutto quello che l'app ricorda del tuo PC.

## Come ci si arriva

**Impostazioni** è l'icona dell'ingranaggio accanto ai tuoi crediti, non una scheda della riga, ed esiste solo mentre l'app è collegata ad Automobilista 2. Prima di quel momento c'è soltanto la schermata Play, quindi un comando che non trovi potrebbe essere semplicemente una schermata più indietro: vedi [Agganciarsi ad AMS2](IT-Linking-With-AMS2).

La schermata è un'unica colonna lunga, intitolata **IMPOSTAZIONI** con l'occhiello **Difficoltà** e la riga *Definisce la sfida complessiva*. Non c'è nessun pulsante per salvare: ogni pulsante scrive nel momento in cui lo premi.

## I blocchi, in ordine

| Blocco | Che cosa decide | Appartiene a |
|---|---|---|
| **Difficoltà** | Il livello dell'IA con cui corri | la carriera |
| **Aggressività IA** | Quanto duro attaccano e difendono i rivali | la carriera |
| **Setup gara** | Che cosa il mod scrive nella gara personalizzata per ogni corsa | la carriera |
| **Condividi dati di gara** | Se i risultati delle tue gare escono dal tuo PC | la carriera |
| **Preferenze app** | Fuoco, modalità di avvio, argomenti di avvio, dimensione dell'interfaccia, simulazione, tutorial | l'installazione |
| **Profilo pilota** | Nome, sesso, nazionalità, data di nascita | la carriera |
| **Profili** | Le tue tre carriere | — |
| **Contenuti e DLC** | Quali pacchetti il mod tratta come se li possedessi | l'installazione |
| **Controller / volante** | Muoversi nell'app senza mouse | l'installazione |
| **Prestazioni** | **Max auto in pista** | l'installazione |
| **Asset di gioco** | Foto delle macchine e mappe dei tracciati | l'installazione |
| **Supporto** | **Vedi registro** | — |
| **Aggiornamenti** | La tua versione, e come installare la successiva | — |
| **Account** | Il collegamento con Patreon | l'installazione |

Tutto quello che è segnato come *carriera* fa parte del salvataggio, quindi ognuna delle tue tre carriere può averne una versione sua. Tutto quello che è segnato come *installazione* è condiviso da tutte e sopravvive alla cancellazione di ogni carriera. [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives) mostra in quale file finisce ciascuna cosa.

Due blocchi possono mancare del tutto: **Condividi dati di gara** e **Contenuti e DLC** compaiono solo quando il mod in esecuzione dentro il gioco è aggiornato quanto l'app. Se hai aggiornato l'app ma AMS2 ha ancora caricata una versione vecchia, chiudi il gioco e riavvialo.

## Difficoltà

Sei schede — **Facile**, **Media**, **Difficile**, **Estrema**, **Adattiva** e **Fissa** — e ne scegli una. La scheda selezionata fa crescere quello che le serve: **Adattiva** fa crescere un **Aggiustamento manuale** con i pulsanti meno e più e un collegamento **Vedi di più**, **Fissa** fa crescere un cursore. Entrambe mostrano il numero dell'IA in grande accanto a un `/ 120`.

Passando il puntatore su quel numero in **Adattiva** si apre **PER CATEGORIA**, una riga per categoria. **Vedi di più** apre **Difficoltà per categoria**, un pannello laterale con la scala da 70 a 120, un lucchetto su ogni riga e un interruttore **Blocca tutte** in cima. Si chiude con Esc o con un clic fuori.

Tutto quel blocco è materia di [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI): quale modalità porta dove, che cosa una gara insegna alla modalità adattiva, e che cosa un lucchetto congela e che cosa no.

Le descrizioni delle schede parlano di aiuti, danni e penalità. Quella parte ignorala: il mod non li scrive mai, in nessuna modalità. Restano esattamente come li hai impostati nelle opzioni di AMS2.

## Aggressività IA

Cinque pulsanti — **Auto**, **Bassa**, **Media**, **Alta** e **Massima** — sotto la riga *Quanto duramente attaccano e difendono i rivali*.

**Auto** non sale mai sopra **Media**, a nessun livello della scala, ed è voluto: sopra **Media** il gioco sostituisce il carattere di ogni rivale con un valore unico per tutto lo schieramento, e la griglia smette di comportarsi come una griglia di individui. Fanno eccezione i test di superlicenza, e l'app lo dice: *gate qualifiers always run at maximum*. Il ragionamento sta in [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI).

## Setup gara

Una riga sola con un pulsante **Apri** che si prende la schermata. Dentro ci sono quattro blocchi: **Auto o Ereditato** campo per campo (**Ora di inizio**, **Progressione oraria**, **Tipo di partenza**, **Regole box**, **Difficoltà IA**, **Prove libere e qualifiche**), **Moltiplicatori automatici** per il consumo di gomme e benzina, **Safety car / Full Course Yellow** come **ON**, **No** o **Ereditato**, e **Meteo** con il suo **Fonte meteo** e la griglia di immagini del meteo che permetti. **← IMPOSTAZIONI** in alto a sinistra ti riporta indietro.

Tutto quello che c'è lì dentro è materia di [Meteo e formato di gara](IT-Weather-And-Race-Format). La riga da portarsi via è la nota sotto il primo blocco: *Vale per le gare di calendario. La gara di misurazione, le prove di contratto e gli eventi speciali usano sempre la propria configurazione. Ereditato significa che il gioco mantiene l'ultimo valore impostato per quel campo in Custom Race.*

### Ritmo di carriera

Sotto la riga **Setup gara** c'è **Ritmo di carriera**: **Facile**, **Normale** o **Difficile**, con una percentuale. Lo scegli quando crei la carriera e puoi cambiarlo qui quando vuoi; vale dal tuo prossimo risultato.

Che cosa fa è scritto lì accanto: *Regola il denaro, la REP e la XP che guadagni. Puoi cambiarlo in Impostazioni quando vuoi; quello che hai già guadagnato resta com'è. Non cambia l'IA in pista: quella si adatta da sola al tuo ritmo.*

Il REP di quella frase sono i tuoi punti reputazione, mostrati in **Risultati**. Il numero a quattro cifre sotto il tuo nome, etichettato **RATING**, è un'altra cosa. [Glossario](IT-Glossary) spiega entrambi.

## Condividi dati di gara

Due pulsanti, **ON** e **No**, sulla riga **Invia dati di gara**: *Classe, circuito, impostazioni di avvio, risultato e tempi sul giro di ogni gara. Mai il tuo nome o altro sul tuo PC.*

È la stessa domanda che l'app ti ha fatto una volta, prima del tuo primo **Gioca**. Cambiare qui vuol dire cambiare quella risposta. Se la spegni, le gare in coda che aspettavano una connessione vengono cancellate invece che inviate; se la lasci accesa, una gara corsa offline parte da sola quando la connessione torna.

## Preferenze app

Queste righe vengono ricordate tra una sessione e l'altra e sono condivise da tutte le carriere. **Argomenti di avvio** ti permette di passare i tuoi argomenti ad AMS2 quando l'app lo avvia, per esempio `-vrnomirror`; valgono per gli avvii a schermo piatto, e la VR e la finestra di Steam li ignorano.

| Riga | Opzioni | Che cosa cambia |
|---|---|---|
| **Focus automatico** | **Automatico** / **Manuale** | Se AMS2 viene portato in primo piano quando parte una gara e l'app torna davanti quando finisce. Su **Manuale** le finestre le guidi tu con i pulsanti in alto a destra. |
| **Avviso pre-gara** | **ON** / **No** | Il pannello ambra «giù le mani» che fa il conto alla rovescia mentre il mod cammina nei menù del gioco. È l'unico posto per riportarlo indietro dopo aver spuntato *non mostrarlo più* sul pannello stesso. |
| **Modalità di avvio** | **Schermo** / **SteamVR** / **Oculus VR** / **Scegli in Steam** | Come **Gioca** avvia il gioco. Le due opzioni VR sono contrassegnate **Sperimentale**. Vale solo quando è l'app ad avviare AMS2; se il gioco è già in esecuzione, **Gioca** si limita a collegarsi. |
| **Dimensione interfaccia** | 90% / 100% / 110% / 125% / 150% | Ingrandisce il contenuto dentro la stessa finestra. Ha effetto immediato. Ctrl + e Ctrl - fanno la stessa cosa, e Ctrl 0 torna al 100%. |
| **Simulazione di gara (debug)** | **ON** / **No** | Vedi sotto. |
| **Tutorial dell'interfaccia** | **Mostra di nuovo** | Rifà partire da zero tutti i fumetti guidati su ogni schermata. Vengono ricordati per installazione, quindi una carriera nuova non li ripropone da sola. |

**SteamVR** e **Oculus VR** non sono due nomi per la stessa cosa: uno avvia la modalità OpenVR del gioco e l'altro quella nativa Meta/Oculus, e quale ti convenga dipende da come si collega il tuo visore. **Scegli in Steam** apre il selettore di avvio di Steam, l'unica strada per la voce OpenXR del gioco. Il pannello dentro il visore, la sua dimensione, la sua distanza e il tasto di conferma non stanno qui: stanno accanto al pulsante **Gioca**. Vedi [Giocare in VR](IT-Playing-In-VR).

### Simulazione di gara (debug)

È l'interruttore dietro ai risultati che non hai guidato.

Con questa opzione accesa, premere **Gara** non avvia niente nel gioco. Il mod si inventa il risultato in pochi secondi — quasi sempre una vittoria o un podio, ogni tanto un piazzamento a metà gruppo, in coda o un ritiro — e lo chiude lungo il percorso normale, quindi il denaro, i REP, gli XP, i punti di campionato, le classifiche e la voce in **Tempi** finiscono scritti nella tua carriera esattamente come li scriverebbe una gara vera. Lo dice la descrizione della riga stessa: *the race is not launched in the game: the mod fabricates the result in a few seconds (almost always a podium, it can fail) so you can test career progress.*

Tre cose a schermo dicono che è accesa, e ci sono proprio perché nessuno si giochi una stagione senza accorgersene:

- La riga stessa diventa ambra, titolo compreso.
- Un'etichetta ambra **SIM** compare nella barra in alto, a sinistra dei tuoi crediti, su ogni schermata.
- La schermata d'attesa dopo l'avvio dice **Simulazione gara…** — *La modalità simulazione è attiva: non serve guidare. Il risultato viene generato in pochi secondi.* — invece di quella solita, e l'app non si fa da parte per lasciare la schermata al gioco.

Esiste per provare l'avanzamento di carriera senza spendere un'ora a gara. È spenta per impostazione predefinita, ed è lo stesso interruttore del pulsante **Race simulation: ON / OFF** della schermata di avvio: spegnerne uno spegne l'altro. L'app ricorda la scelta e la passa al gioco a ogni collegamento, ed è per questo che una carriera in cui l'hai accesa settimane fa oggi sta ancora simulando.

Spegnerla impedisce che la gara successiva venga inventata. Non torna indietro a togliere quelle già chiuse: quelle restano nel salvataggio come qualunque altro risultato, e anche il campionato intorno a loro si è mosso. Se vuoi una carriera pulita, comincia un profilo nuovo.

## Profilo pilota

Una riga e un pulsante **Modifica profilo**, che apre la stessa scheda che hai compilato quando hai creato il pilota: nome, sesso, nazionalità, data di nascita. Il campo della nazionalità è un campo di ricerca che accetta il codice del paese o il nome in inglese o in spagnolo.

Modificare non distrugge niente: *Your credits, calendar and career progress are untouched.* Un nome che appartiene già a un pilota in griglia viene rifiutato, con **Quel nome appartiene a un pilota della griglia. Scegline un altro.** Vedi [Creare il tuo pilota](IT-Creating-Your-Driver).

## Profili

Le tue carriere, fino a tre, con la nota *Più carriere insieme: ogni profilo tiene il proprio save*.

Ogni riga è una carriera. Quella che stai giocando porta un pallino e **ATTIVO** e non ha pulsanti; le altre offrono **Cambia** e **Elimina**. Cancellare richiede due pressioni: la prima fa diventare rosso il pulsante e lo cambia in **Eliminare per sempre?**, e solo la seconda cancella davvero. Lascialo lì qualche secondo e si disarma da solo, e armare un'altra riga disarma la prima. Non si torna indietro.

La riga tratteggiata in fondo ne crea una: un nome, poi **Carriera** o **Sandbox**, poi **Crea**.

- **Carriera** — *Carriera normale: inizi come Rookie con l'onboarding completo.* Carriera normale: parti da esordiente con tutta l'introduzione.
- **Sandbox** — *Sandbox: tutto sbloccato fin dall'inizio più 10.000.000 CR. Niente gara di misurazione.* Una carriera sandbox porta un contrassegno **SANDBOX** sulla sua riga per il resto della sua vita.

Arrivato a tre carriere, il pulsante **Crea** si spegne e la riga sotto diventa ambra: **Max 3 profiles — delete one to add another.**

Cambiare profilo o crearne uno riscrive le griglie IA, quindi compare un banner ambra **Riavvia AMS2**: *Le griglie sono state rigenerate per questo profilo. Riavvia AMS2 per applicarle.* Le griglie in pista sono quelle che il gioco ha letto quando è partito, quindi finché non lo riavvii stai correndo contro i rivali della carriera precedente. **Capito** chiude il banner. Cancellare una carriera non lo fa comparire: della griglia che stai correndo non è cambiato niente.

## Contenuti e DLC

Una riga con un pulsante **Gestisci** che apre l'elenco di tutti i pacchetti di AMS2, ciascuno contrassegnato **Pack di circuiti**, **Pack di auto** o **Auto e circuiti**, e ciascuno con tre pulsanti: **Auto**, **ON** e **No**.

**Auto** segue quello che il mod trova nella tua installazione, e la riga sotto il nome del pacchetto ti dice a che conclusione è arrivato: **Rilevato** o **Non rilevato**, poi **attivato in automatico** o **disattivato in automatico**. **ON** e **No** sono una tua decisione e restano al loro posto attraverso aggiornamenti del gioco e nuovi rilevamenti.

Mettere un pacchetto su **No** fa comportare tutto il mod come se tu non lo possedessi: le sue macchine smettono di comparire in griglia, le sue serie si chiudono e le tappe sui suoi tracciati vengono spostate su un circuito sostitutivo. Serve proprio a questo: controllare che cosa vede un amico che quel pacchetto non ce l'ha, o forzare una sostituzione che preferisci. Come si presentano quelle sostituzioni dal calendario lo spiega [DLC e contenuti mancanti](IT-DLC-And-Missing-Content).

Un pacchetto che il tuo account Steam non ha porta un **Non è nel tuo account Steam** ambra e il suo pulsante **ON** non si può premere: il mod non fa correre contenuti che l'account non ha comprato. **No** e **Auto** su di lui continuano a funzionare.

Se il mod non ha ancora letto i cataloghi del gioco, una riga ambra lo dice: **In attesa del catalogo di gioco — avvia AMS2 una volta per rilevare i tuoi contenuti.** Il possesso dei contenuti impiega qualche secondo a stabilizzarsi dopo l'avvio del gioco, quindi se l'elenco sembra sbagliato subito dopo aver avviato, chiudilo e premi di nuovo **Gestisci**: viene riletto ogni volta che lo apri.

## Controller / volante

Il sottotitolo è il riassunto: *Naviga nell'app con il D-pad o lo stick; A per selezionare, B per tornare indietro, LB/RB cambiano scheda*

**Dispositivi rilevati** elenca quello che l'app vede davvero, una riga per dispositivo, con il suo numero di pulsanti e di assi e l'etichetta dal vivo di qualunque cosa tu stia premendo in quel momento — **Button 3**, **Axis 9 (-0.71)**. Quella colonna dal vivo è la diagnosi: se si muove, il dispositivo arriva all'app.

Un elenco vuoto non vuol dire che il tuo controller sia rotto, e l'app lo dice: *Ancora nessun dispositivo rilevato. Premi un pulsante sul tuo controller o volante con questa finestra in primo piano: il browser non rivela un dispositivo finché non lo fai.* Il contatore in alto a destra del blocco dice **Nessun controller** fino a quel momento, e **Controller connesso** dopo.

**Navigazione da controller** **ON** / **No** abilita la navigazione a fuoco. Accendila e seleziona un dispositivo nell'elenco, e sotto compaiono otto azioni riassegnabili: **Su**, **Giù**, **Sinistra**, **Destra**, **Seleziona / conferma**, **Indietro**, **Scheda precedente**, **Scheda successiva**. Premine una e dice **Premi un pulsante…** finché non premi qualcosa su quel dispositivo; premi di nuovo la stessa riga per annullare. La crociera di un volante arriva come asse e viene accettata.

Ogni dispositivo conserva le proprie assegnazioni e funzionano tutte insieme, quindi un volante e un pad sullo stesso PC non litigano su chi sia attivo. Un dispositivo con assegnazioni proprie è contrassegnato **personalizzato** nell'elenco, e **Ripristina predefiniti** riporta ai valori iniziali solo quello che hai selezionato.

La tastiera è a parte ed è sempre attiva, interruttore o no: le frecce spostano il fuoco, Invio attiva, Esc torna indietro, e Q ed E cambiano scheda. Alle schede non si arriva con le frecce, ed è voluto. Vedi [Navigare senza mouse](IT-Navigating-Without-A-Mouse).

## Prestazioni

Un'impostazione sola: **Max auto in pista**, con **Nessun limite**, **32**, **24**, **20** e **16**.

*Le griglie più grandi vengono ridotte a questo numero. Quelle più piccole non si toccano, e un weekend multiclasse divide il limite tra le sue classi.* È un'impostazione che riguarda il tuo PC e non una carriera, quindi la condividono tutte e tre.

Non si applica per aria. La scritta piccola dice **Si applica al prossimo avvio del gioco**, e nel momento in cui la cambi la riga diventa ambra e mette in chiaro la trappola: **Nuovo limite salvato. AMS2 lo legge all'avvio — se il gioco è aperto adesso, riavvialo per correre con questo limite.** Come la griglia venga riempita fino a quel numero è materia di [Rivali e griglie](IT-Rivals-And-Grids).

## Asset di gioco

Le foto delle macchine e le mappe dei tracciati che l'app ti mostra vengono generate dalla tua installazione di AMS2 al primo avvio. **Rigenera** rifà quel passaggio: *Rigenera dopo un aggiornamento di AMS2 per includere nuove auto e nuovi circuiti. Le immagini esistenti restano; si creano solo quelle mancanti.*

**Fallo dopo l'aggiornamento ad AMS2 1.7.0.** Senza, le foto delle nuove auto e dei nuovi circuiti non compaiono. Quando le tue foto e i tuoi dati di gioco vengono da una versione precedente di AMS2, un avviso fisso con un pulsante **Rigenera** compare nella Home e in **Impostazioni**.

Mentre lavora riporta **Generating… 12/340** e alla fine dà il conto delle immagini nuove, di quelle fallite e di quelle che c'erano già. Due errori si spiegano da soli invece di stampare un codice: il passaggio di estrazione richiede il .NET Runtime a 64 bit e ti dice dove prenderlo se manca, e ti dice di reinstallare se lo strumento di estrazione distribuito con l'app è stato danneggiato o messo in quarantena da un antivirus.

## Supporto

**Registro attività**, e un pulsante **Vedi registro** che apre `%LOCALAPPDATA%\ZeroToApex\logs` in Esplora file. Quella cartella contiene i file da allegare quando segnali un problema: gare, acquisti, cambi di difficoltà, azioni dell'app e il percorso esatto di ogni immagine che non è riuscita a caricarsi.

Il pulsante apre la cartella anche quando dentro non è stato ancora scritto niente. Lo stesso pulsante **Vedi registro** è nella schermata **Gioca**, per quando AMS2 non si collega e **Impostazioni** non si può aprire. [Segnalare un problema](IT-Reporting-A-Bug) dice quale file è quale e che cosa mandare.

## Aggiornamenti

**Current version:** con il numero della tua versione, e un pulsante che cambia con lo stato.

| Che cosa dice la riga | Che cos'è il pulsante |
|---|---|
| **Verifica…** | **Cerca aggiornamenti**, disattivato |
| **Sei già aggiornato** | **Cerca aggiornamenti** |
| **Version 0.8.3 available** | **Installa ora** |
| **Downloading… 47%** | **Cerca aggiornamenti**, disattivato |
| **Riavvio per applicare l'aggiornamento…** | **Cerca aggiornamenti**, disattivato |
| **Update error:** con il motivo | **Cerca aggiornamenti** |

Quando c'è un aggiornamento disponibile, sotto si apre un riepilogo **Novità** con un titolo per ogni novità e un contatore delle modifiche; **Mostra il dettaglio** espande il paragrafo dietro a ciascun titolo e **Solo titoli** li richiude. È lo stesso riepilogo che l'app ti mostra all'avvio. **Installa ora** scarica e riavvia l'app per applicarlo. Vedi [Aggiornare e disinstallare](IT-Updating-And-Uninstalling).

## Account

Se il tuo Patreon è collegato, e il pulsante per cambiarlo. La riga dice una fra **Non connesso**, **In attesa di Patreon nel browser…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Sessione scaduta — riconnetti**, oppure **Account error:** con il motivo in rosso.

**Collega Patreon** apre Patreon nel browser e la riga passa in attesa, con **Annulla** accanto. Una volta collegato il pulsante diventa **Disconnetti**. Il collegamento viene conservato fra un avvio e l'altro, quindi te lo chiede una volta, non ogni volta che apri l'app.

Se sei un sostenitore di un livello più alto, la 0.8.3 lo riconosce: fai **Disconnetti** e ricollegati per aggiornare il tuo livello. È il livello a decidere se un evento speciale per sostenitori è giocabile o solo un'anteprima chiusa, e collegarsi o scollegarsi lo apre o lo richiude sul momento, senza riavviare l'app. Una sessione che scade ti riporta da sola a **Gratis**, e l'evento si richiude con lei. Vedi [Gli eventi speciali](IT-Special-Events).

## Che cosa non sta in Settings

- **La lingua dell'interfaccia.** È il pulsante con la bandiera nella barra in alto, con tredici lingue. Vedi [Aiutare con la tua lingua](IT-Helping-With-Your-Language).
- **Il pannello nel visore**: se compare, quanto è grande, quanto è distante e quale tasto lo clicca. Quelli stanno accanto al pulsante **Gioca**, perché è quello il momento in cui hanno effetto.
- **La lunghezza della gara.** Si sceglie gara per gara, nella schermata di pre-gara.
- **Aiuti, danni e penalità.** Il mod non li scrive mai, in nessuna modalità di difficoltà. Restano dove li hai messi nelle opzioni di AMS2.
- **Low RAM** e **Ripristina originali**, il pulsante che ti restituisce i tuoi file dei piloti IA. Stanno tutti e due nella schermata di avvio.

## Se qualcosa sembra sbagliato

- **«Vinco tutto senza guidare e i risultati sembrano finti»** - **Simulazione di gara (debug)** è accesa. Cerca l'etichetta ambra **SIM** nella barra in alto, accanto ai crediti; l'interruttore è in **Impostazioni** → **Preferenze app**, e ce n'è una copia nella schermata di avvio. Spegnila e la gara successiva parte per davvero nel gioco. I risultati inventati che sono già nel salvataggio restano lì.
- **«Ogni gara è un podio e non tocco mai il volante»** - stesso interruttore. La schermata d'attesa dice **Simulazione gara…** invece di chiederti di guidare: è l'indizio che arriva prima ancora del risultato.
- **«Settings non lo trovo proprio»** - le schede compaiono solo quando l'app è collegata ad AMS2. Prima c'è soltanto la schermata di avvio.
- **«Share race data e Content & DLC non ci sono»** - il mod caricato dentro il gioco è più vecchio dell'app. Chiudi AMS2 e riavvialo da **Gioca**.
- **«Il mio controller dice No controller ma nel gioco funziona»** - premi un tasto con la finestra dell'app davanti. Finché non lo fai, in **Dispositivi rilevati** non compare niente.
- **«Le otto righe dei pulsanti non ci sono»** - **Navigazione da controller** deve essere su **ON** e in **Dispositivi rilevati** dev'essere selezionato un dispositivo: quelle righe appartengono al dispositivo selezionato.
- **«Ho riassegnato i pulsanti e l'altro volante ha perso le sue impostazioni»** - non le ha perse. Le assegnazioni sono per dispositivo, e **Ripristina predefiniti** tocca solo quello selezionato nell'elenco.
- **«Ho impostato Most cars on track e la griglia è della stessa dimensione»** - si applica al prossimo avvio. Se AMS2 era già aperto quando l'hai cambiato, chiudi e riapri il gioco.
- **«Un DLC che possiedo dice Non rilevato»** - guarda se è su **Auto**, **ON** o **No**. Su **Auto** la riga sotto il pacchetto ti dice a che conclusione è arrivato il rilevamento; mettilo su **ON** per scavalcarlo, e quella scelta sopravvive agli aggiornamenti del gioco.
- **«Il pulsante On di un pacchetto non fa niente»** - la riga dice **Non è nel tuo account Steam**. Il mod non abilita contenuti che l'account non possiede; **No** e **Auto** funzionano comunque.
- **«Voglio cambiare Career pace»** - fallo qui. Vale dal tuo prossimo risultato.
- **«Ho cambiato profilo e in pista ci sono i rivali sbagliati»** - riavvia AMS2. Il banner ambra **Riavvia AMS2** in **Profili** ti sta dicendo esattamente questo: il gioco ha letto le griglie quando è partito.
- **«Ho cancellato una carriera per sbaglio»** - servono due pressioni e non si torna indietro. La riporta indietro solo una copia della sua cartella che ti sei fatto da solo.
- **«La rigenerazione delle immagini fallisce subito»** - leggi il messaggio. Un .NET Runtime a 64 bit mancante e uno strumento di estrazione danneggiato lo dicono entrambi e dicono che fare; tutto il resto finisce nel registro.
## Vedi anche

- [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI)
- [Meteo e formato di gara](IT-Weather-And-Race-Format)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)
- [Rivali e griglie](IT-Rivals-And-Grids)
- [Navigare senza mouse](IT-Navigating-Without-A-Mouse)
- [Giocare in VR](IT-Playing-In-VR)
- [Gli eventi speciali](IT-Special-Events)
- [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)
- [Segnalare un problema](IT-Reporting-A-Bug)
- [Glossario](IT-Glossary)
- [Risoluzione dei problemi](IT-Troubleshooting)

---

[English](Settings) · [Español](ES-Settings) · [Português](PT-Settings) · **Italiano** · [Deutsch](DE-Settings) · [Français](FR-Settings) · [Русский](RU-Settings) · [한국어](KO-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
