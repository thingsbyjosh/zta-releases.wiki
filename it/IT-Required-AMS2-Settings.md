# Impostazioni obbligatorie di AMS2

Dentro Automobilista 2 due impostazioni devono essere a posto perché la carriera funzioni: Shared Memory e la modalità di finestra. Il resto di questa pagina riguarda le impostazioni di gara che il mod scrive nel gioco al posto tuo, e che cosa dentro il gioco può scavalcarle.

## Shared Memory

In AMS2 apri **Options** → **System** e imposta **Shared Memory** su **Project CARS 2**. Poi riavvia il gioco: quel canale lo apre solo all'avvio, quindi il riavvio fa parte dell'impostazione.

È attraverso quel canale che il mod guarda la tua gara. Senza, non vede mai partire la sessione e non ti vede mai tagliare il traguardo, quindi la gara non viene registrata: niente risultato, niente premio, niente XP, niente punti di campionato. Guidarla la guidi lo stesso. Semplicemente non conta.

Te lo dicono in tre posti, e tutti e tre dicono la stessa cosa:

- Nell'app, un avviso ambra in alto: **Shared Memory disabled in AMS2**, con dentro il percorso esatto. L'app lo sa solo quando è agganciata a un AMS2 in esecuzione, quindi l'avviso compare dopo il collegamento, non prima. **Dismiss** lo nasconde finché l'app resta aperta, e torna finché l'impostazione non è attiva.
- Nel gioco, prima che tu prema Start, la pillola in cima allo schermo diventa ambra: **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.*, questa gara NON verrà registrata perché il mod non può vederla né iniziare né finire. Questo messaggio ha la precedenza su qualsiasi altro che la pillola possa mostrare, perché è l'unico che rende inutile l'intera gara.
- In VR, lo stesso avviso in ambra sul pannello dentro il visore, con sotto il percorso: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Se le gare continuano a non venire registrate dopo che l'hai impostato, apri **Settings** → **Support** → **View log**. La riga da cercare dice che il motore non è riuscito a leggere la memoria condivisa di Automobilista 2 per un certo numero di secondi mentre la tua gara di carriera era in corso, e che quindi quella gara non può essere registrata. Finisce chiedendoti di inviare il registro, ed è esattamente la cosa giusta da farne: l'impostazione è già attiva, e questo è un guasto ancora sotto indagine. [Segnalare un problema](IT-Reporting-A-Bug) spiega dove mandarlo.

## Senza bordi, non a schermo intero

AMS2 deve girare in finestra senza bordi. Non a schermo intero, e non in finestra normale.

La procedura guidata al primo avvio lo verifica allo **Step 3 of 5**, **Display requirement**: *The app covers the game window in management mode, so AMS2 must run in borderless.* Se è già così, ricevi un **Borderless is enabled.** verde e il passo è chiuso. Altrimenti ricevi **AMS2 is not in borderless mode.** e due pulsanti:

- **Fix it for me** scrive l'impostazione senza che tu apra il gioco, e prima copia il file di configurazione video del gioco (`graphicsconfigdx11.xml`, nella cartella documenti di Automobilista 2) in un `.bak` accanto all'originale. AMS2 deve essere chiuso: con il gioco in esecuzione il pulsante è grigio e una riga ambra dice **Close AMS2 first so I can edit the display config.**
- **Re-check** rilegge il file, per quando preferisci impostarlo tu dalle opzioni video del gioco.

**Continue** resta spento finché quel passo non è verde. Insieme al trovare il gioco, è l'unica cosa della procedura guidata che non puoi saltare.

Ecco il perché. In modalità gestione l'app copre la finestra del gioco, e quando premi Race si fa da parte: si riduce a icona, porta AMS2 in primo piano e torna da sola quando la gara è finita. È **Auto-switch focus**, in **Settings** → **App preferences**. Una finestra che il gioco possiede in esclusiva non può essere coperta, e il fuoco non le si può restituire in modo pulito. Il sintomo abituale di aver sbagliato non è un crash: il fuoco sfarfalla fra le due finestre e il puntatore scivola fuori dal gioco pochi secondi dopo che ci sei rientrato.

