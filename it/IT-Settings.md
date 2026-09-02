# Settings

L'ultima scheda: quanto è forte l'IA, che cosa viene scritto dentro ogni gara, quali carriere esistono e tutto quello che l'app ricorda del tuo PC.

## Come ci si arriva

**Settings** è l'ultima scheda, e le schede esistono solo mentre l'app è collegata ad Automobilista 2. Prima di quel momento c'è soltanto la schermata di avvio, quindi un comando che non trovi potrebbe essere semplicemente una schermata più indietro: vedi [Agganciarsi ad AMS2](IT-Linking-With-AMS2).

La schermata è un'unica colonna lunga, intitolata **SETTINGS** con l'occhiello **Difficulty** e la riga *Sets the overall challenge*. Non c'è nessun pulsante per salvare: ogni pulsante scrive nel momento in cui lo premi.

## I blocchi, in ordine

| Blocco | Che cosa decide | Appartiene a |
|---|---|---|
| **Difficulty** | Il livello dell'IA con cui corri | la carriera |
| **AI aggression** | Quanto duro attaccano e difendono i rivali | la carriera |
| **Race setup** | Che cosa il mod scrive nella gara personalizzata per ogni corsa | la carriera |
| **Share race data** | Se i risultati delle tue gare escono dal tuo PC | la carriera |
| **App preferences** | Fuoco, modalità di avvio, dimensione dell'interfaccia, simulazione, tutorial | l'installazione |
| **Driver profile** | Nome, sesso, nazionalità, data di nascita | la carriera |
| **Profiles** | Le tue tre carriere | — |
| **Content & DLC** | Quali pacchetti il mod tratta come se li possedessi | l'installazione |
| **Controller / wheel** | Muoversi nell'app senza mouse | l'installazione |
| **Performance** | **Most cars on track** | l'installazione |
| **Game assets** | Foto delle macchine e mappe dei tracciati | l'installazione |
| **Support** | **View log** | — |
| **Updates** | La tua versione, e come installare la successiva | — |
| **Account** | Il collegamento con Patreon | l'installazione |

Tutto quello che è segnato come *carriera* fa parte del salvataggio, quindi ognuna delle tue tre carriere può averne una versione sua. Tutto quello che è segnato come *installazione* è condiviso da tutte e sopravvive alla cancellazione di ogni carriera. [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives) mostra in quale file finisce ciascuna cosa.

Due blocchi possono mancare del tutto: **Share race data** e **Content & DLC** compaiono solo quando il mod in esecuzione dentro il gioco è aggiornato quanto l'app. Se hai aggiornato l'app ma AMS2 ha ancora caricata una versione vecchia, chiudi il gioco e riavvialo.

## Difficulty

Sei schede — **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** e **Fixed** — e ne scegli una. La scheda selezionata fa crescere quello che le serve: **Adaptive** fa crescere un **Manual trim** con i pulsanti meno e più e un collegamento **See more**, **Fixed** fa crescere un cursore. Entrambe mostrano il numero dell'IA in grande accanto a un `/ 120`.

Passando il puntatore su quel numero in **Adaptive** si apre **BY CATEGORY**, una riga per categoria. **See more** apre **Difficulty by category**, un pannello laterale con la scala da 70 a 120, un lucchetto su ogni riga e un interruttore **Lock all** in cima. Si chiude con Esc o con un clic fuori.

Tutto quel blocco è materia di [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI): quale modalità porta dove, che cosa una gara insegna alla modalità adattiva, e che cosa un lucchetto congela e che cosa no.

Le descrizioni delle schede parlano di aiuti, danni e penalità. Quella parte ignorala: il mod non li scrive mai, in nessuna modalità. Restano esattamente come li hai impostati nelle opzioni di AMS2.

## AI aggression

Cinque pulsanti — **Auto**, **Low**, **Medium**, **High** e **Max** — sotto la riga *How hard rivals attack and defend*.

**Auto** non sale mai sopra **Medium**, a nessun livello della scala, ed è voluto: sopra **Medium** il gioco sostituisce il carattere di ogni rivale con un valore unico per tutto lo schieramento, e la griglia smette di comportarsi come una griglia di individui. Fanno eccezione i test di superlicenza, e l'app lo dice: *gate qualifiers always run at maximum*. Il ragionamento sta in [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI).

