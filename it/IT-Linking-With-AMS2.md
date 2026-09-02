# Agganciarsi ad AMS2

Zero to Apex gira dentro Automobilista 2. Finché i due non sono agganciati hai davanti la schermata **Play** e nient'altro: niente schede, niente carriera. Il collegamento lo crea l'app stessa, ogni volta, dal pulsante **Play**.

## Il gioco deve avviarlo l'app

Premi **Play** e il pulsante racconta ogni passo mentre avviene: **Launching AMS2…**, **Waiting for AMS2…**, **Linking with AMS2…**, **Connecting…**. Dietro quelle parole l'app mette il proprio file nella cartella di Automobilista 2, avvia il gioco tramite Steam, aspetta che il gioco compaia e poi resta in dialogo con lui per tutto il tempo in cui giochi.

L'ordine è tutto, e l'app lo dice da sé quando le tocca riavviare il gioco al posto tuo: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** — AMS2 è già aperto, Windows legge quel file solo all'avvio del gioco, quindi il gioco va riavviato, e qualsiasi gara in corso andrà persa. A un gioco già in esecuzione non ci si può agganciare dopo. Non esiste una seconda via d'ingresso.

Sotto il pulsante, **Game launch mode** decide come viene avviato il gioco: **Flat**, schermo piatto, o **VR**. Scegliendo **VR** si apre sotto l'elenco dei runtime — **SteamVR**, **Oculus VR**, **Choose in Steam** — insieme alle impostazioni del pannello nel visore.

## Avviare AMS2 da soli non aggancia niente, e non c'è nessuna impostazione per farlo

Quel file è `dinput8.dll`, e va accanto all'eseguibile del gioco. L'app ce lo copia quando premi **Play** e lo ritira quando chiudi l'app; se l'app è stata terminata invece che chiusa, la copia rimasta viene ripulita alla successiva apertura. Senza quel file, avviare Automobilista 2 da Steam, da un collegamento sul desktop o dalla cartella di gioco ti dà AMS2 e basta: niente carriera, niente griglie tue, nessun risultato registrato. Nessuna impostazione cambia questo. Passa sempre da **Play**.

Di quella gestione dei file vale la pena conoscere due effetti collaterali. Se avevi già un `dinput8.dll` tuo da un altro mod, il tuo viene spostato di lato prima che entri il nostro e rimesso a posto quando il nostro esce, così i due non si sovrascrivono mai. E siccome Windows non lascia cancellare all'app un file che il gioco tiene ancora aperto, chiudere l'app con AMS2 ancora in esecuzione fa aspettare l'app che il gioco esca. Quell'attesa scade dopo una trentina di secondi. Se il gioco sopravvive all'attesa, il file resta dov'è fino alla successiva apertura dell'app — e in quella finestra, avviare AMS2 per conto tuo carica davvero il mod, senza però nessuna app con cui parlare.

C'è un caso in cui l'app si aggancia di proposito a un gioco che non ha avviato lei. Chiudi l'app lasciando AMS2 in esecuzione: il mod è ancora caricato dentro il gioco, e riaprendo l'app si riaggancia direttamente. È l'unica cosa che intende la riga sotto il pulsante quando dice **Start AMS2 or press Play to link up.** Da spento, con la cartella di gioco pulita, avviare AMS2 da solo non aggancia niente.

## Che cosa vuol dire ogni stato nella schermata Play

| Che cosa dice la schermata | Che cosa sta succedendo | Che cosa fare |
|---|---|---|
| **Play** | In questa sessione non è ancora agganciato niente. | Scegli uno slot carriera, poi premilo. |
| **Launching AMS2…** → **Waiting for AMS2…** → **Linking with AMS2…** → **Connecting…** | La sequenza normale. | Aspetta. Al primo avvio il pulsante resta grigio finché non finisce. |
| **Reconnect** | Eri agganciato e il collegamento è caduto. | Premilo. Se il gioco non c'è più, viene riavviato. |
| **AMS2 has closed. Press Reconnect to launch it again.** | Il processo del gioco non c'è più. | Premi **Reconnect**. |
| **AMS2 is running but not linked to the app.** | Il gioco è vivo ma non ha ancora risposto. | Leggi il paragrafo seguente prima di premere qualcosa. |
| **AMS2 didn't start in time.** | Il gioco non è comparso entro il tempo di attesa. | Vedi più sotto. Non è definitivo. |

Lo stato **not linked** merita attenzione, perché compare anche durante avvii perfettamente normali. L'app decide che il gioco non è agganciato una decina di secondi dopo che il processo è comparso senza rispondere, e Automobilista 2 ci mette molto più di così ad arrivare al menu principale. Vederlo mentre il gioco è ancora sulle schermate di caricamento non significa niente. Lascia stare: nel momento in cui il gioco risponde, la schermata passa all'app da sola. Consideralo reale solo se AMS2 è fermo da un po' sul suo menu principale.