Il controllo viene fatto una volta sola, nella procedura guidata. Se rimetti AMS2 a schermo intero mesi dopo, l'app non ti dice niente: te ne accorgi dal puntatore.

Non esiste una modalità a schermo intero né un modo per disattivare il requisito: coprire la finestra del gioco e restituire il fuoco si reggono entrambi su questo.

Quello che l'app non fa è starsene sopra il gioco mentre guidi. Con **Auto-switch focus** su **Automatic**, com'è di serie, resta ridotta a icona dal momento in cui parte una gara fino a quando AMS2 non è tornato ai suoi menu. Su **Manual** — e in VR con **VR overlay panel** attivo — lascia le finestre a te, con i comandi in alto a destra.

## Che cosa fa il mod al tuo Custom Race

Ogni gara che lanci viene scritta nel Custom Race di AMS2. L'app attraversa i menu del gioco e compila quella schermata.

Lo vedi succedere. Prima **Hands off for a few seconds**, giù le mani per qualche secondo: *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* — stiamo per attraversare i menu di Automobilista 2 e scrivere la tua gara nel Custom Race, e il gioco non distingue i nostri clic dai tuoi mentre succede. E la regola che ci va insieme: *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.* — non toccare mouse, tastiera o volante finché non vedi **ALL SET** sullo schermo, perché un tuo clic finisce nello stesso menu e disfa quello che abbiamo appena scritto.

Poi il gioco mostra **Setting up your race…** sopra l'elenco di quello che sta entrando: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES** e **PRACTICE / QUALI**. Anche un campo che hai messo su **Inherited**, ereditato, viene elencato, con **Your setup** come valore, così vedi che è stato lasciato stare di proposito. Quando quella copertura si alza, la pillola ti dice com'è andata:

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* La gara è configurata; una parte non compare qui finché la gara non carica, quindi se qualcosa sembra sbagliato lascia stare e premi Start. Prendilo alla lettera. Diversi valori non compaiono sulla schermata del Custom Race finché la gara non carica, e correggerli a mano è il modo migliore per rovinare una gara che stava bene.
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:*, non siamo riusciti ad applicare tutto, controlla questo prima di premere Start: seguito dai gruppi che non sono andati a segno. Sono nominati come nell'elenco della copertura, più due che la copertura non elenca mai perché non sono impostazioni: **CAR** e **TRACK**. Uno qualsiasi dei due in quella riga vuol dire che la gara non è quella che dice il tuo calendario.

**Auto race multipliers**, in **Settings** → **Race setup**, ha una riga per **Tyre wear**, l'usura gomme, e una per **Fuel usage**, il consumo, ciascuna su **On** o su **Inherited**. Non c'è nessun Off: **On** alza usura e consumo nelle gare più corte perché la strategia continui a contare, la distanza piena resta com'è, e **Inherited** non scrive niente, quindi vale il valore del tuo Custom Race. Entrambe le righe finiscono allo stesso modo: *Either way your global setting is restored after each race.*, in ogni caso la tua impostazione globale viene ripristinata dopo ogni gara.

Una cosa per dopo: se subito dopo vai online, chiudi l'app e riavvia il gioco.

## I preset, e che cosa eredita davvero Inherited

Due cose possono decidere le impostazioni di gara al posto del mod, ed entrambe sembrano un malfunzionamento del mod.

**I preset del gioco.** Un preset filtra l'elenco dei circuiti e scrive regole sue nel Custom Race — la stessa schermata su cui scriviamo noi. Nel gioco si riconosce facilmente: con uno attivo, l'elenco delle sedi nella schermata dei circuiti è corto, e sotto la foto del circuito compaiono due pulsanti in più accanto a quello che seleziona il tracciato, uno che applica i circuiti predefiniti del preset e uno che spegne il filtro. Spegni quel filtro prima di lanciare una gara dall'app. Se una gara si presenta con una regola o un circuito che non hai scelto, questa è la prima cosa da guardare.