## Race setup

Una riga sola con un pulsante **Open** che si prende la schermata. Dentro ci sono quattro blocchi: **Auto or Inherited** campo per campo (**Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty**, **Practice & qualifying**), **Auto race multipliers** per il consumo di gomme e benzina, **Safety car / Full Course Yellow** come **On**, **Off** o **Inherited**, e **Weather** con il suo **Weather source** e la griglia di immagini del meteo che permetti. **← SETTINGS** in alto a sinistra ti riporta indietro.

Tutto quello che c'è lì dentro è materia di [Meteo e formato di gara](IT-Weather-And-Race-Format). La riga da portarsi via è la nota sotto il primo blocco: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* Vale per le gare di calendario; la gara di calibrazione, le prove contrattuali e gli eventi speciali usano sempre la loro configurazione, e «Inherited» vuol dire che il gioco tiene l'ultimo valore impostato in quel campo nella gara personalizzata.

### Career pace è in sola lettura

Sotto la riga **Race setup** c'è **Career pace**, che mostra **Easy**, **Normal** o **Hard** con una percentuale sotto. Non ha pulsanti. L'hai scelto quando hai creato la carriera ed è fissato per tutta la vita di quella carriera; l'unico modo di provarne un altro è un profilo nuovo.

Che cosa fa è scritto lì accanto: *Scales the money, REP and XP you earn, and it is fixed for this career. It does not change the AI on track: that one tunes itself to your pace.* Cioè scala il denaro, i REP e gli XP che guadagni, resta fisso per questa carriera, e non tocca l'IA in pista, che si regola da sola sul tuo passo.

### Il REP di quella frase

Il REP di cui parla quella riga sono i tuoi punti di reputazione: la cifra piccola in **Market** (la bacheca delle offerte), sotto **REPUTATION**.

**Non** è il numero a quattro cifre nell'angolo in alto a destra dell'app, quello etichettato **REP** sotto il tuo nome. Quel numero è il tuo **Rating**. L'etichetta è al posto sbagliato e verrà corretta. Fino ad allora, leggi l'angolo come il tuo Rating e leggi **Market** per i punti di reputazione. [Glossario](IT-Glossary) mette i due numeri uno accanto all'altro e spiega perché un'offerta che chiede «REP 1400» e un volante che chiede «REP 400» stanno chiedendo cose diverse.

## Share race data

Due pulsanti, **On** e **Off**, sulla riga **Send race data**: *Class, track, launch settings, result and lap times of each race. Never your name or anything about your PC.* Cioè classe, tracciato, impostazioni di avvio, risultato e tempi sul giro di ogni gara, e mai il tuo nome né niente sul tuo PC.

È la stessa domanda che l'app ti ha fatto una volta, prima del tuo primo **Play**. Cambiare qui vuol dire cambiare quella risposta. Se la spegni, le gare in coda che aspettavano una connessione vengono cancellate invece che inviate; se la lasci accesa, una gara corsa offline parte da sola quando la connessione torna.

## App preferences

Sei righe, tutte ricordate fra una sessione e l'altra e condivise da ogni carriera.

| Riga | Opzioni | Che cosa cambia |
|---|---|---|
| **Auto-switch focus** | **Automatic** / **Manual** | Se AMS2 viene portato in primo piano quando parte una gara e l'app torna davanti quando finisce. Su **Manual** le finestre le guidi tu con i pulsanti in alto a destra. |
| **Pre-race reminder** | **On** / **Off** | Il pannello ambra «giù le mani» che fa il conto alla rovescia mentre il mod cammina nei menù del gioco. È l'unico posto per riportarlo indietro dopo aver spuntato *don't show this again* sul pannello stesso. |
| **Game launch mode** | **Flat** / **SteamVR** / **Oculus VR** / **Choose in Steam** | Come **Play** avvia il gioco. Le due opzioni VR sono contrassegnate **Experimental**. Vale solo quando è l'app ad avviare AMS2; se il gioco è già in esecuzione, **Play** si limita a collegarsi. |
| **Interface size** | 90% / 100% / 110% / 125% / 150% | Ingrandisce il contenuto dentro la stessa finestra. Ha effetto immediato. Ctrl + e Ctrl - fanno la stessa cosa, e Ctrl 0 torna al 100%. |
| **Race simulation (debug)** | **On** / **Off** | Vedi sotto. |
| **Interface tutorial** | **Show again** | Rifà partire da zero tutti i fumetti guidati su ogni schermata. Vengono ricordati per installazione, quindi una carriera nuova non li ripropone da sola. |

