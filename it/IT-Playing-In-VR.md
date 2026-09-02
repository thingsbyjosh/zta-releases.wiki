# Giocare in VR

La stessa carriera, vissuta da dentro al visore: l'app viene disegnata come un pannello sospeso davanti a te, ci fai clic guardandola o puntandola, e si toglie di mezzo quando guidi.

## L'interruttore che ti porta in VR non è quello che si chiama VR overlay panel

Sono due cose che si confondono di continuo, quindi partiamo da qui.

**Game launch mode** (il modo in cui l'app avvia il gioco) è quello che ti porta in VR. Mettilo su **VR** e **Play** avvia Automobilista 2 in realtà virtuale. Se resta su **Flat**, il gioco si apre sul monitor, qualunque altra cosa tu cambi.

**VR overlay panel** (il pannello dell'app dentro al visore) decide una cosa sola: se l'app viene disegnata nel visore. Spegnilo e il gioco continua a girare in VR esattamente come prima; l'app resta sul monitor e tu sollevi il visore per usarla. La carriera, le griglie e i risultati sono identici nei due casi. L'interruttore si descrive da sé: *mostra un pannello sospeso con l'app dentro al visore quando giochi in VR, con un puntatore per farci clic. Funziona allo stesso modo su SteamVR e su Oculus. Si apre nei menu e si ritira mentre guidi. Ha effetto al prossimo avvio del gioco.*

Stanno tutti e due nella schermata **Play** (quella da cui parte il gioco), sotto al pulsante. La riga si chiama **Game launch mode** e offre **Flat** e **VR**; premendo **VR** si apre sotto un blocco con il runtime, l'interruttore del pannello, la sua dimensione, la sua distanza e il suo tasto di conferma. Anche in **Settings** (le impostazioni) → **App preferences** c'è una riga **Game launch mode**, ma lì sono quattro pulsanti in fila — **Flat**, **SteamVR**, **Oculus VR**, **Choose in Steam** — e del pannello non si parla. Il pannello e le sue regolazioni esistono solo accanto a **Play**.

## Scegliere il runtime

Con **VR** selezionato, **VR runtime** ne propone tre, ognuno con la sua riga:

| Opzione | Come la descrive l'app |
|---|---|
| **SteamVR** | **Any headset — recommended** (qualsiasi visore, consigliata), con l'etichetta **Experimental** |
| **Oculus VR** | **Native Meta/Oculus (Link) — lower latency** (percorso nativo Meta/Oculus via Link, latenza più bassa), con l'etichetta **Experimental** |
| **Choose in Steam** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** (apre la finestra di scelta di Steam) |

Questa scelta dice a Steam come avviare il gioco. Non decide del tutto quale percorso userà poi il gioco per disegnare: su un Quest, una sessione via cavo e una senza fili possono finire su percorsi diversi partendo dalla stessa opzione. Va bene così. Ci sono due versioni del pannello nel visore, una per ciascun percorso, e l'app passa la mano a quella che la tua sessione sta davvero usando. Da dentro al visore non le distingui, e non devi.

**Choose in Steam** è l'eccezione che conviene conoscere. Consegna la decisione alla finestra di avvio di Steam, che è l'unica strada verso la modalità OpenXR di AMS2, quella di cui hanno bisogno i programmi di compensazione per le pedane dinamiche. Siccome l'app non può sapere cosa hai cliccato in quella finestra, in quella modalità non prepara niente nel visore: niente pannello, niente tastiera a schermo, niente schermata di avvio della gara. Vuol dire anche che **Play** può restare fermo su **AMS2 didn't start in time.** (AMS2 non è partito in tempo) mentre la finestra di Steam aspetta una risposta che nessuno le ha dato. Rispondi alla finestra e l'app si aggancia lo stesso.

## Essere collegati e avere il pannello sono due cose diverse

**Connected** (collegato), nella schermata **Play**, vuol dire che l'app e il gioco si sono trovati. Non dice niente sul visore, quindi **Connected** con il visore vuoto non è una contraddizione.

Il pannello parte quando premi **Play**, non quando apri l'app. È una scelta voluta: aprire l'app prima di metterti il visore vorrebbe dire non trovare nessun visore, fallire una volta e restare senza niente per tutta la sessione. L'ordine che funziona è quello naturale: premi **Play**, poi mettiti il visore mentre AMS2 carica. L'app continua a cercare per circa due minuti.

Se anche così non compare mai, **Settings** → **Support** → **View log** dice il motivo a parole, invece di lasciarti indovinare fra cause che da dentro a un visore sembrano identiche: l'interruttore del pannello era spento, su questo PC non c'è SteamVR, il runtime è uno a cui non riesce ad agganciarsi, oppure ha preso il sopravvento il pannello disegnato dentro al gioco.

## Dimensione, distanza e il tasto che fa clic

Sotto l'interruttore del pannello, **Panel size** (la dimensione) e **Distance** (la distanza) sono indicate in metri con un **−** e un **+**. Partono da **2,8 m** di larghezza e **1,50 m** di distanza, e i pulsanti si spengono agli estremi: da 1,2 m a 5,0 m di larghezza, da 0,75 m a 4,00 m di distanza. Con il visore addosso puoi guardare il pannello che cambia mentre premi, perché queste due valgono subito e non al prossimo avvio. Muovono la versione SteamVR del pannello; su quello che il mod disegna dentro al gioco non sono ancora collegate.

**VR confirm key** (il tasto di conferma in VR) è il tasto che fa da clic, sia che tu stia mirando con lo sguardo sia con un controller. All'inizio è **M**. Premi **Change**, il pulsante diventa **Press a key…** e il primo tasto che premi prende il suo posto. Se ne scegli uno che usa anche Automobilista 2 — Invio, Spazio, Esc, Backspace — accanto compare un avviso: **{key} also confirms in AMS2. Pressing it will probably do something besides the click.** (quel tasto conferma anche in AMS2, quindi premendolo farai quasi certamente qualcos'altro oltre al clic). Non viene bloccato niente, ma da lì in poi una pressione fa due cose insieme, e ci si ritrova nelle Opzioni del gioco senza capire perché. Anche questo ha effetto al prossimo avvio del gioco.

## Quando il pannello compare e quando non compare

Non devi gestirlo tu. Si apre mentre sei nei menu del gioco e si ritira mentre guidi.

Quando sei in pista non compare mai, e non c'è niente che lo riporti indietro: né il tasto, né il controller. È una regola precisa, non una dimenticanza: uno schermo appeso davanti a te a 200 km/h non è una funzione.

C'è un caso intermedio. Una volta aperto un nostro weekend di gara — sei in garage, ai box, stai leggendo i tempi delle qualifiche — quelli sono menu del gioco, ma il pannello resta volutamente da parte, perché anche giocando su monitor l'app resta ridotta a icona per tutto quel tratto. Lì lo fai uscire e rientrare con **Insert**, e sul pannello SteamVR fa lo stesso il pulsante menu del controller. Consideralo l'Alt+Tab del visore: funziona nei menu, non scavalca mai la regola della pista, e restituisce il comando all'automatismo appena cambi contesto.

Dopo la gara il pannello torna da solo con il tuo risultato. Non devi richiamarlo.

Sparisce per sempre anche se chiudi l'app, perché quello che stai guardando è una copia dal vivo della finestra dell'app. Chiusa l'app non c'è più niente da copiare, quindi il pannello viene ritirato invece di restare appeso sopra al gioco come una fotografia congelata.

Essendo una copia di quella finestra, si porta dietro anche la barra in alto, e c'è un'etichetta lassù da leggere con attenzione. Sotto il tuo nome, nell'angolo, compare **REP** seguito da un numero di quattro cifre. **Quel numero è il tuo Rating, non i tuoi punti reputazione.** L'etichetta è nel posto sbagliato e verrà corretta; fino ad allora leggi quell'angolo come il tuo Rating. I punti reputazione sono il numero di due o tre cifre in **Market** (il mercato piloti), sotto **REPUTATION**.

## Puntare, cliccare, scrivere

Ci sono due modi di mirare, e non devi sceglierne uno. Muovi un controller e prende il comando il suo laser, con SteamVR che disegna raggio e puntino al posto tuo. Lascia stare i controller per un momento — cioè quello che succede con entrambe le mani sul volante — e la mira passa allo sguardo: un anello bianco segna dove stai guardando e si riempie nell'istante in cui il tasto di conferma viene registrato, così distingui un clic partito da uno che non è partito.

In entrambi i casi è il tasto di conferma a fare clic. Sul pannello SteamVR il grilletto da solo non basta, perché lì il focus dell'input ce l'ha il gioco; il tasto invece funziona su tutti e due, ed è il motivo per cui c'è un gesto solo da imparare.

Le schermate lunghe scorrono in due modi. La levetta del controller fa scorrere la lista che stai puntando, e contro il bordo destro dell'app stanno due frecce, che compaiono solo quando c'è qualcosa da scorrere e si spengono a ciascun estremo. I menu a tendina — per esempio i campi della data quando crei un pilota — si aprono dentro alla finestra con righe grandi, così si possono colpire con il laser.

Fai clic su un campo di testo e lungo il bordo inferiore si apre la **On-screen keyboard** (la tastiera a schermo): lettere, cifre, **⇧** per una maiuscola singola, **⌫**, più **space**, **clear** e **done**. Il campo in cui stai scrivendo è contornato di colore, perché con l'app in secondo piano non c'è nessun cursore lampeggiante a dirti dove finiscono le lettere. Non c'è la Ñ e non ci sono lettere accentate, ed è voluto: meno tasti vuol dire meno punti in cui sbagliare mira con lo sguardo. Usala per il nome del pilota, il nome della squadra, il nome di un profilo o la casella di ricerca delle livree.

## Avviare una gara con il visore addosso

L'ordine è sempre lo stesso, e conoscerlo è quello che ti evita di toccare qualcosa che non andava toccato.

Prima l'avviso ambra **Hands off for a few seconds** (mani lontane per qualche secondo): *stiamo per attraversare i menu di Automobilista 2 e scrivere la tua gara dentro a Custom Race. Mentre succede, il gioco non distingue i nostri clic dai tuoi: lasciaci qualche secondo.* In VR elenca tre cose invece di due: *non toccare mouse, tastiera o volante finché non vedi ALL SET sullo schermo*, *non fare nemmeno Alt+Tab a mano*, e quella che conta solo nel visore: *dentro al visore cerca di non tenere gli occhi fermi su un punto: Automobilista 2 fa scattare il puntatore dove guardi se resti immobile abbastanza a lungo, e quello vale come un clic su ciò che ci sta sotto.*

Quella schermata non blocca niente. Ha un conto alla rovescia sul suo stesso pulsante — **Continue · 5** — e si sblocca da sola, che tu lo prema o no. **Don't show this again** la toglie per sempre, e **Settings** → **App preferences** → **Pre-race reminder** la fa tornare.

Poi il pannello diventa opaco con **Setting up your race…** (stiamo preparando la tua gara), una rotellina, la riga *non cambiare le impostazioni che abbiamo configurato per questa gara* e l'elenco completo di quello che viene scritto: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR** e **TRACK**. Quello che il mod non sta forzando riporta **Not forced**, quello che hai deciso tu in **Settings** riporta **Your setup**. Su monitor la stessa schermata copre la finestra del gioco; nel visore quella copertura non ti arriva, quindi a coprire ci pensa il pannello.

Poi il verdetto, in una di tre forme:

- **ALL SET** — *la gara è configurata. Una parte non si vedrà qui finché la gara non carica, quindi non preoccuparti se qualcosa sembra sbagliato: lascia stare e premi Start.*
- **CHECK THE SETUP** — *non siamo riusciti ad applicare tutto. Controlla questo prima di premere Start:*, seguito dai gruppi che non sono andati a segno. **CAR** o **TRACK** in quella riga vuol dire che la gara in preparazione non è quella che dice il tuo calendario, e conviene tornare indietro.
- **SHARED MEMORY OFF** — *questa gara NON verrà conteggiata: il mod non può vederla partire né finire.*, con sotto la soluzione: *AMS2 > Options > System > Shared Memory = "Project CARS 2", poi riavvia il gioco*. Questo batte gli altri due, perché rende inutile tutta la gara.

Qualche secondo dopo il pannello si sposta da solo e ti lascia davanti ad Automobilista 2, con **Race launched** — *guida in Automobilista 2. Questo pannello ora si sposta e torna da solo con il tuo risultato quando la gara viene registrata.* — poi **Waiting for the race to finish…** e un pulsante **Back** se cambi idea prima di guidare. Premi **Back** e il pannello torna a decidere da sé.

Se la preparazione non arriva mai a conferma — tentativo interrotto, oppure gioco che non ha mai risposto — il pannello si sposta comunque dopo una quarantina di secondi, invece di restare piantato sopra al pulsante **Start** dove non lo raggiungeresti mai.

## Perché l'app smette di venire in primo piano

**Auto-switch focus** (il cambio automatico di finestra) di solito porta avanti Automobilista 2 quando parte una gara e riporta avanti l'app quando finisce. Con il pannello nel visore acceso viene volutamente disattivato: togliere il focus al gioco in VR può bloccarne il caricamento, e comunque il pannello ce l'hai davanti, quindi non c'è niente su cui passare. Il pannello sostituisce lo scambio.

Quindi, se sei in VR, il pannello è acceso e ti ritrovi a fare Alt+Tab sul desktop, la soluzione è scegliere una delle due strade:

- Usa il pannello. **Insert** lo apre e lo nasconde nei menu, e torna da solo con il tuo risultato. Del desktop non dovresti avere bisogno.
- Oppure metti **VR overlay panel** su **Off**. Con quello spento, un avvio in VR si comporta esattamente come uno su monitor: l'app viene avanti quando il gioco arriva al suo menu, nella modalità finestra che avevi lasciato, e si sposta quando parte una gara. Serve che **Settings** → **App preferences** → **Auto-switch focus** sia su **Automatic**, che è come parte.

Sono i due unici stati possibili. Non esiste una combinazione in cui il pannello è acceso e anche la finestra sul desktop gioca a rimpiattino.

## Avviare il gioco in VR senza l'app

Non per una carriera. Il file con cui il mod entra nel gioco sta nella cartella di gioco solo mentre l'app è aperta, e Automobilista 2 lo legge quando parte: avviare il gioco da Steam, da un collegamento o dalla cartella ti dà AMS2 puro in VR, senza carriera, senza le tue griglie, senza nessun risultato registrato. Non c'è nessuna impostazione che lo cambi e non c'è modo di agganciarsi dopo.

Quello che puoi scegliere è come parte. **Choose in Steam** ti consegna la finestra di avvio di Steam, così scegli tu il punto d'ingresso mentre l'app mette comunque prima il suo file al suo posto e si aggancia dopo. È la strada supportata per arrivare alla modalità OpenXR di AMS2.

## Se qualcosa non torna

- **«L'app dice Connected ma nel visore non si vede niente»** - **Connected** riguarda l'app e il gioco che si sono trovati; sul pannello non dice nulla. Premi **Play** e mettiti il visore mentre AMS2 carica, dato che il pannello sale insieme al gioco e continua a cercare per circa due minuti. Se non compare mai, **Settings** → **Support** → **View log** dice il motivo.
- **«Ho acceso VR overlay panel e il gioco è partito lo stesso su monitor»** - quell'interruttore non avvia niente. Deve essere **Game launch mode** a stare su **VR**.
- **«Ho acceso il pannello a gioco già avviato e non è successo niente»** - viene letto all'avvio. Vale anche per **VR confirm key**. Riavvia da **Play**.
- **«Ho scelto Oculus VR ma sembra passare da SteamVR»** - l'opzione dice a Steam come avviare il gioco; il percorso su cui poi disegna dipende anche da come è collegato il visore. Sono coperti tutti e due, quindi il pannello funziona in ogni caso.
- **«Il pannello è sparito e Insert non fa niente»** - se sei in pista, è la regola e non la scavalca nessuno. Nei menu di un weekend di gara ancora aperto, premi di nuovo **Insert** o il pulsante menu del controller; se non funziona nessuno dei due, per questo avvio l'interruttore del pannello era spento.
- **«Panel size e Distance non fanno niente»** - muovono il pannello SteamVR. Su quello che il mod disegna dentro al gioco non sono ancora collegate.
- **«Il pannello mostra un'immagine ferma e i clic arrivano con un passo di ritardo»** - è l'immagine rimasta indietro, non il puntatore che si comporta male. Controlla che l'app sia ancora aperta e non ridotta a icona, poi riavvia da **Play**; se si ripete, segnalalo allegando il log.
- **«Faccio clic su un campo di testo e non compare nessuna tastiera»** - la tastiera a schermo è attiva solo per gli avvii **SteamVR** e **Oculus VR**, non per **Choose in Steam**. Controlla quale è selezionato nella schermata **Play**.
- **«Premendo il mio tasto di conferma si apre qualcosa in AMS2»** - hai scelto un tasto che usa anche il gioco, e l'avviso sotto te lo dice per nome. Premi **Change**, scegli una lettera e riavvia.
- **«Clicco le cose per sbaglio solo guardandole»** - quello è il puntatore a sguardo di Automobilista 2, non il nostro: tieni gli occhi fermi su uno dei suoi pulsanti abbastanza a lungo e scatta. È il motivo per cui l'avviso «mani lontane» ti dice di continuare a muovere lo sguardo mentre la gara viene scritta.
- **«Sono bloccato sulla schermata delle mani lontane»** - è un conto alla rovescia, non un cancello. Si sblocca da sola dopo qualche secondo e **Continue** la salta. Se invece quello su cui sei bloccato dice **Setting up your race…**, è la schermata successiva e si chiude con un verdetto; se la preparazione non conferma mai, dopo una quarantina di secondi il pannello si sposta comunque e ti lascia davanti al gioco.
- **«Il pannello mi avvisa che Shared Memory è disattivata»** - la gara non verrà conteggiata per niente. Sistemala prima di premere Start: **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, poi riavvia il gioco.
- **«In VR l'app non viene mai in primo piano e continuo a fare Alt+Tab»** - è voluto, finché il pannello nel visore è acceso. Usa il pannello, oppure metti **VR overlay panel** su **Off** per riavere il comportamento su monitor.
- **«Ho avviato da Steam in VR e l'app non si è mai collegata»** - deve essere l'app ad avviare il gioco. Usa **Play**, e **Choose in Steam** se ti serve scegliere tu il punto d'ingresso.
- **«L'angolo del pannello dice REP e quel numero sembra il mio rating»** - è il tuo Rating. L'etichetta è sbagliata e verrà corretta. I punti reputazione stanno in **Market**, sotto **REPUTATION**.

## Vedi anche

- [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)
- [Navigare senza mouse](IT-Navigating-Without-A-Mouse)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Settings](IT-Settings)
- [La tua prima gara, dall'inizio alla fine](IT-Your-First-Race-Start-To-Finish)
- [Glossario](IT-Glossary)
- [Risoluzione dei problemi](IT-Troubleshooting)

---

[English](Playing-In-VR) · [Español](ES-Playing-In-VR) · [Português](PT-Playing-In-VR) · **Italiano** · [Deutsch](DE-Playing-In-VR) · [Français](FR-Playing-In-VR) · [Русский](RU-Playing-In-VR) · [한국어](KO-Playing-In-VR)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