**I campi ereditati.** In **Settings** → **Race setup**, il blocco **Auto or Inherited** decide campo per campo chi comanda: *Per field: Auto = the career sets it for you; Inherited = we leave it alone and your own Custom Race setup applies.* — per ciascun campo, **Auto** vuol dire che lo imposta la carriera, **Inherited** che lo lasciamo stare e vale il tuo Custom Race. I campi sono **Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty** e **Practice & qualifying**. La nota sotto il blocco è la parte che tutti saltano: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* — vale per le gare a calendario, mentre la gara di calibrazione, le prove contrattuali e gli eventi speciali usano sempre un assetto loro, e **Inherited** vuol dire che il gioco tiene l'ultimo valore che quel campo aveva nel Custom Race. E in quell'ultima frase rientra anche quello che ci ha lasciato un preset l'ultima volta che ne hai usato uno. Metti insieme un preset e un paio di campi su **Inherited** e le tue gare escono con le regole di qualcun altro.

Un campo ha un'eccezione tutta sua. **AI difficulty** su **Inherited** restituisce al gioco la forza dell'IA dappertutto tranne che in una gara: *Gate qualifiers still force maximum AI*, le qualificazioni d'accesso forzano comunque l'IA al massimo — cioè il round con la targhetta **SUPERLICENSE TEST**, che gira al massimo qualunque cosa tu abbia impostato.

Il meteo non sta in quel blocco. Ha un comando suo nella sezione **Weather** della stessa schermata: **Weather source**, dove **Inherited** lascia quello che hai impostato nel Custom Race, **Random** lascia che sia il gioco a tirarlo a sorte, e **Your picks** costruisce un arco a partire dalle condizioni che spunti tu.

## La safety car

**Settings** → **Race setup**, nel blocco **Auto race multipliers**: **Safety car / Full Course Yellow**, con **On**, **Off** e **Inherited**. Di serie è su **On**.

**On** forza la regola in ogni gara che l'app lancia: dopo un incidente in pista può entrare una bandiera gialla su tutto il tracciato. Armata non vuol dire garantita: è comunque il gioco a decidere se un incidente la merita, quindi un pomeriggio pulito semplicemente non la vede mai. **Off** la disattiva dappertutto. **Inherited** non scrive la regola affatto, quindi vale quello che c'è nel tuo Custom Race, e un preset conta come tuo.

Quindi se vuoi la safety car disponibile in ogni gara, **On** è tutta la risposta, e dentro il gioco non devi toccare niente. Se non ne vedi mai una, guarda prima quella riga: su **Inherited** il mod non la sta chiedendo affatto.

## Gli avvii in VR leggono un'altra configurazione video

La finestra senza bordi è un'impostazione da schermo piatto. La procedura guidata legge e scrive la configurazione video che il gioco usa per la sua finestra sul desktop, ed è l'unica che tocca. Quando avvii tramite **SteamVR**, tramite **Oculus VR** o nella modalità OpenXR di AMS2 con **Choose in Steam**, il gioco costruisce la finestra a partire dalle proprie impostazioni video VR, che l'app non legge né corregge. Una spunta verde nella procedura guidata non è una promessa su quella finestra.

Conta, per come viene costruita una gara: il mod guida i menu del gioco nella finestra sul desktop. Se quella finestra è ridotta a icona, nascosta dietro qualcos'altro o non disegnata affatto, le scritture arrivano a metà — e a te arriva come **CHECK THE SETUP** con un elenco di gruppi, oppure come una gara con l'auto o il circuito sbagliati. Tieni il mirror di AMS2 sul desktop visibile mentre gira la configurazione, e aspetta **ALL SET** prima di toccare qualsiasi cosa.

Shared Memory è esattamente lo stesso requisito anche in VR, e il relativo avviso compare sul pannello dentro il visore.

## Quando il mod non riesce proprio a disegnare nel gioco