Quel messaggio finisce ancora con *Press Link to attach*. Un pulsante Link non esiste più; quello lì sotto dice **Restart AMS2**, e premerlo è di proposito una faccenda in due tempi. La prima pressione si limita a spiegarsi — **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** — e diventa **Yes, close and restart**. Non si chiude niente finché non premi quel secondo pulsante.

## "AMS2 didn't start in time"

L'app dà al gioco circa due minuti per comparire prima di dire questo. Vuol dire che il gioco non è mai comparso, quindi non c'entrano i file del mod: un software di sicurezza che li blocca ferma l'app prima, su **Launching AMS2…**, e al gioco non viene proprio chiesto di partire. Le cause abituali stanno tutte dalla parte di Steam:

- Steam sta aggiornando il gioco, o sta compilando gli shader. Il primo avvio dopo una patch di AMS2 è quello lento.
- La modalità di avvio è su **Choose in Steam**, quindi Steam ha aperto il proprio selettore di avvio e sta aspettando una risposta da te. L'app non può rispondere al posto tuo.
- L'avvio è stato annullato o scartato dentro Steam mentre l'app continuava a contare.
- Il gioco è su un disco lento e stava partendo da freddo.

Il messaggio non chiude il tentativo. L'app continua ad ascoltare anche dopo averlo mostrato, quindi se AMS2 sta ancora caricando non fare niente: quando finalmente risponde, l'app si apre da sola.

Non premere di nuovo **Play** per farla sbrigare. Con AMS2 già in esecuzione, **Play** chiude il gioco e lo riavvia, e qui lo fa senza chiedere, perché la conferma esiste solo nello stato **not linked**. Butteresti via il caricamento che hai già pagato.

## Quando il collegamento è bloccato, non solo lento

Due cose fermano un avvio prima che il gioco si apra, e non si somigliano per niente.

La prima non ha nessun messaggio. L'app deve mettere `dinput8.dll` nella cartella di gioco prima di avviare qualsiasi cosa, e se quel passo fallisce il pulsante resta su **Launching AMS2…** e Steam non viene mai chiamato. Sullo schermo non cambia nient'altro, quindi il sintomo è un pulsante che dice **Launching AMS2…** da un minuto senza nessuna finestra di Steam. La causa più frequente è un software di sicurezza che ha messo quel file in quarantena: riavvia l'app, poi controlla in Sicurezza di Windows, sotto Protezione da virus e minacce, nella cronologia di protezione, se c'è qualcosa di nostro in quarantena; se c'è, reinstalla dalla release ufficiale e segnala il file al tuo fornitore di sicurezza come falso positivo. L'altra causa è AMS2 che si rifiuta di chiudersi dopo che hai confermato un riavvio, perché l'app non può sovrascrivere un file che il gioco tiene aperto: aspetta una quindicina di secondi che il gioco se ne vada, poi si ferma lì. Chiudi il gioco da Windows e premi di nuovo **Play**. In entrambi i casi l'errore viene scritto nel registro di supporto.

La seconda è un pannello. **AMS2 version not supported** è il controllo di compatibilità: sostituisce del tutto gli slot carriera e il pulsante, e ferma l'avvio prima che il gioco venga toccato — *Running on an unvalidated build can crash the game.*, girare su una build non validata può far crashare il gioco. Nomina la tua versione e quelle contro cui questa build è stata validata, e offre **Check for a mod update** — di solito la risposta giusta, visto che a una patch di AMS2 segue normalmente un aggiornamento del mod — oppure **Continue anyway (at your own risk)**, che avvia lo stesso.

Se corri quel rischio e la build si rivela una che il mod non conosce, entri nell'app con tutto leggibile e niente lanciabile. Il pannello **Session** su **Hub** lo dice per esteso: **Safe mode: this AMS2 build is not supported; game actions are disabled.** Nella schermata Play non compare mai, perché a quel punto sei già dentro l'app.

## Una volta agganciato

In alto compaiono le schede, il tuo saldo e il tuo nome. Il pannello **Session** su **Hub** mostra la targhetta **Connected** e la riga **AMS2 is running and attached. Switch to the game window to drive.** — AMS2 è in esecuzione e agganciato, passa alla finestra del gioco per guidare.

Quando AMS2 arriva al suo menu principale, l'app si porta in primo piano, nella modalità di finestra in cui l'avevi lasciata. È **Auto-switch focus**, sotto **App preferences** in **Settings**, impostato su **Automatic**; mettilo su **Manual** e le finestre le gestisci tu. In VR, con il pannello nel visore attivo, l'app di proposito non ruba il fuoco, perché togliere il fuoco al gioco lì può bloccarne il caricamento.

Una cosa in quella barra in alto ha l'etichetta sbagliata. Sotto il tuo nome c'è **REP** seguito da un numero di quattro cifre. Quel numero è il tuo **Rating**, non i tuoi punti reputazione: è la stessa cifra che mostra il pannello **Rating** su **Hub**, e puoi metterle affiancate per verificarlo. L'etichetta è nel posto sbagliato e verrà corretta; finché non lo sarà, leggi quell'angolo come il tuo Rating. I punti reputazione sono il numero a due o tre cifre in **Market**, sotto **REPUTATION**.

