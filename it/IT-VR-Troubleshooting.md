# Risoluzione dei problemi in VR

Cosa controllare quando il visore resta vuoto, quando una gara esce scritta a metà, o quando i programmi della tua pedana smettono di funzionare nel momento in cui avvii dall'app.

## L'app dice Connected e nel visore non c'è niente

**Connesso**, nella schermata **Gioca**, vuol dire una cosa sola: l'app e il gioco si sono trovati. Il pannello dentro al visore è un meccanismo a parte, con il suo interruttore, le sue condizioni e i suoi modi di non funzionare. **Connesso** con il visore vuoto non è una contraddizione: vuol dire che la metà che porta avanti la tua carriera funziona e quella che te la disegna davanti no.

Prima di dare per scontato qualcosa, dai un momento al collegamento. In VR il motore ci mette una quindicina di secondi in più a rispondere rispetto a un avvio su monitor, perché il gioco sta ancora caricando mentre l'app sta già chiedendo. In quell'intervallo puoi vedere **AMS2 è avviato ma non è collegato all'app. Premi Riavvia AMS2 per collegarlo.** e non significa assolutamente niente. Si risolve da sé.

Poi scendi lungo questa lista. I primi due punti coprono quasi tutti i casi.

**Prima premi Play, poi mettiti il visore.** Il pannello parte quando premi **Gioca**, non quando apri l'app. Quell'ordine è voluto: un'app aperta prima di avere il visore addosso non trova nessun visore, fallisce una volta e ti lascerebbe senza niente per tutta la sessione. Legandolo a **Gioca**, l'ordine naturale diventa quello giusto: premi, e mettiti il visore mentre Automobilista 2 carica. Dopo la pressione l'app continua a cercare per circa due minuti.

**L'interruttore viene letto all'avvio.** Accanto a **Gioca**, **Modalità di avvio** deve stare su **VR**, cosa che apre il blocco di opzioni sotto, e in quel blocco **Pannello overlay VR** deve dire **ON**. La sua stessa descrizione finisce con la parte che sfugge a tutti: *si apre nei menu e si ritira mentre guidi. Ha effetto al prossimo avvio del gioco.* Accenderlo a gioco già avviato non cambia niente finché non riavvii. Lo stesso vale per **Tasto di conferma VR**, il tasto di conferma.

**Choose in Steam non prepara niente nel visore.** Delle tre voci sotto a **Runtime VR**, solo **SteamVR** e **Oculus VR** mettono qualcosa nel tuo visore. **Scegli in Steam** consegna la decisione alla finestra di avvio di Steam, e siccome l'app non può sapere quale voce hai scelto lì, non prepara nessuna delle macchine del visore: niente pannello, niente tastiera a schermo, niente schermata di preparazione della gara. È la modalità per le pedane dinamiche, e ha una sua sezione più avanti.

**Lascia l'app aperta e non ridotta a icona.** Quello che vedi nel visore è una copia dal vivo della finestra dell'app. Chiudi l'app a gioco avviato e il pannello viene ritirato di proposito, invece di restare appeso sopra alla tua gara come una fotografia congelata.

**Poi leggi il log.** **Impostazioni** → **Supporto** → **Vedi registro** contiene una riga per ciascun motivo per cui il pannello non è partito: l'interruttore era spento nelle tue preferenze, su questo PC non c'è nessun runtime SteamVR, il runtime è uno a cui non può agganciarsi, oppure ha preso il sopravvento il pannello disegnato dentro al gioco. Quattro cause che da dentro a un visore sono identiche, dette una per una. Leggilo prima di metterti a cambiare runtime.

## Quest 3: il pulsante del runtime non decide quale pannello ti tocca

Dietro a quell'unico interruttore ci sono due pannelli. Uno lo disegna l'app attraverso SteamVR. L'altro lo disegna il mod dentro al gioco, ed è quello che ti tocca quando il gioco sta usando il percorso nativo Meta/Oculus. Non li scegli tu, e da dentro al visore sono identici: stesso interruttore, stesso tasto di conferma, stessa immagine.

Quale dei due ti tocca lo decide quello che il gioco ha davvero caricato, non il pulsante che hai premuto. Su un Quest 3 la cosa conta, perché lo stesso pulsante va da una parte o dall'altra a seconda di come è collegato il visore: via Link il gioco carica di solito il percorso nativo, mentre lo stesso visore via Steam Link o Virtual Desktop passa da SteamVR. Per questo l'app lo chiede al gioco invece di fidarsi del pulsante, e quando il pannello dentro al gioco è vivo quello SteamVR si spegne invece di contendergli lo spazio.