Se la copertura e la pillola non compaiono mai — niente **Setting up your race…**, niente **ALL SET** — c'è qualcos'altro agganciato al renderer del gioco e l'overlay del mod non viene mai disegnato.

Smooth Motion di NVIDIA è il caso noto: spegnilo nella NVIDIA App sotto **Graphics** → **Automobilista 2** → **Smooth Motion**, poi riavvia il gioco. Gli overlay di cattura e streaming che si agganciano a DirectX possono fare lo stesso.

Non devi indovinare quale programma sia. **Settings** → **Support** → **View log** lo nomina.

## Che cosa richiede il riavvio di AMS2

- Attivare Shared Memory.
- La correzione della finestra senza bordi, che viene scritta a gioco chiuso.
- Spegnere Smooth Motion.
- Cambiare **Most cars on track**, in **Settings** → **Performance**: *New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.*, nuovo limite salvato, AMS2 lo legge all'avvio, quindi se il gioco è aperto adesso riavvialo per correre con quel limite.
- L'avviso **The grids on track are out of date**: dei piloti hanno cambiato sedile mentre il gioco era in esecuzione, e AMS2 legge le griglie solo all'avvio. L'avviso porta un pulsante **Restart AMS2 now** che lo fa per te.

## Se qualcosa sembra sbagliato

- **"Ho finito la gara e non è mai contata"** - Shared Memory. Prima che premessi Start, la pillola nel gioco diceva **SHARED MEMORY OFF**. Impostalo in AMS2 e riavvia il gioco.
- **"La pillola dice CHECK THE SETUP"** - leggi la riga in basso della pillola: nomina i gruppi che non sono andati a segno. Un preset attivo nel Custom Race, e in VR una finestra desktop non visibile, sono i due motivi soliti.
- **"Il mouse continua a scivolare fuori dalla finestra del gioco dopo qualche secondo"** - AMS2 non è in finestra senza bordi.
- **"La procedura guidata non mi fa continuare"** - **Display requirement** non è verde. Chiudi AMS2 e premi **Fix it for me**; il passo diventa verde all'istante. **Re-check** serve per quando l'hai impostato tu nel gioco.
- **"La gara è partita con un circuito o una regola che non ho scelto"** - un filtro preset lasciato attivo nel gioco, oppure quel campo su **Inherited** in **Settings** → **Race setup**.
- **"Non mi capita mai una safety car"** - controlla **Safety car / Full Course Yellow**. Su **Inherited** decide il valore del gioco; **On** la arma per ogni gara, anche se poi è il gioco a dover giudicare un incidente degno.
- **"Dentro il gioco non compare niente: né copertura né pillola"** - qualcosa sta incapsulando il renderer. **Settings** → **Support** → **View log** lo nomina.
- **"Ho impostato la finestra senza bordi, ma in VR il gioco si apre comunque a schermo intero"** - gli avvii in VR leggono impostazioni video loro, che la procedura guidata non tocca.
- **"La finestra senza bordi mi costa frame rispetto allo schermo intero"** - la finestra senza bordi è obbligatoria e una modalità a schermo intero non esiste. Su **Automatic** l'app resta ridotta a icona per tutta la gara, quindi mentre guidi non sta disegnando sopra il gioco. La leva che hai è **Settings** → **Performance** → **Most cars on track**.

## Vedi anche

- [Installazione](IT-Installing)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [La schermata di pre-gara](IT-Pre-Race)
- [Segnalare un problema](IT-Reporting-A-Bug)
- [Settings](IT-Settings)
- [Meteo e formato di gara](IT-Weather-And-Race-Format)
- [Giocare in VR](IT-Playing-In-VR)
- [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Limiti noti](IT-Known-Limitations)

---

[English](Required-AMS2-Settings) · [Español](ES-Required-AMS2-Settings) · [Português](PT-Required-AMS2-Settings) · **Italiano** · [Deutsch](DE-Required-AMS2-Settings) · [Français](FR-Required-AMS2-Settings) · [Русский](RU-Required-AMS2-Settings) · [한국어](KO-Required-AMS2-Settings)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