**SteamVR** e **Oculus VR** non sono due nomi per la stessa cosa: uno avvia la modalità OpenVR del gioco e l'altro quella nativa Meta/Oculus, e quale ti convenga dipende da come si collega il tuo visore. **Choose in Steam** apre il selettore di avvio di Steam, l'unica strada per la voce OpenXR del gioco. Il pannello dentro il visore, la sua dimensione, la sua distanza e il tasto di conferma non stanno qui: stanno accanto al pulsante **Play**. Vedi [Giocare in VR](IT-Playing-In-VR).

### Race simulation (debug)

È l'interruttore dietro ai risultati che non hai guidato.

Con questa opzione accesa, premere **Race** non avvia niente nel gioco. Il mod si inventa il risultato in pochi secondi — quasi sempre una vittoria o un podio, ogni tanto un piazzamento a metà gruppo, in coda o un ritiro — e lo chiude lungo il percorso normale, quindi il denaro, i REP, gli XP, i punti di campionato, le classifiche e la voce in **Times** finiscono scritti nella tua carriera esattamente come li scriverebbe una gara vera. Lo dice la descrizione della riga stessa: *the race is not launched in the game: the mod fabricates the result in a few seconds (almost always a podium, it can fail) so you can test career progress.*

Tre cose a schermo dicono che è accesa, e ci sono proprio perché nessuno si giochi una stagione senza accorgersene:

- La riga stessa diventa ambra, titolo compreso.
- Un'etichetta ambra **SIM** compare nella barra in alto, a sinistra dei tuoi crediti, su ogni schermata.
- La schermata d'attesa dopo l'avvio dice **Simulating race…** — *Simulation mode is on: no driving needed. The result will be generated in a few seconds.* — invece di quella solita, e l'app non si fa da parte per lasciare la schermata al gioco.

Esiste per provare l'avanzamento di carriera senza spendere un'ora a gara. È spenta per impostazione predefinita, ed è lo stesso interruttore del pulsante **Race simulation: ON / OFF** della schermata di avvio: spegnerne uno spegne l'altro. L'app ricorda la scelta e la passa al gioco a ogni collegamento, ed è per questo che una carriera in cui l'hai accesa settimane fa oggi sta ancora simulando.

Spegnerla impedisce che la gara successiva venga inventata. Non torna indietro a togliere quelle già chiuse: quelle restano nel salvataggio come qualunque altro risultato, e anche il campionato intorno a loro si è mosso. Se vuoi una carriera pulita, comincia un profilo nuovo.

## Driver profile

Una riga e un pulsante **Edit profile**, che apre la stessa scheda che hai compilato quando hai creato il pilota: nome, sesso, nazionalità, data di nascita. Il campo della nazionalità è un campo di ricerca che accetta il codice del paese o il nome in inglese o in spagnolo.

Modificare non distrugge niente: *Your credits, calendar and career progress are untouched.* Un nome che appartiene già a un pilota in griglia viene rifiutato, con **That name belongs to a driver on the grid. Pick another one.** Vedi [Creare il tuo pilota](IT-Creating-Your-Driver).

## Profiles

Le tue carriere, fino a tre, con la nota *Multiple careers at once: each profile keeps its own save*.

Ogni riga è una carriera. Quella che stai giocando porta un pallino e **ACTIVE** e non ha pulsanti; le altre offrono **Switch** e **Delete**. Cancellare richiede due pressioni: la prima fa diventare rosso il pulsante e lo cambia in **Delete forever?**, e solo la seconda cancella davvero. Lascialo lì qualche secondo e si disarma da solo, e armare un'altra riga disarma la prima. Non si torna indietro.

La riga tratteggiata in fondo ne crea una: un nome, poi **Career** o **Sandbox**, poi **Create**.