Quello che il pulsante del runtime decide davvero è come Steam avvia il gioco. **SteamVR**, descritto come *any headset — recommended*, chiede a Steam la voce di avvio SteamVR del gioco. **Oculus VR**, descritto come *meta/Oculus nativo (Link) — meno latenza*, chiede quella Oculus. Tutte e due portano l'etichetta **Sperimentale**. Quindi, se il sintomo è che il gioco non si apre proprio in VR — e non che manca il pannello dentro a una sessione VR che funziona — è quell'abbinamento la cosa da cambiare: riavvia con l'altra opzione e guarda quale voce accetta il tuo collegamento.

C'è un modo per capire su quale pannello sei finito. Premi **−** e **+** su **Dimensione pannello** o **Distanza** con il visore addosso. Se il pannello si muove mentre guardi, sei su quello SteamVR. Se non succede niente, sei sul pannello che il mod disegna dentro al gioco, dove quelle due non sono ancora collegate. L'interruttore e il **Tasto di conferma VR** funzionano su entrambi.

## OpenComposite

OpenComposite funziona, con il pannello dell'app nel tuo visore. Se giochi tramite esso (con VDXR di Virtual Desktop, PimaxXR, WMR o l'OpenXR di Meta), il mod lo rileva da solo: scegli **SteamVR** o **Oculus VR** come al solito e il gioco parte direttamente in OpenComposite senza aprire SteamVR. Nei menu l'app è un pannello davanti a te, come in modalità Oculus: mira con la testa e conferma con il tuo tasto o pulsante.

La versione 0.8.1 poteva far mostrare ad AMS2 un errore di OpenComposite e chiuderlo appena caricava la VR. La 0.8.2 l'ha risolto, quindi aggiorna se sei sulla 0.8.1.

## Scatti tramite Virtual Desktop e SteamVR

La VR tramite Virtual Desktop e SteamVR può scattare, con o senza il mod. Quest Link in modalità **Oculus VR**, oppure OpenComposite con VDXR, che salta SteamVR, girano fluidi sulla macchina dove il problema è stato visto.

## Pedane dinamiche e modalità OpenXR di AMS2

I programmi di compensazione del movimento si agganciano alla modalità OpenXR del gioco. Né **SteamVR** né **Oculus VR** avviano quella modalità — chiedono a Steam la voce SteamVR e quella Oculus — ed è il motivo per cui una pedana che compensa alla perfezione quando avvii Automobilista 2 dalla tua libreria Steam smette di funzionare nel momento in cui lo avvii dall'app. Non viene bloccato niente: il gioco sta girando in una modalità diversa da quella che i tuoi programmi stanno guardando.

La strada è **Runtime VR** → **Scegli in Steam**, descritta come *apre la finestra di avvio di Steam — OpenXR, pedane dinamiche, OpenComposite*. Premi **Gioca**, Steam ti mostra la stessa finestra di avvio che vedi dalla libreria, tu scegli la voce OpenXR e la tua pedana funziona come ha sempre fatto. L'app mette comunque prima il suo file al suo posto e si collega comunque dopo, quindi il lato carriera non ne risente.

Quella scelta ti costa due cose. Nel visore l'app non prepara niente, per il motivo detto sopra. E adesso **Gioca** aspetta te: la finestra di Steam è aperta, l'app conta, e se lasci la scelta senza risposta abbastanza a lungo ti ritrovi **AMS2 non si è avviato in tempo.**. Quel messaggio non è la fine del tentativo: rispondi alla finestra e, quando il gioco finalmente si apre, l'app si collega da sola.

Non c'è modo di avviare il gioco per conto tuo e agganciarti dopo, né in VR né su monitor. Deve essere l'app ad avviarlo.

## Una gara che esce scritta a metà

È il caso che sembra un cattivo comportamento del mod ed è quasi sempre una finestra.

La tua gara viene scritta dentro al Custom Race di Automobilista 2 attraversando i menu del gioco, e quei clic sintetici partono solo mentre la finestra desktop del gioco è in primo piano. Il mod porta avanti lui quella finestra e aspetta circa cinque secondi che il focus arrivi, poi va avanti comunque. In VR quel passaggio è fragile, perché il mirror sul desktop è la finestra che nessuno sta guardando: sta dietro all'app, o ridotta a icona, oppure clicchi qualcos'altro mentre la preparazione è in corso. I clic che finiscono altrove sono persi, e la gara viene costruita a partire da quello che il menu si trovava a mostrare.

**Con OpenXR la cosa peggiora, e vale la pena capire perché.** L'impostazione video che la procedura guidata al primo avvio controlla e sistema è quella che il gioco usa per la sua finestra desktop, ed è l'unica che l'app tocca. Un avvio in VR — **SteamVR**, **Oculus VR** oppure OpenXR dalla finestra di Steam — costruisce la sua finestra a partire dalle impostazioni video VR del gioco, che l'app non legge né scrive. Quindi un **Requisito schermo** verde nella procedura guidata non promette niente sulla finestra prodotta da un avvio in VR, e una finestra mirror mai disegnata come si deve è esattamente la condizione che lascia le scritture a metà.

