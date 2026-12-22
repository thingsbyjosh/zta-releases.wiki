# Impostazioni obbligatorie di AMS2

Dentro Automobilista 2 due impostazioni devono essere a posto perché la carriera funzioni: Shared Memory e la modalità di finestra. Il resto di questa pagina riguarda le impostazioni di gara che il mod scrive nel gioco al posto tuo, e che cosa dentro il gioco può scavalcarle.

## Shared Memory

In AMS2 apri **Options** → **System** e imposta **Shared Memory** su **Project CARS 2** (non un altro valore). L'app ti avvisa anche quando un altro programma ha creato quel canale ma nulla lo riempie. Poi riavvia il gioco: quel canale lo apre solo all'avvio, quindi il riavvio fa parte dell'impostazione.

È attraverso quel canale che il mod guarda la tua gara. Senza, non vede mai partire la sessione e non ti vede mai tagliare il traguardo, quindi la gara non viene registrata: niente risultato, niente premio, niente XP, niente punti di campionato. Guidarla la guidi lo stesso. Semplicemente non conta.

Te lo dicono in tre posti, e tutti e tre dicono la stessa cosa:

- Nell'app, un avviso ambra in alto: **Shared Memory disattivata in AMS2**, con dentro il percorso esatto. L'app lo sa solo quando è agganciata a un AMS2 in esecuzione, quindi l'avviso compare dopo il collegamento, non prima. **Ignora** lo nasconde finché l'app resta aperta, e torna finché l'impostazione non è attiva.
- Nel gioco, prima che tu prema Start, la pillola in cima allo schermo diventa ambra: **SHARED MEMORY DISATTIVATA** — *Questa gara NON verrà registrata: la mod non la vede né iniziare né finire.*, questa gara NON verrà registrata perché il mod non può vederla né iniziare né finire. Questo messaggio ha la precedenza su qualsiasi altro che la pillola possa mostrare, perché è l'unico che rende inutile l'intera gara.
- In VR, lo stesso avviso in ambra sul pannello dentro il visore, con sotto il percorso: *AMS2 > Options > System > Shared Memory = "Project CARS 2", poi riavvia il gioco*.

Se le gare continuano a non venire registrate dopo che l'hai impostato, apri **Vedi registro**, nella schermata **Gioca** o in **Impostazioni** → **Supporto**. La riga da cercare dice che il motore non è riuscito a leggere la memoria condivisa di Automobilista 2 per un certo numero di secondi mentre la tua gara di carriera era in corso, e che quindi quella gara non può essere registrata. Finisce chiedendoti di inviare il registro, ed è esattamente la cosa giusta da farne: l'impostazione è già attiva, e questo è un guasto ancora sotto indagine. [Segnalare un problema](IT-Reporting-A-Bug) spiega dove mandarlo.

## Senza bordi, non a schermo intero

AMS2 deve girare in finestra senza bordi. Non a schermo intero, e non in finestra normale.

La procedura guidata al primo avvio lo verifica allo **Step 3 of 5**, **Requisito schermo**: *L'app copre la finestra del gioco in modalità gestione, quindi AMS2 deve girare in borderless.* Se è già così, ricevi un **Borderless è attivo.** verde e il passo è chiuso. Altrimenti ricevi **AMS2 non è in modalità borderless.** e due pulsanti:

- **Correggilo per me** scrive l'impostazione senza che tu apra il gioco, e prima copia il file di configurazione video del gioco (`graphicsconfigdx11.xml`, nella cartella documenti di Automobilista 2) in un `.bak` accanto all'originale. AMS2 deve essere chiuso: con il gioco in esecuzione il pulsante è grigio e una riga ambra dice **Chiudi prima AMS2, così posso modificare la config dello schermo.**
- **Ricontrolla** rilegge il file, per quando preferisci impostarlo tu dalle opzioni video del gioco.

**Continua** resta spento finché quel passo non è verde. Insieme al trovare il gioco, è l'unica cosa della procedura guidata che non puoi saltare.