- **Career** — *Regular career: you start as a rookie with the full onboarding.* Carriera normale: parti da esordiente con tutta l'introduzione.
- **Sandbox** — *Sandbox: everything unlocked from the start plus 10,000,000 CR. No calibration race.* Tutto sbloccato dall'inizio più dieci milioni di crediti, e nessuna gara di calibrazione. Una carriera sandbox porta un contrassegno **SANDBOX** sulla sua riga per il resto della sua vita.

Arrivato a tre carriere, il pulsante **Create** si spegne e la riga sotto diventa ambra: **Max 3 profiles — delete one to add another.**

Cambiare profilo o crearne uno riscrive le griglie IA, quindi compare un banner ambra **Restart AMS2**: *The grids were regenerated for this profile. Restart AMS2 to apply them.* Le griglie in pista sono quelle che il gioco ha letto quando è partito, quindi finché non lo riavvii stai correndo contro i rivali della carriera precedente. **Got it** chiude il banner. Cancellare una carriera non lo fa comparire: della griglia che stai correndo non è cambiato niente.

## Content & DLC

Una riga con un pulsante **Manage** che apre l'elenco di tutti i pacchetti di AMS2, ciascuno contrassegnato **Track pack**, **Car pack** o **Cars & tracks**, e ciascuno con tre pulsanti: **Auto**, **On** e **Off**.

**Auto** segue quello che il mod trova nella tua installazione, e la riga sotto il nome del pacchetto ti dice a che conclusione è arrivato: **Detected** o **Not detected**, poi **on by detection** o **off by detection**. **On** e **Off** sono una tua decisione e restano al loro posto attraverso aggiornamenti del gioco e nuovi rilevamenti.

Mettere un pacchetto su **Off** fa comportare tutto il mod come se tu non lo possedessi: le sue macchine smettono di comparire in griglia, le sue serie si chiudono e le tappe sui suoi tracciati vengono spostate su un circuito sostitutivo. Serve proprio a questo: controllare che cosa vede un amico che quel pacchetto non ce l'ha, o forzare una sostituzione che preferisci. Come si presentano quelle sostituzioni dal calendario lo spiega [DLC e contenuti mancanti](IT-DLC-And-Missing-Content).

Un pacchetto che il tuo account Steam non ha porta un **Not in your Steam account** ambra e il suo pulsante **On** non si può premere: il mod non fa correre contenuti che l'account non ha comprato. **Off** e **Auto** su di lui continuano a funzionare.

Se il mod non ha ancora letto i cataloghi del gioco, una riga ambra lo dice: **Waiting for the game catalog — launch AMS2 once to detect your content.** Il possesso dei contenuti impiega qualche secondo a stabilizzarsi dopo l'avvio del gioco, quindi se l'elenco sembra sbagliato subito dopo aver avviato, chiudilo e premi di nuovo **Manage**: viene riletto ogni volta che lo apri.

## Controller / wheel

Il sottotitolo è il riassunto: *Navigate the app with the D-pad or stick; A to select, B to go back, LB/RB switch tabs.*

**Detected devices** elenca quello che l'app vede davvero, una riga per dispositivo, con il suo numero di pulsanti e di assi e l'etichetta dal vivo di qualunque cosa tu stia premendo in quel momento — **Button 3**, **Axis 9 (-0.71)**. Quella colonna dal vivo è la diagnosi: se si muove, il dispositivo arriva all'app.

Un elenco vuoto non vuol dire che il tuo controller sia rotto, e l'app lo dice: *No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.* Premi un tasto con questa finestra davanti, perché il browser non rivela un dispositivo finché non lo fai. Il contatore in alto a destra del blocco dice **No controller** fino a quel momento, e **Controller connected** dopo.

**Controller control** **On** / **Off** abilita la navigazione a fuoco. Accendila e seleziona un dispositivo nell'elenco, e sotto compaiono otto azioni riassegnabili: **Up**, **Down**, **Left**, **Right**, **Select / confirm**, **Back**, **Previous tab**, **Next tab**. Premine una e dice **Press a button…** finché non premi qualcosa su quel dispositivo; premi di nuovo la stessa riga per annullare. La crociera di un volante arriva come asse e viene accettata.

Ogni dispositivo conserva le proprie assegnazioni e funzionano tutte insieme, quindi un volante e un pad sullo stesso PC non litigano su chi sia attivo. Un dispositivo con assegnazioni proprie è contrassegnato **custom** nell'elenco, e **Reset to defaults** riporta ai valori iniziali solo quello che hai selezionato.

