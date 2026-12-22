# Giocare in VR

La stessa carriera, vissuta da dentro al visore: l'app viene disegnata come un pannello sospeso davanti a te, ci fai clic guardandola o puntandola, e si toglie di mezzo quando guidi.

## L'interruttore che ti porta in VR non è quello che si chiama VR overlay panel

Sono due cose che si confondono di continuo, quindi partiamo da qui.

**Modalità di avvio** è quello che ti porta in VR. Mettilo su **VR** e **Gioca** avvia Automobilista 2 in realtà virtuale. Se resta su **Schermo**, il gioco si apre sul monitor, qualunque altra cosa tu cambi.

**Pannello overlay VR** decide una cosa sola: se l'app viene disegnata nel visore. Spegnilo e il gioco continua a girare in VR esattamente come prima; l'app resta sul monitor e tu sollevi il visore per usarla. La carriera, le griglie e i risultati sono identici nei due casi. L'interruttore si descrive da sé: *mostra un pannello sospeso con l'app dentro al visore quando giochi in VR, con un puntatore per farci clic. Funziona allo stesso modo su SteamVR e su Oculus. Si apre nei menu e si ritira mentre guidi. Ha effetto al prossimo avvio del gioco.*

Stanno tutti e due nella schermata **Gioca**, sotto al pulsante. La riga si chiama **Modalità di avvio** e offre **Schermo** e **VR**; premendo **VR** si apre sotto un blocco con il runtime, l'interruttore del pannello, la sua dimensione, la sua distanza e il suo tasto di conferma. Anche in **Impostazioni** → **Preferenze app** c'è una riga **Modalità di avvio**, ma lì sono quattro pulsanti in fila — **Schermo**, **SteamVR**, **Oculus VR**, **Scegli in Steam** — e del pannello non si parla. Il pannello e le sue regolazioni esistono solo accanto a **Gioca**.

## Scegliere il runtime

Con **VR** selezionato, **Runtime VR** ne propone tre, ognuno con la sua riga:

| Opzione | Come la descrive l'app |
|---|---|
| **SteamVR** | **Any headset — recommended** (qualsiasi visore, consigliata), con l'etichetta **Sperimentale** |
| **Oculus VR** | **Meta/Oculus nativo (Link) — meno latenza**, con l'etichetta **Sperimentale** |
| **Scegli in Steam** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** (apre la finestra di scelta di Steam) |