Una volta agganciato possono comparire in alto due avvisi, e riguardano entrambi il collegamento, non la carriera. **Shared Memory disabled in AMS2** vuol dire che il mod non può proprio leggere i tuoi risultati, e porta con sé la soluzione esatta. **The grids on track are out of date** vuol dire che dei piloti hanno cambiato sedile da quando il gioco è partito; siccome AMS2 legge le griglie solo all'avvio, l'avviso offre **Restart AMS2 now**, che chiude e riavvia il gioco per te, e **Dismiss** se preferisci correre con le formazioni vecchie.

Chiudendo l'app mentre il gioco è aperto ti viene chiesto **Close AMS2 too?**, chiudo anche AMS2, con **Close both**, **App only** e **Cancel**.

## Se qualcosa sembra sbagliato

- **"Dice che AMS2 è in esecuzione ma non agganciato, e il gioco è ancora sulla schermata di caricamento"** - è l'app che non ha ancora sentito il gioco. Aspetta che AMS2 sia davvero al suo menu principale prima di crederci, e nel frattempo non premere **Restart AMS2**.
- **"Mi ha detto di premere Link e un pulsante Link non c'è"** - la frase è vecchia. Il pulsante sotto quella riga è **Restart AMS2**, e chiede conferma prima di chiudere qualsiasi cosa.
- **"Ho avviato il gioco da Steam e l'app non si è mai collegata"** - il gioco deve avviarlo l'app. `dinput8.dll` entra nella cartella di gioco quando premi **Play**, e Windows lo legge solo mentre il gioco parte, mai dopo. Chiudi AMS2 e premi **Play**.
- **"È scaduto il tempo, e avevo l'antivirus spento e tutto"** - **AMS2 didn't start in time.** non riguarda i file del mod: vuol dire che Steam non ha messo in moto il gioco entro due minuti. Steam occupato, un selettore di avvio in attesa di risposta, o un avvio annullato. Lascia l'app aperta e non premere di nuovo **Play**: si aggancia da sola quando il gioco finalmente risponde.
- **"Resta su Connecting… all'infinito"** - non ci resta a lungo. Nel giro di pochi secondi diventa o **AMS2 has closed. Press Reconnect to launch it again.** o **AMS2 is running but not linked to the app.**, e ognuno dei due ha la sua riga nella tabella qui sopra. Se davvero ci resta, il gioco sta rispondendo lentamente più che non rispondendo: in VR soprattutto, dove il motore può metterci una quindicina di secondi in più.
- **"C'erano due copie del gioco aperte e non si è agganciata nessuna"** - il collegamento può tenerlo un solo gioco alla volta, e l'app parla con la copia che l'ha reclamato per prima. L'altra gira senza nessun collegamento. Chiudi tutte le copie di AMS2, poi premi **Play** una volta sola.
- **"Play non fa niente e il pulsante resta grigio"** - se dice ancora **Play**, non è selezionata nessuna carriera, e la riga sotto dice **Pick a career, or create one, to start**. Se dice **Launching AMS2…** e Steam non si apre mai, `dinput8.dll` non è stato messo al suo posto: o qualcosa l'ha messo in quarantena o AMS2 non si è chiuso. Vedi la sezione qui sopra.
- **"Ieri funzionava e oggi non si aggancia"** - se AMS2 si è aggiornato durante la notte, al posto del collegamento trovi **AMS2 version not supported**. Usa **Check for a mod update**.
- **"L'app non trova il mio gioco"** - la cartella di gioco si sceglie una volta sola, nella procedura guidata al primo avvio, sotto **Finding Automobilista 2** → **Game installation**. Il rilevamento legge l'elenco delle librerie di Steam, quindi il gioco può stare su qualsiasi disco, ma solo se Steam è stato installato dove Steam si installa. Altrimenti ricevi **Not found** e scegli la cartella con **Choose folder…**.
- **"Devo mandarlo a qualcuno"** - **Settings** → **Support** → **View log** apre la cartella con i due file da allegare. Ogni tentativo di avvio, ogni percorso che l'app ha trovato o non ha trovato e ogni collegamento caduto finiscono lì dentro.

## Vedi anche

- [Installazione](IT-Installing)
- [Requisiti e compatibilità](IT-Requirements-And-Compatibility)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Giocare in VR](IT-Playing-In-VR)
- [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Segnalare un problema](IT-Reporting-A-Bug)
- [Glossario](IT-Glossary)

---

[English](Linking-With-AMS2) · [Español](ES-Linking-With-AMS2) · [Português](PT-Linking-With-AMS2) · **Italiano** · [Deutsch](DE-Linking-With-AMS2) · [Français](FR-Linking-With-AMS2) · [Русский](RU-Linking-With-AMS2) · [한국어](KO-Linking-With-AMS2)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