Ecco il perché. In modalità gestione l'app copre la finestra del gioco, e quando premi Race si fa da parte: si riduce a icona, porta AMS2 in primo piano e torna da sola quando la gara è finita. È **Focus automatico**, in **Impostazioni** → **Preferenze app**. Una finestra che il gioco possiede in esclusiva non può essere coperta, e il fuoco non le si può restituire in modo pulito. Il sintomo abituale di aver sbagliato non è un crash: il fuoco sfarfalla fra le due finestre e il puntatore scivola fuori dal gioco pochi secondi dopo che ci sei rientrato.

Il controllo viene fatto una volta sola, nella procedura guidata. Se rimetti AMS2 a schermo intero mesi dopo, l'app non ti dice niente: te ne accorgi dal puntatore.

Non esiste una modalità a schermo intero né un modo per disattivare il requisito: coprire la finestra del gioco e restituire il fuoco si reggono entrambi su questo.

Quello che l'app non fa è starsene sopra il gioco mentre guidi. Con **Focus automatico** su **Automatico**, com'è di serie, resta ridotta a icona dal momento in cui parte una gara fino a quando AMS2 non è tornato ai suoi menu. Su **Manuale** — e in VR con **Pannello overlay VR** attivo — lascia le finestre a te, con i comandi in alto a destra.

## Che cosa fa il mod al tuo Custom Race

Ogni gara che lanci viene scritta nel Custom Race di AMS2. L'app attraversa i menu del gioco e compila quella schermata.

Lo vedi succedere. Prima **Mani via per qualche secondo**: *Stiamo per navigare nei menu di Automobilista 2 e scrivere la tua gara in Custom Race. Il gioco non distingue i nostri clic dai tuoi mentre succede, quindi dacci qualche secondo.* E la regola che ci va insieme: *Non toccare il mouse, la tastiera o il volante finché non vedi TUTTO PRONTO a schermo. Un tuo clic cade nello stesso menu e annulla quello che abbiamo appena scritto.*

Poi il gioco mostra **Preparazione della gara…** sopra l'elenco di quello che sta entrando: **GARA**, **RIVALI**, **DIFFICOLTÀ IA**, **METEO**, **ORA DI INIZIO**, **INIZIA**, **REGOLE BOX** e **PROVE / QUALI**. Anche un campo che hai messo su **Ereditato** viene elencato, con **La tua configurazione** come valore, così vedi che è stato lasciato stare di proposito. Quando quella copertura si alza, la pillola ti dice com'è andata:

- **TUTTO PRONTO** — *La tua gara è configurata. Alcuni valori non compaiono qui finché la gara non si carica, quindi non preoccuparti se qualcosa sembra sbagliato: lascialo stare e premi Avvia.* La gara è configurata; una parte non compare qui finché la gara non carica, quindi se qualcosa sembra sbagliato lascia stare e premi Start. Prendilo alla lettera. Diversi valori non compaiono sulla schermata del Custom Race finché la gara non carica, e correggerli a mano è il modo migliore per rovinare una gara che stava bene.
- **CONTROLLA IL SETUP** — *Non siamo riusciti ad applicare tutto. Controlla questo prima di premere Avvia:*, non siamo riusciti ad applicare tutto, controlla questo prima di premere Start: seguito dai gruppi che non sono andati a segno. Sono nominati come nell'elenco della copertura, più due che la copertura non elenca mai perché non sono impostazioni: **AUTO** e **CIRCUITO**. Uno qualsiasi dei due in quella riga vuol dire che la gara non è quella che dice il tuo calendario.

**Moltiplicatori automatici**, in **Impostazioni** → **Setup gara**, ha una riga per **Usura gomme**, l'usura gomme, e una per **Consumo di carburante**, il consumo, ciascuna su **ON** o su **Ereditato**. Non c'è nessun Off: **ON** alza usura e consumo nelle gare più corte perché la strategia continui a contare, la distanza piena resta com'è, e **Ereditato** non scrive niente, quindi vale il valore del tuo Custom Race. Entrambe le righe finiscono allo stesso modo: *Either way your global setting is restored after each race.*, in ogni caso la tua impostazione globale viene ripristinata dopo ogni gara.

Una cosa per dopo: se subito dopo vai online, chiudi l'app e riavvia il gioco.

## I preset, e che cosa eredita davvero Inherited