La tastiera è a parte ed è sempre attiva, interruttore o no: le frecce spostano il fuoco, Invio attiva, Esc torna indietro, e Q ed E cambiano scheda. Alle schede non si arriva con le frecce, ed è voluto. Vedi [Navigare senza mouse](IT-Navigating-Without-A-Mouse).

## Performance

Un'impostazione sola: **Most cars on track**, con **No limit**, **32**, **24**, **20** e **16**.

*Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* Le griglie più grandi vengono tagliate a quel numero, quelle più piccole restano come sono, e un fine settimana multiclasse divide il limite fra le sue classi. È un'impostazione che riguarda il tuo PC e non una carriera, quindi la condividono tutte e tre.

Non si applica per aria. La scritta piccola dice **Applies the next time you launch the game**, e nel momento in cui la cambi la riga diventa ambra e mette in chiaro la trappola: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** Come la griglia venga riempita fino a quel numero è materia di [Rivali e griglie](IT-Rivals-And-Grids).

## Game assets

Le foto delle macchine e le mappe dei tracciati che l'app ti mostra vengono generate dalla tua installazione di AMS2 al primo avvio. **Regenerate** rifà quel passaggio: *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.* Rigenera dopo un aggiornamento di AMS2 per raccogliere macchine e piste nuove; le immagini esistenti restano e vengono create solo quelle che mancano.

Mentre lavora riporta **Generating… 12/340** e alla fine dà il conto delle immagini nuove, di quelle fallite e di quelle che c'erano già. Due errori si spiegano da soli invece di stampare un codice: il passaggio di estrazione richiede il .NET Runtime a 64 bit e ti dice dove prenderlo se manca, e ti dice di reinstallare se lo strumento di estrazione distribuito con l'app è stato danneggiato o messo in quarantena da un antivirus.

## Support

**Activity log**, e un pulsante **View log** che apre `%LOCALAPPDATA%\ZeroToApex\logs` in Esplora file. Quella cartella contiene i file da allegare quando segnali un problema: gare, acquisti, cambi di difficoltà, azioni dell'app e il percorso esatto di ogni immagine che non è riuscita a caricarsi.

Il pulsante apre la cartella anche quando dentro non è stato ancora scritto niente. [Segnalare un problema](IT-Reporting-A-Bug) dice quale file è quale e che cosa mandare.

## Updates

**Current version:** con il numero della tua versione, e un pulsante che cambia con lo stato.

| Che cosa dice la riga | Che cos'è il pulsante |
|---|---|
| **Checking…** | **Check for updates**, disattivato |
| **You are up to date** | **Check for updates** |
| **Version 0.6.5 available** | **Install now** |
| **Downloading… 47%** | **Check for updates**, disattivato |
| **Restarting to apply the update…** | **Check for updates**, disattivato |
| **Update error:** con il motivo | **Check for updates** |

Quando c'è un aggiornamento disponibile, sotto si apre un riepilogo **What's new** con un titolo per ogni novità e un contatore delle modifiche; **Show the detail** espande il paragrafo dietro a ciascun titolo e **Headlines only** li richiude. È lo stesso riepilogo che l'app ti mostra all'avvio. **Install now** scarica e riavvia l'app per applicarlo. Vedi [Aggiornare e disinstallare](IT-Updating-And-Uninstalling).

## Account

Se il tuo Patreon è collegato, e il pulsante per cambiarlo. La riga dice una fra **Not connected**, **Waiting for Patreon in your browser…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Session expired — reconnect**, oppure **Account error:** con il motivo in rosso.

**Connect Patreon** apre Patreon nel browser e la riga passa in attesa, con **Cancel** accanto. Una volta collegato il pulsante diventa **Disconnect**. Il collegamento viene conservato fra un avvio e l'altro, quindi te lo chiede una volta, non ogni volta che apri l'app.

È il livello di sostegno a decidere se un evento speciale riservato ai sostenitori è giocabile o solo un'anteprima chiusa, e collegarsi o scollegarsi lo apre o lo richiude sul momento, senza riavviare l'app. Una sessione che scade ti riporta da sola a **Free**, e l'evento si richiude con lei. Vedi [Gli eventi speciali](IT-Special-Events).

