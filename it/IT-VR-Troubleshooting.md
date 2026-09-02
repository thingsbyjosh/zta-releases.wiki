# Risoluzione dei problemi in VR

Cosa controllare quando il visore resta vuoto, quando una gara esce scritta a metà, o quando i programmi della tua pedana smettono di funzionare nel momento in cui avvii dall'app.

## L'app dice Connected e nel visore non c'è niente

**Connected** (collegato), nella schermata **Play** (quella da cui parte il gioco), vuol dire una cosa sola: l'app e il gioco si sono trovati. Il pannello dentro al visore è un meccanismo a parte, con il suo interruttore, le sue condizioni e i suoi modi di non funzionare. **Connected** con il visore vuoto non è una contraddizione: vuol dire che la metà che porta avanti la tua carriera funziona e quella che te la disegna davanti no.

Prima di dare per scontato qualcosa, dai un momento al collegamento. In VR il motore ci mette una quindicina di secondi in più a rispondere rispetto a un avvio su monitor, perché il gioco sta ancora caricando mentre l'app sta già chiedendo. In quell'intervallo puoi vedere **AMS2 is running but not linked to the app. Press Link to attach.** (AMS2 è in esecuzione ma non collegato all'app) e non significa assolutamente niente. Si risolve da sé.

Poi scendi lungo questa lista. I primi due punti coprono quasi tutti i casi.

**Prima premi Play, poi mettiti il visore.** Il pannello parte quando premi **Play**, non quando apri l'app. Quell'ordine è voluto: un'app aperta prima di avere il visore addosso non trova nessun visore, fallisce una volta e ti lascerebbe senza niente per tutta la sessione. Legandolo a **Play**, l'ordine naturale diventa quello giusto: premi, e mettiti il visore mentre Automobilista 2 carica. Dopo la pressione l'app continua a cercare per circa due minuti.

**L'interruttore viene letto all'avvio.** Accanto a **Play**, **Game launch mode** (il modo in cui l'app avvia il gioco) deve stare su **VR**, cosa che apre il blocco di opzioni sotto, e in quel blocco **VR overlay panel** (il pannello dell'app dentro al visore) deve dire **On**. La sua stessa descrizione finisce con la parte che sfugge a tutti: *si apre nei menu e si ritira mentre guidi. Ha effetto al prossimo avvio del gioco.* Accenderlo a gioco già avviato non cambia niente finché non riavvii. Lo stesso vale per **VR confirm key**, il tasto di conferma.

**Choose in Steam non prepara niente nel visore.** Delle tre voci sotto a **VR runtime**, solo **SteamVR** e **Oculus VR** mettono qualcosa nel tuo visore. **Choose in Steam** consegna la decisione alla finestra di avvio di Steam, e siccome l'app non può sapere quale voce hai scelto lì, non prepara nessuna delle macchine del visore: niente pannello, niente tastiera a schermo, niente schermata di preparazione della gara. È la modalità per le pedane dinamiche, e ha una sua sezione più avanti.

**Lascia l'app aperta e non ridotta a icona.** Quello che vedi nel visore è una copia dal vivo della finestra dell'app. Chiudi l'app a gioco avviato e il pannello viene ritirato di proposito, invece di restare appeso sopra alla tua gara come una fotografia congelata.

**Poi leggi il log.** **Settings** (le impostazioni) → **Support** → **View log** contiene una riga per ciascun motivo per cui il pannello non è partito: l'interruttore era spento nelle tue preferenze, su questo PC non c'è nessun runtime SteamVR, il runtime è uno a cui non può agganciarsi, oppure ha preso il sopravvento il pannello disegnato dentro al gioco. Quattro cause che da dentro a un visore sono identiche, dette una per una. Leggilo prima di metterti a cambiare runtime.

## Quest 3: il pulsante del runtime non decide quale pannello ti tocca

Dietro a quell'unico interruttore ci sono due pannelli. Uno lo disegna l'app attraverso SteamVR. L'altro lo disegna il mod dentro al gioco, ed è quello che ti tocca quando il gioco sta usando il percorso nativo Meta/Oculus. Non li scegli tu, e da dentro al visore sono identici: stesso interruttore, stesso tasto di conferma, stessa immagine.

Quale dei due ti tocca lo decide quello che il gioco ha davvero caricato, non il pulsante che hai premuto. Su un Quest 3 la cosa conta, perché lo stesso pulsante va da una parte o dall'altra a seconda di come è collegato il visore: via Link il gioco carica di solito il percorso nativo, mentre lo stesso visore via Steam Link o Virtual Desktop passa da SteamVR. Per questo l'app lo chiede al gioco invece di fidarsi del pulsante, e quando il pannello dentro al gioco è vivo quello SteamVR si spegne invece di contendergli lo spazio.

Quello che il pulsante del runtime decide davvero è come Steam avvia il gioco. **SteamVR**, descritto come *any headset — recommended* (qualsiasi visore, consigliata), chiede a Steam la voce di avvio SteamVR del gioco. **Oculus VR**, descritto come *native Meta/Oculus (Link) — lower latency* (percorso nativo Meta/Oculus via Link, latenza più bassa), chiede quella Oculus. Tutte e due portano l'etichetta **Experimental**. Quindi, se il sintomo è che il gioco non si apre proprio in VR — e non che manca il pannello dentro a una sessione VR che funziona — è quell'abbinamento la cosa da cambiare: riavvia con l'altra opzione e guarda quale voce accetta il tuo collegamento.

C'è un modo per capire su quale pannello sei finito. Premi **−** e **+** su **Panel size** (dimensione) o **Distance** (distanza) con il visore addosso. Se il pannello si muove mentre guardi, sei su quello SteamVR. Se non succede niente, sei sul pannello che il mod disegna dentro al gioco, dove quelle due non sono ancora collegate. L'interruttore e il **VR confirm key** funzionano su entrambi.

## OpenComposite: il pannello viene saltato di proposito

Se il tuo runtime OpenVR attivo è OpenComposite, l'app lo verifica prima ancora di toccare il runtime e non avvia il suo pannello SteamVR. Il gioco gira comunque in VR, il collegamento funziona lo stesso, la tua carriera si registra. L'app resta semplicemente sul monitor e scrive il motivo nel log.

Quel controllo esiste perché qui non c'è nessun modo garbato di fallire: chiedere un overlay a quel runtime fa terminare il processo dell'app di netto. Ci era arrivato come *AMS2 si apre benissimo in VR, ma l'app si chiude quando clicco OK*. Riconoscerlo prima e farsi da parte è tutta la soluzione, quindi se è quel crash che ricordi, ecco cosa l'ha sostituito.

Conta solo il runtime attivo in quel momento. Aver provato OpenComposite una volta ed essere tornato a SteamVR non blocca niente.

Hai due strade:

- Riporta il runtime attivo su SteamVR con il selettore di OpenComposite, riavvia e il pannello torna.
- Oppure tieni OpenComposite e metti **VR overlay panel** su **Off**. Non è un ripiego da niente. Con il pannello spento l'app si comporta esattamente come quando giochi su monitor: viene avanti quando il gioco arriva al suo menu, si sposta nel momento in cui parte la gara e torna con il tuo risultato. È **Auto-switch focus**, in **Settings** → **App preferences**, e viene disattivato solo finché il pannello nel visore è acceso, perché togliere il focus al gioco in VR può bloccarne il caricamento.

## Pedane dinamiche e modalità OpenXR di AMS2

I programmi di compensazione del movimento si agganciano alla modalità OpenXR del gioco. Né **SteamVR** né **Oculus VR** avviano quella modalità — chiedono a Steam la voce SteamVR e quella Oculus — ed è il motivo per cui una pedana che compensa alla perfezione quando avvii Automobilista 2 dalla tua libreria Steam smette di funzionare nel momento in cui lo avvii dall'app. Non viene bloccato niente: il gioco sta girando in una modalità diversa da quella che i tuoi programmi stanno guardando.

La strada è **VR runtime** → **Choose in Steam**, descritta come *apre la finestra di avvio di Steam — OpenXR, pedane dinamiche, OpenComposite*. Premi **Play**, Steam ti mostra la stessa finestra di avvio che vedi dalla libreria, tu scegli la voce OpenXR e la tua pedana funziona come ha sempre fatto. L'app mette comunque prima il suo file al suo posto e si collega comunque dopo, quindi il lato carriera non ne risente.

Quella scelta ti costa due cose. Nel visore l'app non prepara niente, per il motivo detto sopra. E adesso **Play** aspetta te: la finestra di Steam è aperta, l'app conta, e se lasci la scelta senza risposta abbastanza a lungo ti ritrovi **AMS2 didn't start in time.** (AMS2 non è partito in tempo). Quel messaggio non è la fine del tentativo: rispondi alla finestra e, quando il gioco finalmente si apre, l'app si collega da sola.

Non c'è modo di avviare il gioco per conto tuo e agganciarti dopo, né in VR né su monitor. Deve essere l'app ad avviarlo.

## Una gara che esce scritta a metà

È il caso che sembra un cattivo comportamento del mod ed è quasi sempre una finestra.

La tua gara viene scritta dentro al Custom Race di Automobilista 2 attraversando i menu del gioco, e quei clic sintetici partono solo mentre la finestra desktop del gioco è in primo piano. Il mod porta avanti lui quella finestra e aspetta circa cinque secondi che il focus arrivi, poi va avanti comunque. In VR quel passaggio è fragile, perché il mirror sul desktop è la finestra che nessuno sta guardando: sta dietro all'app, o ridotta a icona, oppure clicchi qualcos'altro mentre la preparazione è in corso. I clic che finiscono altrove sono persi, e la gara viene costruita a partire da quello che il menu si trovava a mostrare.

**Con OpenXR la cosa peggiora, e vale la pena capire perché.** L'impostazione video che la procedura guidata al primo avvio controlla e sistema è quella che il gioco usa per la sua finestra desktop, ed è l'unica che l'app tocca. Un avvio in VR — **SteamVR**, **Oculus VR** oppure OpenXR dalla finestra di Steam — costruisce la sua finestra a partire dalle impostazioni video VR del gioco, che l'app non legge né scrive. Quindi un **Display requirement** verde nella procedura guidata non promette niente sulla finestra prodotta da un avvio in VR, e una finestra mirror mai disegnata come si deve è esattamente la condizione che lascia le scritture a metà.

L'esito lo puoi vedere prima di impegnarti. Il pannello mostra **Setting up your race…** (stiamo preparando la tua gara) con l'elenco di quello che sta entrando, poi un verdetto:

- **ALL SET** — *la gara è configurata. Una parte non si vedrà qui finché la gara non carica, quindi non preoccuparti se qualcosa sembra sbagliato: lascia stare e premi Start.*
- **CHECK THE SETUP**, in ambra — *non siamo riusciti ad applicare tutto. Controlla questo prima di premere Start:* — seguito dai gruppi che non ce l'hanno fatta, chiamati come li chiama l'elenco della preparazione: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**.

**CAR** o **TRACK** in quella riga vuol dire che la gara in costruzione non è quella che dice il tuo calendario. Torna indietro invece di avviarla.

Quindi, prima di premere **Race**: lascia la finestra desktop di Automobilista 2 visibile e davanti, e poi non toccarla. L'avviso ambra che scorre mentre succede dice tutte e due le cose, e in VR ne dice una terza: *non toccare mouse, tastiera o volante finché non vedi ALL SET sullo schermo. Un tuo clic finisce nello stesso menu e disfa quello che abbiamo appena scritto.*, *non fare nemmeno Alt+Tab a mano. L'app si sposta da sola e torna quando la gara è finita.* e *dentro al visore cerca di non tenere gli occhi fermi su un punto: Automobilista 2 fa scattare il puntatore dove guardi se resti immobile abbastanza a lungo, e quello vale come un clic su ciò che ci sta sotto.*

Quest'ultima riguarda il puntatore a sguardo del gioco stesso, un'impostazione delle sue opzioni VR e non una cosa nostra, ed è il motivo per cui una gara può essere rovinata da qualcuno che non ha toccato niente.

Se avevi tolto l'avviso con **Don't show this again**, torna da **Settings** → **App preferences** → **Pre-race reminder**.

## Il puntatore che scivola fuori dalla finestra del gioco

Il sintomo è inconfondibile: fai clic dentro ad Automobilista 2 e qualche secondo dopo il focus sfarfalla e il puntatore è di nuovo fuori dalla finestra del gioco.

È il gioco che non sta girando in modalità senza bordi. È un requisito del gioco su monitor più che della VR — l'app copre la finestra del gioco in modalità gestione e restituisce il focus quando parte una gara, e nessuna delle due cose funziona su una finestra che il gioco possiede in esclusiva. Chi gioca in VR ci sbatte comunque più spesso, per il motivo della sezione precedente: il controllo della procedura guidata ha sempre guardato solo il lato della finestra desktop, e un avvio in VR quell'impostazione non la legge.

Anche il controllo, poi, viene fatto una volta sola, nella procedura guidata, e mai più. Torni a schermo intero qualche mese dopo e non te lo dice nessuno: te ne accorgi dal puntatore. [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings) racconta il lato della procedura guidata, compresi **Fix it for me** e **Re-check**.

## Shared Memory, letta da dentro al visore

L'avviso che in VR conta più di tutti è quello che rende inutile l'intera gara. Sul pannello, in ambra, prima che tu prema Start: **SHARED MEMORY OFF** — *questa gara NON verrà conteggiata: il mod non può vederla partire né finire.* — con sotto la soluzione: *AMS2 > Options > System > Shared Memory = "Project CARS 2", poi riavvia il gioco*.

Su quella schermata batte **CHECK THE SETUP** perché è l'unico che non si può recuperare. Puoi correre una gara con la regola dei box sbagliata e portarti comunque a casa il risultato; una gara che il mod non ha mai visto non esiste. Il riavvio fa parte dell'impostazione: il gioco apre quel canale solo quando parte.

## Il pannello che se ne va, e quando è giusto così

Tre dei modi in cui il pannello sparisce non sono guasti.

Non si mostra mai mentre guidi, e non c'è niente che lo scavalchi: né il tasto di conferma, né il controller. Da quando la tua gara è partita e finché non sei tornato al menu principale del gioco, la regola automatica lo tiene ritirato anche nei menu interni all'evento, perché quelli sono ancora la tua gara. Lì il tasto di conferma lo riporta indietro, se lo vuoi, ed è l'Alt+Tab del visore.

Si sposta qualche secondo dopo che la gara è configurata, e mentre lo fa lo dice: **Race launched** — *guida in Automobilista 2. Questo pannello ora si sposta e torna da solo con il tuo risultato quando la gara viene registrata.* — poi **Waiting for the race to finish…** e un pulsante **Back**. Quando la gara viene registrata, torna da solo.

E si sposta comunque, dopo una quarantina di secondi, se la preparazione non arriva mai a conferma: un tentativo interrotto, o un gioco che non ha mai risposto. Anche questo è voluto: un pannello parcheggiato sopra al pulsante **Start** che non riesci a raggiungere sarebbe peggio di nessun pannello.

## Un'etichetta sul pannello da leggere con attenzione

Il pannello è una copia della finestra dell'app, quindi si porta dietro la barra in alto, errore compreso. Sotto il tuo nome, nell'angolo, compare **REP** seguito da un numero di quattro cifre. **Quel numero è il tuo Rating, non i tuoi punti reputazione.** L'etichetta è nel posto sbagliato e verrà corretta. Fino ad allora leggi quell'angolo come il tuo Rating; i punti reputazione sono il numero di due o tre cifre in **Market** (il mercato piloti), sotto **REPUTATION**.

## Se qualcosa non torna

- **«L'app dice Connected ma nel visore non c'è niente»** - il collegamento e il pannello sono due cose distinte. Controlla di aver premuto **Play** con **Game launch mode** su **VR**, che **VR overlay panel** dica **On** e che **VR runtime** sia **SteamVR** oppure **Oculus VR** e non **Choose in Steam**. Poi **Settings** → **Support** → **View log**, che dice il motivo.
- **«Ho acceso il pannello a gioco avviato e non è successo niente»** - viene letto all'avvio. Vale anche per **VR confirm key**. Riavvia da **Play**.
- **«Quest 3: via cavo funziona e senza fili no»** - o il contrario. Il pulsante del runtime decide solo come Steam avvia il gioco; il pannello che ti tocca lo decide quello che il gioco ha caricato, e Link e Steam Link non caricano la stessa cosa. Sono coperti tutti e due, quindi comincia leggendo il log invece di cambiare il pulsante.
- **«Ho scelto SteamVR ma il gioco non si è mai aperto in VR»** - quella è la voce di avvio, non il pannello. Riavvia con **Oculus VR** e guarda quale voce accetta il tuo collegamento.
- **«Panel size e Distance non fanno niente»** - muovono solo il pannello SteamVR, e lo muovono mentre guardi. Se non si muove niente, sei sul pannello che il mod disegna dentro al gioco, dove quelle due non sono ancora collegate.
- **«Niente nel visore, e uso OpenComposite»** - lì il pannello viene saltato di proposito, perché chiedere un overlay a quel runtime chiuderebbe l'app. Riporta il runtime attivo su SteamVR, oppure metti **VR overlay panel** su **Off** e usa il flusso su monitor, che a quel punto si comporta esattamente come giocando su schermo.
- **«Con OpenComposite l'app si chiudeva quando cliccavo OK»** - era la stessa causa, e adesso viene riconosciuta prima che il runtime venga toccato.
- **«La mia pedana compensa quando avvio il gioco da Steam ma non dall'app»** - i tuoi programmi guardano la modalità OpenXR, e nessuna delle due opzioni di runtime la avvia. Usa **VR runtime** → **Choose in Steam** e scegli la voce OpenXR nella finestra di Steam. In quella modalità nel visore non arriva niente.
- **«Play diceva AMS2 didn't start in time e Steam aveva una finestra aperta»** - quella finestra è la scelta di avvio di Steam che aspetta una risposta. L'app non può risponderle, e continua ad ascoltare anche dopo il messaggio.
- **«CHECK THE SETUP, e l'auto o la pista sono sbagliate»** - la finestra desktop del gioco non era davanti mentre andava la preparazione, oppure durante è stato cliccato qualcosa. Torna indietro invece di avviare quella gara, porta davanti la finestra di Automobilista 2 e riavvia.
- **«Ho messo la modalità senza bordi nella procedura guidata e in VR le gare escono ancora a metà»** - la procedura guidata legge l'impostazione video della finestra desktop. Un avvio in VR costruisce la sua finestra dalle impostazioni video VR del gioco, che l'app non tocca.
- **«Dopo qualche secondo il mouse scivola fuori dalla finestra del gioco»** - Automobilista 2 non è in modalità senza bordi. Il controllo della procedura guidata gira una volta sola e copre solo il lato desktop, quindi una spunta verde di mesi fa non dimostra niente adesso.
- **«Non ho cliccato niente e la gara era comunque sbagliata»** - il puntatore a sguardo del gioco scatta dove guardi se resti immobile abbastanza a lungo. Continua a muovere gli occhi finché non vedi **ALL SET**.
- **«La gara non è stata conteggiata»** - il pannello avrebbe mostrato **SHARED MEMORY OFF** prima che premessi Start. Imposta la voce nelle opzioni del gioco e riavvialo una volta.
- **«Il pannello è sparito appena è partita la gara»** - comportamento corretto. Torna da solo con il tuo risultato. Per vederlo a metà weekend, premi il tuo tasto di conferma.
- **«Il pannello mostra un'immagine congelata dell'app»** - è una copia dal vivo della finestra dell'app, quindi controlla che l'app sia ancora aperta e non ridotta a icona.
- **«L'angolo del pannello dice REP e quel numero sembra il mio rating»** - è il tuo Rating. L'etichetta è sbagliata e verrà corretta. I punti reputazione stanno in **Market**, sotto **REPUTATION**.

## Vedi anche

- [Giocare in VR](IT-Playing-In-VR)
- [Navigare senza mouse](IT-Navigating-Without-A-Mouse)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Settings](IT-Settings)
- [La schermata di pre-gara](IT-Pre-Race)
- [Limiti noti](IT-Known-Limitations)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Segnalare un problema](IT-Reporting-A-Bug)

---

[English](VR-Troubleshooting) · [Español](ES-VR-Troubleshooting) · [Português](PT-VR-Troubleshooting) · **Italiano** · [Deutsch](DE-VR-Troubleshooting) · [Français](FR-VR-Troubleshooting) · [Русский](RU-VR-Troubleshooting) · [한국어](KO-VR-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