Se giochi tramite OpenComposite (con VDXR di Virtual Desktop, PimaxXR, WMR o l'OpenXR di Meta), il mod lo rileva da solo: scegli **SteamVR** o **Oculus VR** come al solito, il gioco parte direttamente in OpenComposite, e il pannello è nel tuo visore.

Questa scelta dice a Steam come avviare il gioco. Non decide del tutto quale percorso userà poi il gioco per disegnare: su un Quest, una sessione via cavo e una senza fili possono finire su percorsi diversi partendo dalla stessa opzione. Va bene così. Ci sono due versioni del pannello nel visore, una per ciascun percorso, e l'app passa la mano a quella che la tua sessione sta davvero usando. Da dentro al visore non le distingui, e non devi.

**Scegli in Steam** è l'eccezione che conviene conoscere. Consegna la decisione alla finestra di avvio di Steam, che è l'unica strada verso la modalità OpenXR di AMS2, quella di cui hanno bisogno i programmi di compensazione per le pedane dinamiche. Siccome l'app non può sapere cosa hai cliccato in quella finestra, in quella modalità non prepara niente nel visore: niente pannello, niente tastiera a schermo, niente schermata di avvio della gara. Vuol dire anche che **Gioca** può restare fermo su **AMS2 non si è avviato in tempo.** mentre la finestra di Steam aspetta una risposta che nessuno le ha dato. Rispondi alla finestra e l'app si aggancia lo stesso.

## Essere collegati e avere il pannello sono due cose diverse

**Connesso**, nella schermata **Gioca**, vuol dire che l'app e il gioco si sono trovati. Non dice niente sul visore, quindi **Connesso** con il visore vuoto non è una contraddizione.

Il pannello parte quando premi **Gioca**, non quando apri l'app. È una scelta voluta: aprire l'app prima di metterti il visore vorrebbe dire non trovare nessun visore, fallire una volta e restare senza niente per tutta la sessione. L'ordine che funziona è quello naturale: premi **Gioca**, poi mettiti il visore mentre AMS2 carica. L'app continua a cercare per circa due minuti.

Se anche così non compare mai, **Impostazioni** → **Supporto** → **Vedi registro** dice il motivo a parole, invece di lasciarti indovinare fra cause che da dentro a un visore sembrano identiche: l'interruttore del pannello era spento, su questo PC non c'è SteamVR, il runtime è uno a cui non riesce ad agganciarsi, oppure ha preso il sopravvento il pannello disegnato dentro al gioco.

## Dimensione, distanza e il tasto che fa clic

Sotto l'interruttore del pannello, **Dimensione pannello** e **Distanza** sono indicate in metri con un **−** e un **+**. Partono da **2,8 m** di larghezza e **1,50 m** di distanza, e i pulsanti si spengono agli estremi: da 1,2 m a 5,0 m di larghezza, da 0,75 m a 4,00 m di distanza. Con il visore addosso puoi guardare il pannello che cambia mentre premi, perché queste due valgono subito e non al prossimo avvio. Muovono la versione SteamVR del pannello; su quello che il mod disegna dentro al gioco non sono ancora collegate.

**Tasto di conferma VR** è il tasto che fa da clic, sia che tu stia mirando con lo sguardo sia con un controller. All'inizio è **M**. Puoi confermare anche con un pulsante del volante, della button box o del pad, che funziona accanto al tasto. Premi **Cambia**, il pulsante diventa **Premi un tasto…** e il primo tasto che premi prende il suo posto. Se ne scegli uno che usa anche Automobilista 2 — Invio, Spazio, Esc, Backspace — accanto compare un avviso: **{key} conferma anche in AMS2. Premerlo probabilmente farà qualcosa oltre al clic.** Non viene bloccato niente, ma da lì in poi una pressione fa due cose insieme, e ci si ritrova nelle Opzioni del gioco senza capire perché. Anche questo ha effetto al prossimo avvio del gioco.

## Quando il pannello compare e quando non compare

Non devi gestirlo tu. Si apre mentre sei nei menu del gioco e si ritira mentre guidi.

Quando sei in pista non compare mai, e non c'è niente che lo riporti indietro: né il tasto, né il controller. È una regola precisa, non una dimenticanza: uno schermo appeso davanti a te a 200 km/h non è una funzione.

C'è un caso intermedio. Una volta aperto un nostro weekend di gara — sei in garage, ai box, stai leggendo i tempi delle qualifiche — quelli sono menu del gioco, ma il pannello resta volutamente da parte, perché anche giocando su monitor l'app resta ridotta a icona per tutto quel tratto. Lì lo fai uscire e rientrare con **Insert**, e sul pannello SteamVR fa lo stesso il pulsante menu del controller. Consideralo l'Alt+Tab del visore: funziona nei menu, non scavalca mai la regola della pista, e restituisce il comando all'automatismo appena cambi contesto.

Dopo la gara il pannello torna da solo con il tuo risultato. Non devi richiamarlo.

Sparisce per sempre anche se chiudi l'app, perché quello che stai guardando è una copia dal vivo della finestra dell'app. Chiusa l'app non c'è più niente da copiare, quindi il pannello viene ritirato invece di restare appeso sopra al gioco come una fotografia congelata.

Essendo una copia di quella finestra, si porta dietro anche la barra in alto. Sotto il tuo nome, nell'angolo, compare **RATING** con un numero di quattro cifre, che è il tuo Rating. I punti reputazione sono un numero a parte, mostrato come **REP** su **Risultati**.

## Puntare, cliccare, scrivere

Ci sono due modi di mirare, e non devi sceglierne uno. Muovi un controller e prende il comando il suo laser, con SteamVR che disegna raggio e puntino al posto tuo. Lascia stare i controller per un momento — cioè quello che succede con entrambe le mani sul volante — e la mira passa allo sguardo: un anello bianco segna dove stai guardando e si riempie nell'istante in cui il tasto di conferma viene registrato, così distingui un clic partito da uno che non è partito.

In entrambi i casi è il tasto di conferma a fare clic. Sul pannello SteamVR il grilletto da solo non basta, perché lì il focus dell'input ce l'ha il gioco; il tasto invece funziona su tutti e due, ed è il motivo per cui c'è un gesto solo da imparare.

Le schermate lunghe scorrono in tre modi. La levetta del controller fa scorrere la lista che stai puntando; la barra di scorrimento stessa si può afferrare — puntala, tieni premuto il clic e muovi; e contro il bordo destro dell'app stanno due frecce, che compaiono solo quando c'è qualcosa da scorrere e si spengono a ciascun estremo. In modalità sguardo puoi scorrere guardandone una. I menu a tendina — per esempio i campi della data quando crei un pilota — si aprono dentro alla finestra con righe grandi, così si possono colpire con il laser.

Fai clic su un campo di testo e lungo il bordo inferiore si apre la **Tastiera a schermo**: lettere, cifre, **⇧** per una maiuscola singola, **⌫**, più **spazio**, **cancella** e **fatto**. Il campo in cui stai scrivendo è contornato di colore, perché con l'app in secondo piano non c'è nessun cursore lampeggiante a dirti dove finiscono le lettere. Non c'è la Ñ e non ci sono lettere accentate, ed è voluto: meno tasti vuol dire meno punti in cui sbagliare mira con lo sguardo. Usala per il nome del pilota, il nome della squadra, il nome di un profilo o la casella di ricerca delle livree.

## Avviare una gara con il visore addosso

L'ordine è sempre lo stesso, e conoscerlo è quello che ti evita di toccare qualcosa che non andava toccato.

Prima l'avviso ambra **Mani via per qualche secondo**: *stiamo per attraversare i menu di Automobilista 2 e scrivere la tua gara dentro a Custom Race. Mentre succede, il gioco non distingue i nostri clic dai tuoi: lasciaci qualche secondo.* In VR elenca tre cose invece di due: *non toccare mouse, tastiera o volante finché non vedi ALL SET sullo schermo*, *non fare nemmeno Alt+Tab a mano*, e quella che conta solo nel visore: *dentro al visore cerca di non tenere gli occhi fermi su un punto: Automobilista 2 fa scattare il puntatore dove guardi se resti immobile abbastanza a lungo, e quello vale come un clic su ciò che ci sta sotto.*

Quella schermata non blocca niente. Ha un conto alla rovescia sul suo stesso pulsante — **Continue · 5** — e si sblocca da sola, che tu lo prema o no. **Non mostrarlo più** la toglie per sempre, e **Impostazioni** → **Preferenze app** → **Avviso pre-gara** la fa tornare.

Poi il pannello diventa opaco con **Preparazione della gara…** (stiamo preparando la tua gara), una rotellina, la riga *non cambiare le impostazioni che abbiamo configurato per questa gara* e l'elenco completo di quello che viene scritto: **GARA**, **RIVALI**, **DIFFICOLTÀ IA**, **METEO**, **ORA DI INIZIO**, **INIZIA**, **REGOLE BOX**, **PROVE / QUALI**, **AUTO** e **CIRCUITO**. Quello che il mod non sta forzando riporta **Non forzato**, quello che hai deciso tu in **Impostazioni** riporta **La tua configurazione**. Su monitor la stessa schermata copre la finestra del gioco; nel visore quella copertura non ti arriva, quindi a coprire ci pensa il pannello.

Poi il verdetto, in una di tre forme:

- **TUTTO PRONTO** — *la gara è configurata. Una parte non si vedrà qui finché la gara non carica, quindi non preoccuparti se qualcosa sembra sbagliato: lascia stare e premi Start.*
- **CONTROLLA IL SETUP** — *non siamo riusciti ad applicare tutto. Controlla questo prima di premere Start:*, seguito dai gruppi che non sono andati a segno. **AUTO** o **CIRCUITO** in quella riga vuol dire che la gara in preparazione non è quella che dice il tuo calendario, e conviene tornare indietro.
- **SHARED MEMORY DISATTIVATA** — *questa gara NON verrà conteggiata: il mod non può vederla partire né finire.*, con sotto la soluzione: *AMS2 > Options > System > Shared Memory = "Project CARS 2", poi riavvia il gioco*. Questo batte gli altri due, perché rende inutile tutta la gara.

Qualche secondo dopo il pannello si sposta da solo e ti lascia davanti ad Automobilista 2, con **Gara avviata** — *guida in Automobilista 2. Questo pannello ora si sposta e torna da solo con il tuo risultato quando la gara viene registrata.* — poi **In attesa che la gara finisca…** e un pulsante **Indietro** se cambi idea prima di guidare. Premi **Indietro** e il pannello torna a decidere da sé.

Se la preparazione non arriva mai a conferma — tentativo interrotto, oppure gioco che non ha mai risposto — il pannello si sposta comunque dopo una quarantina di secondi, invece di restare piantato sopra al pulsante **Inizia** dove non lo raggiungeresti mai.

## Perché l'app smette di venire in primo piano

**Focus automatico** di solito porta avanti Automobilista 2 quando parte una gara e riporta avanti l'app quando finisce. Con il pannello nel visore acceso viene volutamente disattivato: togliere il focus al gioco in VR può bloccarne il caricamento, e comunque il pannello ce l'hai davanti, quindi non c'è niente su cui passare. Il pannello sostituisce lo scambio.

Quindi, se sei in VR, il pannello è acceso e ti ritrovi a fare Alt+Tab sul desktop, la soluzione è scegliere una delle due strade:

- Usa il pannello. **Insert** lo apre e lo nasconde nei menu, e torna da solo con il tuo risultato. Del desktop non dovresti avere bisogno.
- Oppure metti **Pannello overlay VR** su **No**. Con quello spento, un avvio in VR si comporta esattamente come uno su monitor: l'app viene avanti quando il gioco arriva al suo menu, nella modalità finestra che avevi lasciato, e si sposta quando parte una gara. Serve che **Impostazioni** → **Preferenze app** → **Focus automatico** sia su **Automatico**, che è come parte.

Sono i due unici stati possibili. Non esiste una combinazione in cui il pannello è acceso e anche la finestra sul desktop gioca a rimpiattino.

## Avviare il gioco in VR senza l'app

Non per una carriera. Il file con cui il mod entra nel gioco sta nella cartella di gioco solo mentre l'app è aperta, e Automobilista 2 lo legge quando parte: avviare il gioco da Steam, da un collegamento o dalla cartella ti dà AMS2 puro in VR, senza carriera, senza le tue griglie, senza nessun risultato registrato. Non c'è nessuna impostazione che lo cambi e non c'è modo di agganciarsi dopo.

Quello che puoi scegliere è come parte. **Scegli in Steam** ti consegna la finestra di avvio di Steam, così scegli tu il punto d'ingresso mentre l'app mette comunque prima il suo file al suo posto e si aggancia dopo. È la strada supportata per arrivare alla modalità OpenXR di AMS2.

## Se qualcosa non torna

- **«L'app dice Connected ma nel visore non si vede niente»** - **Connesso** riguarda l'app e il gioco che si sono trovati; sul pannello non dice nulla. Premi **Gioca** e mettiti il visore mentre AMS2 carica, dato che il pannello sale insieme al gioco e continua a cercare per circa due minuti. Se non compare mai, **Impostazioni** → **Supporto** → **Vedi registro** dice il motivo.
- **«Ho acceso VR overlay panel e il gioco è partito lo stesso su monitor»** - quell'interruttore non avvia niente. Deve essere **Modalità di avvio** a stare su **VR**.
- **«Ho acceso il pannello a gioco già avviato e non è successo niente»** - viene letto all'avvio. Vale anche per **Tasto di conferma VR**. Riavvia da **Gioca**.
- **«Ho scelto Oculus VR ma sembra passare da SteamVR»** - l'opzione dice a Steam come avviare il gioco; il percorso su cui poi disegna dipende anche da come è collegato il visore. Sono coperti tutti e due, quindi il pannello funziona in ogni caso.
- **«Il pannello è sparito e Insert non fa niente»** - se sei in pista, è la regola e non la scavalca nessuno. Nei menu di un weekend di gara ancora aperto, premi di nuovo **Insert** o il pulsante menu del controller; se non funziona nessuno dei due, per questo avvio l'interruttore del pannello era spento.
- **«Panel size e Distance non fanno niente»** - muovono il pannello SteamVR. Su quello che il mod disegna dentro al gioco non sono ancora collegate.
- **«Il pannello mostra un'immagine ferma e i clic arrivano con un passo di ritardo»** - è l'immagine rimasta indietro, non il puntatore che si comporta male. Controlla che l'app sia ancora aperta e non ridotta a icona, poi riavvia da **Gioca**; se si ripete, segnalalo allegando il log.
- **«Faccio clic su un campo di testo e non compare nessuna tastiera»** - la tastiera a schermo è attiva solo per gli avvii **SteamVR** e **Oculus VR**, non per **Scegli in Steam**. Controlla quale è selezionato nella schermata **Gioca**.
- **«Premendo il mio tasto di conferma si apre qualcosa in AMS2»** - hai scelto un tasto che usa anche il gioco, e l'avviso sotto te lo dice per nome. Premi **Cambia**, scegli una lettera e riavvia.
- **«Clicco le cose per sbaglio solo guardandole»** - quello è il puntatore a sguardo di Automobilista 2. **Sguardo-clic in AMS2**, accanto alle impostazioni VR, decide se lo fa: è disattivato di default e viene applicato quando parte il gioco.
- **«Sono bloccato sulla schermata delle mani lontane»** - è un conto alla rovescia, non un cancello. Si sblocca da sola dopo qualche secondo e **Continua** la salta. Se invece quello su cui sei bloccato dice **Preparazione della gara…**, è la schermata successiva e si chiude con un verdetto; se la preparazione non conferma mai, dopo una quarantina di secondi il pannello si sposta comunque e ti lascia davanti al gioco.
- **«Il pannello mi avvisa che Shared Memory è disattivata»** - la gara non verrà conteggiata per niente. Sistemala prima di premere Start: **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, poi riavvia il gioco.
- **«In VR l'app non viene mai in primo piano e continuo a fare Alt+Tab»** - è voluto, finché il pannello nel visore è acceso. Usa il pannello, oppure metti **Pannello overlay VR** su **No** per riavere il comportamento su monitor.
- **«Ho avviato da Steam in VR e l'app non si è mai collegata»** - deve essere l'app ad avviare il gioco. Usa **Gioca**, e **Scegli in Steam** se ti serve scegliere tu il punto d'ingresso.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