L'esito lo puoi vedere prima di impegnarti. Il pannello mostra **Preparazione della gara…** (stiamo preparando la tua gara) con l'elenco di quello che sta entrando, poi un verdetto:

- **TUTTO PRONTO** — *la gara è configurata. Una parte non si vedrà qui finché la gara non carica, quindi non preoccuparti se qualcosa sembra sbagliato: lascia stare e premi Start.*
- **CONTROLLA IL SETUP**, in ambra — *non siamo riusciti ad applicare tutto. Controlla questo prima di premere Start:* — seguito dai gruppi che non ce l'hanno fatta, chiamati come li chiama l'elenco della preparazione: **GARA**, **RIVALI**, **DIFFICOLTÀ IA**, **METEO**, **ORA DI INIZIO**, **INIZIA**, **REGOLE BOX**, **PROVE / QUALI**, **AUTO**, **CIRCUITO**.

**AUTO** o **CIRCUITO** in quella riga vuol dire che la gara in costruzione non è quella che dice il tuo calendario. Torna indietro invece di avviarla.

Quindi, prima di premere **Gara**: lascia la finestra desktop di Automobilista 2 visibile e davanti, e poi non toccarla. L'avviso ambra che scorre mentre succede dice tutte e due le cose, e in VR ne dice una terza: *non toccare mouse, tastiera o volante finché non vedi ALL SET sullo schermo. Un tuo clic finisce nello stesso menu e disfa quello che abbiamo appena scritto.*, *non fare nemmeno Alt+Tab a mano. L'app si sposta da sola e torna quando la gara è finita.* e *dentro al visore cerca di non tenere gli occhi fermi su un punto: Automobilista 2 fa scattare il puntatore dove guardi se resti immobile abbastanza a lungo, e quello vale come un clic su ciò che ci sta sotto.*

Quest'ultima riguarda il puntatore a sguardo del gioco stesso, un'impostazione delle sue opzioni VR e non una cosa nostra, ed è il motivo per cui una gara può essere rovinata da qualcuno che non ha toccato niente.

Se avevi tolto l'avviso con **Non mostrarlo più**, torna da **Impostazioni** → **Preferenze app** → **Avviso pre-gara**.

## Il puntatore che scivola fuori dalla finestra del gioco

Il sintomo è inconfondibile: fai clic dentro ad Automobilista 2 e qualche secondo dopo il focus sfarfalla e il puntatore è di nuovo fuori dalla finestra del gioco.

È il gioco che non sta girando in modalità senza bordi. È un requisito del gioco su monitor più che della VR — l'app copre la finestra del gioco in modalità gestione e restituisce il focus quando parte una gara, e nessuna delle due cose funziona su una finestra che il gioco possiede in esclusiva. Chi gioca in VR ci sbatte comunque più spesso, per il motivo della sezione precedente: il controllo della procedura guidata ha sempre guardato solo il lato della finestra desktop, e un avvio in VR quell'impostazione non la legge.

Anche il controllo, poi, viene fatto una volta sola, nella procedura guidata, e mai più. Torni a schermo intero qualche mese dopo e non te lo dice nessuno: te ne accorgi dal puntatore. [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings) racconta il lato della procedura guidata, compresi **Correggilo per me** e **Ricontrolla**.

## Shared Memory, letta da dentro al visore

L'avviso che in VR conta più di tutti è quello che rende inutile l'intera gara. Sul pannello, in ambra, prima che tu prema Start: **SHARED MEMORY DISATTIVATA** — *questa gara NON verrà conteggiata: il mod non può vederla partire né finire.* — con sotto la soluzione: *AMS2 > Options > System > Shared Memory = "Project CARS 2", poi riavvia il gioco*.

Su quella schermata batte **CONTROLLA IL SETUP** perché è l'unico che non si può recuperare. Puoi correre una gara con la regola dei box sbagliata e portarti comunque a casa il risultato; una gara che il mod non ha mai visto non esiste. Il riavvio fa parte dell'impostazione: il gioco apre quel canale solo quando parte.

## Il pannello che se ne va, e quando è giusto così

Tre dei modi in cui il pannello sparisce non sono guasti.

Non si mostra mai mentre guidi, e non c'è niente che lo scavalchi: né il tasto di conferma, né il controller. Da quando la tua gara è partita e finché non sei tornato al menu principale del gioco, la regola automatica lo tiene ritirato anche nei menu interni all'evento, perché quelli sono ancora la tua gara. Lì il tasto di conferma lo riporta indietro, se lo vuoi, ed è l'Alt+Tab del visore.