## Che cosa non sta in Settings

- **La lingua dell'interfaccia.** È il pulsante **EN** / **ES** nella barra in alto, accanto ai tuoi crediti.
- **Il pannello nel visore**: se compare, quanto è grande, quanto è distante e quale tasto lo clicca. Quelli stanno accanto al pulsante **Play**, perché è quello il momento in cui hanno effetto.
- **La lunghezza della gara.** Si sceglie gara per gara, nella schermata di pre-gara.
- **Aiuti, danni e penalità.** Il mod non li scrive mai, in nessuna modalità di difficoltà. Restano dove li hai messi nelle opzioni di AMS2.
- **Low RAM** e **Restore originals**, il pulsante che ti restituisce i tuoi file dei piloti IA. Stanno tutti e due nella schermata di avvio.

## Se qualcosa sembra sbagliato

- **«Vinco tutto senza guidare e i risultati sembrano finti»** - **Race simulation (debug)** è accesa. Cerca l'etichetta ambra **SIM** nella barra in alto, accanto ai crediti; l'interruttore è in **Settings** → **App preferences**, e ce n'è una copia nella schermata di avvio. Spegnila e la gara successiva parte per davvero nel gioco. I risultati inventati che sono già nel salvataggio restano lì.
- **«Ogni gara è un podio e non tocco mai il volante»** - stesso interruttore. La schermata d'attesa dice **Simulating race…** invece di chiederti di guidare: è l'indizio che arriva prima ancora del risultato.
- **«Settings non lo trovo proprio»** - le schede compaiono solo quando l'app è collegata ad AMS2. Prima c'è soltanto la schermata di avvio.
- **«Share race data e Content & DLC non ci sono»** - il mod caricato dentro il gioco è più vecchio dell'app. Chiudi AMS2 e riavvialo da **Play**.
- **«Il mio controller dice No controller ma nel gioco funziona»** - premi un tasto con la finestra dell'app davanti. Finché non lo fai, in **Detected devices** non compare niente.
- **«Le otto righe dei pulsanti non ci sono»** - **Controller control** deve essere su **On** e in **Detected devices** dev'essere selezionato un dispositivo: quelle righe appartengono al dispositivo selezionato.
- **«Ho riassegnato i pulsanti e l'altro volante ha perso le sue impostazioni»** - non le ha perse. Le assegnazioni sono per dispositivo, e **Reset to defaults** tocca solo quello selezionato nell'elenco.
- **«Ho impostato Most cars on track e la griglia è della stessa dimensione»** - si applica al prossimo avvio. Se AMS2 era già aperto quando l'hai cambiato, chiudi e riapri il gioco.
- **«Un DLC che possiedo dice Not detected»** - guarda se è su **Auto**, **On** o **Off**. Su **Auto** la riga sotto il pacchetto ti dice a che conclusione è arrivato il rilevamento; mettilo su **On** per scavalcarlo, e quella scelta sopravvive agli aggiornamenti del gioco.
- **«Il pulsante On di un pacchetto non fa niente»** - la riga dice **Not in your Steam account**. Il mod non abilita contenuti che l'account non possiede; **Off** e **Auto** funzionano comunque.
- **«Career pace non ha pulsanti»** - non si può cambiare. Si fissa quando la carriera viene creata; per un ritmo diverso serve un profilo nuovo.
- **«Ho cambiato profilo e in pista ci sono i rivali sbagliati»** - riavvia AMS2. Il banner ambra **Restart AMS2** in **Profiles** ti sta dicendo esattamente questo: il gioco ha letto le griglie quando è partito.
- **«Ho cancellato una carriera per sbaglio»** - servono due pressioni e non si torna indietro. La riporta indietro solo una copia della sua cartella che ti sei fatto da solo.
- **«La rigenerazione delle immagini fallisce subito»** - leggi il messaggio. Un .NET Runtime a 64 bit mancante e uno strumento di estrazione danneggiato lo dicono entrambi e dicono che fare; tutto il resto finisce nel registro.
- **«L'angolo dice REP e il numero sembra il mio Rating»** - è il tuo Rating. L'etichetta è fuori posto e verrà corretta; i tuoi punti di reputazione stanno in **Market**, sotto **REPUTATION**.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