Due cose possono decidere le impostazioni di gara al posto del mod, ed entrambe sembrano un malfunzionamento del mod.

**I preset del gioco.** Un preset filtra l'elenco dei circuiti e scrive regole sue nel Custom Race — la stessa schermata su cui scriviamo noi. Nel gioco si riconosce facilmente: con uno attivo, l'elenco delle sedi nella schermata dei circuiti è corto, e sotto la foto del circuito compaiono due pulsanti in più accanto a quello che seleziona il tracciato, uno che applica i circuiti predefiniti del preset e uno che spegne il filtro. Spegni quel filtro prima di lanciare una gara dall'app. Se una gara si presenta con una regola o un circuito che non hai scelto, questa è la prima cosa da guardare.

**I campi ereditati.** In **Impostazioni** → **Setup gara**, il blocco **Auto o Ereditato** decide campo per campo chi comanda: *Per ogni campo: Auto = te lo fissa la carriera; Ereditato = non lo tocchiamo e vale la tua configurazione di Custom Race*. I campi sono **Ora di inizio**, **Progressione oraria**, **Tipo di partenza**, **Regole box**, **Difficoltà IA** e **Prove libere e qualifiche**. La nota sotto il blocco è la parte che tutti saltano: *Vale per le gare di calendario. La gara di misurazione, le prove di contratto e gli eventi speciali usano sempre la propria configurazione. Ereditato significa che il gioco mantiene l'ultimo valore impostato per quel campo in Custom Race.* E in quell'ultima frase rientra anche quello che ci ha lasciato un preset l'ultima volta che ne hai usato uno. Metti insieme un preset e un paio di campi su **Ereditato** e le tue gare escono con le regole di qualcun altro.

Un campo ha un'eccezione tutta sua. **Difficoltà IA** su **Ereditato** restituisce al gioco la forza dell'IA dappertutto tranne che in una gara: *Gate qualifiers still force maximum AI*, le qualificazioni d'accesso forzano comunque l'IA al massimo — cioè il round con la targhetta **TEST DI SUPERLICENZA**, che gira al massimo qualunque cosa tu abbia impostato.

Il meteo non sta in quel blocco. Ha un comando suo nella sezione **Meteo** della stessa schermata: **Fonte meteo**, dove **Ereditato** lascia quello che hai impostato nel Custom Race, **Casuale** lascia che sia il gioco a tirarlo a sorte, e **Le tue scelte** costruisce un arco a partire dalle condizioni che spunti tu.

## La safety car

**Impostazioni** → **Setup gara**, nel blocco **Moltiplicatori automatici**: **Safety car / Full Course Yellow**, con **ON**, **No** e **Ereditato**. Di serie è su **ON**.

**ON** forza la regola in ogni gara che l'app lancia: dopo un incidente in pista può entrare una bandiera gialla su tutto il tracciato. Armata non vuol dire garantita: è comunque il gioco a decidere se un incidente la merita, quindi un pomeriggio pulito semplicemente non la vede mai. **No** la disattiva dappertutto. **Ereditato** non scrive la regola affatto, quindi vale quello che c'è nel tuo Custom Race, e un preset conta come tuo.

Quindi se vuoi la safety car disponibile in ogni gara, **ON** è tutta la risposta, e dentro il gioco non devi toccare niente. Se non ne vedi mai una, guarda prima quella riga: su **Ereditato** il mod non la sta chiedendo affatto.

## Aggressività dell'IA su AMS2 1.7.0

AMS2 1.7.0 divide l'aggressività dell'IA in "vs AI" e "vs player". L'app scrive lo stesso valore in entrambe e le controlla tutte e due prima della gara.

## Gli avvii in VR leggono un'altra configurazione video

La finestra senza bordi è un'impostazione da schermo piatto. La procedura guidata legge e scrive la configurazione video che il gioco usa per la sua finestra sul desktop, ed è l'unica che tocca. Quando avvii tramite **SteamVR**, tramite **Oculus VR** o nella modalità OpenXR di AMS2 con **Scegli in Steam**, il gioco costruisce la finestra a partire dalle proprie impostazioni video VR, che l'app non legge né corregge. Una spunta verde nella procedura guidata non è una promessa su quella finestra.