Si sposta qualche secondo dopo che la gara è configurata, e mentre lo fa lo dice: **Gara avviata** — *guida in Automobilista 2. Questo pannello ora si sposta e torna da solo con il tuo risultato quando la gara viene registrata.* — poi **In attesa che la gara finisca…** e un pulsante **Indietro**. Quando la gara viene registrata, torna da solo.

E si sposta comunque, dopo una quarantina di secondi, se la preparazione non arriva mai a conferma: un tentativo interrotto, o un gioco che non ha mai risposto. Anche questo è voluto: un pannello parcheggiato sopra al pulsante **Inizia** che non riesci a raggiungere sarebbe peggio di nessun pannello.

## Il numero nell'angolo del pannello

Il pannello è una copia della finestra dell'app, quindi si porta dietro la barra in alto. Sotto il tuo nome, nell'angolo, compare **RATING** con un numero di quattro cifre, che è il tuo Rating. I punti reputazione sono un numero a parte, mostrato come **REP** su **Risultati**.

## Se qualcosa non torna

- **«L'app dice Connected ma nel visore non c'è niente»** - il collegamento e il pannello sono due cose distinte. Controlla di aver premuto **Gioca** con **Modalità di avvio** su **VR**, che **Pannello overlay VR** dica **ON** e che **Runtime VR** sia **SteamVR** oppure **Oculus VR** e non **Scegli in Steam**. Poi **Impostazioni** → **Supporto** → **Vedi registro**, che dice il motivo.
- **«Ho acceso il pannello a gioco avviato e non è successo niente»** - viene letto all'avvio. Vale anche per **Tasto di conferma VR**. Riavvia da **Gioca**.
- **«Quest 3: via cavo funziona e senza fili no»** - o il contrario. Il pulsante del runtime decide solo come Steam avvia il gioco; il pannello che ti tocca lo decide quello che il gioco ha caricato, e Link e Steam Link non caricano la stessa cosa. Sono coperti tutti e due, quindi comincia leggendo il log invece di cambiare il pulsante.
- **«Ho scelto SteamVR ma il gioco non si è mai aperto in VR»** - quella è la voce di avvio, non il pannello. Riavvia con **Oculus VR** e guarda quale voce accetta il tuo collegamento.
- **«Panel size e Distance non fanno niente»** - muovono solo il pannello SteamVR, e lo muovono mentre guardi. Se non si muove niente, sei sul pannello che il mod disegna dentro al gioco, dove quelle due non sono ancora collegate.
- **«Niente nel visore, e uso OpenComposite»** - dovrebbe funzionare; controlla di avere l'ultima versione e che **Pannello overlay VR** sia su **ON**.
- **«La mia pedana compensa quando avvio il gioco da Steam ma non dall'app»** - i tuoi programmi guardano la modalità OpenXR, e nessuna delle due opzioni di runtime la avvia. Usa **Runtime VR** → **Scegli in Steam** e scegli la voce OpenXR nella finestra di Steam. In quella modalità nel visore non arriva niente.
- **«Gioca diceva AMS2 didn't start in time e Steam aveva una finestra aperta»** - quella finestra è la scelta di avvio di Steam che aspetta una risposta. L'app non può risponderle, e continua ad ascoltare anche dopo il messaggio.
- **«CONTROLLA IL SETUP, e l'auto o la pista sono sbagliate»** - la finestra desktop del gioco non era davanti mentre andava la preparazione, oppure durante è stato cliccato qualcosa. Torna indietro invece di avviare quella gara, porta davanti la finestra di Automobilista 2 e riavvia.
- **«Ho messo la modalità senza bordi nella procedura guidata e in VR le gare escono ancora a metà»** - la procedura guidata legge l'impostazione video della finestra desktop. Un avvio in VR costruisce la sua finestra dalle impostazioni video VR del gioco, che l'app non tocca.
- **«Dopo qualche secondo il mouse scivola fuori dalla finestra del gioco»** - Automobilista 2 non è in modalità senza bordi. Il controllo della procedura guidata gira una volta sola e copre solo il lato desktop, quindi una spunta verde di mesi fa non dimostra niente adesso.
- **«Non ho cliccato niente e la gara era comunque sbagliata»** - se **Sguardo-clic in AMS2** è attivo, il puntatore a sguardo del gioco scatta dove guardi. È disattivato di default.
- **«La gara non è stata conteggiata»** - il pannello avrebbe mostrato **SHARED MEMORY DISATTIVATA** prima che premessi Start. Imposta la voce nelle opzioni del gioco e riavvialo una volta.
- **«Il pannello è sparito appena è partita la gara»** - comportamento corretto. Torna da solo con il tuo risultato. Per vederlo a metà weekend, premi il tuo tasto di conferma.
- **«Il pannello mostra un'immagine congelata dell'app»** - è una copia dal vivo della finestra dell'app, quindi controlla che l'app sia ancora aperta e non ridotta a icona.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