Conta, per come viene costruita una gara: il mod guida i menu del gioco nella finestra sul desktop. Se quella finestra è ridotta a icona, nascosta dietro qualcos'altro o non disegnata affatto, le scritture arrivano a metà — e a te arriva come **CONTROLLA IL SETUP** con un elenco di gruppi, oppure come una gara con l'auto o il circuito sbagliati. Tieni il mirror di AMS2 sul desktop visibile mentre gira la configurazione, e aspetta **TUTTO PRONTO** prima di toccare qualsiasi cosa.

Shared Memory è esattamente lo stesso requisito anche in VR, e il relativo avviso compare sul pannello dentro il visore.

## Quando il mod non riesce proprio a disegnare nel gioco

Se la copertura e la pillola non compaiono mai — niente **Preparazione della gara…**, niente **TUTTO PRONTO** — c'è qualcos'altro agganciato al renderer del gioco e l'overlay del mod non viene mai disegnato.

Smooth Motion di NVIDIA è il caso noto: spegnilo nella NVIDIA App sotto **Graphics** → **Automobilista 2** → **Smooth Motion**, poi riavvia il gioco. Gli overlay di cattura e streaming che si agganciano a DirectX possono fare lo stesso.

Non devi indovinare quale programma sia. **Impostazioni** → **Supporto** → **Vedi registro** lo nomina.

## Che cosa richiede il riavvio di AMS2

- Attivare Shared Memory.
- La correzione della finestra senza bordi, che viene scritta a gioco chiuso.
- Spegnere Smooth Motion.
- Cambiare **Max auto in pista**, in **Impostazioni** → **Prestazioni**: *Nuovo limite salvato. AMS2 lo legge all'avvio — se il gioco è aperto adesso, riavvialo per correre con questo limite.*.
- **Le griglie in pista non sono aggiornate**, solo se compare: di norma l'app ricarica le griglie senza riavvio, e te lo chiede solo quando non ci riesce. **Riavvia AMS2 ora** lo fa per te.

## Se qualcosa sembra sbagliato

- **"Ho finito la gara e non è mai contata"** - Shared Memory. Prima che premessi Start, la pillola nel gioco diceva **SHARED MEMORY DISATTIVATA**. Impostalo in AMS2 e riavvia il gioco.
- **"La pillola dice CONTROLLA IL SETUP"** - leggi la riga in basso della pillola: nomina i gruppi che non sono andati a segno. Un preset attivo nel Custom Race, e in VR una finestra desktop non visibile, sono i due motivi soliti.
- **"Il mouse continua a scivolare fuori dalla finestra del gioco dopo qualche secondo"** - AMS2 non è in finestra senza bordi.
- **"La procedura guidata non mi fa continuare"** - **Requisito schermo** non è verde. Chiudi AMS2 e premi **Correggilo per me**; il passo diventa verde all'istante. **Ricontrolla** serve per quando l'hai impostato tu nel gioco.
- **"La gara è partita con un circuito o una regola che non ho scelto"** - un filtro preset lasciato attivo nel gioco, oppure quel campo su **Ereditato** in **Impostazioni** → **Setup gara**.
- **"Non mi capita mai una safety car"** - controlla **Safety car / Full Course Yellow**. Su **Ereditato** decide il valore del gioco; **ON** la arma per ogni gara, anche se poi è il gioco a dover giudicare un incidente degno.
- **"Dentro il gioco non compare niente: né copertura né pillola"** - qualcosa sta incapsulando il renderer. **Impostazioni** → **Supporto** → **Vedi registro** lo nomina.
- **"Ho impostato la finestra senza bordi, ma in VR il gioco si apre comunque a schermo intero"** - gli avvii in VR leggono impostazioni video loro, che la procedura guidata non tocca.
- **"La finestra senza bordi mi costa frame rispetto allo schermo intero"** - la finestra senza bordi è obbligatoria e una modalità a schermo intero non esiste. Su **Automatico** l'app resta ridotta a icona per tutta la gara, quindi mentre guidi non sta disegnando sopra il gioco. La leva che hai è **Impostazioni** → **Prestazioni** → **Max auto in pista**.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
